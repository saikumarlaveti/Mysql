# MySQL Lesson 21 – INNER JOIN

## 1. Lesson Overview

**Topic:** INNER JOIN  
**Database:** MySQL 8.0  
**Status:** Completed

### Learning objectives
- Explain JOIN and INNER JOIN.
- Write INNER JOIN queries with the ON condition.
- Use table aliases.
- Join multiple tables.
- Combine INNER JOIN with WHERE and ORDER BY.
- Understand why unmatched rows are excluded.

## 2. What is a JOIN?

A JOIN retrieves related information from two or more tables by matching values in related columns.

For example, a habit-tracking application may store user information in `users` and habit information in `habits`. A JOIN can combine these records using their relationship.

A foreign key commonly represents the relationship. However, SQL JOIN does not require a declared foreign-key constraint; it requires a valid matching condition.

## 3. What is INNER JOIN?

`INNER JOIN` returns only rows for which the join condition finds a match in both tables. Rows without a match are excluded.

### Syntax

```sql
SELECT
    table1.column_name,
    table2.column_name
FROM table1
INNER JOIN table2
    ON table1.common_column = table2.common_column;
```

- `SELECT` chooses the columns to display.
- `FROM` identifies the first table.
- `INNER JOIN` joins another table.
- `ON` specifies the matching condition.

## 4. Example: Users and Habits

### users

| user_id | username |
|---:|---|
| 1 | Sai |
| 2 | Rahul |
| 3 | Priya |

### habits

| habit_id | habit_name | user_id |
|---:|---|---:|
| 101 | Reading | 1 |
| 102 | Walking | 1 |
| 103 | Meditation | 2 |
| 104 | Exercise | 4 |

### Query

```sql
SELECT
    users.username,
    habits.habit_name
FROM users
INNER JOIN habits
    ON users.user_id = habits.user_id;
```

### Result

| username | habit_name |
|---|---|
| Sai | Reading |
| Sai | Walking |
| Rahul | Meditation |

Priya is excluded because she has no matching habit. Exercise is excluded because its `user_id` (4) has no matching user. Sai appears twice because two habit rows match Sai's user ID.

**Key idea:** INNER JOIN keeps matching rows and excludes unmatched rows.

## 5. Table Aliases

An alias is a shorter name for a table. It makes queries easier to read.

```sql
SELECT u.username, h.habit_name
FROM users AS u
INNER JOIN habits AS h
    ON u.user_id = h.user_id;
```

Here, `u` represents `users` and `h` represents `habits`. The `AS` keyword is optional:

```sql
FROM users u
INNER JOIN habits h
```

Both forms are valid.

## 6. INNER JOIN with Three Tables

A simplified schema might contain `users`, `habits`, and `categories`.

```sql
SELECT
    u.username,
    h.habit_name,
    c.category_name
FROM users u
INNER JOIN habits h
    ON u.user_id = h.user_id
INNER JOIN categories c
    ON h.category_id = c.category_id;
```

The first join connects users with habits. The second connects habits with categories. Only rows satisfying both join conditions are returned.

*Note: This is an illustrative schema. Your actual HabitFlow database may have different column names or relationships.*

## 7. INNER JOIN with WHERE

Use `WHERE` to filter the rows returned by the join.

**Requirement:** Display only the habits belonging to Sai.

```sql
SELECT
    u.username,
    h.habit_name
FROM users u
INNER JOIN habits h
    ON u.user_id = h.user_id
WHERE u.username = 'Sai';
```

### Result

| username | habit_name |
|---|---|
| Sai | Reading |
| Sai | Walking |

### ON versus WHERE

| Clause | Purpose |
|---|---|
| `ON` | Defines how rows from the tables match. |
| `WHERE` | Filters rows based on a condition. |

## 8. INNER JOIN with ORDER BY

Use `ORDER BY` to sort the joined result.

**Requirement:** Sort habits alphabetically.

```sql
SELECT
    u.username,
    h.habit_name
FROM users u
INNER JOIN habits h
    ON u.user_id = h.user_id
ORDER BY h.habit_name ASC;
```

