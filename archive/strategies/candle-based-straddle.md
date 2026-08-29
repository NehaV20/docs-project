# Red Call Green Put Straddle

`CandleBasedStraddle.cs` trades the colour and range of the 3-minute candles. After a
high-volume bar (volume ≥ 150k) sets a reference range, the next candle decides the trade: a
body that stays inside the range sells both sides; a red close below the range sells only
the call; a green close above it sells only the put. Each leg is stopped intra-bar, with the
15:20 close as the safety net.