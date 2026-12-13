
# 📊 PEOPLE PULSE – HR Analytics & Workforce Insights

An HR Analytics project developed using Microsoft Excel and Power BI to analyse employee distribution, retention, and attrition patterns through data preparation, PivotTable analysis, DAX calculations, and interactive dashboards.

## 📑 Table of Contents

- Project Overview
- Dataset Information & Architecture
- Data Preparation and Transformation
- Excel Analysis
- Power BI Data Modeling and DAX
- Dashboard Design and Visualizations
- Final Results and Key Findings
- Project Outcomes
- Repository Contents
- How to Use
- Tools and Technologies

## 🎯 Project Overview

**Project Name:** PEOPLE PULSE – HR Analytics & Workforce Insights

**Business Problem:** Employee datasets contain multiple workforce attributes, making it difficult to identify employee distribution, retention, and attrition patterns by reviewing individual records.

**Objective:** To clean and prepare employee data, perform workforce analysis, calculate HR metrics, and develop interactive dashboards using Microsoft Excel and Power BI.

**Target Audience:** HR Professionals, HR Analysts, People Analytics Teams, and Business Intelligence Professionals.

**Project Type:** HR Analytics | Workforce Analysis | Employee Attrition Analysis.

## 🗃️ Dataset Information & Architecture

The project uses an employee dataset containing workforce-related information.

| Dataset Detail | Description |
|---|---|
| Dataset Name | People Pulse Employee Dataset |
| Total Records | 1,000 |
| Original Columns | 16 |
| Cleaned Columns | 20 |
| Data Format | Excel (.xlsx) |
| Domain | Human Resources |

The dataset includes employee information such as:

- Employee ID
- Age
- Department
- Attrition
- Job Level
- Monthly Income
- Years at Company
- Job Satisfaction
- Performance Rating
- Overtime
- Distance from Home
- Work Mode

**Data Source:** [Insert original dataset source URL]

**Data Preparation Tool:** Microsoft Excel

**Data Visualization Tool:** Microsoft Power BI Desktop

## ⚙️ Data Preparation and Transformation

Data preparation was performed using Microsoft Excel before importing the cleaned dataset into Power BI.

### 1. Data Import and Inspection

- Imported the original employee dataset.
- Reviewed the dataset structure and column names.
- Examined employee records and data attributes.

### 2. Data Cleaning

- Checked employee IDs for duplicate records.
- Checked the dataset for missing or empty values.
- Reviewed column formats and data consistency.
- Prepared the cleaned dataset for further analysis.

### 3. Classification and Additional Columns

Four additional classification columns were included in the cleaned dataset to support workforce analysis.

These additional fields helped organise employee records into meaningful categories for dashboard reporting.

### 4. Data Quality Verification

- Reviewed the cleaned dataset.
- Checked for duplicate employee IDs.
- Verified empty values.
- Confirmed the cleaned dataset contained 1,000 records and 20 columns.

**Data Preparation Result:** The cleaned dataset was used as the primary data source for Power BI analysis.

## 📈 Excel Analysis

Nine PivotTables were created to summarise employee information and identify workforce patterns.

| No. | PivotTable | Analysis |
|---|---|---|
| 1 | Employee Count by Department | Workforce distribution |
| 2 | Attrition by Department | Department-wise attrition |
| 3 | Age Group Analysis | Employee age distribution |
| 4 | Tenure Analysis | Employee service duration |
| 5 | Salary Analysis | Salary distribution |
| 6 | Attrition by Tenure | Attrition across tenure groups |
| 7 | Job Satisfaction Analysis | Employee satisfaction |
| 8 | Attrition by Age Group | Age-wise attrition |
| 9 | Attrition by Job Level | Job-level attrition |

These summaries provided a structured view of employee information before and during dashboard development.

## 🧠 Power BI Data Modeling and DAX

The cleaned Excel dataset was imported into Power BI Desktop.

The imported table was named **Cleaned Data**.

DAX measures were created to calculate important HR metrics and support interactive dashboard visualizations.

### 1. Workforce and Attrition Measures

**Total Employees**

```dax
Total Employees =
DISTINCTCOUNT('Cleaned Data'[employee_id])
```

**Employees Left**

```dax
Employees Left =
CALCULATE(
    DISTINCTCOUNT('Cleaned Data'[employee_id]),
    'Cleaned Data'[attrition] = "Yes"
)
```

**Employees Retained**

```dax
Employees Retained =
CALCULATE(
    DISTINCTCOUNT('Cleaned Data'[employee_id]),
    'Cleaned Data'[attrition] = "No"
)
```

**Attrition Rate**

```dax
Attrition Rate =
DIVIDE([Employees Left], [Total Employees], 0)
```

### 2. Average Workforce Measures

```dax
Average Monthly Income =
AVERAGE('Cleaned Data'[monthly_income])
```

```dax
Average Employee Age =
AVERAGE('Cleaned Data'[age])
```

```dax
Average Years at Company =
AVERAGE('Cleaned Data'[years_at_company])
```

