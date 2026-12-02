# JSON Ingestion – Databricks (Bronze → Silver)

## 1. Read JSON

**SQL**
```sql
SELECT *
FROM read_files(
    '/Volumes/catalog/schema/volume/file.json',
    format => 'json',
    multiLine => true
);
```

**PySpark**
```python
df = spark.read.option("multiLine", True).json(path)
display(df)
df.printSchema()
```

## 2. Inspect Schema

**SQL**
```sql
DESCRIBE TABLE catalog.schema.table;
```

```sql
SELECT schema_of_json('{"id": 1, "name": "Ahmed"}');
```

**PySpark**
```python
df.printSchema()
```

- `STRUCT`: object with fields.
- `ARRAY`: collection of elements.
- `ARRAY<STRUCT>`: collection of objects.

## 3. Check Data Quality

**SQL**
```sql
SELECT COUNT(*) FROM table;

SELECT id, COUNT(*)
FROM table
GROUP BY id
HAVING COUNT(*) > 1;
```

**PySpark**
```python
df.count()
df.dropDuplicates(["id"])
df.filter(col("id").isNull())
```

## 4. Create Bronze Table

**SQL (CTAS)**
```sql
CREATE TABLE catalog.bronze.table
AS
SELECT *
FROM read_files(
    '/Volumes/catalog/schema/volume/file.json',
    format => 'json',
    multiLine => true
);
```

**PySpark**
```python
df.write.format("delta").mode("overwrite").saveAsTable("catalog.bronze.table")
```

## 5. Flatten Nested Data

**SQL**
```sql
SELECT
    order_id,
    item.product_id AS product_id,
    item.quantity
FROM catalog.bronze.orders
LATERAL VIEW EXPLODE(items) exploded AS item;
```

**PySpark**
```python
from pyspark.sql.functions import col, explode

df_silver = df.select(
    "order_id",
    explode("items").alias("item")
).select(
    "order_id",
    col("item.product_id").alias("product_id"),
    col("item.quantity").alias("quantity")
)
```

## 6. Create Silver Table

**SQL**
```sql
CREATE TABLE catalog.silver.order_items
AS
SELECT *
FROM ...;
```

**PySpark**
```python
df_silver.write.format("delta").mode("overwrite").saveAsTable("catalog.silver.order_items")
```

## Important JSON Functions

| Function | Purpose |
|---|---|
| `read_files()` | Read JSON files |
| `schema_of_json()` | Infer JSON schema |
| `from_json()` | JSON STRING → STRUCT |
| `parse_json()` | JSON → VARIANT |
| `variant_get()` | Extract VARIANT fields |
| `explode()` | ARRAY → rows |
| `unbase64()` | Decode Base64 |

**Flow:** JSON → Read → Inspect → Validate → Bronze → Transform → Silver.