---
title: "Saudi Domestic Tourism"
subtitle: "Visual Analytics of Demand and Spending Across Destinations (January–September 2023)"
author: "Ala Alsagoor — Academic Number 447300049"
date: "13 December 2026"
lang: en-US
---

# Abstract {.unnumbered}

Tourism planners require accessible evidence about where visitor demand and expenditure are concentrated and how consistently the two measures move together. This project examines domestic overnight visitor counts and tourism expenditure across Saudi Arabia from January to September 2023 using an aggregate, preliminary dataset distributed through the Saudi Open Data Portal. A reproducible Python workflow transforms a bilingual spreadsheet-style CSV into 369 destination-month observations covering 41 destination categories in 13 administrative regions. Structural validation and reconciliation against published national totals precede exploratory analysis. Simple linear regression estimates spending from observed tourist volume using January–June for training and July–September for testing, with a training-mean baseline. A four-page Power BI report presents national indicators, geographic comparisons, temporal relationships and model diagnostics. Makkah and Riyadh account for 47.1% of recorded tourist volume and 51.7% of spending; June is the observed peak. Regression improves test MAE by 59.1% but produces 35 negative estimates. The product supports prioritization of further investigation, not automated forecasts or causal claims. The short preliminary observation window and unverified detailed statistical definitions and source-specific licensing constrain generalization and dissemination.

**Keywords:** domestic tourism; visual analytics; Power BI; exploratory data analysis; linear regression; decision support.

# Problem framing and audience

National totals conceal geographic demand and expenditure variation. This exploratory decision-support product helps tourism planners and analysts identify destinations and months for further demand, capacity or spending investigations; it does not prescribe allocations or estimate causal policy impacts.

The primary research question is: **How does the relationship between domestic tourist volume and tourism spending vary across Saudi destinations during January–September 2023, and how can these variations inform priorities for further tourism planning and analysis?** Two supporting questions guide the work. SAQ1 asks how domestic tourist volume, total tourism spending and, where valid, spending per tourist vary across destinations and months. SAQ2 asks how accurately spending can be estimated using tourist volume through regression compared with a baseline, and where the largest estimation errors occur. Spending per tourist is not promoted as a validated visitor-level measure because the detailed statistical definitions remain unavailable. The aggregate ratio can be calculated from the recorded numerator and denominator but is not presented as an average for unique individuals.

The analytical unit is a region-qualified destination category per month. Abstract tasks include retrieving totals, comparing regions, exploring patterns and relationships, and assessing estimation reliability (Alsulaiman, 2026a). Success requires reconciled data, chronological baseline evaluation, four coherent dashboard views, documented revisions and reproducibility. Live interaction testing is a separate acceptance step.

# Data provenance, structure and ethics

The source file is `Domestic Tourists Number  by Destination.csv`, whose embedded title is *Domestic Tourists Number & Spending by Destination—Main Governorate*. Its header records a last update of 3 March 2024 and explicitly identifies 2023 figures as preliminary (Domestic tourists number & spending by destination, 2024). The previous student report identifies the Saudi Open Data Portal publisher page as the acquisition route and records access in 2025 (Alsagoor, 2025). The supplied local CSV was reused in December 2026; the exact initial download day, publisher-specific dataset landing page, detailed definitions and source-specific license have not been independently established. These facts are recorded rather than replaced by assumptions. The local raw copy is included for authorized course assessment; public redistribution of raw data, derived tables or embedded dashboard data should be withheld until the applicable permissions are confirmed.

The wide file has 36 rows and 49 columns, combining bilingual geographic headers, month and indicator fields, destination measures, a national total column and metadata. The retained measures are labelled *Tourists Number (Overnight Visitors)* and *Tourists Spending (SAR)*. The counts are treated as recorded visitor counts, not necessarily unique people, because the counting method is not specified in the local metadata. Spending is in nominal Saudi riyals as labelled by the source; no conversion, inflation adjustment or external economic survey is applied. Categories comprise 28 named destinations and 13 region-specific “Other” groups. “Other” is a residual geographic category, not a single named destination or evidence of missing data. The parent region and destination together identify a category, avoiding ambiguities between similarly named groups.

