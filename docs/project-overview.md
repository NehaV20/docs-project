# How this project works

This is a .NET Framework 4.7.2 console backtester for intraday NIFTY index options. It
replays historical 1-minute bars in order, applies one strategy's entry and exit rules bar
by bar, simulates the option trades, and writes the trades, the equity curve and the
statistics to CSV.

Nearly all of the machinery comes from Blitz's QX.FinLib library — the executor
(`TSOptionsBTExecutor`), `StrategyBase`, the indicators and even the bar series itself live
in a referenced DLL. What's in this repository is the part we write ourselves: the data
layer, the strategies, and the small main program that glues them together.

## What a run looks like

```
BacktestingProgram.Main
        │  (symbol, lot 65, strike gap 50, date window, strategy to run)
        ▼
OptionDataAccessorX2API ──► price API (/getinstruments, /getnsedatastream)
        │                     option / spot / future / VIX OHLCV
        ▼
   instrument.db (SQLite) ◄── caches the instrument list so repeats are fast
        │
TSOptionsBTExecutor  (external QX.FinLib)
        │  walks each underlying bar inside the date window
        ▼  calls StrategyBase.ProcessStrategy() on every bar
[ StrategyCalculateV3 (or any strategy) ]
        │  reads indicators, then OptionCommandAccessor places orders
        ▼
  close trade details / equity curve / portfolio statistics
        ▼
   OptionsCloseTradeDetails*.csv + OptionsBTSummary_*.csv outputs
```

In plain terms, the run has five stages:

1. `Main` calls `BackTesting("CM")` with the instrument, the date window and the strategy.
2. The data accessor fetches the instrument list and OHLCV rows from the price API and
   caches the instrument names in a local SQLite file (`instrument.db`), so later runs
   don't hit the network again.
3. The executor walks the data bar by bar, calling `ProcessStrategy()` on the strategy for
   every bar.
4. The strategy reads its indicators and places orders through `OptionCommandAccessor`.
5. At the end the executor returns the closed trades, the equity curve and the portfolio
   statistics, and the program writes them out to CSV.

## The main program

The single entry point is `BacktestingProgram.Main` → `BackTesting("CM")`. The details
that matter sit near the top of that method:

- Instrument: **NIFTY** (CM segment) / **NIFTY-I** (FO), lot size 65, strike gap 50,
  1-minute base data.
- Backtest window: **1 Aug 09:15 → 25 Aug 15:30, 2026**.
- Data: `OptionDataAccessorX2API(apiBaseURL, cache on, 1-min)`.
- Strategy: `new StrategyCalculateV3()` on line 64 — swap this line to test another.
- Executor settings: ₹50,000 starting capital, no pyramiding, one position per instrument
  at a time, orders filled at the current bar's close, stop checks on the bar's high/low.

The historical data itself is served by Blitz's price API — `http://182.70.127.254:91`.

## The data layer

Strategies and the engine only ever talk to an `IOptionDataAccessor`. A few implementations
have come and gone; each was one step of the same evolution:

| Class | What it is |
|---|---|
| `OptionDataAccessorImplAPI` | Baseline — HTTP API + SQL DB, handles SENSEX/BSE. |
| `OptionDataAccessorImplAPIBYME` | Same, but feeds **Open Interest** into the underlying bars. |
| `OptionDataAccessorImplAPIX1` | Reads the option list from a local `instrument.txt` and caches underlying data across date ranges. |
| `OptionDataAccessorX2API` | **The one in use.** HTTP API + SQLite `instrument.db` cache, plus India VIX, futures and spot. |

Whoever it is, the accessor does the same four jobs:

1. Fetches the instrument list from `/getinstruments` and caches the names in SQLite so a
   rerun is fast.
2. Downloads OHLCV from `/getnsedatastream` for options (with expiry/volume/OI), spot,
   futures and India VIX.
3. Packs the 1-minute rows into a `TimeDataSeries` at whatever compression the strategy
   asks for, as normal candles or **Heikin-Ashi**.
4. Exposes the helpers strategies use: `GetIndiaVIXTimeDataSeries`,
   `GetFutureTimeDataSeries`, `GetAvailableTradingDates`.

## The engine

The executor drives the whole test. It manages the strategy lifecycle — `Initialize()`,
`OnStateChanged()` for setup, then `ProcessStrategy()` once per bar — hands the strategy
the `OptionCommandAccessor` it trades through, applies the run settings (capital,
pyramiding, fill timing, SL trigger), marks every open position to market each bar, and at
the end produces the closed-trade list, equity curve and portfolio statistics.

## Writing a strategy

Every one of our strategies is built the same way. If you wanted to add another, you'd:

1. Subclass the external `StrategyBase`.
2. Register it with `[StrategyAttribute("{GUID}", "InternalName", "Display Name",
   "Author")]`. To give it tunable inputs, add `[Parameter(...)]` to a field.
3. In `OnStateChanged()`, create the bar series with `AddTimeDataSeries` and build the
   indicators you need with `GetIndicator` (BB, Supertrend, LR, …).
4. Override `ProcessStrategy()` — called once per underlying bar. `TimeDataSeries[CurrentIndex]`
   is the current bar and `TimeNum(CurrentIndex)` its HHmmss.
5. Trade through `OptionCommandAccessor` — EnterLong/ShortAtMarket, GoFlatAtMarket,
   choosing strikes with `GetOption`, `GetATMOptionPair`, `GetStrangleOptionPair`, premium
   filters and so on.
6. Get out by stop-loss, target, reversal, or the end-of-day **15:20 square-off**.

All strategies share the same engine, so their results are directly comparable. The
tracked family is written up on the [Strategies](strategies/index.md) page.

## Output files

| File | Contents |
|---|---|
| `OptionsCloseTradeDetails.csv` | One row per closed trade: instrument, entry/exit timestamps, prices, P&L. |
| `OptionsCloseTradeDetailsByDay.csv` | Total P&L per trading day. |
| `OptionsBTSummary_*.csv` | The engine's own run summary. |
| Console log | Equity curve + portfolio statistics (trades, win %, profit factor, max drawdown). |

## Everything else in the folder

Not every `.cs` file is a trading strategy. A fair number are tools for checking data or
the plumbing:

| File | Role |
|---|---|
| `GenCache.cs`, `TestX1.cs` | Data/cache checks — exercise the ATM and strangle access calls to prove the option data is complete. |
| `DataTest.cs` | Order-flow smoke test — shorts a straddle and squares it off immediately. |
| `QXTestData.cs` | Sandbox that evaluates a strategy expression/condition JSON and logs pass/fail without real trades. |
| `VixCalculation.cs`, `PivotOnly.cs`, `CPRandPCRAtATM.cs`, `MultipleIndicatorStrategy.cs`, `FetchingData.cs` | Study/logging tools — print VIX, pivots, PCR/CPR, indicator values or ATM data, never trade. |
| `Stocks_Program.cs`, `ProgramTS.cs` | Completely **commented-out** alternative entry points (CSV stock harness, parameter sweep). |
| `BacktestAnalytics.cs`, `TestResult.cs` | Analytics helpers that turn executor output into JSON reports. |
| `BreakReversalStrategy.cs` | A fully **commented-out** 3-candle long-side momentum strategy. |