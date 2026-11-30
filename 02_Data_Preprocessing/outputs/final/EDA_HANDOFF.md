# 03_EDA — Data Handoff

## Source

Notebook: `02_Data_Preprocessing.ipynb`

Status: **Technically validated, provisional panel**

## Final dataset

- Panel: `station_hour_panel_2025_provisional.parquet`
- Station metadata: `station_metadata_2025_nyc_candidate.parquet`
- Manifest: `processing_manifest_2025.json`

## Dataset size

- Station-hour rows: 18,607,767
- Station IDs: 2,340
- Total departures: 45,750,849
- Observed positive rows: 9,703,015
- Inferred zero rows: 8,904,752
- Observed station-days: 775,414

## Important columns

- `station_id`: normalized station identifier
- `hour_local`: naive local-clock hour
- `departures`: hourly departure count
- `is_inferred_zero`: zero generated from coverage proxy
- `dst_ambiguous_hour`: unresolved fall-back clock hour
- `station_day_observed_hours`: positive observed hours
- `station_day_departures`: daily observed total
- `coverage_proxy`: observed-station-day rule
- `service_availability_verified`: False

## Methodological limitations

1. The source timestamp timezone is not independently confirmed.
2. November 2, 2025 at 01:00 is a repeated local-clock hour.
   Its physical-hour split is unavailable; treat flagged
   observations separately or exclude them for modeling.
3. Inferred zeros do not establish that a station was operational.
4. Days with no departures are absent, not represented as zeros.
5. Observed-station-day selection may introduce selection bias.
6. Nonstandard station identifiers remain in the documented
   NYC-candidate station set.
7. Three LA Metro Demo IDs (41 departures) were excluded.

## Handoff rules for 03_EDA

- Read final Parquet; do not reload the source ZIP archives.
- Preserve the zero and DST flags in all analysis.
- Separate observed and inferred-zero distributions.
- Report the coverage limitations explicitly.
- Do not interpret this panel as verified full service coverage.
- Do not generate forecasting features in the EDA notebook.

## Validation

All 11 technical checks passed.

Validation source: `panel_validation_20261107T193945_484247Z.json`

The panel is approved for qualified exploratory analysis.
It is not approved for unqualified forecasting evaluation.
