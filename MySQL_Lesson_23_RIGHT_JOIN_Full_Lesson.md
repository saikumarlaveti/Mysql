# MySQL Lesson 23 – RIGHT JOIN

## 1. Lesson Overview

**Topic:** RIGHT JOIN  
**Database:** MySQL 8.0  
**Status:** Completed

### Learning objectives
- Explain how RIGHT JOIN works.
- Write RIGHT JOIN queries using an ON condition.
- Understand NULL values in unmatched left-table columns.
- Combine RIGHT JOIN with WHERE.
- Find right-table records without matching left-table records.
- Compare INNER JOIN, LEFT JOIN, and RIGHT JOIN.
- Rewrite RIGHT JOIN using LEFT JOIN by reversing table order.

## 2. What is RIGHT JOIN?

`RIGHT JOIN` returns all rows from the right table and matching rows from the left table. If no matching row exists in the left table, the left-table columns contain `NULL`.

### Syntax

```sql
SELECT
    table1.column_name,
    table2.column_name
FROM table1
RIGHT JOIN table2
    ON table1.common_column = table2.common_column;
```

- `FROM table1` identifies the left table.
- `RIGHT JOIN table2` identifies the right table.
- `ON` specifies how rows are matched.
- `SELECT` chooses the output columns.

## 3. Example: Users and Habits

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
    u.username,
    h.habit_name
FROM users u
RIGHT JOIN habits h
    ON u.user_id = h.user_id;
```

### Expected result

| username | habit_name |
|---|---|
| Sai | Reading |
| Sai | Walking |
| Rahul | Meditation |
| NULL | Exercise |

Reading and Walking match Sai. Meditation matches Rahul. Exercise has `user_id = 4`, but no matching user exists. Exercise still appears because `habits` is the right table. Priya does not appear because RIGHT JOIN does not preserve unmatched left-table rows.

**Key idea:** RIGHT JOIN preserves every row from the right table.

## 4. INNER JOIN vs LEFT JOIN vs RIGHT JOIN

| JOIN type | Which rows are preserved? |
|---|---|
| INNER JOIN | Only rows that match in both tables |
| LEFT JOIN | All rows from the left table, plus matching right-table rows |
| RIGHT JOIN | All rows from the right table, plus matching left-table rows |

- INNER JOIN returns only matching user-habit pairs.
- LEFT JOIN preserves all users, including users without habits.
- RIGHT JOIN preserves all habits, including habits without a matching user.

## 5. RIGHT JOIN with Table Aliases

Aliases are shorter table names and make queries easier to read.

```sql
SELECT
    u.username,
    h.habit_name
FROM users AS u
RIGHT JOIN habits AS h
    ON u.user_id = h.user_id;
```

`u` represents `users`; `h` represents `habits`. The `AS` keyword is optional:

```sql
FROM users u
RIGHT JOIN habits h
```

Both forms are valid.

## 6. RIGHT JOIN with WHERE

**Requirement:** Display habits belonging to Sai.

```sql
SELECT
    u.username,
    h.habit_name
FROM users u
RIGHT JOIN habits h
    ON u.user_id = h.user_id
WHERE u.username = 'Sai';
```

Expected result:

| username | habit_name |
|---|---|
| Sai | Reading |
| Sai | Walking |

The WHERE condition filters the joined rows to Sai's habits.

## 7. Find Habits Without Matching Users

RIGHT JOIN can find records in the right table that do not have a matching record in the left table.

```sql
SELECT
    u.username,
    h.habit_name
FROM users u
RIGHT JOIN habits h
    ON u.user_id = h.user_id
WHERE u.user_id IS NULL;
```

Expected result:

| username | habit_name |
|---|---|
| NULL | Exercise |

How it works:
1. RIGHT JOIN preserves every habit.
2. Matching user rows are joined to their habits.
3. If no user matches, columns from `users` contain NULL.
4. `WHERE u.user_id IS NULL` selects only habits without a matching user.

Use a left-table column guaranteed to be non-NULL for a real matching row, such as its primary key.

### General pattern

```sql
SELECT right_table.columns
FROM left_table
RIGHT JOIN right_table
    ON left_table.related_column = right_table.related_column
WHERE left_table.primary_key IS NULL;
```

This is an anti-join pattern: it finds right-table rows without a matching left-table row.

## 8. Can RIGHT JOIN Be Converted into LEFT JOIN?

Yes. Reverse the table order and use LEFT JOIN to preserve the same set of rows.

### RIGHT JOIN version

```sql
SELECT
    u.username,
    h.habit_name
