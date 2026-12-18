# Forecasting Mumbai's Monthly Temperature

Mini-project for **Applied Time Series Analysis (702DB0E007)**, B.Tech AI & ML, Semester VII, 2026-27.
Project completed in **October 2026**.

The notebook downloads Mumbai weather data from 2010 to the present, explores its trend and seasonality, compares several forecasting models on the last 24 months, and forecasts the next 12 months.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Devesh1105/Time-series-atsa/blob/main/ATSA_Project_Final.ipynb)

## Data

Daily weather for Mumbai (19.07° N, 72.87° E) from the free [Open-Meteo](https://open-meteo.com/) APIs. No API key is needed.

- **Historical API (ERA5):** 2010 up to about 6 days ago
- **Forecast API:** fills in the most recent days and supplies the 16-day forecast used for comparison

Variables: mean, max and min temperature, rainfall, solar radiation and wind speed. Daily values are aggregated to months, and the current incomplete month is dropped.

## Models compared

| Model | Purpose |
|---|---|
| Mean, seasonal naive | Benchmarks |
| Linear trend + month dummies (OLS) | Time-series regression |
| Holt-Winters ETS(A,Ad,A) | Exponential smoothing |
| Auto ARIMA (SARIMA, m = 12) | Main model, order chosen by AIC |
| Fourier terms + ARIMA errors | Dynamic harmonic regression |
| VAR (temperature + solar radiation) | Multivariate model |

Models are scored on the 24-month hold-out with MAE, RMSE, MAPE and MASE. Auto ARIMA and Holt-Winters are also compared with a rolling one-step-ahead test.

## Notebook contents

1. Data acquisition and preprocessing (sections 1–2)
2. Time, seasonal, sub-series and lag plots, ACF (3)
3. Classical and STL decomposition, differencing (4)
4. ADF and KPSS stationarity tests, ACF/PACF (5)
5. Forecasting models and residual diagnostics (6–9)
6. Evaluation and 12-month forecast (10)
7. Current conditions, 14-day back-test, and Auto ARIMA against Open-Meteo's 16-day forecast (11–12)
8. Interpretation (13)

## How to run

Use the Colab badge above, or run it locally:

```bash
git clone https://github.com/Devesh1105/Time-series-atsa.git
cd Time-series-atsa
pip install notebook
jupyter notebook ATSA_Project_Final.ipynb
```

Run the cells from top to bottom. The first cell installs the required packages. You need an internet connection; a GPU is not needed.

**Results change over time.** The data is downloaded again on every run, so the scores, the selected ARIMA order and the forecasts depend on the date you run it.

## Output files

| File | Contents |
|---|---|
| `mumbai_daily_live_snapshot.csv` | The daily data used in that run |
| `forecast_next12_live.csv` | 12-month forecast with 95% intervals |
| `live_forecast_comparison.csv` | Auto ARIMA against Open-Meteo, next 16 days |

## Limitations

- ERA5 is gridded reanalysis data (about 25 km), not readings from a weather station.
- Monthly averages hide daily extremes.
- El Niño and La Niña effects are not modelled.

## Credits

Weather data by [Open-Meteo.com](https://open-meteo.com/). Built with pandas, statsmodels, pmdarima and Matplotlib.
