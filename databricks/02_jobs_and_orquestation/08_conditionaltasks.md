# Conditional and Iterative Tasks — Lakeflow Jobs

## 1. Overview

Lakeflow Jobs provides advanced task types that allow workflows to make decisions, branch into different execution paths and repeat operations dynamically.

These capabilities make workflows more flexible, automated and resilient.

The three main mechanisms are:

- **Run-if Conditional Task Dependencies**
- **If/Else Tasks**
- **For Each Tasks**

---

## 2. Run-if Conditional Task Dependencies

### Definition

Run-if conditional dependencies control whether a downstream task executes based on the outcomes of its upstream tasks.

- **Upstream task:** A task that another task depends on.
- **Downstream task:** A task that depends on another task.

### Available conditions covered

| Condition | Description |
|---|---|
| All succeeded | Runs only if all upstream tasks succeed. |
| At least one succeeded | Runs if at least one upstream task succeeds. |
| None failed | Runs if none of the upstream tasks failed. |

### Example

Three ingestion tasks execute:

- Task 1: Customers — Succeeded
- Task 2: Products — Failed
- Task 3: Orders — Succeeded

A downstream task configured with **At least one succeeded** will execute because two upstream tasks succeeded.

### Important points

- Controls task execution based on upstream task outcomes.
- Helps manage failures and conditional workflow execution.
- The Job DAG visually represents task dependencies.
- Independent tasks can execute concurrently.
- Run-if conditions are evaluated after the required upstream tasks finish.

---

## 3. If/Else Tasks

### Definition

If/Else tasks introduce Boolean conditional logic into Lakeflow Jobs workflows.

They evaluate a condition and determine which execution branch should run.

A Boolean expression returns either:

- `True`
- `False`

### Supported comparison operators

| Operator | Meaning | Example |
|---|---|---|
| `==` | Equal to | `count == 1000` |
| `!=` | Not equal to | `count != 0` |
| `>` | Greater than | `count > 1000` |
| `>=` | Greater than or equal to | `count >= 1000` |
| `<` | Less than | `count < 1000` |
| `<=` | Less than or equal to | `count <= 1000` |

### Example: Data Quality Check

A previous task calculates the number of invalid records.

Condition:

`invalid_records == 0`

- **True:** Continue with the normal data processing workflow.
- **False:** Execute an alternative branch to handle invalid records.

### Important points

- Adds Boolean logic directly to workflows.
- Supports data-driven decisions.
- Allows workflows to branch based on conditions.
- Useful for data quality checks, record counts and business rules.

---

## 4. For Each Tasks

### Definition

For Each tasks enable iterative processing by executing the same nested task for every element in an input array.

They allow repetitive operations without creating an independent task for every element.

### Main components

**1. For Each Task**

The top-level container task that manages the loop and receives the input array.

**2. Nested Task**

The task executed for each element in the input array.

### Example

Input array:

`["customers", "products", "orders", "payments"]`

The same nested task executes four times, once for each table.

### The `{{input}}` parameter

`{{input}}` represents the current element of the input array in each iteration.

| Iteration | `{{input}}` |
|---|---|
| 1 | customers |
| 2 | products |
| 3 | orders |
| 4 | payments |

This allows the nested task to receive a different parameter on each iteration.

### Parallel execution and concurrency

- Iterations can execute in parallel.
- Concurrency can be configured to control how many iterations run simultaneously.
- Parallel execution can improve processing speed when iterations are independent.

### Downstream dependencies

An important rule:

**Downstream dependencies attach to the For Each container, not to the nested task.**

This ensures that downstream tasks wait for the For Each container to complete all its iterations.

---

## 5. Comparison of the three mechanisms

| Feature | Run-if | If/Else | For Each |
|---|---|---|---|
| Main purpose | Control task execution | Make conditional decisions | Repeat operations |
| Based on | Upstream task outcomes | Boolean conditions | Input arrays |
| Main concept | Task dependencies | True / False | `{{input}}` |
| Typical use | Failure handling | Data quality checks | Processing multiple tables |

---

## 6. Why are these features useful?

Without workflow orchestration tools, developers often need to implement many control structures manually in Python:

- `if / else`
- `for` loops
- `try / except`
- Error handling
- Task dependencies
- Parallel execution

Lakeflow Jobs provides visual workflow components to manage much of this orchestration.

### Separation of responsibilities

**Python / PySpark / SQL**
- Data ingestion
- Data cleaning
- Data transformation
- Data validation
- Data analysis

**Lakeflow Jobs**
- Task orchestration
- Execution dependencies
- Conditional execution
- Iterative processing
- Workflow management

### Key takeaway

Lakeflow Jobs complements Python and PySpark by separating data processing logic from workflow orchestration.

The three mechanisms serve different purposes:

- **Run-if:** Determines whether a task should execute based on upstream task outcomes.
- **If/Else:** Chooses an execution branch based on a Boolean condition.
- **For Each:** Repeats a nested task for every element in an input array.