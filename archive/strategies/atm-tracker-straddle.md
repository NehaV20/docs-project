# ATM Tracker Straddle

`ATM_Tracker_Straddle.cs` simply sells the ATM straddle whenever it is flat, starting at the
open. If the ATM strike moves one full strike away and spot breaks past the held one, the
old pair is closed and the new ATM straddle is sold in its place. No stops or targets; flat
by 15:20.