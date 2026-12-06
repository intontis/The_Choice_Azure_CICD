# The Choice — Azure CI/CD & GitOps

![The Choice application homepage](images/image.png)

An interactive, branching-choice web application built with Python, Flask and PostgreSQL. It can be run locally in two ways: directly with Python and a local PostgreSQL installation, or as a containerized stack with Podman Compose or Docker Compose.

The project was also deployed to Azure Kubernetes Service (AKS) with a fully automated CI/CD and GitOps workflow, built to gain hands-on DevOps experience. That deployment ran for several days and the whole delivery chain worked end to end. The Azure resources have since been deleted, so the repository's supported way to run the application is locally. The Azure pipeline, Kubernetes manifests and Argo CD configuration remain in the repository as a record of that implementation.

## Overview

The Choice presents visitors with a sequence of decisions. Each answer determines the next question, and the completed answer path determines the prophecy revealed at the end of the journey. The application uses anonymous visitor sessions and stores questions, options, journeys, responses and prophecy mappings in PostgreSQL.

## Features

### Application

- Branching question-and-answer journeys.
- Anonymous visitor sessions.
- PostgreSQL persistence for questions, options and responses.
- Path-based prophecy selection.
- Flask application using the application factory pattern.
- Matrix-inspired animated background using JavaScript Canvas.
- Automated application tests using pytest.

### DevOps and infrastructure

- Two local run options: Python with local PostgreSQL, and Podman/Docker Compose.
- Automated CI pipeline using Azure Pipelines, with a PostgreSQL service container for isolated integration testing.
- Docker-based containerization, with non-root application execution inside the container.
- Automated image builds and pushes to Azure Container Registry (ACR), tagged with the Azure Pipeline Build ID.
- Azure authentication using Workload Identity Federation.
- Automated Kubernetes manifest updates through GitHub and GitOps deployment with Argo CD.
- Kubernetes Deployment for the application and StatefulSet for PostgreSQL, with persistent storage on Azure managed disks.
- Kubernetes ConfigMaps and Secrets for application configuration.

## Technology stack

| Area | Technology |
|---|---|
| Backend | Python 3.12, Flask |
| Database | PostgreSQL 16, Psycopg 3 |
| Frontend | HTML, CSS, JavaScript |
| Testing | pytest |
| Version control | Git, GitHub |
| Containerization | Docker, Podman |
| CI/CD | Azure Pipelines |
| Container registry | Azure Container Registry |
| Orchestration | Kubernetes, AKS |
| GitOps | Argo CD |
| Deployment configuration | Kubernetes YAML, Kustomize |
| Cloud authentication | Microsoft Entra ID, Workload Identity Federation |

## Project structure

```text
The_Choice_Azure_CICD/
│
├── app/
│   ├── routes/
│   ├── services/
│   ├── static/
│   ├── templates/
│   ├── __init__.py
│   └── db.py
│
├── db/
│   ├── schema.sql
│   └── seed.py
│
├── images/
│   ├── image.png
│   └── ArgoCD.png
│
├── tests/
│
├── k8s/
│   ├── app/
│   │   ├── configmap.yaml
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   ├── jobs/
│   │   └── seed-job.yaml
│   ├── postgres/
│   │   ├── pvc.yaml
│   │   ├── service.yaml
│   │   └── statefulset.yaml
│   └── namespace.yaml
│
├── .dockerignore
├── .gitignore
├── Architecture.md
├── Questions.md
├── Dockerfile
├── compose.yaml
├── azure-pipelines.yml
├── kustomization.yaml
├── requirements.txt
├── requirements-dev.txt
└── run.py
```

## Run locally

There are two ways to run the application. Both use PostgreSQL, but **they use separate database instances**: data created with one option is not shared with the other. Neither option requires an Azure subscription or any cloud account.

### Option 1 — Python with local PostgreSQL

Flask runs directly in your Python environment. PostgreSQL must be installed and running separately.

**Prerequisites:** Python 3.12, PostgreSQL 16, Git.

#### 1. Clone the repository

```bash
git clone https://github.com/intontis/The_Choice_Azure_CICD.git
cd The_Choice_Azure_CICD
```

