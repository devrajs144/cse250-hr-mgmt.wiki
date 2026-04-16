# System Overview
 
## Project Purpose
 
The HR Management System is an academic project developed as part of the **CSE250 – Database Management Systems** course. The primary objective is to design, implement, and document a **relational database** that models the core data structures found in a real-world Human Resources department.
 
Rather than building a full-featured production-ready application, the project focuses on demonstrating how organizational data — including departments, employees, project assignments, and payroll — can be effectively structured using normalized relational tables, enforced through SQL constraints, and queried to derive meaningful business insights.
 
The system serves as a practical showcase of:
 
- Relational schema design and normalization
- Primary key and foreign key constraint enforcement
- Many-to-many relationships modeled through junction tables
- SQL querying for real-world HR analytics use cases
---
 
## Technology Stack
 
The project uses a minimal but functional stack that supports both the database backend and a lightweight front-end display layer.
 
| Layer | Technology | Purpose |
|---|---|---|
| **Database** | MySQL (MariaDB-compatible) | Core relational database engine |
| **Query Language** | SQL (Structured Query Language) | Table creation, data insertion, and retrieval |
| **Front-End Interface** | HTML / CSS (simple web page) | Displays query outputs and project results |
| **Version Control** | Git + GitHub | Source code and documentation hosting |
| **Documentation** | GitHub Wiki (Markdown) | Project documentation and schema reference |

 
### Notes on the Stack
 
- The **MySQL** database is the central component. All five tables (`departments`, `employees`, `projects`, `payroll`, `employee_projects`) are created and managed within the `cse250_hr` database schema.
- The **front-end interface** is intentionally minimal — it is a static HTML/CSS page used to present query output tables visually for demonstration purposes only. It does not include any dynamic server-side logic, authentication, or CRUD forms.
- **GitHub Wiki** is used as the documentation hub for the project, housing all schema references, ER diagrams, and query explanations.
---
 
## System Interface
 
The project includes a **simple web interface** built with HTML and CSS. Its purpose is to display the results of the SQL queries executed against the `cse250_hr` database in a readable, formatted layout. The interface is not a fully interactive application — it acts as a visual presentation layer for demonstrating database output.
 
### What the Interface Includes
 
- A project title banner and brief description
- Formatted HTML tables displaying the results of the four main SQL queries
- Visual separation between query sections for readability
- Basic CSS styling for table borders, row highlighting, and responsive layout
The interface does **not** include:
 
- Login or authentication screens
- Forms for inserting or updating records
- Dynamic data fetching or API calls
- Role-based views or access control panels
This is consistent with the academic scope of the project, where the focus is on **database design and SQL** rather than full-stack application development.
 
---
 
## Scope of the HR System
 
The `cse250_hr` database models a simplified version of the data structures typically found in a corporate HR department. The scope covers the following operational areas:
 
### What Is Modeled
 
| HR Concept | Database Representation |
|---|---|
| Organizational departments | `departments` table |
| Employee records | `employees` table |
| Employee salary data | `salary` column in `employees` |
| Project initiatives | `projects` table with budgets |
| Employee–project assignments | `employee_projects` junction table |
| Payroll transactions | `payroll` table with payment dates and amounts |
 
### What Is Not Modeled
 
The following aspects of a real HR system are **intentionally excluded** from this academic project:
 
- Employee leave and attendance tracking
- Performance reviews and appraisals
- Recruitment pipelines and job postings
- Benefits and insurance management
- Organizational hierarchy beyond a single department level
- User authentication and role-based access
These exclusions are deliberate and are discussed further in the [System Limitations](system-limitations) page.
 
---
 
## Core Database Design Principles Demonstrated
 
This project serves as a hands-on demonstration of the following foundational database design concepts:
 
### 1. Relational Modeling
All data is organized into separate, logically related tables rather than one flat structure. Each table represents a distinct real-world entity.
 
### 2. Primary Keys
Every table has a clearly defined primary key that uniquely identifies each row:
- `departments.dept_id`
- `employees.id`
- `projects.project_id`
- `payroll.transaction_id`
- `employee_projects` — composite key `(employee_id, project_id)`
### 3. Foreign Keys and Referential Integrity
Relationships between tables are enforced using foreign keys:
- `employees.dept_id` → `departments.dept_id`
- `payroll.emp_id` → `employees.id`
- `employee_projects.employee_id` → `employees.id`
- `employee_projects.project_id` → `projects.project_id`
These constraints ensure that no employee can reference a non-existent department, and no payroll record can reference a non-existent employee.
 
### 4. Junction Tables for Many-to-Many Relationships
The `employee_projects` table acts as a **junction table** that resolves the many-to-many relationship between `employees` and `projects`. An employee can be assigned to multiple projects, and a project can have multiple employees working on it.
 
### 5. SQL Query Design
The project includes SQL queries that retrieve, join, and aggregate data across multiple tables — demonstrating real-world HR reporting scenarios such as listing all employees with their departments and recent payroll amounts.
 
---
 
## System Interface Preview
 
The following section describes five key sections of the web interface output. Screenshots can be inserted below each description.
 
---
 
### Screenshot 1 — Project Header and Overview Section
 
> **Description:** This screenshot shows the top of the web interface, including the project title ("HR Management System – CSE250"), a brief description of the project's purpose, and a navigation overview. It demonstrates the overall layout and branding of the output page.
 
```
[ Insert Screenshot 1 Here ]
```
 
---
 
### Screenshot 2 — Employee and Department Query Output
 
> **Description:** This screenshot displays the output table for the SQL query that joins `employees`, `departments`, and `payroll`. It shows each employee's full name, department, role, and their most recent payroll amount in a formatted HTML table.
 
```
[ Insert Screenshot 2 Here ]
```
 
---
 
### Screenshot 3 — Employee–Project Assignment Table
 
> **Description:** This screenshot shows the result of the employee–project JOIN query, listing each employee's ID, full name, and the project they are assigned to. It demonstrates the many-to-many relationship resolved through the `employee_projects` junction table.
 
```
[ Insert Screenshot 3 Here ]
```
 
---
 
### Screenshot 4 — Raw Table Outputs (departments, projects, payroll)
 
> **Description:** This screenshot captures the outputs of the `SELECT * FROM departments`, `SELECT * FROM projects`, and `SELECT * FROM payroll` queries, presented as separate HTML tables on the page. It illustrates the raw data stored in each table.
 
```
[ Insert Screenshot 4 Here ]
```
 
---
 
### Screenshot 5 — Full Employee Table Output
 
> **Description:** This screenshot shows the output of `SELECT * FROM employees`, displaying all employee records including their ID, full name, role, department ID, and salary. It provides a complete view of the employee dataset used in the project.
 
```
[ Insert Screenshot 5 Here ]
```
 
---
 
## Summary
 
The HR Management System is a focused, academically scoped relational database project that demonstrates how core HR data structures can be modeled using SQL. By working with five normalized tables and writing queries that join and aggregate their data, the project illustrates the fundamental principles of database design — from schema modeling and constraint enforcement to SQL-based data retrieval and reporting.
 
For a deeper look at the database structure, see the [Database Architecture](database-architecture) page.
 
---
 
*Documentation maintained as part of the CSE250 course project — GitHub Wiki.*
 