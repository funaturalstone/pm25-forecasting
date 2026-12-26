# pm25_daily.csv

Daily air quality, weather and fire data for Chiang Mai, 11 August 2022 to 14 April 2026: 1,339 days, 22 columns, no empty cells.

| Columns | Source | Meaning |
|---|---|---|
| `pm2_5_mean`, `pm2_5_max`, `pm10_mean`, `carbon_monoxide_mean`, `nitrogen_dioxide_mean`, `ozone_mean` | Open-Meteo Air Quality API | daily mean or highest hour, µg/m³ |
| `aod_mean` | Open-Meteo Air Quality API | aerosol optical depth |
| `temperature_*`, `temp_range`, `humidity_mean`, `precipitation_sum`, `pressure_mean`, `wind_*`, `boundary_layer_*` | Open-Meteo Weather API | °C, %, mm, hPa, km/h, degrees, m |
| `hotspot_count`, `T21_mean` | NASA FIRMS (MODIS) through Google Earth Engine | fire pixels in 16 to 21 N, 97 to 102 E, and their mean brightness temperature (K) |

- The PM2.5 values come from a model (Open-Meteo uses CAMS), not from a station on the ground.
- `T21_mean` is 0 on the 828 days without fires. Missing values of `boundary_layer_min` were filled with the median.
- 31 December is missing in 2022, 2023, 2024 and 2025, so "one day ago" means two days ago on those four dates.

Air quality and weather data by [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0). Fire data from NASA FIRMS.
