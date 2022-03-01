CO2 PPM annual formula:
-----------------------

Important constants:

Yearly, 9-9.5 ppm of CO2 are added to the atmosphere
Yearly, 7 ppm of CO2 are removed from the atmosphere
Net change in ppm of CO2: 2-2.5 ppm

9.5 ppm = CO2PPM addition
7 ppm = CarbonSink
2.5 ppm = CarbonDelta (avg)

Simulation takes the high number in all cases.

AnnualIncrease = (NaturalCO2 - IndustryCO2) + [(2 * IndustryCO2) * (1 - CCUS%)]
YearC02PPM += Annual Increase - CarbonSink +?(FireCO2PPM)

This equation allows us to calculate CO2 reduction up to twice the current deficit of CO2 being displaced in the atmosphere.

0% <-------------- 50% -----------------> 100%
+2.5 ppm CO2  carbon neutral      -2.5 ppm CO2




CCUS Implementation Cost:
-------------------------

Important constants:

43 billion tons of CO2 added to atmosphere in 2017
9-9.5 ppm of CO2 added to atmosphere
Air CCUS costs: $230 per ton

How many billion tons of CO2 = one ppm?
43 * 10^9 / 9.5 ppm = 4.526 billion tons of CO2 per CO2 PPM.

How much does it cost to clean 1 PPM of CO2 with Air CCUS?

$230 * 4.526 * 10^9 = $1,040.98 * 10^9 per 1 PPM

For the high-balled 2.5 ppm for CO2 net-zero:
Cost for CO2NetZero = $2,602.45 * 10^9

Thus, Annual cost can be calculated as follows:

AnnualCost = CCUS% * (2,602.45 * 2 * 10^9)      *

* may require additional limiting factors to function properly.