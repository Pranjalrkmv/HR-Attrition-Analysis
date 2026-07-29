# Data Source

This project uses the **IBM HR Analytics Employee Attrition & Performance** dataset from Kaggle:

🔗 https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset

## File
- A single CSV — 1,470 rows, 35 columns. No mapping/lookup file needed.

## Why the raw data isn't committed to this repo
Kaggle datasets carry their own licensing terms, and raw data files also bloat git repos unnecessarily. Instead:

1. Download the CSV directly from the Kaggle link above (free account required).
2. Place it in this `data/` folder locally (this folder is git-ignored by default — see `.gitignore`).
3. Point Power BI's Get Data step at your local copy.

## Column Reference (selected columns used in this project)

| Column | Description |
|---|---|
| EmployeeNumber | Unique employee identifier |
| Age | Employee age |
| Attrition | Yes/No — whether the employee left |
| Department | Department (Sales, R&D, HR) |
| JobRole | Specific role within department |
| Gender / MaritalStatus | Demographics |
| MonthlyIncome / DailyRate / HourlyRate | Compensation fields |
| OverTime | Yes/No |
| DistanceFromHome | Commute distance |
| JobSatisfaction / EnvironmentSatisfaction / WorkLifeBalance | 1–4 scale satisfaction scores |
| YearsAtCompany / YearsInCurrentRole / YearsSinceLastPromotion | Tenure fields |
| NumCompaniesWorked | Career history |
| BusinessTravel | Travel frequency |
| EmployeeCount / Over18 / StandardHours | Constant columns — drop these, they carry no analytical signal |
