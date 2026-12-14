# Design iteration log (internal analytical validation and critique)

No external participant testing is claimed. This documents meaningful changes supported by the prior workflow, student implementation history and the final product.

| Revision | Evidence / problem | Decision | Effect / evidence |
|---|---|---|---|
| 1 — correct temporal grain and display | Earlier statistics code forward-filled month labels without excluding the aggregate row; period total appeared as December. Previous report used a dual-axis time view. | Rebuild on valid Jan–Sep destination-month observations; exclude aggregate rows from the analysis; use two separate time-series views with labelled units. | Reconciliation confirms 9 months and exact tourist totals; final Page 1 shows June as the peak and no fictitious December value. Evidence: original prior report, notebook preparation/EDA, `aggregate_reconciliation.csv`, Page 1 screenshot. |
| 2 — correct expenditure encoding and legibility | During Page 1 implementation, the spending chart was initially connected to an incorrect Y-axis measure and overlapping point labels impaired reading. | Bind Y-axis to Total Spending and remove overlapping data labels. | The final monthly spending chart matches the June peak SAR 19.02bn in `monthly_summary.csv`; separate axes preserve units. Student confirmed correction in implementation conversation; final screenshot corroborates. |

Further review items (not claimed as implemented): more precise billion tick labels on Page 3 scatterplot; identity line on Page 4 actual-versus-predicted scatter if supported; keyboard/alt-text verification. The notebook includes a diagonal identity line and exact units. The final submission can use its static plots as supplemental evidence. If you made further confirmed revisions, append only actual evidence, decision and effect.
