# HR Management System – Technical Documentation

## Quick Navigation

| Section | Description |
|--------|-------------|
| [System Overview](#system-overview) | Introduces the purpose and structure of the HR Management System, outlining the main entities such as employees, departments, and projects and how they conceptually represent organizational data. |
| [Database Architecture](#database-architecture) | Describes the relational schema design used in the system, including how entities are translated into tables and how foreign keys enforce relationships between different components of the database. |
| [Entity Relationships](#entity-relationships) | Explains the relationships between core entities, including one-to-many and many-to-many relationships, and how these connections reflect real organizational interactions between employees, departments, and projects. |
| [Table Documentation](#table-documentation) | Provides detailed documentation for each table in the database, including attributes, primary keys, foreign keys, and the role each table plays within the overall schema design. |
| [SQL Queries](#sql-queries) | Demonstrates how the database can be queried using SQL, including example queries for retrieving employee information, department data, and project assignments from the relational schema. |
| [System Limitations](#system-limitations) | Discusses design constraints and simplifications made in the system, highlighting areas where the current implementation does not cover real-world HR features such as payroll, authentication, or employee tracking. |
| [ES Modules & Vite Assignment](#es-modules--vite-assignment) | Documents the assignment demonstrating modern JavaScript development using ES Modules and the Vite framework, explaining how modular code structure and development tooling were used in the project. |

---

## Purpose of This Documentation

This wiki provides the **technical documentation for the HR Management System database design**.

The goal of the project is to model a simplified organizational structure using a relational database.  
The documentation focuses on explaining how different components of the system are represented within the database and how they interact through defined relationships.

Rather than describing application behavior, this documentation focuses specifically on the **data model and its implementation**.

---

## Concepts Demonstrated

This project illustrates several core database design concepts:

- Relational data modeling  
- Entity and relationship representation  
- Primary and foreign key constraints  
- Many-to-many relationship mapping using junction tables  
- Structured SQL querying for data retrieval  

These concepts are demonstrated through the design of a database that manages employees, departments, and projects within an organization.

---

## Scope of the System

The database models a simplified HR environment with the following scope:

- Employees belong to organizational departments  
- Departments represent structural divisions within the company  
- Projects represent tasks or initiatives employees may participate in  

The system focuses strictly on **data organization and relational structure**, without implementing application-level functionality such as payroll systems, authentication, or scheduling tools.

---