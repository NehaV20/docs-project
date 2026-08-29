# Straddle_ReEntryV1

`Straddle_ReEntryV1.cs` sells the ₹100-premium call/put at 09:20, one lot each. If a leg
stops out at 10%, it is sold again once — this time for three lots — when price trades back
at or under the original entry. From that point a combined 20% stop on the re-entered
premium flattens both legs together; otherwise the day ends at the 15:20 close.