# 06_Evaluation — Official Handoff

## Forecasting status

Notebook `05_Forecasting.ipynb` is completed with
methodological qualifications.

The model was selected exclusively using validation MAE.

No test predictions have yet been generated.

## Selected model

- Family: Poisson LightGBM
- Candidate: `poisson_standard`
- Objective: `poisson`
- Saved boosting iterations: 180
- Forecast horizon: one hour ahead
- Protocol: rolling-origin, one-step-ahead
- Selection metric: validation MAE

Selected model artifact:

`/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/05_Forecasting/outputs/models/poisson_standard_2025.txt`

## Validation results

- Evaluation observations: 3,089,808
- Selected LightGBM MAE: 1.427939
- Best baseline: `lag_168`
- Best baseline MAE: 1.846360
- Relative validation MAE reduction: 22.66%

These are validation findings, NOT test results.

## Important qualification

Both LightGBM candidates reached the 180-iteration
training budget. Convergence was not established.

The selected model is the best tested configuration
within the predetermined computational budget.

## Model features and encoding

Predictors, in their required order:

- `station_code`
- `hour_of_day`
- `day_of_week`
- `month`
- `is_weekend`
- `lag_1`
- `lag_24`
- `lag_168`
- `rolling_mean_3`
- `rolling_mean_24`

Station encoding:

`/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/05_Forecasting/logs/station_encoding_2025.json`

Use only the train-fitted station mapping.
Unknown station IDs receive code -1.

Preserve historical missing values as NaN.
Do not introduce future target information.

Do not use `is_inferred_zero` or
`dst_ambiguous_hour` as predictors.

## Frozen baseline

Best baseline: `lag_168`

Train-fitted hour-of-week fallback statistics:

`/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/05_Forecasting/outputs/baselines/hour_of_week_train_means_2025.csv`

When the historical lag is unavailable, apply
the pre-existing train-only hour-of-week mean
(and training global mean if necessary).

Do not refit the fallback statistics on test data.

## Test data — reserved for 06_Evaluation

Test input:

`/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/04_Feature_Engineering/intermediate/test_2025.parquet`

Expected test observations: 3,066,314

Train-unseen test stations:
64

No test predictions were produced by Notebook 05.

## Required evaluation work

1. Load the frozen selected LightGBM model.
2. Load the saved training-only station codebook.
3. Generate test predictions once, without tuning.
4. Generate the frozen lag_168 baseline predictions
   for the identical test station-hours.
5. Compare MAE (primary), RMSE and mean Poisson
   deviance using the established prediction floor.
6. Assess seen/unseen station performance.
7. Assess inferred-zero versus observed-positive
   target groups.
8. Examine station-level and temporal errors.
9. Document target-coverage uncertainty and
   DST exclusions.
10. Save reproducible test results and thesis findings.

Do not retrain or alter the selected model within
the original evaluation protocol.

## Methodological limitations

- Inferred zero targets are not independently
  verified operational zero-demand observations.
- Station-days with no observed departures are absent.
- Source timezone is not independently confirmed.
- Fall-back DST-ambiguous target rows are excluded.
- Historical features use local-clock timestamp offsets.
- Observed historical departures are assumed available
  by the one-hour-ahead forecast origin.
- Validation subgroup findings may not generalize
  to the held-out test period.

## Source provenance

Feature Engineering completion manifest:

`/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/04_Feature_Engineering/outputs/final/FEATURE_ENGINEERING_COMPLETION_MANIFEST_2025.json`

Forecasting model selection record:

`/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/05_Forecasting/outputs/final/model_selection_2025.json`

Forecasting subgroup metrics:

`/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/05_Forecasting/outputs/final/validation_subgroup_metrics_2025.csv`

No original datasets were modified.
