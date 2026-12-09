# Student Attendance MIS Dashboard

## 1. Project Overview

The **Student Attendance Management Information System (MIS)** is an Excel-based reporting project designed to monitor student attendance, identify absenteeism, analyse attendance performance and generate useful reports for school management.

This project demonstrates practical skills in Microsoft Excel, data management, data analysis, dashboard development and MIS reporting.

## 2. Business Objectives

- Maintain student attendance records.
- Calculate student attendance percentages.
- Identify students with low attendance.
- Monitor class-wise attendance performance.
- Analyse student absenteeism.
- Generate reports to support management decisions.

## 3. Dataset Description

**File:** `student_attendance.xlsx`

**Dataset Size:** 100 fictional student records.

| Field | Description |
|---|---|
| Student ID | Unique student identification |
| Student Name | Student name |
| Class | Class from 6 to 12 |
| Section | Section A, B or C |
| Working Days | Total working days |
| Present Days | Days attended |
| Absent Days | Days absent |
| Leave Days | Approved leave days |
| Attendance % | Attendance percentage |
| Attendance Status | Attendance performance category |

## 4. Excel Skills Demonstrated

- Sorting and Filtering
- SUM and COUNT Functions
- IF and IFERROR Functions
- Attendance Percentage Calculation
- Conditional Formatting
- Data Cleaning and Formatting
- Pivot Tables
- Pivot Charts
- KPI Dashboard Development
- MIS Reporting

## 5. Attendance Calculations

### Attendance Percentage

```excel
=IFERROR(F2/E2*100,0)
```

### Attendance Status

```excel
=IF(I2>=90,"Excellent",IF(I2>=75,"Good",IF(I2>=60,"Warning","Critical")))
```

### Attendance Classification

| Attendance Percentage | Status |
|---|---|
| 90% and above | Excellent |
| 75%–89.99% | Good |
| 60%–74.99% | Warning |
| Below 60% | Critical |

## 6. MIS Reports Developed

1. Student Attendance Report
2. Class-wise Average Attendance Report
3. Student Absenteeism Report
4. Top 10 Students – Highest Absenteeism
5. Low Attendance Analysis (Below 75%)
6. Attendance Distribution Analysis
7. Student Attendance Dashboard

## 7. Attendance Dashboard

The Excel dashboard provides a visual summary of student attendance and performance.

### Key Performance Indicators (KPIs)

- Total Students
- Average Attendance
- Critical Students
- Good Students
- Warning Students
- Total Present Days
- Total Absent Days

### Dashboard Charts

- Student Attendance Percentage
- Present Days vs Absent Days
- Attendance Distribution (Doughnut Chart)
- Class-wise Average Attendance
- Top 10 Students – Highest Absenteeism
- Average Attendance by Student Category

### Dashboard Preview

![Student Attendance Dashboard](Student_Attendance_Dashboard.png)

### PDF Dashboard Report

[View / Download Student Attendance Dashboard PDF](Student%20Attendance%20Dashboard%20Preview.pdf)

## Student Attendance MIS Dashboard

![Full Student Attendance Dashboard](Student_Attendance_Dashboard.png)

## 8. Tools and Technologies

- Microsoft Excel
- Pivot Tables and Pivot Charts
- Excel Formulas
- GitHub
- Data Analysis
- MIS Reporting

## 9. Business Value

This MIS project helps school management:

- Monitor student attendance performance.
- Identify students requiring special attention.
- Track class-wise attendance trends.
- Analyse absenteeism patterns.
- Make informed administrative decisions using data.

## 10. Project Structure

```text
Student-Attendance-MIS/
│
├── data/
│   └── student_attendance.xlsx
│
├── Student_Attendance_MIS_Dashboard.png
│
├── Student Attendance Dashboard Preview.pdf
│
└── README.md
```

## 11. Project Deliverables

1. Excel Attendance MIS Workbook
2. Interactive Attendance Dashboard
3. Dashboard Preview Image (PNG)
4. PDF Dashboard Report
5. Student Attendance Analysis

## 12. About the Author

**Sugumar Ranganathan**

MBA | Business Analyst | MIS & Data Analysis

GitHub: https://github.com/sugumarranganathan/

Portfolio: https://sugumarranganathan.github.io/sugumar-ai-portfolio/

---

*This project uses 100 fictional student records for educational, portfolio and interview demonstration purposes. No real student personal information is used.*
