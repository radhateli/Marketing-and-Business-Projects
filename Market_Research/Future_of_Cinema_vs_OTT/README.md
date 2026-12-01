# Future of Cinema vs OTT 🎬

**A marketing research and consumer behaviour analytics project** exploring stated preferences for theatrical releases, standard OTT releases and premium video-on-demand (PVOD).

## Business question
How do consumers in the survey choose between cinema, OTT and same-day premium OTT for a hypothetical blockbuster, and what does this suggest for release-window and pricing experiments?

## Quick snapshot
- Survey responses: **88**
- Cinema choice: **40 (45.5%)**
- Standard OTT choice: **34 (38.6%)**
- PVOD choice: **7 (8.0%)**
- Other / unspecified: **7 (8.0%)**

These are sample descriptions, not population estimates. The sample is concentrated among respondents aged 15–24 and students.

## Repository structure
```text
Future_of_Cinema_vs_OTT/
├── Survey_Data.xlsx
├── Survey_Data_Cleaned.csv       # notebook input
├── notebooks/
│   ├── 00_Project_Setup_and_Data_Audit.ipynb
│   ├── 01_Exploratory_Data_Analysis.ipynb
│   ├── 02_Statistical_Analysis_and_Robustness.ipynb
│   └── 03_Marketing_Insights_and_Recommendations.ipynb
├── outputs/
│   ├── figures/
│   └── tables/
├── reports/Project_Report.md
├── presentation/Presentation_Outline.md
├── requirements.txt
└── README.md
```

## Notebook sequence
1. **Project setup & audit** — project framing, data profile and quality checks.
2. **EDA** — audience profile, channel choice, segments and attitudes.
3. **Statistical analysis** — association diagnostics, Spearman correlations and assumptions.
4. **Marketing insights** — commercial implications, experiments and KPIs.

## Run locally
From this project folder:
```bash
pip install -r requirements.txt
jupyter lab
```
Open the notebook files under `notebooks/` and run them in numeric order. The notebooks detect the project root whether Jupyter starts in this folder or the notebooks subfolder.

## Key caveats
- Convenience survey sample, not a representative national sample.
- Stated preference is not observed purchasing behaviour.
- Sparse cross-tab cells make ordinary chi-square p-values unreliable.
- One ambiguous OTT-user response is preserved separately.
- The earlier numeric OTT-hours mapping missed `Less than 1 hour`; use categorical hours.
- Likert missing values are not imputed.

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, Jupyter Notebook.

## Author
Radha Teli | Marketing Research & Business Analytics Portfolio
