# Employee Performance Analysis Dashboard in Power BI

## Overview

This project is an interactive **HR Employee Performance Analysis Dashboard** built using **Power BI**. It analyzes workforce data across 300 employees to uncover performance trends, compensation patterns, and satisfaction insights — enabling HR teams and management to make informed, data-driven decisions around promotions, training investments, and talent retention.

---

## Project Files

| File | Description |
|------|-------------|
| `EMPLOYEE PERFORMANCE ANALYSIS DASHBOARD IN POWERBI.pbix` | Main Power BI report file with all visuals, filters, and data model |
| `HR_Employee_Performance_Dataset.xlsx` | Source dataset with 300 employee records across 18 columns |

---

## Dataset

**File:** `HR_Employee_Performance_Dataset.xlsx`  
**Records:** 300 employees | **Columns:** 18

| Column | Description |
|--------|-------------|
| Employee ID | Unique identifier (e.g., EMP0001) |
| Employee Name | Name of the employee |
| Department | One of: Finance, HR, IT, Marketing, Operations, Sales |
| Job Role | Specific role (18 unique roles — see below) |
| Joining Date | Date the employee joined the company |
| Experience (Years) | Total years of professional experience |
| Age | Employee age |
| Gender | Male / Female / Other |
| Work Location | City: Austin, Chicago, New York, San Francisco, Seattle |
| Working Hours (Per Week) | Average weekly working hours |
| Performance Rating | Rating on a scale of 1–5 |
| Salary ($) | Monthly salary in USD |
| Bonus ($) | Annual bonus in USD |
| Training Hours (Per Year) | Annual training hours completed |
| Job Satisfaction Score | Satisfaction score on a scale of 1–5 |
| Leave Days Taken | Number of leave days taken |
| Remote Work (%) | Percentage of time working remotely |
| Promotion Status | Whether the employee was promoted (Yes / No) |

### Departments & Job Roles

| Department | Roles |
|------------|-------|
| Sales | Sales Executive, Account Manager, Business Developer |
| IT | Software Engineer, Data Analyst, IT Support |
| HR | HR Manager, HR Executive, Recruiter |
| Finance | Financial Analyst, Auditor, Accountant |
| Marketing | Marketing Manager, SEO Specialist, Content Strategist |
| Operations | Operations Manager, Supply Chain Analyst, Logistics Coordinator |

---

## Dashboard Features

### Key KPI Cards
- **Total Employees** — 300
- **Average Experience** — 4 years
- **Average Performance Rating** — 2.98 / 5
- **Average Salary** — $7.45K
- **Total Training Hours** — 15K

### Visualizations

| Chart | Type | Description |
|-------|------|-------------|
| Avg Performance Rating by Department | Horizontal Bar | Compares performance across all 6 departments |
| Top 10 Roles by Performance Rating | Bar Chart | Ranks job roles by average performance score |
| Performance Rating by Age Group | Combo Chart | Overlays performance rating and average salary across age groups |
| Performance Rating by Gender | Donut Chart | Breaks down performance by Male, Female, and Other |
| Performance Rating by Satisfaction Category | Pie Chart | Shows performance across Low, Medium, and High satisfaction groups |
| Performance Rating by Promotion Status | Donut Chart | Compares promoted vs non-promoted employees |
| Performance Rating by Remote Work (%) | Bar Chart | Reveals how remote work percentage correlates with performance |
| Performance Rating by Gender and Department | Stacked Bar | Cross-dimensional view of gender and department performance |

### Interactive Filters (Slicers)
- **Department** — Filter all visuals by department
- **Job Role** — Filter all visuals by specific job role

---

## Key Insights

- **Sales** leads all departments with the highest average performance rating (3.23), while **IT** has the lowest (2.76)
- **Business Developer** and **Marketing Manager** are the top-performing roles overall
- Employees with **High job satisfaction** score an average of 3.04, compared to 2.88 for Low satisfaction
- **Promoted employees** outperform non-promoted ones on average (3.01 vs 2.95)
- A **~50% remote work** split is associated with the peak average performance rating (3.14)
- **Male employees** show a slightly higher average performance (3.16) than Female (2.70) and Other (3.11)

---

## Tools & Technologies

| Tool | Purpose |
|------|---------|
| Power BI Desktop | Dashboard design, DAX measures, data modeling |
| Microsoft Excel | Source data storage and management |

---

## How to Run

1. Download and install **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (free)
2. Place both files — `.pbix` and `.xlsx` — in the **same folder**
3. Open `EMPLOYEE PERFORMANCE ANALYSIS DASHBOARD IN POWERBI.pbix` in Power BI Desktop
4. If prompted, click **Refresh** to reload data from the Excel file
5. Use the **Department** and **Job Role** slicers to filter the dashboard interactively

---

## Requirements

- Power BI Desktop (latest version recommended)
- Microsoft Excel (to view or modify the source data)
- OS: Windows 10 / 11 (Power BI Desktop is Windows-only)
