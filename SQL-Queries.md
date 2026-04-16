# SQL Queries
  
## Overview of Queries
 
The `cse250_hr` project uses four SQL queries to retrieve, join, and display data from the five-table relational schema. Each query demonstrates a different aspect of SQL — from multi-table JOINs with column aliasing, to junction table resolution, to basic table inspection.
 
The queries are designed to reflect real-world HR reporting scenarios: viewing employee department assignments, tracking project staffing, and reviewing payroll data.
 
| Query | Tables Involved | Technique Used |
|---|---|---|
| Query 1 | `employees`, `departments`, `payroll` | Multi-table INNER JOIN with aliasing |
| Query 2 | `employees`, `employee_projects`, `projects` | Three-table JOIN resolving many-to-many |
| Query 3 | All five tables (individually) | Simple `SELECT *` table inspection |
| Query 4 | `employees`, `employee_projects`, `projects` | Ordered three-table JOIN |
 
---
 
## Query 1 — Employee Department and Payroll Report
 
### SQL Query
 
```sql
SELECT e.full_name, d.dept_name, e.role, p.amount AS last_pay
FROM employees e
JOIN departments d ON e.dept_id = d.dept_id
JOIN payroll p ON e.id = p.emp_id;
```
 
### Why This Query Is Important in Real HR Systems
 
In any organization, HR managers and finance teams regularly need a consolidated view of employee information that spans multiple record systems. Manually looking up an employee's department from one table and their recent salary payment from another would be inefficient and error-prone. A JOIN query solves this by combining all relevant data into a single result set in one operation.
 
This type of query is the backbone of HR reporting dashboards — it powers employee directories, payroll audit reports, budget allocation reviews, and headcount analysis tools.
 
### How the Query Works
 
1. **`FROM employees e`** — starts with the `employees` table as the base, aliased as `e`.
2. **`JOIN departments d ON e.dept_id = d.dept_id`** — joins the `departments` table by matching `dept_id` values. This attaches each employee's department name to their record.
3. **`JOIN payroll p ON e.id = p.emp_id`** — joins the `payroll` table by matching the employee's `id` to the `emp_id` in `payroll`. This attaches each employee's most recent payment amount.
4. **`SELECT e.full_name, d.dept_name, e.role, p.amount AS last_pay`** — selects only the relevant columns, renaming `p.amount` to `last_pay` using `AS` aliasing for readability.
### Real-World Analogy
 
> Imagine an HR administrator who needs to print a monthly employee payment summary. Instead of pulling one binder for employee names, another for department assignments, and a third for payroll records — they run a single report that combines all three. This query is that report.
 
### Sample Output
 
| full_name | dept_name | role | last_pay |
|---|---|---|---|
| Aarav Sharma | IT | Software Engineer | 85000.00 |
| Priya Mehta | HR | HR Manager | 75000.00 |
| Rohan Gupta | Finance | Financial Analyst | 82000.00 |
| Sanya Malhotra | IT | System Architect | 105000.00 |
| Vikram Singh | HR | Recruitment Specialist | 62000.00 |
| Ananya Iyer | IT | Data Scientist | 98000.00 |
| Kabir Verma | Finance | Accountant | 68000.00 |
| Ishani Kapoor | IT | DevOps Engineer | 92000.00 |
| Arjun Reddy | HR | Employee Relations | 58000.00 |
| Meera Joshi | Finance | Portfolio Manager | 110000.00 |
 
**Result:** 10 rows — one row per employee, showing their department and most recent payroll amount.
 
---
 
## Query 2 — Employee Project Assignments
 
### SQL Query
 
```sql
SELECT
    e.id AS 'Employee ID',
    e.full_name AS 'Full Name',
    p.project_name AS 'Project Name'
FROM employees e
JOIN employee_projects ep ON e.id = ep.employee_id
JOIN projects p ON ep.project_id = p.project_id
ORDER BY e.id;
```
 
