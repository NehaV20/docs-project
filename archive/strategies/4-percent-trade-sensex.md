# _4Percent_Trade_StrategyTSSensex1

`_4Percent_Trade_StrategyTSSensex1.cs` is a restricted cousin of
[_4Percent_Trade_StrategyTS](4-percent-trade.md): it acts only on Thursdays and only when
days to expiry is zero, selling the two-leg straddle at 09:32 with premium levels of ₹70 and
₹120. The per-leg management is commented out, so the only active protection is the
portfolio hard SL/target; the close is at end of day.