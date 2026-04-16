# System Limitations
 
## Overview
 
Every system, regardless of its intended scope, has limitations. For an academic project designed to teach and demonstrate **relational database design principles**, many limitations are intentional — they keep the schema simple enough to serve as a learning tool without being obscured by production-grade complexity.
 
This page documents the limitations of the HR Management System from six perspectives: database design, HR domain scope, authentication, access control, scalability, and security. For each limitation, a brief explanation is provided along with how it would be addressed in a real-world, production system.
 
Understanding these limitations is as educationally valuable as understanding the system's strengths — it demonstrates awareness of the gap between an academic prototype and an enterprise-grade application.
 
---
 
## Database Design Limitations
 
### 1. Flat, Minimal Schema
 
The current schema consists of only four tables. While this is sufficient to demonstrate core relational concepts, it does not reflect the true complexity of an organizational database. In a production system, the `employees` table alone might be broken into dozens of related tables covering:
 
- Personal information (date of birth, address, emergency contacts)
- Employment history (join date, previous roles, promotions)
- Compensation details (base salary, bonuses, deductions, tax brackets)
- Leave and attendance (leave balance, attendance records)
- Performance ratings (annual reviews, KPIs, manager feedback)
### 2. No Data Validation Beyond Basic Constraints
 
The schema enforces only minimal data integrity rules:
- `NOT NULL` constraints on most columns
- `UNIQUE` constraints on department names and project names
- A `CHECK (salary >= 0)` constraint
However, many real-world validation requirements are absent:
 
- No validation that `full_name` contains actual alphabetic characters (rather than numbers or symbols)
- No validation that `role` comes from a predefined list of approved job titles
- No date constraints on payroll (any date can be inserted, including future dates)
- No upper bound on salary values
In a production system, these rules would be enforced through a combination of database-level constraints, application-layer validation, and potentially stored procedures or triggers.
 
### 3. No Stored Procedures or Triggers
 
The database does not include:
 
- **Stored procedures** for common operations (e.g., "hire employee", "reassign department")
- **Triggers** for automatic audit logging (e.g., recording when and by whom a salary was changed)
- **Views** for commonly-used query results (e.g., a `vw_department_summary` view)
These are standard components of a production relational database that improve maintainability, performance, and security.
 
### 4. No Audit Trail or Change History
 
There is no mechanism to track changes to data over time. If an employee's salary is updated, the previous value is permanently overwritten with no record of the change. In real HR systems, maintaining a complete audit trail of all data modifications is often a legal requirement.
 
A production system would implement this through:
- A separate `audit_log` table with timestamp, changed_by, old_value, and new_value columns
- Database triggers that automatically insert into the audit log on any `UPDATE` or `DELETE`
- Or application-level event sourcing patterns
### 5. No Indexing Strategy
 
Beyond the primary key indexes automatically created on `id` columns, the schema defines no additional indexes. In a dataset with thousands of employees, queries that filter or sort by `department_id`, `salary`, or `role` would benefit significantly from additional index definitions:
 
```sql
-- Example indexes that would improve query performance at scale
CREATE INDEX idx_employees_department ON employees(department_id);
CREATE INDEX idx_employees_salary     ON employees(salary);
CREATE INDEX idx_ep_project           ON employee_projects(project_id);
```
 
---
 
## Simplified Scope of the HR Domain
 
The HR domain in real organizations is significantly broader than what this project models. The following functional areas are entirely absent from this academic implementation:
 
| Missing HR Function | Description |
|---|---|
| **Recruitment & Onboarding** | Job postings, applicant tracking, interview scheduling, offer letters |
| **Leave Management** | Leave types, leave balance, approval workflows, public holidays |
| **Attendance Tracking** | Daily check-in/check-out, overtime, shift scheduling |
| **Performance Management** | KPI setting, quarterly reviews, promotion workflows, PIP tracking |
| **Training & Development** | Course enrollments, certifications, skill gap analysis |
| **Benefits Administration** | Health insurance, provident fund, meal allowances, transport |
| **Offboarding** | Resignation workflows, exit interviews, final settlement calculations |
| **Organizational Hierarchy** | Reporting manager relationships, org chart generation |
| **Multi-location Support** | Offices in different cities or countries, region-based compliance |
 
