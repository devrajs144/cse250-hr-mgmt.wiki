# HR Management System – Technical Documentation

Welcome to the technical documentation of the HR Management System developed for the CSE250 – Database Management Systems course.

This Wiki focuses on the internal database design, modeling decisions, and technical implementation details of the system.

---

## 1. Scope of the Project

This project models the database layer of an organizational Human Resource system.  
The implementation is limited to relational database design and SQL-based data management.

The system focuses on structured storage and retrieval of HR-related data and does not include:

- Frontend user interface
- Authentication system
- Role-based access control
- Payroll automation logic
- Web deployment

The objective is to demonstrate database engineering principles rather than full software development.

---

## 2. Design Philosophy

The database was designed with the following principles:

- Clear entity separation
- Minimal redundancy
- Strong referential integrity
- Logical grouping of HR functions
- Scalability for future modules

All entities were modeled based on real-world organizational structure to ensure practical relevance.

---

## 3. Modeling Assumptions

The following assumptions were made during schema design:

- Each employee belongs to exactly one department.
- Each employee is assigned one primary job role.
- Salary records are stored separately to allow historical tracking.
- Attendance is recorded daily per employee.
- Department and role data are predefined administrative entities.

These assumptions helped simplify relationship mapping and constraint implementation.

---

## 4. System Limitations

This version of the system:

- Does not support multi-branch organizations
- Does not implement complex payroll calculations
- Does not track leave balances in detail
- Does not include audit logging
- Does not implement transaction-level concurrency control beyond default DB behavior

These limitations provide opportunities for future expansion.

---

## 5. Academic Deliverables Covered

This project demonstrates:

- Entity–Relationship modeling
- Relational schema translation
- Normalization up to Third Normal Form (3NF)
- Primary and foreign key implementation
- Constraint design
- Multi-table join queries
- Aggregate and analytical SQL queries

Detailed explanations are provided in the respective Wiki sections.

---

## 6. Repository Structure

The repository is organized as follows:

- `/sql/` – Database schema and query scripts
- `/docs/` – Diagrams and design files
- `/screenshots/` – Output samples and testing evidence
- `README.md` – General project summary
- `Wiki` – Detailed technical documentation

---

## 7. Documentation Navigation

The following sections provide detailed analysis:

- System Overview
- ER Diagram
- Schema Design
- Normalization
- Table-Level Documentation
- SQL Implementation
- Constraints & Data Integrity
- Query Analysis
- Testing & Validation
- Future Extensions

---

## Contributors

- Devraj Sangharajka (AU2420181)
- Dvij Desai (AU2420139)