# Crypto Market Analysis & Risk Dashboard (Power BI & Excel)

An interactive 3-page Power BI dashboard analyzing cryptocurrency performance, technical momentum indicators, and downside risk across five major assets (**BTC, ETH, SOL, BNB, and XRP**) from **September to November 2026**, using historical data sourced from **CoinGecko**.

---

## Dashboard Preview

### 1. Market Overview
![Market Overview](crypto_market_dashboard.1.PNG)
* **Market KPIs:** Tracks Peak Market Cap ($1.74T), Total Trading Volume ($4.44T), and Top Daily Gain (+10.96% by SOL)[cite: 1].
* **Normalized Price Comparison:** Uses an indexed price chart (base = 100) to compare relative growth across coins with different unit prices[cite: 1].
* **Volume Dynamics:** Combines daily trading volume, a 30-day rolling volume trend, and average 24h volume by asset[cite: 1].

### 2. Technical Indicators
![Technical Indicators](crypto_market_dashboard.2.PNG)
* **Interactive Coin Slicer:** Filters technical metrics across BNB, BTC, ETH, SOL, and XRP[cite: 2].
* **Trend & Momentum Indicators:** Tracks Bollinger Bands, 7-Day Moving Average, MACD (12, 26, 9), and RSI (14) with overbought/oversold thresholds[cite: 2].
* **OHLC Candlestick View:** Displays daily price action from mid-October through November to keep candlestick wicks readable without horizontal scrolling[cite: 2].

### 3. Risk & Volatility
![Risk and Volatility](crypto_market_dashboard.3.PNG)
* **Volatility & Drawdown Analysis:** Ranks daily volatility by coin and tracks peak-to-trough drawdowns across the quarter[cite: 3].
* **Tail Risk Comparison:** Contrasts each asset's single biggest daily drop against its biggest daily gain[cite: 3].
* **BTC Correlation:** Measures how closely each altcoin tracks Bitcoin's daily price movements[cite: 3].

---

## Key Insights from the Data
* **Broad Q4 Market Pullback:** After peaking in early-to-mid October, all five assets entered a sustained downtrend through November, with peak-to-trough drawdowns reaching **30% to 43%**[cite: 1, 3].
* **High Beta vs. Stability:** **SOL** and **XRP** showed the highest daily volatility (~3.2%) and deepest drawdowns (~40%+), while **BTC** and **BNB** remained the most stable (~2.1%–2.4% daily volatility)[cite: 3].
* **Strong BTC Correlation:** All altcoins moved closely with Bitcoin, led by **ETH (0.93)** and **XRP (0.87)**[cite: 3].

---

## Data Pipeline & Tools Used
* **Data Source:** Historical market and OHLC data pulled from **CoinGecko**.
* **Excel (`crypto_market_monitor.xlsx`):** Cleaned raw CoinGecko exports and engineered summary metrics including `daily_%_change`, `avg_volume_30d`, `volume_spike`, `Biggest Gain`, `Biggest Drop`, `Volatility`, `Volatility Rank`, and `Correlation vs BTC`[cite: 4, 5].
* **Power Query & Data Modeling:** Shaped and connected the main market dataset with a dedicated OHLC candlestick table in Power BI.
* **DAX Measures (`crypto_market_dashboards.pbix`):** Built dynamic technical indicators directly in Power BI, including **7-Day & 12-Day Moving Averages**, **MACD Line, Signal Line & Histogram**, **Bollinger Bands**, and **RSI (14)**.

---

## Repository Files
* `crypto_market_dashboards.pbix` — Main Power BI Desktop report file
* `crypto_market_monitor.xlsx` — Cleaned dataset and pre-calculated risk/volume metrics
* `crypto_market_dashboard.1.PNG` — Market Overview screenshot
* `crypto_market_dashboard.2.PNG` — Technical Indicators screenshot
* `crypto_market_dashboard.3.PNG` — Risk & Volatility screenshot

---

## How to Use
1. Download `crypto_market_dashboards.pbix` and `crypto_market_monitor.xlsx`.
2. Open the `.pbix` file in **Power BI Desktop** (update the Excel file source path in Power Query if prompted).
3. Use the top slicer on Page 2 to switch technical indicators between individual coins.
