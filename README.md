# Saudi Domestic Tourism: Visual Analytics of Demand and Spending Across Destinations (January–September 2023)

**Ala Alsagoor | 447300049** — Najran University, Professional Master of Data Science  
Data Visualization (515PMDS-3) | Dr. Adel Alsulaiman | 13 December 2026

## Purpose
Explore how domestic overnight visitor volume and expenditure vary across destination categories and months, and how the evidence can guide priorities for further tourism analysis. The product is an exploratory Power BI report, not a forecasting or automatic allocation system.

## Headline results (destination-derived, Jan–Sep 2023)
- 369 destination-month records, 41 destination categories, 13 regions; no missing values or duplicate analytical keys in the cleaned dataset.
- 59,685,789 recorded overnight visitor counts; SAR 89,429,213,712 expenditure. June is the observed peak (9.34M; SAR 19.02bn).
- Pearson r = 0.9302; Spearman r = 0.9608. Association does not imply causation.
- Train Jan–Jun (246), test Jul–Sep (123). Linear regression: test R² 0.7891, MAE SAR 97.88M, RMSE SAR 156.06M. Baseline MAE SAR 239.55M; RMSE SAR 342.55M. 35 negative estimates (28.46%).

## Start here
1. **Open the report:** `report/Final_Report.pdf`.
2. **Open the presentation:** `presentation/Final_Presentation.pdf` (or standalone `Final_Presentation.html`; use arrow keys and F for fullscreen). The first 9 slides are core content; references and four static dashboard backup slides follow. The HTML is a slide viewer, not an executable Power BI report.
3. **Open the notebook:** `tourism_analysis.ipynb` from the project root. Saved outputs are retained. Run all cells in order for reproduction.
4. **Open the dashboard:** `dashboard/Saudi_Domestic_Tourism_Visual_Analytics.pbix` in a compatible Power BI Desktop for Windows. Use the page navigator. Pages 1–3 include month, region, destination type slicers and reset; page 4 is fixed to the test period. If refresh fails, update the data source paths to the local exported files (see below). The report is not live-connected to the notebook.
5. **Before submission:** follow `evaluation/Dashboard_Test_Report.md` and review `evaluation/Final_Rubric_Checklist.md`; confirm actual interaction checks, AI disclosure, source/license caveat, and private sharing permissions. Do not label pending items as passed without testing.

## Python reproduction (Windows / PowerShell)
Open PowerShell or the VS Code terminal at the extracted project root (the directory that contains `tourism_analysis.ipynb`). The original environment used Python 3.13.7. Install a compatible Python if needed.

```powershell
py -3.13 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m jupyter lab
```

If the activation script is blocked, use `.venv\Scripts\python.exe -m pip install -r requirements.txt` and `.venv\Scripts\python.exe -m jupyter lab`, or select that interpreter/kernel in VS Code. Open `tourism_analysis.ipynb` and choose the `.venv` kernel. Use **Restart Kernel and Run All**. The notebook expects `data/raw/Domestic Tourists Number  by Destination.csv` (two spaces before `by`) relative to the project root. It writes processed data, charts, metrics and model files to the existing directories. Back up original outputs before rerunning if you want to preserve the submission snapshot. Allow roughly 1–3 minutes on a typical desktop once the dependencies are installed; installation and Power BI refresh times vary. No random split or stochastic fitting is used, so a random seed is not applicable. See `environment/Software_Versions.md` for original and verification environments. If exact versions cannot be installed, use `environment/requirements_verification.txt` in a separate compatible environment; do not assume saved model compatibility across versions.

## Power BI refresh and troubleshooting
- First open the PBIX using its saved imported data; no refresh is necessary just to inspect the saved view if the file opens successfully. Use **View → Fit to page** where useful.
- For reproduction after running Python, select **Transform data → Data source settings → Change source** or edit each query's Source step. Map each local CSV to the corresponding `data/processed/` or `outputs/modeling/` file. Preserve column names, data types, measures and relationships. Close & Apply, then Refresh and compare to the headline checks. The exact original machine path is not required.
- On Windows, open with a sufficiently recent Desktop version; PBIX settings identify version 2.160.776.0 / report release 2026.11. If a different release cannot open it, use the original or newer compatible installation. This package was inspected statically outside Windows; final Desktop refresh and keyboard navigation still require a local check.
- If a plot has no points after filtering, check scope and reset filters. Training rows deliberately have blank test prediction fields. Do not replace blanks with zero or include training rows in test metrics. If a source is unavailable, use the backup screenshots and PDF slides; do not present them as interactive.

## Folder map
```text
README.md
requirements.txt
.gitignore
tourism_analysis.ipynb
report/Final_Report.pdf
report/Final_Report.docx
report/latex_source/             # main.tex, report.md, figures, build notes
presentation/                   # PDF, PPTX, self-contained HTML
dashboard/                     # editable PBIX and exported theme
data/raw/                      # unchanged local CSV; restricted pending license confirmation
data/processed/                # analytical + dashboard CSVs
data/Data_Dictionary.csv
data/Data_Source_and_License.md
outputs/data_quality_audit.csv
outputs/aggregate_reconciliation.csv
outputs/eda/                   # original charts and tables
outputs/modeling/              # metrics, predictions, metadata, joblib model artifacts
evaluation/                    # audit, tests, design history, rubric and decision log
environment/                   # versions and verification dependencies
citations_and_AI_disclosure/   # references, AI statement, interaction summary
backup_demo/                   # four static dashboard views
```

## Source and distribution
The supplied CSV header identifies *Domestic Tourists Number & Spending by Destination—Main Governorate*, last updated 3 March 2024, 2023 data preliminary. Prior report identifies Saudi Open Data Portal: https://open.data.gov.sa/en/publishers/acf00fb7-22fb (publisher landing page, not a verified direct dataset URL). Original report recorded access in 2025; exact original download day, source-specific license, full definitions, and landing page remain unverified. See `data/Data_Source_and_License.md`. Use this package only for authorized academic assessment. Keep GitHub private; grant the instructor access if required. Do not make the raw, processed, data-bearing PBIX, figures, models or exports public until the source-specific permissions are confirmed. If public access is required, obtain permission or prepare a compliant retrieval-only version. Do not upload `.venv`, caches, credentials, or unrelated files.

## Verification and academic integrity
Original student notebook, CSVs, model artifacts and PBIX were preserved. All code cells were replayed sequentially in a separate environment on 13 Dec 2026 (not a Power BI run); headline metrics agree with the submission. PBIX page definitions and screenshots were inspected; actual Windows Desktop functionality still requires local checks as listed in the test report. The disclosure in `citations_and_AI_disclosure/AI_Use_Statement.md` must be reviewed by the student before submission. No AI is to answer oral-defense questions.