- `ASC`: ascending order (A to Z for text).
- `DESC`: descending order (Z to A for text).

You can sort by multiple columns:

```sql
SELECT
    u.username,
    h.habit_name
FROM users u
INNER JOIN habits h
    ON u.user_id = h.user_id
ORDER BY u.username ASC, h.habit_name ASC;
```

Qualifying a column with its table alias, such as `h.habit_name`, makes its source clear.

## 9. Practical SQL Examples

### Example 1: Customers and orders

```sql
SELECT
    c.customer_name,
    o.order_id,
    o.amount
FROM customers c
INNER JOIN orders o
    ON c.customer_id = o.customer_id;
```

### Example 2: Employees and departments

```sql
SELECT
    e.employee_name,
    d.department_name
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.department_id;
```

### Example 3: Only IT employees

```sql
SELECT
    e.employee_name,
    d.department_name
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.department_id
WHERE d.department_name = 'IT';
```

### Example 4: Students and courses alphabetically

```sql
SELECT
    s.student_name,
    c.course_name
FROM students s
INNER JOIN courses c
    ON s.student_id = c.student_id
ORDER BY c.course_name ASC;
```

## 10. Common Mistakes

### Mistake 1: Joining unrelated columns

Incorrect:

```sql
ON e.employee_id = d.department_id
```

Correct:

```sql
ON e.department_id = d.department_id
```

The employee's `department_id` identifies the department they belong to. It should match the department table's `department_id`.

### Mistake 2: Using the wrong table name

Check the exact table name. `departments` and `department` are different names.

### Mistake 3: Forgetting a requested WHERE condition

If the question asks for only IT employees, add:

```sql
WHERE d.department_name = 'IT'
```

### Mistake 4: Forgetting ORDER BY

If the question asks for alphabetical order, include an appropriate `ORDER BY` clause.

### Mistake 5: Expecting unmatched rows to appear

An INNER JOIN excludes rows without a match.

## 11. Important Points to Remember

1. INNER JOIN returns only matching rows from both tables.
2. `ON` specifies the join condition.
3. A foreign key commonly identifies the relationship between tables.
4. Choose columns based on the actual relationship, not merely because their values look similar.
5. Table aliases make queries shorter and clearer.
6. You can join three or more tables.
7. `WHERE` filters rows.
8. `ORDER BY` sorts the result.
9. A row can appear multiple times when it matches multiple rows in the other table.
10. Unmatched rows are excluded.

## 12. Practice Questions and Reviewed Answers

### Practice Set 1 – Multiple Choice

**Score: 5/5**

The five questions covered:
1. Matching employee and department IDs.
2. Multiple orders belonging to one customer and excluding a customer without orders.
3. Combining INNER JOIN with WHERE to select a department.
4. Matching student-course rows and excluding unmatched rows.
5. Joining three tables using two join operations.

### Practice Set 2 – SQL Query Writing

**Score: 4/5**

#### Q1. Employees and departments

```sql
SELECT
    e.employee_name,
    d.department_name
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.department_id;
```

**Learning point:** Use the related `department_id` columns, not `employee_id` and `department_id`.

#### Q2. Customers and orders

The user's query was correct:

```sql
SELECT
    c.customer_name,
    o.order_id,
    o.amount
FROM customers c
INNER JOIN orders o
    ON c.customer_id = o.customer_id;
```

Expected result:

| customer_name | order_id | amount |
|---|---:|---:|
| Sai | 101 | 1500 |
| Sai | 102 | 2000 |
| Rahul | 103 | 1000 |

**Learning point:** A customer with multiple orders appears in multiple result rows. A customer without an order is excluded.

#### Q3. Students and courses

```sql
SELECT
    s.student_name,
    c.course_name
FROM students s
INNER JOIN courses c
    ON s.student_id = c.student_id;
```

**Learning point:** Match `students.student_id` with `courses.student_id`, not `courses.course_id`.

#### Q4. Employees in IT

