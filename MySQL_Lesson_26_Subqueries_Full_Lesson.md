# MySQL Lesson 26 – Subqueries: Scalar, Row, and Table Subqueries

**Status: Completed**

## 1. What is a subquery?
A subquery is a SQL query written inside another SQL query (nested query). The inner query returns information; the outer query uses it.

```sql
SELECT column_name
FROM table_name
WHERE column_name = (
    SELECT column_name
    FROM another_table
    WHERE condition
);
```

### Example data

**employees**

| id | employee_name | salary | department_id |
|---:|---|---:|---:|
| 1 | Sai | 30000 | 1 |
| 2 | Rahul | 45000 | 2 |
| 3 | Priya | 35000 | 1 |
| 4 | Arjun | 50000 | 3 |

**departments**

| department_id | department_name |
|---:|---|
| 1 | IT |
| 2 | HR |
| 3 | Finance |
| 4 | Marketing |

Marketing has no employees.

Find employees in IT:

```sql
SELECT employee_name
FROM employees
WHERE department_id = (
    SELECT department_id
    FROM departments
    WHERE department_name = 'IT'
);
```

The inner query returns department ID 1; the outer query returns Sai and Priya.

## 2. Types of subqueries

| Type | Returns |
|---|---|
| Scalar | One column and at most one row (one value) |
| Row | One row with multiple columns |
| Table | A result set with one or more rows and columns |

### 2.1 Scalar subquery

Find employees earning more than average salary:

```sql
SELECT employee_name, salary
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

Average salary = (30000 + 45000 + 35000 + 50000) / 4 = 40000.

Expected result: Rahul (45000), Arjun (50000).

A scalar subquery used in a scalar comparison must return one column and no more than one row. Multiple rows cause an error in this context; no rows produce NULL.

Other examples:

```sql
-- Employees earning more than the highest salary in department 1
SELECT employee_name, salary
FROM employees
WHERE salary > (
    SELECT MAX(salary)
    FROM employees
    WHERE department_id = 1
);
```

Department 1's maximum is 35000; result: Rahul and Arjun.

```sql
-- Employees earning less than average salary
SELECT employee_name, salary
FROM employees
WHERE salary < (
    SELECT AVG(salary)
    FROM employees
);
```

Result: Sai (30000), Priya (35000).

```sql
-- Employee(s) with the highest salary
SELECT employee_name
FROM employees
WHERE salary = (
    SELECT MAX(salary)
    FROM employees
);
```

Result: Arjun.

```sql
-- Employee(s) with the minimum salary
SELECT employee_name
FROM employees
WHERE salary = (
    SELECT MIN(salary)
    FROM employees
);
```

Result: Sai.

### 2.2 Row subquery

A row subquery returns one row with multiple columns. Compare tuples in matching column order.

```sql
SELECT employee_name, department_id, salary
FROM employees
WHERE (department_id, salary) = (
    SELECT department_id, salary
    FROM employees
    WHERE employee_name = 'Sai'
);
```

The inner query returns `(1, 30000)`.

Find employee(s) whose department ID and salary match Priya:

```sql
SELECT employee_name, department_id, salary
FROM employees
WHERE (department_id, salary) = (
    SELECT department_id, salary
    FROM employees
    WHERE employee_name = 'Priya'
);
```

Expected result: Priya, department 1, salary 35000.

### 2.3 Table subquery / derived table

A subquery in the `FROM` clause is called a derived table. In MySQL, it must have an alias.

```sql
SELECT department_id, average_salary
FROM (
    SELECT department_id, AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
) AS department_summary;
```

Inner result:

| department_id | average_salary |
|---:|---:|
| 1 | 32500 |
| 2 | 45000 |
| 3 | 50000 |

Filter departments whose average salary is greater than 40000:

```sql
SELECT department_id, average_salary
FROM (
    SELECT department_id, AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
) AS avgSalary
WHERE average_salary > 40000;
```

Result: department 2 (45000), department 3 (50000).

Find department names and average salaries greater than 30000:

```sql
SELECT department_name, average_salary
FROM (
    SELECT
        d.department_name,
        AVG(e.salary) AS average_salary
    FROM employees e
    INNER JOIN departments d
        ON e.department_id = d.department_id
    GROUP BY d.department_id, d.department_name
) AS department_summary
WHERE average_salary > 30000;
```

Result: IT 32500, HR 45000, Finance 50000.

Remember: `average_salary` is a column alias; `department_summary` is the derived-table alias.

## 3. Correlated subqueries

A correlated subquery refers to a column from the outer query. Its inner query depends on the current outer row.

Find employees earning more than the average salary of their own department:

```sql
SELECT employee_name, salary, department_id
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

Department averages:
- IT: (30000 + 35000) / 2 = 32500
- HR: 45000
- Finance: 50000

Expected result: Priya (35000, department 1).

The correlation is established by `e2.department_id = e.department_id`. The inner query calculates the average for the department belonging to the current outer employee.

An `EXISTS` version:

