# Unemployment in India — Exploratory Data Analysis

Manual EDA on `Unemployment in India.csv` (`02_unemployment_analysis.ipynb`), focused on data hygiene, coverage checks, and the Rural vs. Urban lockdown shock.

## Key Findings
- **Pre-lockdown baseline (May 2019 – Feb 2020):** Structural gap persisted between Urban (~10%–12%) and Rural (~7%–9%) unemployment.
- **Lockdown shock (Apr–May 2020):** Both segments more than doubled; Rural plateaued (~21.75% → ~21.21%) while Urban climbed to its peak (~25.46% → ~28.40%).
- **Early rebound (Jun 2020):** Both dropped back near ~12%, still above pre-lockdown averages.
- **Labour participation & scissors effect:** Urban LPR fell from ~42% to ~32.88% in April 2020 before rebounding to ~36.23% in May and ~38.00% in June—explaining how the unemployment rate peaked in May even as employment volumes ticked up from ~8.25 Cr to ~8.80 Cr.
- **Regional outliers:** Puducherry showed the largest delta (+73.82 pts vs. baseline), ahead of Jharkhand (+42.84), Tamil Nadu (+38.02), and Bihar (+33.41).

## Caveats & Data Hygiene
- **Header & string whitespace:** Column names and text fields had leading spaces; headers and `Date` parsing must stay in order to avoid `KeyError` or `Series` overwrites.
- **Coverage stability:** Monthly `Region` counts stayed roughly consistent (24–28 per `Area`), so the spike is not purely a reporting dropout artifact.
- **Unweighted averages & outliers:** Treat Puducherry and raw `Estimated Employed` sums as directional—verify `Area` completeness for top-delta regions before drawing policy conclusions.
- **Plot tick note:** Matplotlib's default datetime formatting on the third subplot shifts the final tick label to `2020-07` even though the dataset ends on `2020-06-30`.
