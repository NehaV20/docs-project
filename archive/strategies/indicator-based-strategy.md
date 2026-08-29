# Indicator Based Strategy

`IndicatorBasedStrategyForSS.cs` sells an ATM straddle — plus OTM hedge legs, iron-condor
style — only after an RSI extreme snaps back: when the 3/5/15/30-minute RSI crosses back
above 10 from oversold, or below 90 from overbought. At most one entry per day and the close
is at EOD; the stop and profit logic is commented out, so exits are by time.