Each of these functional areas would require additional tables, relationships, and business logic. The current project deliberately omits all of them to maintain focus on the foundational schema design concepts being taught in CSE250.
 
---
 
## Absence of Authentication and Login Systems
 
The web interface currently runs at `localhost:8080` with no login requirement. Any user who can access the URL can view all data without any form of credential verification.
 
### What Is Missing
 
- **User registration and login forms** — No mechanism to create accounts or authenticate users.
- **Session management** — No session tokens, cookies, or JWT-based authentication to persist logged-in state.
- **Password hashing** — No bcrypt, Argon2, or similar secure hashing of credentials.
- **Multi-factor authentication (MFA)** — No secondary verification factor.
### Impact
 
In the current state, the application is suitable only for local development and academic demonstration. It must never be deployed to a public-facing server, as all sensitive employee salary and payroll data would be freely accessible to anyone.
 
### How This Would Be Addressed
 
A production HR system would implement:
 
```
User → [Login Form] → [Authentication Layer] → [Session/JWT Token]
                              ↓
                    [Password Hashed in DB]
                              ↓
                    [Role Check → Dashboard]
```
 
Technologies typically used: OAuth 2.0, OpenID Connect (OIDC), bcrypt for password storage, and session tokens or JWTs for stateless authentication.
 
---
 
## Lack of Role-Based Access Control (RBAC)
 
Even if authentication were implemented, the current system has no concept of **user roles** or **permission levels**. All users (if there were multiple) would see identical data and have identical capabilities.
 
### What Is RBAC?
 
Role-Based Access Control is a security model in which system permissions are assigned to **roles**, and users are granted those roles, rather than assigning permissions directly to individual users. Common HR system roles include:
 
| Role | Typical Permissions |
|---|---|
| **Super Admin** | Full read/write access to all data, user management |
| **HR Manager** | Read/write access to employee and payroll data |
| **Department Manager** | Read access to their own department's employees only |
| **Employee (Self-Service)** | Read-only access to their own profile and payslips |
| **Finance Analyst** | Read access to payroll and budget data, no employee editing |
| **Auditor** | Read-only access to all data including audit logs |
 
### Current Gap
 
In this project, the single "Admin" user shown in the sidebar has no functional role enforcement. Any operation is permitted without any access check.
 
### How This Would Be Addressed
 
A production system would maintain a `users` table, a `roles` table, and a `user_roles` junction table. Every API request would be validated against the requesting user's role before data is returned or modified.
 
```sql
-- Example RBAC schema (not currently implemented)
CREATE TABLE roles (
    id   INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) UNIQUE NOT NULL
);
 
CREATE TABLE user_roles (
    user_id INT,
    role_id INT,
    PRIMARY KEY (user_id, role_id)
);
```
 
---
 
## Scalability Limitations
 
### Dataset Size
 
The current dataset contains 10 employees, 5 departments, and 3 projects. At this scale, every query executes instantaneously regardless of optimization. However, the schema has not been designed with large-scale performance in mind.
 
In an organization with 10,000 employees across 200 departments and 500 active projects, the following issues would emerge:
 
- **Full table scans** — Queries without proper indexes would scan every row sequentially.
- **No pagination** — The web interface currently loads all records in a single request. With thousands of rows, this would cause slow page loads and excessive memory usage.
- **No caching layer** — Frequently accessed data (e.g., department summaries) is recomputed on every request rather than being cached.
- **Single-database architecture** — There is no read replica, connection pooling, or sharding strategy.
### Concurrency
 
