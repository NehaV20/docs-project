# Dynamic Rolling Straddle — Price_Chasing

`Price_Chasing _Straddle.cs` starts at 09:16 by selling two straddles, one five strikes
below ATM and one five strikes above. Whenever spot crosses one of those outer strikes the
whole set is squared and re-sold around the new ATM — chasing the money as it moves. No
stops or targets; everything closes at 15:20.