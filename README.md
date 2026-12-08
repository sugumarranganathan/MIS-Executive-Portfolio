# Student Attendance MIS

## 1. Project Overview

The Student Attendance Management Information System (MIS) is an Excel-based reporting project designed to monitor student attendance, identify absenteeism, and generate useful reports for school management.

This project demonstrates practical skills in Microsoft Excel, data management, attendance analysis, and MIS reporting.

## 2. Business Objective

- Maintain student attendance records.
- Calculate student attendance percentages.
- Identify students with low attendance.
- Monitor class-wise attendance performance.
- Generate reports to support management decisions.

## 3. Dataset Description

**File:** `student_attendance.xlsx`

**Dataset size:** 100 fictional student records.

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
- SUM and COUNT
- IF and IFERROR
- Attendance Percentage Calculation
- Conditional Analysis
- Data Formatting
- MIS Reporting

## 5. Attendance Calculation

**Attendance Percentage:**

`=IFERROR(F2/E2*100,0)`

**Attendance Status:**

`=IF(I2>=90,"Excellent",IF(I2>=75,"Good",IF(I2>=60,"Warning","Critical")))`

| Attendance | Status |
|---|---|
| 90% and above | Excellent |
| 75%–89.99% | Good |
| 60%–74.99% | Warning |
| Below 60% | Critical |

## 6. Planned MIS Reports

1. Student Attendance Report
2. Class-wise Attendance Report
3. Student Absentee Report
4. Low Attendance Report (Below 75%)
5. Monthly Attendance Summary
6. Attendance Dashboard

## 7. Tools Used

- Microsoft Excel
- GitHub
- Data Analysis
- MIS Reporting

## 8. Business Value

This MIS project helps school management monitor attendance, identify students requiring attention, track attendance trends, and make informed administrative decisions.

## 9. Project Structure

```text
Student-Attendance-MIS/
│
├── README.md
├── data/
│   └── student_attendance.xlsx
├── reports/
└── dashboard/
```

## 10. Author

**Sugumar Ranganathan**

MBA | Business Analyst | MIS & Data Analysis

GitHub: https://github.com/sugumarranganathan

Portfolio: https://sugumarranganathan.github.io/sugumar-ai-portfolio/

---

*This project uses fictional student data for educational and interview demonstration purposes.*
