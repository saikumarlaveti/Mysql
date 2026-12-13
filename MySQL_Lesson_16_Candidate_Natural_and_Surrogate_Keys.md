# MySQL Lesson 16 – Candidate, Natural and Surrogate Keys

## Learning objectives
- Understand candidate keys.
- Distinguish natural keys from surrogate keys.
- Identify candidate keys from table definitions.
- Choose primary keys for application schemas.

## 1. Candidate key
A candidate key is a minimal set of column(s) that uniquely identifies each row.

It must be:
1. Unique: no two rows share the key value.
2. Minimal: no column can be removed while retaining uniqueness.
3. Non-NULL for the key value.

## 2. Candidate-key example
Suppose a users table has `user_id`, `email`, `phone`, and `username`. Assume `user_id`, `email`, and `phone` are each unique and NOT NULL. Each of those three columns individually is a candidate key.

The combination `(user_id, email)` is not a candidate key because it is not minimal: `user_id` alone already identifies a row.

## 3. Natural key
A natural key is a meaningful real-world value used to identify a record.

Examples include an email address, passport number, or ISBN.

Advantages:
- Has meaning outside the database.
- May avoid introducing an extra identifier.

Disadvantages:
- Business values can change.
- Values may be long or have privacy implications.
- Uniqueness rules may change.

## 4. Surrogate key
A surrogate key is an artificial identifier created for database use, usually without business meaning.

Examples: `user_id`, `customer_id`, `order_id`.

Advantages:
- Usually stable.
- Often compact and practical for relationships.
- Separates database identity from changing business data.

Disadvantages:
- Has no business meaning.
- Separate UNIQUE constraints may still be needed for business rules such as unique email.

## 5. Comparison

| Key type | Meaning | Example |
|---|---|---|
| Candidate key | Minimal unique identifier | user_id, email |
| Natural key | Meaningful real-world identifier | Email, ISBN |
| Surrogate key | Artificial database identifier | Auto-generated user_id |

A candidate key can be natural or surrogate. These terms describe different properties.

## 6. Practical users table

```sql
CREATE TABLE users (
    user_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(150) NOT NULL UNIQUE,
    username VARCHAR(100) NOT NULL
);
```

- `user_id` is a surrogate key and a candidate key selected as the primary key.
- `email` is a natural candidate key, protected by UNIQUE and NOT NULL.
- `username` is not necessarily a key unless the application requires uniqueness.

## 7. Choosing a primary key
Consider stability, uniqueness, non-NULL requirements, simplicity, size, whether a business value can change, and whether it exposes personal information.

For many application tables, a surrogate identifier is practical while natural business identifiers can have separate UNIQUE constraints.

## 8. Common mistakes
1. Calling a non-minimal combination a candidate key.
2. Assuming a nullable unique column is automatically a candidate key.
3. Thinking a natural key must be the primary key.
4. Thinking a surrogate key replaces all business uniqueness rules.
5. Forgetting that the selected primary key is one of the candidate keys.

## 9. Interview questions and answers
**Q1. What is a candidate key?** A minimal set of non-NULL column(s) that uniquely identifies a row.

**Q2. What is a natural key?** A key based on a meaningful real-world attribute, such as an ISBN or email address.

**Q3. What is a surrogate key?** An artificial identifier created for database use, such as an auto-generated ID.

**Q4. Can a candidate key be a surrogate key?** Yes, if it is unique, non-NULL, and minimal.

**Q5. Can a table have multiple candidate keys?** Yes. One is selected as the primary key; other candidate keys can be enforced with UNIQUE constraints.

**Q6. Why choose a surrogate key instead of email as primary key?** Email can change; a surrogate ID can remain stable.

**Q7. Is a combination of two unique columns automatically a candidate key?** No. It must be minimal.

## 10. Revision checklist
- [ ] Define candidate key and minimality.
- [ ] Identify candidate keys in a sample table.
- [ ] Explain natural keys.
- [ ] Explain surrogate keys.
- [ ] Choose a primary key for an application table.
