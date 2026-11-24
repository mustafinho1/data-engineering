# Executing Integration Tests with SDP and Jobs

## 1. Overview

Integration Tests validate that different components of a data pipeline work correctly together.

In Databricks, they can be implemented using:

- **Spark Declarative Pipelines (SDP):** Using Expectations to validate pipeline data.
- **Lakeflow Jobs:** Using multiple Tasks to execute and validate different pipeline stages.

## 2. Integration Test Methods

### Method 1: Spark Declarative Pipelines (SDP) — Expectations

Use **SDP Expectations** to validate data quality during pipeline execution.

Expectations can check conditions such as:
- Required values are not NULL.
- Values belong to an allowed set.
- Numeric values fall within a specific range.
- Records meet predefined business rules.

### Method 2: Lakeflow Jobs — Tasks

Implement integration tests through a Databricks Job containing multiple Tasks.

A typical workflow:

1. **Unit Tests:** Test individual functions in isolation.
2. **Pipeline Task:** Execute the Spark Declarative Pipeline to create the required tables, without using Expectations.
3. **Validation Tasks:** Run integration tests against the generated tables.
4. **Continue Execution:** Proceed with subsequent tasks if validations pass.

Unit Tests and Integration Tests serve different purposes:
- Unit Tests validate individual code components.
- Integration Tests validate that multiple components work correctly together.

## 3. What Can Integration Tests Validate?

Examples of integration test checks:

- **Row Count:** Validate the expected number of rows.
- **Table Creation:** Verify that required tables were created successfully.
- **Distinct Values:** Check that columns contain the expected distinct values.
- **Value Ranges:** Ensure values fall within a specific range.
- **Duplicates:** Verify that columns or records contain no unexpected duplicates.

## 4. SDP Expectations vs. Lakeflow Jobs Tasks

| SDP Expectations | Lakeflow Jobs Tasks |
|---|---|
| Validate data conditions within a pipeline. | Organize and execute multiple workflow steps. |
| Define rules that data must satisfy. | Run validation code as separate tasks. |
| Integrated into SDP pipelines. | Can orchestrate SDP pipelines and other code. |

**Important:** These approaches are not mutually exclusive. A Lakeflow Job can execute an SDP pipeline that contains Expectations and then run additional validation Tasks.

## 5. Key Exam Takeaways

- Integration Tests validate interactions between pipeline components.
- Unit Tests focus on individual functions or components.
- SDP Expectations validate data conditions during pipeline execution.
- Lakeflow Jobs use multiple Tasks to orchestrate pipeline execution and validation.
- Integration tests can check row counts, table creation, distinct values, ranges and duplicates.
- A pipeline completing successfully does not automatically mean its output data is correct.
- SDP Expectations and Lakeflow Jobs can be combined in the same workflow.