### Why This Query Is Important in Real HR Systems
 
Tracking which employees are assigned to which projects is a fundamental requirement of project-based HR management. Resource allocation, workload assessment, project cost analysis, and staffing audits all depend on accurate employee-to-project mapping data.
 
In organizations where employees can work across multiple departments and projects simultaneously, a query that resolves the many-to-many relationship between people and projects is essential. Without this kind of query, HR and project managers would have no systematic way to answer questions like "Who is working on Project X?" or "How many projects is this employee currently assigned to?"
 
### How the Query Works
 
1. **`FROM employees e`** — starts with the `employees` table.
2. **`JOIN employee_projects ep ON e.id = ep.employee_id`** — joins the junction table `employee_projects` using the employee's ID. This gives access to the `project_id` for each assignment.
3. **`JOIN projects p ON ep.project_id = p.project_id`** — joins the `projects` table using the `project_id` from the junction table. This attaches the project name to each assignment record.
4. **`SELECT e.id AS 'Employee ID', e.full_name AS 'Full Name', p.project_name AS 'Project Name'`** — selects only the three most relevant columns with readable aliases.
5. **`ORDER BY e.id`** — sorts the result set by employee ID in ascending order for organized output.
### Real-World Analogy
 
> Think of a project manager reviewing a resource allocation spreadsheet. They want to see, in a single list ordered by employee number, every person's name and which project team they are currently part of. This query generates exactly that list from the relational database.
 
### Sample Output
 
| Employee ID | Full Name | Project Name |
|---|---|---|
| 1 | Aarav Sharma | Cloud Migration |
| 2 | Priya Mehta | HR Portal Redesign |
| 3 | Rohan Gupta | Financial Audit 2026 |
| 4 | Sanya Malhotra | Cloud Migration |
| 5 | Vikram Singh | HR Portal Redesign |
| 6 | Ananya Iyer | Cloud Migration |
| 7 | Kabir Verma | Financial Audit 2026 |
| 8 | Ishani Kapoor | Cloud Migration |
| 9 | Arjun Reddy | HR Portal Redesign |
| 10 | Meera Joshi | Financial Audit 2026 |
 
**Result:** 10 rows — each employee is assigned to exactly one project in the current dataset. The output is ordered by employee ID.
 
**Observation:** Cloud Migration (project 1) has the most employees assigned (Aarav Sharma, Sanya Malhotra, Ananya Iyer, Ishani Kapoor — 4 employees), reflecting its large budget of $500,000.
 
---
 
## Query 3 — Full Table Inspection Queries
 
### SQL Queries
 
```sql
SELECT * FROM departments;
SELECT * FROM employees;
SELECT * FROM projects;
SELECT * FROM payroll;
SELECT * FROM employee_projects;
```
 
### Why These Queries Are Important in Real HR Systems
 
Simple `SELECT *` queries are used by database administrators and developers to inspect the full contents of a table during development, testing, and debugging. They are also frequently used in audit scenarios where a full snapshot of a table's data is required at a specific point in time.
 
In an HR context, these table inspection queries are useful for:
 
- Verifying that data was inserted correctly after a batch import
- Auditing the current state of employee records
- Cross-checking payroll data against expected values
- Confirming project and department records are complete
### How the Queries Work
 
These are the simplest possible SQL queries. Each follows the same structure:
 
- **`SELECT *`** — retrieves all columns from the table.
- **`FROM <table_name>`** — specifies which table to query.
No filtering, joining, or aggregation is performed. The queries return every row and every column from the specified table.
 
### Real-World Analogy
 
> This is equivalent to opening a filing cabinet drawer and laying out all the folders to see everything that's in it. It provides a complete, unfiltered view of the stored data.
 
### Sample Output — `SELECT * FROM departments`
 
| dept_id | dept_name |
|---|---|
| 1 | IT |
| 2 | HR |
| 3 | Finance |
| 4 | Engineering |
| 5 | Marketing |
 
