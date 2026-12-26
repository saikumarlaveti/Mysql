# MySQL Lesson 22 – LEFT JOIN

## 1. Lesson Overview

**Topic:** LEFT JOIN  
**Database:** MySQL 8.0  
**Status:** Completed

### Learning objectives
- Explain how LEFT JOIN works.
- Write LEFT JOIN queries with an ON condition.
- Understand NULL values for unmatched right-table rows.
- Combine LEFT JOIN with WHERE.
- Find left-table records with no matching right-table record.
- Compare INNER JOIN and LEFT JOIN.
- Understand the effect of conditions in ON versus WHERE.

## 2. What is LEFT JOIN?

`LEFT JOIN` returns all rows from the left table (the table after `FROM`) and matching rows from the right table. If there is no match in the right table, its selected columns contain `NULL`.

### Syntax

```sql
SELECT
    table1.column_name,
    table2.column_name
FROM table1
LEFT JOIN table2
    ON table1.common_column = table2.common_column;
```

- `FROM` identifies the left table.
- `LEFT JOIN` identifies the right table.
- `ON` defines how rows match.
- `SELECT` chooses the output columns.

## 3. Example: Users and Habits

### users

| user_id | username |
|---:|---|
| 1 | Sai |
| 2 | Rahul |
| 3 | Priya |
| 4 | David |

### habits

| habit_id | habit_name | user_id |
|---:|---|---:|
| 101 | Reading | 1 |
| 102 | Walking | 1 |
| 103 | Meditation | 2 |

### Query

```sql
SELECT
    u.username,
    h.habit_name
FROM users u
LEFT JOIN habits h
    ON u.user_id = h.user_id;
```

### Expected result

| username | habit_name |
|---|---|
| Sai | Reading |
| Sai | Walking |
| Rahul | Meditation |
| Priya | NULL |
| David | NULL |

Sai appears twice because two habits match Sai's ID. Rahul has one matching habit. Priya and David remain in the result even though they have no matching habit; their habit columns contain NULL.

**Key idea:** LEFT JOIN preserves every row from the left table.

## 4. Table Aliases

Aliases are shorter table names that make queries easier to read.

```sql
SELECT u.username, h.habit_name
FROM users AS u
LEFT JOIN habits AS h
    ON u.user_id = h.user_id;
```

`u` represents `users`; `h` represents `habits`. The `AS` keyword is optional:

```sql
FROM users u
LEFT JOIN habits h
```

Both forms are valid.

## 5. INNER JOIN vs LEFT JOIN

| INNER JOIN | LEFT JOIN |
|---|---|
| Returns only rows matching in both tables. | Returns every left-table row and matching right-table rows. |
| Unmatched left rows are excluded. | Unmatched left rows are preserved. |
| Unmatched right rows are excluded. | Unmatched right-side columns contain NULL. |

For the sample users and habits, INNER JOIN returns Sai's and Rahul's matching habit records. LEFT JOIN also preserves Priya and David with NULL habit values.

## 6. LEFT JOIN with WHERE

Use `WHERE` to filter the joined result.

**Requirement:** Display users who have a habit named Reading.

```sql
SELECT
    u.username,
    h.habit_name
FROM users u
LEFT JOIN habits h
    ON u.user_id = h.user_id
WHERE h.habit_name = 'Reading';
```

Expected result:

| username | habit_name |
|---|---|
| Sai | Reading |

The WHERE condition removes rows where `h.habit_name` is NULL. Therefore, this query returns only users with a matching Reading habit.

## 7. Find Users Who Have No Habits

This is a common use of LEFT JOIN.

```sql
SELECT
    u.user_id,
    u.username
FROM users u
LEFT JOIN habits h
    ON u.user_id = h.user_id
WHERE h.habit_id IS NULL;
```

Expected result:

| user_id | username |
|---:|---|
| 3 | Priya |
| 4 | David |

How it works:
1. LEFT JOIN preserves every user.
2. Users with habits are matched to their habit rows.
3. Users without habits have NULL in the right-table columns.
4. `WHERE h.habit_id IS NULL` selects only users without a matching habit.

Use a right-table column guaranteed to be non-NULL for a real matching row, such as its primary key.

### General pattern

```sql
SELECT left_table.columns
FROM left_table
LEFT JOIN right_table
    ON left_table.related_column = right_table.related_column
WHERE right_table.primary_key IS NULL;
```

This is commonly called an anti-join pattern: it finds left-table rows with no match in the right table.

## 8. Important: ON vs WHERE in LEFT JOIN

