
# Database Concepts – Quick Notes

## 1. ACID Properties

ACID ensures reliable database transactions.

- **Atomicity:** All operations succeed or none.
- **Consistency:** Database remains valid before and after a transaction.
- **Isolation:** Concurrent transactions do not interfere with each other.
- **Durability:** Committed changes are permanently saved.

## 2. CAP Theorem

In a distributed database, during a network partition, a system must choose between Consistency and Availability.

- **Consistency (C):** Every read gets the latest data.
- **Availability (A):** Every request receives a response.
- **Partition Tolerance (P):** System continues working despite network failures.

## 3. Joins

Joins combine data from multiple tables using related columns.

| Join | Description |
|---|---|
| INNER JOIN | Returns matching rows from both tables |
| LEFT JOIN | All rows from left table + matching right rows |
| RIGHT JOIN | All rows from right table + matching left rows |
| FULL JOIN | All rows from both tables |
| CROSS JOIN | Every possible combination of rows |

## 4. Aggregations and Filters

### Aggregations

Perform calculations on multiple rows.

- `COUNT()` – Counts rows
- `SUM()` – Calculates total
- `AVG()` – Calculates average
- `MIN()` – Finds minimum value
- `MAX()` – Finds maximum value

### Filters

- `WHERE` – Filters rows before aggregation.
- `HAVING` – Filters groups after aggregation.

```sql
SELECT department, COUNT(*)
FROM employees
WHERE salary > 20000
GROUP BY department
HAVING COUNT(*) > 5;
```

## 5. Normalization

Normalization organizes data to reduce duplication and avoid data anomalies.

- **1NF:** Each column contains atomic values; no repeating groups.
- **2NF:** 1NF + no partial dependency on a composite key.
- **3NF:** 2NF + no transitive dependency on a key.

## 6. Indexes

An index helps the database find rows faster without scanning the entire table.

- Improves `SELECT` query performance.
- Uses additional storage.
- Can slow down `INSERT`, `UPDATE`, and `DELETE`.

Common types: B-tree, Hash, Unique, Composite.

## 7. Transactions

A transaction is a group of database operations treated as one logical unit.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 1000
WHERE id = 1;

UPDATE accounts
SET balance = balance + 1000
WHERE id = 2;

COMMIT;
```

- `COMMIT` – Saves changes.
- `ROLLBACK` – Cancels changes.

## 8. Locking Mechanism

Locking controls simultaneous access to data by multiple transactions.

- **Shared Lock:** Allows multiple transactions to read.
- **Exclusive Lock:** Allows one transaction to modify data and blocks conflicting access.

Locks help prevent data conflicts and maintain consistency.

## 9. Database Isolation Levels

Isolation levels control how transactions see changes made by other transactions.

| Level | Description |
|---|---|
| Read Uncommitted | May read uncommitted changes |
| Read Committed | Reads only committed data |
| Repeatable Read | Repeated reads return the same row values |
| Serializable | Transactions behave as if executed one by one |

### Common Problems

- **Dirty Read:** Reading uncommitted data.
- **Non-repeatable Read:** Same row gives different values in one transaction.
- **Phantom Read:** Repeated query returns additional or missing rows.

## 10. Triggers

A trigger is a database procedure that automatically executes when a specified event occurs.

Common events:

- `INSERT`
- `UPDATE`
- `DELETE`

### Types

- **BEFORE Trigger:** Executes before the operation.
- **AFTER Trigger:** Executes after the operation.
- **INSTEAD OF Trigger:** Executes instead of the operation, commonly on views.

Use cases: auditing changes, maintaining history, and enforcing business rules.

---

## SUMMARY - NOTES

- **ACID:** Ensures reliable transactions.
- **CAP:** Addresses distributed systems.
- **Joins:** Combine tables.
- **Aggregations:** Summarize data.
- **Normalization:** Reduces data duplication.
- **Indexes:** Improve search speed.
- **Transactions:** Group database operations.
- **Locks:** Control concurrent access.
- **Isolation Levels:** Control transaction visibility.
- **Triggers:** Automate database actions.

