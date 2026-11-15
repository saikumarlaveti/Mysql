# MySQL Lesson 11 --- Aggregate Functions

## Learning objectives

-   Use `COUNT()`, `SUM()`, `AVG()`, `MIN()`, and `MAX()`.
-   Count unique values with `COUNT(DISTINCT ...)`.
-   Group rows with `GROUP BY`.
-   Filter rows with `WHERE` and groups with `HAVING`.
-   Combine aggregate functions and filtering clauses.
-   Solve salary-related SQL interview questions.

## 1. Sample employees table

All examples use these eight records.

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

## 2. Aggregate functions

Aggregate functions calculate a result from multiple rows.

### COUNT()

Counts rows or non-NULL values.

``` sql
SELECT COUNT(*) AS total_employees
FROM employees;
```

Expected result: `8`.

``` sql
SELECT COUNT(*) AS it_employees
FROM employees
WHERE department = 'IT';
```

Expected result: `4`.

`COUNT(*)` counts all rows. `COUNT(column_name)` counts non-NULL values
in that column.

### SUM()

Adds numeric values.

``` sql
SELECT SUM(salary) AS total_salary
FROM employees;
```

Expected result: `420000`.

``` sql
SELECT SUM(salary) AS hr_total_salary
FROM employees
WHERE department = 'HR';
```

Expected result: `75000`.

### AVG()

Calculates the average of non-NULL numeric values.

``` sql
SELECT AVG(salary) AS average_salary
FROM employees;
```

Expected result: `52500`.

``` sql
SELECT AVG(salary) AS it_average_salary
FROM employees
WHERE department = 'IT';
```

Expected result: `60000`.

### MIN() and MAX()

-   `MIN()` returns the smallest value.
-   `MAX()` returns the largest value.

``` sql
SELECT MIN(salary) AS lowest_salary,
       MAX(salary) AS highest_salary
FROM employees;
```

Expected result: `35000` and `70000`.

For HR:

``` sql
SELECT MIN(salary), MAX(salary)
FROM employees
WHERE department = 'HR';
```

Expected result: `35000` and `40000`.

## 3. DISTINCT with aggregate functions

`DISTINCT` removes duplicate values from the expression being
considered.

``` sql
-- List unique departments
SELECT DISTINCT department
FROM employees;

-- Count unique departments
SELECT COUNT(DISTINCT department) AS unique_departments
FROM employees;
```

Expected unique departments: Finance, HR, IT. Count: `3`.

``` sql
SELECT COUNT(DISTINCT city) AS unique_cities
FROM employees;
```

Expected result: `4`.

**Remember:** - `SELECT DISTINCT department` lists unique department
names. - `SELECT COUNT(DISTINCT department)` counts unique department
names.

## 4. Column aliases with AS

An alias gives a result column a meaningful heading.

``` sql
SELECT MIN(salary) AS lowest_it_salary
FROM employees
WHERE department = 'IT';
```

Expected result: `50000`.

An alias changes the displayed column heading, not the stored column
name.

## 5. GROUP BY

`GROUP BY` puts rows with the same value into groups. Aggregate
functions then calculate a separate result for each group.

### Count employees in each department

``` sql
SELECT department, COUNT(*) AS total_employees
FROM employees
GROUP BY department;
```

  department     total_employees
  ------------ -----------------
  Finance                      2
  HR                           2
  IT                           4

### Average salary in each department

``` sql
SELECT department, AVG(salary) AS average_salary
FROM employees
GROUP BY department;
```

  department     average_salary
  ------------ ----------------
  Finance                 52500
  HR                      37500
  IT                      60000

### Total salary in each city

``` sql
SELECT city, SUM(salary) AS total_salary
FROM employees
GROUP BY city;
```

  city          total_salary
  ----------- --------------
  Hyderabad           155000
  Chennai              90000
  Bangalore           105000
  Pune                 70000

