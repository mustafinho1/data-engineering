# JSON Processing – Databricks

## 1. STRUCT – Defined Schema

Converts JSON STRING into a typed structure using a predefined schema.

**PySpark**
```python
from pyspark.sql.functions import from_json, col

schema = """
    order_id BIGINT,
    customer STRING,
    total DOUBLE
"""

df_struct = df.select(
    from_json(col("value").cast("string"), schema).alias("data")
)

df_final = df_struct.select("data.*")
```

- Requires a predefined schema.
- Fields have specific data types.
- Best for JSON with a known structure.

## 2. FLATTEN – Flatten Nested Data

Extracts nested fields and separates ARRAY elements into independent rows.

**PySpark**
```python
from pyspark.sql.functions import explode, col

df_flat = df.select(
    "order_id",
    explode("items").alias("item")
).select(
    "order_id",
    col("item.product_id").alias("product_id"),
    col("item.quantity").alias("quantity")
)
```

- `explode()`: converts ARRAY elements into rows.
- `col()`: accesses nested STRUCT fields.
- Useful when transforming Bronze data into Silver.

## 3. VARIANT – Flexible Schema

Parses JSON without requiring a predefined STRUCT schema.

**PySpark**
```python
from pyspark.sql.functions import parse_json, variant_get, col

df_variant = df.select(
    parse_json(col("value").cast("string")).alias("data")
)

df_final = df_variant.select(
    variant_get("data", "$.order_id", "BIGINT").alias("order_id"),
    variant_get("data", "$.customer", "STRING").alias("customer")
)
```

- Flexible when JSON structures change.
- Allows extracting specific fields when needed.
- Useful for heterogeneous JSON data.

## Comparison

| Method | Schema | Main purpose |
|---|---|---|
| STRUCT | Predefined | Parse known JSON structures |
| FLATTEN | Extracted fields | Transform nested data |
| VARIANT | Flexible | Handle variable JSON structures |

**Remember:**
- STRUCT = Interpret.
- FLATTEN = Decompose.
- VARIANT = Flexibility.

**Note:** These approaches can be combined. For example, store JSON as VARIANT in Bronze and extract and flatten fields in Silver.