# MySQL Lesson 5 — Creating Databases and Tables (DDL)

## 1. Learning objectives
By the end of this lesson, you should be able to:
- Explain DDL.
- Create and select a database.
- Create a table with columns and data types.
- Inspect databases and tables.
- Understand basic constraints used in table definitions.

## 2. What is DDL?
DDL stands for Data Definition Language. DDL statements define or change database structures such as databases and tables.

Common DDL statements include:
- `CREATE`
- `ALTER`
- `DROP`
- `TRUNCATE`
- `RENAME`

This lesson focuses on creating databases and tables. The remaining structure-changing statements are covered in Lesson 6.

## 3. Create a database

```sql
CREATE DATABASE company_db;
```

This creates a database named `company_db`, provided a database with that name does not already exist and you have permission.

To avoid an error if it already exists:

```sql
CREATE DATABASE IF NOT EXISTS company_db;
```

## 4. Display databases

```sql
SHOW DATABASES;
```

This lists databases visible to your account.

## 5. Select a database

```sql
USE company_db;
```

After this statement, unqualified table names in the session are resolved in the selected database unless another database is specified.

## 6. Create a table

```sql
CREATE TABLE employees (
    emp_id INT,
    emp_name VARCHAR(100),
    department VARCHAR(50),
    salary DECIMAL(10,2),
    joining_date DATE
);
```

Explanation:
- `CREATE TABLE employees` creates a table named `employees`.
- `emp_id INT` defines an integer column.
- `emp_name VARCHAR(100)` defines a variable-length string column.
- `department VARCHAR(50)` defines a department column.
- `salary DECIMAL(10,2)` defines an exact decimal column.
- `joining_date DATE` stores a date.

## 7. Inspect table structure

```sql
DESCRIBE employees;
```

or:

```sql
DESC employees;
```

This displays the table's columns, types, nullability, key information, defaults, and other details.

To see the SQL definition used to create the table:

```sql
SHOW CREATE TABLE employees;
```

## 8. Create a table with basic constraints

```sql
CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL UNIQUE
);
```

This introduces three constraints:
- `PRIMARY KEY` identifies each row uniquely and does not allow NULL.
- `NOT NULL` requires a value.
- `UNIQUE` prevents duplicate values in the constrained column or column combination.

Keys and constraints are studied in more detail in later roadmap lessons.

## 9. Create a table with AUTO_INCREMENT

```sql
CREATE TABLE employee_records (
    emp_id INT AUTO_INCREMENT PRIMARY KEY,
    emp_name VARCHAR(100) NOT NULL,
    salary DECIMAL(10,2)
);
```

`AUTO_INCREMENT` asks MySQL to generate a new numeric value when a row is inserted without an explicit value for that column. The column must be indexed, commonly as a primary key.

## 10. Create related tables (introduction)

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(100) NOT NULL
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    order_amount DECIMAL(10,2),
    CONSTRAINT fk_orders_customer
        FOREIGN KEY (customer_id)
        REFERENCES customers(customer_id)
);
```

The foreign key connects each order to a customer. This example uses InnoDB by default in modern MySQL installations. Foreign-key design and referential actions are covered in Lesson 17.

## 11. Practical workflow

```sql
CREATE DATABASE IF NOT EXISTS company_db;
USE company_db;

CREATE TABLE IF NOT EXISTS employees (
    emp_id INT AUTO_INCREMENT PRIMARY KEY,
    emp_name VARCHAR(100) NOT NULL,
    department VARCHAR(50),
    salary DECIMAL(10,2),
    joining_date DATE
);

SHOW TABLES;
DESCRIBE employees;
```

`SHOW TABLES` lists tables in the selected database.

## 12. Common mistakes
- Forgetting to select the database before creating a table.
- Misspelling a database or table name.
- Omitting commas between column definitions.
- Using a data type that does not fit the data.
- Assuming `CREATE TABLE IF NOT EXISTS` changes an existing table. It does not; it simply avoids creating it again.
- Forgetting that constraints affect which values can be inserted.

## 13. Interview questions with answers

**Q1. What is DDL?**  
DDL is Data Definition Language. It is used to create and modify database structures.

**Q2. Name common DDL commands.**  
`CREATE`, `ALTER`, `DROP`, `TRUNCATE`, and `RENAME`.

**Q3. How do you create a database?**  
Use `CREATE DATABASE database_name;`.

**Q4. How do you select a database?**  
Use `USE database_name;`.

**Q5. How do you see the tables in the selected database?**  
Run `SHOW TABLES;`.

**Q6. How do you inspect a table's columns and data types?**  
Run `DESCRIBE table_name;` or `DESC table_name;`.

**Q7. What does IF NOT EXISTS do in CREATE TABLE?**  
It prevents an error when a table with that name already exists. It does not modify the existing table's structure.

**Q8. What is a primary key?**  
A primary key uniquely identifies each row in a table and cannot contain NULL values.

## 14. Lesson completion checklist
- [ ] I can create a database.
- [ ] I can select a database using `USE`.
- [ ] I can create a table with appropriate data types.
- [ ] I can inspect a table using `DESCRIBE`.
- [ ] I understand the purpose of basic constraints.