FROM users u
RIGHT JOIN habits h
    ON u.user_id = h.user_id;
```

### Equivalent LEFT JOIN version

```sql
SELECT
    u.username,
    h.habit_name
FROM habits h
LEFT JOIN users u
    ON h.user_id = u.user_id;
```

Both preserve every habit and include matching user information.

**Interview tip:** Many developers prefer LEFT JOIN because the preserved table is written first. RIGHT JOIN is still valid SQL.

## 9. Common Mistakes

### Mistake 1: Thinking RIGHT JOIN preserves the left table

RIGHT JOIN preserves all rows from the right table, not the left table.

### Mistake 2: Joining unrelated columns

Incorrect:

```sql
ON u.user_id = h.habit_id
```

Correct:

```sql
ON u.user_id = h.user_id
```

Choose matching columns based on the actual relationship.

### Mistake 3: Checking NULL on the wrong side

To find habits without matching users, this is incorrect:

```sql
WHERE h.user_id IS NULL
```

This checks whether the habit's own `user_id` is NULL. It does not reliably identify unmatched users.

Correct:

```sql
WHERE u.user_id IS NULL
```

The unmatched side is the left table (`users`), so check a left-table column.

### Mistake 4: Using `= NULL`

Incorrect:

```sql
WHERE u.user_id = NULL
```

Correct:

```sql
WHERE u.user_id IS NULL
```

Use `IS NULL` or `IS NOT NULL` to test for NULL.

### Mistake 5: Forgetting the ON condition

The ON condition defines how the tables are related and matched.

## 10. Important Points to Remember

1. RIGHT JOIN preserves all rows from the right table.
2. Matching rows from the left table are included.
3. Unmatched left-table columns contain NULL.
4. The table after `RIGHT JOIN` is the right table.
5. `ON` defines the matching condition.
6. `WHERE` filters the joined result.
7. To find unmatched right-table records, check a non-NULL left-table key with `IS NULL`.
8. One right-table row can match multiple left-table rows, producing multiple result rows.
9. RIGHT JOIN can be rewritten as LEFT JOIN by reversing table order.
10. Use `IS NULL`, not `= NULL`, for NULL checks.

## 11. Practice Questions and Reviewed Answers

### Practice Set 1 – Multiple Choice

**Score: 4/5**

| Question | Correct concept |
|---|---|
| Q1 | RIGHT JOIN preserves all rows from the right table. |
| Q2 | Unmatched left-table columns contain NULL. |
| Q3 | In `users RIGHT JOIN habits`, all habits are preserved. |
| Q4 | To find habits without matching users, use `WHERE u.user_id IS NULL`. |
| Q5 | RIGHT JOIN can be rewritten as LEFT JOIN by reversing table order. |

**Q4 correction:** The correct condition was `WHERE u.user_id IS NULL`, not `WHERE h.user_id IS NULL`. The unmatched row has NULL values on the left-table side.

### Practice Set 2 – SQL Query Writing

**Score: 4/5**

#### Q1. All habits and their users

Task: Display all habits, including habits without a matching user.

User's query was correct:

```sql
SELECT
    u.username,
    h.habit_name
FROM users u
RIGHT JOIN habits h
    ON u.user_id = h.user_id;
```

Expected result:

| username | habit_name |
|---|---|
| Sai | Reading |
| Sai | Walking |
| Rahul | Meditation |
| NULL | Exercise |

#### Q2. All departments and their employees

Task: Display all departments, including departments without employees.

User's query was correct:

```sql
SELECT
    e.employee_name,
    d.department_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.department_id;
```

Expected result:

| employee_name | department_name |
|---|---|
| Sai | IT |
| Priya | IT |
| Rahul | HR |
| David | Finance |
| NULL | Marketing |

#### Q3. All orders and their customers

Task: Display all orders, including orders without a matching customer.

User's query was correct:

```sql
SELECT
    c.customer_name,
    o.order_id,
    o.amount
FROM customers c
RIGHT JOIN orders o
    ON c.customer_id = o.customer_id;
```

Expected result:

| customer_name | order_id | amount |
|---|---:|---:|
| Sai | 101 | 1500 |
| Sai | 102 | 2000 |
| Rahul | 103 | 1000 |
| NULL | 104 | 2500 |

#### Q4. All courses and their students

Task: Display all courses, including courses without a matching student.

User's query was correct:

```sql
SELECT
    s.student_name,
    c.course_name
