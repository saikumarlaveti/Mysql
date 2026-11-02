# MySQL Lesson 10 — ORDER BY and LIMIT

## Learning objectives

- Sort query results with `ORDER BY`, using `ASC` and `DESC`.
- Sort by multiple columns.
- Restrict returned rows with `LIMIT`.
- Skip rows with `OFFSET`.
- Use `LIMIT` and `OFFSET` for pagination.
- Combine `WHERE`, `ORDER BY`, and `LIMIT`.

## 1. Practice table: `employees`

These eight baseline rows are used for the lesson examples and exercises.

| emp_id | emp_name | department | salary | age | city |
|---:|---|---|---:|---:|---|
| 101 | Sai | IT | 50000 | 25 | Hyderabad |
| 102 | Ravi | HR | 35000 | 28 | Chennai |
| 103 | Priya | IT | 65000 | 26 | Bangalore |
| 104 | Kiran | Finance | 45000 | 30 | Hyderabad |
| 105 | Anil | IT | 55000 | 27 | Chennai |
| 106 | Sneha | HR | 40000 | 24 | Bangalore |
| 107 | Rahul | Finance | 60000 | 29 | Hyderabad |
| 108 | Divya | IT | 70000 | 25 | Pune |

> If your actual table has additional rows, results may differ.

## 2. `ORDER BY`

`ORDER BY` sorts the rows returned by a query.

### Ascending — `ASC`

`ASC` sorts values from low to high, or text from A to Z. Ascending is the default direction if you omit `ASC` or `DESC`.

```sql
SELECT *
FROM employees
ORDER BY salary ASC;
```

| emp_name | salary |
|---|---:|
| Ravi | 35000 |
| Sneha | 40000 |
| Kiran | 45000 |
| Sai | 50000 |
| Anil | 55000 |
| Rahul | 60000 |
| Priya | 65000 |
| Divya | 70000 |

### Descending — `DESC`

`DESC` sorts values from high to low, or text from Z to A.

```sql
SELECT *
FROM employees
ORDER BY salary DESC;
```

The first three employees are Divya (70000), Priya (65000), and Rahul (60000).

### Sort by a text column

```sql
SELECT emp_name, department
FROM employees
ORDER BY emp_name ASC;
```

## 3. Sort by multiple columns

SQL uses the second sort column when rows tie on the first sort column.

```sql
SELECT *
FROM employees
ORDER BY department ASC, salary DESC;
```

This sorts departments alphabetically and sorts salaries from highest to lowest within each department. For example, Finance employees appear as Rahul (60000), then Kiran (45000).

## 4. `LIMIT`

`LIMIT` restricts how many rows a query returns.

### Three highest-paid employees

```sql
SELECT emp_name, salary
FROM employees
ORDER BY salary DESC
LIMIT 3;
```

| emp_name | salary |
|---|---:|
| Divya | 70000 |
| Priya | 65000 |
| Rahul | 60000 |

### Two lowest-paid employees

```sql
SELECT emp_name, salary
FROM employees
ORDER BY salary ASC
LIMIT 2;
```

| emp_name | salary |
|---|---:|
| Ravi | 35000 |
| Sneha | 40000 |

> `LIMIT` without `ORDER BY` does not guarantee which rows will be returned. Use `ORDER BY` when you need specific top/bottom rows.

## 5. `OFFSET`

`OFFSET` skips a specified number of rows from the result.

```sql
SELECT *
FROM employees
ORDER BY emp_id ASC
LIMIT 3 OFFSET 3;
```

This skips the first three employees and returns the next three: employee IDs `104`, `105`, and `106`.

### `LIMIT` and `OFFSET` together

