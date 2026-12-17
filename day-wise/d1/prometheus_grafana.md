# Monitoring a Flask API on DigitalOcean Kubernetes with Prometheus and Grafana

You will build a tiny Flask API with two endpoints, `/health` and `/load`, package it in Docker, run it on a small DigitalOcean Kubernetes cluster (DOKS), and watch it with **Prometheus** (collects the numbers) and **Grafana** (draws the graphs). Then you will push load at it and watch the graphs react, and optionally let Kubernetes autoscale it.

Everything on the cluster is deployed with plain `kubectl apply`, with no Helm, so every piece is visible and explained. The only thing done in a web console is creating (and later deleting) the cluster.

**What you will have at the end**

```
                         your laptop
                  curl / loadgen.py     browser
                        |                  |
                        v                  | kubectl port-forward
              DigitalOcean Load Balancer   |
                        |                  v
  namespace "demo"      v          namespace "monitoring"
  +--------------------------+     +-----------------------------------+
  | Service load-api         |     | Grafana  --PromQL-->  Prometheus  |
  |   Pod load-api (x2..5)   |<----|            scrapes every 15s:     |
  |   /health /load /metrics |     |   * each load-api pod /metrics    |
  +--------------------------+     |   * every node's cAdvisor (CPU,   |
                                   |     memory per container)         |
                                   +-----------------------------------+
```

**Conventions**

- `UPPER_CASE` words (like `YOUR_DOCKERHUB_USER`, `LB_IP`) are placeholders to replace.
- Commands are for macOS/Linux/Git Bash. Windows PowerShell notes are given where they differ.
- The cluster and its load balancer bill by the hour while they exist. The last section tells you exactly what to delete.

**A note on the endpoints.** You asked for two endpoints. The app has those two, plus a third, `/metrics`. That third one is not for users: it is the standard page where Prometheus reads the app's numbers. Without it there is nothing to monitor.

---

## Table of contents

