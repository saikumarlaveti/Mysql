# MySQL Lesson 12 --- GROUP BY and HAVING

## Lesson overview

In this lesson, you will learn how MySQL groups rows that share values
and how to calculate summaries for each group.

By the end of the lesson, you should be able to: - Explain why
`GROUP BY` is used. - Group rows by one column. - Group rows by multiple
columns. - Combine `GROUP BY` with `COUNT`, `SUM`, `AVG`, `MIN`, and
`MAX`. - Filter grouped results with `HAVING`. - Sort grouped results
with `ORDER BY`. - Recognize common grouping mistakes.

------------------------------------------------------------------------

## 1. Example table

We will continue using the `employees` table from Lesson 11.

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

## 2. Why do we need GROUP BY?

Imagine a company has eight employees distributed across three
departments.

A normal query displays every employee:

``` sql
SELECT emp_name, department
FROM employees;
```

But suppose a manager asks:

-   How many employees work in each department?
-   What is the total salary for each department?
-   What is the average salary for each department?

These are group-summary questions. `GROUP BY` allows MySQL to form
groups based on matching values and calculate a result for each group.

## 3. GROUP BY syntax

``` sql
SELECT grouping_column, aggregate_function(column)
FROM table_name
GROUP BY grouping_column;
```

Example:

``` sql
SELECT department, COUNT(*) AS total_employees
FROM employees
GROUP BY department;
```

Result:

  department     total_employees
  ------------ -----------------
  Finance                      2
  HR                           2
  IT                           4

How it works: 1. MySQL reads the rows from `employees`. 2. Rows with the
same department value belong to the same group. 3. `COUNT(*)` counts the
rows in each group. 4. The query returns one summary row per department.

The order of rows is not guaranteed unless you specify `ORDER BY`.

## 4. GROUP BY with COUNT()

Question: How many employees are in each department?

``` sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department;
```

Result:

  department     employee_count
  ------------ ----------------
  Finance                     2
  HR                          2
  IT                          4

Question: How many employees are in each city?

``` sql
SELECT city, COUNT(*) AS employee_count
FROM employees
GROUP BY city;
```

Result:

  city          employee_count
  ----------- ----------------
  Bangalore                  2
  Chennai                    2
  Hyderabad                  3
  Pune                       1

## 5. GROUP BY with SUM()

Question: What is the total salary in each department?

``` sql
SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department;
```

Result:

  department     total_salary
  ------------ --------------
  Finance              105000
  HR                    75000
  IT                   240000

Question: What is the total salary in each city?

``` sql
SELECT city, SUM(salary) AS total_salary
FROM employees
GROUP BY city;
```

Result:

  city          total_salary
  ----------- --------------
  Bangalore           105000
  Chennai              90000
  Hyderabad           155000
  Pune                 70000

## 6. GROUP BY with AVG()

Question: What is the average salary in each department?

``` sql
SELECT department, AVG(salary) AS average_salary
FROM employees
GROUP BY department;
```

Result:

  department     average_salary
  ------------ ----------------
  Finance                 52500
  HR                      37500
  IT                      60000

Question: What is the average salary in each city?

``` sql
SELECT city, AVG(salary) AS average_salary
FROM employees
GROUP BY city;
```

Result:

  city          average_salary
  ----------- ----------------
  Bangalore              52500
  Chennai                45000
  Hyderabad           51666.67
  Pune                   70000

## 7. GROUP BY with MIN() and MAX()

Find the minimum and maximum salary in each department:

``` sql
SELECT
    department,
    MIN(salary) AS minimum_salary,
    MAX(salary) AS maximum_salary
FROM employees
GROUP BY department;
```

Result:

  department     minimum_salary   maximum_salary
  ------------ ---------------- ----------------
  Finance                 45000            60000
  HR                      35000            40000
  IT                      50000            70000

You can return several aggregate calculations for the same group in one
query.

## 8. GROUP BY with multiple columns

So far, we grouped by one column. MySQL also allows multiple grouping
columns.

Question: Count employees for each department-and-city combination.

``` sql
SELECT department, city, COUNT(*) AS employee_count
FROM employees
GROUP BY department, city;
```