FROM students s
RIGHT JOIN courses c
    ON s.student_id = c.student_id;
```

Expected result:

| student_name | course_name |
|---|---|
| Sai | Java |
| Sai | MySQL |
| Rahul | Python |
| NULL | Spring Boot |

#### Q5. Habits without matching users

Task: Display only habits that do not have a matching user.

User's original query checked the wrong side:

```sql
SELECT
    u.username,
    h.habit_name
FROM users u
RIGHT JOIN habits h
    ON u.user_id = h.user_id
WHERE h.user_id IS NULL;
```

Correct query:

```sql
SELECT
    u.username,
    h.habit_name
FROM users u
RIGHT JOIN habits h
    ON u.user_id = h.user_id
WHERE u.user_id IS NULL;
```

Expected result:

| username | habit_name |
|---|---|
| NULL | Exercise |

**Learning point:** In RIGHT JOIN, unmatched rows from the right table have NULL values on the left-table side.

### Practice summary

| Practice set | Score |
|---|---:|
| Set 1 – Multiple choice | 4/5 |
| Set 2 – SQL query writing | 4/5 |
| **Total** | **8/10 (80%)** |

## 12. Interview Questions and Answers

### Q1. What is RIGHT JOIN in MySQL?

RIGHT JOIN returns all rows from the right table and matching rows from the left table. If no left-table row matches, the left-table columns contain NULL.

### Q2. What is the difference between LEFT JOIN and RIGHT JOIN?

LEFT JOIN preserves all rows from the left table. RIGHT JOIN preserves all rows from the right table.

### Q3. What happens when there is no matching record in the left table?

The right-table row is still returned, and the selected left-table columns contain NULL.

### Q4. How can you find habits that do not have a matching user?

Use RIGHT JOIN and check a non-NULL left-table key:

```sql
SELECT h.habit_id, h.habit_name
FROM users u
RIGHT JOIN habits h
    ON u.user_id = h.user_id
WHERE u.user_id IS NULL;
```

### Q5. What is the purpose of the ON clause?

The ON clause defines the matching condition between the two tables.

### Q6. Can we use WHERE with RIGHT JOIN?

Yes. WHERE filters the joined result. Conditions on the left-table columns can remove unmatched right-table rows.

### Q7. Can RIGHT JOIN be rewritten using LEFT JOIN?

Yes. Reverse the table order and use LEFT JOIN to preserve the same set of rows.

### Q8. Does RIGHT JOIN preserve all rows from both tables?

No. It preserves all rows from the right table and only matching rows from the left table.

### Q9. How do you check for NULL in MySQL?

Use `IS NULL` or `IS NOT NULL`, not `= NULL`.

### Q10. Which is generally preferred in query writing, LEFT JOIN or RIGHT JOIN?

Both are valid. LEFT JOIN is often preferred for readability because the preserved table appears first. A RIGHT JOIN can usually be rewritten as a LEFT JOIN by reversing table order.

### Q11. What is an anti-join pattern?

An anti-join pattern finds rows from one table that have no matching row in another table. For RIGHT JOIN, a common pattern is `WHERE left_table.primary_key IS NULL`.

### Q12. Can RIGHT JOIN be used with more than two tables?

Yes. Multiple JOIN clauses can be chained, each with its own ON condition. Join order and conditions affect the result.

## 13. Final Revision Checklist

- [ ] I can explain RIGHT JOIN in my own words.
- [ ] I can identify the left and right tables.
- [ ] I can write RIGHT JOIN syntax with an ON condition.
- [ ] I understand why unmatched left-table columns become NULL.
- [ ] I can combine RIGHT JOIN with WHERE.
- [ ] I can find unmatched right-table records using IS NULL.
- [ ] I understand the difference between INNER, LEFT, and RIGHT JOIN.
- [ ] I can rewrite RIGHT JOIN as LEFT JOIN by reversing table order.
- [ ] I can identify which side to check for NULL.
- [ ] I can answer the interview questions.

## 14. Lesson Completion

**Lesson 23 – RIGHT JOIN: Completed**

- Practice Set 1: 4/5
- Practice Set 2: 4/5
- Overall: **8/10 (80%)**

**Next lesson:** Lesson 24 – FULL OUTER JOIN (and how to emulate it in MySQL).

**Revision reminder:** For RIGHT JOIN, the right table is preserved. To find unmatched right-table rows, check a suitable left-table key with `IS NULL`.
