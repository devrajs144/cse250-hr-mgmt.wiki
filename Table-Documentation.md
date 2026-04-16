# Table Documentation
 
## Table Summary
 
The following table provides a high-level summary of all five tables in the `cse250_hr` database:
 
| Table Name | Primary Key | Foreign Keys | Purpose |
|---|---|---|---|
| `departments` | `dept_id` | None | Stores organizational department records |
| `employees` | `id` | `dept_id → departments` | Stores employee personal and role data |
| `projects` | `project_id` | None | Stores company project and budget data |
| `payroll` | `transaction_id` | `emp_id → employees` | Records individual payroll payment transactions |
| `employee_projects` | `(employee_id, project_id)` | `employee_id → employees`, `project_id → projects` | Junction table mapping employees to projects |
 
---
 
## Table 1 — departments
 
### Purpose
 
The `departments` table stores the organizational divisions within the company. It acts as the **top-level parent** in the schema, with the `employees` table referencing it via a foreign key. Every employee must be assigned to one of the departments stored in this table.
 
### Column Descriptions
 
| Column | Data Type | Constraints | Description |
|---|---|---|---|
| `dept_id` | `INT` | `PRIMARY KEY`, `AUTO_INCREMENT` | Unique identifier for each department. Auto-incremented by MySQL. |
| `dept_name` | `VARCHAR(50)` | `NOT NULL` | Name of the department (e.g., "IT", "HR", "Finance"). |
 
### Constraints Summary
 
- `dept_id` is the **primary key** and is auto-generated — no manual value is required on insert.
- `dept_name` is **NOT NULL** — every department record must have a name.
- No foreign key constraints are defined on this table; it is a root/parent table.
### Sample Data
 
| dept_id | dept_name |
|---|---|
| 1 | IT |
| 2 | HR |
| 3 | Finance |
| 4 | Engineering |
| 5 | Marketing |
 
### CREATE TABLE Statement
 
```sql
CREATE TABLE departments (
    dept_id INT PRIMARY KEY AUTO_INCREMENT,
    dept_name VARCHAR(50) NOT NULL
);
```
 
---
 
## Table 2 — employees
 
### Purpose
 
The `employees` table is the **central entity** of the `cse250_hr` schema. It stores the core information about each individual working in the organization, including their name, role, department assignment, and base salary. This table participates in relationships with `departments`, `payroll`, and `employee_projects`.
 
### Column Descriptions
 
| Column | Data Type | Constraints | Description |
|---|---|---|---|
| `id` | `INT` | `PRIMARY KEY`, `AUTO_INCREMENT` | Unique identifier for each employee. Auto-incremented. |
| `full_name` | `VARCHAR(100)` | `NOT NULL` | The employee's full legal name. |
| `role` | `VARCHAR(50)` | — | The employee's job title or role (e.g., "Software Engineer"). Nullable. |
| `dept_id` | `INT` | `FOREIGN KEY → departments.dept_id` | The ID of the department this employee belongs to. |
| `salary` | `DECIMAL(10,2)` | — | The employee's base salary. Stored as a fixed-point decimal. Nullable. |
 
### Constraints Summary
 
- `id` is the **primary key** — uniquely identifies each employee.
- `full_name` is **NOT NULL** — every employee must have a name on record.
- `dept_id` is a **foreign key** referencing `departments(dept_id)` — ensures the employee belongs to a valid department.
- `role` and `salary` are nullable — these fields may be omitted for newly created records if the information is not yet available.
### Sample Data
 
| id | full_name | role | dept_id | salary |
|---|---|---|---|---|
| 1 | Aarav Sharma | Software Engineer | 1 | 85000.00 |
| 2 | Priya Mehta | HR Manager | 2 | 75000.00 |
| 3 | Rohan Gupta | Financial Analyst | 3 | 82000.00 |
| 4 | Sanya Malhotra | System Architect | 1 | 105000.00 |
| 5 | Vikram Singh | Recruitment Specialist | 2 | 62000.00 |
| 6 | Ananya Iyer | Data Scientist | 1 | 98000.00 |
| 7 | Kabir Verma | Accountant | 3 | 68000.00 |
| 8 | Ishani Kapoor | DevOps Engineer | 1 | 92000.00 |
| 9 | Arjun Reddy | Employee Relations | 2 | 58000.00 |
| 10 | Meera Joshi | Portfolio Manager | 3 | 110000.00 |
 
### CREATE TABLE Statement
 
```sql
CREATE TABLE employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    full_name VARCHAR(100) NOT NULL,
    role VARCHAR(50),
    dept_id INT,
    salary DECIMAL(10, 2),
    FOREIGN KEY (dept_id) REFERENCES departments(dept_id)
);
```
 
---
 
## Table 3 — projects
 
### Purpose
 
The `projects` table stores information about company initiatives or tasks that employees can be assigned to. Each project has a name and a budget. This table is one of the two parent tables in the many-to-many relationship resolved by `employee_projects`.
 
### Column Descriptions
 
