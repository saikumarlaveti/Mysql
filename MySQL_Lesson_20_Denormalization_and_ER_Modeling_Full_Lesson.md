# MySQL Lesson 20 – Denormalization and ER Modeling

**Course:** MySQL Learning Roadmap  
**Lesson:** 20 of 68  
**Topics:** Denormalization, Entity-Relationship (ER) Modeling, entities, attributes, relationships, cardinality, and foreign key placement  
**Examples:** MySQL 8.0 and HabitFlow – Habit Tracker Backend

## 1. Learning Objectives

By the end of this lesson, you should be able to:

- Explain normalization and denormalization.
- Explain why denormalization may improve read performance and what trade-offs it introduces.
- Understand ER modeling, entities, attributes, relationships, and cardinality.
- Identify one-to-one, one-to-many, and many-to-many relationships.
- Place foreign keys correctly.
- Design junction tables for many-to-many relationships.
- Apply these concepts to a simplified HabitFlow database.

# Part A – Denormalization

## 2. What Is Denormalization?

**Denormalization** is the intentional introduction of data redundancy, or the combining of data, to improve read performance.

A normalized database separates information into related tables to reduce unnecessary duplication. Queries can retrieve related information using JOINs.

If a frequently executed query has a measured performance problem, a team may decide to store some frequently accessed information together. This can reduce the work required by selected read queries.

**Simple definition:** Denormalization intentionally introduces some data duplication to improve read performance.

## 3. Normalization vs. Denormalization

| Normalization | Denormalization |
|---|---|
| Reduces unnecessary duplication. | Intentionally introduces some duplication. |
| Helps maintain data consistency. | Requires extra care to maintain consistency. |
| Separates information into related tables. | May combine or duplicate frequently accessed information. |
| Often uses JOINs to retrieve related information. | May reduce the number or cost of JOINs for selected queries. |
| Helps avoid update anomalies caused by repeated facts. | Can make updates more complicated. |

Neither approach is automatically best for every workload. Choose based on requirements and measured performance.

## 4. Denormalization Example

Suppose an application has two normalized tables: `customers` and `orders`.

### 4.1 Normalized design

**customers**

| customer_id | customer_name |
|---:|---|
| 1 | Sai |
| 2 | Rahul |

**orders**

| order_id | customer_id | order_amount |
|---:|---:|---:|
| 101 | 1 | 1500.00 |
| 102 | 1 | 2000.00 |
| 103 | 2 | 1000.00 |

To display order details with customer names, use a JOIN:

```sql
SELECT
    o.order_id,
    c.customer_name,
    o.order_amount
FROM orders AS o
INNER JOIN customers AS c
    ON o.customer_id = c.customer_id;
```

### 4.2 Denormalized design

Suppose measured performance analysis justifies storing `customer_name` directly in `orders`.

| order_id | customer_id | customer_name | order_amount |
|---:|---:|---|---:|
| 101 | 1 | Sai | 1500.00 |
| 102 | 1 | Sai | 2000.00 |
| 103 | 2 | Rahul | 1000.00 |

A query for these fields no longer needs to join `customers`:

```sql
SELECT order_id, customer_name, order_amount
FROM orders;
```

This is denormalization because the customer name is duplicated in multiple order rows.

## 5. Disadvantages of Denormalization

### 5.1 Update anomaly and inconsistent data

Suppose Sai changes their name to Sai Kumar. In the denormalized `orders` table, every order row containing the old name may need to be updated.

If only some rows are updated:

| order_id | customer_id | customer_name |
|---:|---:|---|
| 101 | 1 | Sai Kumar |
| 102 | 1 | Sai |
| 103 | 2 | Rahul |

The same customer now has different names in different rows. This is an **update anomaly** and a data consistency problem.

### 5.2 Other disadvantages

- More storage may be required.
- Inserts and updates can become more complicated.
- Duplicated values must be synchronized.
- Application code and database processes become harder to maintain.
- Incorrect synchronization can make reports inconsistent.

## 6. When Should Denormalization Be Considered?

Denormalization may be considered when:

- A read-heavy application repeatedly executes expensive queries.
- Reports or dashboards frequently need the same combined information.
- Query analysis shows that joins or repeated calculations are a genuine bottleneck.
- Indexes and query improvements have been evaluated.
- The measured performance benefit justifies the maintenance cost.

