# 04_Feature_Engineering — Handoff

## Input dataset

Use the unchanged final panel:

`/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/02_Data_Preprocessing/outputs/final/station_hour_panel_2025_provisional.parquet`

Metadata:

`/content/drive/MyDrive/Master Thesis - Rustamjon Bobomuratov/02_Data_Preprocessing/outputs/final/station_metadata_2025_nyc_candidate.parquet`

## Dataset properties

- Station-hour rows: 18,607,767
- Stations: 2,340
- Target: `departures`
- Local time key: `hour_local`
- Station key: `station_id`
- Inferred-zero rows: 8,904,752
- DST-ambiguous rows: 2,086

## Recommended feature groups to evaluate

1. Hour-of-day and day-of-week indicators.
2. Month and calendar-related seasonality.
3. Station identity as a categorical predictor.
4. Historical demand lags, constructed within station.
5. Rolling demand summaries based strictly on past data.

Feature usefulness must be evaluated empirically,
not assumed from EDA alone.

## Mandatory leakage prevention

The following variables must NOT be used as ordinary
forecast-time predictors:

- `station_day_departures`
- `station_day_observed_hours`
- `is_inferred_zero`

The first two summarize the complete station-day,
potentially including future observations.

`is_inferred_zero` is determined by the observed target
and therefore is not available as an ex-ante predictor.

`coverage_proxy` and `service_availability_verified`
are methodological metadata, not informative operational
availability signals.

The target `departures` must never be included among
same-time predictors.

Historical lags and rolling summaries must use only
information available before the forecast timestamp.

## Temporal validation

- Use chronological train, validation and test periods.
- Never randomly split station-hour observations.
- Fit learned preprocessing parameters on training
  data only.
- Check lag and rolling features for temporal leakage.
- Explicitly define the forecast horizon.

## Coverage and DST policy

- Preserve the observed/inferred-zero distinction
  for evaluation and sensitivity checks.
- Do not generate additional zeros for missing
  station-days without supporting availability data.
- Investigate performance differences between
  long-coverage and short-coverage stations.
- Exclude or separately assess the ambiguous
  fall-back 01:00 observations in modeling.
- Do not silently assign UTC offsets to naive timestamps.

## Modeling and evaluation

The planned forecasting method is Poisson gradient
boosting, evaluated against simple baselines.

Assess performance overall and across stations,
time periods, and coverage groups.

Report limitations arising from provisional exposure
and missing station-day observations.

## Notebook boundary

`04_Feature_Engineering.ipynb` constructs features
and chronological splits.

Model fitting and forecasting results belong in
`05_Forecasting.ipynb`.

Evaluation and model interpretation belong in
`06_Evaluation.ipynb`.
