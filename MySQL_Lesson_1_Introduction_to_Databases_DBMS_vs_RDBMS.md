# MySQL Lesson 1 — Introduction to Databases, DBMS vs RDBMS

## 1. Learning objectives
By the end of this lesson, you should be able to:
- Explain what data and a database are.
- Describe why applications use databases.
- Explain DBMS and RDBMS.
- Compare DBMS and RDBMS.
- Identify tables, rows, columns, and relationships.

## 2. What is data?
Data is a collection of raw facts. Examples include a person's name, age, email address, product price, or order date.

A single fact may have limited meaning. When facts are organized and interpreted, they become useful information.

## 3. What is a database?
A database is an organized collection of related data that can be stored, retrieved, changed, and managed.

For example, a college database might store:
- Student details
- Course details
- Faculty details
- Student course registrations
- Examination results

A database helps an application keep information available after the application is closed or restarted.

## 4. Why do applications need databases?
Without a database, an application might try to keep important information in temporary memory or ordinary files. This can become difficult when many users need to read and update the same information.

Databases help with:
1. Persistent storage — data remains available after an application restarts.
2. Querying — retrieve only the information required.
3. Updates — insert, modify, and delete records.
4. Concurrent access — support multiple users and application requests.
5. Security — control who can access or change data.
6. Integrity — apply rules that help keep data correct.
7. Backup and recovery — help restore data after failures.

## 5. What is a DBMS?
A Database Management System (DBMS) is software used to create, store, retrieve, update, and manage databases.

The DBMS acts as an interface between users or applications and the stored data.

Examples include MySQL, PostgreSQL, Oracle Database, Microsoft SQL Server, and SQLite.

## 6. What is an RDBMS?
A Relational Database Management System (RDBMS) is a type of DBMS that organizes data mainly into tables consisting of rows and columns. Tables can be related through keys.

Example: a `customers` table can be related to an `orders` table using a customer identifier.

### Example: customers table

| customer_id | customer_name | city |
|---:|---|---|
| 1 | Sai | Hyderabad |
| 2 | Ravi | Chennai |
| 3 | Priya | Bengaluru |

### Example: orders table

| order_id | customer_id | amount |
|---:|---:|---:|
| 101 | 1 | 1500 |
| 102 | 2 | 2500 |
| 103 | 1 | 900 |

Here, `customer_id` connects an order to its customer. This relationship helps avoid repeatedly storing all customer details in every order row.

## 7. DBMS vs RDBMS

| DBMS | RDBMS |
|---|---|
| General software for managing databases | A relational type of DBMS |
| Data organization depends on the DBMS | Data is organized primarily into tables |
| Relationships may not be represented through relational keys | Tables can be related using keys |
| Relational constraints are not a defining requirement of every DBMS | Supports relational constraints such as primary and foreign keys |
| Examples include file-oriented and other database systems | Examples include MySQL, PostgreSQL, Oracle, and SQL Server |

Important: An RDBMS is a DBMS. The terms are related, but they are not interchangeable in every context.

## 8. Basic relational database terminology

- **Table:** A structure that stores related records, such as `employees`.
- **Row / Record:** One complete entry in a table.
- **Column / Field:** One attribute, such as `employee_name`.
- **Primary key:** A column or set of columns that uniquely identifies a row.
- **Foreign key:** A column or set of columns that references a key in another table.
- **Schema:** The logical structure of a database, including tables and their definitions.
- **Query:** A request to retrieve or modify data.

## 9. Where MySQL fits
MySQL is an RDBMS. Applications can send SQL statements to a MySQL server to create database structures and work with stored records.

A typical Java backend flow is:

`Java / Spring Boot application → JDBC or JPA → MySQL server → database tables`

The application sends a request, the database processes it, and the result is returned to the application.

## 10. Common misunderstandings
- A database and a DBMS are not the same thing. A database is the organized data; a DBMS is the software that manages it.
- SQL is a language, not a database.
- MySQL is a database management system, not the SQL language itself.
- A table is one part of a relational database; a database can contain many tables.

## 11. Interview questions with answers

**Q1. What is a database?**  
A database is an organized collection of related data that can be stored, retrieved, and managed.

**Q2. What is a DBMS?**  
A DBMS is software that allows users and applications to create, access, update, and manage databases.

**Q3. What is an RDBMS?**  
An RDBMS is a DBMS that organizes data into related tables made up of rows and columns.

**Q4. Is MySQL a DBMS or RDBMS?**  
MySQL is an RDBMS because it stores relational data in tables and supports relationships and relational constraints.

**Q5. What is the difference between a row and a column?**  
A row represents one record. A column represents one attribute shared by records in the table.

**Q6. What is a relationship between tables?**  
It is an association between records in different tables, commonly represented using primary-key and foreign-key columns.

**Q7. What is SQL?**  
SQL (Structured Query Language) is a language used to define, query, and manipulate data in relational database systems.

## 12. Lesson completion checklist
- [ ] I can explain data and databases.
- [ ] I can explain why applications use databases.
- [ ] I can define DBMS and RDBMS.
- [ ] I can compare DBMS and RDBMS.
- [ ] I understand tables, rows, columns, primary keys, and foreign keys.
