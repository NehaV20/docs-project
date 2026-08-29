# MultipleTradeBasedOnUnderlyingStrikeMovement

`MultipleTradeBasedOnUnderlyingStrikeMovement.cs` re-enters as the market moves: every time
spot travels 50 points from the last fill, another ~₹100-premium straddle is sold, so short
straddles pile up through the day (adding to the same strike if one is already open). Legs
start with a 30% stop, move to breakeven at −25%, and book profit at −40%. All close at
15:20.