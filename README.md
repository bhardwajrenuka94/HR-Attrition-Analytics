# 📊 HR Attrition Analytics Dashboard

![Tools](https://img.shields.io/badge/Tools-Power%20BI%20%7C%20SQL%20%7C%20DAX%20%7C%20Power%20Query-F2C811?style=flat-square)
![Dataset](https://img.shields.io/badge/Dataset-IBM%20HR%20Analytics-blue?style=flat-square)
![Status](https://img.shields.io/badge/Status-Complete-success?style=flat-square)

An end-to-end HR Analytics project analyzing employee attrition patterns across 1,470 employees using the IBM HR Analytics dataset — covering data preparation in **Power Query**, deep-dive analysis in **SQL**, DAX measures, and a 4-page interactive **Power BI** dashboard.

---

## 📌 Project Overview

| | |
|---|---|
| **Dataset** | IBM HR Analytics — 1,470 employees |
| **Attrition analyzed** | 237 employees left (16.1% rate) |
| **Tools used** | Power BI, Power Query, SQL, DAX |
| **Departments** | Sales, Research & Development, Human Resources |
| **Job Roles** | 9 roles across all departments |
| **Columns** | 35 features per employee |

---

## 🎯 Business Questions Answered

1. What is the overall attrition rate and how does it compare to industry benchmark (13%)?
2. Which departments and job roles have the highest attrition?
3. Does overtime work drive employees to leave?
4. Which employee segments (age, marital status, job level) are at highest risk?
5. How do satisfaction scores and compensation relate to retention?
6. Which currently active employees are most at risk of leaving right now?

---

## 🧹 Step 1: Data Preparation (Power Query)

Raw data had several columns requiring transformation before analysis:

- **Removed useless columns** — `EmployeeCount`, `Over18`, `StandardHours` had identical values across all rows (1, "Y", 80 respectively) — zero analytical value, removed.
- **Created `Attrition_Flag`** — converted `Attrition` (Yes/No) to numeric (1/0) to enable DAX aggregation and percentage calculations.
- **Created label columns** for rating scales — `JobSatisfaction`, `EnvironmentSatisfaction`, `WorkLifeBalance`, `PerformanceRating` were stored as integers (1–4). Created text label versions (Low/Medium/High/Very High) for chart readability without losing numeric originals for calculations.
- **Created `AgeGroup` column** — bucketed continuous `Age` into bands (18–24, 25–34, 35–44, 45–54, 55+) for demographic segmentation.
- **Fixed `TrainingTimesLastYear` summarization** — Power BI auto-aggregated this as SUM; changed default summarization to "Don't Summarize" so it behaves as a category in charts.

---

## 🗃️ Step 2: SQL Analysis

10 analysis queries in [`HR_Attrition_SQL.sql`](https://github.com/bhardwajrenuka94/HR-Attrition-Analytics/blob/main/hr%20data.sql):

| # | Query | Business Question |
|---|-------|------------------|
| 1 | Overall attrition rate | What % of employees left? |
| 2 | Department-wise attrition | Which department loses most? |
| 3 | Job role attrition | Which roles are most at risk? |
| 4 | Income vs attrition | Are lower paid employees leaving more? |
| 5 | OverTime impact | Does overtime cause higher attrition? |
| 6 | Age group analysis | Which age group has highest attrition? |
| 7 | Work-life balance | Does poor WLB cause employees to leave? |
| 8 | Job satisfaction | Are dissatisfied employees leaving more? |
| 9 | Tenure analysis | When in their career do employees leave most? |
| 10 | At-risk employees | Which active employees are most at risk right now? |

---

## 📐 Step 3: DAX Measures

9 measures created in a dedicated `_Measures` table:

```dax
Total Employees = COUNTROWS(HR_Attrition)

Total Attrition = 
CALCULATE(COUNTROWS(HR_Attrition), 
HR_Attrition[Attrition_Flag] = 1)

Attrition Rate = 
DIVIDE([Total Attrition], [Total Employees], 0)

Active Employees = [Total Employees] - [Total Attrition]

Avg Monthly Income = AVERAGE(HR_Attrition[MonthlyIncome])

Avg Age = AVERAGE(HR_Attrition[Age])

Avg Years At Company = AVERAGE(HR_Attrition[YearsAtCompany])

Avg Job Satisfaction = AVERAGE(HR_Attrition[JobSatisfaction])

Avg Salary Hike = AVERAGE(HR_Attrition[PercentSalaryHike])
```

---

## 📊 Step 4: Power BI Dashboard

A 4-page interactive dashboard with slicers synced across pages and consistent color theme (Accessible Tidal).

### Page 1 — Main Overview
![Main Overview](https://github.com/bhardwajrenuka94/HR-Attrition-Analytics/blob/main/page1_overview.png)

### Page 2 — Attrition Deep Dive
![Attrition Deep Dive](https://github.com/bhardwajrenuka94/HR-Attrition-Analytics/blob/main/page2_deepdive.png)

### Page 3 — Employee Demographics
![Employee Demographics](https://github.com/bhardwajrenuka94/HR-Attrition-Analytics/blob/main/page3_demographics.png)

### Page 4 — Satisfaction & Retention
![Satisfaction & Retention](https://github.com/bhardwajrenuka94/HR-Attrition-Analytics/blob/main/page4_retention.png)

| Page | Contents |
|---|---|
| **Main Overview** | KPI cards (Total Employees, Attrition Rate, Active Employees, Avg Income), Donut chart (Yes/No split), Attrition by Department, Attrition by JobRole, Treemap (Dept + Role) |
| **Attrition Deep Dive** | OverTime impact chart, Attrition by Job Level, Attrition by Marital Status, Attrition by Business Travel |
| **Employee Demographics** | AgeGroup chart (Headcount vs Attrition), Gender donut, Attrition by Education Field |
| **Satisfaction & Retention** | Job Satisfaction by Department, Salary Hike by Performance, Attrition by Training Frequency, Attrition by Years at Company |

---

## 📈 Key Findings

- **Attrition rate 16.1%** — 3.1 percentage points above industry benchmark of 13%.
- **Sales department** has highest absolute attrition (92 employees); R&D has most exits by volume (133).
- **OverTime employees** leave at significantly higher rate — single biggest controllable attrition driver in this dataset.
- **Job Level 1 (entry-level)** shows highest attrition rate at 26.3% — nearly double the overall average.
- **Single employees** leave at 25.5% vs 12.5% for married — 2x higher attrition risk.
- **Frequent travelers** show 24.9% attrition vs 8% for non-travelers — travel policy is a retention risk.
- **Lab Technicians and Sales Executives** together account for ~50% of all attrition by job role.
- **New joiners (0–1 years tenure)** have highest attrition — onboarding and early engagement are critical.

---

## 🛠️ Tech Stack

`Power BI Desktop` `Power Query (M)` `DAX` `SQL (T-SQL)` `IBM HR Analytics Dataset`

---

## 📁 Files in This Repo

| File | Description |
|---|---|
| `HR_Attrition.csv` | Raw IBM HR Analytics dataset (1,470 rows) |
| `HR_Attrition_SQL.sql` | 10 SQL analysis queries with business questions |
| `HR_Attrition_Dashboard.pbix` | Full 4-page Power BI dashboard |
| `page1_overview.png` | Screenshot — Main Overview |
| `page2_deepdive.png` | Screenshot — Attrition Deep Dive |
| `page3_demographics.png` | Screenshot — Employee Demographics |
| `page4_retention.png` | Screenshot — Satisfaction & Retention |

---

*Built by Renuka Bhardwaj as part of a Data Analyst portfolio project.*
