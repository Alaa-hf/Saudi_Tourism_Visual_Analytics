# Accessibility and responsible visualization review

Static review (screenshots + report definition) on 13 December 2026; live assistive-technology testing pending.

| Criterion | Evidence | Status |
|---|---|---|
| Text and information hierarchy | Titles, headers, cards, source notes, units | Visible in all 4 screenshots |
| Non-color encodings | Bar length, numeric labels, matrix values, axis positions, legend text and negative count | Present; scatter category differentiation may rely mainly on color in Power BI; notebook uses marker styles too |
| Contrast | Navy-on-white and white-on-navy visible; subdued gray small footer | Qualitative review only; no measured WCAG certification |
| Scales and denominators | Separate line axes, counts and SAR, share labels, test n | Present; Page 3 rounded ticks could be more precise |
| Context | Scope, full-period findings, page 4 fixed test period, reset controls | Configuration/static evidence; confirm live |
| Keyboard and alt text | Power BI Desktop support varies by visual | Pending local test; use written summaries and numerical tables as fallback |
| Ethics | Aggregate records; preliminary scope, pending definitions and license, no causal claims; invalid predictions exposed | Documented |
| Accessible alternatives | PDF report, original EDA tables/plots, backup PNGs, HTML slides with keyboard navigation and text alternatives | Included; verify locally |

The report does not claim universal accessibility compliance. In a live demo, zoom where required and verbally describe the key pattern and limitations rather than relying on color alone.
