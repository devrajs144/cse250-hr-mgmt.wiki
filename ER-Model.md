# ER Model

## 1. Conceptual Modeling Strategy

The ER model was constructed using a top-down approach:

1. Identification of core organizational entities.
2. Separation of master data and transactional data.
3. Elimination of multi-valued attributes.
4. Resolution of many-to-many relationships.

---

## 2. Entity Classification

Entities are categorized into:

### A. Master Entities
- Department
- Job_Role

These define static organizational structures.

### B. Core Entity
- Employee

Acts as the central integration entity.

### C. Transactional Entities
- Salary
- Attendance

These capture time-dependent records.

---

## 3. Cardinality Analysis

- Department (1) —— (N) Employee  
- Job_Role (1) —— (N) Employee  
- Employee (1) —— (N) Salary  
- Employee (1) —— (N) Attendance  

No many-to-many relationships exist after normalization.

---

## 4. Participation Constraints

- Employee has total participation in Department.
- Employee has total participation in Job_Role.
- Salary and Attendance have total participation in Employee.
- Department and Job_Role have partial participation.

---

## 5. Weak vs Strong Entities

All entities are strong entities since:

- Each has its own primary key.
- No composite key dependency exists.
- No identifying relationships are required.

---

## 6. ER Design Justification

- Transactional entities were separated to prevent repeating groups.
- Surrogate keys were used to simplify referencing.
- Attribute sets were kept atomic to satisfy 1NF.