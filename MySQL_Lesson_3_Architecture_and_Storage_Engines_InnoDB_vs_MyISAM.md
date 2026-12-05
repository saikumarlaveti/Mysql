# MySQL Lesson 3 — MySQL Architecture and Storage Engines (InnoDB vs MyISAM)

## 1. Learning objectives
By the end of this lesson, you should be able to:
- Describe the high-level flow of a MySQL query.
- Identify the connection, SQL processing, and storage layers.
- Explain what a storage engine does.
- Compare InnoDB and MyISAM.
- Understand why InnoDB is the usual choice for transactional applications.

## 2. High-level MySQL architecture
A simplified query flow is:

`Client → Connection handling → SQL processing → Storage engine → Data`

1. **Client:** An application or tool such as MySQL Workbench sends a request.
2. **Connection handling:** MySQL accepts the connection and checks authentication and permissions.
3. **SQL processing:** MySQL parses and validates the SQL statement, then determines how to execute it.
4. **Storage engine:** The selected engine performs storage-related operations.
5. **Result:** MySQL returns the result to the client.

This is a simplified learning model. Internal execution includes additional components and optimizations.

## 3. Connection layer
The connection layer manages client sessions. It is involved in:
- Accepting client connections.
- Authenticating users.
- Checking privileges.
- Managing session context.

For example, when a Spring Boot application connects to MySQL, it establishes a database connection using a configured account.

## 4. SQL processing layer
The SQL processing path includes work such as:
- Parsing SQL syntax.
- Validating names and permissions.
- Optimizing the query plan.
- Executing the statement.

Example:

```sql
SELECT employee_name
FROM employees
WHERE department = 'IT';
```

MySQL checks the statement, determines an execution strategy, asks the storage engine to retrieve the required data, and returns matching rows.

## 5. Storage engine
A storage engine is the MySQL component responsible for the lower-level storage and retrieval behavior of a table.

Different engines can provide different capabilities, such as transaction support, locking behavior, and indexing features.

In MySQL, storage engines are associated with tables. A database can contain tables that use different engines, subject to the server version and configuration.

## 6. InnoDB
InnoDB is the default storage engine in modern MySQL installations and is designed for transactional workloads.

Important capabilities include:
- Transaction support with `COMMIT` and `ROLLBACK`.
- ACID transaction properties.
- Row-level locking for common data operations.
- Foreign-key constraint support.
- Crash recovery.
- Multi-Version Concurrency Control (MVCC).

These features make InnoDB suitable for applications that create orders, update account balances, manage users, or maintain related records.

## 7. MyISAM
MyISAM is an older MySQL storage engine. It does not provide InnoDB-style transaction support or foreign-key enforcement.

Historically, it was used in some read-heavy workloads, but for most new application development InnoDB is the recommended default choice.

## 8. InnoDB vs MyISAM

| Feature | InnoDB | MyISAM |
|---|---|---|
| Transactions | Supported | Not supported |
| ACID transactions | Supported | Not supported |
| Foreign keys | Supported | Not enforced |
| Locking | Row-level locking for common operations, with other locks also used | Table-level locking |
| Crash recovery | Supports crash recovery | More limited recovery characteristics |
| MVCC | Supported | Not supported in the InnoDB sense |
| Typical new application choice | Usually preferred | Legacy or specialized use cases |

Do not choose an engine based only on a broad claim that one is always faster. Performance depends on workload, indexes, queries, concurrency, and configuration.

## 9. Check a table's storage engine

```sql
SHOW TABLE STATUS
FROM your_database_name;
```

You can also inspect table creation details:

```sql
SHOW CREATE TABLE employees;
```

The output includes the table's engine definition.

## 10. Specify a storage engine when creating a table

```sql
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100)
) ENGINE = InnoDB;
```

The `ENGINE = InnoDB` clause selects the storage engine for the table.

## 11. When should you use InnoDB?
For a typical Java/Spring Boot business application, InnoDB is usually appropriate because the application may need:
- Reliable multi-step transactions.
- Relationships enforced through foreign keys.
- Concurrent reads and writes.
- Recovery after unexpected server failure.

For example, creating an order and reducing inventory may need to succeed or fail together. Transactions help maintain consistency.

## 12. Interview questions with answers

**Q1. What is MySQL architecture?**  
It is the set of components that handle client connections, SQL processing, query execution, and data storage.

**Q2. What is a storage engine?**  
A storage engine is the component that manages how a table's data and indexes are stored and accessed.

**Q3. What is InnoDB?**  
InnoDB is MySQL's default transactional storage engine in modern installations. It supports transactions, foreign keys, and crash recovery.

**Q4. What is MyISAM?**  
MyISAM is an older non-transactional storage engine that uses table-level locking and does not enforce foreign keys.

**Q5. What is the main difference between InnoDB and MyISAM?**  
InnoDB supports transactions and foreign keys, while MyISAM does not.

**Q6. What is MVCC?**  
Multi-Version Concurrency Control allows transactions to work with appropriate versions of rows, helping readers and writers operate concurrently.

**Q7. Which engine would you generally choose for a new Spring Boot application?**  
Usually InnoDB, because business applications commonly need transactions, referential integrity, and concurrent access.

## 13. Lesson completion checklist
- [ ] I can explain the high-level query flow.
- [ ] I understand the connection and SQL processing layers.
- [ ] I can define a storage engine.
- [ ] I can compare InnoDB and MyISAM.
- [ ] I can explain why InnoDB is usually selected for transactional applications.