#### 2. Create a virtual environment and install dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements-dev.txt
```

#### 3. Configure environment variables

Create a local `.env` file in the project root:

```dotenv
FLASK_SECRET_KEY=replace_with_a_secure_random_value

DB_HOST=127.0.0.1
DB_PORT=5432
DB_NAME=the_choice
DB_USER=the_choice_app
DB_PASSWORD=your_local_database_password
```

Create the PostgreSQL database and application user using your local PostgreSQL administration method, and make sure the credentials and database name match `.env`. Never commit `.env` or other credentials to GitHub.

#### 4. Initialize the database

With PostgreSQL running, load the environment variables into the current shell:

```bash
set -a
source .env
set +a
```

Apply the schema:

```bash
PGPASSWORD="$DB_PASSWORD" psql \
  -h "$DB_HOST" \
  -p "$DB_PORT" \
  -U "$DB_USER" \
  -d "$DB_NAME" \
  -v ON_ERROR_STOP=1 \
  -f db/schema.sql
```

Populate the initial application data:

```bash
PGHOST="$DB_HOST" \
PGPORT="$DB_PORT" \
PGDATABASE="$DB_NAME" \
PGUSER="$DB_USER" \
PGPASSWORD="$DB_PASSWORD" \
python db/seed.py
```

The seed script's conflict handling determines whether running it again updates existing records or leaves them unchanged. Review `db/seed.py` before rerunning it against a database that already contains data.

#### 5. Run the application

```bash
python run.py
```

Open **http://127.0.0.1:5000**. Stop the development server with `Ctrl+C`.

### Option 2 — Podman Compose or Docker Compose

Flask and PostgreSQL run as separate containers. You do not need to install the Python dependencies or a PostgreSQL server on the host, but you do need Podman or Docker with Compose support.

**Prerequisites:** Podman with Compose support, or Docker with Docker Compose; Git.

The commands below use Podman. With Docker, replace `podman compose` with `docker compose`.

#### 1. Clone the repository

```bash
git clone https://github.com/intontis/The_Choice_Azure_CICD.git
cd The_Choice_Azure_CICD
```

#### 2. Configure environment variables

Create a local `.env` file in the project root with the variables expected by `compose.yaml`. For example:

```dotenv
FLASK_SECRET_KEY=replace_with_a_secure_random_value

DB_NAME=the_choice
DB_USER=the_choice_app
DB_PASSWORD=your_local_database_password
```

#### 3. Start PostgreSQL

```bash
podman compose up -d db
```

#### 4. Populate the database

```bash
podman compose run --rm web python db/seed.py
```

The Compose configuration must make the schema available to the database and the seed process. Review `compose.yaml` if you change service names or database configuration.

#### 5. Start the application

```bash
podman compose up -d web
podman compose ps
```

Open **http://127.0.0.1:8000**.

#### 6. Stop the containers

```bash
podman compose down
```

This removes the containers but keeps the named PostgreSQL volume, so the data is available when the stack is restarted. To also delete the volume, use `podman compose down -v`. **This permanently deletes the data stored in that volume.**

## Database and data persistence

- **Python + local PostgreSQL:** data lives in the PostgreSQL instance configured in `.env`. Its persistence and backups are managed by that installation.
- **Compose:** data lives in the PostgreSQL container's named volume defined in `compose.yaml`. `compose down` retains it and `compose down -v` removes it.
- **CI pipeline:** the Azure Pipelines test job used a temporary PostgreSQL service container that was discarded after each run.

Changing `db/seed.py` in Git does not modify an existing database. To change existing records, the seed logic must explicitly support updating them, or a separate update or migration must be run against the intended database. Always back up data before making destructive database changes.

## Running tests

Run the test suite from the project root with the virtual environment activated:

```bash
python -m pytest -q
```

The database integration tests require PostgreSQL with the expected test database schema and credentials. The CI pipeline initialized and seeded its test database automatically before running the suite.

## Azure CI/CD and GitOps implementation

This section describes the Azure delivery workflow I built and verified. It is kept as documentation of that implementation; the Azure resources no longer exist, and running the project does not depend on any of it.

### Workflow

```mermaid
flowchart TD
    A[Developer pushes code to GitHub] --> B[Azure Pipelines]
    B --> C[Start temporary PostgreSQL test database]
    C --> D[Initialize schema and seed data]
    D --> E[Run pytest]
    E --> F{Tests successful?}
    F -->|No| G[Pipeline fails]
    F -->|Yes, main branch| H[Build Docker image]
    H --> I[Push image to Azure Container Registry]
    I --> J[Update Kubernetes deployment manifest]
    J --> K[Commit and push manifest to GitHub]
    K --> L[Argo CD detects Git change]
    L --> M[Synchronize Kubernetes resources]
    M --> N[AKS deploys new application version]
