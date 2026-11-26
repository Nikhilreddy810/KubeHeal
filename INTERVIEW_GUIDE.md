# 📘 The Complete KubeHeal Interview Master Guide

This guide matches your **100% Python** KubeHeal codebase (`app/main.py`, `app/watcher.py`, `app/triage_engine.py`, `app/k8s_client.py`, `app/models.py`) so every answer you give in interviews aligns with the real code on GitHub.

---

# Part 1: Basic Terms Explained Simply

### 1. What is SRE (Site Reliability Engineering)?
* **Simple Explanation:** SREs treat operations like a software engineering problem. Instead of waking up at 3:00 AM to manually inspect crashed pods, an SRE writes software that automatically detects the crash, captures diagnostics, and remediates safe failures.
* **In KubeHeal:** KubeHeal is an **Autonomous Kubernetes SRE Operator** — an in-cluster Python service that automates crash detection, forensic log extraction, loop prevention, and RCA reporting.

### 2. What is `OOMKilled` (Exit Code 137)?
* **Simple Explanation:** Every container in Kubernetes has a memory limit (e.g., `256Mi` or `512Mi`). If the process exceeds that cgroup memory budget, the **Linux Kernel OOM Killer** immediately sends `SIGKILL` (signal `9`) to protect the worker node.
* **Exit Code:** `128 + 9 = 137`. Blindly restarting an `OOMKilled` pod does not fix it because the memory limit is still too low.

### 3. What is `CrashLoopBackOff`?
* **Simple Explanation:** A container starts, crashes immediately (e.g., Exit Code `1`), Kubernetes restarts it, and it crashes again. To avoid thrashing the node, Kubernetes applies exponential backoff delays (`10s`, `20s`, `40s`, up to `5m`) — that state is `CrashLoopBackOff`.

### 4. What is MTTR (Mean Time to Resolution)?
* **Simple Explanation:** How long it takes from a failure occurring until the service is healthy or triaged. KubeHeal cuts investigation time from 15–30 minutes of manual `kubectl` commands down to seconds.

### 5. What is a Kubernetes "Operator" / Controller?
* **Simple Explanation:** A background service running inside the cluster that continuously watches the Kubernetes API (`kube-apiserver`) and reacts to cluster state changes automatically using a control loop.

### 6. What is GitOps?
* **Simple Explanation:** Git is the single source of truth. Instead of running manual `kubectl apply` from a laptop or storing cluster-admin credentials in Jenkins, **Argo CD** runs *inside* the cluster, watches GitHub, and automatically syncs and self-heals the Helm release.

---

# Part 2: What Did We Build in KubeHeal?

### The Core Problem:
In any Kubernetes cluster running dozens of microservices, pods fail for two very different reasons:
* **Transient operational glitches** (temporary network timeout, brief deadlock, initial startup race).
* **Hard systemic / code failures** (`OOMKilled` Exit Code `137`, or repeated application `Exception`s causing `CrashLoopBackOff` with `restart_count > 3`).

### What KubeHeal Does:
1. **Streams** all pod events in real time from `kube-apiserver` using `watch.Watch()` in a background daemon thread ([watcher.py](app/watcher.py)).
2. **Detects** failure states: `CrashLoopBackOff`, `ImagePullBackOff`, `CreateContainerConfigError`, `OOMKilled` (Exit Code `137`), or any non-zero termination exit code.
3. **Extracts Forensics** by pulling the last 30 lines of dead-container logs (`previous=True`) via `CoreV1Api.read_namespaced_pod_log` ([triage_engine.py](app/triage_engine.py)).
4. **Triages Deterministically**:
   * **`BASIC_AUTO_FIX` (`RECREATED_POD`)**: For transient non-OOM failures (not flapping `restart_count <= 3`), calls `delete_namespaced_pod()` so the Deployment/ReplicaSet controller spins up a fresh replica.
   * **`COMPLEX_CODE_BUG` (`BLOCKED_LOOP_ESCALATED`)**: If `exit_code == 137` (`OOMKilled`) or a severe code error is flapping (`restart_count > 3`), **refuses** to delete/restart the pod, halting the blind restart storm and compiling a Markdown **Root Cause Analysis (RCA)** report.