Conditions in `ON` and `WHERE` can produce different results.

### Condition in ON

```sql
SELECT
    u.username,
    h.habit_name
FROM users u
LEFT JOIN habits h
    ON u.user_id = h.user_id
    AND h.habit_name = 'Reading';
```

This keeps all users and only matches their Reading habits. Users without a Reading habit remain with NULL habit values.

### Condition in WHERE

```sql
SELECT
    u.username,
    h.habit_name
FROM users u
LEFT JOIN habits h
    ON u.user_id = h.user_id
WHERE h.habit_name = 'Reading';
```

This filters the final result to rows where the habit name is Reading. Users without a matching Reading habit are removed.

| Clause | Role |
|---|---|
| `ON` | Controls which right-table rows match each left-table row. |
| `WHERE` | Filters rows after the join result is formed. |

Do not move a condition between ON and WHERE without considering how it changes the result.

## 9. More Practical Examples

### All employees and their departments

```sql
SELECT e.employee_name, d.department_name
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id;
```

Employees without an assigned department still appear, with NULL for department_name.

### All customers and their orders

```sql
SELECT c.customer_name, o.order_id, o.amount
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id;
```

Customers who have never placed an order still appear, with NULL in the order columns.

### Customers who have never placed an order

```sql
SELECT c.customer_id, c.customer_name
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

### All students and their courses

```sql
SELECT s.student_name, c.course_name
FROM students s
LEFT JOIN courses c
    ON s.student_id = c.student_id;
```

Students without course records still appear.

## 10. Common Mistakes

### Mistake 1: Forgetting the ON condition

Incorrect:

```sql
SELECT u.username, h.habit_name
FROM users u
LEFT JOIN habits h
WHERE h.user_id IS NULL;
```

Correct:

```sql
SELECT u.username, h.habit_name
FROM users u
LEFT JOIN habits h
    ON u.user_id = h.user_id
WHERE h.habit_id IS NULL;
```

The ON condition defines the relationship between the tables.

### Mistake 2: Joining unrelated columns

Incorrect:

```sql
ON u.user_id = h.habit_id
```

Correct:

```sql
ON u.user_id = h.user_id
```

Choose columns based on the actual relationship.

### Mistake 3: Filtering NULL rows unintentionally

`WHERE h.habit_name = 'Reading'` removes rows where the habit name is NULL. If the requirement is to preserve all users while only matching Reading habits, put the habit condition in the ON clause.

### Mistake 4: Using = NULL

Incorrect:

```sql
WHERE h.habit_id = NULL
```

Correct:

```sql
WHERE h.habit_id IS NULL
```

Use `IS NULL` or `IS NOT NULL` to test for NULL.

## 11. Important Points to Remember

1. LEFT JOIN preserves all rows from the left table.
2. Matching rows from the right table are included.
3. Unmatched right-table columns contain NULL.
4. The table after FROM is the left table.
5. ON defines the matching condition.
6. WHERE filters the joined result.
7. IS NULL can identify left-table records with no right-table match.
8. Use a right-table primary key for a reliable no-match check.
9. A left-table row can appear multiple times if it matches multiple right-table rows.
10. Conditions in ON and WHERE can produce different LEFT JOIN results.

## 12. Practice Questions and Reviewed Answers

### Practice Set 1 – Multiple Choice

**Score: 5/5**

All five answers were correct. The questions covered:
1. LEFT JOIN preserves all records from the left table.
2. Unmatched right-table columns contain NULL.
3. Finding users without habits using `WHERE h.habit_id IS NULL`.
4. A user with three matching habits can contribute three result rows.
5. The key difference between INNER JOIN and LEFT JOIN.

### Practice Set 2 – SQL Query Writing

**Score: 4/5**

#### Q1. All users and their habits

User's query was correct:

```sql
SELECT u.username, h.habit_name
FROM users u
LEFT JOIN habits h
    ON u.user_id = h.user_id;
```

Expected result:

| username | habit_name |
|---|---|
| Sai | Reading |
| Sai | Walking |
| Rahul | Meditation |
| Priya | NULL |
| David | NULL |

#### Q2. All employees and their departments

User's query was correct:

```sql
SELECT e.employee_name, d.department_name
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id;
```

Expected result:

| employee_name | department_name |
|---|---|
| Sai | IT |
| Rahul | HR |
| Priya | IT |
| David | NULL |

#### Q3. All customers and their orders

User's query was correct:

```sql
SELECT c.customer_name, o.order_id, o.amount
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id;
```

Expected result:

| customer_name | order_id | amount |
|---|---:|---:|
| Sai | 101 | 1500 |
| Sai | 102 | 2000 |
| Rahul | 103 | 1000 |
| Priya | NULL | NULL |
| David | NULL | NULL |

#### Q4. All students and their courses

User's query was correct:

```sql
SELECT s.student_name, c.course_name
FROM students s
LEFT JOIN courses c
    ON s.student_id = c.student_id;