**Important:** Include the grouping column in `SELECT` when you need to
identify which group each aggregate result belongs to.

### Minimum and maximum salary by department

``` sql
SELECT department,
       MIN(salary) AS lowest_salary,
       MAX(salary) AS highest_salary
FROM employees
GROUP BY department;
```

  department     lowest_salary   highest_salary
  ------------ --------------- ----------------
  Finance                45000            60000
  HR                     35000            40000
  IT                     50000            70000

## 6. WHERE versus HAVING

  -----------------------------------------------------------------------
  WHERE                               HAVING
  ----------------------------------- -----------------------------------
  Filters individual rows             Filters groups

  Applied before grouping             Applied after grouping

  Commonly filters ordinary column    Commonly filters aggregate results
  values                              
  -----------------------------------------------------------------------

### WHERE filters rows before grouping

Find the average salary in each department, considering only employees
earning more than 40000.

``` sql
SELECT department, AVG(salary) AS average_salary
FROM employees
WHERE salary > 40000
GROUP BY department;
```

  department     average_salary
  ------------ ----------------
  Finance                 52500
  IT                      62500

### HAVING filters groups

Find departments whose average salary is greater than 50000.

``` sql
SELECT department, AVG(salary) AS average_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000;
```

  department     average_salary
  ------------ ----------------
  Finance                 52500
  IT                      60000

### Use WHERE and HAVING together

Find total salary by department for employees older than 25, and display
only departments whose total salary is greater than 100000.

``` sql
SELECT department, SUM(salary) AS total_salary
FROM employees
WHERE age > 25
GROUP BY department
HAVING SUM(salary) > 100000;
```

  department     total_salary
  ------------ --------------
  Finance              105000
  IT                   120000

`WHERE` filters individual employees first. `GROUP BY` creates
department groups. `SUM()` calculates each group's total, and `HAVING`
filters those totals.

## 7. SQL clause order

Common written query structure:

``` sql
SELECT
FROM
WHERE
GROUP BY
HAVING
ORDER BY
LIMIT;
```

Simplified logical processing order: 1. `FROM` 2. `WHERE` 3. `GROUP BY`
4. `HAVING` 5. `SELECT` 6. `ORDER BY` 7. `LIMIT`

## 8. Second-highest salary

There are two related questions: the second-highest employee record and
the second-highest distinct salary.

### Second-highest employee record

``` sql
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

With the sample data, this returns Priya, whose salary is `65000`.

### Second-highest distinct salary

``` sql
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

Expected result: `65000`.

`DISTINCT` matters when multiple employees may have the same salary.
Without it, the second row might have the same salary as the
highest-paid employee.

## 9. Practice questions and solutions

Use the sample employees table above.

### Q1--Q5: Basic aggregate functions

**Q1. Find the total number of employees.**

``` sql
SELECT COUNT(*) FROM employees;
```

Expected: `8`.

**Q2. Find the total salary of all employees.**

``` sql
SELECT SUM(salary) FROM employees;
```

Expected: `420000`.

**Q3. Find the average salary of IT employees.**

``` sql
SELECT AVG(salary)
FROM employees
WHERE department = 'IT';
```

Expected: `60000`.

**Q4. Find the minimum and maximum salary in the company.**

``` sql
SELECT MIN(salary), MAX(salary)
FROM employees;
```

Expected: `35000` and `70000`.

**Q5. Count employees in HR.**

``` sql
SELECT COUNT(*)
FROM employees
WHERE department = 'HR';
```

Expected: `2`.

### Q6--Q10: Aggregate functions with conditions

**Q6. Find the highest salary in Finance.**

``` sql
SELECT MAX(salary)
FROM employees
WHERE department = 'Finance';
```

Expected: `60000`.

**Q7. Find the total salary in HR.**

``` sql
SELECT SUM(salary)
FROM employees
WHERE department = 'HR';
```

Expected: `75000`.

**Q8. Count unique departments.**

