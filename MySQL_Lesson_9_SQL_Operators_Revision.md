# MySQL Lesson 9 — SQL Operators

**Status:** Completed — 25/25 practice questions solved after corrections  
**Database:** `college` · **Table:** `employees`  
**Goal:** Learn to filter rows using comparison, logical, membership, range, pattern, and NULL operators.

## 1. Practice dataset

```sql
CREATE DATABASE IF NOT EXISTS college;
USE college;

CREATE TABLE IF NOT EXISTS employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(50),
    department VARCHAR(30),
    salary DECIMAL(10,2),
    age INT,
    city VARCHAR(30)
);

INSERT INTO employees (emp_id, emp_name, department, salary, age, city) VALUES
(101, 'Sai',   'IT',      50000, 25, 'Hyderabad'),
(102, 'Ravi',  'HR',      35000, 28, 'Chennai'),
(103, 'Priya', 'IT',      65000, 26, 'Bangalore'),
(104, 'Kiran', 'Finance', 45000, 30, 'Hyderabad'),
(105, 'Anil',  'IT',      55000, 27, 'Chennai'),
(106, 'Sneha', 'HR',      40000, 24, 'Bangalore'),
(107, 'Rahul', 'Finance', 60000, 29, 'Hyderabad'),
(108, 'Divya', 'IT',      70000, 25, 'Pune');
```

> Run the INSERT only once; rerunning it without clearing the table will cause duplicate primary-key errors. All exercises use these eight rows **except Q16–Q17**, for which you can optionally insert `(109, 'Vijay', 'IT', NULL, 23, 'Hyderabad')` to practice NULL handling.

## 2. Operator quick reference

| Category | Operators | Purpose |
|---|---|---|
| Comparison | `=`, `<>`, `!=`, `>`, `<`, `>=`, `<=` | Compare values |
| Logical | `AND`, `OR`, `NOT` | Combine or negate conditions |
| Membership | `IN`, `NOT IN` | Check values against a list |
| Range | `BETWEEN`, `NOT BETWEEN` | Test inclusive ranges or their complement |
| Pattern | `LIKE`, `NOT LIKE` | Match text patterns |
| NULL | `IS NULL`, `IS NOT NULL` | Test missing/unknown values |

### AND, OR, NOT

```sql
SELECT * FROM employees WHERE department = 'IT' AND salary > 55000;
SELECT * FROM employees WHERE department = 'HR' OR department = 'Finance';
SELECT * FROM employees WHERE NOT (department = 'IT');
```

- `AND`: both conditions must be TRUE.
- `OR`: at least one condition must be TRUE.
- `NOT`: negates a condition, subject to SQL's three-valued logic.
- `AND` has higher precedence than `OR`; use parentheses to make intent explicit.

```sql
-- Correctly applies IT to both cities
SELECT * FROM employees
WHERE department = 'IT' AND (city = 'Hyderabad' OR city = 'Chennai');
```

### IN and NOT IN

```sql
SELECT * FROM employees WHERE city IN ('Hyderabad', 'Pune');
SELECT * FROM employees WHERE department NOT IN ('HR', 'Finance');
```

`IN` is convenient shorthand for several equality checks joined by `OR`. Beware: if a `NOT IN` list contains `NULL`, the result can be UNKNOWN for rows you expect to match. For nullable values, consider `IS NULL` explicitly or `NOT EXISTS` with a subquery.

### BETWEEN and NOT BETWEEN

```sql
SELECT * FROM employees WHERE age BETWEEN 25 AND 29;
SELECT * FROM employees WHERE salary NOT BETWEEN 40000 AND 60000;
```

`BETWEEN 25 AND 29` **includes 25 and 29**. `NOT BETWEEN 40000 AND 60000` means `< 40000 OR > 60000`, excluding the boundaries.

### LIKE and NOT LIKE

| Pattern | Meaning | Example from dataset |
|---|---|---|
| `'S%'` | Starts with S, including single-character `S` | Sai, Sneha |
| `'%a'` | Ends with a | Priya, Sneha, Divya |
| `'%an%'` | Contains consecutive `an` | Kiran |
| `'_____'` | Exactly five characters | Priya, Kiran, Sneha, Rahul, Divya |
| `'_a%'` | Second character is a | Sai, Ravi, Rahul |
| `'S_%'` | Starts with S and has at least two characters | Sai, Sneha |

- `%` matches **zero or more** characters.
- `_` matches **exactly one** character.
- `-` (hyphen) is **not** a `LIKE` wildcard.
- Case sensitivity depends on the column's collation; do not assume all MySQL installations use the same collation.

