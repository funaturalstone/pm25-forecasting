# PM2.5 Forecasting and Early Warning for Chiang Mai

Forecasts daily PM2.5 in Chiang Mai 1 to 7 days ahead and turns the forecast into a simple alert level. Capstone project, Thammasat University, January to May 2026.

## Problem

Every burning season (February to April) Chiang Mai has some of the worst air in the world. Most public warnings react to today's reading, which is too late for schools, hospitals and tourists to plan. The goal was to answer two questions:

1. How far ahead can we forecast PM2.5 reliably?
2. Is an early warning worth it in money terms?

## Data

| Source | What it gives | Frequency |
|---|---|---|
| Open-Meteo Air Quality API | PM2.5, PM10 and other pollutants | hourly |
| Open-Meteo Weather API | wind, humidity, rain, boundary layer height | hourly |
| NASA FIRMS (MODIS) via Google Earth Engine | fire hotspots around Chiang Mai | daily |

After merging and aggregating hourly data to daily: **1,339 days** (11 August 2022 to 14 April 2026) for one location (about 18.80 N, 99.00 E). PM2.5 went above 50 µg/m³ on 35 of them. The daily file is in the repo: [data/pm25_daily.csv](data/README.md).

## Method

1. **Collect and merge** the three sources, aggregate hourly to daily (mean, max, sum depending on the variable) and fill missing values: fire temperature is 0 on days without fires, and the lowest boundary layer height gets its median.
2. **Feature engineering, 48 features**, for example:
   - PM2.5 and hotspot lags from 1 to 7 days
   - rolling averages, shifted by one day so the model never sees the day it is predicting
   - a stagnation index (low wind plus low boundary layer), an upwind hotspot score and a dry-day streak
   - month encoded as sine and cosine
3. **Model:** one XGBoost model per day ahead for the error figures, plus quantile regression at the 10th, 50th and 90th percentiles, so each forecast comes with a range, not just one number.
4. **Validation:** time-series cross-validation (always training on the past and testing on the future), compared on the same days with two simple rules: the coming days equal today (persistence) and the average for that month.
5. **Alerts:** based on the chance of going over 50 µg/m³. The live forecast shows four levels (from 20%, 40% and 70%). For the backtest, one alert threshold is chosen on the training period with the F2 score, which weighs missed alerts more heavily than false alarms.
6. **Economic value:** a cost-of-inaction estimate. It assumes 15.5 million THB lost per day above the limit (cited from TDRI) and that a warning avoids 70% of it. Both are assumptions, not results of this project.

## Results

Average error (MAE, µg/m³) over five time-ordered folds. Lower is better:

| Days ahead | XGBoost | Same as today | Average for the month |
|---|---|---|---|
| 1 | 4.55 | **3.93** | 7.34 |
| 2 | 5.51 | **5.45** | 7.18 |
| 3 | **5.93** | 6.16 | 7.15 |
| 4 | **5.85** | 6.50 | 7.18 |
| 5 | **6.37** | 6.66 | 7.23 |
| 6 | 7.02 | **6.73** | 7.27 |
| 7 | 6.89 | **6.86** | 7.29 |

- **Day 1 is the most reliable, but there the model does not beat the simplest rule.** "Tomorrow equals today" has a lower error on days 1 and 2. The model is ahead on days 3 to 5, by 0.2 to 0.7 µg/m³.
- **Alerts for the next day, tested on 265 later days (July 2025 to April 2026):** the threshold chosen on the training period caught all 11 days above 50 µg/m³, with 49 false alarms. With a higher threshold (10% or 20%) there were no false alarms, but 5 of the 11 days were missed. The simple rule "alert if today is above 50" caught 9 with 2 false alarms. Eleven days are too few to say which is best.
- **The forecast range is too narrow:** it should hold 80% of the days and holds 50%.
- **What drives the forecast (SHAP, day 1):** today's other pollutants, mainly PM10 and ozone, carry 55% of the weight, weather 18%, past PM2.5 17% and fires 6%. This shows what the model uses, not what causes the haze.

**Correction (December 2026):** the earlier version reported an MAE of 6.54 for day 1. It dropped every day without a fire and trained on 383 days only. This version keeps those days. It also reads the dates correctly in current pandas, and no longer chooses the alert threshold on the test days.

The first write-up (in Thai) is in `docs/PM25_Research_Report.docx`. It is older than this version. Its comparison with simple rules (XGBoost about 40% better than "same as today") is not supported by the results above.

## How to run

```sh
pip install -r requirements.txt
jupyter notebook notebooks/pm25_capstone.ipynb
```

- This notebook runs from the data in the repo in about a minute. No account, API key or path to change. Charts and models go to `outputs/`.
- Checked in a fresh copy with Python 3.13, pandas 3.1.2, scikit-learn 1.10.0 and xgboost 3.5.0. Other versions can change the last decimals.
- `notebooks/live_forecast.ipynb` forecasts from today's data. It needs a Google Earth Engine account for the fire hotspots: set `GEE_PROJECT` to your own project. The Open-Meteo APIs need no key.
- `notebooks/collect_data.ipynb` is a record of how the data were collected. It is not meant to be run again, because the raw hourly files are not in the repo.

## Repo contents

```
notebooks/pm25_capstone.ipynb   features, models, baselines and backtest, with outputs
notebooks/live_forecast.ipynb   forecast from live data (Google Earth Engine account needed)
notebooks/collect_data.ipynb    record of the data collection, May 2026
data/pm25_daily.csv             daily data the results come from
docs/PM25_Research_Report.docx  first write-up (Thai)
requirements.txt
```

Tanakit Tuadpitak, Bachelor of Science in Digital Transformation and Innovation, Thammasat University
