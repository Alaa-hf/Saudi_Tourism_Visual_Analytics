# Dashboard evaluation and acceptance test record

**Method:** justified heuristic inspection of the supplied four screenshots, PBIX ZIP report definitions, and numerical output tables. Notebook code replayed separately. No external user study or unobserved timed result is claimed. A previously documented student implementation check on Page 1 reported correct June filtering and reset. Power BI Desktop runtime could not be launched in the verification environment, so configuration evidence is distinguished from live checks. Perform the following on the actual PBIX before submission and record the observed result.

| Task | Procedure and expected output | Evidence / current status |
|---|---|---|
| 1 National overview | Select June: 9,341,836 counts and SAR 19,021,590,990. Reset: 59,685,789 and SAR 89,429,213,712. | Prior Page 1 interaction check documented; static all-period totals match CSV. Repeat on final file to verify. |
| 2 Geographic drill and filtering | Page 2, clear filters. Expand Makkah Province in destination matrix: regional total 16,865,977 and SAR 25,908,365,549. Select Makkah; confirm charts, matrix and share denominator reflect selected context or clearly labelled intended context; reset. | Static layout and three slicers + reset action confirmed. Live expand/filter/reset pending. |
| 3 Relationship and temporal context | Page 3, no filters: r 0.9302, n 369. Select June: expect n=41 if no other filters; use heatmap to read Makkah June 2,670,155 visitor counts. Reset to n=369, r 0.9302. | CSV supports expected figures; static layout/slicers confirmed. Live filter response pending. |
| 4 Model reliability | Page 4: test R² 0.7891; MAE 97.88M; RMSE 156.06M; 35/123 negative (28.46%); baseline MAE 239.55M and RMSE 342.55M; sensitivity 225 train, 123 test. Confirm fixed July–September scope after navigating from a filtered earlier page. | Static dashboard values match notebook exports; page navigator configured. Live navigation and scope isolation pending. |
| 5 Refresh / backup | Open PBIX on presentation machine. If refreshing, resolve CSV paths, apply, refresh and verify totals; open PDF/HTML offline and all 4 PNG screenshots. | Files exist; HTML and PDF generated locally, but Windows PBIX refresh and target-machine backup check pending. |

## Heuristic findings
- Four clear analytical pages, context headers, fixed full-period captions, consistent semantic colors, units and ranked bars; matrix labels and values avoid color-only interpretation. The chosen charts match lookup, comparison, trend, relationship and model-error tasks.
- All dashboard headline values reviewed against original exported data and independent model refit. Page 4 model result table and error limits are visible.
- Page 3 scatterplot spending tick labels may repeat because of billion rounding; Python plot gives more precise axes. Page 4 lacks a diagonal perfect-prediction reference in Power BI; the notebook plot includes it. Full-page screenshots have small type on portrait-like pages: use Fit to page or zoom during demo. Test keyboard navigation/alternative text locally; do not claim full accessibility certification.
- Static PBIX inspection confirmed four page definitions, page navigators, three slicers and ClearAllSlicers action on each of Pages 1–3; Page 4 has no slicer. These checks do not prove DAX or interaction behavior at runtime.

## Record actual checks before submission
| Task | Actual result / observed value | Pass / fail | Date |
|---|---|---|---|
| 1 |  |  |  |
| 2 |  |  |  |
| 3 |  |  |  |
| 4 |  |  |  |
| 5 |  |  |  |

Do not mark unperformed tasks as passed. If a problem is found, correct it and record the evidence, decision and effect in `Design_Iteration_Log.md`.
