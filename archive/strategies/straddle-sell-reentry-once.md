# StraddleSell_ReentryOnce_ModifiedSL

`StraddleSell_ReentryOnce_ModifiedSL.cs` sells the call and put nearest ₹100 premium at
09:41. If a leg hits its 10% intra-bar stop, that leg may be shorted once more (max one
re-entry per side) when the option trades back near its reference level; the re-entry gets
the same 10% stop. Everything is squared off at 15:20.