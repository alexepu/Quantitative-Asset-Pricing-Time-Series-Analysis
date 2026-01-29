# Quantitative Asset Pricing & Time Series Analysis

## Overview
This project implements a rigorous **quantitative analysis pipeline** for financial markets, focusing on the **FTSE 100** and **S&P 500** indices. It automates the retrieval of real-world financial data to perform advanced statistical testing, risk modeling, and volatility analysis using Python's econometric libraries.

## Core Analysis Modules
The project is structured into four main analytical stages, moving from raw data to complex econometric modeling:

- **Automated Data Pipeline:** Scripts to fetch, clean, and synchronize daily historical data for indices and individual assets using the `yfinance` API.
- **Descriptive & Distributional Analysis:** Computation of log returns and statistical moments (Skewness, Kurtosis), utilizing the **Jarque-Bera test** to challenge the normality assumption of market returns.
- **Asset Pricing Models (CAPM):** Application of the **Capital Asset Pricing Model** to calculate Beta (systematic risk) and Jensen’s Alpha (performance) for key FTSE 100 constituents (e.g., Shell, HSBC, AstraZeneca).
- **Time Series Econometrics:**
  - **Stationarity:** Augmented Dickey-Fuller (ADF) testing for unit roots in prices and returns.
  - **Market Efficiency:** SACF/SPACF analysis to test the Random Walk Hypothesis.
  - **Cointegration:** Engle-Granger tests to investigate long-run equilibrium between global indices.
  - **Volatility Clustering:** Lagrange Multiplier tests to detect ARCH effects, laying the groundwork for GARCH modeling.

## Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, SciPy, Statsmodels, Matplotlib, yfinance
- **Data Source:** Yahoo Finance (Real-time/Historical Data)
