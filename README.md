# 👥 HR Employee Attrition Analysis (Excel)

![Excel](https://img.shields.io/badge/Excel-PivotTables%20%26%20Slicers-217346?logo=microsoftexcel&logoColor=white)
![Formulas](https://img.shields.io/badge/Formulas-IFS%20%7C%20AVERAGEIFS%20%7C%20Conditional%20Formatting-1F4E79)
![Focus](https://img.shields.io/badge/Focus-HR%20Analytics-7048E8)
![Dataset](https://img.shields.io/badge/Data-IBM%20HR%20Attrition-1E9E8F)

> **Attrition is concentrated in overtime, young and low-paid employees. Who leaves, and what can a company do about it?**

An end-to-end **Excel** analysis of **1,470 IBM employees**: data checks, helper columns, pivot tables, slicers and an interactive dashboard that shows who is most likely to leave and why. The headline: **employees who work overtime leave at 30.5%, against 10.4% for those who do not.**

![Dashboard](Dashboard.png)

---

## 🎯 Business Questions

1. 👋 How many employees leave, and what is the overall attrition rate?
2. ⏰ Does working overtime change the chance of leaving?
3. 🎂 Which age groups and tenure bands are the most at risk?
4. 💰 Is low pay linked to higher attrition?
5. 🧳 Which job roles and travel patterns see the most exits?

## 📊 Headline Numbers

| Total employees | Employees who left | Attrition rate | Average income (left) | Average income (stayed) |
|---|---|---|---|---|
| 1,470 | 237 | **16.1%** | $4,787 | $6,833 |

## 🔑 Key Findings

| # | Finding | Evidence |
|---|---|---|
| 1 | **Overtime nearly triples the chance of leaving.** | 30.5% attrition with overtime vs 10.4% without; 127 of 237 leavers (54%) worked overtime |
| 2 | **The youngest employees are the most likely to leave.** | 18-24 year-olds leave at 39.2%; employees aged 34 or under make up 150 of 237 leavers (63%) |
| 3 | **The first two years are the danger zone.** | 29.8% of employees with 0-2 years of service leave, falling to 8.1% after 11 years |
| 4 | **Low pay drives exits.** | Under $3K earners leave at 28.6% vs 8.9% for $10K+; 113 of 237 leavers (48%) earned under $3K |
| 5 | **Sales Representatives leave at 4 in 10.** | 39.8% (33 of 83), then Laboratory Technicians (23.9%) and HR (23.1%) |
| 6 | **Frequent travel triples attrition.** | 24.9% for frequent travellers vs 8.0% for non-travellers |
| 7 | **Single employees leave twice as often as married ones.** | 25.5% for single vs 12.5% for married |

## 💡 Recommendation

**Reduce overtime and strengthen pay and onboarding for early-career and sales staff, the groups where exits are concentrated.**

---

## 🧰 Tools and Workflow

| Stage | What I did |
|---|---|
| 1️⃣ Check | Reviewed structure, searched for blanks and duplicates, checked that every employee ID is unique |
| 2️⃣ Engineer | Added `Attrited` (1 or 0) and grouped age, tenure and income into bands |
| 3️⃣ Summarise | Six pivot tables (overtime, age, tenure, income, role, travel) with charts and insights |
| 4️⃣ Present | One-page dashboard with 3 slicers, 5 KPI tiles, 6 charts and sidebar navigation buttons |

## 📦 Dataset

| | |
|---|---|
| Source | [IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) on Kaggle |
| Size | 1,470 rows, 35 columns (one row per employee) |
| Coverage | A fictional dataset created by IBM data scientists |
| After preparation | 1,470 employees: 237 left and 1,233 stayed, with 4 helper columns added |

> The raw dataset is not re-uploaded here. Please download it from the source above.

## 🧹 Data Preparation

Every step is recorded in the **Cleaning_Log** sheet of the workbook.

| Step | What I did | Result |
|---|---|---|
| 1 | Reviewed size and structure | 1,470 employees, 35 columns |
| 2 | Searched every column for blank cells | No missing data, so nothing needed filling |
| 3 | Checked for duplicate rows, comparing every column except `EmployeeNumber` | 0 duplicates removed |
| 4 | Checked that every employee ID is unique | 0 duplicate IDs |
| 5 | Hid 3 constant columns (`EmployeeCount`, `Over18`, `StandardHours`) | They hold one value for every row, so they carry no information |
| 6 | Created `Attrited` (1 if the employee left, otherwise 0) | The average of `Attrited` is the attrition rate: 16.1% |
| 7 | Grouped age, tenure and income into bands | Easy to compare attrition across groups |
| 8 | Kept satisfaction and rating columns as coded 1 to 4 scales | Not used in the dashboard |
| 9 | Converted the range to an Excel Table, `tblHR` | One source for every pivot and slicer |

**Added columns:** `Attrited`, `Age Group` (18-24, 25-34, 35-44, 45+), `Tenure Band` (0-2, 3-5, 6-10, 11+ years) and `Income Band` (Under 3K, 3K-6K, 6K-10K, 10K+ per month).

## 🧮 Key Formulas

```excel
Attrited flag:     =IF(tblHR[[#This Row],[Attrition]]="Yes",1,0)
Employees:         =COUNTA(tblHR[EmployeeNumber])
Attrition rate:    =AVERAGE(tblHR[Attrited])
Avg income (left): =AVERAGEIFS(tblHR[MonthlyIncome],tblHR[Attrited],1)
Avg income (stayed):=AVERAGEIFS(tblHR[MonthlyIncome],tblHR[Attrited],0)
```

## 💼 Skills Demonstrated

| Skill | Where it was used |
|---|---|
| Data quality checks | Blanks, duplicate rows, duplicate IDs, constant columns |
| Feature engineering | `Attrited` flag, age, tenure and income bands |
| PivotTables and PivotCharts | Overtime, age, tenure, income, role, travel |
| Slicers with Report Connections | Department, Gender and Marital Status |
| Conditional logic | `IF`, `IFS`, `AVERAGEIFS`, Conditional Formatting |
| Navigation and UX | Sidebar buttons and Back to Dashboard links |
| People analytics thinking | Linking attrition to overtime, pay, age and role |

## ⚠️ Limitations

- The dataset is **fictional** and a **snapshot**. It has no exit dates or reasons for leaving, so the attrition rate is the share of employees who left, not a yearly rate.
- The findings show **association, not cause**. Overtime, age, tenure and pay overlap (for example, younger staff are often newer and paid less), so each effect is not independent of the others.
- Some groups are small: 83 Sales Representatives, 97 employees aged 18-24. Their rates can move a lot with a few exits.
- The job role chart shows the **top 5 of 9 roles** only.
- The KPI tiles and insights show **all employees** and do not change with the slicers. The charts do.

## 🛠️ What's Inside the Workbook

| Sheet | Purpose |
|---|---|
| `Dashboard` | Interactive dashboard: 3 slicers, 5 KPI tiles, 6 charts, key insights |
| `Calc` | Formulas that power the KPI tiles |
| `Data` | Cleaned dataset (Excel Table `tblHR`) |
| `Cleaning_Log` | Record of every cleaning step |
| `Pivot_OverTime`, `Pivot_Age`, `Pivot_Tenure`, `Pivot_Income`, `Pivot_Role`, `Pivot_Travel` | Pivot tables, charts and insights behind the dashboard |

## 📁 Repository Structure

```
excel-hr-attrition-analysis/
├── README.md
├── Dashboard.png
└── HR_Attrition_Analysis.xlsx
```

## ▶️ How to Use

1. Download `HR_Attrition_Analysis.xlsx`
2. Open the `Dashboard` sheet
3. Click the **Department**, **Gender** and **Marital Status** slicers to filter the charts
4. Use the funnel icon with the **X** on a slicer to clear a filter
5. Use the sidebar buttons to jump to each analysis sheet, and **Back to Dashboard** to return

## 👩‍💻 Author

**Imanathul Reyyan**: BSc Applied Data Analytics, University of Colombo
🔗 [LinkedIn](https://www.linkedin.com/in/imanathul-reyyan) · 🌐 [Portfolio](https://imanathulreyyan.github.io) · ✉️ imanareyyan@gmail.com

*Project 4 of 19 in my data analytics portfolio (Excel → SQL → Power BI → combined projects).*
