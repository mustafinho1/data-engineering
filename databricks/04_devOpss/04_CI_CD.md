# The Role of CI/CD in DevOps

## 1. What is CI/CD?

CI/CD automates the process of integrating, testing and deploying code.

It enables development teams to deliver software changes more frequently, reliably and efficiently.

CI/CD stands for:

- **CI (Continuous Integration)**
- **CD (Continuous Delivery / Continuous Deployment)**

## 2. Continuous Integration (CI)

Continuous Integration is the practice of frequently integrating code changes from multiple developers into a shared repository.

Whenever code is pushed, automated processes can run to validate the changes.

### CI workflow

1. Developers write or modify code.
2. Changes are pushed to a Git repository.
3. Automated tests and validations run.
4. If tests pass, the changes can proceed.
5. If tests fail, developers fix the issues before proceeding.

### Benefits of CI

- Early detection of errors.
- Improved code quality.
- Faster development cycles.
- Better collaboration between developers.

## 3. Types of Automated Testing

| Test type | Purpose | Example |
|---|---|---|
| **Unit Tests** | Test individual functions or components in isolation. | Testing a PySpark transformation function. |
| **Integration Tests** | Test whether different components work correctly together. | Testing interactions between notebooks, pipelines and Jobs. |
| **System Tests** | Test the complete application or workflow. | Running an end-to-end data pipeline. |

**Remember:**
- Unit = Individual component.
- Integration = Connections between components.
- System = Entire application or pipeline.

## 4. Continuous Delivery

Continuous Delivery automatically prepares and deploys code changes to a staging or pre-production environment.

The code is always kept ready for production deployment, but a manual approval may be required before deploying to production.

**Key point:** Production deployment can require human approval.

## 5. Continuous Deployment

Continuous Deployment takes automation one step further.

Every code change that passes the required tests and validations is automatically deployed to production.

No manual approval is required for each deployment.

**Key point:** Successful changes are automatically released to production.

## 6. CI/CD Workflow

A typical CI/CD workflow follows these stages:

1. **Development:** Developers write and modify code.
2. **Version Control:** Changes are pushed to Git.
3. **Continuous Integration:** Automated tests and validations run.
4. **Continuous Delivery / Deployment:** Changes are deployed to the appropriate environment.
5. **Production:** The application or data pipeline runs.
6. **Monitoring:** Performance and potential issues are monitored.

## 7. CI/CD in Data Engineering

In Databricks, CI/CD can automate the development and deployment of data pipelines.

Example workflow:

1. Develop PySpark code.
2. Push changes to a Git repository.
3. Run automated tests.
4. Deploy the validated code to Databricks.
5. Execute the pipeline using Lakeflow Jobs.
6. Monitor the execution.

CI/CD helps ensure that code changes are tested before reaching production.

**Important:** CI/CD does not automatically guarantee data quality. Data quality checks must also be implemented, for example, using Declarative Pipeline Expectations.

## 8. Exam Takeaways

- **CI:** Frequently integrates code changes and runs automated tests.
- **Unit Tests:** Test individual components.
- **Integration Tests:** Test interactions between components.
- **System Tests:** Test the complete application or pipeline.
- **Continuous Delivery:** Automatically prepares changes for production, but manual approval may be required.
- **Continuous Deployment:** Automatically deploys successful changes to production without manual approval.

### Most Important Distinction

| Continuous Delivery | Continuous Deployment |
|---|---|
| Automated delivery process. | Fully automated deployment process. |
| Manual production approval may be required. | No manual approval for each deployment. |
| Code is ready for production. | Code is automatically released to production. |