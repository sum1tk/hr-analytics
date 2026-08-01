# HR Analytics Dashboard

*A Power BI workforce analytics report — headcount, diversity, recruiting, attrition, and departmental cost/performance in one interactive file.*

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-2C2C2C?style=flat-square)
![Power Query](https://img.shields.io/badge/Power%20Query%20(M)-217346?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-4CAF50?style=flat-square)

## At a Glance

| | |
|---|---|
| **Employees analyzed** | 311 (all-time records) |
| **Current headcount** | 207 |
| **Departments** | 6 |
| **Recruiting sources tracked** | 8 |
| **Date range** | 2006 – 2018 |
| **Report pages** | 2 |
| **Core tables** | 1 fact + 6 dimensions + 1 date table |
| **DAX measures** | 13 |

## Preview

### Page 1 — Overview
![Dashboard overview: headcount KPIs, headcount by sex and age, hires vs. terminations, and turnover by cause and bad-hire status](screenshots/overview.png)

### Page 2 — Diversity, Recruiting & Departments
![Diversity donut, recruiting source funnel, department drill-down table, and special project count waterfall](screenshots/diversity-departments.png)

## Table of Contents

- [What This Dashboard Answers](#what-this-dashboard-answers)
- [The Dataset](#the-dataset)
- [Data Model](#data-model)
- [Key DAX Measures](#key-dax-measures)
- [Calculated Columns](#calculated-columns)
- [Page-by-Page Walkthrough](#page-by-page-walkthrough)
- [Sample Insights](#sample-insights)
- [Getting Started](#getting-started)
- [Repo Structure](#repo-structure)
- [Notes on the Metrics](#notes-on-the-metrics)
- [Possible Next Steps](#possible-next-steps)
- [License](#license)

## What This Dashboard Answers

- How has headcount trended year over year, and is it growing or shrinking right now?
- Which recruiting channels actually convert into hires — job boards, referrals, or something else?
- How diverse is the workforce, by race, gender, and age band?
- Which departments carry the most people, the highest salary cost, and the best (or worst) satisfaction scores — down to individual job title?
- How much turnover is voluntary vs. for cause, and how many of those departures happened within the first 6 months on the job ("bad hires")?
- How much special-project work is each department taking on?

## The Dataset

The report runs on **`HRDataset_v14.csv`**, a well-known synthetic HR dataset for a fictitious company, originally assembled by Dr. Rich Huebner (baseline concept by Dr. Carla Patalano) and widely used for HR analytics practice. It's publicly available on [Kaggle](https://www.kaggle.com/datasets/rhuebner/human-resources-data-set).

> [!NOTE]
> All 311 employee records are synthetic — no real people or company data are involved.

The raw file has 36 columns per employee, covering:

- **Identity** — Employee_Name, EmpID
- **Demographics** — DOB, Sex, MaritalDesc, CitizenDesc, HispanicLatino, RaceDesc, State, Zip
- **Employment** — Position, Department, ManagerName, DateofHire, DateofTermination, TermReason, EmploymentStatus, Termd, RecruitmentSource, FromDiversityJobFairID
- **Compensation** — Salary
- **Performance & engagement** — PerformanceScore, EngagementSurvey, EmpSatisfaction, SpecialProjectsCount, LastPerformanceReview_Date, DaysLateLast30, Absences

## Data Model

Rather than reporting off one flat table, the raw CSV is split into a proper star schema in Power Query: repeated attributes (Department, Position, Manager, Performance Score, Employment Status, Marital Status) are de-duplicated out into their own lookup tables with surrogate keys, then joined back to the main employee table.

```mermaid
flowchart LR
    CAL["Calendar<br/>(2006 – 2018)"] --> FACT
    FACT["HRDataset_v14<br/>311 employees · 39 columns"]
    FACT --> DEPT["Department Dimension<br/>6 departments"]
    FACT --> POS["Position Dimension<br/>32 positions"]
    FACT --> MGR["Manager Dimension<br/>21 managers"]
    FACT --> PERF["Performance Dimension<br/>4 scores"]
    FACT --> EMP["Employment Status Dimension<br/>3 statuses"]
    FACT --> MAR["Marital Status<br/>5 statuses"]
    MEAS["Measure table<br/>(disconnected, holds all DAX measures)"] -.-> FACT
```

A dedicated **Calendar** table (`CALENDAR(1/1/2006, 12/31/2018)` with Year/Month columns added) drives the Year slicer and every time-intelligence calculation — it's what makes the Headcount, Headcount PY, and Headcount Growth % measures possible. Measures themselves live in a separate, disconnected **Measure** table, a common Power BI best practice that keeps them out of the field list clutter of the fact table.

<details>
<summary><b>Full column list (click to expand)</b></summary>

| Table | Columns |
|---|---|
| `HRDataset_v14` | Employee_Name, EmpID, MarriedID, GenderID, FromDiversityJobFairID, Salary, Termd, Position, State, Zip, DOB, Sex, MaritalDesc, CitizenDesc, HispanicLatino, RaceDesc, DateofHire, DateofTermination, TermReason, EmploymentStatus, Department, ManagerName, RecruitmentSource, PerformanceScore, EngagementSurvey, EmpSatisfaction, SpecialProjectsCount, LastPerformanceReview_Date, DaysLateLast30, Absences, *+ FK columns:* MaritalStatusID, DeptID, PositionID, PerfScoreID, ManagerNameID, *+ calculated:* Tenure in Months, Is Bad Hire, Age Group, Age Group Sort Order |
| `Department Dimension` | DeptID, Department |
| `Position Dimension` | PositionID, Position |
| `Manager Dimension` | ManagerNameID, ManagerName |
| `Performance Dimension` | PerfScoreID, PerformanceScore |
| `Employment Status Dimension` | EmpStatusID, EmploymentStatus |
| `Marital Status` | MaritalStatusID, MaritalDesc |
| `Calendar` | Date, Year, Month, Month Number |

</details>

## Key DAX Measures

| Measure | What it does |
|---|---|
| `Headcount` | Employees active as of the selected date (hired on/before it, not yet terminated) |
| `Headcount PY` | Same, but for the same date one year earlier |
| `Headcount Growth %` | `(Headcount − Headcount PY) / Headcount PY` |
| `Total Hires` | All-time count of employee records |
| `Total Terminations` | Count of terminations, using an alternate relationship on Date of Termination |
| `Attrition Rate` | `Total Terminations / Headcount` |
| `Average Salary` | Average salary of employees active as of the selected date |
| `Salary Costs` | Sum of salary for employees active as of the selected date |
| `Average Tenure` | Average tenure in months, converted to years |
| `Average Satisfaction` | Average employee satisfaction score, unfiltered by date |
| `Tab Average Satisfaction` | Average satisfaction, date-bounded like Headcount (powers the department table) |
| `Avg Performance Score` | Average of each employee's related performance score ID |
| `Special Project Count` | Sum of special-project counts for employees active as of the selected date |

<details>
<summary><b>Full DAX for every measure (click to expand)</b></summary>

```dax
Headcount = 
VAR SelectedEndDate = MAX('Calendar'[Date])
RETURN
CALCULATE(
    COUNTROWS('HRDataset_v14'),
    'HRDataset_v14'[DateofHire] <= SelectedEndDate,
    'HRDataset_v14'[DateofTermination] > SelectedEndDate || ISBLANK('HRDataset_v14'[DateofTermination]),
    REMOVEFILTERS('Calendar')
)

Headcount PY = CALCULATE([Headcount], SAMEPERIODLASTYEAR('Calendar'[Date]))

Headcount Growth % = DIVIDE([Headcount] - [Headcount PY], [Headcount PY])

Total Hires = COUNTROWS('HRDataset_v14')

Total Terminations = 
CALCULATE(
    COUNTROWS('HRDataset_v14'),
    USERELATIONSHIP('Calendar'[Date], 'HRDataset_v14'[DateofTermination])
)

Attrition Rate = DIVIDE([Total Terminations], [Headcount])

Salary Costs = 
VAR SelectedDate = MAX('Calendar'[Date])
RETURN
CALCULATE(
    SUM('HRDataset_v14'[Salary]),
    'HRDataset_v14'[DateofHire] <= SelectedDate &&
    (ISBLANK('HRDataset_v14'[DateofTermination]) || 'HRDataset_v14'[DateofTermination] > SelectedDate),
    REMOVEFILTERS('Calendar')
)

Average Salary = 
VAR SelectedDate = MAX('Calendar'[Date])
RETURN
CALCULATE(
    AVERAGE('HRDataset_v14'[Salary]),
    'HRDataset_v14'[DateofHire] <= SelectedDate,
    'HRDataset_v14'[DateofTermination] > SelectedDate || ISBLANK('HRDataset_v14'[DateofTermination]),
    REMOVEFILTERS('Calendar')
)

Average Tenure = CALCULATE((AVERAGE('HRDataset_v14'[Tenure in Months]) / 12), ALL('HRDataset_v14'))

Average Satisfaction = CALCULATE(AVERAGE('HRDataset_v14'[EmpSatisfaction]), REMOVEFILTERS('Calendar'))

Tab Average Satisfaction = 
VAR SelectedDate = MAX('Calendar'[Date])
RETURN
CALCULATE(
    AVERAGE('HRDataset_v14'[EmpSatisfaction]),
    'HRDataset_v14'[DateofHire] <= SelectedDate,
    'HRDataset_v14'[DateofTermination] > SelectedDate || ISBLANK('HRDataset_v14'[DateofTermination]),
    REMOVEFILTERS('Calendar')
)

Avg Performance Score = 
AVERAGEX(
    'HRDataset_v14',
    RELATED('Performance Dimension'[PerfScoreID])
)

Special Project Count = 
VAR SelectedEndDate = MAX('Calendar'[Date])
RETURN
CALCULATE(
    SUM(HRDataset_v14[SpecialProjectsCount]),
    'HRDataset_v14'[DateofHire] <= SelectedEndDate,
    'HRDataset_v14'[DateofTermination] > SelectedEndDate || ISBLANK('HRDataset_v14'[DateofTermination]),
    REMOVEFILTERS('Calendar')
)
```

</details>

## Calculated Columns

Four columns are added on top of the raw CSV to support the analysis:

<details>
<summary><b>Tenure in Months, Is Bad Hire, Age Group, Age Group Sort Order (click to expand)</b></summary>

```dax
Tenure in Months = 
IF(
    'HRDataset_v14'[Termd] = 1,
    DATEDIFF('HRDataset_v14'[DateofHire], 'HRDataset_v14'[DateofTermination], MONTH),
    DATEDIFF('HRDataset_v14'[DateofHire], MAX('Calendar'[Date]), MONTH)
)

Is Bad Hire = 
IF(
    'HRDataset_v14'[Termd] = 1 && DATEDIFF('HRDataset_v14'[DateofHire], 'HRDataset_v14'[DateofTermination], MONTH) <= 6,
    "Bad Hire",
    "Not a Bad Hire"
)

Age Group = 
VAR Age = DATEDIFF('HRDataset_v14'[DOB], MAX('Calendar'[Date]), YEAR)
RETURN
SWITCH(
    TRUE(),
    Age < 30, "<30",
    Age >= 30 && Age <= 50, "30-50",
    Age > 50, ">50",
    "Unknown"
)

Age Group Sort Order = 
VAR Age = DATEDIFF('HRDataset_v14'[DOB], max('Calendar'[Date]), YEAR)
RETURN
SWITCH(
    TRUE(),
    Age < 30, 1,
    Age >= 30 && Age <= 50, 2,
    Age > 50, 3,
    4 // Default for any others
)
```

`Is Bad Hire` flags anyone terminated within 6 months of their start date — a simple, adjustable proxy for early-tenure quality-of-hire issues. `Age Group Sort Order` exists purely so the text bins (`<30`, `30-50`, `>50`) sort correctly in charts instead of alphabetically.

</details>

## Page-by-Page Walkthrough

**Page 1 — Overview**
- Eight KPI cards: Headcount, Headcount Growth %, Headcount PY, Average Salary, Average Satisfaction, Average Tenure, Attrition Rate, Salary Costs
- Headcount by Sex (pie) and Headcount by Age Group (bar)
- Headcount and Headcount Growth % by Year (combo chart)
- Total Hires and Total Terminations by Year (clustered columns)
- Total Terminations by Year and Employment Status, and by Bad Hire status (stacked columns)
- A Year slicer that drives every visual and every date-bounded measure on the page

**Page 2 — Diversity, Recruiting & Departments**
- Diversity donut chart, breaking headcount out by race
- Headcount by Recruitment Source (funnel chart), ranking channels from best to worst
- A fully drillable department **matrix**: Department → Position, with Headcount, Average Salary, Salary Costs, and Tab Average Satisfaction at every level (the screenshot shows IT/IS expanded into its 12 individual roles as an example)
- Special Project Count by Department (waterfall chart)
- The same Year slicer, so this page stays in sync with Page 1

## Sample Insights

- Current headcount is **207**, down **5.48%** from **219** the prior year.
- The workforce is **56% male (116) / 44% female (91)**, and skews toward the **30–50** age band, which is the largest single group.
- By race, **White** employees make up **~60% (124)**, **Black or African American ~25% (51)**, **Asian ~10% (20)**, and **two or more races ~4% (8)**, with small remaining shares identifying as Hispanic or American Indian/Alaska Native.
- **Indeed (66)** and **LinkedIn (58)** are by far the top two recruiting sources — together over half of all hires — with **Employee Referral (26)** a distant third.
- **IT/IS** is the largest department in the drill-down table: **40 employees**, **$94.5K** average salary, **$3.78M** in salary cost, and a **4.05** average satisfaction score — above the company-wide average of 3.89.
- Company-wide **average salary is $70.69K** on **$14.63M** in total salary cost, with **3.89** average satisfaction and **4.68 years** average tenure.
- Special project activity increases across most departments — IT/IS, Software Engineering, Admin Offices, Production, and Sales — with a small pull-back around the Executive Office, landing at just over **300** special projects company-wide.
- **Attrition Rate reads as 150.24%** — see [Notes on the Metrics](#notes-on-the-metrics) for why that's expected, not a bug.

## Getting Started

**Prerequisites:** Power BI Desktop (this file was authored on the October 2025 release or later — if you're on an older build and see a compatibility warning, update Power BI Desktop first).

1. Clone or download this repo.
2. Open `HR_Analytics.pbix` in Power BI Desktop.

> [!TIP]
> The report's Power Query source points at a local CSV path on the original author's machine, so it will show a "file not found" error on **Refresh** until you repoint it. Grab `HRDataset_v14.csv` from [Kaggle](https://www.kaggle.com/datasets/rhuebner/human-resources-data-set) (or add it to a `data/` folder in this repo), then in Power BI go to **Transform data → Data source settings → Change Source** and point it at your local copy.

3. Once the source is repointed, click **Refresh**.
4. Use the Year slicer on either page to explore how every metric moves over time.

## Repo Structure

```
.
├── README.md
├── HR_Analytics.pbix
├── screenshots/
│   ├── overview.png
│   └── diversity-departments.png
└── data/
    └── HRDataset_v14.csv        
```


## Notes on the Metrics

- **Headcount, Salary Costs, Average Salary, and Special Project Count are point-in-time snapshots** — they only count employees hired on/before the selected date whose termination date is blank or later, not every row in the table. That's different from `Total Hires`, which is a simple, cumulative row count.
- **Attrition Rate divides cumulative `Total Terminations` by point-in-time `Headcount`.** Selecting a wide date range (e.g., the full 2006–2018 history, as in the screenshots) means more people have left across that whole window than are currently employed — so the rate reads above 100%. It's best understood as a cumulative turnover ratio for the selected window, not a standard annualized attrition rate.
- **"Bad Hire" uses a 6-month tenure cutoff** at termination — easy to adjust in the `Is Bad Hire` calculated column if your organization uses a different probationary window.

## Possible Next Steps

- Add a manager-level drill-through page (Manager Dimension is already in the model, just not surfaced yet)
- Break `Headcount Growth %` and `Attrition Rate` out by department, not just company-wide
- Parameterize the CSV path so the report refreshes cleanly for any user without manual repointing
- Connect to a live HRIS export instead of a static CSV, if this moves beyond a portfolio piece

## License

The report design and DAX in this repo are shared under the [MIT License](https://opensource.org/licenses/MIT) — use, adapt, and reuse freely. The underlying `HRDataset_v14` data is a public, synthetic dataset made available for learning purposes on Kaggle; see the [dataset page](https://www.kaggle.com/datasets/rhuebner/human-resources-data-set) for its own terms.

## Author

Built by **[Your Name]** — [LinkedIn](#) · [Portfolio](#)

*Feel free to open an issue or reach out with questions, feedback, or ideas for extending this dashboard.*
