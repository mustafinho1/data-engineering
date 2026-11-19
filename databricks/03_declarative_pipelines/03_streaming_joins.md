# Lecture – Streaming Joins and Deploying Pipelines to Production

## 1. Overview

This lecture covers two main topics:

- **Streaming Joins:** Different ways to join streaming data in Apache Spark Declarative Pipelines.
- **Production Deployment:** How to schedule, monitor, and manage pipelines in production.

### Learning Objectives

- Deploy a Declarative Pipeline in production by configuring execution mode, schedules, and email notifications.
- Analyze Event Logs and pipeline metrics to monitor pipeline execution and performance.

---

## 2. Streaming Joins

When joining data in Declarative Pipelines, it is important to understand how each join type processes incoming data.

There are three main patterns:

1. Stream-Snapshot Join
2. Streaming Tables joined through a Materialized View
3. Stream-Stream Join

### 2.1 Stream-Snapshot Join

A **Stream-Snapshot Join** combines:

- A Streaming Table.
- A Static Table.

**How it works:**

1. New data arrives in the Streaming Table.
2. Only the new incoming rows are processed.
3. These rows are joined with the entire static lookup table.
4. The result is written to another Streaming Table.

**Example:**

Joining incoming orders with a static customers table to retrieve customer information.

**Key point:** Only new rows from the streaming source are processed. The static table is used as a lookup reference.

### 2.2 Joining Streaming Tables with a Materialized View

A **Materialized View (MV)** can join two Streaming Tables.

**How it works:**

1. Two Streaming Tables receive new data.
2. The Materialized View detects changes in the source tables.
3. It maintains the result of the JOIN query.
4. The result reflects the current state of the source data.

**Key point:** The output is a Materialized View, not a Streaming Table.

The MV may use incremental refresh when possible or a full refresh when necessary.

### 2.3 Stream-Stream Join

A **Stream-Stream Join** incrementally joins two live streams.

**How it works:**

1. New data arrives in both Streaming Tables.
2. Spark joins incoming records from the two streams.
3. Previously processed data is not repeatedly processed as new input.

**Use cases:**

- Joining clickstream events with advertising impressions.
- Detecting relationships between events occurring close together in time.

Stream-Stream Joins can require advanced streaming concepts:

- **Windowing:** Groups events into time-based windows.
- **Watermarking:** Defines how long late-arriving data is expected and helps manage old state.

These advanced concepts are outside the scope of this course.

---

## 3. Comparing Streaming Join Types

| Join Type | Sources | Output Type | Data Processed |
|---|---|---|---|
| Stream-Snapshot | Streaming + Static | Streaming Table | New streaming rows |
| MV Join | Streaming + Streaming | Materialized View | Maintains result over current source data |
| Stream-Stream | Streaming + Streaming | Streaming Table | New rows from both streams, with state management |

### Important Exam Distinctions

- **Stream-Snapshot:** Streaming source + static lookup table.
- **MV Join:** Two streaming sources + Materialized View.
- **Stream-Stream:** Two live streams joined incrementally.

---

## 4. Deploying Pipelines to Production

A production pipeline should be:

- Automated.
- Scheduled.
- Monitored.
- Reliable.

The main operational tasks are:

1. Schedule the pipeline.
2. Configure email notifications.
3. Monitor the pipeline through the Event Log.

---

## 5. Pipeline Execution Modes

Declarative Pipelines support two important execution modes.

### 5.1 Triggered Mode

**Ideal for batch workloads.**

How it works:

1. The pipeline starts manually or according to a recurring schedule.
2. It processes the data available when the update starts.
3. Selected tables are refreshed.
4. The pipeline stops after completing the update.

**Examples:**

- Every 15 minutes.
- Every hour.
- Daily.

**Key characteristics:**

- Executes and stops.
- Suitable for periodic data processing.
- Cost-efficient for workloads that do not require continuous execution.

### 5.2 Continuous Mode

The pipeline remains active and processes new data continuously.

