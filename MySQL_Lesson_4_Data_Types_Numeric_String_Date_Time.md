# MySQL Lesson 4 — Data Types: Numeric, String, Date/Time

## 1. Learning objectives
By the end of this lesson, you should be able to:
- Explain why a column needs a data type.
- Choose suitable numeric, string, and date/time types.
- Understand common type declarations.
- Avoid common data-type selection mistakes.

## 2. What is a data type?
A data type defines what kind of value a column can store and influences its valid range, storage representation, and operations.

For example:
- An employee age can use an integer type.
- A person's name can use a string type.
- A joining date can use a date type.
- A product price can use a precise decimal type.

Choosing a suitable type helps keep data meaningful and storage efficient.

## 3. Numeric data types

| Type | Purpose | Example |
|---|---|---|
| `TINYINT` | Small integer | status code |
| `SMALLINT` | Small-to-medium integer | small count |
| `INT` / `INTEGER` | General integer | employee ID |
| `BIGINT` | Large integer | large identifier or count |
| `DECIMAL(p,s)` | Exact fixed-point number | money amount |
| `FLOAT` | Approximate floating-point number | scientific measurement |
| `DOUBLE` | Approximate floating-point number with more precision than FLOAT | scientific measurement |

### INT example
```sql
age INT
```
This declares an integer column named `age`.

### DECIMAL example
```sql
salary DECIMAL(10,2)
```
This allows up to 10 total digits, with 2 digits after the decimal point. For example, `12500.75`.

Use `DECIMAL` for values that require exact decimal representation, such as currency. Floating-point types are approximate and are better suited to calculations where approximation is acceptable.

### Signed and unsigned
Integer types are signed by default. `UNSIGNED` excludes negative values and changes the available nonnegative range.

```sql
quantity INT UNSIGNED
```

Use `UNSIGNED` only when negative values are not valid for the column's meaning.

## 4. String data types

| Type | Purpose | Example |
|---|---|---|
| `CHAR(n)` | Fixed-length string | country code |
| `VARCHAR(n)` | Variable-length string with a declared maximum | name, email |
| `TEXT` | Larger text content | description or article body |
| `TINYTEXT`, `MEDIUMTEXT`, `LONGTEXT` | Text types with different maximum capacities | larger text content |

### CHAR example
```sql
country_code CHAR(2)
```
Useful for values that are consistently a fixed length, such as a two-character code.

### VARCHAR example
```sql
employee_name VARCHAR(100)
```
Useful for strings whose lengths vary, up to the declared maximum.

### TEXT example
```sql
description TEXT
```
Useful for longer text. Choose the appropriate text type based on the expected size and the current MySQL version's limits.

## 5. Date and time data types

| Type | Stores | Example |
|---|---|---|
| `DATE` | Calendar date | `2026-12-05` |
| `TIME` | Time of day or duration-like time value | `14:30:00` |
| `DATETIME` | Date and time | `2026-12-05 14:30:00` |
| `TIMESTAMP` | Date and time with time-zone conversion behavior | `2026-12-05 14:30:00` |
| `YEAR` | Year value | `2026` |

### DATE example
```sql
date_of_birth DATE
```

### DATETIME example
```sql
created_at DATETIME
```

### TIMESTAMP note
`TIMESTAMP` values are converted between the session time zone and UTC during storage and retrieval. `DATETIME` does not use that same automatic time-zone conversion behavior. Consider the application's time-zone requirements before choosing.

## 6. Example table using multiple data types

```sql
CREATE TABLE employees (
    emp_id INT,
    employee_name VARCHAR(100),
    age TINYINT UNSIGNED,
    salary DECIMAL(10,2),
    joining_date DATE,
    created_at DATETIME
);
```

This table uses:
- `INT` for an identifier.
- `VARCHAR` for a name.
- `TINYINT UNSIGNED` for a nonnegative age.
- `DECIMAL(10,2)` for salary.
- `DATE` for the joining date.
- `DATETIME` for a date-and-time value.

## 7. Insert sample values

```sql
INSERT INTO employees
(emp_id, employee_name, age, salary, joining_date, created_at)
VALUES
(1, 'Sai', 26, 45000.50, '2025-06-10', '2025-06-10 09:30:00');
```

String and date/time values are written in quotes. Numeric values are normally written without quotes.

## 8. Common data-type selection guidance
- Use integer types for whole-number values.
- Use `DECIMAL` for money and other exact decimal quantities.
- Use `VARCHAR` for variable-length names and identifiers containing letters.
- Use `TEXT` for longer text.
- Use `DATE` when only the date matters.
- Use `DATETIME` or `TIMESTAMP` when both date and time matter; understand their time-zone behavior.
- Do not store dates as ordinary strings when date operations are required.

## 9. Common mistakes
1. Using `FLOAT` for currency when exact decimal arithmetic is required.
2. Choosing a string type for a value that should be treated numerically.
3. Choosing a numeric type for phone numbers. Phone numbers are identifiers, may contain leading zeroes or symbols, and are generally better stored as strings.
4. Choosing `DATE` when the time component is also required.
5. Assuming `DATETIME` and `TIMESTAMP` have identical time-zone behavior.

## 10. Interview questions with answers

**Q1. What is a data type?**  
A data type defines the kind of values a column can store and the operations that are meaningful for those values.

**Q2. What is the difference between INT and BIGINT?**  
Both store integers, but BIGINT supports a much larger numeric range and uses more storage.

**Q3. What is DECIMAL(10,2)?**  
It is a fixed-point numeric type with 10 total digits, of which 2 are after the decimal point.

**Q4. Why is DECIMAL preferred for currency?**  
DECIMAL stores exact decimal values within its defined precision, unlike approximate floating-point types.

**Q5. What is the difference between CHAR and VARCHAR?**  
CHAR is fixed-length; VARCHAR stores variable-length strings up to a declared maximum.

**Q6. What is the difference between DATE and DATETIME?**  
DATE stores a calendar date only. DATETIME stores both date and time.

**Q7. What is the difference between DATETIME and TIMESTAMP?**  
They differ in range and time-zone behavior. TIMESTAMP is converted between the session time zone and UTC; DATETIME does not use that automatic conversion.

**Q8. Which data type would you use for a phone number?**  
Usually a string type such as VARCHAR, because phone numbers are identifiers and may contain leading zeroes or symbols.

## 11. Lesson completion checklist
- [ ] I can choose suitable numeric types.
- [ ] I understand DECIMAL precision and scale.
- [ ] I can compare CHAR, VARCHAR, and TEXT.
- [ ] I can compare DATE, TIME, DATETIME, and TIMESTAMP.
- [ ] I can choose types for a practical employees table.
