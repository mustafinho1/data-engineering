# DevOps Fundamentals

## 1. What is DevOps?

**DevOps = Development + Operations**

DevOps combines Software Engineering practices with IT Operations to improve collaboration and automate software delivery.

In Data Engineering, DevOps helps automate Lakeflow Jobs and streamline data pipeline deployment.

### Key Benefits
- **Faster deployments:** Deliver code changes more quickly.
- **Improved collaboration:** Better communication between development and operations teams.
- **Enhanced reliability:** Reduce errors through automation and testing.
- **Better scalability:** Adapt systems to increasing workloads.

## 2. DevOps Lifecycle

The DevOps lifecycle consists of eight continuous stages:

| Stage | Description |
|---|---|
| PLAN | Define project requirements, objectives, and features. |
| CODE | Write and modify source code. |
| BUILD | Prepare and build software components. |
| TEST | Execute automated tests and validate functionality. |
| RELEASE | Prepare and approve a version for deployment. |
| DEPLOY | Deploy code to the target environment. |
| OPERATE | Run and maintain systems in production. |
| MONITOR | Monitor performance, detect errors, and track system health. |

**Important:** DevOps is a continuous lifecycle. Monitoring results can generate new requirements and improvements, restarting the cycle.

## 3. DevOps as a Continuous Practice

DevOps promotes continuous integration, testing, and deployment.

### Continuous Integration (CI)
Frequently integrates code changes and runs automated tests and validations.

### Continuous Delivery (CD)
Keeps validated changes ready for deployment, often with manual approval.

### Continuous Deployment
Automatically deploys changes that pass the required validations.

**Main goal:** Reduce manual processes, detect problems early, and deliver changes reliably.

## 4. DevOps for Data Engineering and Machine Learning

DevOps principles can be applied to Data Engineering and Machine Learning workflows.

Example Data Engineering workflow:

1. Develop a PySpark data pipeline.
2. Store the code in Git.
3. Execute automated tests.
4. Deploy the pipeline to Databricks.
5. Run the pipeline using Lakeflow Jobs.
6. Monitor execution and performance.

DevOps helps manage the software lifecycle and automate delivery.

## 5. DevOps vs DataOps vs MLOps

### DevOps

**Software Development + IT Operations**

Focuses on software development, deployment, and system operations.

Main practices:
- Automate CI/CD.
- Continuous code testing.
- Version control.
- Establish production-grade Lakeflow Jobs.
- Orchestration and automation.
- Monitor system performance.

### DataOps

**Building Quality Data Pipeline Processes**

Applies DevOps principles and practices to Data Engineering workflows.

Main practices:
- Optimize data processing.
- Centralize data discovery, management, and governance.
- Establish traceable data lineage.
- Monitor data quality.
- Improve collaboration across teams.

### MLOps

**Machine Learning Model Lifecycle**

Applies operational and automation practices to Machine Learning models.

Main practices:
- Treat model code as software.
- Manage model versions and lifecycle.
- Deploy ML models.
- Monitor model performance.

| Discipline | Main Focus |
|---|---|
| DevOps | Software development and IT operations. |
| DataOps | Reliable data pipelines and data quality. |
| MLOps | Machine Learning model development and deployment. |

## 6. DataOps = DevOps for Data Engineering

DataOps applies DevOps principles and culture to Data Engineering pipelines.

Examples:

| Practice | Application in Data Engineering |
|---|---|
| Version Control | Track pipeline code changes using Git. |
| Automated Testing | Validate transformations and pipeline logic. |
| CI/CD | Automate testing and deployment. |
| Monitoring | Track Lakeflow Jobs and pipeline execution. |
| Data Quality | Validate the accuracy and consistency of data. |
| Data Lineage | Track data origins and transformations. |
| Governance | Manage data access and permissions. |

**Important distinction:**

A pipeline can execute successfully but still produce incorrect data.

- DevOps focuses on reliable software delivery and operations.
- DataOps also focuses on data quality, lineage, and governance.

## 7. Exam Takeaways

- **DevOps:** Combines Development and IT Operations.
- **DevOps Lifecycle:** Plan → Code → Build → Test → Release → Deploy → Operate → Monitor.
- **CI:** Integrates code changes and executes automated tests.
- **Continuous Delivery:** Keeps changes ready for deployment.
- **Continuous Deployment:** Automatically deploys validated changes.
- **DataOps:** Applies DevOps principles to Data Engineering and data quality.
- **MLOps:** Manages the Machine Learning model lifecycle.
- **Lakeflow Jobs:** Orchestrates and automates data workflows.
- **Data Lineage:** Tracks the origin and movement of data.
- **Data Quality:** Ensures data accuracy and consistency.

## Official documentation

- [Databricks CI/CD](https://docs.databricks.com/aws/en/dev-tools/ci-cd/)
- [Lakeflow Jobs](https://docs.databricks.com/aws/en/jobs/)