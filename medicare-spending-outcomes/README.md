# Does Spending More on Medicare Patients Buy Better Outcomes?

An exploratory data analysis of US hospitals, comparing Medicare spending efficiency
(MSPB) against quality outcomes (mortality, safety, complications) to test whether
higher healthcare spending is associated with better patient outcomes.

## Question

Across US hospitals, does higher Medicare spending per patient correlate with
better quality outcomes — or are we paying more for the same (or worse) care?

## Data sources

All data is publicly available from the [CMS Provider Data Catalog](https://data.cms.gov/provider-data/topics/hospitals):

| File | Description |
|---|---|
| `Medicare_Hospital_Spending_Per_Patient-Hospital.csv` | Medicare Spending Per Beneficiary (MSPB) score per hospital |
| `Hospital_General_Information.csv` | Star ratings, ownership type, hospital characteristics |
| `Complications_and_Deaths-Hospital.csv` | Mortality, safety, and complication rate measures (long format) |

## Project structure

```
├── data/
│   ├── raw/          # Original CMS CSV downloads, untouched
│   └── processed/     # Cleaned, merged analysis-ready dataset
├── notebooks/
│   └── 01_spending_vs_outcomes.ipynb   # Main analysis notebook
├── requirements.txt
└── README.md
```

## Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/01_spending_vs_outcomes.ipynb
```

## Status

🚧 In progress. Current findings:
- ~38% of hospitals lack a reliable MSPB score (small/critical-access hospitals) and are excluded
- Weak positive correlation between spending and mortality (r≈0.14) — i.e. no evidence
  that higher spending buys lower mortality
- Highest-spending decile of hospitals shows ~13% higher mortality than low-mid deciles

**Next up:** segmentation by ownership type, geographic mapping, confounder checks (hospital size, region).
