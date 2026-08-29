# NIFTY Options Strategy

## About this project

This is a small backtester I keep for NIFTY index options. It's a .NET Framework 4.7.2
console app that takes historical 1-minute data, replays it bar by bar, lets a strategy
place its buy and sell orders on those bars, simulates the option trades, and writes the
result out to CSV files.

The market machinery comes from Blitz's QX.FinLib library. The executor, the strategy base
class and the indicators all live in a referenced DLL; what this repository actually holds
is the main program, the data layer (a price API plus a local SQLite cache) and the
strategy files themselves.

I only actively track a small set of strategies at a time rather than the whole pile.
Right now that set is the **V1 / V2 / V3** family: 3-minute Heikin-Ashi candles with
Bollinger Bands, Supertrend and a Linear Regression channel, a daily direction picked from
the candles, and a put or call sold (or, in V3, bought) accordingly. The folder still holds
the ~40 experiments I went through along the way — straddle sellers, rolling straddles,
OI/PCR ideas, pivot and VIX plays, indicator combos — but only the tracked family is
written up here.

Start with one of these:

- [How this project works](project-overview.md) — the data flow, the engine, how
  strategies are written, and what gets produced.
- [Strategies](strategies/index.md) — step-by-step notes on V1, V2 and V3.
- [Getting started](getting-started.md) — the API we use and how to build and run a
  backtest.

## Project layout

```
BackTestingProject/
├── BacktestingProgram.cs        # entry point: backtest window + which strategy runs
├── StrategyCalculate.cs         # V1 - sell the put on a bullish day, the call on a bearish one
├── StrategyCalculateV2.cs       # V2 - V1 + trail-only re-entry + no fresh entries after 15:14
├── StrategyCalculateV3.cs       # V3 - experimental buy-side variants
├── OptionDataAccessorX2API.cs   # data layer: price API + SQLite cache -> TimeDataSeries
├── <~40 more strategy files>    # documented: only the V1/V2/V3 family
├── BackTestingProject.csproj
└── bin/Debug/                   # build output + OptionsCloseTradeDetails*.csv
```

The MkDocs documentation itself lives in the sibling folder
`C:\QuantXpress\BackTesting\docs-project\`.