# MySQL Lesson 19 – Normalization (1NF, 2NF, 3NF and BCNF)

**Course:** MySQL – 68-Session Roadmap  
**Lesson:** 19 of 68  
**Topic:** Normalization  
**Status:** Completed – teaching and Practice Set 1

## 1. Learning objectives

By the end of this lesson, you should be able to:

- Explain database normalization and why it is useful.
- Identify insertion, update and deletion anomalies.
- Explain 1NF, 2NF, 3NF and BCNF.
- Identify partial and transitive dependencies.
- Distinguish candidate keys, superkeys, primary keys, composite primary keys and non-key attributes.
- Normalize tables and identify primary-key and foreign-key relationships.
- Apply normalization to a simplified HabitFlow data model.

## 2. What is normalization?

**Normalization** is the process of organizing data into well-structured, related tables to reduce unnecessary duplication and avoid data inconsistencies.

For example:

| emp_id | emp_name | department_id | department_name |
|---:|---|---:|---|
| 101 | Ravi | 10 | IT |
| 102 | Kumar | 20 | HR |
| 103 | Priya | 10 | IT |

The department name `IT` is repeated. If the department is renamed, multiple rows may need updating. If one row is missed, the database becomes inconsistent.

Normalization stores each fact in an appropriate place and connects related tables using keys.

**Important:** Normalization does not mean creating as many tables as possible. Tables should be separated when their facts have different dependencies or represent different entities.

---

## 3. Important terminology

### 3.1 Candidate key

A **candidate key** is a minimal set of one or more columns that uniquely identifies every row in a table.

It has two properties:

1. **Uniqueness:** No two rows have the same candidate-key value.
2. **Minimality:** If any column is removed from the candidate key, it no longer uniquely identifies every row.

Example:

| user_id | email | phone | username |
|---:|---|---|---|
| 1 | ravi@example.com | 9000011111 | ravi |
| 2 | kumar@example.com | 9000022222 | kumar |
| 3 | priya@example.com | 9000033333 | priya |

Assume `user_id`, `email` and `phone` are each unique and cannot be NULL.

Candidate keys:
- `user_id`
- `email`
- `phone`

Each column alone uniquely identifies a user and is minimal.

`(user_id, email)` is **not** a candidate key because `user_id` alone is already unique. The combination is not minimal.

A table can have multiple candidate keys. One is selected as the **primary key**; the others are alternate keys.

### 3.2 Superkey

A **superkey** is any set of one or more columns that uniquely identifies every row. It does not have to be minimal.

Using the users example, these are superkeys:
- `user_id`
- `email`
- `phone`
- `(user_id, email)`
- `(user_id, username)`
- `(user_id, email, phone)`

The combinations are superkeys because `user_id` already uniquely identifies each row.

**Remember:**
- Every candidate key is a superkey.
- Not every superkey is a candidate key.
- A candidate key is a minimal superkey.

### 3.3 Composite primary key

A **composite primary key** is a primary key made from two or more columns used together to uniquely identify a row.

Example: `student_courses`

| student_id | course_id | marks |
|---:|---|---:|
| 101 | C01 | 85 |
| 101 | C02 | 90 |
| 102 | C01 | 75 |

A student can enroll in multiple courses, and a course can have multiple students. Neither ID alone identifies an enrollment row. Together they do.

```sql
CREATE TABLE student_courses (
    student_id INT NOT NULL,
    course_id VARCHAR(10) NOT NULL,
    marks INT,
    PRIMARY KEY (student_id, course_id)
);
```

Here `(student_id, course_id)` is the composite primary key. These columns may also be foreign keys referencing `students` and `courses`; primary-key and foreign-key are separate roles.

### 3.4 Non-key column

A **non-key column** is an attribute that is not part of the candidate key being considered. In beginner examples, it usually means a column that is not part of the table's candidate keys.

Example:

| student_id (PK) | student_name |
|---:|---|
| 101 | Ravi |
| 102 | Kumar |

If `student_id` is the only candidate key, `student_name` is a non-key column.

**Careful:** If `email` is also unique and non-NULL, it may be another candidate key. Formal normalization considers all candidate keys, not only the primary key.

### 3.5 Partial dependency

