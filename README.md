# Predicting TTC Bus Delays with Weather Data (Toronto, 2023–2025)

Can we anticipate bus delays in Toronto from the weather and the calendar? This project combines three years of TTC bus delay logs with daily weather records to answer two questions:

1. **City level (regression):** how many delays will the network have tomorrow?
2. **Route level (classification):** will a given route have a severe delay (≥ 20 minutes)?

Team project (4 people). Summary below, with my part described at the end.

## Data
| Source | Content |
|---|---|
| [City of Toronto Open Data – TTC Bus Delay Data](https://open.toronto.ca/dataset/ttc-bus-delay-data/) | 175,797 delay incidents (route, time, direction, delay minutes) |
| [Environment and Climate Change Canada – daily climate data](https://climate.weather.gc.ca/) | 1,096 days of temperature, precipitation and snow on ground |

## Data preparation
- Harmonised three yearly files with different formats (xlsx vs csv) and renamed columns (`Route` → `Line`, `Direction` → `Bound`).
- Removed 1,137 duplicates, cleaned 21 direction codes down to N/S/E/W/Unknown, dropped zero-minute "non-events".
- Dropped leakage variables (incident cause, gap to next bus) that are only known after the delay happens.
- Weather: snow-on-ground blanks set to 0, ~1% temperature gaps filled by linear interpolation, collinear temperature columns removed (r > 0.9).
- Feature engineering: rush-hour periods, top 60 routes (50% of incidents) + "Other", cyclical month encoding, temperature × precipitation interaction.
- Left join on date so every delay record is kept.

## Results
**Daily delays (regression)** – Linear, Ridge, Lasso and Random Forest, tuned and cross-validated.

| Model | R² | RMSE (delays/day) |
|---|---|---|
| Ridge (selected) | ≈ 0.40 | ≈ 29 |
| Lasso | ≈ 0.40 | ≈ 29 |
| Random Forest (tuned) | ≈ 0.39 | – |

Ridge was kept: same accuracy as the others, simpler and easier to explain. Typical day: 143 delays (range 47–325).

**Severe delay on a route (classification)** – best model: tuned XGBoost, F1 = 0.58, ROC AUC = 0.74, chosen over a "silent" model that reached 71% accuracy by almost never predicting a delay.

## What drives delays
- **Precipitation** and **snow on the ground** are the strongest drivers of daily delays.
- Temperature alone matters little, but combined with rain it does (interaction term).
- **Sundays** have fewer delays; weekday rush hours more.
- About 60% of the daily variation stays unexplained: traffic, accidents and construction are not in the data. Adding real-time traffic would be the next step, not a more complex model.

## Recommendations
- Use the forecast to plan extra buses and staff on rainy and snowy days.
- Turn the route model into commuter alerts, accepting some false alarms to catch most severe delays.
- Deployment design: the trained model served through a Flask API (prediction + low / moderate / high risk label), with a mobile front end for daily alerts.

## My contribution
- Proposed the topic and found the two public data sources.
- Worked on data cleaning and exploratory analysis.
- Led the **regression model**: baseline, Ridge, Lasso and Random Forest, hyperparameter tuning, cross-validation, residual analysis and final model choice.
- Interpreted the results statistically and wrote the recommendations and deployment design.

## Tools
Python · pandas · scikit-learn · XGBoost · matplotlib · Jupyter
