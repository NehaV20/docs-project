# Straddle Sell SL And Target

`StraddleSell_SLAndTarget.cs` sells an ATM straddle at 09:17 and manages the two legs
independently. Whichever triggers first wins: a 10% stop (premium up 10%) or a 10% target
(premium down 10%). Thursdays are skipped and there is no re-entry, so the book is flat by
15:20.