A **partial dependency** occurs when a non-prime attribute depends on only a proper part of a composite candidate key, rather than the whole key.

Example:

| student_id | course_id | student_name | course_name | marks |
|---:|---|---|---|---:|
| 101 | C01 | Ravi | Java | 85 |
| 101 | C02 | Ravi | SQL | 90 |
| 102 | C01 | Kumar | Java | 75 |

Assume the composite key is `(student_id, course_id)` and these dependencies hold:

```text
student_id                  -> student_name
course_id                   -> course_name
(student_id, course_id)     -> marks
```

- `student_id -> student_name`: the name depends only on one part of the composite key.
- `course_id -> course_name`: the course name depends only on the other part.
- `(student_id, course_id) -> marks`: marks depend on the complete key.

The first two are partial dependencies and violate 2NF.

**How to recognize it:** If a candidate key contains multiple columns, check whether a non-key attribute can be determined by only one proper subset of that key.

### 3.6 Update anomaly

An **update anomaly** occurs when the same fact is stored in multiple rows and changing that fact requires updating several rows. If some rows are missed, the database becomes inconsistent.

Example:

| emp_id | emp_name | department_id | department_name |
|---:|---|---:|---|
| 101 | Ravi | 10 | IT |
| 103 | Priya | 10 | IT |

If department 10 is renamed from `IT` to `Technology`, both rows must be updated. If Ravi's row is changed but Priya's is not, the same department ID has two names.

A separate `departments` table stores the department name once.

### 3.7 Insertion anomaly

An **insertion anomaly** occurs when a fact cannot be inserted independently without also inserting an unrelated fact or unnecessary placeholder data.

Example: If department information is stored only in an employee table, the company may be unable to add a new `Finance` department before hiring an employee, because the table also requires employee details.

A separate `departments` table allows the department to be inserted independently.

### 3.8 Deletion anomaly

A **deletion anomaly** occurs when deleting one row unintentionally removes another fact that should have been retained.

Example:

| emp_id | emp_name | department_id | department_name |
|---:|---|---:|---|
| 201 | Arun | 30 | Finance |

If Arun is the only employee in department 30 and his row is deleted, the only stored information about Finance is also lost.

With separate `employees` and `departments` tables, deleting Arun's employee row does not automatically delete the department record unless a deliberate cascading rule is configured.

### Anomaly comparison

| Anomaly | What goes wrong? | Example |
|---|---|---|
| Update | Same fact must be changed in multiple rows | Rename IT in every employee row |
| Insertion | Cannot add one fact independently | Cannot add a department without an employee |
| Deletion | Removing one row accidentally removes another fact | Deleting the only employee also loses department information |

---

## 4. Functional dependency

A **functional dependency** describes a relationship where one column or a set of columns determines another column or set of columns.

Notation:

```text
X -> Y
```

Read this as: “X determines Y.”

Example:

```text
user_id -> username
```

If `user_id` identifies a user, it determines that user's username.

The left-hand side (`X`) is called the **determinant**. A determinant is not automatically a superkey. This distinction is important for BCNF.

---

## 5. First Normal Form (1NF)

A table is in **1NF** when each cell contains a single, atomic value and there are no repeating groups stored in one cell. Each row must be identifiable.

### Example that violates 1NF

| student_id | student_name | phone_numbers |
|---:|---|---|
| 101 | Ravi | 9876543210, 9123456780 |
| 102 | Kumar | 9988776655 |
| 103 | Priya | 9876501234, 9000011111 |

The `phone_numbers` cells for Ravi and Priya contain multiple values.

### One possible normalized design

`students`

| student_id (PK) | student_name |
|---:|---|
| 101 | Ravi |
| 102 | Kumar |
| 103 | Priya |

`student_phones`

| phone_id (PK) | student_id (FK) | phone_number |
|---:|---:|---|
| 1 | 101 | 9876543210 |
| 2 | 101 | 9123456780 |
| 3 | 102 | 9988776655 |
| 4 | 103 | 9876501234 |
| 5 | 103 | 9000011111 |

Each phone number is stored as an individual value.

**Remember:** 1NF is about atomic values and repeating groups. It does not by itself remove all duplication or anomalies.

---

## 6. Second Normal Form (2NF)

