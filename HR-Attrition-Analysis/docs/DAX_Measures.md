# DAX Measures

All measures below live in a dedicated `Measures` table (Modeling → New Table → `Measures = {}`), then add measures to it via New Measure.

## Core Aggregates

```dax
Total Employees = DISTINCTCOUNT(Employees[EmployeeNumber])

Total Attrition = CALCULATE([Total Employees], Employees[Attrition] = "Yes")

Attrition Rate % = DIVIDE([Total Attrition], [Total Employees], 0)

Avg Monthly Income = AVERAGE(Employees[MonthlyIncome])

Avg Age = AVERAGE(Employees[Age])

Avg Years at Company = AVERAGE(Employees[YearsAtCompany])

Avg Job Satisfaction = AVERAGE(Employees[JobSatisfaction])
```

## Overtime Impact

```dax
Overtime Attrition Rate % =
CALCULATE(
    [Attrition Rate %],
    Employees[OverTime] = "Yes"
)

Non-Overtime Attrition Rate % =
CALCULATE(
    [Attrition Rate %],
    Employees[OverTime] = "No"
)

Overtime Attrition Gap (pts) =
([Overtime Attrition Rate %] - [Non-Overtime Attrition Rate %]) * 100
```
**What this measures:** the percentage-point difference in attrition rate between employees who work overtime and those who don't. Format `Overtime Attrition Gap (pts)` as a whole number (it's already been multiplied to represent points, not a raw percentage).

## Income Gap

```dax
Avg Income - Attrited =
CALCULATE([Avg Monthly Income], Employees[Attrition] = "Yes")

Avg Income - Retained =
CALCULATE([Avg Monthly Income], Employees[Attrition] = "No")

Income Gap % =
DIVIDE([Avg Income - Retained] - [Avg Income - Attrited], [Avg Income - Retained], 0)
```

## High-Risk Segment

```dax
High Risk Employees =
CALCULATE(
    [Total Employees],
    Employees[OverTime] = "Yes",
    Employees[JobSatisfaction] <= 2
)

High Risk Attrition Rate % =
CALCULATE(
    [Attrition Rate %],
    Employees[OverTime] = "Yes",
    Employees[JobSatisfaction] <= 2
)

High Risk Multiplier = DIVIDE([High Risk Attrition Rate %], [Attrition Rate %], 0)
```
**What this measures:** how many times higher the attrition rate is for the high-risk segment (overtime + low job satisfaction) compared to the company-wide average. E.g. a value of `2.1` means that segment attrites at roughly 2.1x the overall rate.

## Tips
- Always wrap division in `DIVIDE()` instead of `/` — handles divide-by-zero gracefully.
- Format `Attrition Rate %`, `Overtime Attrition Rate %`, `Income Gap %` as Percentage (1 decimal) in the Measure tools ribbon.
- Keep a consistent naming convention (`Total X`, `Avg X`, `X %`, `X Rate %`) so the measures list stays scannable as it grows.
