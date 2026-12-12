# FUTURE_ML_01: Sales & Demand Forecasting

Dataset: Superstore Sales (Kaggle), aggregated to monthly sales (2015-2018).

## Approach
- Cleaned dates, aggregated to monthly totals
- Features: time trend, month, lag1, lag12
- Models: Linear Regression, Random Forest
- Test: last 6 months

## Results
| Model | MAE | RMSE |
|---|---|---|
| Linear Regression | 14681.46 | 18498.31 |
| Random Forest | 14268.64 | 17391.28 |

## Insights
- Sales show an upward trend from 2015 to 2018
- Year-end months (Nov/Dec) show peaks
- Jan-Feb are typically low
- Random Forest forecast is conservative because tree models cannot extrapolate trends; limited data (48 months) also affects accuracy

## Forecast
6-month forecast (Jan-Jun 2019) generated with Random Forest.
