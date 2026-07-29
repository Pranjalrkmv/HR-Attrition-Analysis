# 👥 HR Employee Attrition Analysis — Power BI Dashboard

An interactive Power BI dashboard analyzing employee attrition drivers — department/job-role hotspots, overtime impact, satisfaction correlation, and income gaps between attrited and retained employees.

![Dashboard Preview](docs/screenshots/dashboard-overview.png)
*(add a screenshot of your finished dashboard here — see docs/screenshots/)*

---

## 📊 Project Overview

This project explores IBM's [HR Analytics Employee Attrition dataset](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) to identify which factors most strongly predict employee attrition.

**Key questions explored:**
- What is the overall attrition rate, and which departments/job roles are hit hardest?
- Do employees who work overtime leave at a higher rate?
- Is there a measurable income gap between employees who leave and those who stay?
- How do satisfaction scores (job, environment, work-life balance) correlate with attrition?
- Is there an identifiable "high-risk" employee segment?

---

## 🛠️ Tools & Tech

- **Power BI Desktop** — dashboard design & DAX modeling
- **Power Query (M)** — ETL: cleaning, feature engineering (satisfaction/age bucketing)
- **DAX** — custom measures for attrition KPIs
- **Kaggle** — data source

---

## 📁 Repo Structure

```
HR-Attrition-Analysis/
├── README.md
├── data/
│   └── README.md          → where to download the dataset (not redistributed here)
├── docs/
│   ├── ETL_Process.md      → step-by-step Power Query cleaning + feature engineering
│   ├── DAX_Measures.md     → all DAX measures with explanations
│   └── screenshots/        → dashboard images for this README
├── dax/
│   └── measures.dax        → plain-text copy of all DAX code
└── PowerBI/
    └── HR_Attrition_Dashboard.pbix   → the actual Power BI file (add after building)
```

---

## 📈 Key Findings

*(fill these in with your own numbers once you've built the dashboard — see docs/DAX_Measures.md)*

- Analyzed attrition across **[X] employees**
- Overall attrition rate: **[Y]%**
- Employees working overtime showed a **[Z]** percentage-point higher attrition rate than those who don't
- **[W]%** income gap between attrited and retained employees
- High-risk segment (overtime + low job satisfaction) had an attrition rate **[V]x** the company average
- [Department/Job Role] showed the highest attrition among all groups analyzed

---

## 🔧 How to Reproduce

1. Download the dataset — see [`data/README.md`](data/README.md)
2. Open Power BI Desktop → Get Data → Text/CSV → load the raw file
3. Follow the ETL steps in [`docs/ETL_Process.md`](docs/ETL_Process.md)
4. Add the measures in [`docs/DAX_Measures.md`](docs/DAX_Measures.md) (or import `dax/measures.dax`)
5. Build visuals per the layout suggestions in this README / docs
6. Publish or export as `.pbix` into the `PowerBI/` folder

---

## 📝 Notes on Data Cleaning Decisions

*(This section is what actually gets discussed in interviews — document your reasoning)*
- Which constant/no-signal columns did you drop (`EmployeeCount`, `Over18`, `StandardHours`) and why?
- How did you bucket satisfaction scores and age into groups, and what thresholds did you pick?
- Any data quality issues you found and how you handled them?

---

## 📄 License

This project is for educational/portfolio purposes. The dataset itself is subject to its original [Kaggle license](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) — do not redistribute the raw data file in this repo; link to the source instead.
