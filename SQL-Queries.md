# SQL Queries
 
## Overview
 
SQL queries are the primary means by which structured data stored in the relational database is retrieved, aggregated, and made meaningful. The four queries documented on this page represent the core analytical questions that any HR information system must be able to answer:
 
1. **Who works here and where?** — Basic employee-department join
2. **How are employees distributed?** — Department headcount aggregation
3. **Who are the top earners?** — Salary filtering using a subquery
4. **Who is working on what?** — Multi-table join across the many-to-many relationship
Each query is presented with its full SQL code, a real-world HR context, a step-by-step explanation of how the query works, a real-world analogy, and a sample output table demonstrating expected results.
 
---
 
## Query 1 — List All Employees with Their Department Names
 
### SQL Query
 
```sql
SELECT
    e.id,
    e.full_name,
    e.role,
    d.name AS department,
    e.salary
FROM employees e
JOIN departments d ON e.department_id = d.id
ORDER BY d.name, e.full_name;
```
 
### Why This Query Is Important in Real HR Systems
 
Every HR system must be able to produce a **complete staff directory** that shows not just raw employee data, but also the contextual information (such as department name) needed to make that data understandable to a human reader. This query is the foundation of employee roster reports, org chart data exports, and compliance submissions.
 
Without this kind of join, a viewer would only see numeric `department_id` values (1, 2, 3) rather than readable names like "IT" or "Finance" — making the data unusable for business purposes.
 
### How the Query Works
 
1. **FROM employees e** — The `employees` table is the primary data source, aliased as `e` for brevity.
2. **JOIN departments d ON e.department_id = d.id** — An `INNER JOIN` links each employee row to its corresponding department row by matching the `department_id` foreign key against the `departments` primary key. Only employees with a valid department match are returned (which is guaranteed by the NOT NULL foreign key constraint).
3. **SELECT columns** — Specific columns are selected from both tables. `d.name AS department` renames the column in the output for clarity.
4. **ORDER BY d.name, e.full_name** — Results are sorted first alphabetically by department name, then by employee name within each department — useful for generating clean printed reports.
### Real-World Analogy
 
This is the equivalent of a company printing its **employee phone book**, where each person's listing includes not just their name but also which floor/office they sit in (their department). You have two separate filing systems — one for people, one for departments — and you merge them to produce the complete picture.
 
### Sample Output
 
| id | full_name | role | department | salary |
|---|---|---|---|---|
| 3 | Rohan Gupta | Financial Analyst | Finance | 82000.00 |
| 7 | Kabir Verma | Accountant | Finance | 68000.00 |
| 10 | Meera Joshi | Portfolio Manager | Finance | 110000.00 |
| 9 | Arjun Reddy | Employee Relations | HR | 58000.00 |
| 2 | Priya Mehta | HR Manager | HR | 75000.00 |
| 5 | Vikram Singh | Recruitment Specialist | HR | 62000.00 |
| 1 | Aarav Sharma | Software Engineer | IT | 85000.00 |
| 6 | Ananya Iyer | Data Scientist | IT | 98000.00 |
| 8 | Ishani Kapoor | DevOps Engineer | IT | 92000.00 |
| 4 | Sanya Malhotra | System Architect | IT | 105000.00 |
 
> 10 rows returned. All employees are shown, grouped by department and sorted by name within each group.
 
---
 
## Query 2 — Count Employees per Department
 
### SQL Query
 
```sql
SELECT
    d.name          AS department,
    COUNT(e.id)     AS employee_count,
    SUM(e.salary)   AS total_payroll,
    AVG(e.salary)   AS average_salary
FROM departments d
LEFT JOIN employees e ON e.department_id = d.id
GROUP BY d.id, d.name
ORDER BY employee_count DESC;
```
 
### Why This Query Is Important in Real HR Systems
 
**Headcount reporting** is one of the most frequently requested reports in any HR function. Management, finance, and operations teams regularly need to know how employees are distributed across departments to:
 
