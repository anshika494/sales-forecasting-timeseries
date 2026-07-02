# Sales Forecasting with Time Series

Predicting future retail sales from historical data — trend analysis, seasonality decomposition, and multiple forecasting models compared head-to-head.

## Overview

This project walks through a full time series forecasting workflow on Walmart-style weekly store sales data:

1. **EDA** — visualize total sales over time, holiday vs. non-holiday effects
2. **Decomposition** — break the series into trend, seasonality, and residual components
3. **Time-based train/test split** — the correct way to validate a forecasting model (no shuffling)
4. **Four forecasting models**, benchmarked against each other:
   - Seasonal Naive (baseline)
   - Holt-Winters Exponential Smoothing
   - SARIMA
   - XGBoost with engineered lag/rolling/calendar features
5. **Model comparison** — MAE, RMSE, MAPE
6. **Future forecast** — 12-week sales projection using the best-performing model

## Dataset

`walmart_style_sales.csv` follows the same schema as the well-known [Walmart Recruiting - Store Sales Forecasting](https://www.kaggle.com/c/walmart-recruiting-store-sales-forecasting) Kaggle dataset:

| Column | Description |
|---|---|
| `Store` | Store ID (1–45) |
| `Date` | Week-ending date (weekly frequency) |
| `Weekly_Sales` | Total sales for that store-week |
| `Holiday_Flag` | 1 if the week includes a major holiday (Super Bowl, Labor Day, Thanksgiving, Christmas) |
| `Temperature` | Regional temperature |
| `Fuel_Price` | Regional fuel price |
| `CPI` | Consumer Price Index |
| `Unemployment` | Regional unemployment rate |

**Note:** The included CSV is **synthetically generated** with realistic trend, yearly seasonality, and holiday spikes baked in — this environment didn't have access to download the real Kaggle dataset directly. The notebook is written so you can drop in the real Walmart or Rossmann CSV and everything else runs unchanged (see `DATA_PATH` in the first code cell).

## Getting Started

```bash
git clone https://github.com/<your-username>/sales-forecasting-timeseries.git
cd sales-forecasting-timeseries
pip install -r requirements.txt
jupyter notebook Sales_Forecasting_Project.ipynb
```

### Using the real dataset instead

1. Download `train.csv` from the [Walmart Kaggle competition](https://www.kaggle.com/c/walmart-recruiting-store-sales-forecasting) (or the [Rossmann Store Sales](https://www.kaggle.com/c/rossmann-store-sales) dataset)
2. Place it in the project folder
3. In the first code cell, set `DATA_PATH = "train.csv"`

## Requirements

- pandas
- numpy
- matplotlib
- statsmodels
- scikit-learn
- xgboost
- jupyter

## Results

Model performance (MAE / RMSE / MAPE) is computed on a 12-week holdout and summarized in a comparison table and chart inside the notebook — re-run to reproduce, results are printed in Section 6.

## Possible Extensions

- Forecast per-store instead of aggregated totals
- Add Prophet as a fifth model
- Log-transform sales for multiplicative seasonality
- Add prediction intervals to SARIMA / Holt-Winters forecasts

## License

MIT License — feel free to use, modify, and share this project.
