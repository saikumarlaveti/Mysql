# MySQL Lesson 18 – UNIQUE, NOT NULL, DEFAULT and CHECK Constraints

## Learning objectives
- Enforce uniqueness with UNIQUE.
- Prevent NULL values with NOT NULL.
- Supply omitted values with DEFAULT.
- Validate values with CHECK.
- Add and remove constraints using ALTER TABLE.

## 1. Constraints
Constraints are rules applied to columns to control which data can be stored. They help protect data quality even when records are inserted outside an application's APIs.

## 2. UNIQUE
UNIQUE prevents duplicate non-NULL values in a column or combination of columns.

```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    username VARCHAR(100),
    email VARCHAR(150) UNIQUE
);
```

A duplicate non-NULL email is rejected.

### Can UNIQUE contain NULL?
Yes. MySQL permits multiple NULL values in a UNIQUE column because NULL values are not considered equal for uniqueness checking.

If a value must be unique and mandatory, use UNIQUE NOT NULL.

A table can have multiple UNIQUE constraints:

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    email VARCHAR(100) UNIQUE,
    phone VARCHAR(15) UNIQUE
);
```

## 3. NOT NULL
NOT NULL prevents a column from storing NULL.

```sql
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100) NOT NULL,
    salary DECIMAL(10,2) NOT NULL
);
```

An insert that supplies NULL for emp_name or salary is rejected.

Remember:
- NULL means missing or unknown.
- `''` is an empty string.
- `0` is numeric zero.

## 4. DEFAULT
DEFAULT supplies a value when an INSERT omits the column or explicitly requests DEFAULT.

```sql
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100) NOT NULL,
    status VARCHAR(20) DEFAULT 'ACTIVE'
);
```

```sql
INSERT INTO employees (emp_id, emp_name)
VALUES (101, 'Sai');
```

The status becomes ACTIVE.

If NULL is explicitly supplied and the column permits NULL, NULL is stored rather than the default.

## 5. CHECK
CHECK requires a condition to be TRUE or UNKNOWN; a row is rejected when the condition is FALSE.

```sql
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100),
    age INT CHECK (age >= 18),
    salary DECIMAL(10,2) CHECK (salary > 0)
);
```

Age 16 and salary -5000 are rejected.

### CHECK and NULL
If a CHECK expression evaluates to UNKNOWN because a value is NULL, the row is not rejected by the CHECK constraint alone.

To require a non-NULL positive price:

```sql
price DECIMAL(10,2) NOT NULL CHECK (price > 0)
```

MySQL enforces CHECK constraints starting with MySQL 8.0.16. Earlier MySQL 8.0 releases parsed but did not enforce them.

## 6. Combining constraints

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE,
    age INT CHECK (age >= 18),
    status VARCHAR(20) DEFAULT 'ACTIVE'
);
```

| Column | Constraint | Purpose |
|---|---|---|
| customer_id | PRIMARY KEY | Unique, non-NULL row identifier |
| customer_name | NOT NULL | Name is mandatory |
| email | UNIQUE | Prevent duplicate non-NULL emails |
| age | CHECK | Age must be at least 18 when supplied |
| status | DEFAULT | Defaults to ACTIVE when omitted |

## 7. Add constraints using ALTER TABLE

### Add UNIQUE
```sql
ALTER TABLE customers
ADD CONSTRAINT uq_customer_email UNIQUE (email);
```

### Add NOT NULL
```sql
ALTER TABLE customers
MODIFY customer_name VARCHAR(100) NOT NULL;
```

### Add DEFAULT
```sql
ALTER TABLE customers
ALTER COLUMN status SET DEFAULT 'ACTIVE';
```

### Add CHECK
```sql
ALTER TABLE customers
ADD CONSTRAINT chk_customer_age CHECK (age >= 18);
```

Inspect existing data first. Existing duplicate, NULL, or invalid values may prevent a constraint from being added.

## 8. Remove constraints

### Drop UNIQUE
A UNIQUE constraint is implemented as a unique index in MySQL. Drop it using its index name:

```sql
ALTER TABLE customers
DROP INDEX uq_customer_email;
```

### Remove DEFAULT
```sql
ALTER TABLE customers
ALTER COLUMN status DROP DEFAULT;
```

### Drop CHECK
```sql
ALTER TABLE customers
DROP CHECK chk_customer_age;
```

### Remove NOT NULL
Use MODIFY with the column's type and other required attributes, but omit NOT NULL:

```sql
ALTER TABLE customers
MODIFY customer_name VARCHAR(100) NULL;
```

## 9. Constraint comparison

| Constraint | Purpose | NULL behavior |
|---|---|---|
| UNIQUE | Prevent duplicate non-NULL values | Multiple NULLs permitted |
| NOT NULL | Prohibit NULL | NULL prohibited |
| DEFAULT | Supply a value when omitted | Depends on column definition |
| CHECK | Enforce a condition | UNKNOWN due to NULL does not fail CHECK |

## 10. HabitFlow example

```sql
CREATE TABLE users (
    user_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    age INT CHECK (age >= 18),
    account_status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE'
);
```

This enforces a required username, unique required email, age rule, and default account status. Application and legal requirements should determine whether an age rule is appropriate for a real product.

## 11. Common mistakes
1. Assuming UNIQUE prohibits NULL.
2. Assuming DEFAULT replaces an explicitly inserted NULL.
3. Assuming CHECK alone prohibits NULL.
4. Forgetting to specify the column in ADD UNIQUE.
5. Using DROP FOREIGN KEY to remove a UNIQUE constraint.
6. Forgetting MySQL CHECK enforcement starts at version 8.0.16.

## 12. Interview questions and answers
**Q1. What is UNIQUE?** It prevents duplicate non-NULL values in a column or column combination.

**Q2. Can a UNIQUE column contain multiple NULL values in MySQL?** Yes.

**Q3. Difference between UNIQUE and PRIMARY KEY?** A primary key uniquely identifies rows and cannot be NULL. UNIQUE prevents duplicate non-NULL values and permits multiple NULLs.

**Q4. What is NOT NULL?** It prevents a column from storing NULL.

**Q5. What is DEFAULT?** It supplies a predefined value when an INSERT omits the column or requests DEFAULT.

**Q6. Does DEFAULT replace an explicitly inserted NULL?** No. If NULL is permitted and explicitly supplied, NULL is stored.

**Q7. What is CHECK?** It enforces a condition on inserted or updated values.

**Q8. Since which MySQL version are CHECK constraints enforced?** MySQL 8.0.16.

**Q9. Can a table have multiple UNIQUE constraints?** Yes.

**Q10. Difference between NULL, zero and empty string?** NULL means missing or unknown; zero is numeric; an empty string has no characters.

## 13. Revision checklist
- [ ] Create a UNIQUE column.
- [ ] Explain multiple NULLs in a UNIQUE column.
- [ ] Use NOT NULL.
- [ ] Use DEFAULT and explain explicit NULL.
- [ ] Use CHECK and explain NULL behavior.
- [ ] Add and remove constraints using ALTER TABLE.
