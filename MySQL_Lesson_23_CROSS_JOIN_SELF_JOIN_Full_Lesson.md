# MySQL Lesson 23 – CROSS JOIN and SELF JOIN

## Lesson objectives

By the end of this lesson, you should be able to:

- Explain what a `CROSS JOIN` does.
- Calculate the number of rows produced by a `CROSS JOIN`.
- Join a table to itself using aliases.
- Use a `SELF JOIN` to display employees and their managers.
- Choose `LEFT JOIN` or `INNER JOIN` depending on whether employees without managers should appear.

---

# 1. CROSS JOIN

A `CROSS JOIN` combines every row from the first table with every row from the second table. This creates all possible combinations, also called a **Cartesian product**.

A `CROSS JOIN` does not require an `ON` condition.

## Example tables

### products

| product_id | product_name |
|---:|---|
| 1 | Laptop |
| 2 | Mobile |
| 3 | Keyboard |

### colors

| color_id | color_name |
|---:|---|
| 1 | Black |
| 2 | White |

## Query

```sql
SELECT
    p.product_name,
    c.color_name
FROM products p
CROSS JOIN colors c;
```

## Expected output

| product_name | color_name |
|---|---|
| Laptop | Black |
| Laptop | White |
| Mobile | Black |
| Mobile | White |
| Keyboard | Black |
| Keyboard | White |

There are 3 products and 2 colors, so the result contains:

`3 × 2 = 6 rows`

## CROSS JOIN with three tables

```sql
SELECT
    p.product_name,
    c.color_name,
    s.size_name
FROM products p
CROSS JOIN colors c
CROSS JOIN sizes s;
```

If there are 2 products, 2 colors and 2 sizes, the result contains:

`2 × 2 × 2 = 8 rows`

## Important points

- Every row from one table is combined with every row from the other table.
- No `ON` condition is required.
- Number of result rows = rows in the first table × rows in the second table.
- Multiple `CROSS JOIN` operations multiply the row counts.
- Be careful: large tables can produce very large result sets.

---

# 2. SELF JOIN

A `SELF JOIN` means joining a table with itself.

It is useful when rows in the same table have a relationship with other rows in that table. A common example is an employee table in which each employee may have a manager who is also stored in the employee table.

Aliases help us refer to the two uses of the same table separately.

## Employee table

| employee_id | employee_name | manager_id |
|---:|---|---:|
| 1 | Ravi | NULL |
| 2 | Sai | 1 |
| 3 | Rahul | 1 |
| 4 | Priya | 2 |
| 5 | David | 2 |

Here:
- Ravi has no manager.
- Sai and Rahul report to Ravi.
- Priya and David report to Sai.

## Display every employee with their manager

```sql
SELECT
    e.employee_name AS employee_name,
    m.employee_name AS manager_name
FROM employees e
LEFT JOIN employees m
    ON e.manager_id = m.employee_id;
```

## Expected output

| employee_name | manager_name |
|---|---|
| Ravi | NULL |
| Sai | Ravi |
| Rahul | Ravi |
| Priya | Sai |
| David | Sai |

## Understanding the aliases

- `e` represents the employee row.
- `m` represents the manager row.
- Both aliases refer to the same `employees` table.

## Understanding the ON condition

```sql
ON e.manager_id = m.employee_id
```

- `e.manager_id` tells us the ID of the employee's manager.
- `m.employee_id` identifies the manager's row.
- Matching these columns connects each employee to their manager.

Do not use this condition:

```sql
ON e.employee_id = m.employee_id
```

That matches each row to itself, not to its manager.

## Why use LEFT JOIN?

Ravi has `manager_id = NULL`. A `LEFT JOIN` keeps Ravi in the result and displays `NULL` for the manager name.

If we use `INNER JOIN`, employees without a matching manager are excluded.

---

# 3. Find employees who report directly to Ravi

Assuming Ravi's `employee_id` is `1`:

