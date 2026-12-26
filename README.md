# Python Data Science Projects

Local data analysis and machine learning repository (`Student-boy143/python-data-science-projects`), built around `.venv` notebooks, manual data hygiene checks, and reproducible EDA.

## Projects

| Directory | Focus | Status | Key Notes |
| :--- | :--- | :--- | :--- |
| `IrisClassification/` | Iris flower classification | Completed | Earlier project in the repo; kept alongside the EDA workflow. |
| `UnemploymentAnalysis/` | Manual EDA on `Unemployment in India.csv` (`02_unemployment_analysis.ipynb`) | Completed | Whitespace/date cleanup, `Region.nunique()` coverage checks, Rural vs. Urban trends, `Estimated Employed` sums, LPR scissors-effect analysis, April–May 2020 shock ranking (`delta`), and 3-panel matplotlib charts. |

## Highlights from `UnemploymentAnalysis`
- **Structural gap & lockdown shock:** Urban unemployment ran above Rural pre-lockdown (~10%–12% vs. ~7%–9%), spiked in April–May 2020 (Rural plateaued ~21.75% → ~21.21%; Urban peaked at ~28.40%), and rebounded near ~12% by June 2020.
- **LPR vs. employment:** Urban LPR fell from ~42% to ~32.88% in April 2020 before rising to ~36.23% in May and ~38.00% in June, helping explain the May rate peak alongside a modest employment bounce.
- **Outliers & caveats:** Puducherry led the lockdown shock (`+73.82` pts), ahead of Jharkhand, Tamil Nadu, and Bihar. Treat directional sums and default matplotlib datetime tick labels on the final subplot with care.

## Setup (Windows / PowerShell)
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install pandas numpy matplotlib seaborn jupyter pytest
