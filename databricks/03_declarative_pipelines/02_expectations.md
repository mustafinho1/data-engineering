# Ensure Data Quality with Expectations

## 1. What Are Expectations?

**Expectations** are data quality rules used in Apache Spark Declarative Pipelines to validate records during ETL processes.

They evaluate data row by row to ensure that records meet predefined conditions.

### General SQL Syntax

```sql
CONSTRAINT constraint_name
EXPECT (column_condition)
[ON VIOLATION action]
```

- `CONSTRAINT`: Defines a data quality rule.
- `constraint_name`: Name assigned to the rule.
- `EXPECT`: Specifies the validation condition.
- `ON VIOLATION`: Defines what happens when a record violates the condition.

If no violation action is specified, the default behavior is `WARN`.

---

## 2. The Three Violation Actions

There are three available actions: WARN, DROP, and FAIL.

### WARN — Log Violations, Keep Rows

- Default behavior when no action is specified.
- Invalid records are still written to the target table.
- Pipeline updates continue.
- Logs and metrics include valid and invalid record counts.

Example:

```sql
CONSTRAINT valid_notification
EXPECT (notifications IN ('Y','N'))
```

If `notifications = 'X'`, the record is retained, but the violation is recorded.

### DROP — Discard Invalid Rows

- Invalid records are excluded from the target table.
- Pipeline updates continue.
- Only records satisfying the expectation are written.

Example:

```sql
CONSTRAINT valid_id
EXPECT (customer_id IS NOT NULL)
ON VIOLATION DROP ROW
```

If `customer_id IS NULL`, the record is discarded.

### FAIL — Fail the Pipeline Update

- The pipeline update fails when a record violates the expectation.
- Used for critical data quality requirements.
- Prevents the update from succeeding when the constraint is violated.

Example:

```sql
CONSTRAINT valid_date
EXPECT (order_timestamp > "2021-01-01")
ON VIOLATION FAIL UPDATE
```

If the date is not greater than January 1, 2021, the pipeline update fails.

### Actions Comparison

| Action | Invalid Rows | Pipeline Update |
|---|---|---|
| WARN | Retained | Continues |
| DROP | Discarded | Continues |
| FAIL | Update fails | Fails |

**Remember:**
- WARN = Keep the row.
- DROP = Discard the row.
- FAIL = Stop the update.

---

## 3. Applying Expectations to a Streaming Table

Multiple expectations can be applied to the same Streaming Table.

Example:

```sql
CREATE OR REFRESH STREAMING TABLE
2_silver_db.orders_silver
(
    CONSTRAINT valid_notifications
    EXPECT (notifications IN ('Y','N')),

    CONSTRAINT valid_date
    EXPECT (order_timestamp > "2021-01-01")
    ON VIOLATION FAIL UPDATE,

    CONSTRAINT valid_id
    EXPECT (customer_id IS NOT NULL)
    ON VIOLATION DROP ROW
)
AS

SELECT
    order_id,
    timestamp(order_timestamp) AS order_timestamp,
    customer_id,
    notifications

FROM STREAM 1_bronze_db.orders_bronze;
```

This table applies three data quality rules:

1. `valid_notifications`: WARN — records with invalid notification values are retained.
2. `valid_date`: FAIL — an invalid date causes the pipeline update to fail.
3. `valid_id`: DROP — records without a customer ID are discarded.

---

## 4. How Expectations Evaluate Records

Consider the following incoming records:

| order_id | customer_id | order_timestamp | notifications |
|---|---|---|---|
| 1001 | 25 | 2025-05-10 | Y |
| 1002 | NULL | 2025-05-10 | N |
| 1003 | 31 | 2025-05-10 | X |
| 1004 | 42 | 2020-05-10 | Y |

The expectations evaluate each record:

| Order | valid_notifications | valid_date | valid_id |
|---|---|---|---|
| 1001 | Pass | Pass | Pass |
| 1002 | Pass | Pass | Fail (DROP) |
| 1003 | Fail (WARN) | Pass | Pass |
| 1004 | Pass | Fail (FAIL) | Pass |

Results:

- Order 1001: Passes all expectations.
- Order 1002: Discarded because `customer_id` is NULL.
- Order 1003: Retained, but a WARN violation is recorded.
- Order 1004: Causes the pipeline update to fail.

**Important:** A FAIL violation causes the update to fail. Do not assume that otherwise valid records from that failed update are successfully published.

---

## 5. Expectations and Materialized Views

Important course note:

As of Q2 2025, **Materialized Views that use expectations are always fully refreshed during pipeline runs.**

This means that expectations affect the refresh strategy.

| Materialized View | Refresh behavior |
|---|---|
| Without expectations | Incremental refresh when applicable, or full recomputation |
| With expectations | Always fully refreshed, according to the course material |

---

## 6. Expectations vs. Other Error-Handling Mechanisms

These mechanisms solve different problems.

| Mechanism | Purpose |
|---|---|
| Expectations | Validate data quality rules. |
| Rescued Data Column | Preserve data that does not fit the expected schema. |
| Malformed Record Handling | Handle records that cannot be parsed correctly. |
| Exceptions | Handle execution, code, permission, or infrastructure errors. |

They are complementary, not interchangeable.

### Typical Pipeline Architecture

```text
BRONZE — INGESTION
    Auto Loader
    Rescued Data
    Malformed Records
          |
          v
SILVER — DATA QUALITY
    Expectations
    WARN / DROP / FAIL
          |
          v
GOLD — ANALYTICS
    Aggregations
    Business Metrics
    Reporting
```

---

## 7. Exam Vocabulary

| English | Meaning |
|---|---|
| Expectation | Data quality rule |
| Constraint | Restriction / validation rule |
| Violation | Rule violation |
| Invalid Record | Invalid data record |
| WARN | Log violation and retain row |
| DROP ROW | Discard invalid row |
| FAIL UPDATE | Fail pipeline update |
| Data Integrity | Data integrity |
| Full Refresh | Full recomputation / refresh |
| Rescued Data | Data that does not fit the expected schema |
| Malformed Record | Record that cannot be parsed correctly |

---

## 8. Key Exam Takeaways

1. Expectations validate data row by row.
2. `WARN` is the default action when no action is specified.
3. `WARN` keeps invalid records and logs violations.
4. `DROP ROW` discards invalid records but allows the update to continue.
5. `FAIL UPDATE` causes the pipeline update to fail.
6. Multiple expectations can be applied to one Streaming Table.
7. Materialized Views using expectations are always fully refreshed according to the course note (Q2 2025).
8. Expectations are different from schema enforcement and malformed record handling.