```sql
SELECT
    e.employee_name AS employee_name,
    m.employee_name AS manager_name
FROM employees e
INNER JOIN employees m
    ON e.manager_id = m.employee_id
WHERE m.employee_id = 1;
```

Expected output:

| employee_name | manager_name |
|---|---|
| Sai | Ravi |
| Rahul | Ravi |

The filter is `m.employee_id = 1` because `m` represents the manager. Filtering `e.employee_id = 1` would select Ravi as the employee instead.

---

# 4. CROSS JOIN vs SELF JOIN

| Feature | CROSS JOIN | SELF JOIN |
|---|---|---|
| Meaning | Combines every row from one table with every row from another | Joins a table to itself |
| Typical purpose | Generate all possible combinations | Compare or relate rows in the same table |
| ON condition | Not required | Usually uses an `ON` condition |
| Example | Products × Colors | Employees and Managers |
| Row count | Product of the input row counts | Depends on matching relationships and join type |

---

# 5. Knowledge check

1. What does a `CROSS JOIN` generate?
   - Answer: All possible combinations of rows from the two tables.

2. If table A has 4 rows and table B has 3 rows, how many rows does a `CROSS JOIN` produce?
   - Answer: `4 × 3 = 12` rows.

3. What is a `SELF JOIN`?
   - Answer: Joining a table with itself, usually using aliases to represent different roles for its rows.

Score: **3/3 (100%)**

---

# 6. Practice Set 1 – MCQs

## Question 1
A `CROSS JOIN` between a table with 3 products and a table with 2 colors produces how many rows?

A. 5  
B. 3  
C. 6  
D. 2

**Answer: C – 6.** The row counts are multiplied: `3 × 2 = 6`.

## Question 2
What does a `CROSS JOIN` generate?

A. Only matching rows  
B. All possible combinations  
C. Only unmatched rows  
D. Duplicate-free rows only

**Answer: B – All possible combinations.**

## Question 3
Which join is useful for displaying employees and their managers when both are stored in the same table?

A. SELF JOIN  
B. CROSS JOIN  
C. RIGHT JOIN only  
D. UNION

**Answer: A – SELF JOIN.**

## Question 4
A `CROSS JOIN` between 4 products, 3 colors and 2 sizes produces how many rows?

A. 9  
B. 12  
C. 24  
D. 18

**Answer: C – 24.** `4 × 3 × 2 = 24`.

## Question 5
Which join type in a self-join keeps employees who do not have a manager?

A. INNER JOIN  
B. CROSS JOIN  
C. LEFT JOIN  
D. UNION

**Answer: C – LEFT JOIN.**

Score: **5/5 (100%)**

---

# 7. Practice Set 2 – SQL query writing

## Question 1 – Products and colors

Write a query to display every possible product and color combination.

**Correct query:**

```sql
SELECT
    p.product_name,
    c.color_name
FROM products p
CROSS JOIN colors c;
```

Your attempt used `productes` instead of `products`. The join concept was correct; the table name needed spelling correction.

## Question 2 – Employees and managers

Write a query to display all employees with their manager names, including employees who do not have a manager.

**Correct query:**

```sql
SELECT
    e.employee_name AS employee_name,
    m.employee_name AS manager_name
FROM employees e
LEFT JOIN employees m
    ON e.manager_id = m.employee_id;
```

Your attempt used `LEFT JOIN` but omitted the `ON` condition. A join condition is needed to match an employee to the correct manager.

## Question 3 – Courses and study modes

Write a query to display every possible course and study-mode combination.

**Your query – correct:**

```sql
SELECT
    c.course_name,
    s.mode_name
FROM courses c
CROSS JOIN study_modes s;
```

## Question 4 – Employees reporting to Ravi

Assume Ravi's employee ID is `1`.

**Correct query:**

```sql
SELECT
    e.employee_name AS employee_name,
    m.employee_name AS manager_name
FROM employees e
INNER JOIN employees m
    ON e.manager_id = m.employee_id
WHERE m.employee_id = 1;
```

