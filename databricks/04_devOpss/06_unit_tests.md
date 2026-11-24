# Introduction to Unit Tests for PySpark

## 1. What are Unit Tests?

A **Unit Test** is a test that checks whether a small, individual piece of code (usually a function) works correctly.

In PySpark, Unit Tests are used to verify that transformations produce the expected results.

### Benefits of Unit Tests

- **Fast:** Test individual functions using small datasets.
- **Early Bug Detection:** Catch errors before deploying code.
- **Easier Refactoring:** Modify code with greater confidence.
- **Easier Debugging:** Identify exactly which function is failing.

### Types of Tests

| Test Type | Purpose | Example |
|---|---|---|
| **Unit Test** | Test an individual function or component. | Testing a PySpark transformation function. |
| **Integration Test** | Test interactions between components. | Testing interactions between notebooks, pipelines and Jobs. |
| **System Test** | Test the complete application or workflow. | Running an end-to-end data pipeline. |

**Remember:** Unit Tests are generally the fastest, followed by Integration Tests and System Tests.

## 2. PySpark Testing Utilities

PySpark provides helper functions to simplify DataFrame testing.

They are available in `pyspark.testing.utils`.

```python
from pyspark.testing.utils import (
    assertDataFrameEqual,
    assertSchemaEqual
)
```

### A. assertDataFrameEqual

Compares two DataFrames to check whether their data matches.

```python
assertDataFrameEqual(actual_df, expected_df)
```

- `actual_df`: The DataFrame produced by your function.
- `expected_df`: The DataFrame containing the expected results.

If the DataFrames do not match according to the comparison settings, an assertion error is raised.

### B. assertSchemaEqual

Compares the schemas of two DataFrames.

```python
assertSchemaEqual(actual_df.schema, expected_df.schema)
```

It checks whether their structures match, including column names and data types.

**Important distinction:**

- `assertDataFrameEqual` → Compares DataFrame data.
- `assertSchemaEqual` → Compares DataFrame schemas.

## 3. PySpark Function Example

Consider the following function:

```python
from pyspark.sql.functions import col, when

def add_new_col(df, new, s_col):
    return (
        df.withColumn(
            new,
            when(col(s_col) == 0, "Normal")
            .otherwise("Unknown")
        )
    )
```

### Function Parameters

- `df`: The input DataFrame.
- `new`: The name of the new column.
- `s_col`: The name of the column to evaluate.

**Parameters** are variables defined inside `def()`. When the function is called, they receive the corresponding **arguments** (actual values).

Example:

```python
actual_df = add_new_col(df, "new_value", "value")
```

In this call:

- `df` receives the input DataFrame.
- `new` receives `"new_value"`.
- `s_col` receives `"value"`.

### Expected Transformation

| Original Value | New Value |
|---:|---|
| 0 | Normal |
| 1 | Unknown |
| -1 | Unknown |
| null | Unknown |

The function creates a new column called `new_value`.

- If `value == 0`, the result is `"Normal"`.
- Otherwise, the result is `"Unknown"`.

A null value also produces `"Unknown"` because the condition does not evaluate to true.

## 4. Creating a Unit Test

The goal is to compare the actual output of a function with a predefined expected result.

### Step 1. Create Sample Data

```python
data = [(0,), (1,), (-1,), (None,)]
columns = ["value"]

df = spark.createDataFrame(data, columns)
```

Create a small DataFrame containing different test cases.

### Step 2. Execute the Function

```python
actual_df = add_new_col(df, "new_value", "value")
```

Execute the function and store its output in `actual_df`.

### Step 3. Create the Expected DataFrame

```python
expected_data = [
    (0, "Normal"),
    (1, "Unknown"),
    (-1, "Unknown"),
    (None, "Unknown")
]

expected_df = spark.createDataFrame(
    expected_data,
    ["value", "new_value"]
)
```

Define the results that the function should produce.

### Step 4. Compare the Results

```python
assertDataFrameEqual(actual_df, expected_df)
```

If both DataFrames match according to the comparison settings, the test passes.

Otherwise, an assertion error is raised.

### Complete Unit Test

```python
def test_add_new_col():
    data = [(0,), (1,), (-1,), (None,)]
    columns = ["value"]

    df = spark.createDataFrame(data, columns)

    actual_df = add_new_col(df, "new_value", "value")

    expected_data = [
        (0, "Normal"),
        (1, "Unknown"),
        (-1, "Unknown"),
        (None, "Unknown")
    ]

    expected_df = spark.createDataFrame(
        expected_data,
        ["value", "new_value"]
    )

    assertDataFrameEqual(actual_df, expected_df)
```

**Testing workflow:**

1. Create a sample DataFrame.
2. Execute the function being tested.
3. Store the actual result.
4. Create the expected DataFrame.
5. Compare both DataFrames.

## 5. Pytest Framework

**Pytest** is a popular Python testing framework used to write, discover and execute automated tests.

### Main Features

**1. Simple Syntax**

Define test functions using the `test_` prefix.

```python
def test_add_new_col():
    ...
```

**2. Assertions**

Use `assert` statements to verify expected conditions.

```python
assert result == expected
```

**3. Automatic Discovery**

Pytest automatically discovers test files and functions following its naming conventions.

- Test files: `test_*.py` or `*_test.py`.
- Test functions: `test_*`.

**4. Rich Ecosystem**

Pytest supports plugins for:

- Code coverage.
- Parallel testing.
- Test reporting.

### Running Tests

Execute pytest from the terminal:

```bash
pytest
```

Pytest discovers and runs the available tests.

**Note:** The test must have access to an initialized SparkSession and the required function imports.

## 6. Exam Takeaways

| Concept | Purpose |
|---|---|
| Unit Test | Tests an individual function or component. |
| Integration Test | Tests interactions between components. |
| System Test | Tests the complete application or pipeline. |
| `assertDataFrameEqual` | Compares DataFrame contents. |
| `assertSchemaEqual` | Compares DataFrame schemas. |
| `pytest` | Framework for discovering and running tests. |
| `test_` | Prefix used to identify test functions. |
| `assert` | Checks whether a condition is true. |

### Key Points

- Unit Tests help detect bugs before deployment.
- PySpark provides testing utilities specifically for DataFrames.
- Actual results must be compared with expected results.
- Pytest automates test discovery and execution.
- Passing Unit Tests does not guarantee that the entire pipeline works correctly.

**Important:** Unit Tests, Integration Tests and System Tests complement each other. They verify different levels of a data engineering project.