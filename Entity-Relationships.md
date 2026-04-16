# Entity Relationships
  
## Introduction to Entity Relationships
 
An **Entity-Relationship (ER) model** is a conceptual representation of the data and its relationships within a system. It forms the blueprint for a relational database schema, defining what data is stored (entities and their attributes) and how different pieces of data connect to each other (relationships).
 
In the context of this HR Management System, the ER model identifies four core entities — **Departments**, **Employees**, **Projects**, and **Employee–Project Assignments** — and specifies how they interact. Understanding these relationships is fundamental to:
 
- Writing correct `JOIN` queries across multiple tables
- Enforcing integrity constraints that reflect real-world business rules
- Designing the schema to avoid data duplication and update anomalies
A well-designed ER model maps directly to a relational schema where each entity becomes a table, each attribute becomes a column, and each relationship is implemented through primary and foreign keys.
 
---
 
## Entities in the System
 
The following four entities form the conceptual core of the HR database:
 
| Entity | Description | Primary Key |
|---|---|---|
| **Department** | Represents an organizational division within the company | `id` |
| **Employee** | Represents an individual working within a department | `id` |
| **Project** | Represents an organizational initiative with a defined budget | `id` |
| **Employee_Project** | Represents the assignment of an employee to a project (junction entity) | Composite (`employee_id`, `project_id`) |
 
### Attributes per Entity
 
**Department**
- `id` — Unique identifier (Primary Key)
- `name` — Department name (e.g., IT, HR, Finance)
**Employee**
- `id` — Unique identifier (Primary Key)
- `full_name` — Employee's full name
- `role` — Job title or designation
- `department_id` — Foreign key referencing `departments.id`
- `salary` — Monthly or annual compensation amount
**Project**
- `id` — Unique identifier (Primary Key)
- `project_name` — Descriptive name of the project
- `budget` — Allocated budget in INR (₹)
**Employee_Project** (Junction Entity)
- `employee_id` — Foreign key referencing `employees.id`
- `project_id` — Foreign key referencing `projects.id`
---
 
## Relationship Types
 
### One-to-One Relationships
 
A **one-to-one (1:1)** relationship exists when each record in Table A is associated with at most one record in Table B, and vice versa.
 
In this schema, a strict one-to-one relationship is not explicitly modelled as a separate design pattern. However, a conceptual one-to-one analogy exists:
 
- Each employee record has exactly one salary record embedded within it (the `salary` column). In more complex systems, compensation data would be separated into its own table, creating an explicit 1:1 relationship between employees and their salary profiles.
**When one-to-one relationships are used in practice:**
- Storing sensitive data (e.g., social security numbers, bank account details) in a separate secured table while keeping general employee data in a primary table.
- Optional data extensions — data that not every entity record will have.
---
 
### One-to-Many Relationships
 
A **one-to-many (1:N)** relationship exists when one record in Table A can be associated with multiple records in Table B, but each record in Table B is associated with at most one record in Table A.
 
**In this schema:**
 
> **One Department → Many Employees**
 
A single department (e.g., IT) can employ many individuals. However, each employee belongs to exactly one department at a time.
 
**Implementation:**
 
The `department_id` column in the `employees` table is a foreign key that points back to the `departments` table. This is the canonical way to implement a one-to-many relationship in a relational database — the foreign key always lives on the "many" side of the relationship.
 
```sql
-- The employees table holds the FK on the "many" side
employees.department_id → departments.id
```
 
**Real-World Implication:**
 
If a company reorganizes and merges two departments, only the `departments` table needs updating. All employees automatically reflect the change once their `department_id` foreign key is updated — no duplication of department data occurs.
 
---
 
### Many-to-Many Relationships
 
A **many-to-many (M:N)** relationship exists when one record in Table A can be associated with multiple records in Table B, AND each record in Table B can also be associated with multiple records in Table A.
 
**In this schema:**
 
> **Many Employees ↔ Many Projects**
 
A single employee (e.g., Aarav Sharma) may be assigned to multiple projects simultaneously. At the same time, a single project (e.g., Cloud Migration) may involve multiple employees from different departments.
 
**Why a Direct Foreign Key Cannot Model This:**
 
If we placed a `project_id` column directly in the `employees` table, each employee could only be assigned to a single project. Conversely, if we placed an `employee_id` directly in the `projects` table, each project could only have one employee. Neither approach handles the true many-to-many nature of the relationship.
 
**Implementation — Junction Table:**
 
The `employee_projects` table resolves this by storing one row per unique employee–project pairing:
 
```sql
CREATE TABLE employee_projects (
    employee_id INT NOT NULL,
    project_id  INT NOT NULL,
    PRIMARY KEY (employee_id, project_id),
    FOREIGN KEY (employee_id) REFERENCES employees(id) ON DELETE CASCADE,
    FOREIGN KEY (project_id)  REFERENCES projects(id)  ON DELETE CASCADE
);
```
 
Each row in this table represents exactly one assignment. The composite primary key `(employee_id, project_id)` guarantees that the same employee cannot be assigned to the same project more than once.
 