Your attempt had two issues:
- It omitted the `ON` condition.
- It filtered `e.employee_id = 1`, which identifies Ravi as the employee, rather than identifying Ravi as the manager.

Use `m.employee_id = 1` to find employees whose manager is Ravi.

## Question 5 – Products, colors and sizes

Write a query to display every possible product, color and size combination.

**Your query – correct:**

```sql
SELECT
    p.product_name,
    c.color_name,
    s.size_name
FROM products p
CROSS JOIN colors c
CROSS JOIN sizes s;
```

For 2 products, 2 colors and 2 sizes, this produces `2 × 2 × 2 = 8` rows.

**Practice Set 2 first-attempt assessment:** 2/5 fully correct, with partial understanding demonstrated in Questions 1 and 2. Questions 3 and 5 were correct. Questions 1, 2 and 4 required corrections.

---

# 8. Final SELF JOIN revision challenge

Task: Display all employees with their manager names using:
- `employees` table twice.
- Alias `e` for employees.
- Alias `m` for managers.
- `LEFT JOIN`, so employees without managers remain in the result.
- Correct matching condition.

**Correct reference solution:**

```sql
SELECT
    e.employee_name,
    m.employee_name AS manager_name
FROM employees e
LEFT JOIN employees m
    ON e.manager_id = m.employee_id;
```

Your submitted attempt was:

```sql
SELECT
    e.employee_name,
    m.employee_name AS manager_name
FROM employees e
LEFT JOIN employees m
    ON e.employee_id = m.employee_id;
```

The aliases and `LEFT JOIN` were correct. The `ON` condition was incorrect because it matched employee IDs to employee IDs. The correction is:

```sql
ON e.manager_id = m.employee_id
```

The corrected query was explained. The final challenge was reviewed with the correction; the user chose to continue without submitting another retry.

---

# 9. Interview questions and answers

## Q1. What is a CROSS JOIN?

A `CROSS JOIN` returns the Cartesian product of two tables, combining every row from the first table with every row from the second table.

## Q2. Does CROSS JOIN require an ON condition?

No. A `CROSS JOIN` does not require an `ON` condition.

## Q3. How do you calculate the number of rows in a CROSS JOIN?

Multiply the number of rows in each input table. For example, 5 rows × 4 rows = 20 combinations.

## Q4. What is a SELF JOIN?

A `SELF JOIN` joins a table to itself. It is useful for relationships such as employee-manager hierarchies.

## Q5. Why are aliases important in a SELF JOIN?

Aliases distinguish the two roles played by the same table, such as `e` for employee and `m` for manager.

## Q6. Why use LEFT JOIN for an employee-manager self-join?

It keeps employees who do not have a manager and returns `NULL` for their manager columns.

## Q7. What is the difference between INNER JOIN and LEFT JOIN in this example?

`INNER JOIN` returns employees with a matching manager. `LEFT JOIN` keeps all employees, including those without a manager.

## Q8. Explain this condition: `e.manager_id = m.employee_id`.

It matches the manager ID stored in an employee's row to the employee ID of the manager's row.

---

# 10. Revision checklist

- [ ] I can explain CROSS JOIN.
- [ ] I can calculate Cartesian-product row counts.
- [ ] I know CROSS JOIN does not require an ON condition.
- [ ] I can explain SELF JOIN.
- [ ] I can use aliases when joining a table to itself.
- [ ] I understand `e.manager_id = m.employee_id`.
- [ ] I know why LEFT JOIN includes employees without managers.
- [ ] I can filter employees who report to a particular manager.
- [ ] I can distinguish CROSS JOIN from SELF JOIN.

---

## Lesson 23 summary

The key ideas to remember:

1. **CROSS JOIN** produces all possible combinations between rows of two tables.
2. **SELF JOIN** joins a table to itself using aliases.
3. For an employee-manager relationship, use `e.manager_id = m.employee_id`.
4. Use `LEFT JOIN` when employees without managers must remain in the output.
5. Use `INNER JOIN` when only employees with matching managers should be returned.
