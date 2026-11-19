# Apache Spark Declarative Pipelines — Dataset Types Overview

## 1. Course Project Overview

Throughout the course, we build a hands-on project using Apache Spark Declarative Pipelines.

The project starts with JSON files stored in cloud storage. Lakeflow also supports other file formats.

The pipeline contains three flows. The Customers Flow includes:

1. **Ingestion:** Load customer JSON files into `customers_bronze`.
2. **Cleaning:** Refine the data into `customers_bronze_clean`.
3. **CDC:** Track data changes and updates in `type1_customers_silver`.

## 2. Dataset Types

Spark Declarative Pipelines supports three main dataset types:

| Dataset type | Purpose |
|---|---|
| Streaming Table (ST) | Incremental processing of new data |
| Materialized View (MV) | Maintain results reflecting the current state of upstream data |
| View | Virtual table based on a SQL query, without storing physical data |

---

## 3. Streaming Tables

Streaming Tables are designed for streaming and incremental data processing.

They process new data as it arrives instead of reprocessing the entire dataset every time the pipeline runs.

### Key characteristics

- Support batch or streaming incremental processing.
- Support exactly-once processing of files.
- New data from source tables is appended when the streaming table is refreshed.
- Use `CREATE OR REFRESH STREAMING TABLE`.
- Use `FROM STREAM` to read incrementally.
- Can integrate with Auto Loader through `read_files()`.
- Auto Loader tracks new files and supports reliable incremental ingestion.
- File names are guaranteed to be read only once within the incremental ingestion process.

### 3.1. Bronze example — Ingest JSON files

```sql
CREATE OR REFRESH STREAMING TABLE 1_bronze_db.orders_bronze AS
SELECT
    *,
    current_timestamp() AS processing_time,
    _metadata.file_name AS source_file
FROM STREAM read_files(
    "{{ source_path }}/orders",
    format => 'JSON'
);
```

This creates a Bronze streaming table from JSON files.

Additional columns:
- `processing_time`: timestamp when the data is processed.
- `source_file`: name of the source file.

### 3.2. Silver example — Transform streaming data

```sql
CREATE OR REFRESH STREAMING TABLE 2_silver_db.orders_silver AS
SELECT
    order_id,
    timestamp(order_timestamp) AS order_timestamp,
    customer_id,
    notifications
FROM STREAM 1_bronze_db.orders_bronze;
```

This creates a Silver streaming table using the Bronze streaming table as its source.

**Important:** Use `FROM STREAM` when reading incrementally from another streaming table.

---

## 4. Materialized Views

Materialized Views process records as needed to provide accurate results based on the current state of upstream datasets.

They automatically maintain their results as upstream data changes.

### Key characteristics

- Automatically created and updated by the pipeline.
- Use `CREATE OR REFRESH MATERIALIZED VIEW`.
- Can be used anywhere in the pipeline, not only in the Gold layer.
- Support transformations, aggregations and pre-computation of expensive queries.
- Can use incremental refresh when applicable.
- A cost-based optimizer determines whether to incrementally refresh or fully recompute the results.
- Incremental refresh is supported on Serverless compute.

### 4.1. Gold example — Daily order aggregation

```sql
CREATE OR REFRESH MATERIALIZED VIEW 3_gold_db.gold_orders_by_date AS
SELECT
    date(order_timestamp) AS order_date,
    count(*) AS total_daily_orders
FROM 2_silver_db.orders_silver
GROUP BY date(order_timestamp);
```

This creates an aggregated dataset containing the total number of orders per day.

**Important difference from Streaming Tables:**

- Streaming Tables use incremental streaming reads with `FROM STREAM`.
- Materialized Views calculate results based on the current state of their upstream datasets. They do not use `FROM STREAM` in this example.

---

## 5. Views and Temporary Views

Views are virtual tables. They do not store physical data; they represent the result of a SQL query.

There are two types:

### 5.1. Temporary View

- Exists only during the pipeline run.
- Is not registered in Unity Catalog.
- Used for intermediate queries that are not intended to be user-facing.
- Created using `CREATE TEMPORARY VIEW`.

Example:

```sql
CREATE TEMPORARY VIEW orders_active AS
SELECT *
FROM 2_silver_db.orders_silver
WHERE notifications = 'Y';
```

### 5.2. Standard View

- Registered in Unity Catalog.
- Persists beyond the pipeline run.
- Does not store physical data.
- Created using `CREATE VIEW`.

Example:

```sql
CREATE VIEW 3_gold_db.orders_active_view AS
SELECT *
FROM 2_silver_db.orders_silver
WHERE notifications = 'Y';
```

### View limitations

- The pipeline must be a Unity Catalog pipeline.
- Views cannot contain streaming queries.
- Views cannot be used as a streaming source for a pipeline.

### Temporary View vs Standard View

| Feature | Temporary View | Standard View |
|---|---|---|
| Lifetime | Pipeline run only | Persists beyond the run |
| Unity Catalog | Not registered | Registered |
| Physical data | No | No |
| Creation syntax | `CREATE TEMPORARY VIEW` | `CREATE VIEW` |

---

## 6. Migration from DLT to Spark Declarative Pipelines

Databricks has evolved the syntax from Delta Live Tables (DLT) to Spark Declarative Pipelines (SDP).

Old syntax remains supported for backward compatibility, but new pipelines should use the updated syntax.

| Deprecated DLT syntax | Modern SDP syntax |
|---|---|
| `CREATE OR REFRESH STREAMING LIVE TABLE` | `CREATE OR REFRESH STREAMING TABLE` |
| `CREATE OR REFRESH LIVE TABLE` | `CREATE OR REFRESH MATERIALIZED VIEW` |
| `CREATE LIVE VIEW` | `CREATE VIEW` |
| `CREATE TEMPORARY LIVE VIEW` | `CREATE TEMPORARY VIEW` |

---

## 7. Declarative Pipeline Graph

One of the main advantages of Declarative Pipelines is automatic dependency resolution.

Databricks parses the dependencies between datasets and builds a Declarative Pipeline Graph.

This means:

- You do not need to manually define the execution order of transformations.
- Databricks identifies dependencies between datasets.
- The pipeline graph ensures data flows correctly from one stage to another.

For example:

`orders_bronze` → `orders_silver` → `gold_orders_by_date`

The pipeline automatically understands that the Silver dataset depends on Bronze, and Gold depends on Silver.

---

## 8. Exam Focus

| Concept | What to remember |
|---|---|
| Streaming Table | Incremental processing of new data |
| `FROM STREAM` | Enables incremental streaming reads |
| Auto Loader | Tracks new files for reliable ingestion |
| Materialized View | Maintains query results based on current upstream data |
| Incremental refresh | Used when applicable; optimizer decides whether to refresh incrementally or recompute |
| Temporary View | Exists only during the pipeline run |
| Standard View | Registered in Unity Catalog and persists beyond the run |
| Declarative Pipeline Graph | Automatically resolves dataset dependencies |
| Modern SDP syntax | Uses `STREAMING TABLE`, `MATERIALIZED VIEW` and `VIEW` |

## Key Takeaways

1. **Streaming Tables:** Best suited to incremental ingestion and processing.
2. **Materialized Views:** Used for transformations and aggregations that need to reflect the current state of upstream data.
3. **Views:** Virtual tables that do not store physical data.
4. **Temporary Views:** Exist only during a pipeline run.
5. **Standard Views:** Persist in Unity Catalog.
6. **Declarative Pipeline Graph:** Automatically manages dependencies and execution order.