Result:

  department   city          employee_count
  ------------ ----------- ----------------
  Finance      Hyderabad                  2
  HR           Bangalore                  1
  HR           Chennai                    1
  IT           Bangalore                  1
  IT           Chennai                    1
  IT           Hyderabad                  1
  IT           Pune                       1

Explanation: - Finance + Hyderabad is one group. - HR + Bangalore is
another group. - HR + Chennai is another group. - Each unique
combination becomes its own group.

The grouping columns are considered together. Grouping by
`department, city` does not mean first display one department group and
then arbitrarily select a city.

## 9. What is HAVING?

`HAVING` filters groups created by `GROUP BY`.

For example, suppose the requirement is:

"Display only departments that have more than two employees."

``` sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department
HAVING COUNT(*) > 2;
```

Result:

  department     employee_count
  ------------ ----------------
  IT                          4

Why? - Finance has two employees. - HR has two employees. - IT has four
employees. - Only IT satisfies `COUNT(*) > 2`.

## 10. HAVING with aggregate functions

### 10.1 Filter by total salary

Question: Display departments whose total salary is greater than 100000.

``` sql
SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department
HAVING SUM(salary) > 100000;
```

Result:

  department     total_salary
  ------------ --------------
  Finance              105000
  IT                   240000

### 10.2 Filter by average salary

Question: Display departments whose average salary is greater than
45000.

``` sql
SELECT department, AVG(salary) AS average_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 45000;
```

Result:

  department     average_salary
  ------------ ----------------
  Finance                 52500
  IT                      60000

### 10.3 Filter by maximum salary

Question: Display departments whose maximum salary is greater than
60000.

``` sql
SELECT department, MAX(salary) AS maximum_salary
FROM employees
GROUP BY department
HAVING MAX(salary) > 60000;
```

Result:

  department     maximum_salary
  ------------ ----------------
  IT                      70000

### 10.4 Filter by minimum salary

Question: Display departments whose minimum salary is less than 40000.

``` sql
SELECT department, MIN(salary) AS minimum_salary
FROM employees
GROUP BY department
HAVING MIN(salary) < 40000;
```

Result:

  department     minimum_salary
  ------------ ----------------
  HR                      35000

## 11. HAVING with BETWEEN

`BETWEEN` checks whether a value is within an inclusive range.

Question: Display departments having between two and four employees,
including both endpoints.

``` sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department
HAVING COUNT(*) BETWEEN 2 AND 4;
```

Result:

  department     employee_count
  ------------ ----------------
  Finance                     2
  HR                          2
  IT                          4

Remember: - `BETWEEN 2 AND 4` includes 2 and 4. - `> 2` does not include
2. - `>= 2` includes 2.

## 12. GROUP BY with ORDER BY

After calculating group results, you can sort them.

Question: Display departments ordered by total salary from highest to
lowest.

``` sql
SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department
ORDER BY total_salary DESC;
```

Result:

  department     total_salary
  ------------ --------------
  IT                   240000
  Finance              105000
  HR                    75000

`DESC` means descending. `ASC` means ascending.

Prefer:

``` sql
ORDER BY total_salary DESC;
```

over:

``` sql
ORDER BY 1 DESC;
```

The second form sorts by the first selected expression. It is valid in
MySQL, but less clear to someone reading the query.

## 13. GROUP BY and SELECT rules

When a query groups rows, think carefully about which values can be
displayed.

This query is problematic under MySQL's default `ONLY_FULL_GROUP_BY`
mode:

``` sql
SELECT department, salary
FROM employees
GROUP BY department;
```

Why? Each department has multiple salary values. MySQL cannot choose one
meaningful salary for each department unless the query specifies how to
calculate it.

Use an aggregate:

``` sql
SELECT department, MAX(salary) AS highest_salary
FROM employees
GROUP BY department;
```

Or include the salary in the grouping if the intended result is one row
per department/salary combination:

``` sql
SELECT department, salary, COUNT(*) AS matching_rows
FROM employees
GROUP BY department, salary;
```

In MySQL's default strict grouping mode, every selected non-aggregated
expression must generally be grouped or functionally dependent on
grouped columns. If `ONLY_FULL_GROUP_BY` is disabled, an ungrouped
non-aggregated value may be chosen nondeterministically.

## 14. GROUP BY and HAVING together --- complete examples