The aggregate records contain no names or individual itineraries. Geographic coverage does not establish representativeness of all travelers. October–December are unavailable and are not converted into zero. Trip purpose, duration, prices and visitor composition are unmeasured factors.

# Data preparation and validation

`tourism_analysis.ipynb` reads the CSV as strings without conventional headers. Region labels are carried across destination columns; destination labels are trimmed and classified as Named Destination or Other. A source-column mapping covers 41 categories, excluding the national total column.

The measurement section is extracted below the headers. Year and month labels are forward-filled to associate the two indicator rows with their reporting month, but the study is then explicitly restricted to 2023 and the nine valid month names. The aggregate rows at the end of the source are excluded by that restriction. In the earlier statistics project, forward-filling without this restriction allowed the period total to appear as December; the apparent December spike and in-sample regression result were therefore not valid evidence for the current study (Alsagoor, 2025). The revised code fixes the analytical grain rather than simply changing a chart label.

A melt operation converts the destination columns into a long measurement table. The geographic mapping is attached using a validated many-to-one join. Indicator labels are mapped to standardized fields, commas and whitespace are removed from the values, and numeric conversion is checked for missing, nonpositive and noninteger results. A pivot combines the two measures at the destination-month key. The chronological month number and a first-of-month date support correct ordering and temporal splits. The final dataset has nine fields and 369 rows; there is one observation for each of 41 categories in each of nine months. Assertions check key uniqueness, full category coverage, month coverage, valid measures and consistent record counts. No valid monthly destination observations are imputed or discarded.

| Validation | Result |
|:--|:--|
| Destination-month rows / categories / regions | 369 / 41 / 13 |
| Valid months | 9 (January–September) |
| Missing values / duplicate analytical keys | 0 / 0 |
| Nonpositive tourist or spending values | 0 |
| Maximum monthly visitor-count discrepancy | 0 |
| Maximum monthly spending discrepancy | SAR 4 |

Published totals are joined one-to-one to monthly destination sums. Differences of up to SAR 4 are recorded without forcing equality in `outputs/aggregate_reconciliation.csv`; destination-derived totals are used throughout. Reconciliation establishes internal consistency, not independent source accuracy. Raw data remain unchanged.

# Exploratory data analysis

At destination-month grain, volume has median 65,987 and mean 161,750; expenditure has median SAR 94.08 million and mean SAR 242.36 million. Positive skewness (2.20 and 3.91 respectively) motivates histograms and boxplots rather than relying on means alone (Alsulaiman, 2026b).

![Distribution of tourist volume and spending at destination-month grain. Source: notebook EDA, 369 observations.](figures/01_distributions.png){width=98%}

The 1.5 × IQR rule flags 25 volume and 28 spending observations (possibly overlapping). High demand is not automatically an error; all are retained in primary analysis. The exported outlier tables document flags and thresholds, and a training-only sensitivity experiment examines their influence.

Across the full observation window, the destination-derived totals are 59,685,789 recorded overnight visitor counts and SAR 89,429,213,712 in spending. Makkah Province ranks first by both measures, with 16,865,977 counts and SAR 25.91 billion; Riyadh Province follows with 11,261,924 and SAR 20.34 billion. Together they account for about 47.1% of recorded counts and 51.7% of spending. At the category level, Riyadh leads both volume and spending, followed by Jeddah and Makkah. Named destinations account for 79.8% of counts and 82.8% of spending; the remainder is assigned to the “Other” categories. The shares are contributions to the recorded totals, not estimates of geographic market penetration.

June is the maximum observed month for volume (9,341,836) and spending (SAR 19.02 billion); May is the minimum observed month for both (4,900,070 and SAR 6.98 billion). The time series is limited to one partial year, so the June peak is an observed pattern, not evidence of recurring annual seasonality. Separate time-series charts preserve each measure's units and avoid the misleading visual alignment that can occur when independently scaled quantities are combined on a dual-axis chart (Alsulaiman, 2026c).

![Monthly trends over the nine available months; common chronological ordering, separate units. Source: notebook EDA.](figures/05_monthly_trends.png){width=85%}