**Important:** Do not denormalize just because a query contains a JOIN. First measure performance, inspect the execution plan, and evaluate indexes and other improvements.

## 7. Three Database Anomalies – Revision

| Anomaly | Meaning | Example |
|---|---|---|
| Update anomaly | The same fact is stored in multiple places and not all copies are updated. | A customer's new address is updated in only 80 of 100 order rows. |
| Insertion anomaly | A fact cannot be inserted without also inserting unrelated information because of the table design. | A department cannot be recorded until an employee is assigned because both facts are forced into one table. |
| Deletion anomaly | Deleting one record unintentionally removes another fact. | Deleting the last employee in a department also removes the only stored information about that department. |

# Part B – ER Modeling

## 8. What Is ER Modeling?

**Entity-Relationship (ER) modeling** is a way to plan and represent the structure of a database before creating its tables.

It helps identify:

- What information the application needs to store.
- Which entities should be represented as tables.
- Which attributes belong to each entity.
- How entities are related.
- The cardinality of each relationship.

An ER diagram visually represents entities and their relationships.

## 9. Main Components of ER Modeling

### 9.1 Entity

An **entity** is a real-world object, person, concept, or thing about which an application stores information.

HabitFlow examples: User, Habit, Category, Reminder, and Habit Completion.

In a relational database, an entity is commonly represented by a table.

### 9.2 Attribute

An **attribute** describes a property of an entity. In a relational table, attributes are represented by columns.

**User attributes:** `user_id`, `username`, `email`, `password_hash`, `timezone`.

**Habit attributes:** `habit_id`, `habit_name`, `description`, `category_id`.

### 9.3 Relationship

A **relationship** describes how two entities are connected.

Examples:

- A user creates habits.
- A category contains habits.
- A habit has completion records.
- A user has reminders.

### 9.4 Cardinality

**Cardinality** describes how many records of one entity can be associated with records of another entity.

The three common relationship types are:

1. One-to-One (1:1)
2. One-to-Many (1:N)
3. Many-to-Many (M:N)

# Part C – Relationship Types and Foreign Key Placement

## 10. One-to-One Relationship (1:1)

A one-to-one relationship means one record in the first table is associated with at most one record in the second table, and vice versa.

### Example: Users and User Profiles

- One user has one profile.
- One profile belongs to one user.

**users**

| user_id (PK) | username |
|---:|---|
| 1 | Sai |
| 2 | Rahul |

**user_profiles**

| profile_id (PK) | user_id (FK, UNIQUE) | bio |
|---:|---:|---|
| 501 | 1 | Backend developer |
| 502 | 2 | Student |

```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    username VARCHAR(100) NOT NULL
);

CREATE TABLE user_profiles (
    profile_id INT PRIMARY KEY,
    user_id INT NOT NULL UNIQUE,
    bio VARCHAR(255),
    CONSTRAINT fk_user_profiles_user
        FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```

### Why do we need UNIQUE?

A foreign key alone allows multiple profile rows to reference the same user. The `UNIQUE` constraint prevents the same `user_id` from appearing in multiple profile rows.

- `FOREIGN KEY` ensures the referenced user exists.
- `UNIQUE` ensures a user is not referenced by multiple profile rows.
- `NOT NULL` ensures each profile row has a user ID.

**Remember:** A common way to implement a one-to-one relationship is a foreign key with a `UNIQUE` constraint.

## 11. One-to-Many Relationship (1:N)

A one-to-many relationship means one record in the first table can be associated with multiple records in the second table, while each record in the second table is associated with one record in the first table.

### Example: Categories and Habits

- One category can contain many habits.
- Each habit belongs to one category in this simplified design.

**categories**

| category_id (PK) | category_name |
|---:|---|
| 1 | Health |
| 2 | Learning |

**habits**

| habit_id (PK) | habit_name | category_id (FK) |
|---:|---|---:|
| 101 | Daily Walking | 1 |
| 102 | Drinking Water | 1 |
| 103 | Reading Books | 2 |

