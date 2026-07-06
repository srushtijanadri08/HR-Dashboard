# HR Attrition Dashboard

An interactive Power BI dashboard analyzing employee attrition, built from an HR dataset of 1,470 employees.

## 📊 Overview

This project explores why employees leave a company by analyzing HR data across departments, roles, demographics, and job satisfaction metrics. The goal is to surface patterns that HR teams can use to reduce attrition.

- **Employees analyzed:** 1,470
- **Overall attrition rate:** ~16%
- **Departments:** R&D, Sales, HR

## 📁 Files in this Repo

| File | Description |
|---|---|
| `HR_data.csv` | Raw HR dataset used to build the dashboard |
| `hr_dashboard.pbix` | Power BI dashboard file (open with Power BI Desktop) |

## 🗂️ Dataset Fields

The dataset includes employee-level attributes such as:
- **Demographics:** Age, Gender, Marital Status, Education
- **Job details:** Department, Job Role, Job Level, Business Travel
- **Compensation:** Monthly Income, Daily/Hourly Rate, Salary Hike %
- **Satisfaction metrics:** Job Satisfaction, Environment Satisfaction, Work-Life Balance, Relationship Satisfaction
- **Tenure:** Years at Company, Years in Current Role, Years Since Last Promotion
- **Target variable:** `Attrition` (Yes/No)

## 📈 Dashboard Highlights

The Power BI dashboard visualizes:
- Overall attrition rate and headcount by department
- Attrition breakdown by age band, gender, and job role
- Impact of overtime, business travel, and job satisfaction on attrition
- Compensation and tenure trends across employee segments

## 🛠️ How to Use

1. Clone this repository
2. Open `hr_dashboard.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
3. Explore the interactive visuals, filters, and slicers

## 🔧 Tools Used

- **Power BI** — dashboard design and DAX calculations
- **Excel/CSV** — source data

## 📌 Key Insights

- Employees who work overtime show a noticeably higher attrition rate.
- Attrition is more common among younger employees and those earlier in their tenure.
- Job satisfaction and work-life balance scores correlate with retention.

---

*Feel free to fork this project or reach out with suggestions!*
