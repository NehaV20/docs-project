# DataTest

`DataTest.cs` is a plumbing test that happens to look like a strategy: it enters a short ATM
straddle on the first bar and squares it off on the very next one, proving that order and
option-data flow works end to end. Treat it as a smoke test, not a trade idea.