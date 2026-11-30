# Thesis Implementation — Final Evidence Handoff

## Project

Citi Bike NYC 2025 station-level hourly
departure demand forecasting.

## Implementation status

The six-notebook analytical implementation is
completed with methodological qualifications.

The 2025 data audit supplied supporting evidence.
Preprocessing, EDA, feature engineering, forecasting
and held-out evaluation have been documented.

Technical validation does not independently establish
station service availability or complete data coverage.

## Research question

Does Poisson gradient boosting improve one-hour-ahead
station-level departures forecasting compared with
a weekly persistence baseline?

## Experimental design

- Training: January–August 2025
- Validation: September–October 2025
- Held-out test: November–December 2025
- Forecast horizon: one hour ahead
- Forecast protocol: rolling-origin with observed
  previous demand available at forecast time
- Target: station-hour departures

## Selected model

- Model: Poisson Standard LightGBM
- Boosting iterations: 180
- Hyperparameter selection: validation only
- Baseline: lag_168 with train-only fallback
- No test-driven retraining or tuning

## Held-out test results

| Metric | Poisson LightGBM | Weekly baseline |
|---|---:|---:|
| MAE | 1.0059 | 1.3954 |
| RMSE | 1.8449 | 2.8527 |
| Mean Poisson deviance | 1.1536 | 8.4283 |

- Test observations: 3,066,314
- Test departures: 5,501,159
- Relative MAE reduction: 27.91%

## Robustness evidence

- Observed-positive MAE reduction:
  31.49%
- Inferred-zero MAE reduction:
  14.87%
- Stations with lower LightGBM MAE:
  2,015/2,201
- November MAE reduction:
  26.12%
- December MAE reduction:
  30.16%

These subgroup comparisons are descriptive and
do not remove the dataset's exposure limitations.

## Main research conclusion

Under the specified one-hour-ahead protocol,
the frozen Poisson LightGBM model achieved lower
held-out test forecasting errors than the selected
weekly persistence baseline on the provisional
observed-station-day panel.

The result demonstrates predictive improvement
within this dataset and test period. It is not a
causal finding or proof of universal generalization.

## Limitations

- The station-hour panel is provisional.
- Station service availability was not independently verified.
- Inferred zeros are not verified operational zero-demand hours.
- Station-days without observed departures are omitted.
- Source timezone was not independently confirmed.
- DST-ambiguous target hours were excluded.
- Historical lags use local-clock timestamp offsets.
- The model reached the 180-iteration training limit.
- Convergence was not established.
- Forecasting assumes observed prior-hour demand is available.
- The held-out test covers November–December 2025 only.
- No formal uncertainty intervals or significance tests were run.

## Core reproducible evidence

- Frozen model: `/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/05_Forecasting/outputs/models/poisson_standard_2025.txt`
- Test prediction file: `/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/06_Evaluation/outputs/predictions/heldout_test_predictions_2025.parquet`
- Test metrics: `/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/06_Evaluation/outputs/tables/heldout_test_metrics_2025.csv`
- Subgroup metrics: `/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/06_Evaluation/outputs/tables/heldout_test_subgroup_metrics_2025.csv`
- Station-level metrics: `/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/06_Evaluation/outputs/tables/station_level_test_metrics_2025.csv`
- Temporal metrics: `/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/06_Evaluation/outputs/tables/temporal_test_metrics_2025.csv`
- Research findings: `/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/06_Evaluation/outputs/final/EVALUATION_RESEARCH_FINDINGS_2025.md`
- Evaluation evidence summary: `/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/06_Evaluation/outputs/final/evaluation_findings_summary_2025.json`

## Figures

- `/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/06_Evaluation/outputs/figures/01_monthly_test_mae_2025.png`
- `/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/06_Evaluation/outputs/figures/02_hourly_test_mae_2025.png`
- `/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/06_Evaluation/outputs/figures/03_station_level_model_comparison_2025.png`

## Next stage: thesis writing

Use these verified outputs as the basis for:

1. Data and preprocessing methodology.
2. Exploratory analysis and demand characteristics.
3. Feature construction and temporal validation.
4. Forecasting methodology and baseline comparisons.
5. Held-out results and robustness diagnostics.
6. Discussion, limitations and future research.

The final evaluation PDF report should be generated
from the completed evidence package.

No new model or test tuning is authorized by this
handoff. Any future research extensions should be
clearly separated from the original experiment.
