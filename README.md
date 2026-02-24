# Market Risk Analysis: VaR, ES, and Copula Modeling

This repository contains a quantitative risk management framework for measuring and backtesting market risk. The project covers the full pipeline from automated data ingestion and stylized fact analysis to advanced multivariate dependency modeling using Copulas.

## 📌 Project Overview

The project implements a robust engine to calculate and validate **Value-at-Risk (VaR)** and **Expected Shortfall (ES)**. By fetching live historical data, the model evaluates how different distributional assumptions (Normal, Student-t, Historical) perform during market stress, validated through industry-standard statistical backtests.

### Key Technical Features:

-   **Dynamic Data Ingestion**: Automated fetching of historical price series directly from **Yahoo Finance**.

-   **Risk Estimation**: Calculation of VaR and ES at 95% and 99% confidence levels.

-   **Statistical Backtesting**:

-   **Kupiec (POF)** & **Christoffersen** tests for VaR coverage and independence.

-   **Acerbi-Székely (**$Z_1$) simulation-based test for Expected Shortfall integrity.

-   **Dependency Modeling**: Fitting Gaussian, Student-t, and Archimedean Copulas to capture non-linear tail correlations between assets.

## 📂 Repository Structure

The repository is designed to be self-configuring.

``` text
├── analysis.ipynb          # Main implementation (Run this to generate data/outputs)
├── project-report.pdf      # Comprehensive analysis and theoretical background
├── requirements.txt        # Environment dependencies
├── data/                   # (Auto-generated) Stores fetched Yahoo Finance CSVs
└── outputs/                # (Auto-generated) Stores plots and backtesting tables
```

*Note: The script will automatically create the `/data` and `/outputs` folders. Please ensure these directories are empty or deleted before a fresh run to avoid conflicts.*

## 🛠 Methodology

1.  **Automated Setup**: The notebook initializes the local environment by creating the necessary directory structure.
2.  **Market Data Fetching**: Historical adjusted closing prices are pulled via API for a diversified portfolio.
3.  **Rolling Forecasts**: A rolling-window approach is used to generate out-of-sample risk forecasts, allowing for dynamic backtesting.
4.  **Tail Risk Assessment**: Beyond simple volatility, the project focuses on "Expected Shortfall"—the average loss given that the VaR threshold has been breached.

## 📈 Summary of Results

The project demonstrates that while Normal-distribution models are computationally efficient, they systematically underestimate risk at the 99% level. The **Acerbi-Székely** test results highlight the necessity of using heavy-tailed distributions or Student-t Copulas to accurately capture the joint "black swan" events observed in historical market data.

------------------------------------------------------------------------

**Authors:** Jason Santangelo, Théodore Decaux, Elias Bourgon

**Date:** November 2025
