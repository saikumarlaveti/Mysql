# MySQL Lesson 24 – FULL OUTER JOIN (MySQL Emulation)

## Lesson overview

**Topic:** FULL OUTER JOIN and how to emulate it in MySQL  
**Database version context:** MySQL 8.0

### Learning objectives

1. Explain what a FULL OUTER JOIN returns.
2. Understand why MySQL does not directly support `FULL OUTER JOIN`.
3. Emulate it using `LEFT JOIN`, `RIGHT JOIN`, and `UNION`.
4. Explain `UNION` versus `UNION ALL`.
5. Find unmatched records from either table using `IS NULL`.
6. Choose a non-NULL primary key to identify unmatched rows safely.

---

## 1. What is FULL OUTER JOIN?

A FULL OUTER JOIN returns every row from both tables. Matching rows are combined; when a row has no match on the other side, the missing side's columns contain `NULL`.

### Example tables

**employees**

| employee_id | employee_name | department_id |
|---:|---|---:|
| 1 | Sai | 10 |
| 2 | Rahul | 20 |
| 3 | Priya | 30 |
| 4 | David | NULL |

**departments**

| department_id | department_name |
|---:|---|
| 10 | IT |
| 20 | HR |
| 40 | Finance |
| 50 | Marketing |

A FULL OUTER JOIN-style result includes all employees and all departments:

| employee_name | department_name |
|---|---|
| Sai | IT |
| Rahul | HR |
| Priya | NULL |
| David | NULL |
| NULL | Finance |
| NULL | Marketing |

The order is not guaranteed unless you use `ORDER BY`.

---

## 2. Does MySQL support FULL OUTER JOIN?

MySQL 8.0 does **not** directly support the `FULL OUTER JOIN` syntax.

This is not valid MySQL syntax:

```sql
SELECT
    e.employee_name,
    d.department_name
FROM employees e
FULL OUTER JOIN departments d
    ON e.department_id = d.department_id;
```

Instead, emulate the result using a `LEFT JOIN` and a `RIGHT JOIN`.

---

## 3. Emulating FULL OUTER JOIN with UNION

### Step 1: LEFT JOIN

```sql
SELECT
    e.employee_name,
    d.department_name
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id;
```

A LEFT JOIN keeps every employee and adds department details when a match exists.

### Step 2: RIGHT JOIN

```sql
SELECT
    e.employee_name,
    d.department_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.department_id;
```

A RIGHT JOIN keeps every department and adds employee details when a match exists.

### Step 3: Combine both with UNION

```sql
SELECT
    e.employee_name,
    d.department_name
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id

UNION

SELECT
    e.employee_name,
    d.department_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.department_id;
```

How it works:

1. The first SELECT returns every employee and any matching department.
2. The second SELECT returns every department and any matching employee.
3. `UNION` combines the results and removes duplicate result rows.

---

## 4. UNION vs UNION ALL

Both operators combine results from SELECT statements, but they handle duplicates differently.

### UNION

`UNION` removes duplicate result rows.

```sql
SELECT employee_name
FROM employees

UNION

SELECT employee_name
FROM employees;
```

Each employee name appears once in the combined result.

### UNION ALL

`UNION ALL` keeps duplicate result rows.

```sql
SELECT employee_name
FROM employees

UNION ALL

SELECT employee_name
FROM employees;
```

Each employee name appears twice because the same SELECT result is included twice.

| UNION | UNION ALL |
|---|---|
| Removes duplicate result rows | Keeps duplicate result rows |
| Performs duplicate elimination | Does not perform duplicate elimination |
| May require extra work to eliminate duplicates | Often more efficient when duplicates should be retained |

**Important:** `UNION` removes duplicate complete result rows, not merely rows that share a join key. Each SELECT must return the same number of columns, in corresponding order, with compatible data types.

---

## 5. Alternative: LEFT JOIN + filtered RIGHT JOIN using UNION ALL

Another common emulation pattern returns all rows from the LEFT JOIN, then appends only unmatched rows from the right table.

```sql
SELECT
    e.employee_name,
    d.department_name
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id

UNION ALL

SELECT
    e.employee_name,
    d.department_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.department_id
WHERE e.employee_id IS NULL;
```