```sql
SELECT e.employee_name, e.salary
FROM employees e
WHERE EXISTS (
    SELECT 1
    FROM employees e2
    WHERE e2.department_id = e.department_id
    GROUP BY e2.department_id
    HAVING e.salary > AVG(e2.salary)
);
```

The scalar correlated version is simpler for this particular task.

## 4. EXISTS and NOT EXISTS

- `EXISTS` is true if the inner query returns at least one row.
- `NOT EXISTS` is true if the inner query returns no rows.
- `SELECT 1` is commonly used because the selected value does not matter; only row existence matters.

Find departments with no employees:

```sql
SELECT d.department_id, d.department_name
FROM departments d
WHERE NOT EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.department_id
);
```

Expected result: department 4, Marketing.

The outer table is `departments` because we need to examine every department, including those with no employees. For Marketing, the inner query finds no matching employee, so `NOT EXISTS` is true.

The following also works:

```sql
SELECT department_id, department_name
FROM departments d
WHERE NOT EXISTS (
    SELECT department_id
    FROM employees e
    WHERE d.department_id = e.department_id
);
```

`EXISTS` checks whether a row exists, not which column is selected.

## 5. IN and NOT IN

- `IN` checks whether a value matches any value returned by a list or subquery.
- `NOT IN` checks whether a value is absent from that set.
- Be careful when a `NOT IN` subquery can return NULL: SQL's three-valued logic can cause unexpected results. `NOT EXISTS` is often safer for anti-matching queries.

Example:

```sql
SELECT employee_name
FROM employees
WHERE department_id IN (
    SELECT department_id
    FROM departments
    WHERE department_name IN ('IT', 'Finance')
);
```

Find departments not assigned to any employee:

```sql
SELECT department_id, department_name
FROM departments
WHERE department_id NOT IN (
    SELECT department_id
    FROM employees
);
```

For nullable values, prefer the `NOT EXISTS` query above.

## 6. Practice questions, learner attempts, and corrections

### Knowledge check – 5/5
1. Definition of subquery – correct.
2. Scalar subquery returns one value – correct.
3. `AVG()` inner query returns one average value – correct.
4. One row with multiple columns is a row subquery – correct.
5. Table subquery in `FROM` – correct.

### Mixed practice – 5/5
1. `AVG(salary)` subquery is scalar – correct.
2. One-row `(department_id, salary)` result is a row subquery – correct.
3. Subquery in `FROM` is a derived table – correct.
4. Maximum salary in department 1 is 35000 – correct.
5. Average salary greater than 40000 returns departments 2 and 3 – correct.

### Query-writing practice

**Q1. Employees earning more than minimum salary.** Learner's correct answer:

```sql
SELECT employee_name, salary
FROM employees
WHERE salary > (
    SELECT MIN(salary)
    FROM employees
);
```

Result: Rahul, Priya, Arjun.

**Q2. Employee(s) earning the maximum salary.** Learner initially used `>=`; corrected to `=` because the task asks for equality with the maximum:

```sql
SELECT employee_name, salary
FROM employees
WHERE salary = (
    SELECT MAX(salary)
    FROM employees
);
```

Result: Arjun. `>=` happened to return the same row for this data, but `=` expresses the requested comparison.

**Q3. Employees earning less than average salary.** Learner's correct answer:

```sql
SELECT employee_name, salary
FROM employees
WHERE salary < (
    SELECT AVG(salary)
    FROM employees
);
```

Result: Sai and Priya.

**Q4. Department names and average salary greater than 30000, using a derived table and join.** After correcting a misspelled column and completing the filter, learner wrote:

```sql
SELECT department_name, average_salary
FROM (
    SELECT
        d.department_name,
        AVG(e.salary) AS average_salary
    FROM employees e
    INNER JOIN departments d
        ON e.department_id = d.department_id
    GROUP BY d.department_id, d.department_name
) AS department_summary
WHERE average_salary > 30000;
```

Result: IT 32500, HR 45000, Finance 50000.

**Q5. Employees earning more than their own department average.** Corrected query:

