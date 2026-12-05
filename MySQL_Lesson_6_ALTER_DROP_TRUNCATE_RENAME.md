# MySQL Lesson 6 — ALTER, DROP, TRUNCATE, RENAME

## 1. Learning objectives
By the end of this lesson, you should be able to:
- Explain how ALTER changes a table definition.
- Add, modify, and remove columns.
- Explain the difference between DROP and TRUNCATE.
- Rename a table.
- Choose the appropriate statement for a schema-management task.

## 2. Prepare a practice table

```sql
CREATE DATABASE IF NOT EXISTS company_db;
USE company_db;

CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100),
    department VARCHAR(50),
    salary DECIMAL(10,2)
);
```

The examples below assume this table exists. Run each destructive example carefully and use a practice database.

## 3. ALTER TABLE
`ALTER TABLE` changes the structure of an existing table.

### Add a column

```sql
ALTER TABLE employees
ADD COLUMN email VARCHAR(150);
```

This adds an `email` column.

### Add more than one column

```sql
ALTER TABLE employees
ADD COLUMN age INT,
ADD COLUMN joining_date DATE;
```

### Modify a column's definition

```sql
ALTER TABLE employees
MODIFY COLUMN emp_name VARCHAR(150);
```

This changes the declared maximum length of `emp_name`.

Be careful: changing a column type or definition can affect existing data. Check for truncation or conversion before applying changes to important databases.

### Rename a column
In MySQL versions that support it, use:

```sql
ALTER TABLE employees
RENAME COLUMN email TO email_address;
```

### Drop a column

```sql
ALTER TABLE employees
DROP COLUMN age;
```

This removes the column and its stored values. It is a destructive schema change.

## 4. DROP TABLE
`DROP TABLE` removes the table definition and its data.

```sql
DROP TABLE employees;
```

To avoid an error if the table does not exist:

```sql
DROP TABLE IF EXISTS employees;
```

After a successful DROP, the table no longer exists.

## 5. TRUNCATE TABLE
`TRUNCATE TABLE` removes all rows from a table while keeping the table structure.

```sql
TRUNCATE TABLE employees;
```

After truncation:
- The table still exists.
- Its columns and indexes remain.
- All rows are removed.
- In MySQL, `TRUNCATE TABLE` is a DDL operation and causes an implicit commit; it is not equivalent to a row-by-row `DELETE`.

For an InnoDB table, truncation typically resets the AUTO_INCREMENT counter. Check the behavior and restrictions for your table and MySQL version.

## 6. RENAME TABLE
`RENAME TABLE` changes a table's name.

```sql
RENAME TABLE employees TO staff;
```

The table is now named `staff`.

You can also rename with ALTER:

```sql
ALTER TABLE staff
RENAME TO employees;
```

Use the form supported by your MySQL version and task.

## 7. ALTER vs DROP vs TRUNCATE vs RENAME

| Command | Main purpose | Table remains? | Rows remain? |
|---|---|---|---|
| `ALTER TABLE` | Change table structure | Yes | Existing rows generally remain, subject to the change |
| `DROP TABLE` | Remove the table | No | No |
| `TRUNCATE TABLE` | Remove all rows | Yes | No |
| `RENAME TABLE` | Change table name | Yes, under new name | Yes |

## 8. TRUNCATE vs DELETE
These statements can both remove rows, but they are not the same.

| `TRUNCATE TABLE` | `DELETE` |
|---|---|
| Removes all rows; no WHERE clause | Can remove selected rows with WHERE |
| DDL operation in MySQL | DML statement |
| Causes an implicit commit | Transaction behavior depends on the storage engine and transaction context |
| Typically resets AUTO_INCREMENT for InnoDB | Does not normally reset AUTO_INCREMENT |
| Does not fire DELETE triggers | Fires DELETE triggers for deleted rows |

Example deleting selected rows:

```sql
DELETE FROM employees
WHERE department = 'HR';
```

Example deleting all rows with DELETE:

```sql
DELETE FROM employees;
```

Use `DELETE` when you need row-level filtering or trigger behavior. Use `TRUNCATE` when you intentionally want to empty the whole table and its restrictions are acceptable.

## 9. DROP vs TRUNCATE
- `DROP TABLE employees;` removes the table itself.
- `TRUNCATE TABLE employees;` keeps the table but removes all its rows.

If you need the table structure again after DROP, you must create it again.

## 10. Safe working habits
Before running a destructive statement:
1. Confirm the selected database using `SELECT DATABASE();`.
2. Confirm the table name using `SHOW TABLES;`.
3. Inspect the table using `DESCRIBE table_name;`.
4. Check whether the data needs a backup.
5. Run the command only after confirming the target.

Never test DROP or TRUNCATE on production data without an approved backup and change process.

## 11. Practice examples

```sql
-- Add a phone column
ALTER TABLE employees
ADD COLUMN phone VARCHAR(20);

-- Change the phone column definition
ALTER TABLE employees
MODIFY COLUMN phone VARCHAR(30);

-- Rename the phone column
ALTER TABLE employees
RENAME COLUMN phone TO phone_number;

-- Remove the column
ALTER TABLE employees
DROP COLUMN phone_number;
```

To practise TRUNCATE and DROP, create a separate temporary table rather than using a table containing important data.

## 12. Interview questions with answers

**Q1. What is ALTER TABLE used for?**  
It changes the definition of an existing table, such as adding, modifying, renaming, or dropping columns.

**Q2. What is the difference between DROP and TRUNCATE?**  
DROP removes the table itself. TRUNCATE removes all rows but keeps the table structure.

**Q3. Does TRUNCATE remove the table structure?**  
No. The table definition remains.

**Q4. Can TRUNCATE use a WHERE clause?**  
No. TRUNCATE empties the whole table. Use DELETE with WHERE to remove selected rows.

**Q5. Is TRUNCATE a DDL or DML statement in MySQL?**  
TRUNCATE TABLE is classified as DDL in MySQL.

**Q6. Does DELETE support selective row removal?**  
Yes. A WHERE clause can specify which rows should be deleted.

**Q7. What does RENAME TABLE do?**  
It changes a table's name without intentionally removing its rows.

**Q8. What should you check before running DROP or TRUNCATE?**  
Verify the database and table, understand the impact, and ensure required data is backed up.

## 13. Lesson completion checklist
- [ ] I can add a column using ALTER TABLE.
- [ ] I can modify and rename a column.
- [ ] I can drop a column.
- [ ] I understand DROP TABLE.
- [ ] I understand TRUNCATE TABLE.
- [ ] I can compare TRUNCATE and DELETE.
- [ ] I can rename a table.
