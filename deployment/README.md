# Hadoobernetes — Deployment Guide

This directory contains the Kubernetes manifests, custom initialization Dockerfiles, and verification scripts needed to deploy and test the Hadoobernetes stack on a local Minikube cluster.

---

## Directory Structure

```text
deployment/
├── dockerfiles/              # Custom Docker images for Kubernetes init jobs (built locally into Minikube)
│   ├── dbinit/               # Image: ktistos/postgres-init:latest
│   │   ├── Dockerfile        # Extends postgres:16; bundles init.sql into /sql/
│   │   └── init.sql          # Creates the mapreduce schema, tables, and enums
│   └── kcinit/               # Image: ktistos/kcinit:latest
│       ├── Dockerfile        # Python 3.12 slim image; runs init_keycloak.py on start
│       └── init_keycloak.py  # Creates the hadoobernetes realm, mapreduce-client,
│                             # mapreduce-admin client role, and testuser via Keycloak Admin API
│
├── k8s_resources/            # Kubernetes manifests (applied via `kubectl apply -f ./deployment/k8s_resources/ -R`)
│   ├── namespaces/
│   │   ├── mapreduce-namespace.yaml
│   │   └── rbac.yaml                         # ServiceAccount, Role & RoleBinding for pod orchestration
│   ├── Deployments/
│   │   ├── cluster-manager-deployment.yaml   # FastAPI API gateway & K8s controller
│   │   └── keycloak-deployment.yaml          # Keycloak IAM server
│   ├── StatefulSets/
│   │   └── postgres-statefulset.yaml         # PostgreSQL database
│   ├── Services/
│   │   ├── cluster-manager-service.yaml
│   │   ├── keycloak-service.yaml
│   │   └── postgres-service.yaml
│   ├── ingresses/
│   │   ├── cluster-manager-ingress.yaml      # -> api.minikube.local
│   │   ├── keycloak-ingress.yaml             # -> kc.minikube.local
│   │   └── minio-ingress.yaml                # -> minio.minikube.local (S3 API)
│   │                                         # -> minio-console.minikube.local (Web UI)
│   ├── Tenants/
│   │   └── minio-tenant.yaml                 # MinIO Tenant CR & minio-tenant namespace
│   ├── initJobs/                             # One-shot initialization Jobs (with readiness initContainers)
│   │   ├── dbInitJob.yaml                    # Runs init.sql against PostgreSQL
│   │   ├── kcInitJob.yaml                    # Runs init_keycloak.py to bootstrap Keycloak
│   │   └── minioInitJob.yaml                 # Creates mapreduce bucket, disables anonymous access, seeds prefixes
│   ├── secrets/                              # Local development Kubernetes Secrets (Minikube only)
│   │   ├── cluster-manager-secret.yaml
│   │   ├── keycloak-secret.yaml
│   │   ├── minio-secret.yaml
│   │   └── postgres-secret.yaml
│   └── test_worker/                          # Standalone worker profiling Job templates
│       ├── mapper-job.yaml
│       └── reducer-job.yaml
│
├── setup/                    # Python environment setup for deployment smoke tests
│   ├── requirements.txt      # python-keycloak, psycopg2-binary, minio
│   └── setup_venv.sh         # Creates .venv at the repo root and installs test dependencies
│
└── tests/                    # Infrastructure smoke tests & component test suites
    ├── test_postgres.sh      # Verifies schemas, tables, and enums in PostgreSQL
    ├── test_keycloak.sh      # Verifies realm, client, token flow, and refresh
    ├── test_minio.sh         # Verifies bucket init, scoped user access, and prefix isolation
    ├── test_worker.sh        # Runs worker mapper/reducer unit tests
    └── lib/
        ├── test_postgres.py
        ├── test_keycloak.py
        ├── test_minio.py
        ├── test_worker.py
        └── test_job_master.py
```

---

## Prerequisites

Ensure the following tools are installed on your machine (or inside WSL2 on Windows):

