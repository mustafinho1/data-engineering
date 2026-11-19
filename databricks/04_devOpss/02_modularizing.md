# Introduction to Modularizing PySpark Code

## 1. What is Code Modularization?

**Modularization** is the process of dividing code into smaller, independent, reusable functions or modules.

In PySpark, modularization helps organize ETL pipelines by separating operations such as:
- Loading data.
- Cleaning data.
- Transforming data.
- Saving data.

## 2. Non-Modularized Code (Before)

When all operations are written in one block, the code becomes harder to maintain, test, and reuse.

```python
# Load data
df = (spark
      .read
      .csv("health.csv",
           header=True,
           inferSchema=True))

# Create column
df = (df
      .withColumn("NewColumn",
           when(col("Column") == 0, "Normal")
           .otherwise("Unknown")))
```

### Problems
- Everything is in one block.
- Difficult to modify specific operations.
- Code duplication can occur when the same logic is needed elsewhere.
- Individual operations are harder to test.

## 3. Modularized Code (After)

Refactor operations into independent functions.

```python
def load_data(file_path):
    return (spark
            .read
            .csv(file_path,
                 header=True,
                 inferSchema=True))


def add_new_col(df, new, s_col):
    return (df
            .withColumn(new,
                 when(col(s_col) == 0, "Normal")
                 .otherwise("Unknown")))
```

### Function: `load_data()`

- Receives `file_path` as a parameter.
- Reads a CSV file.
- Returns a DataFrame.

### Function: `add_new_col()`

- Receives a DataFrame (`df`).
- Receives the new column name (`new`).
- Receives the source column name (`s_col`).
- Creates a new column and returns the transformed DataFrame.

## 4. Calling Modularized Functions

Defining a function does not execute it. Functions must be called.

```python
# Load data
df = load_data("health.csv")

# Apply transformation
df = add_new_col(df, "NewColumn", "Column")

display(df)
```

Functions can be reused with different files and DataFrames.

## 5. Benefits of Modularized Code

| Benefit | Description |
|---|---|
| Easier Maintenance | Modify specific functions without changing the entire script. |
| Reuse | Reuse functions across different parts of a project. |
| Testing | Test individual functions through unit tests. |

## 6. Example: ETL Pipeline Structure

A larger PySpark project can separate responsibilities into different functions.

```python
def load_data(path):
    ...

def clean_customers(df):
    ...

def clean_orders(df):
    ...

def clean_payments(df):
    ...

def save_data(df, table_name):
    ...
```

Each function has a specific responsibility, making the pipeline easier to maintain and test.

## 7. Exam Takeaways

- **Modularization:** divides code into smaller, independent functions or modules.
- **Reusability:** allows functions to be reused in different parts of a project.
- **Maintainability:** makes code easier to modify and maintain.
- **Unit Testing:** allows individual functions to be tested independently.
- **Function Parameters:** values passed into a function.
- **Return:** sends the result of a function back to the caller.

**Important:** Modularization does not mean creating a function for every line of code. Each function should have a clear responsibility.

## Official documentation

- [Python Functions](https://docs.python.org/3/tutorial/controlflow.html#defining-functions)
- [PySpark API Reference](https://spark.apache.org/docs/latest/api/python/)