# DAX Measures Documentation | HR Analytics Dashboard

## Overview

This document contains the key DAX measures used for HR Analytics reporting in Microsoft Power BI.

The measures help calculate workforce KPIs, employee attrition, average salary, employee age and years of service.

**Data Model:** HR_Analytics

## 1. Total Employees

```dax
Total Employees =
DISTINCTCOUNT(HR_Analytics[EmployeeID])
```

**Purpose:** Calculates the total number of unique employees.

## 2. Attrition Count

```dax
Attrition Count =
CALCULATE(
    DISTINCTCOUNT(HR_Analytics[EmployeeID]),
    HR_Analytics[Attrition] = "Yes"
)
```

**Purpose:** Counts employees who have left the organization.

## 3. Attrition Rate

```dax
Attrition Rate =
DIVIDE(
    [Attrition Count],
    [Total Employees],
    0
)
```

**Purpose:** Calculates the percentage of employees who have left the organization.

**Formatting:** Percentage with 2 decimal places.

## 4. Average Age

```dax
Average Age =
AVERAGE(HR_Analytics[Age])
```

**Purpose:** Calculates the average age of employees.

## 5. Average Salary

```dax
Average Salary =
AVERAGE(HR_Analytics[MonthlyIncome])
```

**Purpose:** Calculates the average monthly salary across employees.

## 6. Average Years at Company

```dax
Average Years at Company =
AVERAGE(HR_Analytics[YearsAtCompany])
```

**Purpose:** Calculates the average employee tenure in the organization.

## DAX Functions Used

| Function | Purpose |
|---|---|
| DISTINCTCOUNT() | Counts unique employee IDs |
| CALCULATE() | Evaluates expressions under modified filter context |
| DIVIDE() | Performs safe division |
| AVERAGE() | Calculates arithmetic average |

## Business Applications

These measures support:

- Workforce size monitoring.
- Employee attrition analysis.
- Employee retention reporting.
- Salary distribution analysis.
- Workforce demographic analysis.
- HR performance monitoring.

## Author

**Pallab Sharma**

Senior Analyst | Data Analytics | SQL | Python | Power BI

GitHub: https://github.com/Pallab1995

LinkedIn: https://www.linkedin.com/in/pallabsharma-data-ml/
