# Table Documentation

## Table Summary
 
The following table provides a high-level overview of all four tables in the HR Management System database.
 
| Table Name | Primary Key | Foreign Keys | Row Count (Sample) | Purpose |
|---|---|---|---|---|
| `departments` | `id` | None | 5 | Stores organizational divisions |
| `employees` | `id` | `department_id → departments.id` | 10 | Stores employee records |
| `projects` | `id` | None | 3 | Stores project definitions and budgets |
| `employee_projects` | `(employee_id, project_id)` | `employee_id → employees.id`, `project_id → projects.id` | Variable | Junction table for employee–project assignments |
 
---
 
## 1. departments
 
### Purpose
 
The `departments` table stores the organizational divisions that exist within the company. It serves as the **root reference table** in the schema — all employees must belong to a department, making this a parent table with the highest level of referential authority.
 
In the sample dataset, five departments are defined: IT, HR, Finance, Engineering, and Marketing.
 
### Attribute Descriptions
 
| Column | Data Type | Constraints | Description |
|---|---|---|---|
| `id` | `INT` | `PRIMARY KEY`, `AUTO_INCREMENT`, `NOT NULL` | Unique numeric identifier for each department. Automatically incremented on insertion. |
| `name` | `VARCHAR(100)` | `NOT NULL`, `UNIQUE` | Human-readable name of the department. Must be unique across all departments. |
 
### CREATE TABLE Statement
 
```sql
CREATE TABLE departments (
    id   INT          NOT NULL AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL UNIQUE,
    PRIMARY KEY (id)
);
```
 
### Sample Data
 
```sql
INSERT INTO departments (name) VALUES
    ('IT'),
    ('HR'),
    ('Finance'),
    ('Engineering'),
    ('Marketing');
```
 
| id | name |
|---|---|
| 1 | IT |
| 2 | HR |
| 3 | Finance |
| 4 | Engineering |
| 5 | Marketing |
 
### Design Notes
 
- The `UNIQUE` constraint on `name` prevents duplicate department entries (e.g., two rows both named "IT").
- `AUTO_INCREMENT` removes the need for manual ID management during insertions.
- No foreign keys exist on this table — it is a standalone reference entity.
---
 
## 2. employees
 
### Purpose
 
The `employees` table is the **central entity** of the HR database. It stores essential information about each employee: their identity, their role within the organization, the department they belong to, and their salary. Every other meaningful query in the system either reads from or joins to this table.
 
### Attribute Descriptions
 
| Column | Data Type | Constraints | Description |
|---|---|---|---|
| `id` | `INT` | `PRIMARY KEY`, `AUTO_INCREMENT`, `NOT NULL` | Unique numeric identifier for each employee. |
| `full_name` | `VARCHAR(150)` | `NOT NULL` | The employee's full legal name. |
| `role` | `VARCHAR(100)` | `NOT NULL` | Job title or designation (e.g., Software Engineer, HR Manager). |
| `department_id` | `INT` | `NOT NULL`, `FOREIGN KEY` | References `departments.id`. Determines which department the employee belongs to. |
| `salary` | `DECIMAL(10, 2)` | `NOT NULL`, `CHECK (salary >= 0)` | Monthly or annual salary in INR. Stored as a decimal to support precise monetary values. |
 
### CREATE TABLE Statement
 
```sql
CREATE TABLE employees (
    id            INT            NOT NULL AUTO_INCREMENT,
    full_name     VARCHAR(150)   NOT NULL,
    role          VARCHAR(100)   NOT NULL,
    department_id INT            NOT NULL,
    salary        DECIMAL(10, 2) NOT NULL CHECK (salary >= 0),
    PRIMARY KEY (id),
    CONSTRAINT fk_employee_dept
        FOREIGN KEY (department_id)
        REFERENCES departments(id)
        ON DELETE RESTRICT
        ON UPDATE CASCADE
);
```
 
### Sample Data
 
