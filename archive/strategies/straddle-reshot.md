# StraddleReShot

`StraddleReShot.cs` sells up to two ATM straddles (first entry 09:20 at three lots). Each
straddle is watched as a pair: if the combined premium climbs 20% above entry, the leg that
moved the most is closed while the other stays on, and a half-closed straddle opens a fresh
one — the "re-shot". The book is always flat by 15:20.