A table is in **2NF** when:
1. It is already in 1NF.
2. Every non-prime attribute is fully functionally dependent on every candidate key.

In the common beginner example, this means there are no partial dependencies on a composite candidate key.

**In simpler terms:** A non-key attribute must depend on the whole candidate key, not just part of a composite key.

### Example

`student_courses`

| student_id | course_id | student_name | course_name | marks |
|---:|---|---|---|---:|
| 101 | C01 | Ravi | Java | 85 |
| 101 | C02 | Ravi | SQL | 90 |
| 102 | C01 | Kumar | Java | 75 |

Assume:
- Candidate key: `(student_id, course_id)`
- `student_id -> student_name`
- `course_id -> course_name`
- `(student_id, course_id) -> marks`

Partial dependencies:

```text
student_id -> student_name
course_id  -> course_name
```

The student name depends only on `student_id`, and the course name depends only on `course_id`. These are only parts of the composite key.

### Convert the design into 2NF

`students`

| student_id (PK) | student_name |
|---:|---|
| 101 | Ravi |
| 102 | Kumar |

`courses`

| course_id (PK) | course_name |
|---|---|
| C01 | Java |
| C02 | SQL |

`student_courses`

| student_id (PK, FK) | course_id (PK, FK) | marks |
|---:|---|---:|
| 101 | C01 | 85 |
| 101 | C02 | 90 |
| 102 | C01 | 75 |

Now student name is stored with the student, course name with the course, and marks with the enrollment.

### Full dependency vs partial dependency

| Dependency | Meaning | Type |
|---|---|---|
| `student_id -> student_name` | Only one part of the composite key determines the name | Partial |
| `course_id -> course_name` | Only one part determines the course name | Partial |
| `(student_id, course_id) -> marks` | Both key columns are needed | Full |

### Important single-column-key point

If a table is in 1NF and every candidate key is a single column, it cannot have a partial dependency on a proper subset of that candidate key. Therefore, it satisfies 2NF. It may still violate 3NF.

---

## 7. Third Normal Form (3NF)

A table is in **3NF** when, for every non-trivial functional dependency `X -> A`, at least one of these is true:

- `X` is a superkey, or
- `A` is a prime attribute (part of at least one candidate key).

For common beginner examples, this is often explained as removing transitive dependencies of non-key attributes on candidate keys.

### Example

`employees`

| emp_id (PK) | emp_name | department_id | department_name |
|---:|---|---:|---|
| 101 | Ravi | 10 | IT |
| 102 | Kumar | 20 | HR |
| 103 | Priya | 10 | IT |
| 104 | Arun | 30 | Finance |

Dependencies:

```text
emp_id        -> emp_name
emp_id        -> department_id
department_id -> department_name
```

Dependency chain:

```text
emp_id -> department_id -> department_name
```

`department_name` depends on `department_id`, which is a non-key attribute in the employees table. Therefore, it is transitively dependent on `emp_id`.

### What is transitive dependency?

A transitive dependency is an indirect dependency through another attribute.

```text
A -> B
B -> C
```

A indirectly determines C through B.

In this example:
- `emp_id` determines `department_id`.
- `department_id` determines `department_name`.
- Therefore, `department_name` indirectly depends on `emp_id`.

### Convert the design into 3NF

`departments`

| department_id (PK) | department_name |
|---:|---|
| 10 | IT |
| 20 | HR |
| 30 | Finance |

`employees`

| emp_id (PK) | emp_name | department_id (FK) |
|---:|---|---:|
| 101 | Ravi | 10 |
| 102 | Kumar | 20 |
| 103 | Priya | 10 |
| 104 | Arun | 30 |

Department facts are stored once. The foreign key connects each employee to a department.

### How to identify transitive dependency

Given:

```text
employee_id -> department_id
department_id -> department_location
```

`department_location` is transitively dependent on `employee_id` through `department_id`.

The middle attribute is `department_id`; the final indirectly dependent attribute is `department_location`.

---

## 8. Boyce-Codd Normal Form (BCNF)

BCNF stands for **Boyce-Codd Normal Form**.

A relation is in BCNF if, for every non-trivial functional dependency:

```text
X -> Y
```

`X` must be a superkey.

In simple terms:

**Every determinant must be a superkey.**

