# Change Data Capture (CDC)

## 1. What is CDC?

**Change Data Capture (CDC)** is a technique used to capture changes in source data and apply them to a target table.

It tracks three types of operations:
- **INSERT:** new records.
- **UPDATE:** modifications to existing records.
- **DELETE:** removal of records.

The goal is to keep target tables synchronized with the source.

## 2. Slowly Changing Dimensions (SCD)

SCD defines how changes to records are stored over time.

### SCD Type 1

Overwrites existing records when changes occur.

- INSERT: adds a new record.
- UPDATE: overwrites the existing record.
- DELETE: removes the record.
- Does not preserve historical versions.

**Use case:** when only the current state of the data matters.

### SCD Type 2

Preserves historical versions of records.

- INSERT: creates a new record.
- UPDATE: closes the previous version and creates a new one.
- DELETE: marks the current version as inactive instead of physically deleting historical data.

It uses two metadata columns:

| Column | Meaning |
|---|---|
| `__START_AT` | When the record version became active. |
| `__END_AT` | When the record version became inactive. |
 
A `NULL` value in `__END_AT` indicates the currently active version.

**Use case:** when historical changes must be tracked, such as customer address or country changes.

## 3. AUTO CDC INTO

Databricks provides **AUTO CDC INTO** to apply CDC changes declaratively.

It simplifies the implementation of CDC and replaces complex manual `MERGE INTO` logic.

### Main clauses

| Clause | Purpose |
|---|---|
| `KEYS` | Identifies records using their unique key columns. |
| `APPLY AS DELETE WHEN` | Defines the condition that identifies a delete operation. |
| `SEQUENCE BY` | Defines the order in which changes are applied, helping handle out-of-order events. |
| `COLUMNS` | Specifies which columns are included or excluded from processing. |
| `STORED AS` | Selects the SCD storage strategy: Type 1 or Type 2. |

## 4. Course project: Customers CDC flow

The course implements the following pipeline:

1. Ingest customer JSON data into `customers_bronze` (Streaming Table).
2. Clean and format the data into `customers_bronze_clean`.
3. Apply CDC using `AUTO CDC INTO`.
4. Store the result in `type1_customers_silver` using `STORED AS SCD TYPE 1`.

The resulting Silver table contains the latest state of each customer, without preserving historical versions.

## 5. Key differences

| Concept | Main purpose |
|---|---|
| CDC | Captures INSERT, UPDATE and DELETE changes. |
| SCD Type 1 | Keeps only the latest record version. |
| SCD Type 2 | Preserves historical record versions. |
| AUTO CDC INTO | Declarative Databricks mechanism for applying CDC changes. |
| MERGE INTO | SQL operation that can manually apply inserts, updates and deletes. |

## Exam takeaways

- CDC captures changes from a source system.
- SCD Type 1 overwrites previous values.
- SCD Type 2 preserves historical versions.
- `__START_AT` and `__END_AT` track record validity in SCD Type 2.
- `SEQUENCE BY` determines the order in which changes are applied.
- `KEYS` identifies records.
- `APPLY AS DELETE WHEN` defines delete conditions.
- `AUTO CDC INTO` simplifies CDC implementation in declarative pipelines.

## Official documentation

- [Change Data Capture (CDC)](https://docs.databricks.com/aws/en/dlt/cdc)
- [AUTO CDC SQL reference](https://docs.databricks.com/aws/en/dlt-ref/dlt-sql-ref-apply-changes-into)