```sql
INSERT INTO employees (full_name, role, department_id, salary) VALUES
    ('Aarav Sharma',   'Software Engineer',      1, 85000),
    ('Priya Mehta',    'HR Manager',             2, 75000),
    ('Rohan Gupta',    'Financial Analyst',      3, 82000),
    ('Sanya Malhotra', 'System Architect',       1, 105000),
    ('Vikram Singh',   'Recruitment Specialist', 2, 62000),
    ('Ananya Iyer',    'Data Scientist',         1, 98000),
    ('Kabir Verma',    'Accountant',             3, 68000),
    ('Ishani Kapoor',  'DevOps Engineer',        1, 92000),
    ('Arjun Reddy',    'Employee Relations',     2, 58000),
    ('Meera Joshi',    'Portfolio Manager',      3, 110000);
```
 
| id | full_name | role | department_id | salary |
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
 
### Design Notes
 
- `DECIMAL(10, 2)` is preferred over `FLOAT` for monetary values because it avoids floating-point precision errors.
- `ON DELETE RESTRICT` on the `department_id` FK ensures a department cannot be deleted while it still has employees — protecting data integrity.
- `ON UPDATE CASCADE` means if a department's `id` is ever changed, all referencing `department_id` values update automatically.
- The `CHECK (salary >= 0)` constraint prevents logically invalid negative salary values from being inserted.
---
 
## 3. projects
 
### Purpose
 
The `projects` table stores records of organizational initiatives or tasks that employees can be assigned to. Each project has a unique identifier, a descriptive name, and a budget allocation. This table is one half of the many-to-many relationship with `employees`, mediated through `employee_projects`.
 
### Attribute Descriptions
 
| Column | Data Type | Constraints | Description |
|---|---|---|---|
| `id` | `INT` | `PRIMARY KEY`, `AUTO_INCREMENT`, `NOT NULL` | Unique numeric identifier for each project. |
| `project_name` | `VARCHAR(200)` | `NOT NULL`, `UNIQUE` | Descriptive name of the project. Must be unique to avoid ambiguity. |
| `budget` | `DECIMAL(12, 2)` | `NOT NULL`, `CHECK (budget >= 0)` | Total allocated budget for the project in INR. |
 
### CREATE TABLE Statement
 
```sql
CREATE TABLE projects (
    id           INT            NOT NULL AUTO_INCREMENT,
    project_name VARCHAR(200)   NOT NULL UNIQUE,
    budget       DECIMAL(12, 2) NOT NULL CHECK (budget >= 0),
    PRIMARY KEY (id)
);
```
 
### Sample Data
 
```sql
INSERT INTO projects (project_name, budget) VALUES
    ('Cloud Migration',      500000),
    ('HR Portal Redesign',   150000),
    ('Financial Audit 2026',  75000);
```
 
| id | project_name | budget |
|---|---|---|
| 1 | Cloud Migration | 500000.00 |
| 2 | HR Portal Redesign | 150000.00 |
| 3 | Financial Audit 2026 | 75000.00 |
 
### Design Notes
 
- `DECIMAL(12, 2)` is used for `budget` to accommodate larger monetary values than the employee salary scale.
- The `UNIQUE` constraint on `project_name` prevents duplicate project entries.
- Projects are not directly tied to a specific department — employees from any department can be assigned to any project, enabling cross-departmental collaboration.
---
 
## 4. employee_projects
 
### Purpose
 
The `employee_projects` table is a **junction table** (also called an associative table or bridge table) that resolves the many-to-many relationship between `employees` and `projects`. It contains one row for each unique assignment of an employee to a project.
 
This table has **no independent attributes** beyond the two foreign keys. Its entire purpose is to record which employees are working on which projects.
 
### Attribute Descriptions
 
| Column | Data Type | Constraints | Description |
|---|---|---|---|
| `employee_id` | `INT` | `NOT NULL`, `FOREIGN KEY`, part of `PRIMARY KEY` | References `employees.id`. Identifies the assigned employee. |
| `project_id` | `INT` | `NOT NULL`, `FOREIGN KEY`, part of `PRIMARY KEY` | References `projects.id`. Identifies the project being assigned. |
 
The **composite primary key** `(employee_id, project_id)` ensures the same employee cannot be assigned to the same project more than once.
 
### CREATE TABLE Statement
 
