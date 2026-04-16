# Entity Relationships
 
## Introduction to Relationships in Relational Databases
 
A **relationship** in a relational database describes how two or more tables are logically connected through shared key values. Relationships are implemented using **primary keys** (unique identifiers within a table) and **foreign keys** (columns that reference primary keys in another table).
 
Defining relationships correctly is critical because it:
 
- Prevents data duplication across tables
- Enforces data integrity through referential constraints
- Enables meaningful JOIN queries to combine data from multiple tables
- Accurately reflects real-world organizational associations
In the `cse250_hr` database, there are five tables connected through four foreign key relationships, covering two distinct relationship types: **one-to-many** and **many-to-many**.
 
---
 
## Relationship Types Explained
 
### One-to-One
 
A **one-to-one** relationship exists when a single record in Table A is associated with exactly one record in Table B, and vice versa. This type is used when a large table is split to separate concerns — for example, storing sensitive employee data in a separate table linked by employee ID.
 
> **In `cse250_hr`:** There are no strict one-to-one relationships in this schema. One-to-one design patterns are documented here for completeness and academic reference.
 
**Example pattern:**
```
employees(id) ←——→ employee_profile(emp_id)
    [one]                  [one]
```
 
---
 
### One-to-Many
 
A **one-to-many** relationship exists when a single record in Table A can be associated with **multiple records** in Table B, but each record in Table B references only one record in Table A.
 
This is the most common relationship type in relational databases and is implemented by placing a **foreign key** in the "many" side table that references the primary key of the "one" side table.
 
**General Pattern:**
```
Parent Table (one) ←————→ Child Table (many)
  primary key                 foreign key
```
 
**In `cse250_hr`, two one-to-many relationships exist:**
 
| Relationship | Description |
|---|---|
| `departments` → `employees` | One department can have many employees |
| `employees` → `payroll` | One employee can have many payroll transactions |
 
---
 
### Many-to-Many
 
A **many-to-many** relationship exists when multiple records in Table A can be associated with multiple records in Table B, and vice versa.
 
Relational databases **cannot directly represent** many-to-many relationships between two tables. Instead, this relationship is resolved by introducing a **junction table** (also called a bridge table or associative entity) that contains foreign keys referencing both parent tables.
 
**General Pattern:**
```
Table A ←————→ Junction Table ←————→ Table B
 (many)     FK_A     FK_B             (many)
```
 
**In `cse250_hr`, one many-to-many relationship exists:**
 
| Relationship | Junction Table |
|---|---|
| `employees` ↔ `projects` | `employee_projects` |
 
An employee can be assigned to multiple projects. A project can have multiple employees assigned to it. The `employee_projects` table records each unique `(employee_id, project_id)` pair along with the `assigned_date`.
 
---
 
## Cardinality and Why It Matters
 
**Cardinality** defines the numerical nature of a relationship — specifically, how many records on one side of a relationship can correspond to how many records on the other side.
 
### Cardinality Notations
 
The following notation is commonly used in ER diagrams:
 
| Symbol | Meaning |
|---|---|
| `||` | Exactly one |
| `|o` | Zero or one |
| `o{` | Zero or many |
| `|{` | One or many |
 
### Why Cardinality Matters in Database Design
 
1. **Prevents incorrect schema design:** Misidentifying a one-to-many as one-to-one can cause data loss or integrity violations.
2. **Drives foreign key placement:** The foreign key always goes on the "many" side of a one-to-many relationship.
3. **Determines when junction tables are needed:** Any many-to-many cardinality requires a junction table to be properly modeled.
4. **Supports accurate query writing:** Understanding cardinality helps write correct JOINs and GROUP BY aggregations.
5. **Models real-world rules:** Cardinality encodes business rules (e.g., "each employee belongs to exactly one department") directly into the database structure.
---
 
## Relationships in the cse250_hr Database
 
The following section describes each relationship in the `cse250_hr` database in detail.
 
---
 
### Relationship 1 — departments → employees (One-to-Many)
 
| Property | Value |
|---|---|
| **Type** | One-to-Many |
| **Parent Table** | `departments` |
| **Child Table** | `employees` |
| **Foreign Key** | `employees.dept_id` |
| **References** | `departments.dept_id` |
| **Cardinality** | One department → Many employees |
 
**Description:**  
Each employee is assigned to exactly one department. A department can contain multiple employees. The `dept_id` column in `employees` stores the foreign key that links each employee to their respective department record.
 
**Business Rule:**  
> "Every employee must belong to one and only one department. A department may have zero or more employees."
 
---
 
### Relationship 2 — employees → payroll (One-to-Many)
 