| Column | Data Type | Constraints | Description |
|---|---|---|---|
| `project_id` | `INT` | `PRIMARY KEY`, `AUTO_INCREMENT` | Unique identifier for each project. Auto-incremented. |
| `project_name` | `VARCHAR(100)` | `NOT NULL` | The name or title of the project (e.g., "Cloud Migration"). |
| `budget` | `DECIMAL(15,2)` | — | The approved financial budget for the project. Nullable. |
 
### Constraints Summary
 
- `project_id` is the **primary key** — uniquely identifies each project.
- `project_name` is **NOT NULL** — every project must have a name.
- `budget` uses `DECIMAL(15,2)` to allow for large monetary values (up to 999,999,999,999,999.99).
- No foreign key constraints are defined on this table; it is a root/parent table.
### Sample Data
 
| project_id | project_name | budget |
|---|---|---|
| 1 | Cloud Migration | 500000.00 |
| 2 | HR Portal Redesign | 150000.00 |
| 3 | Financial Audit 2026 | 75000.00 |
 
### CREATE TABLE Statement
 
```sql
CREATE TABLE projects (
    project_id INT PRIMARY KEY AUTO_INCREMENT,
    project_name VARCHAR(100) NOT NULL,
    budget DECIMAL(15, 2)
);
```
 
---
 
## Table 4 — payroll
 
### Purpose
 
The `payroll` table records individual payment transactions made to employees. Each row represents a single disbursement event, including the employee who was paid, the date of payment, and the transaction amount. This table supports HR payroll reporting and financial audit use cases.
 
### Column Descriptions
 
| Column | Data Type | Constraints | Description |
|---|---|---|---|
| `transaction_id` | `INT` | `PRIMARY KEY`, `AUTO_INCREMENT` | Unique identifier for each payroll transaction. |
| `emp_id` | `INT` | `FOREIGN KEY → employees.id` | The ID of the employee receiving payment. |
| `payment_date` | `DATE` | — | The date the payment was issued (format: `YYYY-MM-DD`). |
| `amount` | `DECIMAL(10,2)` | — | The monetary amount of the payment. |
 
### Constraints Summary
 
- `transaction_id` is the **primary key** — each transaction is uniquely identified.
- `emp_id` is a **foreign key** referencing `employees(id)` — ensures the payment is linked to a real employee record.
- `payment_date` and `amount` are nullable — though in practice, both fields should always be populated for a valid payroll record.
### Sample Data
 
| transaction_id | emp_id | payment_date | amount |
|---|---|---|---|
| 1 | 1 | 2026-01-31 | 85000.00 |
| 2 | 2 | 2026-01-31 | 75000.00 |
| 3 | 3 | 2026-01-31 | 82000.00 |
| 4 | 4 | 2026-01-31 | 105000.00 |
| 5 | 5 | 2026-01-31 | 62000.00 |
| 6 | 6 | 2026-01-31 | 98000.00 |
| 7 | 7 | 2026-01-31 | 68000.00 |
| 8 | 8 | 2026-01-31 | 92000.00 |
| 9 | 9 | 2026-01-31 | 58000.00 |
| 10 | 10 | 2026-01-31 | 110000.00 |
 
### CREATE TABLE Statement
 
```sql
CREATE TABLE payroll (
    transaction_id INT PRIMARY KEY AUTO_INCREMENT,
    emp_id INT,
    payment_date DATE,
    amount DECIMAL(10, 2),
    FOREIGN KEY (emp_id) REFERENCES employees(id)
);
```
 
---
 
## Table 5 — employee_projects
 
### Purpose
 
The `employee_projects` table is a **junction table** that resolves the many-to-many relationship between `employees` and `projects`. Each row represents a unique assignment of one employee to one project, along with the date the assignment was created. The composite primary key `(employee_id, project_id)` ensures no employee can be assigned to the same project more than once.
 
### Column Descriptions
 
| Column | Data Type | Constraints | Description |
|---|---|---|---|
| `employee_id` | `INT` | `NOT NULL`, `FOREIGN KEY → employees.id`, part of `PRIMARY KEY` | References the assigned employee. |
| `project_id` | `INT` | `NOT NULL`, `FOREIGN KEY → projects.project_id`, part of `PRIMARY KEY` | References the assigned project. |
| `assigned_date` | `DATE` | `DEFAULT (CURRENT_DATE)` | The date the assignment was recorded. Defaults to today's date if not specified. |
 
### Constraints Summary
 
- **Composite Primary Key** `(employee_id, project_id)` — ensures each employee-project pair is unique; prevents duplicate assignments.
- `employee_id` is a **foreign key** referencing `employees(id)`.
- `project_id` is a **foreign key** referencing `projects(project_id)`.
- `assigned_date` uses `DEFAULT (CURRENT_DATE)` — automatically populated with the current date if not provided.
### Sample Data
 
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
 
### CREATE TABLE Statement
 
```sql
CREATE TABLE employee_projects (
    employee_id   INT NOT NULL,
    project_id    INT NOT NULL,
    assigned_date DATE DEFAULT (CURRENT_DATE),
    PRIMARY KEY (employee_id, project_id),
    FOREIGN KEY (employee_id) REFERENCES employees(id),
    FOREIGN KEY (project_id)  REFERENCES projects(project_id)
);
```
 