``` sql
SELECT COUNT(DISTINCT department)
FROM employees;
```

Expected: `3`.

**Q9. Find the average salary of employees older than 25.**

``` sql
SELECT AVG(salary)
FROM employees
WHERE age > 25;
```

Expected: `52000`.

**Q10. Find the minimum IT salary with an alias.**

``` sql
SELECT MIN(salary) AS lowest_it_salary
FROM employees
WHERE department = 'IT';
```

Expected: `50000`.

### Q11--Q15: More aggregate practice

**Q11. Count all employees.**

``` sql
SELECT COUNT(*) FROM employees;
```

Expected: `8`.

**Q12. Find the average HR salary.**

``` sql
SELECT AVG(salary)
FROM employees
WHERE department = 'HR';
```

Expected: `37500`.

**Q13. Find the highest salary among employees older than 26.**

``` sql
SELECT MAX(salary)
FROM employees
WHERE age > 26;
```

Expected: `60000`.

**Q14. Find the total salary of Hyderabad employees.**

``` sql
SELECT SUM(salary)
FROM employees
WHERE city = 'Hyderabad';
```

Expected: `155000`.

**Q15. Count employees earning more than 50000.**

``` sql
SELECT COUNT(*)
FROM employees
WHERE salary > 50000;
```

Expected: `4`.

### Q16--Q20: GROUP BY

**Q16. Find the minimum and maximum HR salary.**

``` sql
SELECT MIN(salary), MAX(salary)
FROM employees
WHERE department = 'HR';
```

Expected: `35000` and `40000`.

**Q17. Count employees in each department.**

``` sql
SELECT department, COUNT(*)
FROM employees
GROUP BY department;
```

Expected counts: Finance `2`, HR `2`, IT `4`.

**Q18. Find the average salary in each department.**

``` sql
SELECT department, AVG(salary)
FROM employees
GROUP BY department;
```

Expected averages: Finance `52500`, HR `37500`, IT `60000`.

**Q19. Find total salary in each city.**

``` sql
SELECT city, SUM(salary) AS total_salary
FROM employees
GROUP BY city;
```

Expected totals: Hyderabad `155000`, Chennai `90000`, Bangalore
`105000`, Pune `70000`.

**Q20. Display each department and its highest salary.**

``` sql
SELECT department, MAX(salary)
FROM employees
GROUP BY department;
```

Expected maximums: Finance `60000`, HR `40000`, IT `70000`.

### Q21--Q25: HAVING

**Q21. Display departments having more than 2 employees.**

``` sql
SELECT department, COUNT(*)
FROM employees
GROUP BY department
HAVING COUNT(*) > 2;
```

Expected: IT, with `4` employees.

**Q22. Display departments whose average salary is greater than 50000.**

``` sql
SELECT department, AVG(salary) AS average_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000;
```

Expected: Finance `52500`, IT `60000`.

**Q23. Display cities whose total salary is greater than 100000.**

``` sql
SELECT city, SUM(salary) AS total_salary
FROM employees
GROUP BY city
HAVING SUM(salary) > 100000;
```

Expected: Hyderabad `155000`, Bangalore `105000`.

**Q24. Display departments with at least 2 employees.**

``` sql
SELECT department, COUNT(*) AS total_employees
FROM employees
GROUP BY department
HAVING COUNT(*) >= 2;
```

Expected: Finance `2`, HR `2`, IT `4`.

**Q25. Find average salary by department, considering employees older
than 25.**

``` sql
SELECT department, AVG(salary) AS average_salary
FROM employees
WHERE age > 25
GROUP BY department;
```

Expected: Finance `52500`, HR `35000`, IT `60000`.

### Q26--Q30: Combined practice

**Q26. Find total and average salary in each department.**

``` sql
SELECT department, SUM(salary), AVG(salary)
FROM employees
GROUP BY department;
```

Expected: Finance total `105000`, average `52500`; HR total `75000`,
average `37500`; IT total `240000`, average `60000`.