```sql
SELECT * FROM employees WHERE emp_name LIKE 'S%';
SELECT * FROM employees WHERE emp_name NOT LIKE 'R%';
```

### IS NULL and IS NOT NULL

```sql
SELECT * FROM employees WHERE salary IS NULL;
SELECT * FROM employees WHERE salary IS NOT NULL;
```

Do **not** write `salary = NULL` or `salary <> NULL`. SQL `NULL` is not an ordinary value; equality comparisons with it yield UNKNOWN. `WHERE` returns only rows whose condition evaluates to TRUE.

## 3. Practice questions Q1–Q25: correct answers

The queries below use the original eight-row dataset unless otherwise stated. Results are shown by employee name for compactness.

### Q1–Q5 — Logical operators, IN and BETWEEN

**Q1. IT employees earning more than 55000.**  
Expected: Priya, Divya.
```sql
SELECT * FROM employees WHERE department = 'IT' AND salary > 55000;
```

**Q2. Employees in HR or Finance.**  
Expected: Ravi, Kiran, Sneha, Rahul.
```sql
SELECT * FROM employees WHERE department = 'HR' OR department = 'Finance';
```

**Q3. Employees not in IT.**  
Expected: Ravi, Kiran, Sneha, Rahul.
```sql
SELECT * FROM employees WHERE NOT (department = 'IT');
```

**Q4. Employees living in Hyderabad or Pune using IN.**  
Expected: Sai, Kiran, Rahul, Divya.
```sql
SELECT * FROM employees WHERE city IN ('Hyderabad', 'Pune');
```

**Q5. Employees aged 25 to 29 inclusive.**  
Expected: Sai, Ravi, Priya, Anil, Rahul, Divya.
```sql
SELECT * FROM employees WHERE age BETWEEN 25 AND 29;
```

### Q6–Q10 — NOT IN, NOT BETWEEN, combined filters

**Q6. Employees whose department is neither HR nor Finance.**  
Expected: Sai, Priya, Anil, Divya.
```sql
SELECT * FROM employees WHERE department NOT IN ('HR', 'Finance');
```

**Q7. Employees whose salary is NOT BETWEEN 40000 and 60000.**  
Expected: Ravi, Priya, Divya.
```sql
SELECT * FROM employees WHERE salary NOT BETWEEN 40000 AND 60000;
```

**Q8. Employees in Chennai earning less than 50000.**  
Expected: Ravi.
```sql
SELECT * FROM employees WHERE city = 'Chennai' AND salary < 50000;
```

**Q9. Employees aged 25 or 30 using IN.**  
Expected: Sai, Kiran, Divya.
```sql
SELECT * FROM employees WHERE age IN (25, 30);
```

**Q10. Employees not living in Bangalore using NOT.**  
Expected: Sai, Ravi, Kiran, Anil, Rahul, Divya.
```sql
SELECT * FROM employees WHERE NOT (city = 'Bangalore');
```

### Q11–Q15 — LIKE pattern matching

**Q11. Names starting with S.**  
Expected: Sai, Sneha.
```sql
SELECT * FROM employees WHERE emp_name LIKE 'S%';
```

**Q12. Names ending with a.**  
Expected: Priya, Sneha, Divya.
```sql
SELECT * FROM employees WHERE emp_name LIKE '%a';
```

**Q13. Names containing the letters `an` together.**  
Expected: Kiran.
```sql
SELECT * FROM employees WHERE emp_name LIKE '%an%';
```

**Q14. Names with exactly five characters.**  
Expected: Priya, Kiran, Sneha, Rahul, Divya.
```sql
SELECT * FROM employees WHERE emp_name LIKE '_____';
```

**Q15. Names whose second character is a.**  
Expected: Sai, Ravi, Rahul.
```sql
SELECT * FROM employees WHERE emp_name LIKE '_a%';
```

### Q16–Q20 — NULL and combined conditions

**Q16. Employees whose salary is NULL.**  
Expected: no rows in the original table; Vijay if the optional row was inserted.
```sql
SELECT * FROM employees WHERE salary IS NULL;
```

**Q17. Employees whose salary is NOT NULL.**  
Expected: all eight original employees; excludes optional Vijay.
```sql
SELECT * FROM employees WHERE salary IS NOT NULL;
```

**Q18. IT employees living in Hyderabad or Chennai.**  
Expected: Sai, Anil.
```sql
SELECT * FROM employees
WHERE department = 'IT' AND city IN ('Hyderabad', 'Chennai');
```

**Q19. IT or Finance employees earning more than 55000.**  
Expected: Priya, Rahul, Divya.
```sql
SELECT * FROM employees
WHERE department IN ('IT', 'Finance') AND salary > 55000;
```