```dax
Average Job Satisfaction =
AVERAGE('Cleaned Data'[job_satisfaction])
```

```dax
Average Performance Rating =
AVERAGE('Cleaned Data'[performance_rating])
```

```dax
Average Distance from Home =
AVERAGE('Cleaned Data'[distance_from_home_km])
```

### 3. Additional Workforce Measures

**Employees Working Overtime**

```dax
Employees Working Overtime =
CALCULATE(
    DISTINCTCOUNT('Cleaned Data'[employee_id]),
    'Cleaned Data'[overtime] = TRUE()
)
```

**Remote Employees**

```dax
Remote Employees =
CALCULATE(
    DISTINCTCOUNT('Cleaned Data'[employee_id]),
    'Cleaned Data'[work_mode] = "Remote"
)
```

**Recently Promoted Employees**

```dax
Recently Promoted Employees =
CALCULATE(
    DISTINCTCOUNT('Cleaned Data'[employee_id]),
    'Cleaned Data'[Promotion Group] = "Recently Promoted"
)
```

**Total DAX Measures:** 13

## 📊 Dashboard Design and Visualizations

The Power BI report contains two interactive dashboard pages.

### Page 1 – HR Overview

**KPI Cards:**

- Total Employees
- Employees Who Left
- Employees Retained
- Employee Attrition Rate
- Average Monthly Salary

**Visualizations:**

1. Employee Distribution by Department – Clustered Bar Chart.
2. Employee Attrition by Department – Stacked Column Chart.
3. Employee Distribution by Age Group – Clustered Column Chart.
4. Employee Distribution by Tenure – Clustered Column Chart.

**Interactive Slicers:**

- Department Filter
- Work Mode Filter

### Page 2 – Employee Attrition Analysis

**Visualizations:**

1. Employee Distribution by Job Level – Column Chart.
2. Employee Attrition Distribution – Donut Chart.
3. Attrition Rate by Job Level – 100% Stacked Bar Chart.
4. Employee Attrition by Job Level – 100% Stacked Column Chart.
5. Employee Attrition by Overtime – Clustered Column Chart.

**Interactive Slicers:**

- Department Filter
- Age Group Filter

## 📌 Final Results and Key Findings

The completed dashboard presents the following key performance indicators:

| KPI | Final Result |
|---|---:|
| Total Employees | 1,000 |
| Employees Who Left | 171 |
| Employees Retained | 829 |
| Employee Attrition Rate | 17.10% |
| Average Monthly Income | Approximately 7K |

### Key Findings

- The dataset contains 1,000 employee records.
- 829 employees are retained, while 171 employees have left.
- The overall employee attrition rate is 17.10%.
- Department-wise analysis enables comparisons of workforce distribution and attrition.
- Age group and tenure analysis provide insights into workforce composition.
- Job level and overtime analysis offer additional perspectives on employee attrition.

**Attrition Calculation:**

```text
Attrition Rate = (Employees Left / Total Employees) × 100

              = (171 / 1,000) × 100

              = 17.10%
```

These findings describe the available dataset and do not establish the causes of employee attrition.

## 💡 Project Outcomes

- Successfully prepared and cleaned the employee dataset.
- Reviewed duplicate employee IDs and missing values.
- Created additional classification fields for workforce analysis.
- Developed nine Excel PivotTables.
- Imported the cleaned dataset into Power BI.
- Created 13 DAX measures for HR analytics.
- Designed two interactive dashboard pages.
- Added KPI cards, charts, and slicers.
- Analysed workforce distribution, retention, and attrition patterns.
- Prepared the final project report and documentation.

## 📁 Repository Contents

The GitHub repository contains the following project deliverables:

| No. | File Name | Description |
|---|---|---|
| 1 | Raw Dataset.xlsx | Original employee dataset |
| 2 | Cleaned Dataset.xlsx | Cleaned employee dataset |
| 3 | People Pulse.pbix | Completed Power BI dashboard |
| 4 | People_Pulse_Detailed_Project_Report.pdf | Detailed project documentation |
| 5 | README.md | Project description and documentation |

## 🚀 How to Use

1. Install Microsoft Excel and Microsoft Power BI Desktop.
2. Clone or download this GitHub repository.
3. Download the raw and cleaned employee datasets.
4. Open the `People Pulse.pbix` file using Power BI Desktop.
5. If required, update the dataset path through Data Source Settings.
6. Refresh the data if necessary.
7. Explore the HR Overview and Employee Attrition Analysis pages.
8. Use the slicers to filter the dashboard and examine workforce patterns.

## 🛠️ Tools and Technologies

- Microsoft Excel
- Microsoft Power BI Desktop
- DAX (Data Analysis Expressions)
- Excel PivotTables
- GitHub
- Google Docs / PDF Documentation

---

**Project Name:** PEOPLE PULSE  
**Project Category:** HR Analytics | Workforce Analytics | Employee Attrition Analysis  
**Project Tools:** Microsoft Excel | Microsoft Power BI  
**Project Focus:** Employee Distribution, Retention & Attrition Analysis