```sql
CREATE TABLE employee_projects (
    employee_id INT NOT NULL,
    project_id  INT NOT NULL,
    PRIMARY KEY (employee_id, project_id),
    CONSTRAINT fk_ep_employee
        FOREIGN KEY (employee_id)
        REFERENCES employees(id)
        ON DELETE CASCADE,
    CONSTRAINT fk_ep_project
        FOREIGN KEY (project_id)
        REFERENCES projects(id)
        ON DELETE CASCADE
);
```
 
### Sample Data
 
```sql
INSERT INTO employee_projects (employee_id, project_id) VALUES
    (1, 1),
    (1, 2),
    (4, 1),
    (6, 3),
    (8, 1),
    (2, 2),
    (3, 3);
```
 
| employee_id | project_id |
|---|---|
| 1 | 1 |
| 1 | 2 |
| 4 | 1 |
| 6 | 3 |
| 8 | 1 |
| 2 | 2 |
| 3 | 3 |
 
### Design Notes
 
- `ON DELETE CASCADE` on both foreign keys means: if an employee is deleted, all their project assignments are automatically removed. Similarly, if a project is deleted, all assignments to that project are removed. This prevents orphaned rows.
- The composite PK acts as a natural deduplication mechanism.
- If additional metadata about an assignment were needed (e.g., assignment date, hours allocated, role within project), new columns could be added to this junction table to extend it beyond a pure bridge table.
---
 
## Additional SQL Operations
 
### DROP TABLE Statements
 
When tearing down or resetting the database schema, tables must be dropped in **reverse order of dependency** to avoid foreign key constraint violations.
 
```sql
-- Drop in dependency order (child tables first)
DROP TABLE IF EXISTS employee_projects;
DROP TABLE IF EXISTS employees;
DROP TABLE IF EXISTS projects;
DROP TABLE IF EXISTS departments;
```
 
> Alternatively, disable foreign key checks temporarily during a full reset:
> ```sql
> SET FOREIGN_KEY_CHECKS = 0;
> DROP TABLE IF EXISTS employee_projects, employees, projects, departments;
> SET FOREIGN_KEY_CHECKS = 1;
> ```
 
---
 
### ALTER TABLE Examples
 
#### Add a new column to `employees`
 
```sql
-- Add an email column to the employees table
ALTER TABLE employees
ADD COLUMN email VARCHAR(255) UNIQUE AFTER full_name;
```
 
#### Add a NOT NULL constraint (requires existing NULLs to be resolved first)
 
```sql
-- Step 1: Fill any NULL values
UPDATE employees SET email = CONCAT(id, '@company.internal') WHERE email IS NULL;
 
-- Step 2: Apply NOT NULL constraint
ALTER TABLE employees
MODIFY COLUMN email VARCHAR(255) NOT NULL UNIQUE;
```
 
#### Add a new column to `projects` for project status
 
```sql
ALTER TABLE projects
ADD COLUMN status ENUM('active', 'completed', 'on_hold') NOT NULL DEFAULT 'active';
```
 
#### Rename a column
 
```sql
-- Rename 'full_name' to 'employee_name' in employees
ALTER TABLE employees
RENAME COLUMN full_name TO employee_name;
```
 
---
 
### UPDATE Examples
 
#### Update an employee's salary
 
```sql
-- Give Aarav Sharma a 10% salary raise
UPDATE employees
SET salary = salary * 1.10
WHERE id = 1;
```
 
#### Transfer an employee to a different department
 
```sql
-- Move Vikram Singh (id=5) from HR to Marketing (dept id=5)
UPDATE employees
SET department_id = 5
WHERE id = 5;
```
 
#### Update a project's budget
 
```sql
-- Increase the Cloud Migration budget due to scope expansion
UPDATE projects
SET budget = 650000.00
WHERE project_name = 'Cloud Migration';
```
 
#### Update all salaries in a specific department
 
```sql
-- Give all Finance department employees a 5% raise
UPDATE employees
SET salary = salary * 1.05
WHERE department_id = (
    SELECT id FROM departments WHERE name = 'Finance'
);
```
 
---
 
> **Previous:** [Entity Relationships](entity-relationships) | **Next:** [SQL Queries →](sql-queries)
 