### What is a determinant?

In:

```text
department_id -> department_name
```

`department_id` is the determinant because it determines `department_name`.

A determinant is not automatically a superkey. We must check whether it uniquely identifies complete rows.

### Example: student and instructor

Assume these business rules:
1. A student can study with multiple instructors.
2. An instructor can teach multiple students.
3. Each instructor teaches only one course.
4. A course can have multiple instructors.

`student_instructors`

| student_id | instructor | course_id |
|---:|---|---|
| 101 | Raj | C01 |
| 101 | Kumar | C02 |
| 102 | Raj | C01 |
| 103 | Kumar | C02 |

Assume candidate key `(student_id, instructor)`.

The rule “each instructor teaches only one course” gives:

```text
instructor -> course_id
```

But `instructor` alone does not uniquely identify a row because Raj can appear for multiple students.

Therefore:
- `instructor` is a determinant.
- `instructor` is not a superkey.
- The table violates BCNF for this dependency.

### Decompose the table

`instructor_courses`

| instructor (PK) | course_id |
|---|---|
| Raj | C01 |
| Kumar | C02 |

`student_instructors`

| student_id (PK part) | instructor (PK part, FK) |
|---:|---|
| 101 | Raj |
| 101 | Kumar |
| 102 | Raj |
| 103 | Kumar |

In `instructor_courses`, instructor is the key. In `student_instructors`, `(student_id, instructor)` identifies each row.

**Important:** A decomposition should be checked for lossless joins. Some BCNF decompositions may not preserve every original functional dependency. This example follows the stated business rules.

### Difference between 3NF and BCNF

| 3NF | BCNF |
|---|---|
| Allows a dependency `X -> A` if X is a superkey or A is a prime attribute | Requires X to be a superkey for every non-trivial dependency |
| Less strict | More strict |
| A 3NF relation may still violate BCNF | Every BCNF relation is also in 3NF |

**Remember:** Every BCNF relation is in 3NF, but not every 3NF relation is in BCNF.

---

## 9. Normal forms – quick comparison

| Normal form | Main idea |
|---|---|
| 1NF | Atomic values; no repeating groups |
| 2NF | No partial dependency of non-prime attributes on a candidate key |
| 3NF | No disallowed transitive dependency; formal rule also considers prime attributes |
| BCNF | Every determinant in a non-trivial dependency is a superkey |

Memory aid:
- 1NF: One value in each cell.
- 2NF: No dependency on only part of a composite key.
- 3NF: No indirect dependency through a non-key attribute in the common examples.
- BCNF: Every determinant must be a superkey.

---

## 10. HabitFlow practical example

Suppose HabitFlow stores user, habit and category details together:

`habit_details`

| user_id | username | habit_id | habit_name | category_id | category_name |
|---:|---|---:|---|---:|---|
| 1 | Ravi | 101 | Reading | 10 | Personal |
| 1 | Ravi | 102 | Exercise | 20 | Health |
| 2 | Kumar | 101 | Reading | 10 | Personal |

Assume these functional dependencies:

```text
user_id     -> username
habit_id    -> habit_name, category_id
category_id -> category_name
```

### Step 1: Identify the entities

- Users
- Habits
- Categories
- The relationship between users and habits

### Step 2: Create the tables

`users`

| user_id (PK) | username |
|---:|---|
| 1 | Ravi |
| 2 | Kumar |

`categories`

| category_id (PK) | category_name |
|---:|---|
| 10 | Personal |
| 20 | Health |

`habits`

| habit_id (PK) | habit_name | category_id (FK) |
|---:|---|---:|
| 101 | Reading | 10 |
| 102 | Exercise | 20 |

`user_habits`

| user_id (PK, FK) | habit_id (PK, FK) |
|---:|---:|
| 1 | 101 |
| 1 | 102 |
| 2 | 101 |

### Step 3: SQL table definitions

