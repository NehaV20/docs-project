# _4Percent_Trade_StrategyTS

`4Percent_Trade StrategyTS.cs` is the most complete day-system in the folder. At 09:32 it
sells a call/put pair at two premium levels (P1 and P2) with sizing that adapts to the day
of the week — Thursdays are skipped, Tuesdays double up. Each leg gets a percentage stop, a
financial target and (on Tuesdays) a trailing stop, while a portfolio backstop adds hard and
trailing SL/target levels plus bounded re-entry. The day ends with a square-off.