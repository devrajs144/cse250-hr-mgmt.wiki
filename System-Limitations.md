# System Limitations
 
## Overview
 
The `cse250_hr` project is designed primarily as an educational demonstration of relational database concepts. As such, it makes a number of deliberate simplifications that would not be acceptable in a production environment. These simplifications are not oversights — they are intentional trade-offs made to keep the project focused on its core learning objectives: schema design, relational modeling, foreign key constraints, and SQL querying.
 
This page documents these limitations transparently, explains why they exist in the context of this project, and describes what a more complete system would look like. Understanding limitations is itself an important part of software and database engineering.
 
---
 
## Database Design Limitations
 
### 1. No ON DELETE / ON UPDATE Cascade Rules
 
The foreign key constraints in the schema do not specify `ON DELETE` or `ON UPDATE` behavior:
 
```sql
FOREIGN KEY (dept_id) REFERENCES departments(dept_id)
-- No ON DELETE CASCADE or ON DELETE SET NULL specified
```
 
**Impact:** If a department record is deleted from `departments`, MySQL will **reject** the deletion if any employees still reference that `dept_id`. While this protects referential integrity, it requires manual handling. A production system would typically specify:
 
- `ON DELETE CASCADE` — automatically delete child records when a parent is deleted
- `ON DELETE SET NULL` — set the foreign key to NULL when the parent is removed
- `ON DELETE RESTRICT` (default) — prevent deletion if child records exist
Without explicit cascade rules, data cleanup operations require careful manual ordering.
 
---
 
### 2. No CHECK Constraints
 
The schema does not use `CHECK` constraints to validate column values at the database level:
 
```sql
-- Current: allows negative salaries
salary DECIMAL(10, 2)
 
-- Improved: would enforce non-negative values
salary DECIMAL(10, 2) CHECK (salary >= 0)
```
 
**Impact:** Negative salaries, future-dated payroll records, or zero-budget projects can be inserted without triggering any database-level error. Data validation is left entirely to the application layer, which does not exist in this project.
 
---
 
### 3. No Indexes Beyond Primary Keys
 
The schema only creates indexes for primary key columns. No secondary indexes are defined on frequently queried columns such as `employees.dept_id`, `payroll.payment_date`, or `employees.role`.
 
**Impact:** On large datasets, queries that filter or join on non-primary-key columns (e.g., `WHERE dept_id = 3`) would perform full table scans rather than using indexed lookups. This significantly reduces query performance as the number of rows grows.
 
---
 
### 4. No Audit Trail or Timestamps
 
The schema does not include `created_at` or `updated_at` timestamp columns in any of the five tables. There is no way to determine when an employee record was created, when a salary was changed, or when a department was renamed.
 
**Impact:** Data history and audit logging are unavailable. In a real HR system, regulatory compliance often requires a full change history for employee and payroll data.
 
---
 
### 5. No Stored Procedures or Views
 
The project uses raw SQL queries only. No stored procedures, views, triggers, or functions have been defined.
 
**Impact:** Complex queries cannot be encapsulated or reused. Any reporting logic must be re-written each time. In production systems, views provide a reusable query interface and stored procedures enforce consistent business logic at the database level.
 
---
 
## Simplified Scope of the HR System
 
The `cse250_hr` database models only a narrow subset of what a real HR management system covers. The following HR modules are entirely absent from the current design:
 
| Missing HR Module | Description |
|---|---|
| **Leave & Attendance** | Tracking employee leave requests, sick days, vacation balances |
| **Recruitment & Onboarding** | Job postings, applicant tracking, onboarding workflows |
| **Performance Management** | Reviews, goals, KPIs, feedback cycles |
| **Benefits Administration** | Health insurance, retirement plans, allowances |
| **Training & Development** | Courses, certifications, skills tracking |
| **Organizational Hierarchy** | Manager–subordinate relationships, multi-level org charts |
| **Asset Management** | Equipment, hardware, and license assignments to employees |
| **Offboarding** | Exit interviews, clearance tracking, final settlement |
 
These omissions are appropriate for an academic project but would be essential features in a real-world HR system.
 
Additionally, the current dataset is extremely small — 5 departments, 10 employees, 3 projects, and 10 payroll records. This is sufficient for demonstrating relational queries but far too limited to simulate real organizational complexity.
 
---
 
## Absence of Authentication and Login Systems
 
The project has **no login, session management, or authentication mechanism** of any kind. The web interface displays database output directly without requiring any user to identify themselves.
 
### What This Means
 
- Anyone with access to the web interface URL can view all employee names, salaries, payroll amounts, and project assignments.
- There is no concept of a current user, session token, or identity verification.
- No password hashing, credential storage, or login form exists.
### Why This Is a Problem in Production
 
In any real HR system, payroll data and employee personal information are highly sensitive. Exposing salary figures, payment amounts, and role information without authentication would be a serious **data privacy violation** and potentially a legal liability under regulations such as GDPR, HIPAA (for health-related data), or local labor laws.
 
A production system would require:
 
- **User authentication** (username/password, SSO, or OAuth)
- **Session management** (secure cookies or JWT tokens)
- **Password hashing** (e.g., bcrypt or Argon2 — never plain text)
- **Multi-factor authentication (MFA)** for sensitive data access
---
 
## Lack of Role-Based Access Control (RBAC)
 
Even if authentication were added, the current system has **no concept of user roles or permission levels**. Every user would see identical data.
 