Pearson correlation across all 369 observations is 0.9302 and Spearman correlation is 0.9608. Their agreement supports a strong positive association, although neither establishes causality. Regional Pearson coefficients range from approximately 0.593 in Jazan to 0.983 in Hail, with differing numbers of observations and category mixes. The pooled association can partly reflect differences in destination scale; it does not imply that each region follows one common spending relationship. The observed dispersion and skew motivate an interpretable model and regional error analysis rather than reliance on correlation alone.

# Modeling and evaluation

Ordinary least squares with intercept estimates `Spending_SAR` from `Tourists` using scikit-learn's `LinearRegression` (scikit-learn developers, n.d.-b). `DummyRegressor(strategy="mean")` predicts training-mean spending regardless of volume (scikit-learn developers, n.d.-a). Both models use 246 January–June training and 123 July–September test observations, deterministically separated without shared row indices. Recurring categories mean the holdout tests later observations of known categories, not unseen destinations. Future volume is not predicted.

The primary fitted equation, in SAR, is approximately

$$\widehat{Spending}=-53,995,108.06+1,958.9361\times Tourists.$$

The coefficient is a fitted aggregate association, not a causal spending effect of one extra person. The negative intercept is a warning: for counts below roughly 27,563, this unconstrained model can predict impossible negative expenditure. Predictions are preserved, rather than silently clipped, to expose the limitation. MAE measures the average absolute error in SAR, RMSE emphasizes larger errors, and R² measures improvement in squared-error fit relative to the test target mean. Negative R² is possible. The model parameters and versions are recorded in the metadata; no random seed is needed for this deterministic fit and split.

| Test metric | Mean baseline | Linear regression |
|:--|--:|--:|
| R² | -0.0159 | 0.7891 |
| MAE (million SAR) | 239.55 | 97.88 |
| RMSE (million SAR) | 342.55 | 156.06 |

Test MAE and RMSE decline by 59.14% and 54.44% respectively relative to the baseline. Training R² is 0.8724, higher than the test R², indicating that fit is less strong in the later window. The held-out results justify volume as an informative predictor but do not establish precise operational accuracy. There are 35 negative test predictions (28.46% of 123), 66 underestimates and 57 overestimates. The actual-versus-predicted and residual views make error magnitude and direction visible, including departures from the identity line. The primary model is retained as the transparent full-training reference rather than selected solely by the most favorable metric.

![Actual versus predicted spending on the held-out period; the diagonal is the perfect-prediction reference. Source: notebook modeling.](figures/09_actual_vs_predicted.png){width=83%}

Riyadh has the highest regional absolute MAE (SAR 262.55 million), followed by Makkah (SAR 237.59 million); Madinah has the highest regional weighted absolute percentage error (WAPE, about 99.9%). WAPE divides the sum of absolute errors by the sum of actual expenditure, so it complements absolute MAE when comparing differently sized regions. Makkah destination has the highest destination-level MAE, whereas Jeddah in August has the largest individual error: actual SAR 1.007 billion versus estimated SAR 1.560 billion. August has the highest monthly MAE. Aggregate monthly predictions exceed actual spending in each test month, even though underestimates are more numerous at individual level; error counts alone therefore conceal differences in magnitude.

A diagnostic sensitivity analysis flags training observations outside 1.5 × IQR bounds for either variable, calculated exclusively from January–June. Removing 21 flagged training rows leaves 225 observations; the original 123 test rows are retained unchanged. Test R² becomes 0.9184, MAE SAR 57.99 million and RMSE SAR 97.08 million, with no negative estimates (independently recomputed from the sensitivity fit). This experiment illustrates influence of the training distribution but is not an independently validated replacement model: the same test window is reused for comparison. Neither fit supplies calibrated prediction intervals. Residuals, subgroup errors, the sensitivity contrast and explicit validity counts communicate uncertainty and limitations without implying a formal probability guarantee.

# Visualization design and implementation

The four-page report progresses from overview to detail, relationships and reliability. Navy headers, neutral canvas, teal volume/model performance, ochre expenditure and restrained red invalid predictions create hierarchy; labels, units and position complement color. Active-page navigation and source footers convey context (Alsulaiman, 2026a, 2026b, 2026c, 2026d).

