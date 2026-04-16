# Database Architecture
  
## Schema Design Principles
 
The database schema for this HR Management System was designed following established relational database design principles. The goal was to create a schema that is both conceptually clear and technically correct, making it suitable for an academic demonstration of relational modelling.
 
The following design principles guided the schema construction:
 

### 1. Single Responsibility per Table
 
Each table is designed to represent exactly **one conceptual entity** or **one relationship**. This prevents data anomalies during insertions, updates, and deletions.
 
### 2. Surrogate Primary Keys
 
Every entity table uses a simple integer surrogate primary key (`id`) rather than natural keys such as names or email addresses. This approach avoids issues with key updates and non-unique natural identifiers.
 
### 3. Explicit Foreign Key Declarations
 
All cross-table references are enforced through explicit `FOREIGN KEY` constraints rather than relying on application-level logic. This ensures referential integrity at the database engine level.
 
### 4. Minimal Redundancy
 
No data is stored in more than one location. For example, the department name appears only in the `departments` table. Any query requiring an employee's department name must join the two tables — a deliberate design choice that enforces normalized structure.
 
---
 
## Table Selection Rationale
 
The four tables in this schema were selected to model the minimum viable relational structure for an HR system while demonstrating the full range of relationship types.
 
| Table | Rationale |
|---|---|
| `departments` | Represents organizational divisions. Every employee must belong to a department, making this the foundational reference table. |
| `employees` | The central entity of the HR system. Contains personal, role, and compensation data for each staff member. References `departments`. |
| `projects` | Represents organizational initiatives. Projects exist independently of departments, allowing cross-departmental participation. |
| `employee_projects` | A junction table that resolves the many-to-many relationship between employees and projects. Without this table, the relationship could not be correctly represented in a relational schema. |
 
This set of four tables covers three distinct relationship types — one-to-many (departments → employees), many-to-many (employees ↔ projects), and the implicit one-to-one conceptual relationship within each entity — making it a well-rounded demonstration schema.
 
---
 
## Schema Diagram
 
The following Mermaid diagram illustrates the full database schema, including all tables, their attributes, data types, and the relationships between them.
 
```mermaid
erDiagram
    DEPARTMENTS {
        int id PK
        varchar name
    }
 
    EMPLOYEES {
        int id PK
        varchar full_name
        varchar role
        int department_id FK
        decimal salary
    }
 
    PROJECTS {
        int id PK
        varchar project_name
        decimal budget
    }
 
    EMPLOYEE_PROJECTS {
        int employee_id FK
        int project_id FK
    }
 
    DEPARTMENTS ||--o{ EMPLOYEES : "has"
    EMPLOYEES }o--o{ PROJECTS : "assigned to"
    EMPLOYEES ||--o{ EMPLOYEE_PROJECTS : "participates"
    PROJECTS ||--o{ EMPLOYEE_PROJECTS : "includes"
```
 
> **Note:** GitHub renders Mermaid diagrams natively in Markdown files when placed inside ` ```mermaid ` fenced code blocks.
 
### Diagram Explanation
 
- **DEPARTMENTS → EMPLOYEES:** A one-to-many relationship. One department can have many employees, but each employee belongs to exactly one department. This is enforced by the `department_id` foreign key in the `employees` table.
- **EMPLOYEES ↔ PROJECTS (via EMPLOYEE_PROJECTS):** A many-to-many relationship. An employee can be assigned to multiple projects, and a project can include multiple employees. The `employee_projects` table stores each unique employee–project pairing.
- **EMPLOYEE_PROJECTS:** Contains exactly two foreign key columns — `employee_id` and `project_id`. Together, these form a composite primary key that guarantees uniqueness of each assignment record.
---
 
## Referential Integrity and Foreign Key Constraints
 
**Referential integrity** is the property of a relational database that guarantees every foreign key value corresponds to an existing primary key in the referenced table. In this schema, referential integrity is enforced in two places:
 
### employees.department_id → departments.id
 
```sql
ALTER TABLE employees
ADD CONSTRAINT fk_employee_department
FOREIGN KEY (department_id) REFERENCES departments(id)
ON DELETE RESTRICT
ON UPDATE CASCADE;
```
 
- **Effect:** An employee cannot be assigned to a department that does not exist in the `departments` table.
- **ON DELETE RESTRICT:** If a department is deleted, the operation will fail if any employees still reference that department. This prevents orphaned employee records.
- **ON UPDATE CASCADE:** If a department's primary key is updated (rare in practice), all referencing `department_id` values in `employees` are automatically updated to match.
### employee_projects (employee_id, project_id) → employees.id, projects.id
 
```sql
ALTER TABLE employee_projects
ADD CONSTRAINT fk_ep_employee
FOREIGN KEY (employee_id) REFERENCES employees(id)
ON DELETE CASCADE;
 
