# Time Series Price Prediction

Time series forecasting using ARIMA-family models, applied to both cryptocurrency and business sales data.

## Projects

### Bitcoin Price Prediction

MIT ADSP case study forecasting Bitcoin monthly closing prices (Dec 2011 - Mar 2021). Covers the full ARIMA pipeline:

- Stationarity testing (ADF test)
- Log transforms and differencing
- ACF/PACF analysis and seasonal decomposition
- AR, MA, ARMA, and ARIMA model comparison
- Inverse transformation for final forecasts

### Monthly Sales Forecasts

Applies the same time-series methodology to ASICS EMEA sell-in data. Forecasts monthly GSI value by market (Distributors, South Africa, Other CMA) across upcoming seasons, with on-invoice discount analysis.

## Tech Stack

Python, pandas, numpy, statsmodels, pmdarima, scikit-learn, matplotlib, seaborn

## Files

| File | Description |
|------|-------------|
| `Case_Study - Bitcoin_Price_Prediction 2.ipynb` | Full BTC ARIMA pipeline (89 cells) |
| `monthly_sales_forecasts.ipynb` | ASICS EMEA sales forecasting with market-level EDA |
