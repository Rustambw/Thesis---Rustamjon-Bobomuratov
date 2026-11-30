# 05_Forecasting — Input Handoff

## Status

Feature engineering is technically validated with
methodological qualifications.

No forecasting model has been trained.

## Modeling datasets

| Partition | Period | Rows |
|---|---|---:|
| Train | Jan–Aug 2025 | 12,449,559 |
| Validation | Sep–Oct 2025 | 3,089,808 |
| Test | Nov–Dec 2025 | 3,066,314 |

Paths:

- Train: `/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/04_Feature_Engineering/intermediate/train_2025.parquet`
- Validation: `/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/04_Feature_Engineering/intermediate/validation_2025.parquet`
- Test: `/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/04_Feature_Engineering/intermediate/test_2025.parquet`

## Forecast specification

- Target: `departures`
- Forecast horizon: 1 hour ahead
- Forecast origin: end of the previous hour
- Unit: station × local-clock hour
- Evaluation: rolling-origin, one-step-ahead
- Test set reserved for final evaluation

## Permitted predictors

- `station_id`
- `hour_of_day`
- `day_of_week`
- `month`
- `is_weekend`
- `lag_1`
- `lag_24`
- `lag_168`
- `rolling_mean_3`
- `rolling_mean_24`

The `station_id` categorical encoding must be fitted
using the training set only.

## Target and evaluation metadata

Target: `departures`

Quality-only fields:

- `is_inferred_zero`
- `dst_ambiguous_hour`

These fields must not be passed to the forecasting model
as predictors.

The timestamp `hour_local` is the alignment key,
not an additional unrestricted numeric predictor.

## Historical features

- Lags: 1, 24, 168 local-clock hours
- Rolling means: 3, 24 preceding hours
- Exact timestamp offsets, not preceding row offsets
- Missing historical values remain NULL
- Incomplete rolling windows remain NULL
- Ambiguous DST observations are masked as history

Historical features were calculated before splitting,
using only past local-clock observations.

No data-fitted scaler, encoder or imputer was trained
on validation/test observations.

## Station coverage and cold starts

- Train stations: 2,275
- Validation stations unseen in train: 37
- Test stations unseen in train: 64

Train-unseen station IDs require an explicit
categorical handling policy and separate evaluation.

Do not use annual 2025 station statistics from EDA
as forecasting predictors; they include information
from validation and test periods.

## Quality and methodological limitations

- Modeling rows: 18,605,681
- Modeling departures: 45,746,726
- DST-excluded target rows: 2,086
- DST-excluded departures: 4,123
- Operational station availability: unverified
- Inferred zero observations: provisional
- Source timezone: not independently confirmed
- Missing station-days: not zero-filled

The naive local-clock time axis is not an independently
verified elapsed-time/UTC timeline.

## Next notebook: 05_Forecasting.ipynb

1. Load the three saved Parquet partitions.
2. Fit station encoding using train data only.
3. Define simple, reproducible forecasting baselines.
4. Fit Poisson gradient boosting using train data.
5. Use validation data for model selection.
6. Keep test data untouched during model selection.

Baseline comparisons must handle missing lag history
consistently and document their eligible observations.

Full performance evaluation, subgroup analysis and
interpretation belong to 06_Evaluation.ipynb.