**Sample Data:**
 
| employee_id | project_id |
|---|---|
| 1 | 1 |
| 1 | 2 |
| 4 | 1 |
| 6 | 3 |
| 8 | 1 |
 
This data indicates that employee 1 is assigned to both Project 1 and Project 2, while Project 1 has three different employees assigned to it.
 
---
 
## Cardinality and Why It Matters
 
**Cardinality** describes the numerical nature of a relationship between two entities — specifically, how many instances of one entity can relate to how many instances of another. It is one of the most critical aspects of ER modelling because it directly determines:
 
1. **Where the foreign key goes** — In a 1:N relationship, the FK always lives on the "many" (N) side.
2. **Whether a junction table is needed** — M:N relationships always require a junction table.
3. **What constraints can be enforced** — Cardinality constraints define whether a relationship is mandatory or optional.
### Cardinality Notation
 
| Symbol | Meaning |
|---|---|
| `||` | Exactly one |
| `|o` | Zero or one |
| `}|` | One or more |
| `}o` | Zero or more |
 
### Cardinality in This Schema
 
| Relationship | Cardinality | Explanation |
|---|---|---|
| Department → Employee | 1 to 0..N | A department may have zero or more employees |
| Employee → Department | N to 1 | Each employee belongs to exactly one department |
| Employee → Project | M to N | An employee can work on zero or more projects |
| Project → Employee | N to M | A project can include zero or more employees |
 
**Why cardinality matters for queries:**
 
When writing a `LEFT JOIN` between `departments` and `employees`, the cardinality tells us to expect multiple employee rows per department row — meaning aggregate functions (`COUNT`, `SUM`) must be used rather than assuming a single result per department.
 
---
 
## ER Diagram
 
The following Mermaid ER diagram provides a detailed representation of the four entities and their relationships, including attribute listings and cardinality notation.
 
```mermaid
erDiagram
    DEPARTMENTS {
        int     id           PK "Auto-increment primary key"
        varchar name         "Department name (e.g., IT, HR)"
    }
 
    EMPLOYEES {
        int     id           PK "Auto-increment primary key"
        varchar full_name    "Employee full name"
        varchar role         "Job title or designation"
        int     department_id FK "References DEPARTMENTS.id"
        decimal salary       "Monthly salary in INR"
    }
 
    PROJECTS {
        int     id           PK "Auto-increment primary key"
        varchar project_name "Name of the initiative"
        decimal budget       "Allocated budget in INR"
    }
 
    EMPLOYEE_PROJECTS {
        int     employee_id  FK "References EMPLOYEES.id"
        int     project_id   FK "References PROJECTS.id"
    }
 
    DEPARTMENTS ||--o{ EMPLOYEES      : "employs"
    EMPLOYEES   ||--o{ EMPLOYEE_PROJECTS : "assigned via"
    PROJECTS    ||--o{ EMPLOYEE_PROJECTS : "staffed via"
```
 
### Reading the Diagram
 
- The `||--o{` notation means **one (mandatory) to zero-or-many (optional)**.
- `DEPARTMENTS ||--o{ EMPLOYEES` means: one department can have zero or many employees, and each employee belongs to exactly one department.
- `EMPLOYEES ||--o{ EMPLOYEE_PROJECTS` and `PROJECTS ||--o{ EMPLOYEE_PROJECTS` together express the many-to-many relationship mediated by the junction table.
---
 
## Schema Relationship Map
 
The following diagram shows the **physical schema relationship map** — how the actual database tables connect through primary and foreign key references.
 
```mermaid
flowchart TD
    DEPT["🏢 departments\n──────────────\nPK: id\nname"]
    EMP["👤 employees\n──────────────\nPK: id\nfull_name\nrole\nFK: department_id\nsalary"]
    PROJ["📋 projects\n──────────────\nPK: id\nproject_name\nbudget"]
    EP["🔗 employee_projects\n──────────────\nFK: employee_id\nFK: project_id\nPK: (employee_id, project_id)"]
 
    DEPT -->|"department_id references id"| EMP
    EMP  -->|"employee_id references id"| EP
    PROJ -->|"project_id references id"| EP
```
 
This map highlights:
- `departments` is a **parent table** with no foreign keys of its own.
- `employees` is both a **child** of `departments` (via `department_id`) and a **parent** of `employee_projects` (via `employee_id`).
- `projects` is a **parent** of `employee_projects` (via `project_id`).
- `employee_projects` is a **leaf table** — it only holds foreign keys, no independent data of its own.
---
 
## Relationship Summary Table
 
| Relationship | Type | Tables Involved | Foreign Key Location | Junction Table? |
|---|---|---|---|---|
| Department ↔ Employee | One-to-Many (1:N) | `departments`, `employees` | `employees.department_id` | No |
| Employee ↔ Project | Many-to-Many (M:N) | `employees`, `projects`, `employee_projects` | Both FKs in `employee_projects` | Yes |
 
---
 
> **Previous:** [Database Architecture](database-architecture) | **Next:** [Table Documentation →](table-documentation)