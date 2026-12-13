# MySQL Lesson 15 – Primary Key and AUTO_INCREMENT

## Learning objectives
- Understand primary-key rules.
- Create single-column and composite primary keys.
- Use AUTO_INCREMENT.
- Connect MySQL keys to Java/JPA.

## 1. Primary key
A primary key is a column, or combination of columns, that uniquely identifies each row.

Rules:
- Values must be unique.
- A primary-key column cannot contain NULL.
- A table has one primary-key constraint.
- That constraint may contain multiple columns.

## 2. Single-column primary key

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(100) NOT NULL
);
```

```sql
INSERT INTO students VALUES (1, 'Sai');
INSERT INTO students VALUES (2, 'Ravi');
```

A duplicate ID or NULL primary-key value is rejected.

## 3. Named primary-key constraint

```sql
CREATE TABLE students (
    student_id INT,
    student_name VARCHAR(100),
    CONSTRAINT pk_students PRIMARY KEY (student_id)
);
```

## 4. Composite primary key
A composite primary key uses multiple columns. Their combination must be unique.

```sql
CREATE TABLE enrollments (
    student_id INT,
    course_id INT,
    enrollment_date DATE,
    PRIMARY KEY (student_id, course_id)
);
```

The same student-course pair cannot occur twice. Each column does not need to be unique by itself.

## 5. AUTO_INCREMENT
AUTO_INCREMENT generates a numeric value when an INSERT omits the column or supplies NULL for it.

```sql
CREATE TABLE products (
    product_id INT AUTO_INCREMENT PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL,
    price DECIMAL(10,2)
);
```

```sql
INSERT INTO products (product_name, price)
VALUES ('Keyboard', 1200.00);

INSERT INTO products (product_name, price)
VALUES ('Mouse', 500.00);
```

For a new table, the generated IDs will normally start at 1 and then 2.

## 6. Explicit values and gaps
You can explicitly insert a permitted value into an AUTO_INCREMENT column:

```sql
INSERT INTO products (product_id, product_name, price)
VALUES (10, 'Monitor', 9000.00);
```

The next generated value will normally be greater than the current maximum. Gaps can occur; AUTO_INCREMENT values are not guaranteed to be gap-free.

## 7. Set the next AUTO_INCREMENT value

```sql
ALTER TABLE products AUTO_INCREMENT = 100;
```

This sets the next value to at least 100, provided it is higher than the current maximum.

## 8. PRIMARY KEY vs AUTO_INCREMENT
- PRIMARY KEY enforces unique, non-NULL row identification.
- AUTO_INCREMENT generates numeric values.
- They are often used together, but they are different features.

## 9. Java / Spring Data JPA connection

```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long habitId;
```

`@Id` identifies the entity primary key. `GenerationType.IDENTITY` uses the database identity/auto-increment mechanism.

## 10. Common mistakes
1. Assuming a primary key can contain NULL.
2. Thinking a table can have multiple primary-key constraints.
3. Thinking each column of a composite key must be individually unique.
4. Assuming AUTO_INCREMENT values are consecutive.
5. Confusing AUTO_INCREMENT with PRIMARY KEY.

## 11. Interview questions and answers
**Q1. What is a primary key?** A column or set of columns that uniquely identifies each row and cannot contain NULL.

**Q2. Can a table have two primary keys?** No. It has one primary-key constraint, which may contain multiple columns.

**Q3. What is a composite primary key?** A primary key formed from two or more columns.

**Q4. What is AUTO_INCREMENT?** A MySQL attribute that generates numeric values when a value is not supplied.

**Q5. Are AUTO_INCREMENT values gap-free?** No. Rollbacks, deletes, and other operations can leave gaps.

**Q6. Can an explicit value be inserted into an AUTO_INCREMENT column?** Yes, if it is valid and does not violate constraints.

**Q7. How is AUTO_INCREMENT commonly mapped in JPA?** With @Id and @GeneratedValue(strategy = GenerationType.IDENTITY).

## 12. Revision checklist
- [ ] Create a single-column primary key.
- [ ] Create a named primary-key constraint.
- [ ] Create a composite primary key.
- [ ] Create an AUTO_INCREMENT primary key.
- [ ] Explain why AUTO_INCREMENT values can have gaps.
