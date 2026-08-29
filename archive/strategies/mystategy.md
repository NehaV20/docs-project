# MY_S_STRADDLE

`mystategy.cs` is a minimal early experiment. On the first bar it sells a fixed-strike
23900 call and put, one lot each. A WMA indicator is defined but never used, and the
per-leg stops are commented out, so the pair simply runs untouched until the 15:20
square-off. It is handy mainly as the simplest possible seller for sanity-checking the
plumbing.