Why add `WHERE e.employee_id IS NULL`?

The first LEFT JOIN already returns all employees and their matching departments. The second RIGHT JOIN should add only departments that did not match an employee. The filter selects those unmatched departments.

Use a column guaranteed to be non-NULL for every real employee row, normally its primary key.

---

## 6. Finding unmatched records

### A. Find employees without a matching department

Use `LEFT JOIN` and check the right table's primary key for NULL.

```sql
SELECT
    e.employee_id,
    e.employee_name,
    e.department_id
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id
WHERE d.department_id IS NULL;
```

With the four-row example data, this returns Priya and David:

| employee_id | employee_name | department_id |
|---:|---|---:|
| 3 | Priya | 30 |
| 4 | David | NULL |

The LEFT JOIN preserves all employee rows. When no matching department exists, department columns are NULL.

### B. Find departments without a matching employee

Use `RIGHT JOIN` and check the left table's primary key for NULL.

```sql
SELECT
    d.department_id,
    d.department_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.department_id
WHERE e.employee_id IS NULL;
```

This returns:

| department_id | department_name |
|---:|---|
| 40 | Finance |
| 50 | Marketing |

The RIGHT JOIN preserves all department rows. When no employee matches, employee columns are NULL.

### Key rule

| What you want to find | JOIN | Check which key for NULL? |
|---|---|---|
| Left-table rows with no right-table match | LEFT JOIN | Right table's primary key |
| Right-table rows with no left-table match | RIGHT JOIN | Left table's primary key |

**Important:** Do not check a nullable foreign-key column if a non-NULL primary key is available. For example, `e.department_id IS NULL` can also be true for a real employee whose department assignment is NULL. For unmatched departments in a RIGHT JOIN, `e.employee_id IS NULL` is safer.

---

## 7. JOIN comparison

| JOIN type | What it returns |
|---|---|
| INNER JOIN | Only matching rows from both tables |
| LEFT JOIN | Every left-table row and matching right-table rows |
| RIGHT JOIN | Every right-table row and matching left-table rows |
| FULL OUTER JOIN | Every row from both tables, matching where possible |

MySQL 8.0 does not directly support FULL OUTER JOIN. Use LEFT JOIN and RIGHT JOIN combined with UNION, or the filtered UNION ALL pattern.

---

## 8. Common mistakes

1. **Writing `FULL OUTER JOIN` directly in MySQL.** MySQL 8.0 does not support that syntax.
2. **Using the wrong NULL check.** For unmatched employees after a LEFT JOIN, check the department primary key. For unmatched departments after a RIGHT JOIN, check the employee primary key.
3. **Using UNION ALL without filtering the second result.** Matching rows can appear twice. Filter the RIGHT JOIN branch with `WHERE e.employee_id IS NULL` in the filtered pattern.
4. **Checking a nullable foreign key instead of the primary key.** A real employee may have a NULL `department_id`; that does not mean the employee row is missing.
5. **Returning different numbers of columns in UNION branches.** Each SELECT must return the same number of columns in corresponding order, with compatible types.
6. **Assuming UNION removes duplicates based only on a join key.** UNION removes duplicate complete result rows.

---

# Practice Set 1 – MCQs

## Q1. Does MySQL 8.0 directly support FULL OUTER JOIN?

A. Yes  
B. No  
C. Only with three tables  
D. Only with primary keys

**Correct answer: B – No.** MySQL 8.0 does not directly support FULL OUTER JOIN syntax. Emulate it using LEFT JOIN and RIGHT JOIN combined with UNION.

## Q2. What does FULL OUTER JOIN return?

A. Only matching rows  
B. All left-table rows only  
C. All rows from both tables, matched where possible  
D. Only unmatched rows

**Correct answer: C.** It keeps all rows from both tables and fills the missing side with NULL when there is no match.

## Q3. Which operator removes duplicate rows when combining SELECT results?

A. UNION ALL  
B. UNION  
C. JOIN  
D. WHERE

**Correct answer: B – UNION.** UNION removes duplicate result rows. UNION ALL retains them.

## Q4. In a LEFT JOIN + RIGHT JOIN UNION ALL emulation, why filter the second query with `WHERE e.employee_id IS NULL`?