```sql
CREATE TABLE categories (
    category_id INT PRIMARY KEY,
    category_name VARCHAR(100) NOT NULL
);

CREATE TABLE habits (
    habit_id INT PRIMARY KEY,
    habit_name VARCHAR(100) NOT NULL,
    category_id INT,
    CONSTRAINT fk_habits_category
        FOREIGN KEY (category_id) REFERENCES categories(category_id)
);
```

### Where does the foreign key go?

The foreign key goes on the **many side**. Here, `habits` is the many side, so `category_id` is stored in `habits`.

Another example:

- One customer can place many orders.
- Each order belongs to one customer.
- Therefore, `customer_id` belongs in `orders`.

**Remember:** In a one-to-many relationship, place the foreign key on the many side.

## 12. Many-to-Many Relationship (M:N)

A many-to-many relationship means:

- One record in the first table can be associated with multiple records in the second table.
- One record in the second table can also be associated with multiple records in the first table.

### Example: Students and Courses

- One student can enroll in multiple courses.
- One course can have multiple students.

A single foreign key in either parent table cannot represent all these associations cleanly. Create a **junction table**, also called a bridge or associative table.

**students**

| student_id (PK) | student_name |
|---:|---|
| 1 | Sai |
| 2 | Rahul |

**courses**

| course_id (PK) | course_name |
|---:|---|
| 101 | Java |
| 102 | MySQL |

**student_courses**

| student_id (PK, FK) | course_id (PK, FK) |
|---:|---:|
| 1 | 101 |
| 1 | 102 |
| 2 | 101 |

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(100) NOT NULL
);

CREATE TABLE courses (
    course_id INT PRIMARY KEY,
    course_name VARCHAR(100) NOT NULL
);