- Plan workforce budgets and hiring targets
- Identify over-staffed or under-staffed departments
- Allocate project resources and compute cost-per-department metrics
- Submit compliance reports to regulatory bodies
The `total_payroll` and `average_salary` columns make this query a multi-metric department summary — an essential tool for compensation analysis.
 
### How the Query Works
 
1. **FROM departments d** — The query starts from the `departments` table to ensure all departments appear in the output, even those with no employees.
2. **LEFT JOIN employees e ON e.department_id = d.id** — A `LEFT JOIN` (rather than `INNER JOIN`) is used so that departments with zero employees still appear in the result. With an `INNER JOIN`, Engineering and Marketing would be silently omitted.
3. **COUNT(e.id)** — Counts the number of non-NULL `e.id` values per group. For departments with no employees, this correctly returns 0 (since `e.id` will be NULL on the left-joined rows).
4. **SUM(e.salary)** — Totals the salaries within each department group. Returns NULL for empty departments — which can be wrapped in `COALESCE(SUM(e.salary), 0)` to display 0 instead.
5. **AVG(e.salary)** — Computes the mean salary per department.
6. **GROUP BY d.id, d.name** — Collapses all rows belonging to the same department into a single summary row.
7. **ORDER BY employee_count DESC** — Orders departments from most to least populated.
### Real-World Analogy
 
This is like a **department budget meeting spreadsheet** where each row represents one team, and the columns tell you how many people are in that team, how much the team costs in salary every month, and what the average pay looks like. HR uses this to ask: "Are we paying IT more than Finance? Is Marketing understaffed?"
 
### Sample Output
 
| department | employee_count | total_payroll | average_salary |
|---|---|---|---|
| IT | 4 | 380000.00 | 95000.00 |
| HR | 3 | 195000.00 | 65000.00 |
| Finance | 3 | 260000.00 | 86666.67 |
| Engineering | 0 | NULL | NULL |
| Marketing | 0 | NULL | NULL |
 
> 5 rows returned — one per department, including departments with zero employees due to the LEFT JOIN.
 
---
 
## Query 3 — Employees Earning Above Average Salary
 
### SQL Query
 
```sql
SELECT
    e.full_name,
    e.role,
    d.name   AS department,
    e.salary,
    ROUND((e.salary - avg_salary.avg_sal), 2) AS above_average_by
FROM employees e
JOIN departments d ON e.department_id = d.id
JOIN (
    SELECT AVG(salary) AS avg_sal FROM employees
) AS avg_salary ON e.salary > avg_salary.avg_sal
ORDER BY e.salary DESC;
```
 
### Why This Query Is Important in Real HR Systems
 
Salary benchmarking is a critical function in HR and compensation management. Being able to identify employees who earn above the organizational average is useful for:
 
- **Retention analysis** — High earners may be flight risks if better offers emerge elsewhere.
- **Budget review** — Leadership needs to understand what fraction of payroll is concentrated in above-average salaries.
- **Pay equity audits** — Regulators may require companies to demonstrate fair compensation practices.
- **Succession planning** — Senior, high-earning employees are often those with critical institutional knowledge.
### How the Query Works
 
1. **Subquery `(SELECT AVG(salary) AS avg_sal FROM employees)`** — A derived table (inline subquery) computes the overall average salary across all employees. This is evaluated once before the outer query runs.
2. **JOIN ... ON e.salary > avg_salary.avg_sal** — The outer query joins each employee to this single-row subquery result using a non-equijoin condition (`>` rather than `=`). Only employees whose salary exceeds the computed average are included in the result.
3. **ROUND((e.salary - avg_salary.avg_sal), 2) AS above_average_by** — An additional computed column shows exactly how much above average each qualifying employee's salary is, rounded to two decimal places.
4. **ORDER BY e.salary DESC** — Results are sorted from highest to lowest salary.
> The average salary across all 10 employees is: (85000 + 75000 + 82000 + 105000 + 62000 + 98000 + 68000 + 92000 + 58000 + 110000) / 10 = **835000 / 10 = ₹83,500**
 
### Real-World Analogy
 
