# MySQL Lesson 13 --- WHERE vs HAVING and Query Execution Order

## Lesson overview

In this lesson, you will learn the difference between filtering
individual rows and filtering groups. You will also learn the logical
processing order MySQL uses to interpret a SELECT query.

By the end of this lesson, you should be able to: - Explain `WHERE`. -
Explain `HAVING`. - Identify when to use each clause. - Use `WHERE` and
`HAVING` in the same query. - Explain why aggregate functions cannot be
used directly in `WHERE`. - Understand the logical order of `FROM`,
`WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `ORDER BY`, and `LIMIT`. - Use
sorting and limiting correctly in grouped queries.

------------------------------------------------------------------------

## 1. Example table

We will continue using the same `employees` table.

    emp_id emp_name   department     salary   age city
  -------- ---------- ------------ -------- ----- -----------
       101 Sai        IT              50000    25 Hyderabad
       102 Ravi       HR              35000    28 Chennai
       103 Priya      IT              65000    26 Bangalore
       104 Kiran      Finance         45000    30 Hyderabad
       105 Anil       IT              55000    27 Chennai
       106 Sneha      HR              40000    24 Bangalore
       107 Rahul      Finance         60000    29 Hyderabad
       108 Divya      IT              70000    25 Pune

## 2. What is WHERE?

`WHERE` filters individual rows from the source data. Only rows that
satisfy the condition continue through the logical query processing.

Example: Display employees whose salary is greater than 50000.

``` sql
SELECT *
FROM employees
WHERE salary > 50000;
```

Result:

    emp_id emp_name   department     salary   age city
  -------- ---------- ------------ -------- ----- -----------
       103 Priya      IT              65000    26 Bangalore
       107 Rahul      Finance         60000    29 Hyderabad
       108 Divya      IT              70000    25 Pune

Employees with salary 50000 are not included because the condition is
strictly greater than 50000.

### More row-level WHERE examples

Employees older than 25:

``` sql
SELECT emp_name, age
FROM employees
WHERE age > 25;
```

Employees from Hyderabad:

``` sql
SELECT emp_name, city
FROM employees
WHERE city = 'Hyderabad';
```

Employees who are older than 25 and earn more than 40000:

``` sql
SELECT emp_name, age, salary
FROM employees
WHERE age > 25
  AND salary > 40000;
```

`WHERE` can be used whether or not a query has `GROUP BY`.

## 3. What is HAVING?

`HAVING` filters groups. It is commonly used after `GROUP BY` when the
condition depends on an aggregate result.

Example: Display departments whose average salary is greater than 50000.

``` sql
SELECT department, AVG(salary) AS average_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000;
```

Result:

  department     average_salary
  ------------ ----------------
  Finance                 52500
  IT                      60000

The query first forms department groups, calculates each group's
average, and then keeps groups whose average is greater than 50000.

## 4. WHERE vs HAVING --- the key difference

  -----------------------------------------------------------------------
  WHERE                               HAVING
  ----------------------------------- -----------------------------------
  Filters individual rows             Filters groups

  Applied before grouping in logical  Applied after grouping
  query processing                    

  Commonly tests normal column values Commonly tests aggregate results

  Aggregate functions cannot be used  Can use aggregate functions
  directly in its condition in the    
  same query block                    

  Can be used without `GROUP BY`      Can be used with or without
                                      explicit `GROUP BY` in MySQL
  -----------------------------------------------------------------------

A useful way to think about them:

-   `WHERE`: Which employee records should be considered?
-   `HAVING`: Which department or city groups should remain after
    aggregation?

## 5. Why aggregate functions cannot be used directly in WHERE

Consider this incorrect query:

``` sql
SELECT department, AVG(salary) AS average_salary
FROM employees
WHERE AVG(salary) > 50000
GROUP BY department;
```

This is invalid because `WHERE` is logically evaluated before the groups
and their averages are calculated. At the row-filtering stage, there is
no department average to test.

Use `HAVING`:

``` sql
SELECT department, AVG(salary) AS average_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000;
```

Remember: - Row-level condition → `WHERE`. - Aggregate/group-level
condition → `HAVING`.

## 6. Use WHERE and HAVING in the same query

A query can contain both clauses because they solve different problems.

Question:

"Find departments whose total salary is greater than 100000, considering
only employees whose salary is greater than 40000."

``` sql
SELECT department, SUM(salary) AS total_salary
FROM employees
WHERE salary > 40000
GROUP BY department
HAVING SUM(salary) > 100000;
```

Result:

  department     total_salary
  ------------ --------------
  Finance              105000
  IT                   240000

### Understand the query step by step

**Step 1 --- FROM**

``` sql
FROM employees
```

The source is the employees table.

**Step 2 --- WHERE**

``` sql
WHERE salary > 40000
```

Rows with salary 40000 or below are excluded. Ravi (35000) and Sneha
(40000) are removed.

**Step 3 --- GROUP BY**

``` sql
GROUP BY department
```

The remaining employees are separated into department groups.

**Step 4 --- Aggregate calculation**

``` sql
SUM(salary)
```

MySQL calculates the total salary for each remaining department group.

**Step 5 --- HAVING**

``` sql
HAVING SUM(salary) > 100000
```

Only groups with a total greater than 100000 remain.

## 7. More examples using both WHERE and HAVING

### Example A --- Average salary by city

Question: Calculate the average salary in each city using only employees
whose salary is greater than 40000. Show cities whose resulting average
is greater than 45000.

``` sql
SELECT city, AVG(salary) AS average_salary
FROM employees
WHERE salary > 40000
GROUP BY city
HAVING AVG(salary) > 45000;
```

Result:

  city          average_salary
  ----------- ----------------
  Hyderabad              52500
  Bangalore              65000
  Pune                   70000

### Example B --- Count employees by department

Question: Count employees older than 25 in each department. Display
departments with at least two qualifying employees.

``` sql
SELECT department, COUNT(*) AS employee_count
FROM employees
WHERE age > 25
GROUP BY department
HAVING COUNT(*) >= 2;
```

Result:

  department     employee_count
  ------------ ----------------
  Finance                     2
  IT                          2

### Example C --- Maximum salary in Hyderabad departments

Question: For Hyderabad employees, display each department's maximum
salary, but only if the maximum is greater than 45000.

``` sql
SELECT department, MAX(salary) AS maximum_salary
FROM employees
WHERE city = 'Hyderabad'
GROUP BY department
HAVING MAX(salary) > 45000;
```

Result:

  department     maximum_salary
  ------------ ----------------
  IT                      50000
  Finance                 60000

## 8. SQL logical query execution order

A SELECT query is written in a particular syntax order, but its clauses
are logically processed in a different order.

For the clauses in this lesson, the simplified logical order is:

1.  `FROM`
2.  `WHERE`
3.  `GROUP BY`
4.  `HAVING`
5.  `SELECT`
6.  `ORDER BY`
7.  `LIMIT`

### Visual sequence

``` text
FROM
  ↓