A. To remove every department  
B. To add only departments without a matching employee  
C. To remove all employees  
D. To sort the result

**Correct answer: B.** The first LEFT JOIN already includes matching rows. The filter on the second branch adds only unmatched departments.

## Q5. What is the difference between UNION and UNION ALL?

A. They are identical  
B. UNION keeps duplicates; UNION ALL removes them  
C. UNION removes duplicates; UNION ALL keeps them  
D. UNION returns only NULL values

**Correct answer: C.** UNION removes duplicate result rows; UNION ALL retains them.

**Practice Set 1 score: 5/5 (100%).** All five MCQ answers were correct.

---

# Practice Set 2 – SQL Query Writing

The exercises used this simplified data:

**employees**

| employee_id | employee_name | department_id |
|---:|---|---:|
| 1 | Sai | 10 |
| 2 | Rahul | 20 |
| 3 | Priya | 30 |

**departments**

| department_id | department_name |
|---:|---|
| 10 | IT |
| 20 | HR |
| 40 | Finance |

## Q1. Emulate FULL OUTER JOIN

**Task:** Return all employees and all departments, matching where possible.

### User's attempt

```sql
SELECT e.employee_name, d.department_name
FROM employees e
FULL OUTER JOIN departments d
    ON e.department_id = d.deparment_id;
```

### Review

The matching idea was right, but there were two issues:

- MySQL does not support direct `FULL OUTER JOIN` syntax.
- `deparment_id` was misspelled; the correct column is `department_id`.

### Correct query

```sql
SELECT
    e.employee_name,
    d.department_name
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id

UNION

SELECT
    e.employee_name,
    d.department_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.department_id;
```

**Review:** Partially correct attempt; the MySQL syntax and column spelling needed correction.

## Q2. Find unmatched departments

**Task:** Return only departments without employees.

### User's attempt

The user wrote a LEFT JOIN + RIGHT JOIN combination with UNION and filtered the second branch using `WHERE e.employee_id IS NULL`.

### Review

That query is a valid FULL OUTER JOIN-style query using a filtered second branch, but it returns more than the requested unmatched departments because the first LEFT JOIN still returns all employees.

### Correct query

```sql
SELECT
    d.department_id,
    d.department_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.department_id
WHERE e.employee_id IS NULL;
```

Expected output:

| department_id | department_name |
|---:|---|
| 40 | Finance |

**Review:** The unmatched-row condition was understood, but the query needed to return only the requested department columns and unmatched departments.

## Q3. Find unmatched employees

**Task:** Return employees who are not assigned to an existing department.

### User's final answer

```sql
SELECT
    e.employee_id,
    e.employee_name,
    e.department_id
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id
WHERE d.department_id IS NULL;
```

**Review: Correct.** The LEFT JOIN keeps every employee. `d.department_id IS NULL` selects employees without a matching department.

Expected output for the three-row practice data:

| employee_id | employee_name | department_id |
|---:|---|---:|
| 3 | Priya | 30 |

## Q4. UNION vs UNION ALL

**User's answer:** B – UNION removes duplicate rows, while UNION ALL keeps duplicates.

**Review: Correct.**

## Q5. Complete the FULL OUTER JOIN emulation

**Task:** Fill in the WHERE condition in the second branch:

```sql
SELECT
    e.employee_name,
    d.department_name
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id

UNION ALL

SELECT
    e.employee_name,
    d.department_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.department_id
WHERE ____________;
```

### Initial user answer

```sql
d.department_id IS NULL
```

This is incorrect for the second RIGHT JOIN branch. The department row is preserved by RIGHT JOIN, so its department ID is present. The employee columns become NULL when there is no matching employee.

### Retry answer

```sql
e.department_id IS NULL
```

This can match a real employee whose department ID is NULL. It is not the safest way to identify a missing employee row.

### Correct condition

```sql
WHERE e.employee_id IS NULL;
```

The employee primary key is non-NULL for every real employee. It becomes NULL in the RIGHT JOIN result when no employee matched a department.

### Complete correct query

```sql
SELECT
    e.employee_name,
    d.department_name
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id

UNION ALL

SELECT
    e.employee_name,
    d.department_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.department_id
WHERE e.employee_id IS NULL;
```

### Final understanding check

