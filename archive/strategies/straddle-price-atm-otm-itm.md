# StraddlePriceATM_OTM_ITM

`StraddlePriceATM_OTM_ITM.cs` enters three straddles at once — ATM, one OTM and one ITM
(strike offsets 0, −1 and +1), one lot each — and simply holds them until the 15:20 close
with no stop or target. Its purpose is to see how moneyness alone changes the outcome.