5. **Exposes Telemetry** via a FastAPI + Jinja2 dark-mode SRE dashboard and `/healthz` + `/api/incidents` endpoints on port `8090` ([main.py](app/main.py)).

---

# Part 3: Why Did We Use THIS Tech Stack (And What Were the Alternatives)?

Interviewers will test your architectural decision-making by asking: *"Why Python? Why FastAPI? Why not Go or an LLM?"*

| Technology Used | What It Does in KubeHeal | What Else Exists? (Alternatives) | Why We Chose Ours (The Winning Answer) |
| :--- | :--- | :--- | :--- |
| **Python 3.12 + FastAPI + Uvicorn** | Runs the operator daemon (`threading`), serves the live SRE dashboard (Jinja2), and exposes `/healthz` & `/api/incidents` on port `8090`. | Go (controller-runtime), Java (Spring Boot), Flask. | *"Python gives rapid iteration and clean readability for SRE automation and log parsing, while FastAPI + Pydantic gives strict type validation and high-performance ASGI serving without the heavy JVM memory footprint of Spring Boot. Using a multi-stage `python:3.12-slim` build keeps the container image under 80MB."* |
| **Official `kubernetes` Python SDK** | Dual-mode cluster auth (`load_incluster_config` vs `load_kube_config`), `watch.Watch()` event streaming, log retrieval (`previous=True`), and pod deletion (`CoreV1Api`). | Raw `requests` HTTP calls to `kube-apiserver`, `kubectl` subprocess calls. | *"Shelling out to `kubectl` in a container bloats the image and is brittle to parse. The official `kubernetes` Python client handles ServiceAccount JWT token auth, TLS verification, and HTTP/2 watch streaming natively."* |
| **Deterministic Triage Engine (No External LLM)** | Evaluates exit codes (`137` OOMKilled), log patterns (`Exception`), and restart counts (`> 3`) to decide `BASIC_AUTO_FIX` vs `COMPLEX_CODE_BUG`. | External LLM APIs (Gemini/OpenAI), blind Kubernetes `RestartPolicy`. | *"External LLM APIs add network latency, API key costs, and hallucination risk during an outage. Deterministic SRE heuristics run in milliseconds with zero external dependencies, never fail when internet access is restricted, and reliably trip a circuit breaker on OOM or flapping pods."* |
| **Docker Multi-Stage + Non-Root (`10001`)** | Packages the Python operator in a minimal runtime image (`nikhilreddy810/kubeheal`) with `HEALTHCHECK`. | Single-stage `python:3.12` image running as `root`. | *"Single-stage images leave `gcc` build tools and large caches behind and run as root. Multi-stage `python:3.12-slim` strips build dependencies (<80MB) and runs as non-root UID/GID `10001:10001` for container security."* |
| **Jenkins CI + Trivy** | Runs `py_compile` syntax checks, Docker build, `aquasec/trivy` CVE scan (`HIGH,CRITICAL`), and `helm lint`. | GitHub Actions only, manual `docker build`. | *"Integrating Trivy and `helm lint` directly into Jenkins ensures broken Python syntax, vulnerable OS packages, or invalid Helm templates are caught before anything reaches GitOps."* |
| **Helm 3 + Argo CD (GitOps)** | Helm templates Deployment + least-privilege RBAC (`ServiceAccount`, `ClusterRole`, `ClusterRoleBinding`); Argo CD syncs `helm/kubeheal` with `prune: true` and `selfHeal: true`. | Raw `kubectl apply -f`, Jenkins pushing directly with cluster-admin kubeconfig. | *"Pushing from Jenkins requires storing cluster-admin credentials outside the cluster. Argo CD uses pull-based GitOps from inside the cluster, and `selfHeal: true` automatically reverts manual `kubectl edit` drift back to Git."* |

