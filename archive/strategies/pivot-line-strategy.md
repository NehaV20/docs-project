# PivotLine Strategy

`StrategyBasedOnPivotLine.cs` trades the classic pivot (H + L + C) / 3. When today's pivot
sits above the previous one and a green 30-minute candle closes above it, it sells a ~₹200
put; the mirrored setup sells a call. The stop is the signal bar's low for puts and its
high for calls, with a retry after an opposite-colour candle. Positions close at 15:20.