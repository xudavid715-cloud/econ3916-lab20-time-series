Decomposing Economic Time Series

Objective

I studied how seasonal patterns, longer-term trends, and sudden shocks show up in U.S. retail sales, real GDP, and Boston home prices.

Methodology

I downloaded monthly retail sales (RSXFSN), quarterly real GDP (GDPC1), and the monthly Boston home price index (BOXRHTNSA) from FRED’s public CSVs.

I compared classical multiplicative decomposition with robust STL on log retail sales. I also rebuilt the classical seasonal factors in pandas using a centered moving average and monthly sales-to-trend ratios.

I ran ADF and KPSS tests on GDP levels and quarterly dollar changes. I then applied PELT with an RBF cost to quarterly percentage growth and varied the penalty.

I used robust STL on the log Boston index and PELT on its monthly percentage growth.

Key findings

Across 322 months of retail sales, December had the highest seasonal factor (1.1465) and February had the lowest (0.8885). My pandas function matched the classical decomposition. December’s factor fell from 1.1637 in 2000–2009 to 1.1274 in 2015–2024, so a single December factor hides how the holiday peak weakened. The residual standard deviation was 0.0236 for robust STL on the log scale and 0.0204 for classical decomposition on the ratio scale.

The stationarity tests pointed to nonstationarity in GDP levels and stationarity after first-differencing. With a penalty of 1, PELT marked four boundaries in quarterly growth: 1991-04-01, 2000-01-01, 2020-01-01, and 2021-04-01. Lowering the penalty to 0.5 produced 14 breaks, while raising it to 2 produced none.

Boston home prices climbed faster after 2020. The largest absolute log residual in the pandemic comparison was 0.0439, compared with 0.0315 during the earlier housing downturn.
