# Version Control with Git Overview

## 1. Overview

**Git** is a distributed version control system (DVCS) used to track, manage and collaborate on code changes.

It is an essential tool for software development and DevOps because it provides a structured way to manage code versions and collaborate safely.

## 2. Organizational Challenges Without Version Control

- **Development Silos:** Teams work independently without sharing code or coordinating changes.
- **Lower Software Quality:** Duplicate code, inconsistent standards and insufficient code reviews.
- **Unstable Versioning:** Difficulties tracking, reverting and auditing changes.
- **Frequent Updates:** Higher risk of introducing errors when managing frequent changes.
- **Scaling Development:** Branching, merging and CI/CD integration become harder as teams grow.

## 3. Branching and Secure Code Changes

**Branching** allows developers to work on separate versions of the code without directly modifying the main branch.

Typical workflow:

1. Create a feature branch from `main`.
2. Develop and test changes independently.
3. Commit and push changes.
4. Open a Pull Request (PR).
5. Review the code and run automated tests.
6. Merge approved changes into `main`.
7. Deploy the validated code.

### Gitflow

Gitflow is a branching strategy that organizes development using branches such as:

- `main`: production-ready code.
- `develop`: integration branch for ongoing development.
- `feature`: new functionality.
- `release`: preparation for a release.
- `hotfix`: urgent production fixes.

**Branching and CI/CD are complementary:**
- Branching isolates code changes.
- Continuous Integration (CI) validates changes through automated tests.
- Continuous Delivery/Deployment (CD) prepares or deploys validated changes.

## 4. Git and GitHub

### Git vs. GitHub

| Git | GitHub |
|---|---|
| Distributed version control system. | Online platform for hosting Git repositories. |
| Tracks code changes and history. | Supports collaboration, Pull Requests and code reviews. |
| Can work locally. | Provides remote repository hosting. |

Other Git-based services include GitLab, Bitbucket and Azure Repos.

### Benefits of Git

- **Collaboration:** Multiple developers can work on the same project.
- **Version Control:** Maintains a history of changes.
- **Branching and Merging:** Supports parallel development.
- **Distributed Nature:** Each clone contains its own repository history.
- **Open Source:** Free and widely adopted.

## 5. Git Integration with Databricks

Databricks provides **Git folders**, a visual Git client and API integrated into the Workspace.

Main capabilities:

- Visual Git client.
- Git API for automation.
- Common Git operations.
- Integration with supported Git providers.
- Visual Diff to compare code changes.
- Support for collaborative development.

Git manages source code versions; it does not replace Lakeflow Jobs or execute pipelines by itself.

### Git Operations

| Operation | Description |
|---|---|
| Clone | Creates a local copy of a remote repository. |
| Commit | Records changes in the repository history. |
| Push | Uploads local commits to the remote repository. |
| Pull | Downloads and integrates remote changes. |
| Branch | Creates or switches between development branches. |
| Merge | Combines changes from different branches. |
| Visual Diff | Displays differences between versions. |

## 6. GitHub Personal Access Token (PAT)

A **Personal Access Token (PAT)** is a credential used to authenticate applications against GitHub.

Databricks can use Git credentials to access remote repositories.

### Token types

- **Fine-grained PAT:** Provides more specific control over repository access and permissions.
- **Classic PAT:** Uses broader permission scopes.

### Security

- Never commit a PAT to a Git repository.
- Never hardcode tokens in notebooks or source code.
- Use only the permissions required.
- Store credentials securely.

For hosted GitHub accounts, Databricks currently recommends its GitHub App authentication instead of PATs when possible.

## 7. Connecting GitHub to Databricks

General workflow:

1. Open Databricks user settings.
2. Navigate to Git integration settings.
3. Select GitHub as the Git provider.
4. Configure the required authentication method.
5. Save the Git credentials.

The connection allows Databricks to access remote repositories according to the granted permissions.

## 8. Databricks Git Folders

A **Databricks Git Folder** is a Workspace folder connected to a remote Git repository.

It allows developers to perform Git operations directly from Databricks.

### Main capabilities

- Clone remote repositories.
- Commit and push changes.
- Pull remote updates.
- Create and manage branches.
- Compare code changes.

### Example

Remote repository:

```text
databricks_devops/
│
├── notebooks/
│   ├── ingestion.py
│   └── silver.py
│
├── tests/
│   └── test_silver.py
│
└── README.md
```

Clone the repository using its HTTPS URL:

```text
https://github.com/your-username/databricks_devops.git
```

Databricks creates a Git Folder linked to the remote repository.

### Typical workflow

```text
GitHub Repository
       |
      Clone
       |
Databricks Git Folder
       |
  Modify code
       |
     Commit
       |
      Push
       |
GitHub Repository
```

**Important:** Databricks Repos is the former name of Databricks Git Folders. The terminology changed, while the core version-control functionality remains.

## 9. Git-Based Repos and Automation

Databricks provides APIs to automate Git Folder operations.

Possible use cases:

- Synchronizing code with remote repositories.
- Managing development and production branches.
- Automating repository updates.
- Integrating Git operations into CI/CD workflows.

For production deployments, Databricks recommends **Declarative Automation Bundles** to define, version and deploy resources such as Lakeflow Jobs and pipelines.

## 10. Arbitrary Files Support in Git Folders

Git Folders support more than notebooks. They can contain different files required by a Data Engineering project.

| File type | Purpose |
|---|---|
| `.py` | Python and PySpark code. |
| `.sql` | SQL queries. |
| `.yml` / `.yaml` | Configuration files. |
| `.csv` | Small datasets. |
| `.txt` | Text files. |
| `.md` | Documentation. |

### Benefits

- **Code Portability:** Move and reuse code across environments.
- **Library Files:** Organize Python/R code into reusable modules and packages.
- **Environment Specification:** Version environment and dependency configurations.
- **Build Packages:** Build packages from repository source files.
- **Relative Imports:** Import modules using relative paths.
- **Small Data Ease of Use:** Keep small development datasets alongside code.

Note: File support does not mean every file type or Databricks resource can be executed or version-controlled in the same way.

## 11. Key Exam Takeaways

- Git is a Distributed Version Control System.
- GitHub is a platform for hosting Git repositories.
- Branching allows independent development.
- Pull Requests enable code review before merging.
- CI validates code changes through automated tests.
- PATs authenticate applications against GitHub.
- Fine-grained PATs provide more specific permissions than Classic PATs.
- Databricks Git Folders integrate Git repositories into the Workspace.
- Clone, Commit, Push, Pull and Branch are common Git operations.
- Visual Diff compares changes between versions.
- Git Folders support notebooks and other project files.
- Databricks Repos is now called Git Folders.
- Declarative Automation Bundles are the recommended approach for Databricks CI/CD and production deployments.