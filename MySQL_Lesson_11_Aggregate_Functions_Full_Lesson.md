# MySQL Lesson 11 --- Aggregate Functions

## Lesson overview

In this lesson, you will learn how MySQL aggregate functions calculate
information from multiple rows. Aggregate functions are essential when
working with reports, dashboards, payroll data, sales totals, analytics,
and backend APIs.

By the end of this lesson, you should be able to: - Explain what
aggregate functions do. - Use `COUNT()`, `SUM()`, `AVG()`, `MIN()`, and
`MAX()`. - Understand the difference between `COUNT(*)`,
`COUNT(column)`, and `COUNT(DISTINCT column)`. - Understand how
aggregate functions treat `NULL`. - Combine aggregate functions with
`WHERE`. - Calculate totals and averages for an entire result set. -
Recognize common aggregate-function mistakes.

------------------------------------------------------------------------

## 1. Prepare the example database

We will use one `employees` table throughout the lesson so that each
example builds on the previous one.

``` sql
CREATE DATABASE mysql_training;
USE mysql_training;

CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(50),
    department VARCHAR(30),
    salary DECIMAL(10, 2),
    age INT,
    city VARCHAR(50)
);
```

Insert sample data:

``` sql
INSERT INTO employees
(emp_id, emp_name, department, salary, age, city)
VALUES
(101, 'Sai',   'IT',      50000, 25, 'Hyderabad'),
(102, 'Ravi',  'HR',      35000, 28, 'Chennai'),
(103, 'Priya', 'IT',      65000, 26, 'Bangalore'),
(104, 'Kiran', 'Finance', 45000, 30, 'Hyderabad'),
(105, 'Anil',  'IT',      55000, 27, 'Chennai'),
(106, 'Sneha', 'HR',      40000, 24, 'Bangalore'),
(107, 'Rahul', 'Finance', 60000, 29, 'Hyderabad'),
(108, 'Divya', 'IT',      70000, 25, 'Pune');
```

Check the data:

``` sql
SELECT * FROM employees;
```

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

## 2. What is an aggregate function?

An aggregate function performs a calculation on values from multiple
rows and returns one result for the set of rows it receives.

For example, instead of displaying all eight salaries, you may want one
number representing the total salary:

``` sql
SELECT SUM(salary) AS total_salary
FROM employees;
```

Result:

    total_salary
  --------------
          420000

The query returns one row because no grouping has been requested. The
function calculates one total across the complete result set.

The main aggregate functions covered in this lesson are:

  Function    Purpose
  ----------- ------------------------------------------
  `COUNT()`   Counts rows or non-NULL values
  `SUM()`     Adds numeric values
  `AVG()`     Calculates the average of numeric values
  `MIN()`     Finds the smallest value
  `MAX()`     Finds the largest value

## 3. COUNT() --- count rows and values

`COUNT()` is used when you need to know how many rows or values exist.

### 3.1 COUNT(\*)

`COUNT(*)` counts all rows returned by the query. It does not discard a
row just because one of its columns contains `NULL`.

``` sql
SELECT COUNT(*) AS total_employees
FROM employees;
```

Result:

    total_employees
  -----------------
                  8

There are eight employee records.

### 3.2 COUNT(column_name)

`COUNT(column_name)` counts only rows where that particular column is
not `NULL`.

Imagine a table where one employee has no city recorded:

    emp_id emp_name   city
  -------- ---------- -----------
         1 Arun       Hyderabad
         2 Balu       NULL
         3 Chitra     Chennai

Then:

``` sql
SELECT COUNT(*) AS row_count,
       COUNT(city) AS city_count
FROM employee_locations;
```

The results would be `3` for `row_count` and `2` for `city_count`.

The difference matters whenever a column is allowed to contain NULL
values.

### 3.3 COUNT(DISTINCT column_name)

`DISTINCT` removes duplicate values before counting. NULL values are not
counted by `COUNT(DISTINCT ...)`.

``` sql
SELECT COUNT(DISTINCT department) AS department_count
FROM employees;
```

Result:

    department_count
  ------------------
                   3

