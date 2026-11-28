# Decomposing Economic Time Series

## Objective

I used time-series decomposition, stationarity tests, and structural-break detection to study patterns in U.S. retail sales and real GDP.

## Methodology

- Pulled 332 months of retail-sales data and quarterly real GDP from FRED
- Applied classical multiplicative and robust STL decompositions
- Tested GDP stationarity using ADF and KPSS
- First-differenced GDP to make it stationary
- Detected structural breaks in GDP growth using PELT
- Rebuilt classical seasonal factors with pandas

## Key Findings

December had the highest retail-sales seasonal factor at 1.1465, meaning sales were about 14.65% above trend. February had the lowest factor at 0.8885.

The classical residual standard deviation was 0.0204, compared with 0.0236 for robust STL. ADF and KPSS classified GDP in levels as non-stationary and its first difference as stationary.

Using the RBF cost model with a penalty of 1, PELT identified structural breaks near April 1991, January 2000, January 2020, and April 2021.

My `seasonal_index()` function reproduced the classical factors. December’s factor decreased from 1.1637 in 2000–2009 to 1.1274 in 2015–