```sql
SELECT
    e.employee_name,
    d.department_name
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.department_id
WHERE d.department_name = 'IT';
```

Expected result:

| employee_name | department_name |
|---|---|
| Sai | IT |
| Priya | IT |

**Learning point:** INNER JOIN connects the tables; WHERE filters the joined rows.

#### Q5. Users and habits in alphabetical order

The user's query was correct:

```sql
SELECT
    u.username,
    h.habit_name
FROM users u
INNER JOIN habits h
    ON u.user_id = h.user_id
ORDER BY habit_name ASC;
```

Expected result:

| username | habit_name |
|---|---|
| Rahul | Meditation |
| Sai | Reading |
| Sai | Walking |

**Learning point:** `ORDER BY habit_name ASC` sorts names alphabetically. `h.habit_name` is a clearer qualified form.

### Practice summary

| Practice set | Score |
|---|---:|
| Set 1 – Multiple choice | 5/5 |
| Set 2 – SQL query writing | 4/5 |
| **Total** | **9/10 (90%)** |

## 13. Interview Questions and Answers

### Q1. What is a JOIN in MySQL?

A JOIN combines related rows from two or more tables using a matching condition. It helps retrieve related information stored across multiple tables.

### Q2. What is INNER JOIN?

INNER JOIN returns only rows where the join condition matches in both tables. Unmatched rows are excluded.

### Q3. What is the purpose of the ON clause?

The `ON` clause specifies the condition used to match rows from the joined tables.

```sql
ON u.user_id = h.user_id
```

### Q4. What is the difference between ON and WHERE?

`ON` defines how rows from tables are matched. `WHERE` filters rows based on a condition.

### Q5. Can we join more than two tables?

Yes. We can add multiple JOIN clauses, each with its own matching condition.

### Q6. What is a table alias?

A table alias is a temporary shorter name used for a table within a query. It improves readability and reduces repetition.

```sql
FROM users u
INNER JOIN habits h
```

### Q7. Does INNER JOIN require a foreign key constraint?

No. A declared foreign key is not required to execute a JOIN. The query needs a valid matching condition. Foreign keys help enforce relationships and data integrity.

### Q8. What happens if one customer has multiple orders?

The customer appears in multiple result rows, one for each matching order.

### Q9. What happens to rows that have no match in an INNER JOIN?

They are excluded from the result.

### Q10. Can we use WHERE and ORDER BY with INNER JOIN?

Yes. `WHERE` filters the joined result, and `ORDER BY` sorts it.

```sql
SELECT
    u.username,
    h.habit_name
FROM users u
INNER JOIN habits h
    ON u.user_id = h.user_id
WHERE u.username = 'Sai'
ORDER BY h.habit_name ASC;
```

### Q11. What is the general syntax of INNER JOIN?

```sql
SELECT columns
FROM table1
INNER JOIN table2
    ON table1.related_column = table2.related_column;
```

### Q12. Why might an INNER JOIN return fewer rows than expected?

Possible reasons include:
- Some rows have no matching value in the other table.
- The `ON` condition uses the wrong columns.
- The data contains unexpected values or NULLs in the matching columns.
- Additional filters in `WHERE` exclude rows.

## 14. Final Revision Checklist

- [ ] I can explain what JOIN means.
- [ ] I can explain INNER JOIN.
- [ ] I can write the basic INNER JOIN syntax.
- [ ] I can identify the correct matching columns.
- [ ] I can use table aliases.
- [ ] I can join three tables.
- [ ] I can use WHERE with INNER JOIN.
- [ ] I can use ORDER BY with INNER JOIN.
- [ ] I understand why unmatched rows are excluded.
- [ ] I can explain the interview questions.

## 15. Lesson Completion

**Lesson 21 – INNER JOIN: Completed**

- Practice Set 1: 5/5
- Practice Set 2: 4/5
- Overall: **9/10 (90%)**

**Next lesson:** Lesson 22 – LEFT JOIN

**Revision reminder:** Pay particular attention to choosing the correct columns in the `ON` condition and including every filtering or sorting requirement in a query.