**Page 1 — National Tourism Overview.** Four KPI cards establish scale and coverage. Two aligned monthly line charts encode time by ordered position and quantitative values by vertical position, using separate axes for counts and SAR. Month, region and destination-type slicers support targeted exploration and the reset action restores the page context. The fixed Key Findings block is explicitly labelled full study period, preventing a filtered subset from being mistaken for a recomputed narrative. A dual-axis line chart was rejected in favor of separate views, which preserve units and reduce arbitrary scale alignment.

**Page 2 — Geographic & Destination Analysis.** Sorted horizontal bars support ranking of regions using common-scale length; the hierarchical matrix permits region-to-destination expansion and provides exact values with in-cell bars. The two stacked share bars distinguish named destinations from residual categories using labelled percentages. A choropleth was not used: the task is precise comparison of absolute totals, not area-normalized rates, and an area-based map could exaggerate the visual prominence of geographically large regions. Bars and a matrix avoid boundary-file and normalization assumptions. “Other” remains visible to prevent named categories being misinterpreted as full coverage.

**Page 3 — Temporal Patterns & Relationships.** A destination-month scatterplot exposes the association and dispersion; Pearson r and observation count summarize its scope. A region-by-month heatmap matrix preserves exact counts while sequential shading supports scanning. The color scale is labelled as filter-dependent; readers should not compare a particular shade between different filter contexts as an absolute value. The scatterplot's spending axis is in billions of SAR, although its rounded tick display may repeat labels; the Python scatterplot provides a more precise reference. Filters enable narrower comparisons, while the full-period narrative explicitly remains fixed.

**Page 4 — Model Performance & Decision Support.** The test period and predictor are prominently specified. Error bars compare regression with baseline in the same units, regional MAE bars expose variation, and actual-versus-predicted points distinguish over- and underestimation. A zero reference and a labelled validity bar expose negative predictions; the notebook additionally supplies the identity diagonal and residual charts. A compact table contrasts the primary and sensitivity results. This page intentionally has a fixed test scope and no exploratory slicers, so headline test metrics are not silently reinterpreted as training scores. A limitation note explains why the diagnostic fit does not replace the primary model.

The PBIX stores four page definitions and a theme. A validated one-to-one merge attaches test predictions to descriptive data; training prediction fields remain blank. The editable PBIX and notebook are authoritative; screenshots are noninteractive fallbacks. Live cross-filter, keyboard and refresh behavior require Desktop checks.

# Findings and decision support

An analyst can start with the June peak, then narrow region or destination category. The concentration in Makkah and Riyadh justifies investigating high-demand workloads first; the matrix distinguishes named and residual categories. This prioritization does not establish that lower-volume regions need fewer services.

The relationship page motivates investigation of local variation. Despite lower MAE than baseline, invalid predictions and substantial errors rule out automatic allocations. Jeddah's August overestimate of SAR 553.43 million is a signal for investigation, not a corrected statistic. Subsequent modeling needs longer coverage, additional explanatory measures, nonnegative specifications and fresh validation.

# Evaluation and design iteration

A heuristic evaluation was conducted against the course criteria: factual consistency, task fit, perceptual legibility, scope, filter feedback, model validity and reproducibility. Static inspection of the four supplied screenshots was combined with review of the PBIX page definitions and an independent rerun of the notebook code in a separate environment. The analysis replay reproduces the headline totals and primary model predictions to floating-point precision. The PBIX definitions confirm three slicers and a ClearAllSlicers action on each of Pages 1–3, page navigation on all four pages, and the intended visual types. This confirms configuration, not live response. A prior Page 1 test recorded that selecting June updated the national KPIs to 9.34 million and SAR 19.02 billion and clearing restored full-period values. Final live task testing for the remaining pages is recorded separately as pending unless confirmed by the student.

Two substantive revisions are supported by the documented development history and final product. First, the earlier aggregate-based monthly analysis mixed the period total into December and used dual-axis comparison. Analytical validation revealed the incorrect temporal grain and the risk of false alignment. The revised data pipeline restricts the period and the final overview uses separate chronological lines; the effect is that the observed June peak and independent units are correctly presented. Second, during the Page 1 implementation the spending chart was initially bound to an incorrect measure. The Y-axis was corrected to Total Spending and overlapping data labels were removed; the final chart and exported monthly data agree on the June peak of SAR 19.02 billion. This addresses semantic accuracy and readability, not mere decoration. The design history is documented as an internal critique, not an external participant study.

