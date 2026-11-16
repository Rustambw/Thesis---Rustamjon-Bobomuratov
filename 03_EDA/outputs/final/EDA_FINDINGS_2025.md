# Exploratory Data Analysis — Citi Bike NYC 2025

## Dataset

The analysis uses the technically validated provisional
station-hour panel produced by `02_Data_Preprocessing.ipynb`.

- Candidate station-hour observations: 18,607,767
- NYC-candidate station IDs: 2,340
- Recorded departures: 45,750,849
- Observed positive station-hours: 9,703,015
- Inferred zero station-hours: 8,904,752
- Inferred zero share: 47.86%

## 1. Hourly demand distribution

- Mean departures per candidate station-hour:
  2.459
- Median: 1
- Standard deviation: 4.971
- 95th percentile: 12
- Maximum: 216

The marginal demand distribution is strongly right-skewed,
with substantial variation across station-hours.

The variance exceeds the mean, indicating marginal
overdispersion. This does not independently establish
conditional overdispersion after accounting for predictors.

## 2. Temporal demand patterns

- Highest monthly mean: Sep
  (3.493 departures per
  candidate station-hour)
- Lowest monthly mean: Dec
  (1.354)
- Highest day-of-week mean: Fri
  (2.628)
- Weekday hourly peak:
  17:00
- Weekend hourly peak:
  14:00

Weekday profiles exhibit morning and evening demand peaks,
while weekend activity is concentrated more broadly
around midday and afternoon.

These patterns are consistent with different travel
behaviors, but trip purpose cannot be directly inferred.

## 3. Station-level heterogeneity

- Stations analyzed: 2,340
- Median annual departures:
  8,622.5
- Median station-level hourly demand:
  1.025
- Median observed station-days:
  364.0

The station with the highest recorded annual departures is
W 21 St & 6 Ave (6140.05),
with 166,797 departures.

Annual totals are not exposure-adjusted to verified
operational availability.

## 4. Coverage and inferred zeros

- Observed station-days: 775,414
- Stations with fewer than 180 observed days:
  189
- Stations with at least 300 observed days:
  2,050
- Station-days with at most two positive-demand hours:
  48,727 (6.28%)
- Station-days absent from a hypothetical complete
  station-by-365-day grid: 78,686

The panel uses an observed-station-day coverage proxy.
Inferred zero counts are not independently verified as
operational zero-demand observations.

Absent station-days must not automatically be interpreted
as zero demand or station outages.

## 5. Daylight saving time

- Ambiguous fall-back candidate station-hours:
  2,086
- Departures in the ambiguous fall-back clock hour:
  4,123

The repeated local-clock hour cannot be separated into
two distinct physical hours from the available timestamps.
The nonexistent spring-forward hour was not zero-filled.

## 6. Methodological implications

1. Calendar seasonality and intraday differences justify
   testing calendar-related forecasting features.
2. Station heterogeneity supports station-aware modeling
   and station-level evaluation.
3. Inferred-zero uncertainty requires sensitivity analysis.
4. Low-coverage stations should be reported separately
   in robustness checks.
5. Forecast evaluation must use chronological splits.
6. DST-ambiguous rows require an explicit modeling policy.

## 7. Limitations

- Source timezone was not independently confirmed.
- Operational station availability is unverified.
- The panel omits station-days without departures.
- Observed-station-day selection may introduce bias.
- Some station IDs have nonstandard formats.
- EDA shows associations, not causal relationships.

## Validation and provenance

- EDA cross-checks: 12/12 PASS
- Figures produced: 7
- Panel status: technically validated, provisional
- Source: `02_Data_Preprocessing/outputs/final/`

This document summarizes completed descriptive analyses.
It does not report out-of-sample forecasting performance.
