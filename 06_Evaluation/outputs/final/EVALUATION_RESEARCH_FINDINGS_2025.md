# Held-Out Forecast Evaluation — Citi Bike NYC 2025

## Research question

Does a Poisson gradient-boosting model improve
one-hour-ahead station-level departure forecasting
relative to a weekly persistence baseline?

## 1. Experimental design

The frozen Poisson LightGBM model was selected using
September–October 2025 validation data and evaluated
on November–December 2025 observations.

- Training: January–August 2025
- Validation: September–October 2025
- Held-out test: November–December 2025
- Test station-hours: 3,066,314
- Test departures: 5,501,159
- Selected boosting iterations: 180
- Baseline: lag_168 with train-fitted fallback
- Primary metric: MAE

No test-driven retraining, hyperparameter tuning
or model selection was performed.

## 2. Primary held-out test results

| Metric | Poisson LightGBM | Weekly baseline |
|---|---:|---:|
| MAE | 1.0059 | 1.3954 |
| RMSE | 1.8449 | 2.8527 |
| Mean Poisson deviance | 1.1536 | 8.4283 |

Relative held-out MAE reduction: **27.91%**.

The result supports improved predictive performance
over the specified weekly persistence benchmark
within the analyzed provisional station-hour panel.

The baseline's Poisson deviance may be strongly
affected by zero forecasts; evaluation uses a
predefined positive prediction floor.

## 3. Positive-demand and inferred-zero sensitivity

| Target population | Observations | LightGBM MAE | Baseline MAE | MAE reduction |
|---|---:|---:|---:|---:|
| Observed positive | 1,416,904 | 1.6231 | 2.3693 | 31.49% |
| Inferred zero | 1,649,410 | 0.4757 | 0.5589 | 14.87% |

Inferred zeros account for 53.79% of
the held-out station-hour observations.

The target-type comparison is descriptive.
Observed positive does not independently verify
station availability in other hours.

## 4. Station-level robustness

- Test stations: 2,201
- Stations with lower LightGBM MAE:
  2,015 (91.55%)
- Stations with at least 168 candidate test hours:
  2,196
- Improvement share in that subset:
  91.53%
- Train-unseen test stations: 64
- Train-unseen test observations: 70,455

Station-level improvement is widespread, but
unequal exposure and demand intensity limit
direct comparisons across stations.

Historical demand information may still be
available at stations absent from training.
These cases are not necessarily complete
cold starts without history.

## 5. Temporal robustness

| Test month | Mean demand | LightGBM MAE | Baseline MAE | MAE reduction |
|---|---:|---:|---:|---:|
| November | 2.2403 | 1.1556 | 1.5641 | 26.12% |
| December | 1.3540 | 0.8584 | 1.2291 | 30.16% |

The model outperformed the baseline in both months.

Differences in absolute error must be interpreted
alongside changes in underlying demand intensity.

## 6. Model and dataset limitations

1. Model convergence was not established because
   both candidates reached the 180-iteration limit.
2. The station-hour panel is provisional and based
   on observed-station-day coverage.
3. Inferred zero targets are not independently
   verified operational zero-demand observations.
4. Station-days without observed departures are
   omitted rather than classified as zero demand.
5. The source timezone is not independently verified.
6. Fall-back DST-ambiguous target hours were excluded.
7. Historical features use local-clock time offsets.
8. The forecasting protocol assumes observed previous
   demand is available at each hourly forecast origin.
9. The held-out evaluation covers two months of 2025,
   not all future seasons or cities.
10. Formal uncertainty intervals or statistical
    significance tests were not calculated.

## 7. Thesis interpretation

Within the held-out provisional Citi Bike NYC
station-hour test panel, the frozen Poisson
gradient-boosting model achieved lower forecasting
errors than the selected weekly persistence baseline.

This is evidence of predictive improvement under
the specified one-hour-ahead evaluation protocol.
It is not a causal claim or a verification of
performance across all actual station service hours.

## 8. Reproducible evidence

- Test metrics: `/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/06_Evaluation/outputs/tables/heldout_test_metrics_2025.csv`
- Subgroup diagnostics: `/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/06_Evaluation/outputs/tables/heldout_test_subgroup_metrics_2025.csv`
- Station metrics: `/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/06_Evaluation/outputs/tables/station_level_test_metrics_2025.csv`
- Temporal metrics: `/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/06_Evaluation/outputs/tables/temporal_test_metrics_2025.csv`
- Model comparison figures: `/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/06_Evaluation/outputs/figures`
- Test prediction log: `/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/06_Evaluation/logs/heldout_test_evaluation_2025.json`

All results are descriptive evaluations of the
previously frozen model; no additional model
training or test-based tuning was performed.