**Q20. Names not starting with R.**  
Expected: Sai, Priya, Kiran, Anil, Sneha, Divya.
```sql
SELECT * FROM employees WHERE emp_name NOT LIKE 'R%';
```

### Q21–Q25 — Advanced combined conditions

**Q21. Employees aged 24–28 inclusive who are not in HR.**  
Expected: Sai, Priya, Anil, Divya.
```sql
SELECT * FROM employees
WHERE age BETWEEN 24 AND 28 AND department <> 'HR';
```

**Q22. Employees from Hyderabad or Bangalore earning more than 45000.**  
Expected: Sai, Priya, Rahul.
```sql
SELECT * FROM employees
WHERE city IN ('Hyderabad', 'Bangalore') AND salary > 45000;
```

**Q23. Names containing `i` with salary between 40000 and 70000 inclusive.**  
Expected: Sai, Priya, Kiran, Anil, Divya.
```sql
SELECT * FROM employees
WHERE emp_name LIKE '%i%' AND salary BETWEEN 40000 AND 70000;
```

**Q24. Employees not living in Chennai who work in IT or Finance.**  
Expected: Sai, Priya, Kiran, Rahul, Divya.
```sql
SELECT * FROM employees
WHERE city <> 'Chennai' AND department IN ('IT', 'Finance');
```

**Q25. Distinct department names for employees aged 25–30 inclusive earning more than 45000; alias `EligibleDepartment`.**  
Expected distinct values: IT, Finance (order not guaranteed).
```sql
SELECT DISTINCT department AS EligibleDepartment
FROM employees
WHERE age BETWEEN 25 AND 30 AND salary > 45000;
```

## 4. Mistakes corrected during practice

1. **Q11:** `LIKE '%S_%'` does not anchor the start of the name. Use `LIKE 'S%'`. `LIKE 'S_%'` matched the sample names but incorrectly excludes a one-character name `S`.
2. **Q14:** Five hyphens `-----` are literal text. Five underscores `_____` mean exactly five characters.
3. **Q21:** `department NOT LIKE '%HR%'` happens to work for this table, but excludes any department containing `HR`. Use `department <> 'HR'` for exact inequality.
4. **Q24:** The condition must exclude **Chennai**, not Hyderabad and Bangalore: `city <> 'Chennai'`.
5. **Q25:** The column is `department`, not `departmen`. Do not add `*` after the alias when only one distinct column is required.

## 5. Interview questions and answers

**1. Difference between `WHERE` and `HAVING`?**  
`WHERE` filters input rows before grouping. `HAVING` filters groups after `GROUP BY`.

**2. Does `BETWEEN` include both boundaries?**  
Yes: `x BETWEEN a AND b` is equivalent to `x >= a AND x <= b` for ordinary non-NULL comparable values.

**3. Difference between `%` and `_` in `LIKE`?**  
`%` matches zero or more characters; `_` matches exactly one.

**4. What is the difference between `IN` and `EXISTS`?**  
`IN` checks whether a value belongs to a list or subquery result; `EXISTS` checks whether a subquery returns any row. NULL semantics and optimization can differ.

**5. Why is `salary = NULL` incorrect?**  
`NULL` represents an unknown or missing value. Use `salary IS NULL`.

**6. Which operator has higher precedence, `AND` or `OR`?**  
`AND` has higher precedence. Use parentheses to avoid ambiguous logic.

**7. Does `NOT IN` always behave like `<>` for multiple values?**  
Not if NULL appears in the list or in the compared expression. SQL uses TRUE, FALSE, and UNKNOWN.

**8. Is `LIKE` always case-insensitive in MySQL?**  
No. Behavior depends on the collation of the expression.

**9. Does `DISTINCT` remove duplicate rows or duplicate values?**  
It removes duplicate combinations of the selected expressions. Selecting one column removes duplicate values in that column.

**10. Does `SELECT` guarantee result order?**  
No. Add `ORDER BY` for deterministic ordering.

## 6. Final revision checklist

- [x] `AND`, `OR`, `NOT`
- [x] `IN`, `NOT IN`
- [x] `BETWEEN`, `NOT BETWEEN`
- [x] `LIKE`, `NOT LIKE`, `%`, `_`
- [x] `IS NULL`, `IS NOT NULL`
- [x] Operator precedence and parentheses
- [x] Exact inequality (`<>`) versus pattern exclusion (`NOT LIKE`)
- [x] `SELECT DISTINCT` and column aliases
- [x] All 25 practice questions completed after corrections

**Next:** MySQL Lesson 10. Keep practicing by predicting the output of each query before running it in MySQL Workbench.