### Sample Output — `SELECT * FROM projects`
 
| project_id | project_name | budget |
|---|---|---|
| 1 | Cloud Migration | 500000.00 |
| 2 | HR Portal Redesign | 150000.00 |
| 3 | Financial Audit 2026 | 75000.00 |
 
### Sample Output — `SELECT * FROM payroll` (abbreviated)
 
| transaction_id | emp_id | payment_date | amount |
|---|---|---|---|
| 1 | 1 | 2026-01-31 | 85000.00 |
| 2 | 2 | 2026-01-31 | 75000.00 |
| 3 | 3 | 2026-01-31 | 82000.00 |
| ... | ... | ... | ... |
| 10 | 10 | 2026-01-31 | 110000.00 |
 
**Result:** Each query returns all rows for the respective table with no filtering applied.
 
---
 
## Query 4 — Employee Projects Raw Join
 
### SQL Query
 
```sql
SELECT * FROM employee_projects;
```
 
> This query is paired alongside the full `SELECT *` suite but also complements the structured JOIN query (Query 2) above. For context, the raw junction table output is shown below.
 
### Why This Query Is Important in Real HR Systems
 
Directly inspecting the junction table `employee_projects` is useful for verifying assignment integrity. Database administrators can use this query to confirm that:
 
- All assignments have valid `employee_id` and `project_id` values
- The `assigned_date` field was populated correctly
- No duplicate composite key pairs exist
- The assignment data is consistent with what appears in the three-table JOIN (Query 2)
In HR audit scenarios, raw junction table data is also reviewed to track the history of project staffing decisions — when each employee was assigned to each project.
 
### How the Query Works
 
- **`SELECT *`** — retrieves all three columns of `employee_projects`: `employee_id`, `project_id`, and `assigned_date`.
- **`FROM employee_projects`** — targets the junction table directly.
No joins are performed. The raw composite key pairs and assignment dates are returned as-is.
 
### Real-World Analogy
 
> Imagine an HR coordinator reviewing a master assignment log — a simple spreadsheet that lists every employee number, the project number they are assigned to, and the date they were added to that project. This query produces exactly that log from the database.
 
### Sample Output
 
| employee_id | project_id | assigned_date |
|---|---|---|
| 1 | 1 | 2026-01-31 |
| 2 | 2 | 2026-01-31 |
| 3 | 3 | 2026-01-31 |
| 4 | 1 | 2026-01-31 |
| 5 | 2 | 2026-01-31 |
| 6 | 1 | 2026-01-31 |
| 7 | 3 | 2026-01-31 |
| 8 | 1 | 2026-01-31 |
| 9 | 2 | 2026-01-31 |
| 10 | 3 | 2026-01-31 |
 
**Result:** 10 rows — each representing one unique employee–project assignment. The composite key `(employee_id, project_id)` is unique across all rows.
 
**Observation:** Project 1 (Cloud Migration) appears 4 times, Project 2 (HR Portal Redesign) 3 times, and Project 3 (Financial Audit 2026) 3 times.
 
---
 
## Query Design Summary
 
| Query | JOIN Count | Tables | Key Concepts |
|---|---|---|---|
| Query 1 | 2 JOINs | `employees`, `departments`, `payroll` | INNER JOIN, column aliasing (`AS`) |
| Query 2 | 2 JOINs | `employees`, `employee_projects`, `projects` | Junction table resolution, `ORDER BY` |
| Query 3 | 0 JOINs | All five tables | `SELECT *`, table inspection |
| Query 4 | 0 JOINs | `employee_projects` | Raw junction table data, composite key |
 
These four queries collectively demonstrate the spectrum of SQL from simple table reads to multi-table analytical joins — providing a practical foundation for understanding how relational data can be queried for real-world HR reporting scenarios.

---
 
*Documentation maintained as part of the CSE250 course project — GitHub Wiki.*