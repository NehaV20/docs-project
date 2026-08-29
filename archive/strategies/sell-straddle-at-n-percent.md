# SellStraddleAtNPercentSpotPrice

`SellStraddleAtNPercentSpotPrice.cs` sells the strike on each side whose premium is closest
to 1% of the spot price (band of ₹50). It enters at 09:16 and gives each leg a stop of 50%
above its entry premium — no target, no re-entry, everything flat by 15:20. The idea is to
anchor the chosen strikes to the underlying's price level while still going for theta.