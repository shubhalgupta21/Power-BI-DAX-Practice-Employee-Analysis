# Power BI DAX Practice: Employee Analysis

A hands-on **DAX** practice project built in **Power BI Desktop**.
It answers 20 practice questions on an employee dataset and presents the results in a 4-page report covering basic measures, 
conditional measures, calculated columns, and `CALCULATE` with `ALLEXCEPT`.

## Project Overview

| Item | Details |
|---|---|
| **Tool** | Microsoft Power BI Desktop |
| **Language** | DAX (Data Analysis Expressions) |
| **Dataset** | 100 employee records (synthetic practice data) |
| **Goal** | Practise DAX measures, calculated columns and filter context, and present them in a clear report |

```

## Dataset

`employee_dataset_DAX__practice.xlsx` has 100 rows and 16 columns:

| Column | Description |
|---|---|
| EmployeeID | Unique employee ID |
| Name | Employee name (anonymised, e.g. `Emp_1`) |
| Department | HR, IT, Finance, Sales, Marketing |
| Gender | Male / Female |
| Age | Employee age |
| City | City of work |
| Country | India, UK, USA |
| Experience | Years of experience |
| Education | Graduate, Post-Graduate, PhD |
| Salary | Annual salary |
| Bonus | Bonus amount |
| PerformanceScore | Excellent, Good, Average, Poor |
| JoiningYear | Year the employee joined |
| ProjectsHandled | Number of projects handled |
| LeavesTaken | Leaves taken in a year |
| ManagerID | ID of the employee's manager |

> The data is synthetic and contains no real personal information.

## Practice Questions

The full list is in [`docs/DAX_Practice_Questions_docx.pdf`](docs/DAX_Practice_Questions_docx.pdf). 

| Section | Questions | Concepts practised |
|---|---|---|
| Basic Measures | Q1 to Q5 | `SUM`, `AVERAGE`, `COUNTROWS`, `MAX` |
| Conditional Measures | Q6 to Q10 | `CALCULATE` with multiple filter conditions |
| Calculated Columns | Q11 to Q13 | Column arithmetic, nested `IF`, `SWITCH` |
| SWITCH and IF | Q14 to Q15 | Performance grade and age group logic |
| CALCULATE Function | Q16 to Q20 | Filter context, `ALLEXCEPT`, grouping by manager |

## Report Pages

### Page 1: Overview (Q1 to Q5)
Cards for total salary, average bonus, IT employee count, maximum Finance salary and female employee count, plus a bar chart of employees by department. Department and Country slicers filter the page.

![Page 1]

### Page 2: Conditional Measures (Q6 to Q10)
Cards for average salary of IT employees over 30, average bonus in Sales with 5+ years of experience, total salary of male HR employees, employees with 10+ leaves, and average salary of Good performers who joined after 2015. A bar chart shows average salary by department.

![Page 2]

### Page 3: Calculated Columns (Q11 to Q15)
A table showing the new columns (total compensation, experience level, performance flag, performance grade and age group), with bar charts of employee counts for each grouping.

![Page 3]

### Page 4: CALCULATE and ALLEXCEPT (Q16 to Q20)
Cards for Marketing average salary with fewer than 5 leaves, total bonus for Excellent performers in the USA, and average salary of India employees who joined before 2010. Tables show average salary by department (using `ALLEXCEPT`) and employees with more than 10 projects per manager.

![Page 4]<img width="1280" height="800" alt="page-4" src="https://github.com/user-attachments/assets/500c8fe2-1b63-424d-8076-3e7110505628" />


## Key Results

| Measure | Result |
|---|---|
| Total salary | 7,489,088 |
| Average bonus | 18,190 |
| Employees in IT | 22 |
| Maximum salary in Finance | 117,708 |
| Female employees | 43 |
| Employees with 10+ leaves | 68 |
| Highest average salary by department | Marketing (79,189) |
| Largest department | Finance (24 employees) |
| Manager with most employees on 10+ projects | Manager 5 (7 employees) |

## Sample DAX

```DAX
-- Q6: Average salary of IT employees older than 30
Avg Salary IT Age 30+ =
CALCULATE(
    AVERAGE('EMPLOYEE DATA'[Salary]),
    'EMPLOYEE DATA'[Department] = "IT",
    'EMPLOYEE DATA'[Age] > 30
)

-- Q19: Average salary per department (ignores other filters)
Avg Salary By Department =
CALCULATE(
    AVERAGE('EMPLOYEE DATA'[Salary]),
    ALLEXCEPT('EMPLOYEE DATA', 'EMPLOYEE DATA'[Department])
)
```

## Skills Demonstrated

- Writing DAX measures and calculated columns
- Using `CALCULATE` to change filter context
- Using `ALLEXCEPT` to control which filters apply
- Conditional logic with `IF` and `SWITCH`
- Building cards, slicers, tables and bar charts in a Power BI report


