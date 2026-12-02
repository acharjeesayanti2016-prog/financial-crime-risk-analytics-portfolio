# KYC / AML / Financial Crime Risk Analytics — Technical Portfolio

Prepared for Sayanti Acharjee using the professional experience and skills represented in the supplied CVs.

## What's included
- `data/synthetic_customers.csv` — 2,500 synthetic customer records.
- `data/synthetic_transactions.csv` — 30,000 synthetic transaction records.
- `sql/aml_kyc_analysis.sql` — PostgreSQL examples: customer risk segmentation, rolling transaction monitoring, outlier screening, KYC ageing and data quality checks.
- `notebooks/AML_Risk_Modelling_Lab.ipynb` — exploratory analysis, logistic regression, random forest and Isolation Forest.
- `notebooks/run_aml_models.py` — script version of the modelling workflow.
- `powerbi/PowerBI_KYC_AML_Dashboard_Blueprint.md` — star schema, dashboard page design, DAX measures, metric definitions and security controls.
- `case_studies/Synthetic_EDD_Case_Study.md` — structured EDD review simulation.
- `case_studies/Synthetic_Transaction_Monitoring_Case_Study.md` — transaction alert review simulation.

## Quick start
1. Install Python 3.10+.
2. Install packages: `pip install pandas numpy matplotlib scikit-learn jupyter`.
3. Open `notebooks/AML_Risk_Modelling_Lab.ipynb` in Jupyter, or run `python notebooks/run_aml_models.py` from the repository root.
4. Load the two CSV files into PostgreSQL and execute sections of `sql/aml_kyc_analysis.sql`.
5. Build the Power BI report using the blueprint and DAX measures.

## Suggested GitHub repository name
`financial-crime-risk-analytics-portfolio`

## Suggested GitHub description
`Synthetic KYC, AML, EDD, transaction monitoring, SQL, Python and statistical modelling portfolio.`

## Important professional integrity and safety notes
- All datasets and case studies in this repository are synthetic and created for demonstration.
- Synthetic labels do not represent suspicious activity, SAR/STR outcomes, regulatory findings or customer risk determinations.
- The projects are not claims of investigations or model deployments completed at Axis Bank or Amazon.
- Employment experience and metrics should remain exactly as supported by the final CV; verify all figures before publishing.
- Never publish confidential customer information, internal employer data, restricted SOPs, proprietary source code or screenshots from employer systems.
- A model score or anomaly is a triage signal, not proof of financial crime. Human review, documented rationale and approved governance are essential.