Imagine your company's finance team is preparing a **compensation review report**. They need a list of employees whose salary is higher than the company's average so that they can flag those for the next budget cycle. This query is the equivalent of a manager asking: "Show me everyone who earns more than what we pay on average — and tell me by how much."
 
### Sample Output
 
| full_name | role | department | salary | above_average_by |
|---|---|---|---|---|
| Meera Joshi | Portfolio Manager | Finance | 110000.00 | 26500.00 |
| Sanya Malhotra | System Architect | IT | 105000.00 | 21500.00 |
| Ananya Iyer | Data Scientist | IT | 98000.00 | 14500.00 |
| Ishani Kapoor | DevOps Engineer | IT | 92000.00 | 8500.00 |
| Aarav Sharma | Software Engineer | IT | 85000.00 | 1500.00 |
 
> 5 out of 10 employees earn above the organizational average salary of ₹83,500.
 
---
 
## Query 4 — Employees and Their Assigned Projects
 
### SQL Query
 
```sql
SELECT
    e.full_name      AS employee,
    e.role,
    d.name           AS department,
    p.project_name   AS project,
    p.budget         AS project_budget
FROM employee_projects ep
JOIN employees e ON ep.employee_id = e.id
JOIN departments d ON e.department_id = d.id
JOIN projects p ON ep.project_id = p.id
ORDER BY e.full_name, p.project_name;
```
 
### Why This Query Is Important in Real HR Systems
 
Understanding **who is working on what** is fundamental to project management, resource planning, and workload balancing within HR and operations. This query enables:
 
- **Resource utilization reports** — Identifying employees who are contributing to multiple projects versus those with no active assignments.
- **Project staffing views** — Giving project managers a quick view of their team composition across departments.
- **Budget attribution** — Understanding which department's staff are being allocated to high-budget projects.
- **Billing and timesheet validation** — Cross-referencing project assignments against submitted timesheets.
This query is also the most structurally complex in the system, requiring a **three-way join** across `employee_projects`, `employees`, `departments`, and `projects`.
 
### How the Query Works
 
1. **FROM employee_projects ep** — The junction table is the starting point, as it contains the raw assignment pairings.
2. **JOIN employees e ON ep.employee_id = e.id** — Resolves each `employee_id` in the junction table to a full employee record, providing name, role, and department reference.
3. **JOIN departments d ON e.department_id = d.id** — Further resolves the `department_id` foreign key to a human-readable department name.
4. **JOIN projects p ON ep.project_id = p.id** — Resolves each `project_id` to a full project record, providing the project name and budget.
5. **SELECT** — Combines columns from all four tables into a single, readable row per assignment.
6. **ORDER BY** — Results are sorted by employee name, then by project name within each employee — useful for producing per-employee project summaries.
### Real-World Analogy
 
This is like pulling up the **project staffing matrix** that a consulting firm maintains — a grid that shows every consultant's name on one axis and every active engagement on the other. Each marked cell in the matrix is a row in `employee_projects`. This query flattens that matrix into a readable list.
 
### Sample Output
 
| employee | role | department | project | project_budget |
|---|---|---|---|---|
| Aarav Sharma | Software Engineer | IT | Cloud Migration | 500000.00 |
| Aarav Sharma | Software Engineer | IT | HR Portal Redesign | 150000.00 |
| Ananya Iyer | Data Scientist | IT | Financial Audit 2026 | 75000.00 |
| Ishani Kapoor | DevOps Engineer | IT | Cloud Migration | 500000.00 |
| Meera Joshi | Portfolio Manager | Finance | Financial Audit 2026 | 75000.00 |
| Priya Mehta | HR Manager | HR | HR Portal Redesign | 150000.00 |
| Rohan Gupta | Financial Analyst | Finance | Financial Audit 2026 | 75000.00 |
| Sanya Malhotra | System Architect | IT | Cloud Migration | 500000.00 |
 
> 8 rows returned (based on sample assignment data). Aarav Sharma appears twice because he is assigned to two projects. Cloud Migration is the most staffed project with three assigned employees.
 
---
 
> **Previous:** [Table Documentation](table-documentation) | **Next:** [System Limitations →](system-limitations)