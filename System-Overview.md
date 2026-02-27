# System Overview

## 1. Architectural Perspective

The HR Management System is implemented as a relational database system designed using a modular entity-based architecture. The database follows a centralized schema where all HR-related operations are executed through structured SQL queries over interconnected relations.

The architecture is based on:

- Relational data model
- Entity separation based on functional domains
- Foreign key-driven relationship enforcement
- Query-oriented data access

---

## 2. Logical Flow of Data

The logical flow within the system is:

Department → Employee → Role Assignment  
Employee → Salary Transactions  
Employee → Attendance Records  

All operational records originate from the Employee entity and extend into transactional tables such as Salary and Attendance.

---

## 3. Data Lifecycle

1. Master data creation:
   - Departments
   - Job Roles

2. Employee onboarding:
   - Employee record creation
   - Department and Role mapping

3. Transactional activity:
   - Salary entries per payment cycle
   - Attendance entries per working day

4. Analytical queries:
   - Department-wise employee count
   - Salary aggregation
   - Attendance summaries

---

## 4. Design Approach

The system design prioritizes:

- High cohesion within tables
- Low coupling between unrelated entities
- Referential integrity enforcement
- Update anomaly prevention

---

## 5. Implementation Boundaries

The system strictly operates at the database layer and excludes:

- UI-level validation
- Business logic enforcement beyond SQL constraints
- Multi-user concurrency simulation
- Distributed database management