# Relational Schema & Table Documentation

## 1. Schema Definition

The following relations represent the logical database structure derived from the ER model.  
All tables are implemented using InnoDB to support referential integrity.

---

## 1.1 Departments

```sql
CREATE TABLE Departments (
    department_id INT AUTO_INCREMENT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL,
    location VARCHAR(100),
    UNIQUE (department_name)
) ENGINE=InnoDB;
```

---

## 1.2 Job_Roles

```sql
CREATE TABLE Job_Roles (
    role_id INT AUTO_INCREMENT PRIMARY KEY,
    role_title VARCHAR(100) NOT NULL,
    role_description TEXT,
    UNIQUE (role_title)
) ENGINE=InnoDB;
```

---

## 1.3 Employees

```sql
CREATE TABLE Employees (
    employee_id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    phone VARCHAR(15),
    hire_date DATE NOT NULL,
    department_id INT NOT NULL,
    role_id INT NOT NULL,
    FOREIGN KEY (department_id)
        REFERENCES Departments(department_id)
        ON UPDATE CASCADE
        ON DELETE RESTRICT,
    FOREIGN KEY (role_id)
        REFERENCES Job_Roles(role_id)
        ON UPDATE CASCADE
        ON DELETE RESTRICT
) ENGINE=InnoDB;
```

---

## 1.4 Salaries

```sql
CREATE TABLE Salaries (
    salary_id INT AUTO_INCREMENT PRIMARY KEY,
    employee_id INT NOT NULL,
    basic_salary DECIMAL(10,2) NOT NULL CHECK (basic_salary >= 0),
    bonus DECIMAL(10,2) DEFAULT 0 CHECK (bonus >= 0),
    payment_date DATE NOT NULL,
    FOREIGN KEY (employee_id)
        REFERENCES Employees(employee_id)
        ON UPDATE CASCADE
        ON DELETE RESTRICT
) ENGINE=InnoDB;
```

---

## 1.5 Attendance

```sql
CREATE TABLE Attendance (
    attendance_id INT AUTO_INCREMENT PRIMARY KEY,
    employee_id INT NOT NULL,
    attendance_date DATE NOT NULL,
    status VARCHAR(20) NOT NULL CHECK (status IN ('Present','Absent','Leave')),
    FOREIGN KEY (employee_id)
        REFERENCES Employees(employee_id)
        ON UPDATE CASCADE
        ON DELETE RESTRICT,
    UNIQUE (employee_id, attendance_date)
) ENGINE=InnoDB;
```

---

## 2. Structural Classification of Tables

The schema is organized into three structural layers:

### 2.1 Master Tables
- Departments
- Job_Roles

These contain relatively stable organizational data.

### 2.2 Core Table
- Employees

Acts as the central relational entity connecting master and transactional data.

### 2.3 Transactional Tables
- Salaries
- Attendance

These capture time-dependent operational records.

---

## 3. Key Architecture

### 3.1 Primary Keys
All tables use surrogate integer primary keys with AUTO_INCREMENT for:
- Efficient indexing
- Simplified joins
- Performance optimization

### 3.2 Foreign Keys
Foreign key constraints enforce referential integrity:

- Employees.department_id → Departments.department_id
- Employees.role_id → Job_Roles.role_id
- Salaries.employee_id → Employees.employee_id
- Attendance.employee_id → Employees.employee_id

ON UPDATE CASCADE ensures consistency during key modification.  
ON DELETE RESTRICT prevents accidental loss of dependent records.

---

## 4. Functional Dependency Analysis

The following functional dependencies hold:

department_id → department_name, location  
role_id → role_title, role_description  
employee_id → first_name, last_name, email, phone, hire_date, department_id, role_id  
salary_id → employee_id, basic_salary, bonus, payment_date  
attendance_id → employee_id, attendance_date, status  

All non-key attributes are fully functionally dependent on the primary key of their respective relation.

---

## 5. Normalization Verification

### First Normal Form (1NF)
- All attributes are atomic.
- No repeating groups exist.

### Second Normal Form (2NF)
- No partial dependency (single-column primary keys).

### Third Normal Form (3NF)
- No transitive dependencies.
- Descriptive attributes are separated into independent relations.

The schema satisfies Third Normal Form, eliminating update, insertion, and deletion anomalies.

---

## 6. Integrity Enforcement

### Entity Integrity
Ensured via primary keys.

### Referential Integrity
Maintained through foreign key constraints.

### Domain Integrity
Enforced using:
- Data types
- NOT NULL constraints
- CHECK constraints
- UNIQUE constraints

---

## 7. Indexing Strategy

Primary keys are automatically indexed.

Additional implicit indexes exist for:
- UNIQUE(email)
- UNIQUE(department_name)
- UNIQUE(role_title)
- UNIQUE(employee_id, attendance_date)

Recommended additional indexes for analytical performance:

```sql
CREATE INDEX idx_employee_department ON Employees(department_id);
CREATE INDEX idx_salary_employee ON Salaries(employee_id);
CREATE INDEX idx_attendance_employee ON Attendance(employee_id);
```

These indexes improve performance of JOIN and GROUP BY operations.

---

## 8. Schema Characteristics

- Modular relational structure
- Clear separation of master and transactional data
- Strong referential integrity
- Scalable architecture for future HR modules
- Query-optimized design

The schema provides a stable and extensible foundation for HR data management and analytical processing.