**Q27. Display cities where more than one employee works.**

``` sql
SELECT city, COUNT(city)
FROM employees
GROUP BY city
HAVING COUNT(city) > 1;
```

Expected: Hyderabad `3`, Chennai `2`, Bangalore `2`.

**Q28. Find average salary in each department, considering employees
earning more than 40000.**

``` sql
SELECT department, AVG(salary)
FROM employees
WHERE salary > 40000
GROUP BY department;
```

Expected: Finance `52500`, IT `62500`.

**Q29. Display departments whose maximum salary is greater than 60000.**

``` sql
SELECT department, MAX(salary)
FROM employees
GROUP BY department
HAVING MAX(salary) > 60000;
```

Expected: IT `70000`.

**Q30. Find total salary by department for employees older than 25,
displaying only departments with totals greater than 100000.**

``` sql
SELECT department, SUM(salary) AS total_salary
FROM employees
WHERE age > 25
GROUP BY department
HAVING SUM(salary) > 100000;
```

Expected: IT `120000`, Finance `105000`.

## 10. Final interview questions

### 1. What are aggregate functions?

Aggregate functions perform calculations on multiple rows and return a
result for the rows or group being processed. Examples include
`COUNT()`, `SUM()`, `AVG()`, `MIN()`, and `MAX()`.

### 2. Difference between COUNT(\*) and COUNT(column_name)?

`COUNT(*)` counts all rows. `COUNT(column_name)` counts only rows where
that column is not `NULL`.

### 3. Difference between WHERE and HAVING?

`WHERE` filters individual rows before grouping. `HAVING` filters groups
after `GROUP BY`.

### 4. Can aggregate functions be used with GROUP BY?

Yes. `GROUP BY` creates groups, and aggregate functions calculate a
result for each group.

### 5. What is DISTINCT?

`DISTINCT` removes duplicate values from the selected result or
aggregate expression.

### 6. Can WHERE and HAVING be used in the same query?

Yes. `WHERE` filters rows before grouping, and `HAVING` filters the
resulting groups.

### 7. What does COUNT(DISTINCT department) do?

It counts the number of unique, non-NULL department values.

### 8. Difference between MIN() and MAX()?

`MIN()` returns the smallest value, while `MAX()` returns the largest
value.

### 9. What happens if GROUP BY is used without an aggregate function?

It returns one row for each distinct grouping value.

### 10. How can you find the second-highest distinct salary?

``` sql
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

## 11. Common mistakes to avoid

1.  Use `COUNT(DISTINCT department)` when asked to count unique
    departments; `SELECT DISTINCT department` only lists them.
2.  Use `WHERE age > 25` to filter individual employees; do not use
    `HAVING age > 25` for this row-level condition.
3.  Use `>= 2` for "at least 2"; `> 2` means more than 2.
4.  Include the grouping column in `SELECT` when the output needs to
    identify each group's result.
5.  Use `MAX()` for the highest value and `MIN()` for the lowest.
6.  Use `WHERE` for row filters and `HAVING` for aggregate/group
    filters.
7.  Distinguish the second-highest employee record from the
    second-highest distinct salary.

## 12. Lesson completion checklist

-   [ ] Understand `COUNT()`
-   [ ] Understand `SUM()`
-   [ ] Understand `AVG()`
-   [ ] Understand `MIN()` and `MAX()`
-   [ ] Understand `DISTINCT`
-   [ ] Use aliases with `AS`
-   [ ] Group rows using `GROUP BY`
-   [ ] Filter rows using `WHERE`
-   [ ] Filter groups using `HAVING`
-   [ ] Combine `WHERE`, `GROUP BY`, and `HAVING`
-   [ ] Solve second-highest salary questions
-   [ ] Practise the interview questions

------------------------------------------------------------------------

**Lesson 11 complete: Aggregate Functions**

**Next lesson:** MySQL Lesson 12 --- Subqueries.
