# Constraints, Testing & Design Decisions

## 1. Integrity Constraints

### 1.1 Entity Integrity
Each table uses a primary key to uniquely identify records.

### 1.2 Referential Integrity
Foreign key constraints enforce valid cross-table relationships:

- employees.dept_id → departments.dept_id
- payroll.emp_id → employees.id
- employee_projects.emp_id → employees.id
- employee_projects.project_id → projects.project_id

### 1.3 Domain Integrity
Enforced through:
- Data types (INT, VARCHAR, DECIMAL, DATE)
- NOT NULL constraints
- Composite primary keys

---

## 2. Major Design Decisions

### 2.1 Separation of Payroll from Employees
Although base salary exists in employees, payroll records were separated to:

- Maintain historical payment tracking
- Enable time-based salary analysis
- Avoid overwriting previous payment data

### 2.2 Implementation of Associative Entity
The employee_projects table was introduced to:

- Accurately model many-to-many relationships
- Prevent redundant project columns
- Maintain normalization

### 2.3 Use of Surrogate Keys
AUTO_INCREMENT integer keys were chosen for:

- Simplicity
- Efficient indexing
- Faster join operations

---

## 3. Testing Strategy

### 3.1 Constraint Testing
- Attempted insertion with invalid foreign keys (rejected).
- Verified composite key prevents duplicate project assignments.

### 3.2 Join Testing
Multi-table joins were executed to confirm relational consistency.

```sql
SELECT e.full_name, d.dept_name, e.role, p.amount AS last_pay
FROM employees e
JOIN departments d ON e.dept_id = d.dept_id
JOIN payroll p ON e.id = p.emp_id;
```

### 3.3 Data Validation
- SELECT queries executed on all tables.
- Verified correct row counts.
- Confirmed relationship integrity.

---

## 4. Observations

- Referential integrity maintained successfully.
- No redundancy detected.
- Many-to-many mapping operates correctly.
- Query outputs are logically consistent.

The database design demonstrates proper relational modeling and constraint enforcement in a structured HR environment.