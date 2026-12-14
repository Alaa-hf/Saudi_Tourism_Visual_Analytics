# Data acquisition and provenance

| Field | Record |
|---|---|
| Dataset title (embedded header) | Domestic Tourists Number & Spending by Destination—Main Governorate |
| Supplied filename | Domestic Tourists Number  by Destination.csv |
| Source route supplied in prior report | Saudi Open Data Portal, https://open.data.gov.sa/en/publishers/acf00fb7-22fb |
| Last update in file | 3 March 2024 |
| Original retrieval | Accessed in 2025 per previous report; exact download date unknown |
| Current use | Local copy reused and audited in December 2026 |
| Data status | 2023 data is preliminary |
| Direct dataset landing page / specific license | Not independently verified; do not invent a license |
| Unit of observation | Region-qualified destination category × month |
| Population indicator | Domestic overnight visitor counts as labelled; unique-person definition not verified |
| Spending indicator | Tourists Spending (SAR), as labelled; detailed statistical definitions not verified |
| Coverage | January–September 2023, 13 regions, 41 categories (28 named + 13 Other) |
| Exclusions | Metadata, national aggregate column from analytical rows, non-study months and aggregate rows; no valid destination-month rows discarded |
| Privacy | Aggregate data; no person-level tourist records |

## Local retrieval and reconstruction
The original course report identified the publisher page above; the exact dataset page and source-specific license remain unresolved. Use the supplied unchanged CSV at `data/raw/Domestic Tourists Number  by Destination.csv` for the authorized academic reproduction. If obtaining it afresh, locate the dataset by its embedded title on the Saudi Open Data Portal, confirm the same update date/coverage/fields, record the actual dataset URL and retrieval date, and check the license before redistributing. The analysis depends on this specific CSV layout (36×49). The raw file and data-bearing derivatives are included for private academic assessment only; do not publicly distribute until permissions are established. If sharing is not permitted even privately, follow the provider's terms and share retrieval instructions instead.

## Analytical treatment
No missing-month imputation; October–December excluded. The raw source is unchanged. Reconciliation: national monthly tourist totals exact; maximum absolute expenditure difference SAR 4, retained transparently. `Other` is a regional residual destination category and not a single city. Spending per tourist is not promoted as a verified unique-person statistic because denominator definitions are pending. All measurements are nonnegative and nonzero in the retained data. No causal or full-year claims.
