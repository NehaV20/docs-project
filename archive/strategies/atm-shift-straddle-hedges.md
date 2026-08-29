# ATM_Shift_Straddle_With_Hedges

`ATM_Shift_Straddle_With_Hedges.cs` sells the ATM straddle at the open and re-homes it: once
spot moves 100 points from the last ATM strike, the two short legs are closed and re-sold at
the new ATM (the intended long hedge legs are commented out). Each leg carries an individual
stop when its premium rises 10% above entry. Flat by 15:20.