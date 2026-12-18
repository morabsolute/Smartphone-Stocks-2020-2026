#  Smartphone Giants Stock Market Analysis (2020–2026)

A comparative exploratory financial analysis of the world's top three publicly traded smartphone manufacturers: **Apple** (`AAPL`), **Samsung Electronics** (`005930.KS`), and **Xiaomi** (`1810.HK`).

This project evaluates cumulative performance, daily return volatility, and cross-market correlations across three major global stock exchanges (US, South Korea, and Hong Kong) from January 2020 through 2026.

##  Project Objectives
- Normalize and align multi-currency, multi-timezone stock market data from global exchanges.
- Compare the cumulative growth of a simulated **$500 USD investment** in each company since 2020.
- Measure daily return volatility, risk dispersion, and extreme market swings (outliers).
- Evaluate whether these direct hardware competitors move together or behave independently in the stock market.
- Export cleaned datasets to CSV for future SQL analysis and dashboarding.

##  Tools & Libraries
- **Python 3**
- **yfinance** (historical market data extraction)
- **Pandas** (timezone alignment with `.index.date`, missing-data handling across global holidays with `.ffill()`, return calculations, correlation matrix, and CSV export)
- **Matplotlib** (custom visualizations built from scratch)
- **Jupyter Notebook**

##  Key Technical Challenge: Global Data Alignment
Because Apple (USD), Samsung (KRW), and Xiaomi (HKD) trade in different time zones and observe different national market holidays, raw downloads from `yfinance` produce staggered timestamps and `NaN` values. 
- **Solution:** Normalized timestamps using `.index.date` to align closing prices by calendar day, applied forward fill (`.ffill()`) to handle exchange-specific holidays, and converted prices into daily percentage returns (`pct_change()`) for fair cross-currency comparison.

## 📊 Visualizations & Key Findings

### 1. Cumulative Performance ($500 Investment)
![Normalized Performance](SmartphonesDevelopers_NormalizedPerformance.png)
- **Apple:** Delivered the most consistent long-term growth trajectory, steadily climbing from $500 in 2020 to roughly **$2,300–$2,500** by late 2026.
- **Xiaomi:** Exhibited pronounced cyclical rallies (notably in 2021 and 2025) followed by steep pullbacks, finishing near **$1,000–$1,200**.
- **Samsung:** Remained relatively flat for several years before experiencing a dramatic surge in 2026, peaking above **$3,800** prior to correcting.

### 2. Daily Stock Volatility (Boxplot)
![Daily Stock Volatility](SmartphonesDevelopers_StockVolatility.png)
- Compares daily percentage return distributions and highlights extreme single-day outliers across all three manufacturers.

### 3. Return Correlation Matrix (Heatmap)
![Stock Correlation Heatmap](SmartphonesDevelopers_StockCorrelation.png)
- **Apple & Samsung (-0.01):** Virtually zero correlation—moving almost entirely independently.
- **Apple & Xiaomi (0.09):** Near-zero correlation.
- **Samsung & Xiaomi (0.14):** Very weak positive correlation.
- **Takeaway:** Despite competing head-to-head in the global smartphone market, their stock movements are largely driven by different geographic exchanges, macroeconomic environments, and diversified business lines (services, semiconductors, EVs/IoT). Combining them offers strong portfolio diversification.