```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    username VARCHAR(100) NOT NULL
);

CREATE TABLE categories (
    category_id INT PRIMARY KEY,
    category_name VARCHAR(100) NOT NULL
);

CREATE TABLE habits (
    habit_id INT PRIMARY KEY,
    habit_name VARCHAR(100) NOT NULL,
    category_id INT NOT NULL,
    FOREIGN KEY (category_id)
        REFERENCES categories(category_id)
);

CREATE TABLE user_habits (
    user_id INT NOT NULL,
    habit_id INT NOT NULL,
    PRIMARY KEY (user_id, habit_id),
    FOREIGN KEY (user_id)
        REFERENCES users(user_id),
    FOREIGN KEY (habit_id)
        REFERENCES habits(habit_id)
);
```

### Step 4: Understand the keys

| Table | Primary key | Foreign key |
|---|---|---|
| users | `user_id` | None in this example |
| categories | `category_id` | None in this example |
| habits | `habit_id` | `category_id` |
| user_habits | `(user_id, habit_id)` | `user_id`, `habit_id` |

**Why is the user_habits primary key only `(user_id, habit_id)`?**

In this simplified model, the same user-habit pair should appear only once. `category_id` is already determined by `habit_id` and belongs in the `habits` table. Adding it to the relationship table's key is unnecessary.

**Scope note:** This is a simplified learning model. A production HabitFlow schema may need additional tables and columns for habit ownership, schedules, completion history, reminders, sharing and other requirements.

---

## 11. Common mistakes to avoid

1. **Confusing candidate key and superkey:** Candidate keys are minimal; superkeys can contain extra columns.
2. **Calling every unique combination a candidate key:** It must also be minimal.
3. **Confusing composite primary key and foreign key:** A composite primary key contains multiple columns. Those columns may also be foreign keys, but these are separate roles.
4. **Thinking every non-key column causes a 2NF violation:** A partial dependency requires a proper subset of a composite candidate key.
5. **Thinking every indirect dependency automatically violates the formal 3NF definition:** The formal rule also allows a dependency when its right-hand attribute is prime.
6. **Thinking a determinant is always a superkey:** BCNF specifically requires checking this.
7. **Putting category data in the wrong table:** If `habit_id -> category_id`, store `category_id` with the habit in this example, not redundantly in every user-habit row.
8. **Assuming normalization always improves every workload:** Normalization improves consistency; denormalization may sometimes be considered for measured performance needs.

---

## 12. Interview questions and answers

### Q1. What is database normalization?

**Answer:** Normalization is the process of organizing database tables to reduce unnecessary duplication and prevent insertion, update and deletion anomalies.

**Explanation:** It separates facts into appropriate related tables and connects them using keys.

### Q2. What is a candidate key?

**Answer:** A candidate key is a minimal set of columns that uniquely identifies every row.

**Explanation:** It must be unique and minimal. A table can have multiple candidate keys.

### Q3. What is a superkey?

**Answer:** A superkey is any set of columns that uniquely identifies every row.

**Explanation:** It can contain extra columns. Every candidate key is a superkey, but not every superkey is a candidate key.

### Q4. What is the difference between a candidate key and a primary key?

**Answer:** A candidate key is any minimal key eligible to identify rows. The primary key is the candidate key selected as the table's main identifier.

**Explanation:** Other candidate keys are alternate keys.

### Q5. What is a composite primary key?

**Answer:** A primary key made from two or more columns.

**Explanation:** `(student_id, course_id)` can identify one student-course enrollment.

### Q6. What is a non-key column?

**Answer:** In a given key analysis, it is an attribute that is not part of the candidate key being considered.

**Explanation:** A column can be part of another candidate key. Formal normalization considers all candidate keys.

### Q7. What is partial dependency?

**Answer:** Partial dependency occurs when a non-prime attribute depends on only a proper subset of a composite candidate key.

**Explanation:** If `(student_id, course_id)` is the key and `student_id -> student_name`, the name depends on only part of the key.

### Q8. What is full functional dependency?

**Answer:** An attribute is fully functionally dependent on a key when it depends on the whole key and not on a proper subset.

**Explanation:** In the enrollment example, `(student_id, course_id) -> marks`.

### Q9. What is an update anomaly?

**Answer:** An update anomaly occurs when the same fact is stored in multiple rows and must be updated in several places.

**Explanation:** Updating a department name in some employee rows but not others creates inconsistent data.

### Q10. What is an insertion anomaly?

**Answer:** An insertion anomaly occurs when a fact cannot be stored independently without inserting unrelated data or placeholder values.

