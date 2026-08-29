# INTRA_STRADDLE — NifVolXV1.3

`NifVolXV1.3.cs` is a buy-side volatility play. It buys an ATM straddle when VIX is at or
above 15, VIX sits above its three-day average, and spot has hugged VWAP (within 15 points)
for eight bars running. Legs close at premium-% levels sized by VIX and days to expiry, with
a 12:30 close on ordinary days and 15:20 on expiry day. One caveat: both the "stop" and the
"target" compare against premium rising, which reads inverted for a long and is worth
verifying.