The departments are IT, HR, and Finance.

### 3.4 COUNT() comparison

  Expression               What it counts
  ------------------------ -------------------------------------------------
  `COUNT(*)`               Every row
  `COUNT(city)`            Rows with a non-NULL city
  `COUNT(DISTINCT city)`   Unique, non-NULL city values
  `COUNT(8)`               Every row, because the constant 8 is never NULL

`COUNT(8)` is valid SQL, but it is unusual. Use `COUNT(*)` when you mean
to count rows because it communicates the intention clearly.

## 4. SUM() --- calculate a total

`SUM()` adds the non-NULL numeric values in a column.

``` sql
SELECT SUM(salary) AS total_salary
FROM employees;
```

Result:

    total_salary
  --------------
          420000

You can use `SUM()` for: - Total employee salary. - Total order
amount. - Total product sales. - Total payments received.

`SUM()` ignores NULL values. If there are no matching non-NULL values,
the result can be NULL rather than zero.

Example with a filter:

``` sql
SELECT SUM(salary) AS it_total_salary
FROM employees
WHERE department = 'IT';
```

Result:

    it_total_salary
  -----------------
             240000

Only IT employee salaries are included: 50000 + 65000 + 55000 + 70000.

## 5. AVG() --- calculate an average

`AVG()` calculates the arithmetic average of non-NULL numeric values.

``` sql
SELECT AVG(salary) AS average_salary
FROM employees;
```

Result:

    average_salary
  ----------------
      52500.000000

The calculation is:

``` text
Total salary = 420000
Number of non-NULL salary values = 8
Average = 420000 / 8 = 52500
```

`AVG()` ignores NULL values. It does not treat NULL as zero.

Example:

``` sql
SELECT AVG(salary) AS it_average_salary
FROM employees
WHERE department = 'IT';
```

Result:

    it_average_salary
  -------------------
                60000

## 6. MIN() --- find the smallest value

`MIN()` returns the smallest non-NULL value in the selected set.

``` sql
SELECT MIN(salary) AS minimum_salary
FROM employees;
```

Result:

    minimum_salary
  ----------------
             35000

It can also be used with dates and strings, according to their ordering
rules.

## 7. MAX() --- find the largest value

`MAX()` returns the largest non-NULL value in the selected set.

``` sql
SELECT MAX(salary) AS maximum_salary
FROM employees;
```

Result:

    maximum_salary
  ----------------
             70000

## 8. Use several aggregate functions in one query

You do not need to write a separate query for every aggregate
calculation.

``` sql
SELECT
    COUNT(*) AS employee_count,
    SUM(salary) AS total_salary,
    AVG(salary) AS average_salary,
    MIN(salary) AS minimum_salary,
    MAX(salary) AS maximum_salary
FROM employees;
```

Result:

  ----------------------------------------------------------------------------------
    employee_count   total_salary   average_salary   minimum_salary   maximum_salary
  ---------------- -------------- ---------------- ---------------- ----------------
                 8         420000            52500            35000            70000

  ----------------------------------------------------------------------------------

This is useful for summary cards in dashboards and reports.

## 9. Aggregate functions with WHERE

`WHERE` chooses the rows that will be passed to the aggregate functions.

``` sql
SELECT
    COUNT(*) AS employee_count,
    SUM(salary) AS total_salary,
    AVG(salary) AS average_salary
FROM employees
WHERE department = 'IT';
```

Result:

    employee_count   total_salary   average_salary
  ---------------- -------------- ----------------
                 4         240000            60000

The IT filter is applied first logically. The aggregate calculations use
only the four IT employees.

Another example:

``` sql
SELECT
    MIN(salary) AS minimum_salary,
    MAX(salary) AS maximum_salary
FROM employees
WHERE city = 'Hyderabad';
```

Result:

    minimum_salary   maximum_salary
  ---------------- ----------------
             45000            60000

## 10. DISTINCT with aggregate functions

`DISTINCT` is useful when repeated values should be considered only
once.

``` sql
SELECT COUNT(DISTINCT city) AS unique_city_count
FROM employees;
```

Result: `4`.