```

GitHub was the source of truth for both the application code and the Kubernetes deployment configuration.

![Argo CD status recorded during the Azure deployment](images/ArgoCD.png)

### Pipeline stages

**1. Continuous integration.** Azure Pipelines validated pull requests targeting `main` and ran for changes to `main`. The test job started a temporary PostgreSQL 16 container, installed Python 3.12 and the development dependencies, initialized the database with `db/schema.sql`, seeded it with `db/seed.py`, and ran pytest. Pull-request runs never published images or deployed changes.

**2. Container build and publishing.** After successful tests on `main`, the pipeline authenticated to Azure through an Azure Resource Manager service connection using Workload Identity Federation, built the image from the project `Dockerfile`, and pushed it to Azure Container Registry. The image was built on the Azure Pipelines hosted Ubuntu agent with `docker build` and `docker push`, and tagged with the pipeline Build ID:

```text
<your-acr-name>.azurecr.io/the-choice:<BUILD_ID>
```

**3. GitOps update.** The pipeline updated the image reference in `k8s/app/deployment.yaml` and committed the change to GitHub with a `[skip ci]` message to avoid a pipeline loop.

**4. Argo CD synchronization.** Argo CD ran inside the AKS cluster, detected the new commit and synchronized the cluster with the desired state in Git.

**5. Kubernetes deployment.** AKS ran the application Deployment and the PostgreSQL StatefulSet, with a PersistentVolumeClaim backed by Azure managed disks.

### Kubernetes resources

The `k8s/` directory contains the manifests used for the AKS deployment:

| Resource | Purpose |
|---|---|
| Namespace | Isolates the application resources in `the-choice`. |
| ConfigMap | Supplies non-sensitive application configuration. |
| Secret | Stores the database password and Flask secret key (`the-choice-secrets`); provisioned outside Git. |
| Deployment | Runs the Flask application container. |
| Service | Exposes the application and database internally within the cluster. |
| StatefulSet | Runs PostgreSQL. |
| PersistentVolumeClaim | Provides persistent database storage. |
| Seed Job | Initializes application data during Argo CD synchronization. |

### Azure resources and permissions

The deployment used these Azure resource types: a resource group, an AKS cluster, an Azure Container Registry (Basic tier) and Azure managed disks for PostgreSQL storage.

Permissions followed the principle of least privilege, with push and pull rights separated:

- The pipeline identity had **AcrPush** on the registry for publishing images, plus **Container Registry Configuration Reader and Data Access Configuration Reader** to read the registry configuration needed for login.
- The AKS kubelet identity had only **AcrPull**, so the cluster could pull images but not modify them.

### Secrets and configuration

Sensitive configuration was kept out of source control throughout:

- Local configuration is stored in `.env`, which `.gitignore` excludes.
- Azure authentication used Workload Identity Federation instead of a stored client secret.
- The pipeline stored the GitHub token it needed to push manifest updates as a secret pipeline variable.
- Kubernetes secrets were provisioned separately from Git.

Never commit passwords, tokens, private keys or service-connection credentials to the repository.

## Project status

- The application is complete and can be run locally in two documented ways.
- The Azure CI/CD and GitOps workflow was implemented and verified on AKS, covering automated testing, image publishing to ACR, automated manifest updates, Argo CD synchronization and a successful rollout. The Azure resources have since been deleted.