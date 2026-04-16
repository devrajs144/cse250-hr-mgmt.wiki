# Database Architecture
 
## Schema Design Principles
 
The `cse250_hr` database was designed with clarity, normalization, and instructional value as core priorities. The following principles guided the schema construction:
 
### 1. Normalization (1NF → 3NF)
 
The schema adheres to the principles of relational normalization:
 
- **First Normal Form (1NF):** Every column holds atomic (indivisible) values. There are no repeating groups or arrays in any table.
- **Second Normal Form (2NF):** All non-key attributes in each table are fully functionally dependent on the entire primary key. This is especially relevant in the `employee_projects` table, where `assigned_date` depends on the full composite key `(employee_id, project_id)`.
- **Third Normal Form (3NF):** No transitive dependencies exist. For example, salary data is stored in `employees` rather than duplicated in `payroll`; `payroll.amount` represents an independent transaction amount.
### 2. Separation of Concerns
 
Each table represents exactly one real-world concept:
 
| Table | Represents |
|---|---|
| `departments` | Organizational divisions |
| `employees` | Individual staff members |
| `projects` | Company initiatives or tasks |
| `payroll` | Financial payment transactions |
| `employee_projects` | Assignment of employees to projects |
 
This clean separation prevents data redundancy and makes the schema easier to query, extend, and maintain.
 
### 3. Use of AUTO_INCREMENT Primary Keys
 
All standalone tables use `INT PRIMARY KEY AUTO_INCREMENT`, which ensures:
 
- Unique row identification without manual key management
- Compatibility with foreign key references from related tables
- Consistent and predictable row ordering
### 4. Composite Primary Keys for Junction Tables
 
The `employee_projects` table uses a **composite primary key** `(employee_id, project_id)`. This design:
 
- Prevents duplicate assignment records (an employee cannot be assigned to the same project twice)
- Naturally enforces uniqueness at the relationship level
- Avoids the need for a surrogate key in a junction table
### 5. Appropriate Data Types
 
| Column Type | Usage in Schema |
|---|---|
| `INT` | IDs and foreign keys |
| `VARCHAR(n)` | Names, roles, and labels |
| `DECIMAL(10,2)` | Salary and payroll amounts |
| `DECIMAL(15,2)` | Project budgets (larger scale) |
| `DATE` | Payment dates and assignment dates |
 
---
 
## Why These Tables Were Selected
 
The five tables in `cse250_hr` were selected to represent the minimum viable data model for a functional HR system while covering the key relational concepts required for the course:
 
### `departments`
Departments are the top-level organizational unit. Every employee must belong to a department. This table serves as the parent in a one-to-many relationship with `employees`, making it a natural anchor for referential integrity demonstration.
 
### `employees`
The central entity of the system. Employees have names, roles, salaries, and department assignments. The `employees` table participates in relationships with `departments` (via `dept_id`), `payroll` (via `id`), and `employee_projects` (via `id`), making it the hub of the schema.
 
### `projects`
Projects represent company initiatives that employees can contribute to. Including `projects` allows the schema to demonstrate a **many-to-many** relationship — a critical concept in relational modeling that requires a junction table to resolve properly.
 
### `payroll`
The `payroll` table models financial transactions as a separate concern from employee salary. While `employees.salary` stores the standard compensation amount, `payroll` records actual disbursement events with specific dates and amounts. This separation reflects real-world payroll systems where multiple transactions may occur per employee over time.
 
### `employee_projects`
This is the junction table that resolves the many-to-many relationship between `employees` and `projects`. It stores the `employee_id`, `project_id`, and `assigned_date` for each assignment. Its composite primary key prevents duplicate entries.
 
---
 
## Relationship to Real HR Management Systems
 
While this system is simplified for academic purposes, its structure mirrors the data models found in enterprise-grade HR software. The following table compares the academic model against real-world equivalents:
 
| `cse250_hr` Component | Real HR System Equivalent |
|---|---|
| `departments` table | Organizational unit / cost center master |
| `employees` table | Employee master record (HCM core) |
| `employees.salary` | Base compensation record |
| `payroll` table | Payroll run / pay slip transaction log |
| `projects` table | Project/program registry |
| `employee_projects` | Resource allocation or staffing assignment module |
 
Real HR systems such as SAP SuccessFactors, Workday, or Oracle HCM contain hundreds of tables and modules. The `cse250_hr` schema captures the relational essence of these systems — departments, employees, compensation, and project assignments — in a form suitable for learning and demonstration.
 
---
 
## Referential Integrity and Foreign Keys
 
Referential integrity is one of the most important properties of a well-designed relational database. It ensures that relationships between tables remain consistent — no record in a child table can reference a non-existent record in a parent table.
 