---

# Part 4: Architecture Flow (How Everything Connects)

```
┌────────────────────────────────────────────────────────────────────────┐
│ 1. CI PIPELINE (Jenkins + Trivy + Helm Lint)                           │
│    • `python3 -m py_compile` on app/*.py                               │
│    • Multi-stage Docker build (<80MB, non-root UID 10001)              │
│    • Trivy image scan (HIGH,CRITICAL) + `helm lint ./helm/kubeheal`    │
└──────────────────────────────────┬─────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────┐
│ 2. GITHUB REPOSITORY (Single Source of Truth)                          │
│    • Python operator (`app/`), `Dockerfile`, `helm/kubeheal`, `argocd/`│
└──────────────────────────────────┬─────────────────────────────────────┘
                                   │ (Argo CD pulls & reconciles)
                                   ▼
┌────────────────────────────────────────────────────────────────────────┐
│ 3. KUBERNETES CLUSTER                                                  │
│                                                                        │
│  ┌───────────────────────┐             ┌────────────────────────────┐  │
│  │  Namespace: argocd    │             │  KubeHeal Operator Pod     │  │
│  │  [ Argo CD ]          ├─(Deploys)──►│  • FastAPI + Uvicorn :8090 │  │
│  │  prune + selfHeal     │             │  • `watch.Watch()` thread  │  │
│  └───────────────────────┘             │  • `TriageEngine` + RCA    │  │
│                                        └─────────────┬──────────────┘  │
│                                                      │ (Watches/Heals) │
│                                                      ▼                 │
│                                        ┌────────────────────────────┐  │
│                                        │  Target App Pods           │  │
│                                        │  (e.g. CrashLoop / OOM 137)│  │
│                                        └────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────┘
```

---

# Part 5: Top Questions Interviewers Ask (With Exact Answers)

### Q1: "What is KubeHeal and why did you build it?"
> *"KubeHeal is an autonomous Kubernetes SRE operator built in Python 3.12 with FastAPI and the official `kubernetes` SDK. In Kubernetes, the default `RestartPolicy` blindly restarts failing pods into `CrashLoopBackOff`, even when a pod was `OOMKilled` (Exit Code 137) or hitting a fatal application exception. KubeHeal streams pod events from `kube-apiserver` via `watch.Watch()`, pulls dead-container logs (`previous=True`), auto-recreates safe transient failures, and trips a circuit breaker on OOM/flapping bugs while generating a Markdown RCA report."*

### Q2: "How do you prevent infinite restart loops?"
> *"Two ways: First, `KubeWatcher` builds a failure signature (`namespace/pod/container/reason/restarts`) and tracks it in a bounded `processed_signatures` set so the same state isn't re-processed repeatedly. Second, `TriageEngine` checks if `exit_code == 137` (`OOMKilled`) or if a code error is flapping (`restart_count > 3`). When true, it classifies it as `COMPLEX_CODE_BUG`, sets the action to `BLOCKED_LOOP_ESCALATED`, and skips `delete_namespaced_pod()`."*

### Q3: "How does KubeHeal authenticate to Kubernetes locally vs inside a cluster?"
> *"In `app/k8s_client.py`, `get_k8s_client()` tries `config.load_incluster_config()` first, which reads the mounted ServiceAccount JWT token and CA cert inside a Pod. If that raises `ConfigException` during local development, it falls back to `config.load_kube_config()` (`~/.kube/config`)."*

### Q4: "How do you run it locally for testing?"
> *"With Minikube or any local kubeconfig active, I install `requirements.txt` and start the ASGI server with `uvicorn app.main:app --host 0.0.0.0 --port 8090`, then open the live SRE dashboard at `http://localhost:8090` or hit `/healthz` and `/api/incidents`."*
