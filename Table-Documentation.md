# Relational Schema & Table Documentation

## 1. Schema Definition

The following schema represents the implemented relational database structure for the HR Management System.  
The database is created and managed using MariaDB.

---

## 1.1 Database Initialization

```sql
CREATE DATABASE IF NOT EXISTS cse250_hr;
USE cse250_hr;
```

---

## 1.2 Departments

```sql
CREATE TABLE departments (
    dept_id INT PRIMARY KEY AUTO_INCREMENT,
    dept_name VARCHAR(50) NOT NULL
);
```

### Description
Stores organizational departments.  
Acts as a parent entity referenced by employees.

---

## 1.3 Employees

```sql
CREATE TABLE employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    full_name VARCHAR(100) NOT NULL,
    role VARCHAR(50),
    dept_id INT,
    salary DECIMAL(10, 2),
    FOREIGN KEY (dept_id) REFERENCES departments(dept_id)
);
```

### Description
Stores employee details and salary information.  
References departments using a foreign key relationship.

---

## 1.4 Projects

```sql
CREATE TABLE projects (
    project_id INT PRIMARY KEY AUTO_INCREMENT,
    project_name VARCHAR(100) NOT NULL,
    budget DECIMAL(15, 2)
);
```

### Description
Stores company projects and allocated budgets.  
Acts as a parent table for employee-project mapping.

---

## 1.5 Payroll

```sql
CREATE TABLE payroll (
    transaction_id INT PRIMARY KEY AUTO_INCREMENT,
    emp_id INT,
    payment_date DATE,
    amount DECIMAL(10, 2),
    FOREIGN KEY (emp_id) REFERENCES employees(id)
);
```

### Description
Maintains payroll transaction records.  
Supports time-based salary tracking.

---

## 1.6 Employee_Projects (Junction Table)

```sql
CREATE TABLE employee_projects (
    emp_id INT,
    project_id INT,
    PRIMARY KEY (emp_id, project_id),
    FOREIGN KEY (emp_id) REFERENCES employees(id),
    FOREIGN KEY (project_id) REFERENCES projects(project_id)
);
```

### Description
Resolves the many-to-many relationship between employees and projects.  
Uses a composite primary key.

---

# 2. Relationship Structure

The schema includes the following relationships:

1. departments (1) —— (N) employees  
2. employees (1) —— (N) payroll  
3. employees (N) —— (M) projects (via employee_projects)

The employee_projects table eliminates many-to-many redundancy and preserves normalization.

---

# 3. Key Design Analysis

## 3.1 Primary Keys
All major entities use AUTO_INCREMENT integer primary keys for:
- Efficient indexing
- Simplified joins
- Uniqueness enforcement

## 3.2 Composite Key
employee_projects uses a composite primary key:
(emp_id, project_id)

This ensures:
- No duplicate employee-project assignments
- Proper mapping integrity

## 3.3 Foreign Keys
Foreign keys enforce referential integrity:

- employees.dept_id → departments.dept_id  
- payroll.emp_id → employees.id  
- employee_projects.emp_id → employees.id  
- employee_projects.project_id → projects.project_id  

---

# 4. Functional Dependency Analysis

dept_id → dept_name  

id → full_name, role, dept_id, salary  

project_id → project_name, budget  

transaction_id → emp_id, payment_date, amount  

(emp_id, project_id) → no non-key attributes  

All tables satisfy full functional dependency on their primary keys.

---

# 5. Normalization Verification

## First Normal Form (1NF)
- All attributes are atomic.
- No repeating groups exist.

## Second Normal Form (2NF)
- No partial dependency exists.
- Only employee_projects uses a composite key, and it has no additional attributes.

## Third Normal Form (3NF)
- No transitive dependency exists.
- Department names are separated from employees.
- Project details are separated from employee records.

The schema satisfies Third Normal Form.

---

# 6. Structural Classification

## Master Tables
- departments
- projects

## Core Table
- employees

## Transactional Table
- payroll

## Associative Table
- employee_projects

---

# 7. Data Integrity Mechanisms

- Primary key enforcement prevents duplicate records.
- Foreign key constraints maintain referential integrity.
- NOT NULL constraint applied on critical attributes.
- Composite key prevents duplicate project allocation.

---

# 8. Query Validation Example

The following query validates relational consistency:

```sql
SELECT e.full_name, d.dept_name, e.role, p.amount AS last_pay
FROM employees e
JOIN departments d ON e.dept_id = d.dept_id
JOIN payroll p ON e.id = p.emp_id;
```

This demonstrates:
- Multi-table join execution
- Referential integrity correctness
- Cross-entity data retrieval

---

# 9. Schema Characteristics

- Relationally consistent
- Supports many-to-many mapping
- Eliminates redundancy
- Maintains transactional history
- Designed for scalability and query efficiency

The implemented schema provides a structured and normalized HR database suitable for academic DBMS evaluation.