# OIStrategy_TarunSir

`OIStrategy_TarunSir.cs` trades open-interest ratios instead of prices. It reads CE/PE OI
for five OTM strikes on each side (plus one ITM) and sells that strike's OTM put when its
PCR (PE_OI / CE_OI) crosses up through 0.63, or the OTM call when the CPR crosses the same
level. Each leg is bought back when the ratio falls to 0.43 or below; there are no price
stops, and anything still open is closed and logged at 15:20.