The `cse250_hr` schema enforces referential integrity through the following foreign key constraints:
 
### Foreign Key Relationships
 
| Child Table | Foreign Key Column | Parent Table | Referenced Column |
|---|---|---|---|
| `employees` | `dept_id` | `departments` | `dept_id` |
| `payroll` | `emp_id` | `employees` | `id` |
| `employee_projects` | `employee_id` | `employees` | `id` |
| `employee_projects` | `project_id` | `projects` | `project_id` |
 
### What These Constraints Enforce
 
- **`employees.dept_id → departments.dept_id`:** An employee cannot be assigned to a department that does not exist. If a department is deleted, MySQL will reject the operation if any employees are still assigned to it (unless `ON DELETE CASCADE` is specified).
- **`payroll.emp_id → employees.id`:** A payroll record cannot be created for an employee who does not exist in the `employees` table.
- **`employee_projects.employee_id → employees.id`:** Only existing employees can be assigned to projects.
- **`employee_projects.project_id → projects.project_id`:** Only existing projects can receive employee assignments.
These constraints prevent **orphan records** — rows in child tables that reference deleted or non-existent parent rows — maintaining the logical consistency of the entire database.
 
---
 
## Derived and Computed Values
 
The `cse250_hr` schema does not store computed values as columns. Instead, derived metrics are calculated at query time using SQL aggregate functions and JOIN operations. This approach keeps the schema lean and avoids data redundancy.
 
### Example 1 — Employee Count Per Department
 
```sql
SELECT d.dept_name, COUNT(e.id) AS employee_count
FROM departments d
LEFT JOIN employees e ON d.dept_id = e.dept_id
GROUP BY d.dept_name;
```
 
**Expected Output:**
 
| dept_name | employee_count |
|---|---|
| IT | 4 |
| HR | 3 |
| Finance | 3 |
| Engineering | 0 |
| Marketing | 0 |
 
### Example 2 — Total Payroll Per Department
 
```sql
SELECT d.dept_name, SUM(p.amount) AS total_payroll
FROM departments d
JOIN employees e ON d.dept_id = e.dept_id
JOIN payroll p ON e.id = p.emp_id
GROUP BY d.dept_name;
```
 
### Example 3 — Number of Employees Per Project
 
```sql
SELECT pr.project_name, COUNT(ep.employee_id) AS assigned_employees
FROM projects pr
JOIN employee_projects ep ON pr.project_id = ep.project_id
GROUP BY pr.project_name;
```
 
These derived queries demonstrate how useful business metrics — headcount by department, payroll cost breakdowns, project staffing levels — can be generated from the normalized schema without ever storing redundant computed columns.
 
---
 
## Schema Diagram
 
The following Mermaid diagram illustrates the five-table schema of the `cse250_hr` database, showing all columns and their relationships:
 
```mermaid
erDiagram
    departments {
        INT dept_id PK
        VARCHAR dept_name
    }
 
    employees {
        INT id PK
        VARCHAR full_name
        VARCHAR role
        INT dept_id FK
        DECIMAL salary
    }
 
    projects {
        INT project_id PK
        VARCHAR project_name
        DECIMAL budget
    }
 
    payroll {
        INT transaction_id PK
        INT emp_id FK
        DATE payment_date
        DECIMAL amount
    }
 
    employee_projects {
        INT employee_id FK
        INT project_id FK
        DATE assigned_date
    }
 
    departments ||--o{ employees : "has"
    employees ||--o{ payroll : "receives"
    employees }o--o{ projects : "assigned via employee_projects"
    employee_projects }o--|| employees : "employee_id"
    employee_projects }o--|| projects : "project_id"
```
 
### Diagram Notes
 
- `departments` → `employees`: One department can have many employees (one-to-many).
- `employees` → `payroll`: One employee can have many payroll transactions (one-to-many).
- `employees` ↔ `projects`: Many employees can be assigned to many projects, resolved through `employee_projects` (many-to-many).
- The `employee_projects` table holds the composite key `(employee_id, project_id)` and the `assigned_date` attribute.
---
 
## Summary
 
The `cse250_hr` database architecture is built around five normalized relational tables connected through well-defined foreign key relationships. The schema prioritizes simplicity, correctness, and instructional clarity — demonstrating normalization, referential integrity, junction table design, and SQL-based derivation of business metrics. While simplified compared to enterprise HR systems, it accurately reflects the structural patterns used in production database design.
 
For a detailed breakdown of each table's columns and constraints, see the [Table Documentation](table-documentation) page.
 
---
 
*Documentation maintained as part of the CSE250 course project — GitHub Wiki.*
 