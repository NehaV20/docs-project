# Simple Straddle with Combined SL

`CombinedSLStrategy.cs` sells a ~₹250-premium straddle at 09:16 and manages the pair's
combined premium instead of each leg alone. On a 10% combined stop it exits only the worse
leg, waits for it to re-enter short 10% below the exit, then watches a second, tighter 5%
combined stop that flattens both legs. EOD is the fallback square-off.