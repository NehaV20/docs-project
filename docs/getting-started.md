# Getting Started — running your first backtest

This is the short version. It tells you how to build the thing, run a backtest, and read
what came out. If you'd rather understand the design than operate it, go through
[How this project works](project-overview.md) after this.

## What this is

A .NET Framework 4.7.2 console app. It replays historical NIFTY option data bar by bar,
applies one strategy's rules to those bars, simulates the trades, and writes them to CSV.
Nothing clever lives here on our side — the engine (`TSOptionsBTExecutor`), the strategy
base class and the indicators all come from the referenced QX.FinLib.dll. What we write is
the data layer, the strategies, and the main program that runs one of them. Before writing
a strategy, read the [QX.FinLib API Reference](qx-finlib-api.md) — it covers every member
the strategies use (orders, P&L/MTM, bars, indicators) and closes with a skeleton you can
copy.

## Where the data comes from

All market data comes from **Blitz's price API** — a plain HTTP service on an internal
server. The base URL sits in `BacktestingProgram.cs`:

```csharp
string apiBaseURL = "http://182.70.127.254:91";
```

The data layer (`OptionDataAccessorX2API.cs`) talks to two endpoints:

| Endpoint | Returns |
|---|---|
| `GET {baseURL}/getinstruments?symbol=nifty` | The available option instruments (NIFTY / BANKNIFTY / SENSEX / CRUDE). |
| `GET {baseURL}/getnsedatastream?...` | OHLCV rows for options / spot / futures, plus India VIX for spot. |

The accessor turns the CSV rows into `TimeDataSeries` at whatever bar compression the
strategy asks for (1/3/15-min etc.) and bar type (normal or **Heikin-Ashi**), and caches
the instrument names in a local SQLite file (`instrument.db`) so reruns skip the network
call.

!!! tip
    The data accessors are the only code that touches the network. If the API server ever
    moves, the only change is the `apiBaseURL` above.

## The five steps

### 1. Pick the strategy

Open `BacktestingProgram.cs` and change **line 64**:

```csharp
StrategyBase strategyBase = new StrategyCalculateV3();
```

Swap the class on that line to test something else, e.g. `new StrategyCalculateV2();`. Each
strategy class lives in a file named after it — the ones we currently track are on the
[Strategies](strategies/index.md) page.

### 2. Build

```powershell
& "C:\Program Files\Microsoft Visual Studio\18\Community\MSBuild\Current\Bin\MSBuild.exe" `
  "C:\QuantXpress\BackTesting\BackTestingProjectForKanulSir\BackTestingProject.csproj" `
  /t:Build /p:Configuration=Debug
```

Expect `Build succeeded. 0 Error(s)`.

### 3. Clear the way

A previous run keeps the exe and the result CSVs locked, and that aborts the next run with
an `IOException`. So kill the leftover process and remove the old CSVs first:

```powershell
taskkill /F /IM BackTestingProject.exe
Remove-Item .\OptionsCloseTradeDetails*.csv, .\OptionsBTSummary_*.csv, .\OptionsCloseTradeDetailsByDay.csv -Force
```

!!! warning
    Don't touch `bin/Debug/Cache/`. Those are the downloaded historical candles — delete
    them and the next run re-downloads everything, which is slow.

### 4. Run

```powershell
cd C:\QuantXpress\BackTesting\BackTestingProjectForKanulSir\bin\Debug
.\BackTestingProject.exe
```

The console prints the equity curve and, at the end, the portfolio statistics — win %,
profit factor, max drawdown and the rest.

### 5. Read the outputs

| File | Contents |
|---|---|
| `OptionsCloseTradeDetails.csv` | One row per closed trade: instrument, entry/exit timestamps, prices, P&L. |
| `OptionsCloseTradeDetailsByDay.csv` | Total P&L per trading day. |
| `OptionsBTSummary_*.csv` | The engine's full run summary (Net, Win%, PF, Max DD, per-trade list). |

## Where things live

- Strategy project: `C:\QuantXpress\BackTesting\BackTestingProjectForKanulSir` — the
  folder still carries the old name; the code, `.csproj` and `.sln` inside it are already
  the trimmed `BackTestingProject`. The actual folder rename is waiting on Visual Studio
  closing.
- Docs (this MkDocs project): `C:\QuantXpress\BackTesting\docs-project`

## Building the docs yourself

```powershell
cd C:\QuantXpress\BackTesting\docs-project
pip install -r requirements.txt
mkdocs serve
# open http://127.0.0.1:8000
```

The strategy write-ups live in `docs/strategies/`, one file per strategy.