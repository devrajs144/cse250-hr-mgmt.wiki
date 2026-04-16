# System Overview

---

## Project Purpose

The **HR Management System** is an academic project developed as part of the **CSE250 – Database Management Systems** course. Its primary objective is to demonstrate the practical application of relational database design concepts by modelling a simplified organizational HR environment.

Rather than targeting a production-ready application, this project focuses on the **design, documentation, and querying** of a relational database. The system models the fundamental data structures found in real-world HR platforms — employees, departments, projects, and payroll — while keeping the schema simple enough to clearly illustrate core relational concepts such as normalization, referential integrity, and many-to-many relationships.

The project serves as a practical exercise in:

- Translating real-world organizational requirements into a structured data model
- Designing tables, defining relationships, and enforcing constraints
- Writing meaningful SQL queries that answer business-relevant questions
- Presenting query output through a lightweight web-based interface

---

## Scope of the System

The system models a **simplified organizational structure** and is intentionally scoped to demonstrate database concepts rather than replicate a full enterprise HR suite. The following functional areas are covered:

| Functional Area | Description |
|---|---|
| **Employee Records** | Stores basic employee information including name, role, salary, and department |
| **Department Management** | Tracks organizational divisions and aggregates headcount and payroll per department |
| **Project Tracking** | Records active projects along with their budget allocations |
| **Project Assignments** | Maps employees to projects using a junction table (many-to-many relationship) |
| **Payroll View** | Displays salary payment records per employee with payment dates |

The following areas are **explicitly out of scope** for this academic project:

- User authentication and session management
- Role-based access control (RBAC)
- Leave management, attendance tracking, or performance reviews
- Real-time data synchronization or multi-user concurrency management
- Integration with third-party payroll or ERP systems

These exclusions are discussed in detail in the [System Limitations](system-limitations) page.

---

## Technology Stack

The project uses a lightweight, minimal technology stack appropriate for a university-level database demonstration. The emphasis is placed on the **database layer**, with the front-end serving only as a display interface for the structured data.

| Layer | Technology | Purpose |
|---|---|---|
| **Database** | MySQL / SQLite (relational) | Core data storage, schema definition, and SQL query execution |
| **Front-end Interface** | HTML, CSS, JavaScript | Renders database query results in a browser-readable tabular format |
| **Local Server** | Python HTTP Server / Live Server | Serves the static web interface at `localhost:8080` |
| **Schema Design Tool** | Draw.io / dbdiagram.io | Used for ER diagram design and documentation |
| **Version Control** | Git + GitHub | Source code management and GitHub Wiki for documentation |

The front-end interface is a **static web application** — it does not connect dynamically to the database at runtime. Instead, query results are embedded as structured data within the HTML/JS layer, or displayed by a lightweight backend that serves pre-computed results. This design decision keeps the focus squarely on the database design and SQL querying aspects of the project.

---

## System Interface

The project includes a simple, visually styled web interface named **MyHR Global**, accessible at `localhost:8080/index.html` during local development. The interface is organized into four primary sections, navigable from a left-hand sidebar:

- **Employees** — Lists all 10 employees with their role, department, and salary
- **Departments** — Displays all 5 departments along with computed headcount and total payroll
- **Projects** — Shows all 3 active projects along with their budget values
- **Payroll** — Displays per-employee salary payment records with transaction IDs and payment dates

A persistent **summary statistics bar** appears at the top of every page, displaying:
- Total Employees: **10**
- Total Departments: **5**
- Total Projects: **3**
- Total Payroll Paid: **₹8.3L**

The interface includes a **filter/search field** on each data table, allowing the user to quickly locate specific records. The sidebar highlights the currently active section and provides navigation between the four data views. An **Admin user** indicator is shown at the bottom-left of the sidebar.

This interface demonstrates how relational data, stored across multiple normalized tables, can be presented to an end-user in a clear and organized format.

---

## System Interface Preview

The following screenshots demonstrate key views of the **MyHR Global** web interface, illustrating how the underlying database schema is surfaced to the user.

---

### Screenshot 1 — Landing Page

![Landing Page](screenshots/screenshot-5-landing.png)

> The **MyHR Global landing page** presents a styled entry point to the HR portal. It displays the system name, a brief description ("A centralised people-operations platform — manage teams, track payroll, and run projects in one unified view"), and summary statistics: 10 Employees, 5 Departments, and 3 Projects. The "Access Portal →" button navigates the user to the main data dashboard. The footer notes this is a **CSE 250 – DBMS Project**, reinforcing its academic context.

---

### Screenshot 2 — Employees View

![Employees View](screenshots/screenshot-2-employees.png)

> The **Employees view** presents the full list of 10 employees stored in the `employees` table. Each record displays the employee's ID, full name, role, department, and salary. This view directly reflects the structure of the `employees` relational table and demonstrates how individual employee records are stored, categorized by department, and associated with a salary figure. The data includes a range of roles across IT, HR, and Finance departments.

---

### Screenshot 3 — Departments View

![Departments View](screenshots/screenshot-1-departments.png)

> The **Departments view** displays all 5 departments stored in the `departments` table, along with two **computed/derived columns**: Headcount (number of employees in that department) and Total Payroll (sum of salaries within the department). This demonstrates the use of SQL aggregate functions such as `COUNT()` and `SUM()` joined across the `employees` and `departments` tables. Departments with no assigned employees (Engineering, Marketing) correctly show a headcount of 0 and payroll of ₹0.

---

### Screenshot 4 — Projects View

![Projects View](screenshots/screenshot-3-projects.png)

> The **Projects view** lists all 3 active projects recorded in the `projects` table: Cloud Migration (₹5,00,000), HR Portal Redesign (₹1,50,000), and Financial Audit 2026 (₹75,000). Each project has a unique ID, a project name, and a budget. This table serves as one side of the many-to-many relationship with employees, mediated by the `employee_projects` junction table.

---

### Screenshot 5 — Payroll View

![Payroll View](screenshots/screenshot-4-payroll.png)

> The **Payroll view** displays salary payment records for all 10 employees, showing the transaction ID, employee name, payment date (31 Jan 2026), and amount paid. This view demonstrates how the `employees` table data can be used to generate payroll-related reports. All payments are recorded on the same date in this simplified model, reflecting a single payroll cycle. The total payroll figure of ₹8.3L is derived by summing all salary amounts across employees.

---

## Core Database Design Principles Demonstrated

This project explicitly demonstrates the following database design principles through its schema and queries:

1. **Relational Modeling** — Data is organized into distinct, normalized tables rather than flat files or redundant structures. Each entity (employees, departments, projects) occupies its own table.

2. **Primary Keys** — Every table includes a unique, non-null primary key (`id`) that serves as the canonical identifier for each record.

3. **Foreign Keys and Referential Integrity** — The `employees` table references `departments` via a foreign key, ensuring no employee can be assigned to a non-existent department. The `employee_projects` junction table references both `employees` and `projects`.

4. **Many-to-Many Relationships** — The relationship between employees and projects is modelled using a dedicated junction table (`employee_projects`), demonstrating how to correctly handle many-to-many associations in a relational schema.

5. **Aggregate Queries** — SQL queries using `COUNT()`, `SUM()`, `GROUP BY`, and `JOIN` are used to derive meaningful statistics from the raw data, such as department headcounts and total payroll figures.

6. **Normalization** — The schema avoids data duplication by separating employee, department, and project data into distinct tables linked by foreign keys.

---

> **Next:** [Database Architecture →](database-architecture)