The evaluation also identifies unresolved issues: rounded spending ticks on the Page 3 scatterplot, no identity diagonal on the Power BI actual-versus-predicted plot, and unverified keyboard navigation and alt text. Static alternatives and the notebook's identity and residual views mitigate the first two; live validation remains necessary. The accompanying test protocol specifies expected values and separates observed, independently computed and pending evidence. No participant counts, timing results or usability scores are fabricated.

# Limitations and responsible communication

Preliminary partial-year data and recurring categories limit independence and generalization. Correlation and regression are associational; confounding and regional composition limit inference. Absolute totals favor larger destinations and WAPE depends on denominators; neither defines need or fairness. Invalid estimates are disclosed, sensitivity is diagnostic, and public release requires license verification. Human analysts retain decision responsibility.

# Reproducibility

The submission includes the original notebook, local source and processed CSVs, quality and reconciliation records, EDA tables and figures, trained joblib artifacts, evaluation tables, test predictions, editable PBIX, theme, report, presentation and backup screenshots. The README specifies the working directory, installation, execution order and refresh troubleshooting. The original recorded environment is Python 3.13.7, pandas 3.1.2, NumPy 2.5.5 and scikit-learn 1.10.0, with other package versions documented separately. The code was replayed in a different recorded environment; the original files were preserved. Saved models should only be loaded from trusted sources with compatible versions. The Power BI report may need its local CSV paths updated before refresh. The notebook exports provide exact numerical evidence independently of the visualization interface.

The separate AI use statement and interaction log are included in the accompanying submission package.

# Conclusion

The project extends an earlier national-level exercise into validated destination-month analytics. It identifies geographic concentration, the June peak and a strong spending–volume association. Regression improves on baseline but is unsuitable for automated decisions given its errors, negative estimates and short coverage. Power BI links verified data, interpretable analysis, visual design and bounded planning decisions.

# References {.unnumbered}

Alsagoor, A. (2025). *Quantitative analysis of tourism dynamics in Saudi Arabia: Descriptive trends, correlation patterns, and regression modeling* [Unpublished course project report]. Najran University.

Alsulaiman, A. (2026a). *Data Visualization final course project guidelines and Week 1 foundations of data visualization* [Course materials]. Najran University.

Alsulaiman, A. (2026b). *Weeks 2–3: Visual encodings, perception, distributions, relationships and uncertainty* [Course lectures and laboratory materials]. Najran University.

Alsulaiman, A. (2026c). *Week 5: Temporal data and storytelling* [Course lecture and laboratory materials]. Najran University.

Alsulaiman, A. (2026d). *Weeks 4 and 6: Interaction, animation, evaluation and geospatial visualization* [Course lectures and laboratory materials]. Najran University.

*Domestic tourists number & spending by destination—main governorate* [Data set]. (2024, March 3). Saudi Open Data Portal (publisher landing page identified in the previous project; exact dataset page and license unverified). <https://open.data.gov.sa/en/publishers/acf00fb7-22fb>

Microsoft. (n.d.). *Power BI documentation*. <https://learn.microsoft.com/en-us/power-bi/>

pandas development team. (n.d.). *pandas documentation*. <https://pandas.pydata.org/docs/>

scikit-learn developers. (n.d.-a). *DummyRegressor*. <https://scikit-learn.org/stable/modules/generated/sklearn.dummy.DummyRegressor.html>

scikit-learn developers. (n.d.-b). *LinearRegression*. <https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html>

\clearpage

# Appendix A. Final dashboard views {.unnumbered}

The following four figures are supplied screenshots of the editable Power BI report. The full-resolution originals are also in `backup_demo/`. The static images do not simulate live filters.

![Page 1. National Tourism Overview — full study period.](figures/dashboard_page_01.png){width=100%}

\clearpage

![Page 2. Geographic & Destination Analysis — full study period.](figures/dashboard_page_02.png){width=100%}

\clearpage

![Page 3. Temporal Patterns & Relationships — full study period.](figures/dashboard_page_03.png){width=100%}

\clearpage

![Page 4. Model Performance & Decision Support — July–September test period.](figures/dashboard_page_04.png){width=100%}
