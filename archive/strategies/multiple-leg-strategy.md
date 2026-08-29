# Multiple Leg Strategy

`MultipleLegStrategy.cs` sells call/put pairs at scheduled points in the day, choosing the
strikes whose premium is near a target. Of the scheduled triggers only the 09:25 "premium
near ₹300" entry is switched on. Every leg is managed with its own percentage stop and the
survivors close at 15:20.