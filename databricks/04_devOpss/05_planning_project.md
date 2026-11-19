# Planning the Project

## 1. Project Requirements

Before starting a data engineering project, define its requirements and expected deliverables.

**Course Project: Visualize Health Data**

The goal is to build a data pipeline that processes health data and makes it available for visualization.

### Main Tasks

1. Ingest daily incremental CSV files into a Bronze table.
2. Clean and transform data into a Silver table.
3. Create Gold tables containing business-ready data for consumers.

### Databricks Assets

A Databricks project can involve several assets:

- Workspaces
- Notebooks
- Catalogs and schemas
- Tables
- Jobs and Workflows
- Spark Declarative Pipelines
- Dashboards and visualizations

## 2. Data Environments

A project should separate its environments to avoid affecting production data during development and testing.

| Environment | Purpose | Data |
|---|---|---|
| **Dev** | Development and rapid testing. | Small static subset of production data; anonymized or synthetic data. |
| **Stage** | Validate changes before production. | Mirrors production structure and volume; typically static and may be anonymized. |
| **Prod** | Run the live production system. | Real, continuously updated data with strict security and privacy controls. |

### Dev Environment

- Supports rapid development and testing.
- Uses small datasets to reduce costs and execution time.
- Can use anonymized or synthetic data.

### Stage Environment

- Simulates production conditions.
- Tests changes with realistic data structures and volumes.
- Validates the pipeline before deployment.

### Prod Environment

- Contains live operational data.
- Requires strict security, privacy and compliance.
- Runs production data pipelines.

## 3. Environment Isolation in Databricks

Databricks supports different approaches to separating environments.

### A. Workspace Isolation

Use separate Databricks Workspaces for each environment:

- Dev Workspace
- Stage Workspace
- Prod Workspace

This provides separation between development, testing and production resources.

### B. Catalog Isolation

Use separate Unity Catalog catalogs for each environment:

- `dev_catalog`
- `stage_catalog`
- `prod_catalog`

Each catalog can contain its own schemas and tables.

Example structure:

```text
dev_catalog
    └── health
        ├── bronze
        ├── silver
        └── gold

stage_catalog
    └── health
        ├── bronze
        ├── silver
        └── gold

prod_catalog
    └── health
        ├── bronze
        ├── silver
        └── gold
```

Changes in the development catalog do not directly modify production tables.

## 4. Workspace and Storage Isolation

Environments can be isolated at two levels:

- **Workspace Isolation:** Separates development, staging and production workspaces.
- **Storage Isolation:** Separates the underlying data storage locations used by each environment.

This reduces the risk of development or testing operations affecting production data.

## 5. Unity Catalog Isolation

Unity Catalog provides governance and access control across data environments.

### Storage Isolation

Each environment can use separate storage locations at the catalog level.

### Access Control

Unity Catalog controls which users and groups can access specific data and metadata.

Example:

- Developers can access development data.
- Testers can access staging data.
- Only authorized users and processes can access production data.

**Important:** Catalog separation alone does not guarantee complete isolation. Storage permissions, workspace access and Unity Catalog privileges must also be configured correctly.

### Least Privilege

Users should only receive the permissions necessary to perform their responsibilities.

## 6. Course Project Architecture

The project architecture combines several Databricks components:

1. **Catalogs:** Organize and isolate data environments.
2. **Workflow Tests:** Validate the pipeline and its components.
3. **Spark Declarative Pipelines:** Build and manage data transformations.
4. **Data Visualization:** Present Gold data to consumers.

The overall data flow follows the Medallion Architecture:

```text
Daily CSV Files
       |
       v
    Bronze
       |
       v
    Silver
       |
       v
     Gold
       |
       v
  Visualization
```

## 7. Exam Takeaways

- **Dev:** Development and rapid testing, usually with a small dataset.
- **Stage:** Production-like environment used for validation before release.
- **Prod:** Live environment containing operational data.
- **Workspace Isolation:** Separates environments using different Databricks Workspaces.
- **Catalog Isolation:** Separates data assets using different Unity Catalog catalogs.
- **Storage Isolation:** Separates the physical storage locations.
- **Unity Catalog:** Provides centralized governance and access control.
- **Least Privilege:** Users should only receive the permissions necessary for their responsibilities.

### Important Distinctions

| Concept | Main Responsibility |
|---|---|
| Workspace | Isolates Databricks working environments and resources. |
| Catalog | Organizes data assets and supports governance. |
| Storage | Holds the underlying data. |
| Unity Catalog Privileges | Control access to data and metadata. |

**Key Idea:** A well-planned Databricks project separates development, staging and production to enable safe testing and deployment without putting production data at risk.