**Explanation:** A department cannot be added if the only table requires an employee record.

### Q11. What is a deletion anomaly?

**Answer:** A deletion anomaly occurs when deleting one row unintentionally removes another fact.

**Explanation:** Deleting the only employee in a department may also remove the only stored department information.

### Q12. What is 1NF?

**Answer:** 1NF requires atomic values in each cell and no repeating groups.

**Explanation:** Multiple phone numbers should not be stored as a comma-separated list in one cell.

### Q13. What is 2NF?

**Answer:** A relation is in 2NF when it is in 1NF and every non-prime attribute is fully functionally dependent on every candidate key.

**Explanation:** In the common composite-key example, it means removing partial dependencies.

### Q14. What is 3NF?

**Answer:** A relation is in 3NF when, for every non-trivial dependency `X -> A`, X is a superkey or A is a prime attribute.

**Explanation:** In common examples, this prevents non-key attributes from depending transitively on a key through another non-key attribute.

### Q15. What is transitive dependency?

**Answer:** A transitive dependency is an indirect dependency through another attribute.

**Explanation:** If `employee_id -> department_id` and `department_id -> department_name`, department name is transitively dependent on employee ID.

### Q16. What is BCNF?

**Answer:** A relation is in BCNF when every determinant in every non-trivial functional dependency is a superkey.

**Explanation:** BCNF is stricter than 3NF.

### Q17. What is the difference between 3NF and BCNF?

**Answer:** 3NF permits a dependency `X -> A` when its determinant is a superkey or its right-hand attribute is prime. BCNF requires the determinant to be a superkey in every non-trivial dependency.

**Explanation:** Every BCNF relation is in 3NF, but a 3NF relation may not be in BCNF.

### Q18. Can a table with a single-column candidate key have a partial dependency?

**Answer:** No, not on that candidate key.

**Explanation:** A single-column key has no non-empty proper subset that could determine a non-prime attribute. The table can still have a transitive dependency and violate 3NF.

### Q19. Why do we use foreign keys after normalization?

**Answer:** Foreign keys connect related tables and help enforce referential integrity.

**Explanation:** For example, `habits.category_id` references `categories.category_id`, ensuring a habit refers to an existing category.

### Q20. Does normalization always mean better performance?

**Answer:** No. Normalization improves consistency and reduces duplication, but queries may need more joins. Denormalization can sometimes help a measured read-performance problem.

**Explanation:** Design for correctness first, then optimize based on actual workload and measurements.

---

## 13. Practice questions – Lesson 19

Try answering these without looking at the explanations above.

### Q1 – 1NF

A `students` table stores two phone numbers in one `phone_numbers` cell. Which normal form is violated, and why?

### Q2 – 2NF

A table has composite key `(student_id, course_id)` and dependencies:

```text
student_id -> student_name
course_id -> course_name
(student_id, course_id) -> marks
```

Identify the two partial dependencies.

### Q3 – 3NF

An employee table has:

```text
emp_id -> department_id
department_id -> department_name
```

Which dependency creates the transitive dependency, and explain why?

### Q4 – BCNF

A table has candidate key `(student_id, instructor)` and dependency:

```text
instructor -> course_id
```

Each instructor teaches only one course, but an instructor can teach multiple students. Why does this table violate BCNF?

### Q5 – HabitFlow

A table contains `user_id`, `username`, `habit_id`, `habit_name`, `category_id`, and `category_name`, with dependencies:

```text
user_id -> username
habit_id -> habit_name, category_id
category_id -> category_name
```

Split it into normalized tables and identify the primary and foreign keys.

---

## 14. Lesson 19 completion checklist

- [x] Understand normalization and why it is needed.
- [x] Understand update, insertion and deletion anomalies.
- [x] Understand candidate key and superkey.
- [x] Understand composite primary key and non-key column.
- [x] Understand partial dependency.
- [x] Understand 1NF.
- [x] Understand 2NF.
- [x] Understand 3NF and transitive dependency.
- [x] Understand BCNF and the superkey requirement.
- [x] Apply normalization to a simplified HabitFlow data model.
- [x] Complete Practice Set 1 and review the correction to the HabitFlow key design.

**Next lesson:** MySQL Lesson 20 – Denormalization and ER Modeling.