You can also use `SUM(DISTINCT expression)` or
`AVG(DISTINCT expression)`, although these are less common. They
calculate using distinct expression values rather than every row. Be
careful: distinct salaries are not the same thing as salaries belonging
to distinct employees.

## 11. Finding the second-highest salary

There are two different questions that are often confused.

### 11.1 Get the second row after sorting

``` sql
SELECT emp_name, salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

This returns the second row after sorting. If the highest salary occurs
more than once, the result may still have the highest salary.

### 11.2 Get the second-highest distinct salary

``` sql
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

Result:

    salary
  --------
     65000

`DISTINCT` makes sure duplicate salary values are considered once.

## 12. Aggregate functions and NULL values

For most aggregate functions in this lesson: - `COUNT(*)` counts rows
even if some columns are NULL. - `COUNT(column)` ignores rows where that
column is NULL. - `SUM(column)` ignores NULL values. - `AVG(column)`
ignores NULL values. - `MIN(column)` and `MAX(column)` ignore NULL
values.

Do not assume that NULL is equal to zero. NULL means the value is
missing or unknown.

## 13. Common mistakes and how to avoid them

**Mistake 1: Counting a nullable column when you need to count all
rows**

``` sql
SELECT COUNT(city) FROM employees;
```

This excludes rows where city is NULL. Use `COUNT(*)` if every row
should count.

**Mistake 2: Treating NULL as zero**

`AVG()` does not include NULL as zero. If the business requirement
explicitly says missing values should count as zero, use an explicit
expression such as `AVG(COALESCE(bonus, 0))` after considering the
intended meaning.

**Mistake 3: Confusing SUM and AVG**

-   Total amount → `SUM()`
-   Average amount → `AVG()`
-   Highest amount → `MAX()`
-   Lowest amount → `MIN()`
-   Number of rows → `COUNT(*)`

**Mistake 4: Confusing second row with second distinct value**

Use `DISTINCT` when the requirement says second-highest distinct salary.

## 14. Where aggregate functions are used in backend development

Examples: - Dashboard: total registered users using `COUNT(*)`. - Sales
report: total sales using `SUM(amount)`. - Analytics: average order
value using `AVG(amount)`. - Inventory: lowest and highest product
prices using `MIN()` and `MAX()`. - Employee reporting: total employees
by department (combined with `GROUP BY`, covered in Lesson 12).

A Java or Spring Boot service can execute these queries and return the
calculated values in a response DTO.

## 15. Lesson 11 interview questions and answers

### Q1. What are aggregate functions?

They perform calculations over a set of rows and return a single result
for that set. Examples include `COUNT`, `SUM`, `AVG`, `MIN`, and `MAX`.

### Q2. What is the difference between COUNT(\*) and COUNT(column)?

`COUNT(*)` counts every row. `COUNT(column)` counts only rows where the
specified column is not NULL.

### Q3. What does COUNT(DISTINCT city) return?

It returns the number of unique, non-NULL city values.

### Q4. Does AVG() treat NULL as zero?

No. `AVG()` ignores NULL values.

### Q5. What is the difference between SUM() and AVG()?

`SUM()` adds the values. `AVG()` calculates their average.

### Q6. How do you find the highest salary?

``` sql
SELECT MAX(salary) FROM employees;
```

### Q7. How do you find the second-highest distinct salary?

``` sql
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

### Q8. Can multiple aggregate functions be used in one SELECT?

Yes. A query can return `COUNT`, `SUM`, `AVG`, `MIN`, and `MAX`
together.

## 16. Lesson 11 completion checklist

-   [ ] I can explain aggregate functions.
-   [ ] I understand `COUNT(*)`, `COUNT(column)`, and
    `COUNT(DISTINCT column)`.
-   [ ] I can use `SUM()` and `AVG()`.
-   [ ] I can use `MIN()` and `MAX()`.
-   [ ] I understand how aggregate functions handle NULL.
-   [ ] I can combine aggregates with `WHERE`.
-   [ ] I can distinguish the second row from the second-highest
    distinct value.

**End of Lesson 11 --- Aggregate Functions.**
