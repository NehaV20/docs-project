# BreakReversalStrategy

`BreakReversalStrategy.cs` is entirely commented out, so this is a record of intent rather
than a live strategy. It was a 5-minute momentum pattern that bought an option on a
three-candle structure — touch the previous day's high/low or SMA, break it, then confirm — a
long call on an upside break and a long put on a downside one. Exits were a per-leg stop or
a profit target of three times the option's bar range.