### Example A: Departments with total salary over 100000

``` sql
SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department
HAVING SUM(salary) > 100000;
```

### Example B: Cities with at least two employees

``` sql
SELECT city, COUNT(*) AS employee_count
FROM employees
GROUP BY city
HAVING COUNT(*) >= 2;
```

Result:

  city          employee_count
  ----------- ----------------
  Bangalore                  2
  Chennai                    2
  Hyderabad                  3

### Example C: Department-wise average salary over 50000

``` sql
SELECT department, AVG(salary) AS average_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000;
```

### Example D: Department-wise maximum salary above 60000

``` sql
SELECT department, MAX(salary) AS maximum_salary
FROM employees
GROUP BY department
HAVING MAX(salary) > 60000;
```

## 15. Common mistakes

### Mistake 1: Grouping by too many columns

If the requirement is one result per department, do not group by both
department and salary. Doing so creates separate groups for each salary
within each department.

### Mistake 2: Using the wrong aggregate in HAVING

If the requirement says average salary, use `HAVING AVG(salary) ...`,
not `HAVING SUM(salary) ...`.

### Mistake 3: Forgetting the grouping column in the output

If you want to know which department each total belongs to, include
`department` in the SELECT list.

### Mistake 4: Misreading comparison operators

-   `> 2` means more than two.
-   `>= 2` means two or more.
-   `< 2` means fewer than two.
-   `<= 2` means two or fewer.

### Mistake 5: Assuming GROUP BY sorts results

`GROUP BY` does not guarantee the order you want. Use `ORDER BY`
explicitly.

## 16. Where GROUP BY and HAVING are used in backend development

-   Employee management: employee count by department.
-   E-commerce: total orders per customer.
-   Finance: total payments per account.
-   HabitFlow: number of completed habits per user or per day.
-   Reporting dashboards: average response time by service.
-   Inventory: total stock quantity by product category.

For a Spring Boot backend, these queries can be used in repository
methods or native queries and their aggregate results can be mapped to
DTOs or projection interfaces.

## 17. Lesson 12 interview questions and answers

### Q1. What is GROUP BY?

It combines rows with matching values into groups, often so aggregate
functions can calculate a result for each group.

### Q2. What is HAVING?

It filters groups, usually based on aggregate values.

### Q3. What is the difference between WHERE and HAVING?

`WHERE` filters individual rows. `HAVING` filters groups after grouping.

### Q4. Can GROUP BY use multiple columns?

Yes. Each unique combination of the grouping-column values forms a
group.

### Q5. Can we use COUNT() with GROUP BY?

Yes. For example:

``` sql
SELECT department, COUNT(*)
FROM employees
GROUP BY department;
```

### Q6. Can we use SUM() with GROUP BY?

Yes. It calculates a separate sum for each group.

### Q7. Can HAVING be used without GROUP BY?

Yes. MySQL allows `HAVING` without an explicit `GROUP BY`; for aggregate
evaluation, the query is treated as one group. Its common use is
filtering grouped results.

### Q8. Why should non-aggregated selected columns be grouped?

A group can contain multiple values for a column. Grouping or
aggregating tells MySQL how to produce a meaningful result for that
group.

### Q9. Does GROUP BY automatically sort results?

Do not rely on it for required ordering. Use `ORDER BY` to explicitly
request a sort.

### Q10. What is the purpose of HAVING COUNT(\*) \>= 2?

It keeps only groups that contain at least two rows.

## 18. Lesson 12 completion checklist

-   [ ] I can explain `GROUP BY`.
-   [ ] I can group rows using one column.
-   [ ] I can group rows using multiple columns.
-   [ ] I can use `COUNT()` with `GROUP BY`.
-   [ ] I can use `SUM()` with `GROUP BY`.
-   [ ] I can use `AVG()` with `GROUP BY`.
-   [ ] I can use `MIN()` and `MAX()` with `GROUP BY`.
-   [ ] I can filter groups using `HAVING`.
-   [ ] I can use `BETWEEN` in `HAVING`.
-   [ ] I can sort grouped results using `ORDER BY`.
-   [ ] I understand the strict grouping rule in MySQL.

**End of Lesson 12 --- GROUP BY and HAVING.**
