# HR Management System – Technical Documentation

## Quick Navigation

| Section | Description |
|--------|-------------|
| [System Overview](#system-overview) | High level explanation of the system architecture |
| [Database Architecture](#database-architecture) | Schema structure and entity design |
| [Entity Relationships](#entity-relationships) | Relationships between core entities |
| [Table Documentation](#table-documentation) | Detailed table definitions |
| [SQL Queries](#sql-queries) | Example queries and database operations |
| [System Limitations](#system-limitations) | Current constraints of the system |
| [ES Modules & Vite Assignment](#es-modules--vite-assignment) | Documentation of the assignment using ES Modules and the Vite framework |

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

## How to Read This Documentation

The documentation is organized to follow the logical progression of database design.

1. **System Overview** introduces the main entities represented in the system.  
2. **Database Architecture** describes how the system is structured at the schema level.  
3. **Entity Relationships** explains how entities interact with each other.  
4. **Table Documentation** provides detailed descriptions of each table and its attributes.  
5. **SQL Queries** demonstrates how information can be retrieved from the database.  
6. **System Limitations** outlines constraints and simplifications made in the current design.

Readers can navigate through the documentation sequentially or jump directly to sections using the navigation table above.

---

## Scope of the System

The database models a simplified HR environment with the following scope:

- Employees belong to organizational departments  
- Departments represent structural divisions within the company  
- Projects represent tasks or initiatives employees may participate in  

The system focuses strictly on **data organization and relational structure**, without implementing application-level functionality such as payroll systems, authentication, or scheduling tools.

---