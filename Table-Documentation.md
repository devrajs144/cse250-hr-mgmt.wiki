# Table Documentation

## 1. Relational Schema Definition

```sql
CREATE TABLE departments (
    dept_id INT PRIMARY KEY AUTO_INCREMENT,
    dept_name VARCHAR(50) NOT NULL
);

CREATE TABLE employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    full_name VARCHAR(100) NOT NULL,
    role VARCHAR(50),
    dept_id INT,
    salary DECIMAL(10, 2),
    FOREIGN KEY (dept_id) REFERENCES departments(dept_id)
);

CREATE TABLE projects (
    project_id INT PRIMARY KEY AUTO_INCREMENT,
    project_name VARCHAR(100) NOT NULL,
    budget DECIMAL(15, 2)
);

CREATE TABLE payroll (
    transaction_id INT PRIMARY KEY AUTO_INCREMENT,
    emp_id INT,
    payment_date DATE,
    amount DECIMAL(10, 2),
    FOREIGN KEY (emp_id) REFERENCES employees(id)
);

CREATE TABLE employee_projects (
    emp_id INT,
    project_id INT,
    PRIMARY KEY (emp_id, project_id),
    FOREIGN KEY (emp_id) REFERENCES employees(id),
    FOREIGN KEY (project_id) REFERENCES projects(project_id)
);
```

---

## 2. Structural Analysis of Tables

### 2.1 Master Tables
- departments
- projects

These store relatively stable organizational information.

### 2.2 Core Table
- employees

Acts as the primary integration point for structural and transactional data.

### 2.3 Transactional Table
- payroll

Captures salary disbursement over time.

### 2.4 Associative Table
- employee_projects

Resolves many-to-many relationship without redundancy.

---

## 3. Functional Dependencies

dept_id → dept_name  

id → full_name, role, dept_id, salary  

project_id → project_name, budget  

transaction_id → emp_id, payment_date, amount  

(emp_id, project_id) → (no non-key attributes)

Each non-key attribute is fully functionally dependent on its respective primary key.

---

## 4. Normalization Proof

### First Normal Form (1NF)
- All attributes contain atomic values.
- No repeating columns exist.

### Second Normal Form (2NF)
- No table contains partial dependency.
- The composite key table (employee_projects) contains no non-key attributes.

### Third Normal Form (3NF)
- No transitive dependencies.
- Department names are separated from employees.
- Project budgets are stored independently.

The schema satisfies 3NF and minimizes redundancy.

---

## 5. Referential Integrity

Foreign keys ensure:

- Employees cannot reference non-existent departments.
- Payroll records cannot reference invalid employees.
- Employee-project mappings must reference valid entities.

This maintains logical consistency across the database.