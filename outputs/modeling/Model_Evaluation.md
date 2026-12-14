# Model evaluation record

**Primary model:** Simple linear regression of recorded aggregate expenditure on recorded overnight visitor volume, with an intercept. Train Jan–Jun 2023 (246 rows); test Jul–Sep 2023 (123 rows). Mean DummyRegressor fitted on training only. Deterministic split and fit; no seed required. Parameters: coefficient 1958.936140512223, intercept −53,995,108.055419445 SAR. Baseline prediction = training mean SAR 256,620,105.24. The same held-out observations evaluate both models.

| Test metric | Baseline | Primary | Sensitivity |
|---|---:|---:|---:|
| R² | -0.0159 | 0.7891 | 0.9184 |
| MAE SAR | 239,552,198.10 | 97,884,450.70 | 57,985,269.57 |
| RMSE SAR | 342,546,003.61 | 156,062,677.52 | 97,076,988.60 |
| Training observations | 246 | 246 | 225 |
| Test observations | 123 | 123 | 123 |
| Negative predictions | 0 | 35 | 0 (independently refit) |

MAE reduction 59.14%; RMSE reduction 54.44%. Negative estimates 35/123 = 28.46%. Residual = actual − predicted. 66 underestimates; 57 overestimates. Negative fitted values are exposed and not clipped. A model with a negative intercept predicts negative spending below about 27,563 visitor counts. Primary retained as a transparent full-training model; sensitivity excludes 21 training rows flagged by IQR of either measure and uses the same test set, so it is diagnostic, not a fresh validation. No calibrated prediction intervals. Higher absolute MAE does not necessarily imply worse relative performance. Model estimates conditional on observed volume, not future volume forecasts.

**Regional/temporal:** Riyadh MAE SAR 262.55M; Makkah SAR 237.59M. Madinah highest regional WAPE ≈99.9%. Largest individual error: Jeddah, August, overestimate SAR 553.43M (actual 1.007bn, estimate 1.560bn). August has highest monthly MAE. See original CSVs, PNGs and joblib files in this directory; original metadata is unchanged.
