# Strategies we're tracking

Four pages live here, one per file, covering the current family. I've kept the write-ups
to what each strategy does and why, not how it performed — the CSVs regenerate on every
run, so results have no place in the docs.

The three share the same base: 3-minute Heikin-Ashi candles, Bollinger Bands (20, 2σ),
Supertrend (ATR 10, ×2) and a Linear Regression channel (20, 2σ), one position at a time,
and a 15:20 square-off to end the day.

- [V1 — StrategyCalculate](v1.md): the original. The candles pick a daily direction, a
  stored candle level becomes the stop, and the stop trails behind strong candles.
- [V2 — StrategyCalculateV2](v2.md): same idea with two fixes I wanted after looking at
  V1's trades — no fresh entries after 15:14, and a re-entry only once the stop has already
  trailed.
- [V3 — StrategyCalculateV3](v3.md): V2's timing and re-entry rules with the position
  flipped over to the buy side.
- [V4 — StrategyCalculateV4](v4.md): V2 plus a suite of standalone entry signals (C1–C9,
  C14), better-price re-entry, an extension re-entry after a trailing stop, and a 2R profit
  target.

The other strategy files in the project folder stay in the codebase, but for now these
four are the documented ones. The [runner guide](../getting-started.md) explains how to
compile and run a backtest and read the output.