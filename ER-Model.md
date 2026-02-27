# ER Model

## 1. Conceptual Modeling Approach

The ER model was designed using a structured conceptual modeling process:

1. Identification of core business entities.
2. Classification of master and transactional entities.
3. Elimination of multi-valued attributes.
4. Resolution of many-to-many relationships using associative entities.

---

## 2. Entities and Their Roles

### 2.1 Departments
Represents organizational units within the company.

Attributes:
- dept_id (Primary Key)
- dept_name

Relationship:
One department can have multiple employees.

---

### 2.2 Employees
Represents individual employees within the organization.

Attributes:
- id (Primary Key)
- full_name
- role
- salary
- dept_id (Foreign Key)

Employees serve as the central entity connecting departments, payroll, and projects.

---

### 2.3 Projects
Represents organizational initiatives or assignments.

Attributes:
- project_id (Primary Key)
- project_name
- budget

Projects participate in a many-to-many relationship with employees.

---

### 2.4 Payroll
Represents salary payment transactions over time.

Attributes:
- transaction_id (Primary Key)
- emp_id (Foreign Key)
- payment_date
- amount

This entity captures time-dependent financial records.

---

### 2.5 Employee_Projects (Associative Entity)

Resolves the many-to-many relationship between employees and projects.

Composite Primary Key:
(emp_id, project_id)

This ensures:
- No duplicate assignments
- Accurate relationship mapping

---

## 3. Relationship Analysis

Departments (1) —— (N) Employees  
Employees (1) —— (N) Payroll  
Employees (N) —— (M) Projects  

All relationships are implemented via foreign keys.

---

## 4. Participation Constraints

- Employees have total participation in Departments.
- Payroll has total participation in Employees.
- Employee_Projects has total participation in both Employees and Projects.
- Departments and Projects have partial participation.

---

## 5. ER Model Characteristics

- All entities are strong entities.
- Surrogate keys are used for simplicity.
- No weak entities exist.
- All relationships are non-identifying except the associative entity.