ALTER TABLE employee_projects
ADD CONSTRAINT fk_ep_project
FOREIGN KEY (project_id) REFERENCES projects(id)
ON DELETE CASCADE;
```
 
- **Effect:** No assignment record can reference a non-existent employee or project.
- **ON DELETE CASCADE:** If an employee or project is deleted, all related assignment records in `employee_projects` are automatically removed. This keeps the junction table clean and consistent.
### Why Referential Integrity Matters
 
Without foreign key constraints, it would be possible to:
- Add an employee with a `department_id` of 99 even though department 99 does not exist.
- Delete a project while leaving behind orphaned assignment records in `employee_projects`.
- Produce incorrect query results, such as NULL-joined rows in reports.
Enforcing referential integrity at the database level — rather than relying solely on application code — is a fundamental best practice in relational database design.
 
---
 
## Relationship to Real HR Systems
 
While this schema is intentionally simplified for academic purposes, it mirrors the **conceptual core** found in enterprise HR management platforms such as SAP SuccessFactors, Workday, or Oracle HCM.
 
| This Schema | Real Enterprise HR System Equivalent |
|---|---|
| `departments` table | Organizational unit / cost centre hierarchy |
| `employees` table | Employee master record (with hundreds of additional attributes) |
| `projects` table | Project or work order tracking module |
| `employee_projects` | Resource assignment / staffing module |
| `salary` column in employees | Compensation management sub-module |
 
Real HR systems extend these core entities significantly. For example, the `employees` table in a production system might include: date of birth, national ID, emergency contacts, employment type, work location, reporting manager (self-referential foreign key), benefits enrollment, performance ratings, and much more.
 
The academic schema isolates the **structural core** — entities, relationships, and constraints — and excludes operational complexity that would obscure the relational design concepts being demonstrated.
 
---
 
## Derived and Computed Values
 
The database does not store computed values directly. Instead, **aggregate values** are derived at query time using SQL functions. This is a deliberate design choice that ensures data consistency — computed values are always calculated from the current state of the base tables rather than being stored separately and potentially becoming stale.
 
### Example 1: Employee Count per Department
 
```sql
SELECT
    d.name AS department,
    COUNT(e.id) AS headcount
FROM departments d
LEFT JOIN employees e ON e.department_id = d.id
GROUP BY d.id, d.name
ORDER BY headcount DESC;
```
 
**Expected Output:**
 
| department | headcount |
|---|---|
| IT | 4 |
| HR | 3 |
| Finance | 3 |
| Engineering | 0 |
| Marketing | 0 |
 
This is the query that powers the **Headcount** column shown in the Departments view of the web interface.
 
---
 
### Example 2: Total Payroll per Department
 
```sql
SELECT
    d.name AS department,
    COALESCE(SUM(e.salary), 0) AS total_payroll
FROM departments d
LEFT JOIN employees e ON e.department_id = d.id
GROUP BY d.id, d.name
ORDER BY total_payroll DESC;
```
 
**Expected Output:**
 
| department | total_payroll |
|---|---|
| IT | 380000 |
| Finance | 260000 |
| HR | 195000 |
| Engineering | 0 |
| Marketing | 0 |
 
> `COALESCE` is used here to replace NULL with 0 for departments that have no employees.
 
---
 
### Example 3: Project Participation Count
 
```sql
SELECT
    p.project_name,
    COUNT(ep.employee_id) AS assigned_employees
FROM projects p
LEFT JOIN employee_projects ep ON ep.project_id = p.id
GROUP BY p.id, p.project_name;
```
 
This query computes how many employees are assigned to each project — a useful metric for project staffing analysis.
 
---
 
## Data Flow Overview
 
The diagram below illustrates how data flows from the base tables through SQL queries to the web interface output.
 
```mermaid
flowchart LR
    A[(departments)] -->|JOIN| C[SQL Query Engine]
    B[(employees)] -->|JOIN| C
    D[(projects)] -->|JOIN| C
    E[(employee_projects)] -->|JOIN| C
    C -->|Result Sets| F[Web Interface]
    F --> G[Departments View]
    F --> H[Employees View]
    F --> I[Projects View]
    F --> J[Payroll View]
```
 
- Raw data lives in the four relational tables.
- SQL queries join, filter, and aggregate this data to produce meaningful result sets.
- The web interface renders these result sets as formatted tables in the browser.
---
 
> **Previous:** [System Overview](system-overview) | **Next:** [Entity Relationships →](entity-relationships)