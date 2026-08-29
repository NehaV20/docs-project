# Dynamic Rolling Straddle V1 — Price_Chasing_StraddleV1

`Price_Chasing_StraddleV1.cs` sells the ATM±50 straddle pair at the open and rolls both
straddles together each time spot crosses a held strike, shifting the pair 50 points in the
direction of the move. It also quits for the day once cumulative P&L passes ₹2000, and
always squares off by 15:20.