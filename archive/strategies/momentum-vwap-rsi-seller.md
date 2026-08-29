# Momentum VWAP-RSI Option Seller

`Momentum_VWAP-RSI_Option_Seller.cs` sells premium off RSI, VWAP and volume after 09:30.
Neutral RSI (40–60) produces a short straddle; RSI below 40 with the price under VWAP on
high volume shorts a call, and RSI above 60 shorts a put, flipping sides as RSI crosses.
Legs exit on fresh day highs or lows with extreme RSI or heavy volume, and the whole book
closes at EOD. The explicit stop is commented out.