```sql
SELECT employee_name, salary, department_id
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

Result: Priya only.

**Q6. EXISTS version of the department-average query.** Learner initially supplied the scalar correlated version, which is valid for the task. The demonstrated EXISTS form:

```sql
SELECT e.employee_name, e.salary
FROM employees e
WHERE EXISTS (
    SELECT 1
    FROM employees e2
    WHERE e2.department_id = e.department_id
    GROUP BY e2.department_id
    HAVING e.salary > AVG(e2.salary)
);
```

**Q7. Departments with no employees.** Learner initially used the wrong outer table and misspelled `EXISTS`. Corrected query:

```sql
SELECT department_id, department_name
FROM departments d
WHERE NOT EXISTS (
    SELECT 1
    FROM employees e
    WHERE d.department_id = e.department_id
);
```

Result: Marketing, department 4.

### Final revision MCQs – 4/5
1. Scalar subquery – correct.
2. Correlated subquery – correct.
3. `NOT EXISTS` – correct.
4. `IN` vs `EXISTS` – correct.
5. Derived-table alias – initially incorrect. Correction: `department_summary` names the derived table; `average_salary` is a column alias.

### Initial hands-on assessment – 3/5 (60%)
1. Scalar subquery – 1/1, correct.
2. Row subquery – 0.5/1; learner omitted `FROM employees` in the inner query. Corrected by adding the table source.
3. Derived table – 0.5/1; learner omitted `department_id`, used an alias in the wrong query scope, and omitted the derived-table alias. Corrected by selecting the required columns in the inner query and filtering the derived table in the outer query.
4. Correlated subquery – 0.5/1; learner's attempt used an unsuitable alias/selection. Corrected by comparing the outer salary with the inner average for the same department.
5. `NOT EXISTS` – 0.5/1; learner started from employees and had a syntax typo. Corrected by starting from departments and checking employees.

### Weak-area revision – 4/4 (100%)

**Q1. Row subquery matching Priya's department ID and salary. Learner's correct answer:**

```sql
SELECT employee_name, department_id, salary
FROM employees
WHERE (department_id, salary) = (
    SELECT department_id, salary
    FROM employees
    WHERE employee_name = 'Priya'
);
```

**Q2. Derived table: departments whose average salary is greater than 40000. Learner's correct answer:**

```sql
SELECT department_id, average_salary
FROM (
    SELECT department_id, AVG(salary) AS average_salary
    FROM employees
    GROUP BY department_id
) AS avgSalary
WHERE average_salary > 40000;
```

**Q3. Correlated subquery: employees earning more than their own department average. Learner's correct answer:**

```sql
SELECT employee_name, salary, department_id
FROM employees e1
WHERE e1.salary > (
    SELECT AVG(salary)
    FROM employees e2
    WHERE e1.department_id = e2.department_id
);
```

Result: Priya.

**Q4. NOT EXISTS: departments without employees. Learner's correct answer:**

```sql
SELECT department_id, department_name
FROM departments d
WHERE NOT EXISTS (
    SELECT department_id
    FROM employees e
    WHERE d.department_id = e.department_id
);
```

Result: Marketing.

### Final concept question – 1/1
Question: What is the main difference between a normal subquery and a correlated subquery?

Learner answered B correctly: a correlated subquery depends on the outer query, while a normal subquery can execute independently.

## 7. Assessment summary

| Assessment | Score |
|---|---:|
| Knowledge check | 5/5 |
| Mixed practice | 5/5 |
| Final revision MCQs | 4/5 |
| Initial hands-on assessment | 3/5 |
| Weak-area revision | 4/4 |
| Final concept question | 1/1 |

These are separate assessment activities, so they should not be combined into a single percentage. The four initially difficult areas—row subqueries, derived tables, correlated subqueries, and `NOT EXISTS`—were each answered correctly during revision.

## 8. Interview questions and answers

**1. What is a subquery?**  
A query nested inside another SQL query. The outer query uses the inner query's result.

**2. What is a scalar subquery?**  
A subquery returning one column and at most one row, producing one value.

**3. What is a row subquery?**  
A subquery returning one row with multiple columns.

**4. What is a table subquery?**  
A subquery returning a result set that can be used as a table expression.

**5. What is a derived table?**  
A subquery in the `FROM` clause. In MySQL, it needs an alias.

**6. What is a correlated subquery?**  
A subquery that references a column from the outer query and depends on the current outer row.

**7. What is the difference between IN and EXISTS?**  
`IN` compares a value against values returned by a list or subquery. `EXISTS` checks whether the subquery returns at least one row.

**8. What is the difference between EXISTS and NOT EXISTS?**  
`EXISTS` is true when at least one row exists; `NOT EXISTS` is true when no row exists.

**9. Why can NOT IN behave unexpectedly when NULL is present?**  
Comparisons involving NULL can evaluate to UNKNOWN. `NOT EXISTS` is often safer for checking that no matching row exists.

**10. How do you find employees earning more than their department average?**  
Use a correlated subquery:

```sql
SELECT e.employee_name, e.salary
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

## 9. Revision checklist

- [ ] Explain what a subquery is.
- [ ] Identify scalar, row, and table subqueries.
- [ ] Write scalar subqueries with `AVG()`, `MAX()`, and `MIN()`.
- [ ] Compare multiple columns using a row subquery.
- [ ] Create a derived table in `FROM` and give it an alias.
- [ ] Distinguish a column alias from a derived-table alias.
- [ ] Write correlated subqueries using outer and inner aliases.
- [ ] Use `EXISTS` and `NOT EXISTS`.
- [ ] Explain the difference between `IN` and `EXISTS`.
- [ ] Explain why `NOT IN` needs care when NULL values are possible.
- [ ] Find departments that have no employees.

## 10. Key takeaways

1. A subquery is a query inside another query.
2. Scalar subqueries return one value; row subqueries return one row with multiple columns.
3. A subquery in `FROM` acts as a derived table and needs an alias in MySQL.
4. A correlated subquery refers to the outer query.
5. `EXISTS` checks whether rows exist; `NOT EXISTS` checks that none exist.
6. `IN` compares a value with a set of values.
7. Be cautious with `NOT IN` when NULL may appear in the subquery result.

**Next lesson: MySQL Lesson 27 – Correlated Subqueries, EXISTS vs IN.**
