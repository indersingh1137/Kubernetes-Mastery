# Phase 1 — Development Setup

## 1. Overview
Phase 1 establishes the application foundation and Kubernetes development environment for the **Kubernetes Mastery** project. During this phase, the frontend and backend run directly on the AWS EC2 host, while **PostgreSQL** runs inside the Kubernetes development cluster.

* **Repository Path:** `~/Kubernetes-Mastery`
* **Primary Branch:** `main`

---

## 2. Technology Stack

| Component | Technology |
| :--- | :--- |
| **Frontend** | React + Vite |
| **Backend** | Python + FastAPI |
| **Database** | PostgreSQL |
| **Infrastructure** | AWS EC2 (Amazon Linux) |
| **Orchestration** | Kubernetes (`kubeadm`-based dev cluster) |
| **Version Control** | Git & GitHub |

---

## 3. Architecture

### Application Communication Flow
```text
USER
 │
 ▼
React + Vite (Port 5173)
 │  HTTP (/api via Vite Dev Proxy)
 ▼
Python + FastAPI (Port 8000 — 127.0.0.1:8000)
 │  PostgreSQL Protocol (127.0.0.1:15432)
 ▼
kubectl port-forward ──► Kubernetes API Server ──► PostgreSQL Pod (Port 5432)
```

### Environment Layout
```text
AWS EC2 — Amazon Linux
├── React + Vite Dev Server (Port 5173)
├── FastAPI Dev Server (Port 8000)
├── kubectl port-forward (Local Port 15432)
└── Kubernetes Development Cluster
    ├── PersistentVolume: postgresql-pv (Cluster-scoped)
    └── Namespace: kubernetes-mastery
        ├── Deployment: postgresql
        ├── ReplicaSet
        ├── Pod: postgresql
        ├── Service: postgresql (Port 5432)
        ├── Secret
        └── PersistentVolumeClaim: postgresql-pvc ──► bound to postgresql-pv
```

---

## 4. Ports & Storage

### Development Ports

| Component | Port | Notes |
| :--- | :--- | :--- |
| **Vite Dev Server** | `5173` | Forward via VS Code Ports tab for local browser access |
| **FastAPI Dev Server** | `8000` | Bound to `127.0.0.1` |
| **PostgreSQL Port-Forward** | `15432` | Local EC2 port mapped to Service port `5432` |
| **PostgreSQL Service** | `5432` | Internal cluster Service port |

### PostgreSQL Storage Configuration

| Setting | Value |
| :--- | :--- |
| **PersistentVolume** | `postgresql-pv` (Cluster-scoped) |
| **PersistentVolumeClaim** | `postgresql-pvc` (Namespace-scoped) |
| **Capacity** | `5Gi` |
| **Access Mode** | `ReadWriteOnce` |
| **Reclaim Policy** | `Retain` |
| **Storage Type** | `hostPath` |
| **Storage Path** | `/var/lib/kubernetes-mastery/postgresql` |

> **Note:** `hostPath` uses the EC2 node's local filesystem. Data survives Pod restarts on the same node, but this configuration is strictly for single-node development and is not production-grade.

---

## 5. Configuration Files

| File | Purpose |
| :--- | :--- |
| `backend/app/config.py` | Centralized backend configuration |
| `backend/.env` | Environment-specific config (**do not commit to Git**) |
| `backend/.env.example` | Config template (**must not contain real credentials**) |
| `frontend/vite.config.js` | Frontend dev server and `/api` proxy configuration |

**Database Connection Settings (`backend/.env`):**
```dotenv
POSTGRES_HOST=127.0.0.1
POSTGRES_PORT=15432
```

---

## 6. Development Workflow

### Step 1: Verify Kubernetes Cluster
Confirm you are on the intended development context and that resources are healthy:
```bash
kubectl config current-context
kubectl get nodes
kubectl get namespace kubernetes-mastery
kubectl get deployment,pods,service,pvc -n kubernetes-mastery
```

### Step 2: Start Services (3 Separate Terminals)

**Terminal 1 — PostgreSQL Port-Forward:**
```bash
kubectl port-forward -n kubernetes-mastery service/postgresql 15432:5432
```

**Terminal 2 — FastAPI Backend:**
```bash
cd ~/Kubernetes-Mastery/backend
source .venv/bin/activate
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

**Terminal 3 — React + Vite Frontend:**
```bash
cd ~/Kubernetes-Mastery/frontend
npm run dev
```
*(If using VS Code Remote SSH, forward port `5173` in the **Ports** tab to open the app locally.)*

### Step 3: Verify Backend & Database Connectivity
In **Terminal 4**:
```bash
curl --fail-with-body [http://127.0.0.1:8000/health](http://127.0.0.1:8000/health)
curl --fail-with-body [http://127.0.0.1:8000/health/database](http://127.0.0.1:8000/health/database)
```
* **Expected `/health` response:** `{"status":"healthy"}`
* **Expected `/health/database` response:** `{"status":"healthy","database":"connected"}`

### Step 4: Review Git Changes
```bash
cd ~/Kubernetes-Mastery
git status
git diff
```
Stage, review, commit, and push only intended project changes (ensure `.env` and `*.pem` files remain untracked).

---

## 7. CLI Safety & Limitations

* **CLI Safety:** Always verify `kubectl config current-context` before making changes, and explicitly pass `-n kubernetes-mastery` for namespace-scoped resources.
* **Phase 1 Limitations:**
  * Frontend and backend run outside Kubernetes directly on EC2.
  * Database access relies on a manual `kubectl port-forward` session.
  * Storage uses node-local `hostPath`.
  * Development ports are not exposed publicly.

---

## 8. Outcome & Next Steps
Phase 1 establishes the core application architecture, development workflow, and PostgreSQL Kubernetes foundation. Subsequent phases will introduce containerization, Kubernetes workloads, networking, configuration management, deployment automation, and production infrastructure.
