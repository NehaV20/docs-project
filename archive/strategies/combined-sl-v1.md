# CombinedSLStrategyV1

`CombinedSLStrategyV1.cs` is the same combined-stop routine — sell at 09:16, exit the worse
leg on a 10% combined stop, re-enter it 10% lower, then watch a 5% combined stop — with two
changes: the final stop closes only the losing leg rather than both, and a daily circuit
breaker flattens everything if realised plus open P&L sits at or below −₹6000.