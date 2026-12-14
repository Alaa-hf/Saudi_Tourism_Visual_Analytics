# Software and reproducibility

## Original student environment (from notebook metadata, model metadata and packaged virtual environment metadata)
| Component | Version |
|---|---|
| Python | 3.13.7 |
| pandas | 3.1.2 |
| NumPy | 2.5.5 |
| scikit-learn | 1.10.0 |
| matplotlib | 3.11.2 |
| seaborn | 0.13.2 |
| joblib | 1.6.0 |
| ipykernel | 7.4.0 |
| IPython | 9.19.1 |
| JupyterLab | 4.6.7 |
| Power BI Desktop | 2.160.776.0 (PBIX Settings); release 2026.11 (PBIX Metadata) |

No stochastic fitting or randomized split; seed not applicable. Ordinary least squares, default fit_intercept=True; full parameters stored in `outputs/modeling/model_metadata.json`. Baseline `DummyRegressor(strategy="mean")`. Sensitivity uses 1.5×IQR thresholds calculated exclusively from training data.

## Independent verification environment (13 Dec 2026)
| Component | Version |
|---|---|
| Python | 3.13.5 |
| pandas | 2.2.3 |
| NumPy | 2.3.5 |
| scikit-learn | 1.8.0 |
| matplotlib | 3.10.8 |
| seaborn | 0.13.2 |
| joblib | 1.5.3 |
| IPython | 9.14.0 |

All original code cells replayed in sequence in a temporary project copy with a noninteractive plotting backend and display suppressed. Original notebook, CSV outputs and joblib artifacts are unchanged. Model predictions independently refitted on the submitted cleaned CSV matched stored predictions (maximum absolute difference approximately 2.38e-7 SAR). This is evidence of numerical reproducibility in a second environment, not a test of the original Windows installation, Power BI refresh, or dependency availability on every system. See `evaluation/Notebook_Replay_Log.txt`. Install JupyterLab separately or use VS Code with the ipykernel. Only load joblib artifacts from trusted files and matching compatible library versions.

All 24 corresponding CSVs (including the unchanged input and 23 generated tables) matched the replay within the stated floating-point tolerance; see `evaluation/Replay_Output_Comparison.txt`.