The user was asked which condition was safest:

A. `e.department_id IS NULL`  
B. `e.employee_id IS NULL`  
C. `d.department_id IS NULL`

The user chose A. The correct answer is **B** because the employee primary key is guaranteed to be non-NULL for a real employee row.

**Review:** The user needed further explanation about why checking the primary key is safer than checking a nullable foreign key.

---

## Practice results summary

| Practice set | Score |
|---|---:|
| Practice Set 1 – MCQs | 5/5 (100%) |
| Practice Set 2 – SQL writing | 2/5 fully correct (40%) |

The SQL-writing score reflects the original attempts before the guided retry and corrections. Q1 and Q2 showed partial understanding but did not fully meet the requested task. Q3 and Q4 were correct. Q5 required correction and explanation.

### Revision priorities

- Remember that MySQL 8.0 does not directly support FULL OUTER JOIN.
- Practise the LEFT JOIN + RIGHT JOIN + UNION pattern.
- For unmatched left-side rows, check the right table's primary key for NULL.
- For unmatched right-side rows, check the left table's primary key for NULL.
- Prefer a guaranteed non-NULL primary key over a nullable foreign key.
- Understand why UNION ALL needs a filter in the second branch to avoid repeating matching rows.

---

# Interview Questions and Answers

## 1. What is FULL OUTER JOIN?

FULL OUTER JOIN returns all rows from both tables. Matching rows are combined, and unmatched rows from either side contain NULL values for the missing side.

## 2. Does MySQL support FULL OUTER JOIN?

No. MySQL 8.0 does not directly support FULL OUTER JOIN syntax. It can be emulated using LEFT JOIN and RIGHT JOIN combined with UNION.

## 3. How do you emulate FULL OUTER JOIN in MySQL?

Use a LEFT JOIN and a RIGHT JOIN with the same join condition, then combine their results using UNION.

```sql
SELECT e.employee_name, d.department_name
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id

UNION

SELECT e.employee_name, d.department_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.department_id;
```

## 4. What is the difference between UNION and UNION ALL?

UNION removes duplicate result rows. UNION ALL keeps duplicate result rows.

## 5. How can you find employees who do not have a matching department?

Use LEFT JOIN and check the department table's primary key for NULL.

```sql
SELECT e.employee_id, e.employee_name
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id
WHERE d.department_id IS NULL;
```

## 6. How can you find departments that do not have employees?

Use RIGHT JOIN and check the employee table's primary key for NULL.

```sql
SELECT d.department_id, d.department_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.department_id
WHERE e.employee_id IS NULL;
```

## 7. Why is checking a primary key for NULL safer?

A primary key cannot be NULL in a real table row. When an outer join cannot find a matching row, the joined columns from that missing side are NULL. Checking the primary key therefore reliably identifies the absence of a matching row.

## 8. Why use UNION ALL with a filter in the second branch?

The LEFT JOIN already returns all left-side rows and their matches. The second branch should add only unmatched right-side rows. Filtering with the left table's primary key `IS NULL` avoids repeating matching rows and allows UNION ALL to retain all rows without duplicate elimination.

## 9. What is the difference between LEFT JOIN and RIGHT JOIN?

LEFT JOIN preserves all rows from the left table. RIGHT JOIN preserves all rows from the right table. Both include matching rows from the other table where available.

## 10. What should you check when combining SELECT statements with UNION?

Each SELECT must return the same number of columns, in the same order, with compatible data types.

---

# Final Revision Checklist

- [ ] I can explain FULL OUTER JOIN in my own words.
- [ ] I know MySQL 8.0 does not directly support FULL OUTER JOIN.
- [ ] I can write LEFT JOIN + RIGHT JOIN + UNION.
- [ ] I understand UNION versus UNION ALL.
- [ ] I can find unmatched employees using LEFT JOIN.
- [ ] I can find unmatched departments using RIGHT JOIN.
- [ ] I know which table's primary key to check for NULL.
- [ ] I understand why a nullable foreign key is not the safest unmatched-row test.
- [ ] I can explain why the second branch needs a filter when using UNION ALL.

**Lesson 24 completed.** Review the unmatched-row NULL checks and practise writing the FULL OUTER JOIN emulation once without looking at the examples.