```sql
SELECT emp_name, salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

This skips the highest-paid employee and returns the next one: Priya, salary `65000`.

- `LIMIT 1`: return one row.
- `OFFSET 1`: skip one row first.

## 6. Pagination

Pagination retrieves a large result set in smaller pages.

**Formula:**

```text
OFFSET = (page_number - 1) * page_size
```

### Page 2, three employees per page

```sql
SELECT *
FROM employees
ORDER BY emp_id ASC
LIMIT 3 OFFSET 3;
```

Calculation: `(2 - 1) * 3 = 3`. Expected employee IDs: `104`, `105`, `106`.

### Page 3, two employees per page

```sql
SELECT *
FROM employees
ORDER BY emp_id ASC
LIMIT 2 OFFSET 4;
```

Calculation: `(3 - 1) * 2 = 4`. Expected employee IDs: `105`, `106`.

| Page | Page size | OFFSET | SQL ending |
|---:|---:|---:|---|
| 1 | 3 | 0 | `LIMIT 3 OFFSET 0` |
| 2 | 3 | 3 | `LIMIT 3 OFFSET 3` |
| 3 | 3 | 6 | `LIMIT 3 OFFSET 6` |
| 1 | 2 | 0 | `LIMIT 2 OFFSET 0` |
| 2 | 2 | 2 | `LIMIT 2 OFFSET 2` |
| 3 | 2 | 4 | `LIMIT 2 OFFSET 4` |

Use a stable `ORDER BY` for pagination. A unique column such as `emp_id` helps make page boundaries predictable.

## 7. Combine `WHERE`, `ORDER BY`, and `LIMIT`

The logical operations are: filter matching rows with `WHERE`, sort them with `ORDER BY`, then select rows using `LIMIT` and `OFFSET`.

### Two highest-paid IT employees

```sql
SELECT emp_name, department, salary
FROM employees
WHERE department = 'IT'
ORDER BY salary DESC
LIMIT 2;
```

| emp_name | department | salary |
|---|---|---:|
| Divya | IT | 70000 |
| Priya | IT | 65000 |

### Hyderabad employees, highest salary first

```sql
SELECT emp_name, city, salary
FROM employees
WHERE city = 'Hyderabad'
ORDER BY salary DESC;
```

Expected order: Rahul (60000), Sai (50000), Kiran (45000).

### Employees from IT or Finance

```sql
SELECT *
FROM employees
WHERE department IN ('IT', 'Finance')
ORDER BY department ASC, salary DESC;
```

This includes only IT and Finance employees. Departments are sorted alphabetically, then salaries are sorted descending within each department.

## 8. Common mistakes

### Mistake 1: Wrong sort direction

For `emp_id` ascending, use:

```sql
SELECT *
FROM employees
ORDER BY emp_id ASC;
```

`DESC` would reverse the requested order.

### Mistake 2: Filtering the wrong department

For IT or Finance:

```sql
WHERE department IN ('IT', 'Finance')
```

### Mistake 3: Confusing `LIMIT` and `OFFSET`

- `LIMIT 2` returns up to two rows.
- `LIMIT 1 OFFSET 1` skips one row and returns the next row.
- `LIMIT 3 OFFSET 3` skips three rows and returns the next three rows.

### Mistake 4: Incorrect page offset

For page 3 with a page size of 2, the offset is 4, not 2:

```sql
LIMIT 2 OFFSET 4
```

### Mistake 5: Returning unrequested columns

If a question requests only `emp_name`, `department`, and `salary`, select only those columns instead of using `SELECT *`.

## 9. Revision cheat sheet

| Goal | SQL pattern |
|---|---|
| Lowest to highest | `ORDER BY salary ASC` |
| Highest to lowest | `ORDER BY salary DESC` |
| Sort by two columns | `ORDER BY department ASC, salary DESC` |
| First three rows | `LIMIT 3` |
| Skip one, return one | `LIMIT 1 OFFSET 1` |
| Page 2, page size 3 | `LIMIT 3 OFFSET 3` |
| Page 3, page size 2 | `LIMIT 2 OFFSET 4` |
| Filter, sort, limit | `WHERE ... ORDER BY ... LIMIT ...` |

## 10. Practice questions and solutions

Use the eight baseline rows from the beginning of this file.

### Q1. Sort all employees by salary ascending.

```sql
SELECT *
FROM employees
ORDER BY salary ASC;
```

### Q2. Sort all employees by age descending.

```sql
SELECT *
FROM employees
ORDER BY age DESC;
```

### Q3. Display employee names and departments alphabetically by employee name.

```sql
SELECT emp_name, department
FROM employees
ORDER BY emp_name ASC;
```

### Q4. Display the three highest-paid employees.

```sql
SELECT emp_name, salary
FROM employees
ORDER BY salary DESC
LIMIT 3;
```

Expected: Divya (70000), Priya (65000), Rahul (60000).

### Q5. Display the two lowest-paid employees.

```sql
SELECT emp_name, salary
FROM employees
ORDER BY salary ASC
LIMIT 2;
```

Expected: Ravi (35000), Sneha (40000).

### Q6. Sort by department ascending and salary descending.

```sql
SELECT *
FROM employees
ORDER BY department ASC, salary DESC;
```

### Q7. Display the four oldest employees.

```sql
SELECT emp_name, age
FROM employees
ORDER BY age DESC
LIMIT 4;
```

Expected: Kiran (30), Rahul (29), Ravi (28), Anil (27).

### Q8. Return the third, fourth, and fifth rows by salary descending.

```sql
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 3 OFFSET 2;
```

### Q9. Return the second-highest-paid employee.

```sql
SELECT emp_name, salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

