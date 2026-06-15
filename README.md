# HR Analytics Dashboard – Power BI

An end-to-end HR Analytics dashboard built in Power BI, analyzing employee demographics, attrition trends, performance, and recruitment data for a workforce of 311 employees.

## 📊 Dashboard Preview

| Overview | Attrition Analysis | Employee Details |
|---|---|---|
| ![Overview](Screenshots/overview.png) | ![Attrition](Screenshots/attrition.png) | ![Employee Details](Screenshots/employee_details.png) |

## 📁 Repository Structure

```
├── PowerBI_File/
│   └── HR_Analytics_Dashboard.pbix
├── Dataset/
│   └── HRDataset_v14.csv
├── Screenshots/
│   ├── overview.png
│   ├── attrition.png
│   └── employee_details.png
└── README.md
```

## 🗂️ About the Dataset

Dataset: **HRDataset_v14** (311 employee records), originally created by Dr. Carla Patalano (Rcuoco), commonly used for HR analytics practice projects.

Key fields: Employee demographics (Age, Gender, Marital Status, Race, Citizenship), employment details (Department, Position, Salary, Manager, Recruitment Source), and performance data (Performance Score, Engagement Survey, Satisfaction, Absences, Days Late).

### Data Cleaning (Power Query)
- Fixed `DOB` 2-digit year parsing issue (e.g., `07/10/83` was being read as 2083 instead of 1983) using a custom column with a year-windowing rule.
- Standardized inconsistent casing in `HispanicLatino` column (`yes`/`Yes`, `no`/`No`).
- Trimmed leading/trailing whitespace from `Department` and `Position` columns.
- Set `Zip` column to Text type to preserve leading zeros.
- Applied `DateofHire`, `DateofTermination`, and `LastPerformanceReview_Date` as Date type using US locale (M/D/Y).

## 📄 Dashboard Pages

### 1. Overview
- KPI cards: Total Employees, Average Salary, Attrition Rate
- Total Employees by Gender (donut chart)
- Total Employees by Citizenship (donut chart)
- Total Employees by Marital Status (donut chart)
- Total Employees by Department (bar chart)
- Total Employees by RaceDesc (bar chart)
- Total Employees by Employee Age Band (bar chart)
- Year slicer

### 2. Attrition
- KPI cards: Terminated Employees, Active Employees, Attrition Rate
- Terminated Employees by Gender (donut chart)
- Attrition Rate by Year (line chart)
- Terminated Employees by Term Reason (bar chart)
- Year slicer

### 3. Employee Details
- Employee table with EmpID, Employee_Name, Gender, DOB, Citizenship, Department, DateofHire, Employee Age Band, EmploymentStatus
- Filters/slicers for Position, Department, Year

## 🔍 Key Stats Shown on Dashboard

- Total Employees: **311**
- Average Salary: **$69K**
- Terminated Employees: **104**
- Active Employees: **207**

## 🛠️ Tools Used
- **Power BI Desktop** – data modeling, DAX, visualization
- **Power Query** – data cleaning and transformation
- **DAX** – custom measures (Attrition Rate %, Active Employees, Avg Tenure, etc.)

## 🚀 How to Use
1. Clone this repo
2. Open `PowerBI_File/HR_Analytics_Dashboard.pbix` in Power BI Desktop
3. Refresh data source if needed (points to `Dataset/HRDataset_v14.csv`)

## 📌 Credits
- Dataset: HRDataset_v14 (publicly available HR analytics practice dataset)
- Built as a self-learning portfolio project, inspired by publicly available Power BI HR dashboard tutorials
