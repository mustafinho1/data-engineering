# Introduction to Software Engineering (SWE) Best Practices

## 1. Coding Practices

Software Engineering (SWE) best practices help build data pipelines that are efficient, scalable, maintainable, and reliable.

### Code Readability
- Write code that is easy to understand, navigate, and maintain.
- Use clear structure and avoid unnecessary complexity.

### Naming Conventions
- Use descriptive and consistent names for variables, functions, and classes.
- Example: `customers_df` instead of `df1`.

### Modular Design
- Divide code into smaller, reusable components such as functions.
- Improves maintainability, testing, and code reuse.

## 2. Document Code

Document code to explain its purpose, inputs, outputs, and behavior.

- Use comments when necessary.
- Use docstrings to describe functions and classes.
- Avoid unnecessary comments that simply repeat what the code does.

Example:

```python
def clean_customers(customers_df):
    """
    Removes duplicate customer records.

    Args:
        customers_df: DataFrame containing customer data.

    Returns:
        DataFrame with duplicate customers removed.
    """
    return customers_df.dropDuplicates(["customer_id"])
```

## 3. Automated Testing

Automated testing verifies that code behaves as expected.

Main testing types:

| Testing type | Purpose |
|---|---|
| Unit Testing | Tests individual functions or components. |
| Integration Testing | Tests whether multiple components work together. |
| Regression Testing | Checks that new changes have not broken existing functionality. |

Example:

```python
result = clean_customers(customers_df)

assert result.filter("customer_id IS NULL").count() == 0
```

## 4. Version Control and Code Review

### Version Control

Version Control tracks changes to source code and maintains its history.

**Git** is a widely used version control system.

Key concepts:

| Concept | Description |
|---|---|
| Repository | Stores project files and their history. |
| Commit | Records a set of changes. |
| Branch | Independent line of development. |
| Merge | Combines changes from different branches. |
| Push | Uploads local changes to a remote repository. |
| Pull | Retrieves changes from a remote repository. |

Typical workflow:
1. Create a feature branch.
2. Modify the code.
3. Commit the changes.
4. Push the branch to the remote repository.
5. Create a Pull Request.
6. Review and merge the changes.

### Code Review

Code Review is the process of examining code changes before merging them into the main branch.

It helps identify:
- Bugs and logical errors.
- Performance issues.
- Poor code readability.
- Security problems.
- Violations of coding standards.

**Important distinction:**
- Automated Testing executes tests against the code.
- Code Review involves examining the code, usually by another developer.

## 5. CI/CD

CI/CD automates the integration, testing, and deployment of code.

| Concept | Description |
|---|---|
| Continuous Integration (CI) | Frequently integrates code changes and runs automated tests and validations. |
| Continuous Delivery | Keeps changes ready for deployment, often requiring manual approval. |
| Continuous Deployment | Automatically deploys changes that pass the required checks. |

CI/CD helps deploy reliable data pipelines across different environments.

## 6. Isolated Environments

Separate environments prevent development changes from affecting production systems.

| Environment | Purpose |
|---|---|
| Development | Build and modify code. |
| Testing / Staging | Validate changes before production. |
| Production | Run pipelines with real data. |

Benefits:
- Reduces the risk of affecting production data.
- Allows testing before deployment.
- Improves reliability and security.

## 7. Software Engineering with Databricks

Databricks provides tools to apply SWE best practices.

| Databricks tool | Purpose |
|---|---|
| Databricks Workspaces | Develop code and run tests using Notebooks and Files (SQL, Python, Scala, etc.). |
| Databricks Git folders | Integrate Git version control into Databricks workflows. |
| Unity Catalog | Govern data access, permissions, and resources across workspaces and environments. |
| Databricks deployment tools | Automate testing and deployment through CI/CD workflows. |

## 8. Exam Takeaways

- Code Readability makes code easier to understand and maintain.
- Naming Conventions ensure consistent and descriptive names.
- Modular Design divides code into reusable components.
- Documentation explains code purpose and behavior.
- Unit Testing checks individual components.
- Integration Testing checks interactions between components.
- Regression Testing ensures existing functionality still works after changes.
- Version Control tracks code changes and history.
- Code Review examines changes before they are merged.
- CI/CD automates integration, validation, and deployment.
- Isolated Environments separate Development, Testing, and Production.
- Databricks Git folders integrate Git into Databricks Workspaces.
- Unity Catalog provides data governance and access control.

## Official documentation

- [Databricks Git folders](https://docs.databricks.com/aws/en/repos/)
- [CI/CD on Databricks](https://docs.databricks.com/aws/en/dev-tools/ci-cd/)