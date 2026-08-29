# GenCache

`GenCache.cs` is a data-audit utility. Across the whole date range it runs ATM and strangle
lookups and places short/long orders that are flattened immediately, logging success or
failure of every data call so you can be sure the option data is complete before trusting a
backtest. It never holds a position.