Expected: Priya, `65000`.

### Q10. Display IT employees from highest to lowest salary.

```sql
SELECT emp_name, department, salary
FROM employees
WHERE department = 'IT'
ORDER BY salary DESC;
```

### Q11. Display Hyderabad employees from highest to lowest salary.

```sql
SELECT emp_name, city, salary
FROM employees
WHERE city = 'Hyderabad'
ORDER BY salary DESC;
```

Expected: Rahul (60000), Sai (50000), Kiran (45000).

### Q12. Sort employees by age ascending, then salary descending.

```sql
SELECT *
FROM employees
ORDER BY age ASC, salary DESC;
```

### Q13. Return the third-highest-paid employee.

```sql
SELECT emp_name, salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 2;
```

Expected: Rahul, `60000`.

### Q14. Retrieve page 2 with three employees per page, sorted by employee ID ascending.

```sql
SELECT *
FROM employees
ORDER BY emp_id ASC
LIMIT 3 OFFSET 3;
```

Expected employee IDs: `104`, `105`, `106`.

### Q15. Retrieve the two highest-paid IT employees and show the requested columns.

```sql
SELECT emp_name, department, salary
FROM employees
WHERE department = 'IT'
ORDER BY salary DESC
LIMIT 2;
```

Expected: Divya (70000), Priya (65000).

### Q16. Retrieve the first three employees by salary ascending.

```sql
SELECT *
FROM employees
ORDER BY salary ASC
LIMIT 3;
```

Expected: Ravi (35000), Sneha (40000), Kiran (45000).

### Q17. Retrieve IT or Finance employees, sorted by department ascending and salary descending.

```sql
SELECT *
FROM employees
WHERE department IN ('IT', 'Finance')
ORDER BY department ASC, salary DESC;
```

### Q18. Display the three youngest employees.

```sql
SELECT emp_name, age
FROM employees
ORDER BY age ASC, emp_id ASC
LIMIT 3;
```

Expected: Sneha (24), Sai (25), Divya (25). The secondary sort by `emp_id` makes the tie order predictable.

### Q19. Skip the first five employees and retrieve the next three by employee ID ascending.

```sql
SELECT *
FROM employees
ORDER BY emp_id ASC
LIMIT 3 OFFSET 5;
```

Expected employee IDs: `106`, `107`, `108`.

### Q20. Retrieve page 3 with two employees per page, sorted by employee ID ascending.

```sql
SELECT *
FROM employees
ORDER BY emp_id ASC
LIMIT 2 OFFSET 4;
```

Expected employee IDs: `105`, `106`.

## 11. Interview questions

**1. What is the purpose of `ORDER BY`?**  
It sorts query results by one or more columns in ascending or descending order.

**2. What is the default sort direction?**  
Ascending (`ASC`) when no direction is specified.

**3. What does `LIMIT` do?**  
It restricts the number of rows returned by a query.

**4. What does `OFFSET` do?**  
It skips a specified number of rows before returning the limited result.

**5. How do you calculate the offset for a page?**  
`(page_number - 1) * page_size`.

**6. Why should pagination use `ORDER BY`?**  
Without a predictable order, rows may appear on different pages inconsistently. A unique ordering column, such as `emp_id`, helps keep pagination stable.

**7. Can you combine `WHERE`, `ORDER BY`, and `LIMIT`?**  
Yes. Filter rows, sort the matches, and then limit the returned rows.

---

## Lesson 10 complete

You should now be able to sort results, select top/bottom rows, and implement basic pagination in MySQL.

**Next lesson:** MySQL Lesson 11 — Aggregate Functions: `COUNT()`, `SUM()`, `AVG()`, `MIN()`, and `MAX()`.
