# Final Verification Report

Verified locally by executing the full pipeline in [phase2comp333.ipynb](file:///c:/Users/mateo/projects/333/MTL_vacancy/notebooks/phase2comp333.ipynb) against the datasets in `data/` without modifying any model parameters, features, or RMSE values.

## Summary of Checks

- **Dataset & Split Integrity:** `PASS` (19 boroughs total; 14 training boroughs, 5 fixed test boroughs with `TEST_BOROUGHS`, zero train/test overlap, zero nulls in `df_final` and `by_borough`).
- **Leakage & Identifier Exclusion:** `PASS` (no ID columns or target/leakage columns — `vacant_usage1_count`, `vacancy_rate_louer`, `vacant_louer_count`, `zero_business_flag`, `vacancy_rate_usage1` — appear in `features_raw` or `features_final`).
- **CSV Consistency:** `PASS` ([improvement_table.csv](file:///c:/Users/mateo/projects/333/MTL_vacancy/results/improvement_table.csv) and [comparison.csv](file:///c:/Users/mateo/projects/333/MTL_vacancy/results/comparison.csv) match the recomputed pipeline DataFrames exactly; no values changed).

## Verified RMSE Values

### 1. Model Selection (14-borough Training LOOCV)

| Model | Reported LOOCV RMSE | Recomputed (exact) | Status |
| --- | --- | --- | --- |
| Ridge | 0.0357 | 0.03567453 | PASS |
| Random forest (depth 3) | 0.0362 | 0.03618518 | PASS |
| Mean (reference) | 0.0406 | 0.04057448 | PASS |
| ElasticNet | 0.0419 | 0.04186155 | PASS |
| Linear regression | 0.2759 | 0.27587735 | PASS |

### 2. Preparation Steps (5-borough Test RMSE & 14-borough LOOCV)

| Data preparation step | Baseline | New score | Delta (unrounded -> 4 dec) | Train LOOCV | Status |
| --- | --- | --- | --- | --- | --- |
| Cleaning | 0.0323 | 0.0323 | +0.0000 (`+0.00000000`) | 0.0357 (`0.03567453`) | PASS |
| Transformation | 0.0323 | 0.0241 | -0.0083 (`-0.00825014`) | 0.0370 (`0.03696822`) | PASS |
| Feature selection | 0.0323 | 0.0213 | -0.0111 (`-0.01105541`) | 0.0374 (`0.03741536`) | PASS |

### 3. Final Test Set Comparison (Same 5 Test Boroughs)

| Model | Reported Test RMSE | Recomputed (exact) | Status |
| --- | --- | --- | --- |
| Baseline (Ridge, raw data) | 0.0323 | 0.03233310 | PASS |
| Final model (Ridge) | 0.0213 | 0.02127769 | PASS |
| Gemini direct prediction | 0.0378 | 0.03775706 | PASS |
| DeepSeek direct prediction | 0.0346 | 0.03456608 | PASS |
| Reference: predict training mean | 0.0212 | 0.02117291 | PASS |
