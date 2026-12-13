# MySQL Lesson 17 – Foreign Key and Referential Actions (CASCADE, SET NULL)

## Learning objectives
- Understand foreign keys and parent/child tables.
- Enforce referential integrity.
- Use CASCADE, SET NULL, RESTRICT, and NO ACTION.
- Add and drop foreign-key constraints.

## 1. Foreign key
A foreign key is a column or group of columns in a child table that references an eligible key in a parent table. It helps maintain valid relationships between records.

Example:
- `departments.department_id` is the parent primary key.
- `employees.department_id` is the child foreign key.

## 2. Create parent and child tables

```sql
CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL
);

CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100),
    department_id INT,
    CONSTRAINT fk_employee_department
        FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
);
```

The parent table must exist before creating this child-table relationship.

## 3. Referential integrity
A non-NULL foreign-key value must refer to a valid parent key. MySQL rejects child rows that reference nonexistent parent rows.

If department IDs 1, 2, and 3 exist, this insert fails:

```sql
INSERT INTO employees VALUES (104, 'Kiran', 10);
```

Department 10 does not exist.

## 4. ON DELETE CASCADE
When a parent row is deleted, matching child rows are automatically deleted.

```sql
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100),
    department_id INT,
    CONSTRAINT fk_employee_department
        FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
        ON DELETE CASCADE
);
```

Deleting department 1 also deletes employees referencing department 1. Use CASCADE carefully.

## 5. ON DELETE SET NULL
When a parent row is deleted, matching child foreign-key values are set to NULL. Child rows remain.

```sql
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100),
    department_id INT NULL,
    CONSTRAINT fk_employee_department
        FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
        ON DELETE SET NULL
);
```

The child foreign-key column must permit NULL.

## 6. ON UPDATE CASCADE
When a referenced parent key is updated, matching child foreign-key values are updated too.

```sql
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100),
    department_id INT,
    FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
        ON UPDATE CASCADE
);
```

## 7. RESTRICT and NO ACTION
- RESTRICT prevents deleting or updating a referenced parent key while matching child rows exist.
- In MySQL InnoDB, NO ACTION behaves like RESTRICT and is checked immediately.

## 8. Referential actions compared

| Action | Parent operation | Child-table result |
|---|---|---|
| CASCADE | DELETE | Matching child rows are deleted |
| SET NULL | DELETE | Matching child foreign keys become NULL |
| CASCADE | UPDATE referenced key | Matching child foreign keys are updated |
| RESTRICT | DELETE/UPDATE | Parent operation is rejected if referenced |
| NO ACTION | DELETE/UPDATE | In InnoDB, behaves like RESTRICT |

## 9. Add a foreign key with ALTER TABLE
If the child column already exists:

```sql
ALTER TABLE orders
ADD CONSTRAINT fk_orders_customer
FOREIGN KEY (customer_id)
REFERENCES customers(customer_id)
ON DELETE CASCADE;
```

If it does not exist, add it first:

```sql
ALTER TABLE orders
ADD COLUMN customer_id INT;
```

Existing values must satisfy the relationship before adding the constraint.

## 10. Drop a foreign key

```sql
ALTER TABLE orders
DROP FOREIGN KEY fk_orders_customer;
```

This removes the constraint, not the column or its data.

## 11. HabitFlow example

```sql
CREATE TABLE users (
    user_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100) NOT NULL
);

CREATE TABLE habits (
    habit_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    habit_name VARCHAR(150) NOT NULL,
    user_id BIGINT NOT NULL,
    CONSTRAINT fk_habit_user
        FOREIGN KEY (user_id)
        REFERENCES users(user_id)
        ON DELETE CASCADE
);
```

Deleting a user also deletes that user's habits. Decide deliberately whether this is suitable for retention requirements; soft deletion may be preferable when records must be retained.

## 12. Implementation notes
- InnoDB enforces foreign-key constraints.
- Referencing and referenced columns must have compatible definitions.
- Referenced columns must be indexed; a primary key or UNIQUE key is the usual parent target.
- SET NULL requires nullable child foreign-key columns.
- In MySQL, foreign-key constraint names must be unique within the database schema.

## 13. Common mistakes
1. Forgetting to declare the child column.
2. Omitting FOREIGN KEY.
3. Writing REFERENCE instead of REFERENCES.
4. Using SET NULL on a NOT NULL column.
5. Forgetting ALTER TABLE when adding or dropping a constraint.
6. Using CASCADE without considering its deletion impact.

## 14. Interview questions and answers
**Q1. What is a foreign key?** A child-table column or group of columns that references an eligible key in a parent table.

**Q2. What is referential integrity?** It ensures child references point to valid parent records.

**Q3. What is ON DELETE CASCADE?** It deletes matching child rows when the parent row is deleted.

**Q4. What is ON DELETE SET NULL?** It sets matching child foreign-key values to NULL when the parent row is deleted.

**Q5. What is ON UPDATE CASCADE?** It propagates a referenced parent-key update to matching child foreign-key values.

**Q6. Can a foreign key contain NULL?** Yes, if the child column permits NULL.

**Q7. Can a table have multiple foreign keys?** Yes.

**Q8. What happens when a referenced parent row is deleted without a cascading action?** In InnoDB, the deletion is rejected by the default restrictive behavior.

## 15. Revision checklist
- [ ] Create parent and child tables.
- [ ] Explain referential integrity.
- [ ] Use ON DELETE CASCADE.
- [ ] Use ON DELETE SET NULL.
- [ ] Use ON UPDATE CASCADE.
- [ ] Explain RESTRICT and NO ACTION.
- [ ] Add and drop a foreign key with ALTER TABLE.
