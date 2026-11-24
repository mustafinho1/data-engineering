# Deploying Databricks Assets Overview

## 1. Overview

**Continuous Deployment (CD)** automates the deployment of Databricks resources across different environments.

### Benefits of CD

- Faster time to market.
- Enhanced collaboration.
- Scalability.
- Consistency across Workspaces and environments.
- Automated deployments.

The main Databricks deployment tool covered in this lecture is **Declarative Automation Bundles (DABs)**, formerly known as Databricks Asset Bundles.

## 2. Deployment Options

Databricks provides three main ways to interact programmatically with its resources.

### REST API

A REST API allows applications to communicate directly with Databricks using HTTP requests.

Common HTTP methods:

| Method | Purpose |
|---|---|
| GET | Retrieve information. |
| POST | Create resources or execute operations. |
| PATCH | Modify existing resources. |
| DELETE | Remove resources. |

**Use cases:**
- Direct interaction with Databricks resources.
- Integration with external applications.
- Custom HTTP-based automation.

### Databricks CLI

The **Command Line Interface (CLI)** allows users to manage Databricks resources through terminal commands.

Example:

```bash
# List Databricks Jobs
databricks jobs list

# Run a Job
databricks jobs run-now --job-id 123456
```

**Use cases:**
- One-off tasks.
- Experimentation.
- Shell scripting.
- CI/CD automation.

### Databricks SDKs

**Software Development Kits (SDKs)** allow developers to interact with Databricks programmatically using languages such as Python, Java and Go.

Example using Python:

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

for job in w.jobs.list():
    print(job.job_id, job.settings.name)
```

**Use cases:**
- Building applications that interact with Databricks.
- Creating custom automation.
- Managing Lakeflow Jobs programmatically.
- Implementing custom error handling.

### REST API vs CLI vs SDK

| REST API | CLI | SDK |
|---|---|---|
| HTTP requests. | Terminal commands. | Programming code. |
| Direct API interaction. | One-off tasks and scripts. | Applications and complex automation. |
| HTTP-based integration. | Shell scripting. | Python, Java, Go, etc. |

The CLI and SDK use Databricks APIs to communicate with the platform.

## 3. Declarative Automation Bundles (DABs)

Databricks recommends Declarative Automation Bundles for creating, developing, testing and deploying Jobs and other Databricks resources.

DABs provide a structured way to define a Databricks project using YAML configuration files.

### Main components

A Bundle can contain:

- **Artifacts:** Notebooks, Python files and other project files.
- **Resources:** Lakeflow Jobs, pipelines and other Databricks resources.
- **Configurations:** Settings and parameters for different environments.
- **Tests:** Unit and integration tests.

### DABs and Software Engineering Practices

| Practice | How DABs support it |
|---|---|
| Version Control | Store project code and configurations in Git. |
| Code Review | Review YAML and code changes through Pull Requests. |
| Testing | Organize and integrate automated tests. |
| Continuous Integration | Validate and test projects automatically. |
| Continuous Deployment | Deploy resources across environments. |

**Important:** DABs facilitate these practices but do not independently replace Git, testing frameworks or CI/CD platforms.

## 4. YAML Configuration

YAML is a human-readable format used to define project configurations and Databricks resources.

Example:

```yaml
resources:
  jobs:
    sales_job:
      name: sales_job

      tasks:
        - task_key: ingestion
          notebook_task:
            notebook_path: ../src/ingestion.py
```

This configuration defines:
- A Job named `sales_job`.
- A Task named `ingestion`.
- A notebook to execute within that Task.

YAML describes the resource configuration; it does not execute the notebook directly.

### Typical Bundle Structure

```text
sales_project/
│
├── databricks.yml
│
├── src/
│   ├── ingestion.py
│   ├── silver.py
│   └── gold.py
│
├── resources/
│   └── sales_job.yml
│
├── tests/
│   └── test_transformations.py
│
└── README.md
```

The main configuration file is `databricks.yml`. It can reference other YAML files containing resource definitions.

## 5. Main Databricks Bundle Commands

Bundles are managed using the Databricks CLI.

| Command | Purpose |
|---|---|
| `databricks bundle init` | Create a Bundle project from a template. |
| `databricks bundle validate` | Validate the Bundle configuration. |
| `databricks bundle deploy` | Deploy or update resources in a Workspace. |
| `databricks bundle run` | Execute a deployed resource. |

Example workflow:

```bash
# Initialize a Bundle
databricks bundle init

# Validate configuration
databricks bundle validate

# Deploy to development
databricks bundle deploy -t dev

# Run the deployed Job
databricks bundle run -t dev sales_job
```

### Important distinctions

- **Validate:** Checks the Bundle configuration.
- **Deploy:** Creates or updates Databricks resources.
- **Run:** Executes a deployed resource.

Deploying a Job does not automatically execute it.

## 6. Development and CI/CD with DABs

DABs help implement a consistent development and deployment workflow across different environments.

### Development

Developers:
- Write and modify PySpark code.
- Update YAML configurations.
- Develop Lakeflow Jobs and pipelines.
- Execute Unit Tests.
- Commit changes to Git.

### Continuous Integration (CI)

When code changes are submitted:

1. Automated tests are executed.
2. Code quality is validated.
3. Bundle configuration is checked.
4. Failed validations must be fixed before deployment.

### Continuous Deployment (CD)

After successful validation:

1. Deploy the Bundle to Development or Staging.
2. Verify that resources were deployed correctly.
3. Execute Integration Tests.
4. Deploy to Production when all required checks pass.

### Example CI/CD Workflow

```text
Developer
    |
    v
GitHub Repository
    |
    v
Pull Request
    |
    v
Continuous Integration
    |
    +--> Unit Tests
    |
    +--> Bundle Validation
    |
    v
Merge into Main
    |
    v
Continuous Deployment
    |
    +--> Development
    |
    +--> Staging
    |
    v
Integration Tests
    |
    v
Production
    |
    v
Lakeflow Jobs
```

CI/CD can be implemented using platforms such as:
- GitHub Actions.
- Azure DevOps.
- GitLab CI.

## 7. Targets and Environments

DABs support different deployment targets, allowing the same project definition to be deployed to different environments.

Example:

```yaml
targets:
  dev:
    default: true

  staging:
    workspace:
      host: https://staging-workspace-url

  prod:
    workspace:
      host: https://production-workspace-url
```

| Environment | Purpose |
|---|---|
| Development | Develop and test changes. |
| Staging | Validate changes before production. |
| Production | Run the live project. |

**Key concept:** Write code once and deploy it across multiple environments using different target configurations.

## 8. Key Exam Takeaways

- REST API provides direct HTTP-based interaction with Databricks.
- CLI manages Databricks resources through terminal commands.
- SDKs allow programmatic interaction using languages such as Python, Java and Go.
- DABs define, validate and deploy Databricks projects and resources.
- YAML is used to configure Bundles.
- `databricks.yml` is the main Bundle configuration file.
- `databricks bundle validate` checks configuration.
- `databricks bundle deploy` creates or updates resources.
- `databricks bundle run` executes deployed resources.
- Targets allow deployment across Development, Staging and Production.
- DABs support software engineering practices such as version control, testing and CI/CD.
- DABs complement Git and CI/CD; they do not replace them.
- Successful deployment does not guarantee data quality. Unit Tests, Integration Tests and data validation remain necessary.

## 9. Terminology

Databricks changed the name **Databricks Asset Bundles** to **Declarative Automation Bundles**. The CLI command remains `databricks bundle`.