CREATE TABLE student_courses (
    student_id INT NOT NULL,
    course_id INT NOT NULL,
    enrollment_date DATE,
    PRIMARY KEY (student_id, course_id),
    CONSTRAINT fk_student_courses_student
        FOREIGN KEY (student_id) REFERENCES students(student_id),
    CONSTRAINT fk_student_courses_course
        FOREIGN KEY (course_id) REFERENCES courses(course_id)
);
```

### Why use a composite primary key?

The combination `(student_id, course_id)` uniquely identifies an enrollment.

It allows:

- Student 1 to enroll in courses 101 and 102.
- Course 101 to have students 1 and 2.
- The same student-course combination to be stored only once.

The junction table converts one many-to-many relationship into two one-to-many relationships:

- One student → many `student_courses` rows.
- One course → many `student_courses` rows.

**Remember:** Use a junction table to implement a many-to-many relationship.

# Part D – HabitFlow ER Design

## 13. HabitFlow Entities

A simplified HabitFlow model may contain these entities:

| Entity | Example attributes |
|---|---|
| users | user_id, username, email, password_hash, timezone |
| categories | category_id, category_name |
| habits | habit_id, habit_name, description, user_id, category_id |
| habit_completions | completion_id, habit_id, completion_date |
| reminders | reminder_id, user_id, habit_id, reminder_time |

This is a learning model, not a complete production schema. Real requirements may need additional columns, constraints, schedule tables, ownership rules, and timezone handling.

## 14. HabitFlow Relationships

### 14.1 User and Habits

In the simplified design:

- One user can create multiple habits.
- Each habit belongs to one user.

Relationship: **One-to-Many (1:N)**.  
Foreign key: `user_id` in `habits`.

### 14.2 Category and Habits

- One category can contain multiple habits.
- Each habit belongs to one category.

Relationship: **One-to-Many (1:N)**.  
Foreign key: `category_id` in `habits`.

### 14.3 Habit and Habit Completions

- One habit can have many completion records.
- Each completion record belongs to one habit.

Relationship: **One-to-Many (1:N)**.  
Foreign key: `habit_id` in `habit_completions`, because it is the many side.

```sql
CREATE TABLE habit_completions (
    completion_id INT PRIMARY KEY,
    habit_id INT NOT NULL,
    completion_date DATE NOT NULL,
    CONSTRAINT fk_completions_habit
        FOREIGN KEY (habit_id) REFERENCES habits(habit_id)
);
```

### 14.4 Users and Habits – Alternative Shared-Habit Model

If the application allows multiple users to share or be assigned the same habit, users and habits have a many-to-many relationship. Use a junction table:

```sql
CREATE TABLE user_habits (
    user_id INT NOT NULL,
    habit_id INT NOT NULL,
    PRIMARY KEY (user_id, habit_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (habit_id) REFERENCES habits(habit_id)
);
```

Do not use both designs without a clear requirement. Choose the model that matches the application's ownership and sharing rules:

- One user owns each habit → `user_id` can be a foreign key in `habits`.
- Multiple users can be associated with the same habit → use `user_habits`.

## 15. HabitFlow Relationship Summary

| Relationship | Type | Foreign key / implementation |
|---|---|---|
| Users → User Profiles | 1:1 | `user_profiles.user_id` with `UNIQUE` |
| Users → Habits (one owner per habit) | 1:N | `habits.user_id` |
| Categories → Habits | 1:N | `habits.category_id` |
| Habits → Habit Completions | 1:N | `habit_completions.habit_id` |
| Users ↔ Habits (shared assignment model) | M:N | `user_habits` junction table |
| Users → Reminders | 1:N | `reminders.user_id` |
| Habits → Reminders (one habit per reminder) | 1:N | `reminders.habit_id` |

# Part E – Quick Revision

## 16. Important Rules to Remember

1. Normalization reduces unnecessary data duplication.
2. Denormalization intentionally introduces some redundancy to improve read performance.
3. Denormalization can cause update anomalies if duplicated values are not synchronized.
4. An entity is an object or concept about which data is stored.
5. An attribute describes an entity and is commonly represented by a column.
6. A relationship describes how entities are connected.
7. Cardinality describes how many records can participate in a relationship.
8. One-to-One: commonly implemented using a foreign key with `UNIQUE`.
9. One-to-Many: put the foreign key on the many side.
10. Many-to-Many: use a junction table with foreign keys to both parent tables.
11. A composite primary key can prevent duplicate pairs in a junction table.
12. Measure performance before deciding to denormalize.

## 17. Common Interview Traps

- A foreign key alone does not enforce one-to-one; add `UNIQUE` when each referenced row may be associated with only one child row.
- A junction table is not normally needed for a simple one-to-many relationship.
- In a one-to-many relationship, the foreign key belongs on the many side, not the one side.
- A JOIN does not itself mean a database is poorly normalized. JOINs are a normal way to retrieve related data.
- Denormalization does not guarantee better performance. Measure the workload and trade-offs.
- In a many-to-many relationship, the junction table usually has two foreign keys; those columns can form a composite primary key.
- Decide whether HabitFlow habits are owned by one user or shared by multiple users before choosing between `habits.user_id` and a `user_habits` junction table.

# Part F – Interview Questions and Answers

## 18. Interview Q&A

### Q1. What is denormalization?

**Answer:** Denormalization is the intentional introduction of data redundancy or the combining of data to improve read performance.

**Explanation:** It may reduce the cost of frequently executed queries, but duplicated data must be kept consistent.

### Q2. What is the difference between normalization and denormalization?

**Answer:** Normalization reduces unnecessary duplication by organizing data into related tables. Denormalization intentionally introduces some duplication to improve selected read operations.

**Explanation:** Normalization emphasizes data organization and consistency; denormalization is a performance trade-off.

### Q3. What is one disadvantage of denormalization?

**Answer:** It can cause update anomalies and data inconsistency.

**Explanation:** If the same fact is duplicated across multiple rows, every copy must be updated correctly when that fact changes.

### Q4. When should denormalization be considered?

**Answer:** After measuring a real performance problem and evaluating query plans, indexes, and other optimization options.

**Explanation:** Denormalization should be based on evidence, not applied automatically whenever a query uses JOINs.

### Q5. What is ER modeling?

**Answer:** Entity-Relationship modeling is a way to represent entities, their attributes, and their relationships before implementing a database.

**Explanation:** It helps plan a database schema that reflects application requirements.

### Q6. What is an entity?

**Answer:** An entity is an object, person, concept, or thing about which the application stores information.

**Example:** User, Habit, Category, and Order.

### Q7. What is an attribute?

**Answer:** An attribute is a property that describes an entity.

**Example:** `user_id`, `username`, and `email` are attributes of a User entity.

### Q8. What is cardinality?

**Answer:** Cardinality describes how many records of one entity can be associated with records of another entity.

**Explanation:** Common relationship types are 1:1, 1:N, and M:N.

### Q9. How do you implement a one-to-one relationship?

**Answer:** A common implementation is a foreign key in one table with a `UNIQUE` constraint.

**Explanation:** The foreign key validates the reference, while `UNIQUE` prevents multiple rows from referencing the same parent row. Use `NOT NULL` if the reference is mandatory.

### Q10. How do you implement a one-to-many relationship?

**Answer:** Place a foreign key in the table on the many side.

**Example:** If one customer can place many orders, put `customer_id` in `orders`.

### Q11. How do you implement a many-to-many relationship?

**Answer:** Create a junction table containing foreign keys to both parent tables.

**Example:** `student_courses` connects students and courses.

### Q12. What is a junction table?

**Answer:** A junction table, also called a bridge or associative table, represents associations between two entities in a many-to-many relationship.

**Explanation:** It converts the many-to-many relationship into two one-to-many relationships.

### Q13. Why can a junction table use a composite primary key?

**Answer:** The combination of the two foreign keys can uniquely identify each association.

**Example:** `(student_id, course_id)` prevents the same student-course pair from appearing twice.

### Q14. Where should the foreign key be placed in a country-state relationship?

**Answer:** In the `states` table.

**Explanation:** One country can have many states, so `states` is the many side.

### Q15. Where should the foreign key be placed when one habit has many completion records?

**Answer:** In `habit_completions`.

**Explanation:** Each completion record belongs to one habit, and one habit can have multiple completion records.

### Q16. What is an update anomaly?

**Answer:** An update anomaly occurs when the same fact is stored in multiple places and not all copies are updated consistently.

**Example:** A customer's new address is updated in some order rows but not others.

### Q17. What is an insertion anomaly?

**Answer:** An insertion anomaly occurs when a fact cannot be inserted without also inserting unrelated information because of the table's design.

### Q18. What is a deletion anomaly?

**Answer:** A deletion anomaly occurs when deleting one record unintentionally removes another fact that should have been retained.

### Q19. Does using JOIN mean a database is not properly designed?

**Answer:** No. JOINs are a normal feature of relational databases and are commonly used to retrieve related information from normalized tables.

### Q20. Does denormalization always improve performance?

**Answer:** No. It may improve particular read workloads, but it can increase storage and maintenance costs. Performance should be measured before and after the change.

# Part G – Practice Questions and Answer Key

## 19. Practice Set 1 – Fundamentals

**Q1.** A team stores `customer_name` in the `orders` table to reduce a JOIN. What is this called, and what is one disadvantage?  
**Answer:** Denormalization. Duplicated names must be maintained, and missed updates can cause inconsistent data.

**Q2.** One category contains many habits, and each habit belongs to one category. What is the relationship?  
**Answer:** One-to-Many (1:N).

**Q3.** One user can be associated with many habits, and one habit can be associated with many users. What is the relationship?  
**Answer:** Many-to-Many (M:N), implemented using a junction table.

**Q4.** How can a one-to-one user-profile relationship be enforced?  
**Answer:** Use a foreign key with a `UNIQUE` constraint on `user_id` in `user_profiles` (and `NOT NULL` if every profile must belong to a user).

**Q5.** Where should `category_id` be placed when each habit belongs to one category and a category can contain many habits?  
**Answer:** In the `habits` table, because it is the many side.

## 20. Practice Set 2 – Practical Scenarios

**Q1.** A department name is duplicated in employee records to avoid a JOIN. What disadvantage can occur?  
**Answer:** Data redundancy and update anomalies when the department name changes.

**Q2.** One habit can have many completion records. Where does the foreign key go?  
**Answer:** In `habit_completions`, the many side.

**Q3.** A student can take many courses and a course can have many students. What table is needed?  
**Answer:** A junction table such as `student_courses`.

**Q4.** A user can have only one profile. What constraint is missing if the profile table has only a foreign key?  
**Answer:** `UNIQUE` on `user_id`.

**Q5.** In a simplified HabitFlow design where each habit belongs to one user and one category, where do `user_id` and `category_id` go?  
**Answer:** Both foreign keys go in `habits`.

## 21. Practice Set 3 – Advanced Scenarios

**Q1.** One doctor can treat many patients, and one patient can be treated by many doctors. What is the relationship?  
**Answer:** Many-to-Many; use a junction table such as `doctor_patients`.

**Q2.** One customer can place many orders. Where does `customer_id` go?  
**Answer:** In `orders`.

**Q3.** A customer's address is stored in 100 order rows, but only 80 rows are updated after an address change. What anomaly occurs?  
**Answer:** Update anomaly.

**Q4.** One country has many states, and each state belongs to one country. Where does `country_id` go?  
**Answer:** In `states`.

**Q5.** A report is slow because of expensive joins. After measuring, a team stores frequently accessed information together. What technique is this?  
**Answer:** Denormalization.

## 22. Practice Set 4 – Interview-Level Questions

**Q1.** Department names are repeated in employee rows. What problem can this create?  
**Answer:** Data redundancy and update anomalies.

**Q2.** One employee has one company ID card, and each card belongs to one employee. What is the relationship?  
**Answer:** One-to-One.

**Q3.** How can order information be retrieved with customer names without duplicating customer names in `orders`?  
**Answer:** Use a JOIN between `orders` and `customers`.

**Q4.** Which columns should form the composite primary key in `student_courses`?  
**Answer:** `(student_id, course_id)`.

**Q5.** Should denormalization be applied whenever a dashboard query has expensive joins?  
**Answer:** No. Measure performance, inspect execution plans, and evaluate trade-offs before denormalizing.

## 23. Practice Set 5 – Final Challenge

**Q1.** One customer can have multiple bank accounts, and each account belongs to one customer. Where does `customer_id` go?  
**Answer:** In `accounts`, the many side.

**Q2.** A customer's name is duplicated in multiple order rows, and only some rows are updated after a name change. What anomaly occurs?  
**Answer:** Update anomaly.

**Q3.** In a simplified HabitFlow model, one user owns many habits and each habit belongs to one category. Where do the foreign keys go?  
**Answer:** Both `user_id` and `category_id` go in `habits`.

**Q4.** What does a junction table do to a many-to-many relationship?  
**Answer:** It represents the relationship as two one-to-many relationships.

**Q5.** A team duplicates selected data after measuring expensive dashboard queries. What is this technique?  
**Answer:** Denormalization.

## 24. Practice Performance Record

| Practice set | Score |
|---|---:|
| Set 1 | 5/5 |
| Set 2 | 4/5 |
| Set 3 | 4/5 |
| Set 4 | 5/5 |
| Set 5 | 3/5 |
| **Total** | **21/25 (84%)** |

### Topics to revise

1. Foreign key placement in one-to-many relationships.
2. Recognizing when a junction table is necessary.
3. HabitFlow relationship design: distinguish one-owner-per-habit from shared-habit many-to-many requirements.

## 25. Lesson 20 Completion Checklist

- [x] Understand denormalization.
- [x] Compare normalization and denormalization.
- [x] Understand the benefits and disadvantages of denormalization.
- [x] Understand update, insertion, and deletion anomalies.
- [x] Understand ER modeling.
- [x] Identify entities and attributes.
- [x] Understand relationships and cardinality.
- [x] Understand one-to-one relationships.
- [x] Understand one-to-many relationships.
- [x] Understand many-to-many relationships.
- [x] Understand junction tables and composite primary keys.
- [x] Apply ER modeling to a simplified HabitFlow schema.
- [x] Complete five practice sets.

**Lesson 20 status: Completed**  
**Next lesson:** MySQL Lesson 21 – INNER JOIN

## 26. Final Revision Summary

- Normalization reduces unnecessary duplication.
- Denormalization intentionally introduces some duplication for selected performance benefits.
- Denormalization can create update anomalies and additional maintenance work.
- ER modeling identifies entities, attributes, relationships, and cardinality.
- One-to-One: use a foreign key with `UNIQUE`.
- One-to-Many: place the foreign key on the many side.
- Many-to-Many: create a junction table with foreign keys to both parent tables.
- Use a composite primary key in a junction table when the pair of foreign keys uniquely identifies each association.
- Always design relationships according to actual application requirements.
- Measure performance before denormalizing.