1. [Concepts in five minutes](#1-concepts-in-five-minutes)
2. [Prerequisites](#2-prerequisites)
3. [The Flask app](#3-the-flask-app)
4. [Build and push the Docker image](#4-build-and-push-the-docker-image)
5. [Create the Kubernetes cluster](#5-create-the-kubernetes-cluster)
6. [kubectl in ten minutes](#6-kubectl-in-ten-minutes)
7. [Deploy the API](#7-deploy-the-api)
8. [Deploy Prometheus](#8-deploy-prometheus)
9. [Deploy Grafana](#9-deploy-grafana)
10. [Generate load and watch the graphs](#10-generate-load-and-watch-the-graphs)
11. [Optional: autoscaling with an HPA](#11-optional-autoscaling-with-an-hpa)
12. [Troubleshooting](#12-troubleshooting)
13. [Cleanup](#13-cleanup)
14. [What to learn next](#14-what-to-learn-next)
- [Appendix: kubectl cheat sheet](#appendix-kubectl-cheat-sheet)

---

## 1. Concepts in five minutes

### 1.1 Monitoring: Prometheus and Grafana

| Tool | Job | How it works |
|------|-----|--------------|
| **Prometheus** | Collects and stores numbers over time (a *time-series database*) | It **pulls**: every 15 seconds it visits each target's `/metrics` page, reads the numbers, and stores them with a timestamp |
| **Grafana** | Draws graphs and dashboards | It asks Prometheus questions written in **PromQL** and plots the answers |

Prometheus pulls rather than waiting for apps to push, so an app needs only a `/metrics` page, and Prometheus can tell when a target is *down* (the scrape fails).

### 1.2 The three kinds of metric our app exposes

| Name | Type | Meaning | Why this type |
|------|------|---------|---------------|
| `http_requests_total` | **Counter** | Total requests so far, labelled by method, endpoint, status | Only goes up. You graph its **rate** (requests per second) |
| `http_request_duration_seconds` | **Histogram** | How long requests took, counted into buckets (≤ 5 ms, ≤ 10 ms, ...) | Lets you compute percentiles such as the p95 |
| `http_requests_in_flight` | **Gauge** | Requests being handled right now | Goes up and down |

A counter's raw value is not interesting ("4,812,203 requests since boot"). What you want is how fast it grows, so you use `rate(http_requests_total[1m])`: the per-second average over the last minute.

### 1.3 Kubernetes words used in this guide

| Object | What it is | Our use |
|--------|------------|---------|
| **Cluster / node** | A group of machines (nodes) that Kubernetes manages | 2 DigitalOcean Droplets |
| **Pod** | One running copy of a container | One copy of the API |
| **Deployment** | "Keep N identical pods running; replace them gradually when I change the template" | The API, Prometheus and Grafana |
| **Service** | A stable address that load-balances across pods with matching **labels** | `type: LoadBalancer` makes DigitalOcean build a public load balancer |
| **Namespace** | A folder for resources | `demo` for the API, `monitoring` for Prometheus and Grafana |
| **ConfigMap / Secret** | Configuration files / sensitive values injected into pods | Prometheus config, Grafana settings and password |
| **ServiceAccount + RBAC** | An identity for a pod, and the permissions it has | Lets Prometheus ask the Kubernetes API "which pods exist?" |
| **Probe** | A check Kubernetes runs on a container (`/health`) | Readiness: send traffic only when OK. Liveness: restart if stuck |
| **Requests / limits** | Guaranteed vs. maximum CPU and memory for a container | Makes the CPU graph meaningful: the API is capped at half a core |

---

## 2. Prerequisites

| Need | How |
|------|-----|
| DigitalOcean account | <https://cloud.digitalocean.com> (add a payment method) |
| Docker Hub account | <https://hub.docker.com> |
| Docker | Docker Desktop (Windows/macOS) or Docker Engine (Linux): <https://docs.docker.com/get-docker/> |
| `kubectl` | <https://kubernetes.io/docs/tasks/tools/>. Check with `kubectl version --client` |
| Python 3.10+ | To run the app and load generator locally |

Project layout (create this folder, here called `flask-load-demo`):

```
flask-load-demo/
├── app.py
├── requirements.txt
├── pytest.ini
├── tests/
│   └── test_app.py
├── loadgen.py
├── Dockerfile
├── .dockerignore
└── k8s/
    ├── 01-namespaces.yaml
    ├── app/
    │   ├── deployment.yaml
    │   ├── service.yaml
    │   └── hpa.yaml                (section 11)
    ├── prometheus/
    │   ├── rbac.yaml
    │   ├── configmap.yaml
    │   └── deployment.yaml
    └── grafana/
        ├── datasources.yaml
        ├── dashboard-provider.yaml
        ├── load-api.json
        └── deployment.yaml
```

---

## 3. The Flask app

**requirements.txt**

```
Flask==3.0.3
gunicorn==23.0.0
prometheus-client==0.21.0
```

**app.py**

```python
import hashlib
import socket
import time

from flask import Flask, Response, g, jsonify, request
from prometheus_client import CONTENT_TYPE_LATEST, Counter, Gauge, Histogram, generate_latest

app = Flask(__name__)

HOST = socket.gethostname()      # inside Kubernetes this is the pod name
MAX_MS = 2000                    # /load never burns more than 2 seconds

# ---------- Prometheus metrics ----------
REQUESTS = Counter(
    "http_requests_total",
    "Total HTTP requests",
    ["method", "endpoint", "status"],
)
LATENCY = Histogram(
    "http_request_duration_seconds",
    "Request duration in seconds",
    ["endpoint"],
    buckets=(0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10),
)
IN_FLIGHT = Gauge(
    "http_requests_in_flight",
    "Requests being handled right now",
)


@app.before_request
def start_timer():
    if request.path == "/metrics":      # don't measure the measuring
        return
    g.start = time.perf_counter()
    IN_FLIGHT.inc()


@app.after_request
def record_metrics(response):
    start = g.get("start")
    if start is not None:
        # Use the route pattern, not the raw path, so unknown URLs can't create endless label values
        endpoint = request.url_rule.rule if request.url_rule else "unmatched"
        LATENCY.labels(endpoint).observe(time.perf_counter() - start)
        REQUESTS.labels(request.method, endpoint, str(response.status_code)).inc()
        IN_FLIGHT.dec()
    return response


# ---------- Routes ----------
@app.get("/health")
def health():
    return jsonify(status="ok", host=HOST)


@app.get("/load")
def load():
    """Burn CPU for `ms` milliseconds (default 200, max 2000)."""
    try:
        ms = int(request.args.get("ms", 200))
    except ValueError:
        return jsonify(error="ms must be an integer"), 400
    ms = max(1, min(ms, MAX_MS))

    deadline = time.perf_counter() + ms / 1000
    digest = b"load"
    iterations = 0
    while time.perf_counter() < deadline:
        digest = hashlib.sha256(digest).digest()
        iterations += 1

    return jsonify(message="burned some CPU", ms=ms, iterations=iterations, host=HOST)


@app.get("/metrics")
def metrics():
    return Response(generate_latest(), mimetype=CONTENT_TYPE_LATEST)
```

What each part does:

- **`/health`** returns `ok` instantly. Kubernetes uses it as the probe.
- **`/load?ms=300`** spins the CPU hashing in a loop for 300 milliseconds (default 200, capped at 2000, so nobody can pin a pod forever). It is a safe, repeatable way to create CPU load on demand.
- **`/metrics`** prints the counters in Prometheus text format.
- **`before_request` / `after_request`** time every request and update the three metrics. The label `endpoint` uses the route pattern (`/load`) and not the raw URL, so a scanner hitting thousands of random URLs can't create thousands of label values (which would bloat Prometheus).

**tests/test_app.py**

```python
from app import app


def test_health():
    r = app.test_client().get("/health")
    assert r.status_code == 200
    assert r.get_json()["status"] == "ok"


def test_load_burns_cpu():
    r = app.test_client().get("/load?ms=50")
    data = r.get_json()
    assert r.status_code == 200
    assert data["ms"] == 50
    assert data["iterations"] > 0


def test_load_caps_and_validates():
    c = app.test_client()
    assert c.get("/load?ms=abc").status_code == 400
    assert c.get("/load?ms=999999&x=1").get_json()["ms"] == 2000


def test_metrics_exposes_counters():
    c = app.test_client()
    c.get("/health")
    body = c.get("/metrics").get_data(as_text=True)
    assert 'http_requests_total{endpoint="/health",method="GET",status="200"}' in body
    assert "http_request_duration_seconds_bucket" in body
    assert "http_requests_in_flight" in body
```

**pytest.ini** (without this, pytest can't `import app` from the `tests/` folder)

```ini
[pytest]
pythonpath = .
```

**loadgen.py** (a tiny load generator that works on every OS: N threads call `/load` in a loop)

```python
"""Tiny load generator: N threads call /load in a loop for a fixed time.

Usage:  python loadgen.py LB_IP --workers 8 --seconds 120 --ms 300
"""
import argparse
import threading
import time
import urllib.request

parser = argparse.ArgumentParser()
parser.add_argument("host", help="IP or host name of the API (no path)")
parser.add_argument("--workers", type=int, default=8, help="parallel clients")
parser.add_argument("--seconds", type=int, default=120, help="how long to run")
parser.add_argument("--ms", type=int, default=300, help="CPU time each /load request burns")
args = parser.parse_args()

base = args.host.rstrip("/")
if not base.startswith("http"):
    base = "http://" + base
target = f"{base}/load?ms={args.ms}"

stop_at = time.time() + args.seconds
lock = threading.Lock()
stats = {"ok": 0, "err": 0}


def worker():
    while time.time() < stop_at:
        try:
            with urllib.request.urlopen(target, timeout=30) as resp:
                resp.read()
            with lock:
                stats["ok"] += 1
        except Exception:
            with lock:
                stats["err"] += 1
            time.sleep(0.5)


threads = [threading.Thread(target=worker, daemon=True) for _ in range(args.workers)]
for t in threads:
    t.start()

print(f"Hitting {target} with {args.workers} workers for {args.seconds}s (Ctrl+C to stop)")
last_ok = 0
try:
    while any(t.is_alive() for t in threads):
        time.sleep(5)
        with lock:
            ok, err = stats["ok"], stats["err"]
        print(f"{time.strftime('%H:%M:%S')}  ok={ok}  errors={err}  ~{(ok - last_ok) / 5:.1f} req/s")
        last_ok = ok
except KeyboardInterrupt:
    stop_at = 0
print("Done.")
```

### 3.1 Run it locally

```bash
python3 -m venv venv
source venv/bin/activate              # Windows: venv\Scripts\activate
pip install -r requirements.txt pytest
pytest -q                              # 4 passed
gunicorn --bind 127.0.0.1:5000 --workers 1 --threads 4 app:app
```

In another terminal:

```bash
curl http://127.0.0.1:5000/health
# {"host":"your-laptop","status":"ok"}

curl "http://127.0.0.1:5000/load?ms=300"
# {"host":"your-laptop","iterations":998894,"message":"burned some CPU","ms":300}

curl http://127.0.0.1:5000/metrics | grep http_requests_total
# http_requests_total{endpoint="/health",method="GET",status="200"} 1.0
# http_requests_total{endpoint="/load",method="GET",status="200"} 1.0
```

(On Windows PowerShell, use `curl.exe` instead of `curl`, which is an alias for something else, and `Select-String` instead of `grep`.)

### 3.2 Why one worker with four threads?

`prometheus_client` keeps its counters **in the memory of one process**. If gunicorn ran several worker processes, each would have its own separate counters, and each scrape would show whichever worker happened to answer, so the graphs would jump around. So we use **one worker with four threads** per pod, and get more capacity by running **more pods**, which is also the Kubernetes way. (Multi-process mode exists, but it needs shared files and extra setup that would only distract here.)

One consequence you will see later: because of Python's GIL, one pod can burn about **one CPU core** at most. We also cap the container at half a core in Kubernetes, so a busy pod is throttled at 0.5.

---

## 4. Build and push the Docker image

### 4.1 Dockerfile

**Dockerfile**

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

# Run as a normal user, not root
RUN useradd -m -u 10001 appuser
USER 10001

EXPOSE 5000
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "1", "--threads", "4", "app:app"]
```

**.dockerignore**

```
venv/
__pycache__/
tests/
.git/
k8s/
```

Line by line: start from a small official Python image; copy `requirements.txt` first so Docker caches the slow install step; copy the app; drop to an unprivileged user; document the port; start gunicorn.

### 4.2 Docker Hub repository

At <https://hub.docker.com> -> **Create repository**: name `load-api`, visibility **Public**. Public means the cluster can pull it with no credentials.

### 4.3 Build, test, push

```bash
docker login

docker build --platform linux/amd64 -t YOUR_DOCKERHUB_USER/load-api:v1 .

docker run --rm -p 5000:5000 YOUR_DOCKERHUB_USER/load-api:v1
# in another terminal:  curl http://127.0.0.1:5000/health      then Ctrl+C the container

docker push YOUR_DOCKERHUB_USER/load-api:v1
```

`--platform linux/amd64` matters if you build on an Apple Silicon Mac: DigitalOcean nodes are x86, and an ARM image would crash with `exec format error`.

Use a version tag (`v1`), not `latest`, so you always know which build is running and can roll back.

---

## 5. Create the Kubernetes cluster

### 5.1 Create it in the console

**DigitalOcean -> Kubernetes -> Create Kubernetes cluster:**

| Setting | Value | Why |
|---------|-------|-----|
| Region | The one closest to you (for example Bangalore BLR1) | Lower latency |
| Version | The recommended one | |
| Node pool type | **Basic** nodes | Cheapest |
| Node size | **2 vCPU / 4 GB** (the regular Basic plan; check the price shown on the page) | See the sizing note below |
| Number of nodes | **2** | One node can run it all, but two lets you see pods spread out and survive a node problem |
| Autoscale node pool | **Off** | We want a fixed, predictable bill |
| Cluster name | `load-demo` | |

Click **Create cluster** and wait until it shows as running (a few minutes).

> **Sizing note.** The smallest nodes (1 vCPU / 2 GB) do work for the first parts of this guide, but Kubernetes' own system pods take a good share of a small node, and Prometheus wants a few hundred MB. With 2 GB nodes you may see pods stuck in `Pending` when the autoscaler adds pods in section 11. If that happens, either add a node in the console (cluster -> Resources -> Nodes) or choose the 4 GB size from the start. Billing is per hour, so this is a few cents for an evening.

### 5.2 Connect `kubectl` to the cluster

On the cluster's **Overview** page click **Download Config File**. This is a *kubeconfig*: it holds the address and credentials of your cluster. Treat it like a password and never commit it.

Tell `kubectl` to use it:

```bash
# macOS / Linux / Git Bash
export KUBECONFIG=~/Downloads/load-demo-kubeconfig.yaml

# Windows PowerShell
$env:KUBECONFIG = "$HOME\Downloads\load-demo-kubeconfig.yaml"
```

(This applies only to the terminal you typed it in. Open a new terminal and you must set it again.)

Check the connection:

```bash
kubectl get nodes
# NAME               STATUS   ROLES    AGE   VERSION
# load-demo-pool-... Ready    <none>   3m    v1.3x.x
# load-demo-pool-... Ready    <none>   3m    v1.3x.x
```

Two nodes, both `Ready`: you are connected.

---

## 6. kubectl in ten minutes

`kubectl` is the command-line tool for talking to a cluster. Most commands have the same shape:

```
kubectl  VERB  RESOURCE  [NAME]  [FLAGS]
```

Try these now (they are all read-only):

```bash
kubectl get namespaces                          # the "folders" in the cluster
kubectl get pods --all-namespaces               # every pod, everywhere (system pods in kube-system)
kubectl get pods -n kube-system                 # -n = in this namespace
kubectl get nodes -o wide                       # -o wide = more columns (IPs, OS)
kubectl describe node NODE_NAME                 # long detail view, including how much CPU and memory is requested
kubectl top nodes                               # live CPU/memory use (needs metrics-server)
```

| Flag / idea | Meaning |
|-------------|---------|
| `-n NAME` | Work in namespace `NAME` (default is `default`). `-A` means all namespaces |
| `-o wide` / `-o yaml` | More columns / the full object as YAML |
| `-l app=load-api` | Select by **label** |
| `-w` | **Watch**: keep the command running and print changes (Ctrl+C to stop) |
| `kubectl apply -f FILE_OR_FOLDER` | "Make the cluster match this YAML." Safe to run again and again |
| `kubectl delete -f FILE` | Delete what the YAML describes |
| `kubectl describe` | Shows **Events** at the bottom, which is where the reason for most failures appears |
| `kubectl logs POD` | The container's output (`-f` to follow, `--tail=50` for the last 50 lines) |
| `kubectl port-forward` | Opens a tunnel from your laptop to a pod or service, so you can reach private things |

If `kubectl top nodes` says `error: Metrics API not available`, the cluster has no metrics-server. Install it (it also powers autoscaling in section 11):

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl get pods -n kube-system | grep metrics-server       # wait for Running, then retry kubectl top nodes
```

---

## 7. Deploy the API

### 7.1 Namespaces

**k8s/01-namespaces.yaml**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: demo
---
apiVersion: v1
kind: Namespace
metadata:
  name: monitoring
```

```bash
kubectl apply -f k8s/01-namespaces.yaml
kubectl get namespaces
```

### 7.2 Deployment

**k8s/app/deployment.yaml** (replace `YOUR_DOCKERHUB_USER`)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: load-api
  namespace: demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: load-api
  template:
    metadata:
      labels:
        app: load-api
      annotations:
        prometheus.io/scrape: "true"      # "please monitor me"
        prometheus.io/port: "5000"
        prometheus.io/path: /metrics
    spec:
      containers:
        - name: api
          image: YOUR_DOCKERHUB_USER/load-api:v1
          ports:
            - containerPort: 5000
          readinessProbe:                  # no traffic until this passes; removed from the Service if it fails
            httpGet:
              path: /health
              port: 5000
            periodSeconds: 5
            timeoutSeconds: 3
            failureThreshold: 3
          livenessProbe:                   # restart the container if it stays stuck
            httpGet:
              path: /health
              port: 5000
            initialDelaySeconds: 10
            periodSeconds: 10
            timeoutSeconds: 5
            failureThreshold: 6
          resources:
            requests:                      # what the scheduler reserves for this pod
              cpu: 100m                    # 100 millicores = 0.1 of a core
              memory: 64Mi
            limits:                        # the most it may use
              cpu: 500m                    # capped at half a core
              memory: 256Mi
```

Key points:

- **`annotations: prometheus.io/...`** are just labels on the pod. Our Prometheus config (next section) looks for them to discover what to scrape. Add them to any future app and it is monitored automatically.
- **Requests vs. limits.** `requests` are what the scheduler guarantees; `limits` are the ceiling. A container that hits its **CPU limit is throttled** (slowed down). One that hits its **memory limit is killed** (`OOMKilled`). The CPU limit of `500m` is why the CPU graph will flatten at 0.5 under load.
- **Generous probe timeouts.** Each pod handles only four requests at a time. When four `/load` calls are running, a fifth request (including `/health`) waits for a free thread. Short probe timeouts would make Kubernetes think a *busy* pod is *broken* and remove or restart it, making the overload worse. Under heavy load this is a real production trap, and you can watch it happen in section 10.

### 7.3 Service

**k8s/app/service.yaml**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: load-api
  namespace: demo
spec:
  type: LoadBalancer
  selector:
    app: load-api          # send traffic to pods carrying this label
  ports:
    - port: 80             # the load balancer listens on 80
      targetPort: 5000     # and forwards to the container's 5000
```

### 7.4 Apply and check

```bash
kubectl apply -f k8s/app/

kubectl get pods -n demo -o wide
# NAME                       READY   STATUS    RESTARTS   NODE
# load-api-7c9d8b6f5-abcde   1/1     Running   0          load-demo-pool-...
# load-api-7c9d8b6f5-fghij   1/1     Running   0          load-demo-pool-...

kubectl get svc -n demo -w
```

`READY 1/1` means the readiness probe passes. The Service's `EXTERNAL-IP` shows `<pending>` for one to three minutes while DigitalOcean creates a Load Balancer; when an IP appears, press Ctrl+C. (You can see the load balancer in the console under **Networking -> Load Balancers**.)

```bash
LB_IP=EXTERNAL_IP_FROM_ABOVE

curl http://$LB_IP/health
curl "http://$LB_IP/load?ms=300"
for i in 1 2 3 4 5 6; do curl -s http://$LB_IP/health; echo; done     # note the two different "host" values (pod names)
```

You now have a deployed API. Useful commands right away:

```bash
kubectl logs -n demo -l app=load-api --tail=20          # logs from the pods with this label
kubectl describe pod -n demo POD_NAME                    # events and probe status
kubectl top pods -n demo                                 # live CPU and memory per pod
```

---

## 8. Deploy Prometheus

### 8.1 Permissions (RBAC)

Prometheus must ask the Kubernetes API "which pods and nodes exist?", and read each node's container statistics. Pods have no such permission by default, so we give it an identity with exactly those rights.

**k8s/prometheus/rbac.yaml**

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: prometheus
  namespace: monitoring
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: prometheus
rules:
  - apiGroups: [""]
    resources: ["nodes", "nodes/metrics", "nodes/proxy", "pods", "services", "endpoints"]
    verbs: ["get", "list", "watch"]
  - nonResourceURLs: ["/metrics", "/metrics/cadvisor"]
    verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: prometheus
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: prometheus
subjects:
  - kind: ServiceAccount
    name: prometheus
    namespace: monitoring
```

The pieces: a **ServiceAccount** is the identity; a **ClusterRole** is a list of allowed actions (read-only here: `get`, `list`, `watch`); the **ClusterRoleBinding** attaches the role to the identity. Nothing here lets Prometheus change or delete anything.

### 8.2 Configuration

**k8s/prometheus/configmap.yaml**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-config
  namespace: monitoring
data:
  prometheus.yml: |
    global:
      scrape_interval: 15s
      evaluation_interval: 15s

    scrape_configs:
      # 1. Prometheus monitors itself
      - job_name: prometheus
        static_configs:
          - targets: ["localhost:9090"]

      # 2. Any pod with the annotation prometheus.io/scrape: "true"
      - job_name: kubernetes-pods
        kubernetes_sd_configs:
          - role: pod
        relabel_configs:
          - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
            action: keep
            regex: "true"
          - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
            action: replace
            target_label: __metrics_path__
            regex: (.+)
          - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
            action: replace
            regex: ([^:]+)(?::\d+)?;(\d+)
            replacement: $1:$2
            target_label: __address__
          - source_labels: [__meta_kubernetes_namespace]
            target_label: namespace
          - source_labels: [__meta_kubernetes_pod_name]
            target_label: pod
          - source_labels: [__meta_kubernetes_pod_label_app]
            target_label: app

      # 3. CPU and memory of every container, from each node's cAdvisor
      #    (reached through the Kubernetes API server's proxy)
      - job_name: cadvisor
        scheme: https
        tls_config:
          ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
        authorization:
          credentials_file: /var/run/secrets/kubernetes.io/serviceaccount/token
        kubernetes_sd_configs:
          - role: node
        relabel_configs:
          - target_label: __address__
            replacement: kubernetes.default.svc:443
          - source_labels: [__meta_kubernetes_node_name]
            regex: (.+)
            target_label: __metrics_path__
            replacement: /api/v1/nodes/$1/proxy/metrics/cadvisor
          - source_labels: [__meta_kubernetes_node_name]
            target_label: node
```

How to read it. A **job** is a group of targets to scrape, and **`relabel_configs`** are small rewrite rules applied to each discovered target:

| Job | What it does |
|-----|--------------|
| `kubernetes-pods` | Asks the API for **all pods**, **keeps** only those annotated `prometheus.io/scrape: "true"`, rewrites the address to `podIP:5000` and the path to `/metrics`, and copies the pod name, namespace and `app` label onto every metric as labels |
| `cadvisor` | **cAdvisor** is the part of each node that measures CPU and memory per container. We read it through the API server instead of connecting to each node directly, which needs no extra open ports |

The `$1` in the config is a regex capture, not a shell variable.

### 8.3 Deployment and Service

**k8s/prometheus/deployment.yaml**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prometheus
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: prometheus
  template:
    metadata:
      labels:
        app: prometheus
    spec:
      serviceAccountName: prometheus
      securityContext:
        runAsUser: 65534          # "nobody"
        runAsNonRoot: true
        fsGroup: 65534
      containers:
        - name: prometheus
          image: prom/prometheus:v2.55.1
          args:
            - --config.file=/etc/prometheus/prometheus.yml
            - --storage.tsdb.path=/prometheus
            - --storage.tsdb.retention.time=6h
          ports:
            - containerPort: 9090
          readinessProbe:
            httpGet:
              path: /-/ready
              port: 9090
          livenessProbe:
            httpGet:
              path: /-/healthy
              port: 9090
            initialDelaySeconds: 15
          resources:
            requests:
              cpu: 100m
              memory: 256Mi
            limits:
              memory: 512Mi
          volumeMounts:
            - name: config
              mountPath: /etc/prometheus
            - name: data
              mountPath: /prometheus
      volumes:
        - name: config
          configMap:
            name: prometheus-config
        - name: data
          emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: prometheus
  namespace: monitoring
spec:
  type: ClusterIP          # reachable only inside the cluster
  selector:
    app: prometheus
  ports:
    - port: 9090
      targetPort: 9090
```

Two deliberate shortcuts to keep this minimal: the data lives in an **`emptyDir`** (it disappears if the pod restarts, so you keep only what was recorded since then), and retention is **6 hours**. For permanent history you would use a PersistentVolumeClaim (a DigitalOcean block-storage volume), mentioned in section 14. The Service is `ClusterIP`, so Prometheus is **not** exposed to the internet; you reach it with `port-forward`.

### 8.4 Apply

```bash
kubectl apply -f k8s/prometheus/
kubectl get pods -n monitoring -w          # wait for prometheus-... 1/1 Running, then Ctrl+C
```

### 8.5 Look at it

Open a tunnel (leave this terminal running):

```bash
kubectl port-forward -n monitoring svc/prometheus 9090:9090
```

Browse to <http://localhost:9090/targets>. After about 30 seconds you should see:

| Job | Expected |
|-----|----------|
| `prometheus` | 1/1 up |
| `kubernetes-pods` | **2/2 up** (our two API pods) |
| `cadvisor` | 2/2 up (one per node) |

Then go to **Graph** (<http://localhost:9090/graph>) and try some PromQL. Generate a few requests first (`curl http://$LB_IP/load`).

| Query | Shows |
|-------|-------|
| `up` | 1 for every target that scraped fine, 0 if a scrape failed |
| `http_requests_total` | The raw counters, one series per pod/endpoint/status |
| `sum by (endpoint) (rate(http_requests_total[1m]))` | Requests per second for `/health` and `/load` |
| `histogram_quantile(0.95, sum by (le, endpoint) (rate(http_request_duration_seconds_bucket[1m])))` | The 95th-percentile latency: 95% of requests were faster than this |
| `sum by (pod) (rate(container_cpu_usage_seconds_total{namespace="demo",container="api"}[1m]))` | CPU cores used by each API pod |

Stop the tunnel with Ctrl+C when you are done.

---

## 9. Deploy Grafana

### 9.1 Admin password (Secret)

Create the Grafana login as a Kubernetes **Secret** from the command line, so the password is never written in a file you might commit:

```bash
kubectl create secret generic grafana-admin -n monitoring \
  --from-literal=admin-user=admin \
  --from-literal=admin-password='CHOOSE_A_STRONG_PASSWORD'
```

(Windows PowerShell: the same command works; keep the single quotes.)

### 9.2 Pre-configure Grafana with files

Instead of clicking through setup, we give Grafana three things as files: the data source, a "provider" that says where dashboards live, and the dashboard itself.

**k8s/grafana/datasources.yaml**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: grafana-datasources
  namespace: monitoring
data:
  datasources.yaml: |
    apiVersion: 1
    datasources:
      - name: Prometheus
        uid: prometheus
        type: prometheus
        access: proxy
        url: http://prometheus.monitoring.svc.cluster.local:9090
        isDefault: true
```

`prometheus.monitoring.svc.cluster.local` is the cluster-internal DNS name of the Prometheus Service (`service.namespace.svc.cluster.local`).

**k8s/grafana/dashboard-provider.yaml**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: grafana-dashboard-provider
  namespace: monitoring
data:
  provider.yaml: |
    apiVersion: 1
    providers:
      - name: default
        type: file
        disableDeletion: false
        updateIntervalSeconds: 30
        options:
          path: /var/lib/grafana/dashboards
```

**k8s/grafana/load-api.json** (the dashboard: six panels, each driven by one of the PromQL queries you just tried)

```json
{
  "uid": "load-api",
  "title": "Load API",
  "tags": [
    "demo"
  ],
  "timezone": "browser",
  "schemaVersion": 39,
  "version": 1,
  "refresh": "10s",
  "time": {
    "from": "now-15m",
    "to": "now"
  },
  "panels": [
    {
      "id": 1,
      "type": "timeseries",
      "title": "Requests per second, by endpoint",
      "datasource": {
        "type": "prometheus",
        "uid": "prometheus"
      },
      "gridPos": {
        "h": 8,
        "w": 12,
        "x": 0,
        "y": 0
      },
      "fieldConfig": {
        "defaults": {
          "unit": "reqps",
          "min": 0
        },
        "overrides": []
      },
      "options": {
        "legend": {
          "displayMode": "list",
          "placement": "bottom"
        },
        "tooltip": {
          "mode": "multi"
        }
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "prometheus",
            "uid": "prometheus"
          },
          "expr": "sum by (endpoint) (rate(http_requests_total[1m]))",
          "legendFormat": "{{endpoint}}"
        }
      ]
    },
    {
      "id": 2,
      "type": "timeseries",
      "title": "p95 latency, by endpoint",
      "datasource": {
        "type": "prometheus",
        "uid": "prometheus"
      },
      "gridPos": {
        "h": 8,
        "w": 12,
        "x": 12,
        "y": 0
      },
      "fieldConfig": {
        "defaults": {
          "unit": "s",
          "min": 0
        },
        "overrides": []
      },
      "options": {
        "legend": {
          "displayMode": "list",
          "placement": "bottom"
        },
        "tooltip": {
          "mode": "multi"
        }
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "prometheus",
            "uid": "prometheus"
          },
          "expr": "histogram_quantile(0.95, sum by (le, endpoint) (rate(http_request_duration_seconds_bucket[1m])))",
          "legendFormat": "{{endpoint}}"
        }
      ]
    },
    {
      "id": 3,
      "type": "timeseries",
      "title": "CPU used per pod (cores; the limit is 0.5)",
      "datasource": {
        "type": "prometheus",
        "uid": "prometheus"
      },
      "gridPos": {
        "h": 8,
        "w": 12,
        "x": 0,
        "y": 8
      },
      "fieldConfig": {
        "defaults": {
          "unit": "short",
          "min": 0
        },
        "overrides": []
      },
      "options": {
        "legend": {
          "displayMode": "list",
          "placement": "bottom"
        },
        "tooltip": {
          "mode": "multi"
        }
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "prometheus",
            "uid": "prometheus"
          },
          "expr": "sum by (pod) (rate(container_cpu_usage_seconds_total{namespace=\"demo\",container=\"api\"}[1m]))",
          "legendFormat": "{{pod}}"
        }
      ]
    },
    {
      "id": 4,
      "type": "timeseries",
      "title": "Memory used per pod",
      "datasource": {
        "type": "prometheus",
        "uid": "prometheus"
      },
      "gridPos": {
        "h": 8,
        "w": 12,
        "x": 12,
        "y": 8
      },
      "fieldConfig": {
        "defaults": {
          "unit": "bytes",
          "min": 0
        },
        "overrides": []
      },
      "options": {
        "legend": {
          "displayMode": "list",
          "placement": "bottom"
        },
        "tooltip": {
          "mode": "multi"
        }
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "prometheus",
            "uid": "prometheus"
          },
          "expr": "container_memory_working_set_bytes{namespace=\"demo\",container=\"api\"}",
          "legendFormat": "{{pod}}"
        }
      ]
    },
    {
      "id": 5,
      "type": "timeseries",
      "title": "Requests in flight (all pods)",
      "datasource": {
        "type": "prometheus",
        "uid": "prometheus"
      },
      "gridPos": {
        "h": 8,
        "w": 12,
        "x": 0,
        "y": 16
      },
      "fieldConfig": {
        "defaults": {
          "unit": "short",
          "min": 0
        },
        "overrides": []
      },
      "options": {
        "legend": {
          "displayMode": "list",
          "placement": "bottom"
        },
        "tooltip": {
          "mode": "multi"
        }
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "prometheus",
            "uid": "prometheus"
          },
          "expr": "sum(http_requests_in_flight)",
          "legendFormat": "in flight"
        }
      ]
    },
    {
      "id": 6,
      "type": "timeseries",
      "title": "Pods being scraped (up) and 5xx errors per second",
      "datasource": {
        "type": "prometheus",
        "uid": "prometheus"
      },
      "gridPos": {
        "h": 8,
        "w": 12,
        "x": 12,
        "y": 16
      },
      "fieldConfig": {
        "defaults": {
          "unit": "short",
          "min": 0
        },
        "overrides": []
      },
      "options": {
        "legend": {
          "displayMode": "list",
          "placement": "bottom"
        },
        "tooltip": {
          "mode": "multi"
        }
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "prometheus",
            "uid": "prometheus"
          },
          "expr": "count(up{job=\"kubernetes-pods\",app=\"load-api\"} == 1)",
          "legendFormat": "pods up"
        },
        {
          "refId": "B",
          "datasource": {
            "type": "prometheus",
            "uid": "prometheus"
          },
          "expr": "sum(rate(http_requests_total{status=~\"5..\"}[1m])) or vector(0)",
          "legendFormat": "5xx per second"
        }
      ]
    }
  ]
}
```

The six panels:

| Panel | What it tells you |
|-------|-------------------|
| Requests per second, by endpoint | Traffic volume on `/health` and `/load` |
| p95 latency, by endpoint | How slow the slowest 5% of requests are |
| CPU used per pod | Real CPU use against the 0.5-core limit |
| Memory used per pod | Memory use (the limit is 256 MiB) |
| Requests in flight | How many requests are being handled at this instant (max 4 per pod) |
| Pods up and 5xx errors per second | How many pods Prometheus can scrape, and server errors |

You don't have to write this file yourself, and you don't have to use it: it is just a dashboard saved as text, so Grafana can load it on startup. Section 9.6 shows how to build your own in the Grafana UI instead.

### 9.3 Deployment and Service

**k8s/grafana/deployment.yaml**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grafana
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: grafana
  template:
    metadata:
      labels:
        app: grafana
    spec:
      securityContext:
        runAsUser: 472           # the "grafana" user in the official image
        runAsNonRoot: true
        fsGroup: 472
      containers:
        - name: grafana
          image: grafana/grafana:11.3.0
          ports:
            - containerPort: 3000
          env:
            - name: GF_SECURITY_ADMIN_USER
              valueFrom:
                secretKeyRef:
                  name: grafana-admin
                  key: admin-user
            - name: GF_SECURITY_ADMIN_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: grafana-admin
                  key: admin-password
            - name: GF_USERS_ALLOW_SIGN_UP
              value: "false"
          readinessProbe:
            httpGet:
              path: /api/health
              port: 3000
          livenessProbe:
            httpGet:
              path: /api/health
              port: 3000
            initialDelaySeconds: 30
          resources:
            requests:
              cpu: 50m
              memory: 128Mi
            limits:
              memory: 384Mi
          volumeMounts:
            - name: datasources
              mountPath: /etc/grafana/provisioning/datasources
            - name: dashboard-provider
              mountPath: /etc/grafana/provisioning/dashboards
            - name: dashboards
              mountPath: /var/lib/grafana/dashboards
            - name: data
              mountPath: /var/lib/grafana
      volumes:
        - name: datasources
          configMap:
            name: grafana-datasources
        - name: dashboard-provider
          configMap:
            name: grafana-dashboard-provider
        - name: dashboards
          configMap:
            name: grafana-dashboards
        - name: data
          emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: grafana
  namespace: monitoring
spec:
  type: ClusterIP
  selector:
    app: grafana
  ports:
    - port: 3000
      targetPort: 3000
```

### 9.4 Apply

The dashboard JSON becomes a ConfigMap straight from the file:

```bash
kubectl create configmap grafana-dashboards -n monitoring \
  --from-file=load-api.json=k8s/grafana/load-api.json

kubectl apply -f k8s/grafana/datasources.yaml
kubectl apply -f k8s/grafana/dashboard-provider.yaml
kubectl apply -f k8s/grafana/deployment.yaml

kubectl get pods -n monitoring -w          # wait for grafana-... 1/1 Running
```

(In PowerShell, write the `--from-file` line on one line instead of using the `\` line continuation.)

### 9.5 Open Grafana

```bash
kubectl port-forward -n monitoring svc/grafana 3000:3000
```

Browse to <http://localhost:3000>, sign in as `admin` with your password, and open **Dashboards -> Load API**. You should see the six panels with the first data from the traffic you generated earlier. Also check **Connections -> Data sources -> Prometheus -> Save & test**, which should say it is working.

If you edit the dashboard JSON later, update the ConfigMap and Grafana picks it up within about a minute:

```bash
kubectl create configmap grafana-dashboards -n monitoring \
  --from-file=load-api.json=k8s/grafana/load-api.json \
  --dry-run=client -o yaml | kubectl apply -f -
```

Leave this port-forward running in one terminal for the next section.

### 9.6 Do I have to use `load-api.json`? (Building your own dashboard)

No. `load-api.json` is a dashboard saved as a file, so that Grafana comes up with the graphs already in place and the setup can be repeated exactly. I generated it with a small script. It is not something you must write or hard-code by hand. You have three alternatives.

| Option | How | Trade-off |
|--------|-----|-----------|
| **A. Build it in the Grafana UI** | Skip the `grafana-dashboards` ConfigMap and the dashboard-provider ConfigMap, and create panels by hand (steps below) | Quickest to learn. But Grafana's data is in an `emptyDir`, so the dashboard is **lost when the Grafana pod restarts** |
| **B. Build it in the UI, then export it** (the usual workflow) | Design the dashboard in the UI, export it as JSON, and keep that file in Git as `k8s/grafana/load-api.json` | Best of both: easy to design, and repeatable and safe afterwards |
| **C. Import a community dashboard** | Dashboards -> New -> Import, enter an ID from grafana.com | Many of these expect `kube-state-metrics` or `node-exporter`, which this minimal setup doesn't install, so some panels will say "No data" |

**Build a panel in the UI (options A and B)**

1. In Grafana: **Dashboards -> New -> New dashboard -> Add visualization**.
2. Choose the **Prometheus** data source.
3. In the query editor, switch the **Builder / Code** toggle to **Code** and paste a query, for example:

   ```
   sum by (endpoint) (rate(http_requests_total[1m]))
   ```

4. Under **Options**, set **Legend -> Custom** to `{{endpoint}}` so each line is named after its label.
5. In the right-hand panel set a **Title** (for example "Requests per second, by endpoint") and, under **Standard options**, a **Unit** (for example `requests/sec (rps)`).
6. Click **Back to dashboard**, repeat with the other queries from section 8.5 (CPU per pod, p95 latency, and so on), then click **Save dashboard** at the top right and give it a name.

**Export it so you can keep it (option B)**

1. Open the dashboard and click **Export -> Export as JSON**.
2. Leave **"Export the dashboard to use in another instance"** (the "export for sharing externally" switch) **turned off**. When it is on, Grafana replaces the data source with a placeholder variable, and file provisioning cannot fill that in.
3. Click **Save to file**, and save it as `k8s/grafana/load-api.json` (replacing mine).
4. In that file, set `"id": null` at the top level if it contains a number, so Grafana assigns its own.
5. Push it into the cluster with the update command from 9.5:

   ```bash
   kubectl create configmap grafana-dashboards -n monitoring \
     --from-file=load-api.json=k8s/grafana/load-api.json \
     --dry-run=client -o yaml | kubectl apply -f -
   ```

A dashboard loaded from a file is managed by that file. If you change it in the UI, Grafana won't let you save the change over the provisioned copy (it will offer to save a copy). To change a provisioned dashboard permanently, edit the JSON, or re-export it and update the ConfigMap.

**Which words in the JSON must match the rest of your setup**

If you rename any of these in your manifests, update the same text in the dashboard queries, otherwise the panels will show no data:

| Where it appears in the JSON | Must match |
|------------------------------|------------|
| `"uid": "prometheus"` on every data source reference | The `uid: prometheus` in `k8s/grafana/datasources.yaml` |
| `namespace="demo"` | The namespace the API is deployed in |
| `container="api"` | The container `name:` in `k8s/app/deployment.yaml` |
| `app="load-api"` | The pod label `app: load-api` (copied onto the metrics by the Prometheus `kubernetes-pods` job) |

---

## 10. Generate load and watch the graphs

Open **three terminals** (all with `KUBECONFIG` set):

| Terminal | Command | Purpose |
|----------|---------|---------|
| 1 | `kubectl port-forward -n monitoring svc/grafana 3000:3000` | Keeps Grafana reachable |
| 2 | `kubectl get pods -n demo -w` | Watch for restarts and new pods |
| 3 | The commands below | Create the load |

Keep the dashboard open at <http://localhost:3000> with the time range **Last 15 minutes** (it refreshes every 10 seconds).

### 10.1 Baseline, then a first load test

```bash
LB_IP=EXTERNAL_IP
python loadgen.py $LB_IP --workers 4 --seconds 120 --ms 300
```

Four clients, each looping on a 300 ms CPU burn. Expected after about 30 seconds:

| Panel | What you should see |
|-------|---------------------|
| Requests per second | `/load` at roughly 6 to 12 requests per second in total across both pods |
| CPU per pod | Each pod climbing toward about 0.5 cores |
| Requests in flight | About 4 across the two pods |
| p95 latency | `/load` near 0.3 to 0.5 s; `/health` stays tiny |

### 10.2 Overload it

```bash
python loadgen.py $LB_IP --workers 16 --seconds 180 --ms 300
```

Now there are 16 clients but only 8 request slots in total (2 pods × 4 threads), and each pod can burn at most half a core. What you will see:

| Observation | Why |
|-------------|-----|
| CPU per pod **flattens at 0.5** | That is the container's CPU limit: Kubernetes throttles anything above it |
| Requests per second **stops growing** | The pods are saturated: more clients don't mean more throughput |
| **p95 latency of `/load` climbs well above 0.3 s** (often several seconds) | Requests wait in line behind the busy threads, and throttling slows each one |
| Requests in flight **pinned at 8** | Every thread of both pods is occupied |
| `/health` latency rises too | It must wait for a free thread, which is why the probes have generous timeouts |

Read it from the command line as well:

```bash
kubectl top pods -n demo
# NAME                       CPU(cores)   MEMORY(bytes)
# load-api-7c9d8b6f5-abcde   498m         46Mi
# load-api-7c9d8b6f5-fghij   501m         45Mi
```

`498m` means 498 millicores: right up against the 500m limit. Windows PowerShell has no `watch`, so repeat it with: `while ($true) { kubectl top pods -n demo; Start-Sleep 5 }`.

### 10.3 Experiments worth doing

**Add capacity by hand.** While the overload test runs:

```bash
kubectl scale deployment load-api -n demo --replicas=4
```

Watch the new pods start in terminal 2, and then see requests per second rise and p95 latency fall as the extra pods take their share. This is horizontal scaling, and the next section automates it.

**Kill a pod.**

```bash
kubectl delete pod -n demo POD_NAME
```

The Deployment immediately starts a replacement. In Grafana, the "Pods up" line dips and recovers.

**See what Prometheus sees when a target dies.** Scale to zero and back:

```bash
kubectl scale deployment load-api -n demo --replicas=0
# wait 30 seconds, look at the dashboard and at http://localhost:9090/targets, then:
kubectl scale deployment load-api -n demo --replicas=2
```

---

## 11. Optional: autoscaling with an HPA

A **HorizontalPodAutoscaler** watches pod CPU and changes the replica count for you. It needs the metrics-server from section 6 (`kubectl top pods -n demo` must work).

**k8s/app/hpa.yaml**

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: load-api
  namespace: demo
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: load-api
  minReplicas: 2
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60        # 60% of the CPU *request* (100m), so 60m per pod
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 60    # wait a minute of calm before removing pods
```

Utilization is measured against the **request** (100m), not the limit, so a pod burning 300m shows as 300%. That makes this HPA very eager to scale, which is useful for a demo.

```bash
kubectl apply -f k8s/app/hpa.yaml
kubectl get hpa -n demo -w
# NAME       REFERENCE             TARGETS    MINPODS   MAXPODS   REPLICAS
# load-api   Deployment/load-api   3%/60%     2         5         2
```

In another terminal, start the overload test again:

```bash
python loadgen.py $LB_IP --workers 16 --seconds 240 --ms 300
```

Within a minute `TARGETS` jumps far above 60% and `REPLICAS` rises toward 5. In Grafana the "pods up" line steps up, per-pod CPU spreads over more lines, and p95 latency recovers. After the load stops, `REPLICAS` drops back to 2 after a few minutes.

If `TARGETS` shows `<unknown>/60%`, the metrics-server is missing (section 6) or was just installed and needs a minute.

> With an HPA in charge, remove the `replicas:` line from `deployment.yaml`, otherwise re-applying that file resets the count to 2.

---

## 12. Troubleshooting

Start with these three commands for any broken pod; the answer is usually in the last lines of `describe`:

```bash
kubectl get pods -n NAMESPACE
kubectl describe pod -n NAMESPACE POD_NAME      # read the Events at the bottom
kubectl logs -n NAMESPACE POD_NAME              # add --previous if it restarted
```

| Symptom | Likely cause and fix |
|---------|----------------------|
| `kubectl` says `connection refused` or asks about `localhost:8080` | `KUBECONFIG` isn't set in this terminal. Set it again (section 5.2) |
| `ImagePullBackOff` / `ErrImagePull` | Wrong image name or tag, or the Docker Hub repo is private. Check `kubectl describe pod` and the spelling of `YOUR_DOCKERHUB_USER/load-api:v1` |
| `exec format error` in logs | Image built for ARM. Rebuild with `--platform linux/amd64` and push a new tag |
| Pod `Pending` | Not enough CPU or memory on the nodes. `kubectl describe pod` says `Insufficient cpu/memory`. Add a node or use bigger nodes |
| `CrashLoopBackOff` | The container starts and exits. `kubectl logs POD --previous` shows why |
| `OOMKilled` (in `describe`, under Last State) | The container exceeded its memory limit. Raise the limit |
| Service `EXTERNAL-IP` stays `<pending>` | Wait up to 3 minutes. Then `kubectl describe svc -n demo load-api` and look at Networking -> Load Balancers in the console |
| Prometheus target `kubernetes-pods` shows 0 targets | The pod annotations are missing or misspelled (`prometheus.io/scrape: "true"` must be a quoted string), or the RBAC from 8.1 wasn't applied. Check `kubectl logs -n monitoring deploy/prometheus` |
| Prometheus target `cadvisor` is down | Test directly: `kubectl get --raw /api/v1/nodes/NODE_NAME/proxy/metrics/cadvisor \| head`. If that fails, the RBAC (`nodes/proxy`) is wrong |
| Grafana shows "No data" | The data source URL is wrong, or the panel's time range predates the data. In Prometheus, run the panel's query yourself. Check **Connections -> Data sources -> Save & test** |
| Grafana dashboard missing | `kubectl get configmap -n monitoring` must show `grafana-dashboards`. Check `kubectl logs -n monitoring deploy/grafana` for provisioning errors, and restart: `kubectl rollout restart deployment/grafana -n monitoring` |
| CPU panels are empty but request panels work | The cadvisor job is down, or the label filters don't match. In Prometheus, run `container_cpu_usage_seconds_total{namespace="demo"}` |
| After editing the Prometheus ConfigMap nothing changed | Config is read at start: `kubectl rollout restart deployment/prometheus -n monitoring` |
| Pods are restarted or removed during a load test | Probes timing out on busy pods (section 7.2). Increase `timeoutSeconds` and `failureThreshold` |
| `kubectl top` says `Metrics API not available` | Install the metrics-server (section 6) |

---

## 13. Cleanup

Nodes and the load balancer bill by the hour until deleted, so remove everything when you finish.

1. **Delete the apps, which also removes the load balancer.** Deleting the namespaces deletes everything inside them, including the `LoadBalancer` Service, and DigitalOcean then removes the cloud load balancer:

   ```bash
   kubectl delete namespace demo monitoring
   kubectl get namespaces                    # both should disappear after a minute
   ```

   The two ClusterRole objects are tiny and go away with the cluster. (To remove them explicitly: `kubectl delete clusterrole,clusterrolebinding prometheus`.)

2. **Delete the cluster.** Console -> Kubernetes -> `load-demo` -> **Settings -> Destroy**, and choose to delete associated resources if offered.

3. **Check nothing is left:** Console -> **Networking -> Load Balancers** and **Volumes** should both be empty. (We created no volumes, because all storage was `emptyDir`.)

4. **Housekeeping:** delete the downloaded kubeconfig file, and remove the Docker Hub image if you don't need it.

---

## 14. What to learn next

| Topic | What it adds |
|-------|--------------|
| **Persistent storage** | Give Prometheus and Grafana a PersistentVolumeClaim (a DigitalOcean block-storage volume), so history and dashboards survive restarts |
| **Alerts** | Prometheus alert rules plus Alertmanager (for example "p95 above 1 s for 5 minutes" sends a message) |
| **kube-prometheus-stack (Helm)** | The production-style bundle: Prometheus Operator, Alertmanager, node-exporter, kube-state-metrics and many ready dashboards, installed with one `helm install`. After this guide you will understand every piece it hides |
| **Ingress + HTTPS** | One load balancer for many services, with free certificates |
| **Resource right-sizing** | Use the graphs to choose realistic requests and limits |
| **Multi-process metrics** | Prometheus' multiprocess mode so a pod can run several gunicorn workers |
| **CI/CD** | GitHub Actions that build the image and run `kubectl set image` on each tag |

---

## Appendix: kubectl cheat sheet

| Goal | Command |
|------|---------|
| Which cluster am I talking to? | `kubectl config current-context` |
| List nodes | `kubectl get nodes -o wide` |
| List pods in a namespace | `kubectl get pods -n demo` |
| Pods with their labels | `kubectl get pods -n demo --show-labels` |
| Everything in a namespace | `kubectl get all -n demo` |
| Watch changes live | add `-w` to any `get` |
| Detail and events | `kubectl describe pod -n demo POD` |
| Logs (follow) | `kubectl logs -n demo POD -f` |
| Logs of a deployment's pods | `kubectl logs -n demo -l app=load-api --tail=50` |
| Previous (crashed) container logs | `kubectl logs -n demo POD --previous` |
| Shell inside a pod | `kubectl exec -it -n demo POD -- sh` |
| Tunnel to a service | `kubectl port-forward -n monitoring svc/grafana 3000:3000` |
| Apply files | `kubectl apply -f k8s/app/` |
| Delete what a file created | `kubectl delete -f k8s/app/` |
| Scale | `kubectl scale deployment load-api -n demo --replicas=4` |
| Change the image (rolling update) | `kubectl set image deployment/load-api api=YOUR_DOCKERHUB_USER/load-api:v2 -n demo` |
| Rollout progress / undo | `kubectl rollout status deployment/load-api -n demo` / `kubectl rollout undo deployment/load-api -n demo` |
| Restart a deployment | `kubectl rollout restart deployment/prometheus -n monitoring` |
| CPU and memory now | `kubectl top pods -n demo` and `kubectl top nodes` |
| Autoscaler state | `kubectl get hpa -n demo` |
| Show a Secret value (decoded) | `kubectl get secret grafana-admin -n monitoring -o jsonpath='{.data.admin-password}' \| base64 -d` |
| Delete a pod (it will be recreated) | `kubectl delete pod -n demo POD` |
| Delete a whole namespace | `kubectl delete namespace demo` |