**Key characteristics:**

- Runs continuously.
- Processes incoming data as it arrives.
- Suitable for low-latency streaming workloads.
- Requires resources to remain active.

### Triggered vs Continuous

| Feature | Triggered Mode | Continuous Mode |
|---|---|---|
| Execution | Starts and stops | Remains active |
| Processing | Periodic updates | Continuous processing |
| Scheduling | Manual or recurring | Continuous execution |
| Typical workload | Batch | Streaming |

---

## 6. Email Notifications

Email notifications help monitor pipeline activity without constantly checking Databricks.

Three notification events are available:

| Event | Description |
|---|---|
| Pipeline Starts | Sends an alert when execution begins. |
| Pipeline Succeeds | Sends an alert when execution completes successfully. |
| Pipeline Fails | Sends an alert when execution fails. |

You can select any combination of these events.

**Example:** Configure notifications only for Pipeline Fails to receive alerts when something goes wrong.

---

## 7. Monitoring with the Pipeline Event Log

The **Pipeline Event Log** records important information about pipeline execution.

It helps diagnose problems, monitor data quality, and understand pipeline performance.

### 7.1 Information Available in the Event Log

| Category | Description |
|---|---|
| Audit Logs | Tracks who performed actions and when. |
| Data Quality Checks | Records expectation results, violations, and pass/fail information. |
| Pipeline Progress | Shows execution status, processed rows, completed stages, and progress. |
| Data Lineage | Shows how data flows through the pipeline, from ingestion to transformations. |

### Why is it important?

The Event Log helps with:

- Troubleshooting pipeline failures.
- Monitoring data quality.
- Tracking pipeline execution.
- Understanding data lineage.
- Analyzing pipeline performance.

---

## 8. Querying the Pipeline Event Log

The Event Log can be published as a Unity Catalog table.

### 8.1 Publishing to Unity Catalog

The recommended approach in the lecture is to publish the Event Log using the pipeline's advanced settings.

You specify:

- Catalog.
- Schema.
- Event Log table name.

### 8.2 Default Behavior

By default, the Event Log is stored as a hidden Unity Catalog table in the pipeline's default catalog and schema.

### 8.3 Querying the Event Log

Once published, it can be queried like any other Unity Catalog table.

```sql
SELECT *
FROM <catalog>.<schema>.<event_log_table_name>;
```

This allows you to:

- Build custom reports.
- Create dashboards.
- Analyze pipeline execution.
- Investigate failures and performance issues.

---

## 9. Key Exam Takeaways

| Concept | Remember |
|---|---|
| Stream-Snapshot Join | Streaming + Static → Streaming Table |
| MV Join | Streaming + Streaming → Materialized View |
| Stream-Stream Join | Two live streams joined incrementally |
| Windowing | Groups events into time-based windows |
| Watermarking | Manages late-arriving data and streaming state |
| Triggered Mode | Runs, updates, and stops |
| Continuous Mode | Remains active |
| Pipeline Starts | Notification when execution begins |
| Pipeline Succeeds | Notification after successful completion |
| Pipeline Fails | Notification after failure |
| Event Log | Records pipeline execution and operational information |
| Unity Catalog | Allows the Event Log to be published and queried as a table |

## 10. Technical Vocabulary

| Term | Meaning |
|---|---|
| Stream-Snapshot Join | Join between streaming and static data |
| Stream-Stream Join | Join between two live streams |
| Static Table | Table used as a reference or lookup |
| Materialized View | Persisted result of a query |
| Incoming Data | Newly arriving data |
| Windowing | Time-based grouping of events |
| Watermarking | Management of late-arriving events |
| Triggered Mode | Execution initiated periodically or manually |
| Continuous Mode | Continuous pipeline execution |
| Event Log | Record of pipeline events |
| Audit Logs | History of actions and users |
| Data Lineage | Data movement and transformation history |
| Pipeline Progress | Execution status and metrics |
| Troubleshooting | Identifying and resolving problems |