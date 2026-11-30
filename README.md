# econ3916-lab20-time-series

# Decomposing Economic Time Series

## Objective
I used FRED data to split U.S. retail sales into trend, seasonal and residual parts, test real GDP for stationarity, and look for structural breaks in GDP growth and Boston home prices.

## Methodology
- Pulled U.S. retail sales, not seasonally adjusted (RSXFSN, 322 months), and real GDP (GDPC1, from 1990) with `fredapi`.
- Ran a classical multiplicative decomposition of retail sales with `seasonal_decompose` (period 12).
- Ran STL on log retail sales with `robust=True`, so outliers are downweighted, and compared its residual spread with the classical one.
- Tested GDP for stationarity with ADF and KPSS and read the results with the 2x2 decision table. I then took the first difference of GDP with `.diff()` and ran both tests again.
- Ran PELT (`ruptures`, `rbf` cost, penalty 1) on quarterly GDP growth in percent to find structural breaks. I also reran it at penalties of 0.5 and 2.
- Wrote `seasonal_index()` with pandas, using a centred 12-month rolling mean for the trend, the ratio of the series to its trend, and the mean ratio for each calendar month rescaled to average 1. It matched `seasonal_decompose`.
- Bonus: ran STL on log Boston Case-Shiller home prices (BOXRHTNSA, not seasonally adjusted) and PELT on its monthly growth (`rbf` cost, penalty 2).

## Key Findings
- **Seasonality in retail sales:** The December seasonal factor was 1.1465, so a typical December runs about 14.65% above trend. The lowest month was February, at 0.8885.
- **STL vs. classical:** The STL residual standard deviation was 0.0236 (log scale), against 0.0204 for classical. STL's seasonal pattern changes from year to year, while classical repeats the same twelve factors. The December peak shrinks over time in STL. The STL spike in 2020 is larger because `robust=True` keeps COVID out of the trend, so the shock stays in the residual.
- **Stationarity:** GDP in levels was non-stationary (difference it). After first-differencing, the 2x2 table said stationary (model it as it is). The differenced series sits around a stable mean and pulls back to it after each swing.
- **Structural breaks in GDP growth:** PELT found four breaks, at 1991-04-01, 2000-01-01, 2020-01-01 and 2021-04-01 (each date is the last quarter before the change). The 1991 break matches the end of the early-1990s recession. The 2020 and 2021 breaks bracket the COVID-19 collapse and recovery. I could not tie the 2000 break to a specific event.
- **Penalty trade-off:** At a penalty of 0.5 PELT found 14 breaks, including the 2008 recession, but many looked like noise. At 2 it found none. The penalty trades sensitivity against false alarms.
- **seasonal_index():** December's factor was 1.1637 in 2000-2009 and 1.1274 in 2015-2024, so the holiday peak got smaller.
- **Boston home prices (bonus):** The STL trend accelerates after 2020. I think the main drivers were low mortgage rates, a chronic housing shortage, and a lock-in effect after rates rose in 2022. The 2020 pandemic disrupted the trend more by size,
