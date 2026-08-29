# QX.FinLib API Reference

QX.FinLib is the library the backtests run on. As a strategy writer you never touch files
or the network — everything goes through this API. Below are the exact members actually
used in this repository, grouped by what they do.

Two objects matter to every strategy:

1. the base-class members that come with `StrategyBase` (`TimeDataSeries`, `CurrentIndex`,
   `GetIndicator`, …), and
2. `OptionCommandAccessor`, the object you place orders through.

## Strategy lifecycle (base class `StrategyBase`)

Your class derives from `StrategyBase`. The engine calls it in order:

| Member | When / what it does |
|---|---|
| `[StrategyAttribute("{GUID}", "InternalName", "Display Name", "Author")]` | Class attribute — registers the strategy so the engine can identify it. |
| `[Parameter("Name", Description=..., DefaultValue=...)]` on a field | Declares a tunable input (compression, times, periods, …). |
| `protected override void Initialize()` | Optional — one-off setup (fetch extra data, e.g. VIX). |
| `protected override void OnStateChanged()` | Fires when the run becomes active — **set up series and indicators here**. |
| `public override void ProcessStrategy()` | **The main loop — called once per underlying bar.** |
| `TimeDataSeries` | The base 1-minute bar series for the whole test. |
| `TimeDataSeries[CurrentIndex]` | The bar currently being processed. |
| `CurrentIndex` | Index of the current bar. |
| `TimeNum(CurrentIndex)` | The current bar's time as an int — `091500` = 09:15. |
| `AddTimeDataSeries("3Min", 3)` | Registers a bar series compressed to N minutes for this strategy. |
| `GetIndicator("BB", series)` | Builds an indicator on a series (see [Indicators](#indicators)). |
| `StrategyState` / `StrategyState.ActiveMode` | Lets you know the run is live. |
| `OptionCommandAccessor` | The object used for everything trade-related. |

## Placing orders — `OptionCommandAccessor`

| Method | What it does |
|---|---|
| `EnterShortAtMarket(option, qty, tag)` | **Sell** an option (collect premium — the normal "option seller" trade). |
| `EnterLongAtMarket(option, qty, tag)` | **Buy** an option. |
| `IncreaseShortAtMarket(option, qty, tag)` | Sell **more** of an option already held short (add-to-position). |
| `GoFlatAtMarket(option, reason)` | **Close one option's** entire position. |
| `GoFlatAtMarket(option, price, reason)` | Same, with an explicit exit price (e.g. a stop level). |
| `SetPositionAtMarket(...)` | Absolute-position helper (only used in commented code here). |

`qty` is the number of **lots** (NIFTY lot = 65). `tag` is a label that appears in the
trade log.

!!! tip
    For options: **EnterShort = you want the premium to fall** (price decay, theta);
    **EnterLong = you want the premium to rise** (directional move).

## Picking which option to trade

| Method | What it returns |
|---|---|
| `GetOption(OptionType.CE, price, atDateTime, strikeOffset)` | The CE/PE at/nearest a strike; `strikeOffset` = `0` (ATM), `1` (OTM), `-1` (ITM). |
| `GetOptionFromStrikePrice(OptionType.CE, strike, atDateTime)` | The option at an exact strike. |
| `GetOptionByPremium(OptionType.PE, targetPremium, band, out actual)` | The option whose premium is near a ₹ target. |
| `GetNearestPremuimOption(OptionType, targetPremium, band, out actual)` | Same idea (nearest premium). |
| `GetATMOptionPair(spot, atDateTime, offset, out call, out put)` | Both ATM strikes at once. |
| `GetStraddleOptionPair(spot, atDateTime, offset, out ce, out pe)` | Both legs of a straddle at once. |
| `GetOptionsInstrumentInfoAccessor()` | Backwards-compatible lookups (also exposes ATM / strangle pair helpers). |
| `GetDaysToExpiry(option)` | Days left to expiry (0 = zero-DTE). |

`OptionType` is `CE` (call) or `PE` (put).

## Reading prices & positions

| Method | What it returns |
|---|---|
| `GetOptionsBarDataAtCurrentTime(option)` | The option's current bar (`IBarData`), latest values. |
| `GetOptionsBarDataAtCurrentIndex(option)` | The option's bar at the current index (older call). |
| `GetOptionsEntryPrice(option)` | The premium your position was filled at. |
| `GetOptionsOpenPositionCollection()` | Collection of all still-open option positions (use `.Count`). |
| `GetOpenPositionPAndL()` | **P&L of currently open positions** (in points). |
| `GetTodaysMTM()` | Today's **mark-to-market** P&L (realised + open). |
| `Log("...")` | Write a line to the run log (also prints `Console.WriteLine` in places). |

!!! note "P&L units"
    P&L is reported in **points**. Money = points × lot size (65) × multiplier. The executor
    is configured here with `ContractMultiplier = 1`, so a −₹6000 daily cap means −₹6000.

## Bars

What every bar (underlying or option) exposes:

| Member | Meaning |
|---|---|
| `DateTimeDT` | Bar timestamp (date + time). |
| `Open` / `High` / `Low` / `Close` | OHLC prices. |
| `Volume` | Traded volume. |
| `OI` | Open interest (options). |
| `ToString()` | Prints the whole bar — handy for `Log($"BarData: {bar}")`. |

## Series & compression — `TimeDataSeries`

- `TimeDataSeries[i]` — indexed access to bars; `.Count` — number of bars.
- `TimeDataSeries.CurrentIndex` — the series' own current bar index. The common pattern in
  this repo is to use the *compressed* series for logic but the *base* series index for
  time checks:

  ```csharp
  IBarData bar3Min = _timeDataSeries3MinBar[_timeDataSeries.CurrentIndex]; // latest 3-min bar
  ```
- `TimeDataSeries.GetMinutesBarCompression(minutes, BarType)` — **static**; returns a
  compressed view of a series at a larger timeframe (no new data needed).
- `BarType.CandleStick` / `BarType.HeikinAshi` — the bar style; the main strategies run on
  **3-minute Heikin-Ashi** views.
- `AddBarData(dt, open, high, low, close, volume[, oi])` — used by the data layer to fill a
  series (not something strategies normally call).

## Indicators

Indicators are created with `GetIndicator(name, sourceSeries)`, configured with
`SetFieldValue(...)`, and read with a *band* value or a datetime value.

**Names used in this repo:** `BB`, `Supertrend`, `LR`, `EMA`, `RSI`, `ATR`, `MACD`, `VWAP`,
`WMA`, `SMA`.

**Configuration fields (`SetFieldValue`):**

| Field | Applies to |
|---|---|
| `LengthPeriod` | Most indicators (BB / Supertrend / LR / RSI / EMA / SMA / ATR / WMA). |
| `StdDev` | Bollinger Bands. |
| `Multiplier` | Supertrend (ATR multiplier). |
| `UpperDeviation` / `LowerDeviation` | Linear Regression channels. |

**Reading values:**

```csharp
// multi-band indicators → GetBandValue(bandName, index)
double bbUpper = _bbIndicator.GetBandValue("UpperBand", CurrentIndex);
double bbLower = _bbIndicator.GetBandValue("LowerBand", CurrentIndex);
double bbMid   = _bbIndicator.GetBandValue("BB", CurrentIndex);
double st      = _superTrendIndicator.GetBandValue("SuperTrend", CurrentIndex);
double lrVal   = _lrIndicator.GetBandValue("LR", CurrentIndex);
double lrUp    = _lrIndicator.GetBandValue("LRUpperChannel", CurrentIndex);
double lrLo    = _lrIndicator.GetBandValue("LRLowerChannel", CurrentIndex);

// single-value indicators → GetIndicatorValueAtDateTime(barTime)
double rsi  = _rsiIndicator.GetIndicatorValueAtDateTime(bar.DateTimeDT);
double vwap = _vwapIndicator.GetIndicatorValueAtDateTime(bar.DateTimeDT);
```

Indicators can also be **chained** — e.g. `GetIndicator("RSI", _ema3Min)` computes the RSI
of the EMA series (used by `IndicatorBasedStrategyForSS.cs`).

## Reading results after the run — `TSOptionsBTExecutor`

`BacktestingProgram.cs` holds the executor after `Run()` finishes:

| Member | What it returns |
|---|---|
| `tsOptionsBTExecutor.CloseTradeDetails` | List of `CloseTradeDetail` — one per closed trade: `SymbolName`, `EntryPrice`, `ExitPrice`, `EnterTradeDate`, `ExitTradeDate`, `ProfitLoss`. |
| `tsOptionsBTExecutor.GetEquityDataSeries()` | Equity curve items (`EquityPrice`, `SignalName`). |
| `tsOptionsBTExecutor.GetPortfolioTradeStatisitcs().GetTradeStatistics()` | `Dictionary<string, double>` — win %, profit factor, max drawdown, etc. |
| `tsOptionsBTExecutor.Log("...")` | Same logging as above. |
| `tsOptionsBTExecutor.EnableLog` | Toggle the verbose log. |

Executor config used here (`StrategyConfigData`): `InitialCapital = 50000`,
`PyramidingType.Disallow`, max 1 position, `StopLossTriggerPoint.High_Low_Bar`,
`OrderExecution.CurrentBar_Close` (your decisions on bar *N* fill at bar *N*'s close).

## Other QX.FinLib types used by the program & data layer

These are not strategy-facing, but appear in `BacktestingProgram.cs` and the data accessors:

| Type / member | Where / what it does |
|---|---|
| `HistDataCacheManager.Instance.EnableCaching = true` | Turns on the on-disk historical data cache (the `bin/Debug/Cache` folder). With it, downloaded candles are reused on later runs. |
| `EquityInstrument(segment, segmentId, symbol, altSymbol, series, lotSize, tickSize)` | Wraps the traded underlying (NIFTY, lot 65) and is passed to the executor. |
| `InstrumentBase.CreateOptionsInstrumentFromName(segment, name, lotSize, tickSize)` | Builds an `OptionsInstrument` from an option's symbol string — how the data layer creates the option objects for every strike. |
| `OptionsInstrument` | The handle for one option (CE/PE at a strike/expiry); what you pass to orders and data reads. |
| `IBarData` | The bar interface — see [Bars](#bars). |
| `IndicatorBase` | The base class of every indicator returned by `GetIndicator(...)`. |

## A minimal strategy skeleton

```csharp
using QX.FinLib.Common;
using QX.FinLib.Data;
using QX.FinLib.Data.TI;
using QX.FinLib.Instrument;
using QX.FinLib.TS.Strategy;

namespace BackTestingProject
{
    [StrategyAttribute("{11111111-1111-1111-1111-111111111111}",
        "MyFirstStrategy", "My First Strategy", "Neha")]
    internal class MyFirstStrategy : StrategyBase
    {
        [Parameter("Compression", Description = "Minute Compression", DefaultValue = 3)]
        private int Compression = 3;

        private TimeDataSeries _series3Min;
        private IndicatorBase _bb;

        protected override void OnStateChanged()
        {
            if (StrategyState == StrategyState.ActiveMode)
            {
                _series3Min = AddTimeDataSeries("3Min", Compression);
                _bb = GetIndicator("BB",
                    TimeDataSeries.GetMinutesBarCompression(Compression * 60, BarType.HeikinAshi));
                _bb.SetFieldValue("LengthPeriod", 20);
                _bb.SetFieldValue("StdDev", 2.0);
            }
        }

        public override void ProcessStrategy()
        {
            IBarData bar = TimeDataSeries[CurrentIndex];
            int time = TimeNum(CurrentIndex);

            double lower = _bb.GetBandValue("LowerBand", CurrentIndex);
            if (bar.Close < lower && time < 152000)
            {
                OptionsInstrument put =
                    OptionCommandAccessor.GetOption(OptionType.PE, bar.Close, bar.DateTimeDT, 0);
                OptionCommandAccessor.EnterShortAtMarket(put, 1, "SELL PE below BB");
            }
        }
    }
}
```

To run it, change `new StrategyCalculateV3()` to `new MyFirstStrategy()` in
`BacktestingProgram.cs` (line 64), then [build and run](getting-started.md).