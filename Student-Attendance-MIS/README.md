# Student Attendance MIS Dashboard

An Excel-based Management Information System (MIS) project designed to monitor student attendance, analyse attendance performance and support school management decision-making.

## 1. Project Overview

The Student Attendance Management Information System (MIS) is an Excel-based reporting project developed to monitor student attendance, identify absenteeism and generate meaningful reports for school management.

This project demonstrates practical skills in Microsoft Excel, data management, attendance analysis, Pivot Tables and MIS dashboard reporting.

## 2. Business Objective

- Maintain student attendance records.
- Calculate student attendance percentages.
- Identify students with low attendance.
- Monitor attendance performance.
- Categorise students based on attendance levels.
- Generate reports to support management decisions.
- Improve attendance monitoring through data analysis.

## 3. Dataset Description

**File Name:** `student_attendance.xlsx`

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

- Data Cleaning and Formatting
- Sorting and Filtering
- SUM and COUNT functions
- IF and IFERROR functions
- Attendance Percentage Calculation
- Conditional Analysis
- Pivot Tables
- Pivot Charts
- Doughnut Chart Visualization
- MIS Dashboard Development
- Data Analysis and Reporting

## 5. Attendance Calculation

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
| 75% – 89.99% | Good |
| 60% – 74.99% | Warning |
| Below 60% | Critical |

## 6. MIS Dashboard

The Student Attendance MIS Dashboard was developed using Excel Pivot Tables and a Doughnut Chart.

### Dashboard Highlights

- Excellent Attendance: 36 Students (36%)
- Good Attendance: 38 Students (38%)
- Warning Attendance: 26 Students (26%)
- Total Students: 100

### Dashboard Screenshot

![Student Attendance MIS Dashboard](Student_Attendance_MIS_Dashboard.png)

## 7. Planned MIS Reports

The project can be extended with the following reports:

1. Student Attendance Report
2. Class-wise Attendance Report
3. Student Absentee Report
4. Low Attendance Report (Below 75%)
5. Monthly Attendance Summary
6. Attendance Performance Dashboard

## 8. Tools Used

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data management and analysis |
| Pivot Tables | Attendance summarisation |
| Pivot Charts | Data visualization |
| GitHub | Project documentation and portfolio |
| Data Analysis | Attendance performance monitoring |

## 9. Project Outcome

Successfully developed an Excel-based Student Attendance MIS Dashboard using Pivot Tables and Doughnut Chart visualization.

The dashboard provides a clear overview of attendance performance and helps school management identify attendance categories requiring attention.

### Key Findings

- 36% of students fall under Excellent attendance.
- 38% of students fall under Good attendance.
- 26% of students fall under Warning attendance.

**Business Value:**

This MIS project helps school management monitor attendance, identify students requiring attention, track attendance performance and make informed administrative decisions.

## 10. Project Structure

```text
Student-Attendance-MIS/
│
├── README.md
├── Student_Attendance_MIS_Dashboard.png
│
└── data/
    └── student_attendance.xlsx
```

## 📊 Dashboard Report

### Student Attendance MIS Dashboard

This project analyses attendance records of 100 fictional students using Microsoft Excel.

**Dashboard Preview**

![Student Attendance Dashboard](Student_Attendance_MIS_Dashboard.png)

**Download / View PDF Report**

[View Student Attendance Dashboard PDF](Student%20Attendance%20Dashboard%20Preview.pdf)

### Key Skills Demonstrated
- Microsoft Excel
- Data Cleaning and Analysis
- Pivot Tables and Pivot Charts
- KPI Dashboard Development
- Attendance Reporting
- Data Visualization

### Project Deliverables
1. Excel Attendance MIS Workbook
2. Dashboard Preview (PNG)
3. Dashboard Report (PDF)

## 11. Author

**Sugumar Ranganathan**

MBA | Business Analyst | MIS & Data Analysis

- GitHub: https://github.com/sugumarranganathan
- Portfolio: https://sugumarranganathan.github.io/sugumar-ai-portfolio/

---

**Project Category:** MIS & Data Analysis

**Project Type:** Excel-Based MIS Dashboard

**Tool:** Microsoft Excel

**Created By:** Sugumar Ranganathan

*Note: This project uses fictional student data for educational and interview demonstration purposes.*