The system is designed for single-user access. In a multi-user environment:
- **Race conditions** could occur when two users try to update the same record simultaneously.
- **Lock contention** could slow down operations under heavy read/write load.
- **Transaction isolation** would need to be carefully managed to prevent dirty reads or phantom reads.
---
 
## Security Limitations
 
Beyond authentication and RBAC, several additional security concerns exist:
 
### 1. No SQL Injection Protection
 
The current system (where applicable) may not use **parameterized queries** or **prepared statements**. This exposes the system to SQL injection attacks if user-supplied input is ever interpolated directly into SQL strings.
 
```sql
-- Vulnerable pattern (never do this in production):
"SELECT * FROM employees WHERE name = '" + userInput + "'"
 
-- Safe pattern using parameterized query:
"SELECT * FROM employees WHERE name = ?"  -- with userInput bound separately
```
 
### 2. No Data Encryption
 
- **At rest:** Salary and payroll data is stored in plain text in the database. A production system would encrypt sensitive columns (e.g., using AES-256) or implement full-disk encryption.
- **In transit:** The local HTTP server (`localhost:8080`) uses no TLS/HTTPS. Any production deployment must use HTTPS to encrypt data in transit.
### 3. No Rate Limiting or Brute-Force Protection
 
There are no mechanisms to prevent automated attacks such as repeated login attempts, data scraping, or API abuse.
 
### 4. Sensitive Data Exposure
 
Salary figures, payroll amounts, and employee personal information are visible in plain text through the web interface with no masking or redaction. In regulated environments (such as those subject to GDPR or India's PDPB), such data must be handled with explicit consent and access controls.
 
---
 
## Comparison with Enterprise HR Systems
 
| Feature | This Academic System | Enterprise HR System (e.g., Workday, SAP) |
|---|---|---|
| **Tables / Data Models** | 4 tables | Hundreds of normalized tables + extensible metadata |
| **Authentication** | None (open access) | SSO, MFA, OAuth 2.0, LDAP/AD integration |
| **Access Control** | None | Full RBAC with field-level permissions |
| **Audit Trail** | None | Complete immutable audit log of every change |
| **Scalability** | Single user, 10 records | Millions of records, multi-region, load-balanced |
| **HR Functions Covered** | 4 (employees, departments, projects, payroll view) | 50+ modules (recruitment, payroll, leave, benefits, etc.) |
| **Data Encryption** | None | AES-256 at rest, TLS 1.3 in transit |
| **Compliance** | N/A | GDPR, SOC 2, ISO 27001, local labor law compliance |
| **Reporting** | 4 static SQL queries | Dynamic report builder, scheduled reports, BI integration |
| **API** | None | RESTful APIs, webhooks, integration marketplace |
| **Deployment** | Local (localhost) | Multi-cloud, containerized, CI/CD pipeline |
 
---
 
## Potential Future Enhancements
 
While out of scope for the current academic project, the following enhancements would represent a natural evolution of this system toward a more complete HR management solution:
 
1. **Add a `users` table** with hashed passwords and role assignments to enable basic authentication and RBAC.
2. **Implement a `leave_requests` table** to model leave management functionality with `status` (pending/approved/rejected) and `leave_type` attributes.
3. **Add an `audit_log` table** with triggers to capture every INSERT, UPDATE, and DELETE operation on sensitive tables.
4. **Create database views** such as `vw_department_summary` and `vw_employee_projects` to simplify common queries.
5. **Add pagination** to the web interface so large datasets can be navigated in chunks rather than loaded all at once.
6. **Implement a `performance_reviews` table** to track annual review scores per employee, enabling performance trend analysis over time.
7. **Migrate to a backend API** (e.g., Node.js + Express or Python + FastAPI) to separate data access logic from the front-end presentation layer.
8. **Add HTTPS support** by serving the web interface through a reverse proxy (e.g., Nginx) with a TLS certificate.
---
 
> **Previous:** [SQL Queries](sql-queries) | **Back to:** [Home](Home)