| Property | Value |
|---|---|
| **Type** | One-to-Many |
| **Parent Table** | `employees` |
| **Child Table** | `payroll` |
| **Foreign Key** | `payroll.emp_id` |
| **References** | `employees.id` |
| **Cardinality** | One employee → Many payroll transactions |
 
**Description:**  
Each payroll record belongs to exactly one employee. An employee can accumulate multiple payroll transaction records over time (e.g., monthly payments). The `emp_id` foreign key in the `payroll` table links each transaction back to the corresponding employee.
 
**Business Rule:**  
> "Each payroll transaction is issued to exactly one employee. An employee may have multiple payroll records across different payment dates."
 
---
 
### Relationship 3 — employees ↔ projects (Many-to-Many via employee_projects)
 
| Property | Value |
|---|---|
| **Type** | Many-to-Many |
| **Table A** | `employees` |
| **Table B** | `projects` |
| **Junction Table** | `employee_projects` |
| **FK in Junction (A side)** | `employee_projects.employee_id → employees.id` |
| **FK in Junction (B side)** | `employee_projects.project_id → projects.project_id` |
| **Composite PK** | `(employee_id, project_id)` |
 
**Description:**  
An employee can be assigned to multiple projects, and a project can have multiple employees working on it. The `employee_projects` table resolves this by storing one row per unique employee–project pairing. The `assigned_date` column records when the assignment was created.
 
**Business Rule:**  
> "An employee can be assigned to one or more projects. A project can involve one or more employees. Each employee–project combination must be unique."
 
---
 
## ER Diagram
 
The following Mermaid ER diagram represents all five tables in the `cse250_hr` database along with their columns, data types, and relationships:
 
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
 
    departments ||--o{ employees : "employs"
    employees ||--o{ payroll : "receives payment"
    employees ||--o{ employee_projects : "is assigned in"
    projects ||--o{ employee_projects : "is assigned in"
```
 
---
 
## ER Diagram Explanation
 
### departments ||--o{ employees : "employs"
- One department can have **zero or more** employees.
- Each employee belongs to **exactly one** department.
- The `||` (exactly one) is on the `employees` side — every employee must have a department.
- The `o{` (zero or more) is on the `departments` side — a department may exist with no employees currently.
### employees ||--o{ payroll : "receives payment"
- One employee can have **zero or more** payroll records.
- Each payroll transaction belongs to **exactly one** employee.
- This models a recurring payment history over time.
### employees ||--o{ employee_projects : "is assigned in"
- One employee can appear in **zero or more** rows of `employee_projects`.
- Each `employee_projects` row references **exactly one** employee.
### projects ||--o{ employee_projects : "is assigned in"
- One project can appear in **zero or more** rows of `employee_projects`.
- Each `employee_projects` row references **exactly one** project.
Together, the last two relationships above model the **many-to-many** connection between `employees` and `projects` through the `employee_projects` junction table.
 
---
 
## Schema Relationship Map
 
The following diagram shows how the five tables connect in terms of data flow and foreign key direction:
 
```mermaid
flowchart TD
    A[departments<br/>dept_id PK] -->|dept_id FK| B[employees<br/>id PK]
    B -->|emp_id FK| C[payroll<br/>transaction_id PK]
    B -->|employee_id FK| D[employee_projects<br/>PK: employee_id + project_id]
    E[projects<br/>project_id PK] -->|project_id FK| D
 
    style A fill:#4A90D9,color:#fff
    style B fill:#27AE60,color:#fff
    style C fill:#E67E22,color:#fff
    style D fill:#8E44AD,color:#fff
    style E fill:#2C3E50,color:#fff
```
 
### Map Key
 
| Color | Table | Role |
|---|---|---|
| Blue | `departments` | Top-level parent |
| Green | `employees` | Central hub entity |
| Orange | `payroll` | Child of employees |
| Purple | `employee_projects` | Junction table |
| Dark | `projects` | Second parent of junction |
 
---
 
## Summary
 
The `cse250_hr` database uses two primary relationship types to connect its five tables:
 
1. **One-to-Many** — `departments` → `employees` and `employees` → `payroll`
2. **Many-to-Many** — `employees` ↔ `projects`, resolved through the `employee_projects` junction table
These relationships are enforced through four foreign key constraints, ensuring referential integrity across the entire schema. The use of a composite primary key in `employee_projects` prevents duplicate assignments and directly models a real-world HR constraint: each employee can be assigned to each project at most once.
 
For detailed column-level documentation of each table, see the [Table Documentation](table-documentation) page.
 
---
 
*Documentation maintained as part of the CSE250 course project — GitHub Wiki.*
 