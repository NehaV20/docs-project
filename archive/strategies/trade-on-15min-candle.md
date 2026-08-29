# TradeOn15MinCandleStrategy

`TradeOn15MinCandleStrategy.cs` sells one option per side from the 15-minute candles. If
the first candle of the day shows enough volume (≥ 5 lakh), a green candle shorts the put
and a red candle shorts the call, with the stop at the candle's low/high plus a 20-point
buffer. It then adds continuation legs in the same direction, and reverses everything on an
opposite-colour candle with heavy volume; a per-leg stop, a reversal stop and a 15:00 cutoff
keep the risk bounded.