- **Docker**
- **Minikube**
- **kubectl**
- **Python 3.12+**
- **git**

> [!TIP]
> **Windows / WSL2 users:** See `init_scripts/configure-hosts.bat` at the repository root to automatically map Minikube's IP to the local service domains in Windows.

---

## Minikube Setup (Run Once per Machine)

From the **repository root**, run the initialization script to start Minikube, enable required addons (`ingress`, `ingress-dns`, `metrics-server`, MinIO Operator), and build all custom images directly into Minikube's internal Docker daemon:

```bash
bash init_scripts/minikube-init.sh
```

Next, register the Minikube ingress hostnames:

- **Linux / WSL:**
  ```bash
  echo "$(minikube ip) api.minikube.local kc.minikube.local minio.minikube.local minio-console.minikube.local" | sudo tee -a /etc/hosts
  ```
- **Windows:** Run `init_scripts\configure-hosts.bat` from an **Administrator** Command Prompt or PowerShell window.

---

## Deploying the Stack

From the **repository root**:

```bash
kubectl apply -f ./deployment/k8s_resources/ -R
```

This creates all namespaces, RBAC rules, secrets, services, statefulsets/deployments, and initialization jobs. Each init job uses an `initContainer` to wait until its target service is healthy, so no manual ordering is required.

### Teardown & Fresh Reset

To tear down the stack completely (including persistent volumes):

```bash
kubectl delete namespace mapreduce
kubectl delete namespace minio-tenant
kubectl delete pvc postgres-data-postgres-0 -n mapreduce 2>/dev/null || true
```

---

## Python Environment Setup for Smoke Tests

The deployment test scripts use a Python virtual environment at `.venv/` in the repository root. Set it up once with:

```bash
bash deployment/setup/setup_venv.sh
```

This creates `.venv/` and installs the test dependencies from `deployment/setup/requirements.txt` (`python-keycloak`, `psycopg2-binary`, `minio`).

---

## Running the Tests

### Live Infrastructure Smoke Tests

Each script connects to the deployed services in Minikube over their ingress hostnames (with `test_postgres.sh` handling its own `kubectl port-forward` automatically):

```bash
bash deployment/tests/test_postgres.sh
bash deployment/tests/test_keycloak.sh
bash deployment/tests/test_minio.sh
```

| Test Script | What It Verifies |
|---|---|
| `test_postgres.sh` | Connects to PostgreSQL and verifies the `mapreduce` and `keycloak` schemas, expected tables, and enums exist. |
| `test_keycloak.sh` | Authenticates as `testuser`, validates the token against `userinfo`, checks claims (including the `mapreduce-admin` client role), and tests token refresh. |
| `test_minio.sh` | Verifies bucket/placeholder setup, confirms anonymous access is rejected, provisions a scoped user from the Keycloak subject ID, and validates prefix-isolated upload/download/delete permissions. |

### Mocked Component Unit Tests (`worker` & `job_master`)

`deployment/tests/lib/test_worker.py` and `deployment/tests/lib/test_job_master.py` test worker shuffle/SQLite logic and Job Master state-machine transitions using mocked clients (no live cluster required).

---

## Custom Init-Job Dockerfiles

Both initialization images (`dbinit` and `kcinit`) are built **locally into Minikube's Docker daemon** by `init_scripts/minikube-init.sh` and referenced with `imagePullPolicy: Never` in `dbInitJob.yaml` and `kcInitJob.yaml`, so deployment does not depend on external DockerHub availability.

If you modify either Dockerfile or its scripts, rebuild the image inside Minikube's Docker environment from the repository root:

```bash
eval $(minikube docker-env)

# Postgres schema initialization image
docker build -t ktistos/postgres-init:latest ./deployment/dockerfiles/dbinit

# Keycloak realm/client bootstrap image
docker build -t ktistos/kcinit:latest ./deployment/dockerfiles/kcinit
```