```

Expected result:

| student_name | course_name |
|---|---|
| Sai | Java |
| Sai | MySQL |
| Rahul | Python |
| Priya | NULL |
| David | NULL |

#### Q5. Users who have not created any habits

User's original query was missing the ON condition:

```sql
SELECT u.username, h.habit_name
FROM users u
LEFT JOIN habits h
WHERE h.user_id IS NULL;
```

Correct query:

```sql
SELECT
    u.username,
    h.habit_name
FROM users u
LEFT JOIN habits h
    ON u.user_id = h.user_id
WHERE h.habit_id IS NULL;
```

Expected result:

| username | habit_name |
|---|---|
| Priya | NULL |
| David | NULL |

**Learning point:** A LEFT JOIN needs an ON condition. Use IS NULL on a right-table column such as its primary key to find left-table rows without a match.

### Practice summary

| Practice set | Score |
|---|---:|
| Set 1 – Multiple choice | 5/5 |
| Set 2 – SQL query writing | 4/5 |
| **Total** | **9/10 (90%)** |

## 13. Interview Questions and Answers

### Q1. What is LEFT JOIN in MySQL?

LEFT JOIN returns all rows from the left table and matching rows from the right table. If there is no matching right-table row, the right-table columns contain NULL.

### Q2. What is the difference between INNER JOIN and LEFT JOIN?

INNER JOIN returns only matching rows from both tables. LEFT JOIN preserves every row from the left table, including rows without a match in the right table.

### Q3. What happens when there is no matching record in the right table?

The left-table row is still returned, and the selected right-table columns contain NULL.

### Q4. How can you find customers who have never placed an order?

Use LEFT JOIN and filter for NULL in a non-NULL right-table key:

```sql
SELECT c.customer_id, c.customer_name
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

### Q5. What is the purpose of the ON clause?

The ON clause defines the matching condition between the two tables.

### Q6. Can we use WHERE with LEFT JOIN?

Yes. WHERE filters the result. A condition on a right-table column can remove unmatched rows because that column is NULL for those rows.

### Q7. What is the difference between putting a condition in ON and WHERE?

A condition in ON controls which right-table rows match while preserving left-table rows. A condition in WHERE filters the resulting rows and may remove unmatched left-table rows.

### Q8. Can LEFT JOIN return duplicate-looking left-table values?

Yes. If one left-table row matches multiple right-table rows, the left-table values appear in multiple result rows.

### Q9. How do you check for NULL in MySQL?

Use `IS NULL` and `IS NOT NULL`, not `= NULL`.

```sql
WHERE column_name IS NULL;
```

### Q10. Does LEFT JOIN preserve all rows from the right table?

No. LEFT JOIN preserves all rows from the left table. To preserve all rows from the right table instead, reverse the table order or use RIGHT JOIN.

### Q11. What is an anti-join pattern?

An anti-join pattern finds rows in one table that have no matching row in another table. A common form is LEFT JOIN followed by `WHERE right_table.primary_key IS NULL`.

### Q12. Can LEFT JOIN be used with more than two tables?

Yes. Multiple LEFT JOIN clauses can be chained, each with its own ON condition. Join order and conditions matter to the result.

## 14. Final Revision Checklist

- [ ] I can explain LEFT JOIN in my own words.
- [ ] I can identify the left and right tables.
- [ ] I can write LEFT JOIN syntax with an ON condition.
- [ ] I understand why unmatched right-table columns become NULL.
- [ ] I can combine LEFT JOIN with WHERE.
- [ ] I can find users without habits using IS NULL.
- [ ] I understand the difference between INNER JOIN and LEFT JOIN.
- [ ] I understand the difference between conditions in ON and WHERE.
- [ ] I can explain why one left-table row may appear multiple times.
- [ ] I can answer the interview questions.

## 15. Lesson Completion

**Lesson 22 – LEFT JOIN: Completed**

- Practice Set 1: 5/5
- Practice Set 2: 4/5
- Overall: **9/10 (90%)**

**Next lesson:** Lesson 23 – RIGHT JOIN

**Revision reminder:** Include the ON condition in every JOIN query, and use IS NULL (not = NULL) when checking for missing matches.