WHERE
  ↓
GROUP BY
  ↓
HAVING
  ↓
SELECT
  ↓
ORDER BY
  ↓
LIMIT
```

This is the logical processing order used to understand query semantics.
It is not necessarily the physical order of operations chosen by the
MySQL optimizer. The optimizer may choose a different execution plan
while preserving the query's required result.

## 9. Understand every logical stage

### Stage 1 --- FROM

Identifies the source table or tables.

``` sql
FROM employees
```

### Stage 2 --- WHERE

Filters individual rows.

``` sql
WHERE salary > 40000
```

### Stage 3 --- GROUP BY

Forms groups from the remaining rows.

``` sql
GROUP BY department
```

### Stage 4 --- HAVING

Filters the groups.

``` sql
HAVING AVG(salary) > 50000
```

### Stage 5 --- SELECT

Determines which expressions and columns are returned.

``` sql
SELECT department, AVG(salary) AS average_salary
```

### Stage 6 --- ORDER BY

Sorts the resulting rows.

``` sql
ORDER BY average_salary DESC
```

### Stage 7 --- LIMIT

Restricts the number of rows returned.

``` sql
LIMIT 2
```

## 10. Complete query --- follow the execution order

``` sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
WHERE salary > 40000
GROUP BY department
HAVING AVG(salary) > 50000
ORDER BY avg_salary DESC
LIMIT 2;
```

Interpretation:

1.  Read rows from `employees`.
2.  Keep only rows with salary greater than 40000.
3.  Group the remaining rows by department.
4.  Calculate each department's average salary.
5.  Keep departments whose average is greater than 50000.
6.  Return the department and average salary.
7.  Sort from highest average to lowest.
8.  Return at most two rows.

Result:

  department     avg_salary
  ------------ ------------
  IT                  62500
  Finance             52500

The IT average is 62500 here because the employee with salary 40000 is
excluded before grouping. The Finance average remains 52500.

## 11. ORDER BY and LIMIT --- understand "top N"

`LIMIT` controls how many rows are returned. It does not determine which
rows are highest or lowest.

This query returns at most two groups, but it does not guarantee that
they have the highest averages:

``` sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
LIMIT 2;
```

For the top two departments by average salary, sort first:

``` sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
ORDER BY avg_salary DESC
LIMIT 2;
```

Result:

  department     avg_salary
  ------------ ------------
  IT                  60000
  Finance             52500

Use `ASC` for lowest to highest and `DESC` for highest to lowest.

## 12. SELECT aliases and clause order

An alias is a temporary name assigned to a selected expression.

``` sql
SELECT SUM(salary) AS total_salary
FROM employees;
```

In MySQL, a SELECT alias can be referenced in `ORDER BY` and `HAVING`.

Example:

``` sql
SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department
HAVING total_salary > 100000
ORDER BY total_salary DESC;
```

A SELECT alias cannot normally be referenced by `WHERE` in the same
query block because `WHERE` is logically processed before `SELECT`.

For example, this is not valid:

``` sql
SELECT salary * 12 AS annual_salary
FROM employees
WHERE annual_salary > 600000;
```

Repeat the expression in `WHERE`:

``` sql
SELECT salary * 12 AS annual_salary
FROM employees
WHERE salary * 12 > 600000;
```

Or use a derived table/subquery when you want to filter by the alias in
an outer query.

## 13. HAVING without GROUP BY

MySQL allows `HAVING` without an explicit `GROUP BY`. When aggregate
functions are used, the query can be understood as evaluating one group.

Example:

``` sql
SELECT COUNT(*) AS total_employees
FROM employees
HAVING COUNT(*) > 5;
```

Since there are eight employees, the query returns `8`.

However, use `HAVING` with `GROUP BY` for the usual task of filtering
multiple groups.

## 14. Common mistakes and corrections

### Mistake 1 --- Aggregate condition in WHERE

Incorrect:

``` sql
SELECT department, AVG(salary)
FROM employees
WHERE AVG(salary) > 50000
GROUP BY department;
```

Correct:

``` sql
SELECT department, AVG(salary)
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000;
```

### Mistake 2 --- Forgetting a row-level filter

If a question says "count employees older than 25 in each department",
age must be filtered before counting:

``` sql
SELECT department, COUNT(*)
FROM employees
WHERE age > 25
GROUP BY department;
```

### Mistake 3 --- Using HAVING for a simple row filter

If the question asks for employees whose salary is greater than 40000,
use:

``` sql
SELECT *
FROM employees
WHERE salary > 40000;
```

There is no need to group the rows.

### Mistake 4 --- LIMIT without sorting for a top-N requirement

Incorrect for "top two departments":

``` sql
SELECT department, AVG(salary)
FROM employees
GROUP BY department
LIMIT 2;
```

Correct:

``` sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
ORDER BY avg_salary DESC
LIMIT 2;
```

### Mistake 5 --- Sorting by the wrong expression

If the requirement says sort by average salary, do not sort by
department name or total salary.

``` sql
ORDER BY avg_salary DESC
```

## 15. Where these concepts are used in backend development

-   Filter active or eligible records with `WHERE`.
-   Build dashboard totals by customer, category, or month with
    `GROUP BY`.
-   Display only categories that meet a threshold with `HAVING`.
-   Retrieve top-selling products with
    `ORDER BY SUM(quantity) DESC LIMIT N`.
-   Calculate per-user activity counts for a habit-tracking application.
-   Create reports that first filter a date range, then group the
    matching records.

In Spring Boot, these queries may be implemented using JPQL, derived
repository methods, projections, or native SQL queries, depending on the
query complexity and application design.

## 16. Lesson 13 interview questions and answers

### Q1. What is WHERE?

`WHERE` filters individual rows before grouping and aggregation.

### Q2. What is HAVING?

`HAVING` filters groups, commonly using aggregate conditions.

### Q3. What is the main difference between WHERE and HAVING?

`WHERE` filters rows; `HAVING` filters groups.

### Q4. Why can't aggregate functions be used directly in WHERE?

Because `WHERE` is logically processed before grouping and aggregate
calculation. Use `HAVING` for aggregate conditions.

### Q5. Can WHERE and HAVING be used in one query?

Yes. `WHERE` filters rows before grouping; `HAVING` filters the groups
afterward.

### Q6. What is the logical execution order?

A simplified order is:

`FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`

### Q7. Does MySQL physically execute every query in that exact order?

No. This is the logical processing order used to understand query
meaning. The optimizer can choose a different physical execution plan.

### Q8. Why does ORDER BY come before LIMIT logically?

The result is sorted before the requested first N rows are selected.

### Q9. Can a SELECT alias be used in WHERE?

Not normally in the same query block, because WHERE is logically
processed before SELECT.

### Q10. Can a SELECT alias be used in ORDER BY?

Yes. For example, `ORDER BY total_salary DESC` can refer to the alias
defined in SELECT.

### Q11. Can HAVING be used without GROUP BY in MySQL?

Yes. MySQL permits it. With aggregate evaluation, the result is treated
as one group. Its most common use is filtering groups produced by GROUP
BY.

### Q12. What is the difference between LIMIT 2 and ORDER BY salary DESC LIMIT 2?

`LIMIT 2` returns at most two rows without specifying which are highest.
`ORDER BY salary DESC LIMIT 2` returns the two highest rows according to
salary ordering. Add a secondary sort key if deterministic ordering
among ties is required.

## 17. Lesson 13 completion checklist

-   [ ] I can explain `WHERE`.
-   [ ] I can explain `HAVING`.
-   [ ] I can distinguish row filtering from group filtering.
-   [ ] I can explain why aggregate functions cannot be used directly in
    `WHERE`.
-   [ ] I can use `WHERE` and `HAVING` together.
-   [ ] I can explain each stage of logical query processing.
-   [ ] I can use `ORDER BY` and `LIMIT` to retrieve top results.
-   [ ] I understand SELECT alias visibility in different clauses.
-   [ ] I can explain the difference between logical processing and the
    optimizer's physical execution plan.

**End of Lesson 13 --- WHERE vs HAVING and Query Execution Order.**
