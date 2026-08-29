# ATM_PCR_CPR_ONLY

`CPRandPCRAtATM.cs` never trades. On every completed 3-minute bar it reads the ATM CE/PE
open interest from MySQL and logs the ATM put/call ratio (PCR) and call/put ratio (CPR),
plus the same ratios across the ATM±4 strikes and their drift from the previous close and
today's open. It exists to study whether these ratios carry signal.