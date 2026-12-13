# MySQL Lesson 14 – CASE Expressions and IF / IFNULL / COALESCE

## Learning objectives
- Use searched and simple CASE expressions.
- Use IF() for conditional results.
- Handle NULL values with IFNULL() and COALESCE().

## 1. CASE expression
CASE returns a value based on conditions. It can be used in SELECT, ORDER BY, and other expressions.

### Searched CASE
Use this when each WHEN contains a condition.

```sql
SELECT emp_name, salary,
       CASE
           WHEN salary >= 60000 THEN 'High'
           WHEN salary >= 40000 THEN 'Medium'
           ELSE 'Low'
       END AS salary_level
FROM employees;
```

Conditions are checked from top to bottom. The first true branch is returned. If ELSE is omitted and nothing matches, CASE returns NULL.

### Simple CASE
Use this to compare one expression against specific values.

```sql
SELECT emp_name, department,
       CASE department
           WHEN 'IT' THEN 'Technology'
           WHEN 'HR' THEN 'Human Resources'
           WHEN 'Finance' THEN 'Finance Team'
           ELSE 'Other'
       END AS department_label
FROM employees;
```

Searched CASE is useful for ranges and complex conditions. Simple CASE is useful for matching one expression to specific values.

## 2. IF()
`IF(condition, value_if_true, value_if_false)` returns one of two values.

```sql
SELECT emp_name,
       IF(salary >= 50000, 'Eligible', 'Not Eligible') AS eligibility
FROM employees;
```

## 3. NULL handling
NULL represents missing or unknown information. It is not the same as zero or an empty string. Use IS NULL and IS NOT NULL, not `= NULL`.

```sql
SELECT * FROM employees WHERE email IS NULL;
```

## 4. IFNULL()
IFNULL(expression, replacement) returns the replacement if the expression is NULL.

```sql
SELECT emp_name, IFNULL(email, 'Email not provided') AS email_display
FROM employees;
```

## 5. COALESCE()
COALESCE(value1, value2, ...) returns the first non-NULL argument.

```sql
SELECT emp_name,
       COALESCE(work_email, personal_email, 'No email') AS contact_email
FROM employees;
```

IFNULL() checks one expression against one replacement; COALESCE() can check several candidate expressions.

## 6. Example employee data
These lessons use an illustrative employees table:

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

## 7. Common mistakes
1. Forgetting END in CASE.
2. Using simple CASE for range conditions.
3. Forgetting that CASE returns the first matching branch.
4. Comparing NULL with `= NULL`.
5. Assuming IFNULL() and COALESCE() accept the same number of arguments.

## 8. Interview questions and answers
**Q1. What is CASE?** It returns a value based on conditions or matching values.

**Q2. Simple CASE vs searched CASE?** Simple CASE compares one expression to values; searched CASE evaluates independent conditions.

**Q3. What happens if no CASE condition matches and ELSE is omitted?** CASE returns NULL.

**Q4. What does IF() do?** It returns one value when a condition is true and another when false.

**Q5. What is IFNULL()?** It returns a replacement when its first argument is NULL.

**Q6. What is COALESCE()?** It returns the first non-NULL argument.

**Q7. How do you test for NULL?** Use IS NULL or IS NOT NULL.

## 9. Revision checklist
- [ ] Write searched CASE and simple CASE.
- [ ] Use IF() in SELECT.
- [ ] Replace NULL with IFNULL().
- [ ] Select the first available value with COALESCE().