---
 
## SQL Operation Examples
 
This section provides examples of common SQL Data Definition Language (DDL) and Data Manipulation Language (DML) operations using the `cse250_hr` schema.
 
---
 
### CREATE TABLE Examples
 
The full database setup begins by creating the database and all five tables in the correct dependency order (parent tables before child tables):
 
```sql
-- Step 1: Create and select the database
CREATE DATABASE IF NOT EXISTS cse250_hr;
USE cse250_hr;
 
-- Step 2: Create parent tables first
CREATE TABLE departments (
    dept_id INT PRIMARY KEY AUTO_INCREMENT,
    dept_name VARCHAR(50) NOT NULL
);
 
CREATE TABLE projects (
    project_id INT PRIMARY KEY AUTO_INCREMENT,
    project_name VARCHAR(100) NOT NULL,
    budget DECIMAL(15, 2)
);
 
-- Step 3: Create tables with foreign keys
CREATE TABLE employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    full_name VARCHAR(100) NOT NULL,
    role VARCHAR(50),
    dept_id INT,
    salary DECIMAL(10, 2),
    FOREIGN KEY (dept_id) REFERENCES departments(dept_id)
);
 
CREATE TABLE payroll (
    transaction_id INT PRIMARY KEY AUTO_INCREMENT,
    emp_id INT,
    payment_date DATE,
    amount DECIMAL(10, 2),
    FOREIGN KEY (emp_id) REFERENCES employees(id)
);
 
CREATE TABLE employee_projects (
    employee_id   INT NOT NULL,
    project_id    INT NOT NULL,
    assigned_date DATE DEFAULT (CURRENT_DATE),
    PRIMARY KEY (employee_id, project_id),
    FOREIGN KEY (employee_id) REFERENCES employees(id),
    FOREIGN KEY (project_id)  REFERENCES projects(project_id)
);
```
 
> **Note:** Tables must be created in dependency order. `departments` and `projects` must exist before `employees`, and `employees` must exist before `payroll` and `employee_projects`.
 
---
 
### DROP TABLE Example
 
To remove a table from the database, use the `DROP TABLE` statement. Due to foreign key constraints, child tables must be dropped before their parent tables.
 
```sql
-- Drop in reverse dependency order
DROP TABLE IF EXISTS employee_projects;
DROP TABLE IF EXISTS payroll;
DROP TABLE IF EXISTS employees;
DROP TABLE IF EXISTS projects;
DROP TABLE IF EXISTS departments;
 
-- Or drop the entire database at once
DROP DATABASE IF EXISTS cse250_hr;
```
 
> **Warning:** `DROP TABLE` permanently removes the table and all its data. This operation cannot be undone.
 
---
 
### ALTER TABLE Example
 
The `ALTER TABLE` statement is used to modify the structure of an existing table without recreating it. Examples include adding a new column, modifying a column's data type, or adding a constraint.
 
```sql
-- Example 1: Add a hire_date column to the employees table
ALTER TABLE employees
ADD COLUMN hire_date DATE;
 
-- Example 2: Add an email column with a UNIQUE constraint
ALTER TABLE employees
ADD COLUMN email VARCHAR(100) UNIQUE;
 
-- Example 3: Modify the length of the role column
ALTER TABLE employees
MODIFY COLUMN role VARCHAR(100);
 
-- Example 4: Add an end_date column to employee_projects
ALTER TABLE employee_projects
ADD COLUMN end_date DATE;
```
 
> These are example operations for documentation purposes. The live schema uses only the columns defined in the original `CREATE TABLE` statements.
 
---
 
### UPDATE Example
 
The `UPDATE` statement modifies existing data in a table. It is always recommended to use a `WHERE` clause to target specific rows.
 
```sql
-- Example 1: Update the salary of a specific employee
UPDATE employees
SET salary = 90000.00
WHERE id = 1;
 
-- Example 2: Give all IT department employees a 10% salary raise
UPDATE employees
SET salary = salary * 1.10
WHERE dept_id = 1;
 
-- Example 3: Update a project's budget
UPDATE projects
SET budget = 600000.00
WHERE project_id = 1;
 
-- Example 4: Correct a payroll amount for a specific transaction
UPDATE payroll
SET amount = 87000.00
WHERE transaction_id = 1;
```
 
> **Important:** Always include a `WHERE` clause with `UPDATE`. Without it, all rows in the table will be modified.
 
---
 
## Summary
 
The `cse250_hr` database consists of five well-defined relational tables. Each table is designed to store a single, clearly scoped type of data, with foreign key constraints enforcing data integrity across the schema. The tables range from simple two-column lookup structures (`departments`) to complex junction tables with composite primary keys (`employee_projects`). Together, they form a cohesive and normalized relational schema suitable for modeling core HR operations.
 
For SQL query examples that retrieve and analyze data across these tables, see the [SQL Queries](sql-queries) page.
 
---
 
*Documentation maintained as part of the CSE250 course project — GitHub Wiki.*
 