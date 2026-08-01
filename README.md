# Analysis of Indian Rupees to USD Spot Exchange Rate

A time-series analysis of the USD/INR exchange rate from 1973 to 2022, exploring long-term trend and cyclical behavior using classical time-series decomposition techniques.

## Overview

This project studies how the Indian Rupee has moved against the US Dollar over nearly five decades. Foreign exchange rates are shaped by interest rates, economic stability, geopolitical events, and market sentiment — making USD/INR a rich subject for time-series analysis.

Monthly average exchange rate data was aggregated into yearly averages to better capture both the long-term trend and cyclical patterns.

## Data Source

- **Series:** Indian Rupees to U.S. Dollar Spot Exchange Rate (DEXINUS)
- **Provider:** Board of Governors of the Federal Reserve System (US), via FRED, Federal Reserve Bank of St. Louis
- **Link:** https://fred.stlouisfed.org/series/DEXINUS
- **Period:** 1973–2022 (monthly data, aggregated to annual averages)

## Methodology

A time series can be decomposed into three components: **trend**, **seasonal/oscillatory**, and **residual/irregular**. This project focuses on trend and oscillatory components (seasonal component was excluded, as forex is driven by business-cycle phases rather than seasonal/monthly changes).

### 1. Trend Component Analysis

Three curve-fitting methods were tested to identify the long-term trend:

| Method | Description |
|---|---|
| **Exponential Curve Fitting** | Fit `y_t = a·b^t` after observing that first differences of log-transformed values changed by a constant percentage |
| **Polynomial Fitting** | Degree determined via the variate difference method (k=5, degree = k−1 = 4); a 4th-degree polynomial was fitted |
| **Spencer's 15-Point Moving Average** | A 15-term weighted moving average used to smooth and extract the trend |

Via visual inspection, **Spencer's 15-point method** best captured the secular trend and was selected as the best-fit model.

### 2. Oscillatory Component Analysis

Using the detrended series (from Spencer's 15-point method), harmonic analysis was performed:
- Intensity functions were computed for 7 trial periods and plotted as a periodogram.
- The periodogram peaked at **λ = 7.2**, with secondary peaks at **λ = 9** and **λ = 5.14**.
- These three wavelengths were used to compute the cyclical component via harmonic regression:
  C_t = ȳ + (2/N)(Σ y_j cos(2πj/λ)) cos(2πt/λ) + (2/N)(Σ y_j sin(2πj/λ)) sin(2πt/λ)
## Key Findings

- The time series was decomposed into **two components** — trend and cyclical — with the seasonal component excluded.
- The **random component** was found to nullify itself over the time frame, as shocks occur in both positive and negative directions.
- **Spencer's 15-point method** best fit the trend, revealing a consistently increasing curve — indicating the Indian Rupee has **depreciated** against the USD over the years.
- This depreciation is linked to:
  - India's persistently high trade deficit (~$26.72 billion as of September 2022), with a weaker currency helping boost exports
  - The need to attract higher FDI/FPI, since a depreciated INR makes Indian assets more attractive to foreign investors
- The **cyclical component** highlighted a sharp depreciation of the INR in the 1990s, tied to the Balance of Payments crisis of the late 1980s, which triggered economic liberalization and intentional currency devaluation.
- Notably, the 1990s dip should **not** be confused with a classical business-cycle downturn — that period was actually marked by high FDI, FPI, and strong economic growth. The forex cyclical component responds to the business cycle but isn't a direct mirror of it.