### What RBAC Would Look Like
 
In a real HR system, different user roles have different levels of access:
 
| Role | Access Level |
|---|---|
| **HR Manager** | Full access to all employee records, payroll, and departments |
| **Department Manager** | Access limited to employees in their own department |
| **Employee (Self-Service)** | Access only to their own profile and payslips |
| **Finance Team** | Access to payroll and salary data; no access to performance data |
| **IT Administrator** | System-level access; no access to personal HR data |
 
### Why RBAC Matters
 
Without RBAC:
 
- A junior employee could accidentally (or maliciously) view a colleague's salary
- A contractor with interface access could read the entire payroll table
- No audit trail exists to determine who accessed what data and when
Implementing RBAC requires additional database tables (e.g., `users`, `roles`, `permissions`) and application-level middleware — none of which are in scope for this project.
 
---
 
## Scalability Limitations
 
The current schema and deployment approach are unsuitable for large-scale usage:
 
### Data Volume
 
| Constraint | Current State | Production Requirement |
|---|---|---|
| Employee records | 10 rows | Potentially tens of thousands |
| Payroll records | 10 rows | Millions over years |
| Project assignments | 10 rows | Hundreds per project |
| Index coverage | Primary keys only | Secondary indexes needed on FK columns |
 
As data volume increases, queries without proper indexing will degrade significantly in performance.
 
### Concurrency
 
The project is a single-user academic demonstration. It has no:
 
- **Transaction management** (`BEGIN`, `COMMIT`, `ROLLBACK`) for concurrent operations
- **Row-level locking** to prevent conflicting updates
- **Connection pooling** to handle multiple simultaneous database connections
In a production HR system processing payroll for thousands of employees simultaneously, proper transaction isolation and concurrency control are critical.
 
### No Backup or Recovery Strategy
 
There is no documented backup procedure, database replication setup, or point-in-time recovery mechanism for the `cse250_hr` database. In production, databases must have automated backup schedules and tested recovery procedures to protect against data loss.
 
---
 
## Security Limitations
 
Beyond authentication and RBAC, the following security concerns exist in the current implementation:
 
### SQL Injection Vulnerability
 
The simple web interface does not implement parameterized queries or prepared statements. If any part of the interface were to accept user input and pass it directly to a SQL query, it would be vulnerable to SQL injection attacks.
 
**Example of a vulnerable query pattern (to be avoided):**
```sql
-- DANGEROUS: Never construct queries like this
SELECT * FROM employees WHERE role = '" + userInput + "';
```
 
A proper implementation uses **prepared statements** with bound parameters:
```sql
-- SAFE: Use parameterized queries
SELECT * FROM employees WHERE role = ?;
```
 
### No Data Encryption
 
- Sensitive columns such as `salary` and `payroll.amount` are stored as plain decimal values with no column-level encryption.
- The database connection does not enforce TLS/SSL encryption in transit.
- There is no data masking for partially displaying sensitive values (e.g., showing only `****00` of a salary figure).
### No Input Validation
 
No constraints or triggers exist at the database level to reject malformed or out-of-range data. Values like `salary = -99999` or `payment_date = '1900-01-01'` would be accepted without error.
 
---
 
## Differences from Enterprise HR Systems
 
The following table summarizes key structural differences between the `cse250_hr` academic project and enterprise-grade HR management systems:
 
| Feature | `cse250_hr` (This Project) | Enterprise HR System |
|---|---|---|
| **Table count** | 5 tables | Hundreds or thousands of tables |
| **User authentication** | None | SSO, OAuth, MFA |
| **Role-based access** | None | Granular RBAC with audit logs |
| **Payroll processing** | Static payroll records | Dynamic payroll engine with tax calculation |
| **Leave management** | Not modeled | Full leave request and approval workflow |
| **Org hierarchy** | Single department level | Multi-level reporting structure |
| **Data volume** | 10–50 sample rows | Millions of records |
| **Backup & recovery** | None | Automated daily backups, DR plans |
| **API layer** | None | REST/GraphQL APIs for integrations |
| **Audit logging** | None | Full immutable audit trail |
| **Scalability** | Single instance | Clustered, load-balanced, cloud-hosted |
| **Compliance** | Not addressed | GDPR, SOC2, ISO 27001 |
 
Enterprise systems such as SAP SuccessFactors, Workday, Oracle HCM Cloud, and BambooHR are built around architectures that solve every one of the limitations listed above. The `cse250_hr` schema captures the logical essence of their core data structures — departments, employees, projects, and payroll — in a form designed for learning rather than deployment.
 
---
 
## Summary of Limitations
 
| Limitation Category | Key Issues |
|---|---|
| **Database Design** | No cascade rules, no CHECK constraints, no indexes, no audit timestamps |
| **Scope** | Missing leave, recruitment, performance, benefits, and org hierarchy modules |
| **Authentication** | No login, no sessions, no password management |
| **Access Control** | No RBAC, all users see all data |
| **Scalability** | No transaction management, no connection pooling, no backup strategy |
| **Security** | Potential SQL injection, no encryption, no input validation |
| **Enterprise Gap** | Far fewer tables, modules, and integrations than real HR platforms |
 
Understanding and documenting these limitations is an important part of responsible database design and engineering practice. Recognizing where a simplified academic model ends and where a production-grade system begins is a key skill for any database systems practitioner.
 
---
 
*Documentation maintained as part of the CSE250 course project — GitHub Wiki.*