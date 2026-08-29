# Straddle_Overnight — NiftyMondayStraddle

`NiftyMondayStraddle.cs` is the one overnight strategy. At 15:15 on the day before expiry it
sells an ATM straddle and holds it overnight. On expiry morning it either closes the pair if
the combined premium has eased or reverses into the losing leg, then force-flattens each
leg. As a safety net, if the account drops below −₹15000 it sells a ~₹50 call into a
lower-high breakdown the next day, with its own 100% stop and 15:29 close.