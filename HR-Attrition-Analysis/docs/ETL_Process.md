# ETL Process — Power Query Steps

Documented steps taken in Power Query Editor to clean and feature-engineer the raw HR Attrition dataset.

## 1. Load Source
- Get Data → Text/CSV → the HR Attrition CSV

## 2. Clean the `Employees` query

| Step | Action | Why |
|---|---|---|
| 1 | Promote headers | Usually automatic for this file, but verify |
| 2 | Change types: `Age`, `MonthlyIncome`, `DistanceFromHome`, `YearsAtCompany`, satisfaction fields → Whole Number; `Attrition`, `Department`, `JobRole`, `OverTime`, `Gender` → Text | Correct typing needed for aggregation and grouping |
| 3 | Remove constant columns: `EmployeeCount`, `Over18`, `StandardHours` | These carry no variance across the dataset — zero analytical value, just noise |
| 4 | Remove Duplicates on `EmployeeNumber` | Avoid double-counting in KPIs |
| 5 | Add Custom Column: `Attrition Flag = if [Attrition] = "Yes" then 1 else 0` | Makes attrition-rate DAX (and quick visual checks) much simpler — can average this column directly |
| 6 | Add Conditional Column: bucket `JobSatisfaction`/`EnvironmentSatisfaction`/`WorkLifeBalance` (1→Low, 2→Medium, 3→High, 4→Very High) | Turns numeric scale into readable labels for chart legends/axes |
| 7 | Add Conditional Column: bucket `Age` into ranges (18–25, 26–35, 36–45, 46–55, 56+) | Cleaner axis grouping than raw age, avoids a 40-category bar chart |
| 8 | Trim/Clean text columns if needed | Standard hygiene step |

## 3. Close & Apply
- Confirm table name: `Employees`

## 4. Data Model
- Single flat table is sufficient here — no relationships needed. If you want a slightly more layered model, you could split `JobRole`/`Department` into a small dimension table, but it's not required by this dataset's structure. Note in your README that this was a deliberate choice, not an oversight.

---

**Note on data quality decisions:** This dataset is unusually clean (IBM curated it for a Kaggle competition, no missing values), so most of your "decisions" here are about feature engineering (bucketing) rather than fixing broken data — worth stating that explicitly, since it shows you can tell the difference.
