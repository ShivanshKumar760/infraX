# Kubernetes Code Runner (Replit-style prototype)

A Flask API that runs each Python submission in its own **Kubernetes Job**, with a small web editor, Prometheus + Grafana monitoring, and RBAC on DigitalOcean Kubernetes (DOKS). **Pulumi (TypeScript) only creates the cluster**; everything inside it is plain YAML applied with `kubectl`.

> **No login or API key.** This is a learning prototype, so the app is private by default and you reach it with `kubectl port-forward`. If you make it public, anyone who finds it can run code on your cluster.

## 1. Architecture

```mermaid
flowchart LR
    B[Browser editor] -->|POST /execute| S[Service code-runner]
    S --> A[API pod: Flask + gunicorn]
    A -->|create / watch / delete Job<br/>read pod log| K[Kubernetes API]
    K --> J
    subgraph runner-jobs [namespace runner-jobs: no network]
        J[Job: one pod per submission]
    end
    P[Prometheus] -->|scrape :9100| A
    G[Grafana] --> P
```

| Namespace | Contents |
|---|---|
| `code-runner` | API Deployment, Services, ServiceAccount |
| `runner-jobs` | Short-lived Jobs that run user code, plus their guard rails |
| `monitoring` | Prometheus, Grafana, dashboard |

## 2. What happens on each run

1. The browser sends `{"code": "..."}` to `/execute`.
2. The API takes a slot (`MAX_CONCURRENT`, default 4). If none is free it returns 503.
3. It creates a Job. The code travels base64-encoded in an environment variable, because Kubernetes rewrites `$$` and `$(VAR)` inside env values.
4. Inside the pod, `runner_wrapper.py` runs your code with a 5 s timeout and resource limits, then prints one JSON line.
5. The API waits for the Job, reads that line from the pod log, deletes the Job and responds.

### Changes from your subprocess version

| Before | Now |
|---|---|
| `subprocess.run` inside the API | One Job (one pod) per submission |
| Code shared the API's filesystem, user and network | Separate container, random user ID, read-only filesystem, no network |
| `preexec_fn=apply_limits` in the API | Same limits applied by the wrapper in the pod, plus cgroup limits from Kubernetes |
| `MAX_CONCURRENT=2` | 4, backed by a namespace ResourceQuota |

The routes and response shapes are unchanged: `{stdout, stderr, exit_code}`, 408 on timeout, 503 when busy. New cases are 413 (code over 64 KB), 500 and 504 (the cluster failed or was too slow).

Expect a run to take a few seconds, since a pod has to be scheduled and started. The first run on each node is slower because it pulls the Python image.

## 3. Project layout

```text
code-runner/
├── app/
│   ├── app.py              # routes + metrics
│   ├── k8s_runner.py       # Job lifecycle
│   ├── runner_wrapper.py   # runs inside the Job pod
│   ├── templates/index.html
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .dockerignore
├── infra/                  # Pulumi: the cluster only
│   ├── Pulumi.yaml
│   ├── package.json
│   ├── tsconfig.json
│   └── index.ts
├── k8s/                    # everything that runs in the cluster
│   ├── kustomization.yaml
│   ├── 00-namespaces.yaml
│   ├── 10-rbac.yaml
│   ├── 20-sandbox.yaml
│   ├── 30-api.yaml
│   ├── 40-prometheus.yaml
│   └── 50-grafana.yaml
└── tests/test_api.py
```

## 4. The API

### `app/app.py`

```python
import logging
import os
import threading
import time

from flask import Flask, jsonify, render_template, request
from prometheus_client import Counter, Gauge, Histogram, start_http_server

from k8s_runner import Busy, InfraTimeout, K8sRunner

TIMEOUT_SECONDS = 5
MAX_CODE_BYTES = 64 * 1024
MAX_CONCURRENT = int(os.environ.get("MAX_CONCURRENT", "4"))

EXECUTIONS = Counter("runner_executions_total", "Submissions by outcome", ["status"])
DURATION = Histogram(
    "runner_execution_seconds", "Time from request to result",
    buckets=(0.5, 1, 2, 3, 5, 8, 13, 20, 30, 45),
)
IN_PROGRESS = Gauge("runner_in_progress", "Jobs currently being executed")
for _status in ("success", "error", "timeout", "oom", "busy", "internal_error"):
    EXECUTIONS.labels(_status)          # start every series at 0

log = logging.getLogger("api")


def create_app(runner=None):
    app = Flask(__name__)
    app.config["MAX_CONTENT_LENGTH"] = 100 * 1024
    runner = runner or K8sRunner()
    slots = threading.BoundedSemaphore(MAX_CONCURRENT)

    def busy():
        EXECUTIONS.labels("busy").inc()
        return jsonify(error="Server busy, retry shortly"), 503, {"Retry-After": "2"}

    @app.get("/")
    def health():
        return jsonify(status="ok", service="code-runner executor")

    @app.get("/home")
    def home():
        return render_template("index.html")

    @app.post("/execute")
    def execute():
        data = request.get_json(silent=True)
        code = data.get("code") if isinstance(data, dict) else None
        if not isinstance(code, str):
            return jsonify(error="Missing 'code' (string)"), 400
        try:
            too_big = len(code.encode()) > MAX_CODE_BYTES
        except UnicodeEncodeError:
            return jsonify(error="'code' is not valid UTF-8"), 400
        if too_big:
            return jsonify(error="Code is larger than 64 KB"), 413

        if not slots.acquire(blocking=False):
            return busy()
        started = time.monotonic()
        IN_PROGRESS.inc()
        try:
            result = runner.run(code)
        except Busy:
            return busy()
        except InfraTimeout:
            EXECUTIONS.labels("internal_error").inc()
            return jsonify(error="The runner pod did not finish in time, retry"), 504
        except Exception:
            log.exception("execution failed")
            EXECUTIONS.labels("internal_error").inc()
            return jsonify(error="Execution failed"), 500
        finally:
            IN_PROGRESS.dec()
            slots.release()
        DURATION.observe(time.monotonic() - started)

        if result.get("timed_out"):
            EXECUTIONS.labels("timeout").inc()
            return jsonify(error=f"Execution timed out after {TIMEOUT_SECONDS}s"), 408
        if result.get("oom"):
            EXECUTIONS.labels("oom").inc()
        else:
            EXECUTIONS.labels("success" if result["exit_code"] == 0 else "error").inc()
        return jsonify(stdout=result["stdout"], stderr=result["stderr"],
                       exit_code=result["exit_code"])

    return app


def wsgi():
    """Gunicorn entry point: 'app:wsgi()'."""
    logging.basicConfig(level=logging.INFO)
    start_http_server(int(os.environ.get("METRICS_PORT", "9100")))   # separate, private port
    return create_app()
```

### `app/k8s_runner.py`

```python
"""Creates one Kubernetes Job per submission, waits for it, returns the result."""
import base64
import json
import logging
import os
import secrets
import time
from pathlib import Path

from kubernetes import client, config
from kubernetes.client.rest import ApiException

NAMESPACE = os.environ.get("RUNNER_NAMESPACE", "runner-jobs")
IMAGE = os.environ.get("RUNNER_IMAGE", "python:3.12-slim")
DEADLINE = int(os.environ.get("JOB_DEADLINE_SECONDS", "30"))   # includes scheduling + image pull
WRAPPER = (Path(__file__).parent / "runner_wrapper.py").read_text()

log = logging.getLogger("runner")


class Busy(Exception):
    """The cluster refused the Job (namespace quota reached)."""


class InfraTimeout(Exception):
    """The Job never finished: slow scheduling or image pull."""


class K8sRunner:
    def __init__(self, batch=None, core=None):
        if batch is None or core is None:
            try:
                config.load_incluster_config()      # inside the cluster: ServiceAccount token
            except config.ConfigException:
                config.load_kube_config()           # on your laptop: ~/.kube/config
        self.batch = batch or client.BatchV1Api()
        self.core = core or client.CoreV1Api()

    def build_job(self, name, code):
        # base64 because Kubernetes rewrites "$$" and "$(VAR)" inside env values
        encoded = base64.b64encode(code.encode()).decode()
        uid = 10000 + secrets.randbelow(50000)      # own UID, so the process limit is per job

        container = client.V1Container(
            name="runner",
            image=IMAGE,
            command=["python3", "-I", "-c", WRAPPER],
            env=[client.V1EnvVar(name="CODE_B64", value=encoded)],
            resources=client.V1ResourceRequirements(
                requests={"cpu": "100m", "memory": "64Mi"},
                limits={"cpu": "500m", "memory": "128Mi", "ephemeral-storage": "64Mi"},
            ),
            security_context=client.V1SecurityContext(
                allow_privilege_escalation=False,
                read_only_root_filesystem=True,
                capabilities=client.V1Capabilities(drop=["ALL"]),
            ),
            volume_mounts=[client.V1VolumeMount(name="tmp", mount_path="/tmp")],
        )
        pod = client.V1PodSpec(
            restart_policy="Never",
            automount_service_account_token=False,   # user code gets no API credentials
            enable_service_links=False,              # no service addresses in env vars
            security_context=client.V1PodSecurityContext(
                run_as_non_root=True, run_as_user=uid, run_as_group=uid,
                seccomp_profile=client.V1SeccompProfile(type="RuntimeDefault"),
            ),
            containers=[container],
            volumes=[client.V1Volume(
                name="tmp",
                empty_dir=client.V1EmptyDirVolumeSource(size_limit="16Mi"),
            )],
        )
        return client.V1Job(
            metadata=client.V1ObjectMeta(name=name, labels={"app": "code-run"}),
            spec=client.V1JobSpec(
                backoff_limit=0,                     # never re-run user code
                active_deadline_seconds=DEADLINE,
                ttl_seconds_after_finished=60,       # safety net if the API dies before cleanup
                template=client.V1PodTemplateSpec(
                    metadata=client.V1ObjectMeta(labels={"app": "code-run"}),
                    spec=pod,
                ),
            ),
        )

    def run(self, code):
        name = f"run-{secrets.token_hex(6)}"
        try:
            self.batch.create_namespaced_job(NAMESPACE, self.build_job(name, code))
        except ApiException as e:
            if e.status == 429 or (e.status == 403 and "exceeded quota" in str(e.body)):
                raise Busy() from e
            raise
        try:
            succeeded = self._wait(name)
            return self._collect(name, succeeded)
        finally:
            self._delete(name)

    def _wait(self, name):
        give_up = time.monotonic() + DEADLINE + 5
        while time.monotonic() < give_up:
            status = self.batch.read_namespaced_job(name, NAMESPACE).status
            if status.succeeded:
                return True
            conditions = status.conditions or []
            if any(c.reason == "DeadlineExceeded" for c in conditions):
                raise InfraTimeout()
            if status.failed or any(c.type == "Failed" and c.status == "True" for c in conditions):
                return False
            time.sleep(0.25)
        raise InfraTimeout()

    def _collect(self, name, succeeded):
        pods = self.core.list_namespaced_pod(NAMESPACE, label_selector=f"job-name={name}").items
        if not pods:
            raise RuntimeError(f"no pod found for job {name}")
        pod = pods[0]

        if not succeeded:
            statuses = pod.status.container_statuses or []
            ended = statuses[0].state.terminated if statuses else None
            if ended and ended.reason == "OOMKilled":
                return {"stdout": "", "stderr": "Memory limit exceeded", "exit_code": 137,
                        "timed_out": False, "oom": True}
            reason = (ended.reason if ended else None) or pod.status.reason or "unknown"
            raise RuntimeError(f"runner pod failed: {reason}")

        # _preload_content=False gives the raw bytes. Otherwise the client may
        # "helpfully" turn a JSON log line into a Python dict string.
        raw = self.core.read_namespaced_pod_log(
            pod.metadata.name, NAMESPACE, tail_lines=1, _preload_content=False
        )
        return json.loads(raw.data.decode("utf-8", "replace").strip())

    def _delete(self, name):
        try:
            self.batch.delete_namespaced_job(name, NAMESPACE, propagation_policy="Background")
        except ApiException as e:
            if e.status != 404:
                log.warning("could not delete job %s: %s", name, e.reason)
```

### `app/runner_wrapper.py`

```python
"""Runs inside the Job pod. Executes the submitted code and prints one JSON line."""
import base64
import json
import os
import resource
import signal
import subprocess

TIMEOUT = 5                       # wall clock seconds
CPU_LIMIT = 5                     # CPU seconds
MEMORY = 100 * 1024 * 1024        # address space per process
MAX_FILE = 1024 * 1024            # largest file the code may write
MAX_OUTPUT = 64 * 1024            # returned per stream
MAX_PROCESSES = 64


def apply_limits():
    resource.setrlimit(resource.RLIMIT_CPU, (CPU_LIMIT, CPU_LIMIT + 1))
    resource.setrlimit(resource.RLIMIT_AS, (MEMORY, MEMORY))
    resource.setrlimit(resource.RLIMIT_NPROC, (MAX_PROCESSES, MAX_PROCESSES))
    resource.setrlimit(resource.RLIMIT_FSIZE, (MAX_FILE, MAX_FILE))


def read_capped(path):
    try:
        with open(path, "rb") as f:
            data = f.read(MAX_OUTPUT + 1)
    except OSError:
        return ""
    text = data[:MAX_OUTPUT].decode("utf-8", "replace")
    return text + "\n[output truncated]" if len(data) > MAX_OUTPUT else text


def main():
    with open("/tmp/script.py", "wb") as f:
        f.write(base64.b64decode(os.environ["CODE_B64"]))

    timed_out = False
    with open("/tmp/stdout", "wb") as out, open("/tmp/stderr", "wb") as err:
        child = subprocess.Popen(
            ["python3", "-I", "/tmp/script.py"],
            stdin=subprocess.DEVNULL, stdout=out, stderr=err, cwd="/tmp",
            env={"PATH": os.environ.get("PATH", "")},
            preexec_fn=apply_limits, start_new_session=True,
        )
        try:
            child.wait(timeout=TIMEOUT)
        except subprocess.TimeoutExpired:
            timed_out = True
        try:
            os.killpg(child.pid, signal.SIGKILL)   # also kills leftover children
        except ProcessLookupError:
            pass
        child.wait()

    result = {
        "stdout": read_capped("/tmp/stdout"),
        "stderr": read_capped("/tmp/stderr"),
        "exit_code": child.returncode,
        "timed_out": timed_out,
    }
    # Leading newline: our JSON is always the last line of the pod log.
    print("\n" + json.dumps(result), flush=True)


main()
```

### `app/requirements.txt`

```text
flask>=3.0,<4
gunicorn>=23
kubernetes>=31
prometheus-client>=0.21
```

### `app/Dockerfile`

```dockerfile
FROM python:3.12-slim
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
USER 10001
EXPOSE 8000 9100
# 1 worker + many threads: the concurrency limit and the metrics live in one process
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "1", "--threads", "16", "--timeout", "60", "--worker-tmp-dir", "/tmp", "app:wsgi()"]
```

`app/.dockerignore`:

```text
__pycache__
*.pyc
.venv
```

## 5. Frontend

Plain HTML and JavaScript served by Flask at `/home`. Tab indents, Ctrl/Cmd + Enter runs. Output is written with `textContent`, so a program that prints HTML cannot inject it into the page.

### `app/templates/index.html`

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Code Runner</title>
  <style>
    body { margin: 0; padding: 24px; background: #0f1117; color: #e6e6e6; font-family: system-ui, sans-serif; }
    main { max-width: 860px; margin: auto; }
    textarea, pre { box-sizing: border-box; width: 100%; font: 14px/1.5 ui-monospace, Menlo, monospace;
      background: #171a23; color: inherit; border: 1px solid #2b3040; border-radius: 8px; padding: 12px; }
    textarea { height: 340px; resize: vertical; tab-size: 4; }
    pre { min-height: 120px; white-space: pre-wrap; word-break: break-word; }
    button { background: #3b82f6; color: #fff; border: 0; border-radius: 6px; padding: 9px 22px; cursor: pointer; }
    button:disabled { opacity: .5; cursor: wait; }
    #status { margin-left: 12px; color: #9aa3b2; }
    .err { color: #ff8a8a; }
  </style>
</head>
<body>
<main>
  <h1>Python code runner</h1>
  <textarea id="code" spellcheck="false">print("Hello from a Kubernetes Job!")
for i in range(3):
    print(i)
</textarea>
  <p><button id="run">Run</button><span id="status">Ctrl/Cmd + Enter</span></p>
  <pre id="stdout"></pre>
  <pre id="stderr" class="err" hidden></pre>
</main>
<script>
  const $ = (id) => document.getElementById(id);
  const code = $("code"), button = $("run");

  async function run() {
    if (button.disabled) return;
    button.disabled = true;
    $("status").textContent = "Running...";
    $("stdout").textContent = "";
    $("stderr").hidden = true;
    const started = performance.now();
    try {
      const res = await fetch("/execute", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ code: code.value }),
      });
      const data = await res.json();
      const seconds = ((performance.now() - started) / 1000).toFixed(1);
      // textContent, never innerHTML: program output must not become HTML
      $("stdout").textContent = data.stdout || "";
      const error = data.error || data.stderr;
      if (error) { $("stderr").textContent = error; $("stderr").hidden = false; }
      $("status").textContent = res.ok ? `exit code ${data.exit_code}, ${seconds}s` : `HTTP ${res.status}, ${seconds}s`;
    } catch (e) {
      $("status").textContent = "Request failed: " + e.message;
    } finally {
      button.disabled = false;
    }
  }

  button.addEventListener("click", run);
  code.addEventListener("keydown", (e) => {
    if (e.key === "Enter" && (e.ctrlKey || e.metaKey)) { e.preventDefault(); run(); }
    else if (e.key === "Tab" && !e.shiftKey) {
      e.preventDefault();
      code.setRangeText("    ", code.selectionStart, code.selectionEnd, "end");
    }
  });
</script>
</body>
</html>
```

## 6. Isolation and RBAC

### RBAC

The API pod runs as ServiceAccount `code-runner-api` (in `code-runner`). A **Role in `runner-jobs`** is bound to it:

| Resource | Verbs | Why |
|---|---|---|
| `jobs` | create, get, delete | start, poll and clean up |
| `pods` | list | find the Job's pod |
| `pods/log` | get | read the result |

It cannot create pods directly, read Secrets, or do anything outside that namespace. Job pods get **no token at all** (`automountServiceAccountToken: false`).

### Guard rails on user code

| Control | Stops |
|---|---|
| NetworkPolicy deny-all | network calls in or out, including to the cloud metadata address |
| Pod Security `restricted` | privileged pods and running as root |
| Read-only root filesystem, 16 Mi `/tmp` | tampering and filling the disk |
| CPU / memory limits, LimitRange | hogging a node |
| ResourceQuota | too many pods at once |
| 5 s timeout, `activeDeadlineSeconds: 30` | endless loops and stuck Jobs |
| `ttlSecondsAfterFinished: 60` | leftovers if the API crashes mid-run |

> **Containers are not a hard security boundary.** Pods share the node's Linux kernel, so a kernel exploit could escape. Before running code from strangers, add a sandbox runtime such as gVisor or Kata (or use microVMs) on a separate node pool.

## 7. Cluster with Pulumi

This is all Pulumi does: one DOKS cluster with two nodes.

### `infra/Pulumi.yaml`

```yaml
name: code-runner
runtime: nodejs
description: DigitalOcean Kubernetes cluster for the code runner
```

### `infra/package.json`

```json
{
  "name": "code-runner-infra",
  "private": true,
  "main": "index.ts",
  "dependencies": {
    "@pulumi/digitalocean": "^4.90.0",
    "@pulumi/pulumi": "^3.283.0"
  },
  "devDependencies": {
    "@types/node": "^22",
    "typescript": "^5.9.3"
  }
}
```

### `infra/tsconfig.json`

```json
{
  "compilerOptions": {
    "strict": true,
    "target": "es2022",
    "module": "commonjs",
    "moduleResolution": "node",
    "outDir": "bin",
    "esModuleInterop": true,
    "skipLibCheck": true
  },
  "files": ["index.ts"]
}
```

### `infra/index.ts`

```typescript
import * as pulumi from "@pulumi/pulumi";
import * as digitalocean from "@pulumi/digitalocean";

// Pulumi only creates the cluster. Everything inside it is applied from k8s/*.yaml.
const cfg = new pulumi.Config();
const region = cfg.get("region") ?? "blr1";
const nodeSize = cfg.get("nodeSize") ?? "s-2vcpu-4gb";
const nodeCount = cfg.getNumber("nodeCount") ?? 2;

const cluster = new digitalocean.KubernetesCluster(
    "cluster",
    {
        name: "code-runner",
        region,
        version: digitalocean.getKubernetesVersionsOutput().latestVersion,
        nodePool: { name: "default", size: nodeSize, nodeCount },
    },
    { ignoreChanges: ["version"] }, // do not upgrade just because a newer version appeared
);

export const clusterName = cluster.name;
```

## 8. Kubernetes manifests

`kubectl apply -k k8s/` applies them all. `-k` uses Kustomize (built into kubectl) so the image name and tag live in one place.

### `k8s/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - 00-namespaces.yaml
  - 10-rbac.yaml
  - 20-sandbox.yaml
  - 30-api.yaml
  - 40-prometheus.yaml
  - 50-grafana.yaml
images:
  - name: code-runner-api
    newName: registry.digitalocean.com/YOUR_REGISTRY/code-runner-api   # <-- edit this
    newTag: v1                                                         # <-- bump on each release
```

### `k8s/00-namespaces.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: code-runner
  labels:
    pod-security.kubernetes.io/enforce: restricted
---
apiVersion: v1
kind: Namespace
metadata:
  name: runner-jobs          # user code runs here and nowhere else
  labels:
    pod-security.kubernetes.io/enforce: restricted
---
apiVersion: v1
kind: Namespace
metadata:
  name: monitoring
```

### `k8s/10-rbac.yaml`

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: code-runner-api
  namespace: code-runner
imagePullSecrets:
  - name: do-registry        # created with doctl, see the deploy steps
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: job-runner
  namespace: runner-jobs     # permissions apply only inside this namespace
rules:
  - apiGroups: ["batch"]
    resources: ["jobs"]
    verbs: ["create", "get", "delete"]
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["list"]
  - apiGroups: [""]
    resources: ["pods/log"]
    verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: job-runner
  namespace: runner-jobs
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: job-runner
subjects:
  - kind: ServiceAccount
    name: code-runner-api
    namespace: code-runner
```

### `k8s/20-sandbox.yaml`

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
  namespace: runner-jobs
spec:
  podSelector: {}            # every pod in the namespace
  policyTypes: ["Ingress", "Egress"]   # no rules listed = nothing allowed
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: jobs-quota
  namespace: runner-jobs
spec:
  hard:
    pods: "10"
    count/jobs.batch: "20"
    requests.cpu: "1"
    requests.memory: 1Gi
    limits.cpu: "5"
    limits.memory: 1536Mi
---
apiVersion: v1
kind: LimitRange
metadata:
  name: jobs-limits
  namespace: runner-jobs
spec:
  limits:
    - type: Container
      defaultRequest: { cpu: 100m, memory: 64Mi }
      default: { cpu: 500m, memory: 128Mi }
      max: { cpu: 500m, memory: 128Mi }
```

### `k8s/30-api.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: code-runner-api
  namespace: code-runner
spec:
  replicas: 1                # the in-process concurrency limit is per replica
  selector:
    matchLabels: { app: code-runner-api }
  template:
    metadata:
      labels: { app: code-runner-api }
    spec:
      serviceAccountName: code-runner-api
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        seccompProfile: { type: RuntimeDefault }
      containers:
        - name: api
          image: code-runner-api     # real name and tag come from kustomization.yaml
          ports:
            - { name: http, containerPort: 8000 }
            - { name: metrics, containerPort: 9100 }
          env:
            - { name: RUNNER_NAMESPACE, value: runner-jobs }
            - { name: RUNNER_IMAGE, value: "python:3.12-slim" }
            - { name: MAX_CONCURRENT, value: "4" }
            - { name: METRICS_PORT, value: "9100" }
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits: { cpu: 500m, memory: 256Mi }
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
          volumeMounts:
            - { name: tmp, mountPath: /tmp }
          readinessProbe:
            httpGet: { path: /, port: http }
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /, port: http }
            initialDelaySeconds: 10
      volumes:
        - name: tmp
          emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: code-runner
  namespace: code-runner
spec:
  type: ClusterIP            # LoadBalancer makes it public: anyone could then run code
  selector: { app: code-runner-api }
  ports:
    - { name: http, port: 80, targetPort: http }
---
apiVersion: v1
kind: Service
metadata:
  name: code-runner-metrics  # separate, so metrics are never public
  namespace: code-runner
spec:
  selector: { app: code-runner-api }
  ports:
    - { name: metrics, port: 9100, targetPort: metrics }
```

### `k8s/40-prometheus.yaml`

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
    scrape_configs:
      - job_name: code-runner
        static_configs:
          - targets: ["code-runner-metrics.code-runner.svc:9100"]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prometheus
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels: { app: prometheus }
  template:
    metadata:
      labels: { app: prometheus }
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534
        fsGroup: 65534
      containers:
        - name: prometheus
          image: prom/prometheus:v3.5.0
          args:
            - --config.file=/etc/prometheus/prometheus.yml
            - --storage.tsdb.path=/prometheus
            - --storage.tsdb.retention.time=3d
          ports:
            - { name: http, containerPort: 9090 }
          resources:
            requests: { cpu: 100m, memory: 256Mi }
            limits: { cpu: 500m, memory: 512Mi }
          volumeMounts:
            - { name: config, mountPath: /etc/prometheus }
            - { name: data, mountPath: /prometheus }
          readinessProbe:
            httpGet: { path: /-/ready, port: http }
      volumes:
        - name: config
          configMap: { name: prometheus-config }
        - name: data
          emptyDir: {}       # history is lost if the pod restarts
---
apiVersion: v1
kind: Service
metadata:
  name: prometheus
  namespace: monitoring
spec:
  selector: { app: prometheus }
  ports:
    - { name: http, port: 9090, targetPort: http }
```

### `k8s/50-grafana.yaml`

```yaml
# The admin password Secret (grafana-admin) is created with kubectl so it never lands in git.
apiVersion: v1
kind: ConfigMap
metadata:
  name: grafana-provisioning
  namespace: monitoring
data:
  datasource.yaml: |
    apiVersion: 1
    datasources:
      - name: Prometheus
        uid: prometheus
        type: prometheus
        access: proxy
        url: http://prometheus:9090
        isDefault: true
  dashboards.yaml: |
    apiVersion: 1
    providers:
      - name: default
        type: file
        options:
          path: /var/lib/grafana/dashboards
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: grafana-dashboards
  namespace: monitoring
data:
  code-runner.json: |
    {
      "title": "Code Runner",
      "uid": "code-runner",
      "refresh": "10s",
      "time": {
        "from": "now-1h",
        "to": "now"
      },
      "panels": [
        {
          "id": 1,
          "type": "timeseries",
          "title": "Executions per second by status",
          "datasource": {
            "type": "prometheus",
            "uid": "prometheus"
          },
          "gridPos": {
            "x": 0,
            "y": 0,
            "w": 12,
            "h": 8
          },
          "targets": [
            {
              "refId": "A",
              "expr": "sum by (status) (rate(runner_executions_total[5m]))",
              "legendFormat": "{{status}}"
            }
          ]
        },
        {
          "id": 2,
          "type": "timeseries",
          "title": "Latency p50 / p95",
          "datasource": {
            "type": "prometheus",
            "uid": "prometheus"
          },
          "gridPos": {
            "x": 12,
            "y": 0,
            "w": 12,
            "h": 8
          },
          "targets": [
            {
              "refId": "A",
              "expr": "histogram_quantile(0.5, sum by (le) (rate(runner_execution_seconds_bucket[5m])))",
              "legendFormat": "p50"
            },
            {
              "refId": "B",
              "expr": "histogram_quantile(0.95, sum by (le) (rate(runner_execution_seconds_bucket[5m])))",
              "legendFormat": "p95"
            }
          ],
          "fieldConfig": {
            "defaults": {
              "unit": "s"
            },
            "overrides": []
          }
        },
        {
          "id": 3,
          "type": "stat",
          "title": "Jobs running now",
          "datasource": {
            "type": "prometheus",
            "uid": "prometheus"
          },
          "gridPos": {
            "x": 0,
            "y": 8,
            "w": 6,
            "h": 6
          },
          "targets": [
            {
              "refId": "A",
              "expr": "sum(runner_in_progress)",
              "legendFormat": "jobs"
            }
          ]
        },
        {
          "id": 4,
          "type": "stat",
          "title": "Rejected as busy (1h)",
          "datasource": {
            "type": "prometheus",
            "uid": "prometheus"
          },
          "gridPos": {
            "x": 6,
            "y": 8,
            "w": 6,
            "h": 6
          },
          "targets": [
            {
              "refId": "A",
              "expr": "sum(increase(runner_executions_total{status=\"busy\"}[1h]))",
              "legendFormat": "busy"
            }
          ]
        },
        {
          "id": 5,
          "type": "timeseries",
          "title": "API memory",
          "datasource": {
            "type": "prometheus",
            "uid": "prometheus"
          },
          "gridPos": {
            "x": 12,
            "y": 8,
            "w": 12,
            "h": 6
          },
          "targets": [
            {
              "refId": "A",
              "expr": "process_resident_memory_bytes{job=\"code-runner\"}",
              "legendFormat": "api"
            }
          ],
          "fieldConfig": {
            "defaults": {
              "unit": "bytes"
            },
            "overrides": []
          }
        }
      ]
    }
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grafana
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels: { app: grafana }
  template:
    metadata:
      labels: { app: grafana }
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 472
        fsGroup: 472
      containers:
        - name: grafana
          image: grafana/grafana:12.1.0
          ports:
            - { name: http, containerPort: 3000 }
          env:
            - name: GF_SECURITY_ADMIN_PASSWORD
              valueFrom:
                secretKeyRef: { name: grafana-admin, key: password }
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits: { cpu: 500m, memory: 512Mi }
          volumeMounts:
            - { name: provisioning, mountPath: /etc/grafana/provisioning/datasources/datasource.yaml, subPath: datasource.yaml }
            - { name: provisioning, mountPath: /etc/grafana/provisioning/dashboards/dashboards.yaml, subPath: dashboards.yaml }
            - { name: dashboards, mountPath: /var/lib/grafana/dashboards }
          readinessProbe:
            httpGet: { path: /api/health, port: http }
      volumes:
        - name: provisioning
          configMap: { name: grafana-provisioning }
        - name: dashboards
          configMap: { name: grafana-dashboards }
---
apiVersion: v1
kind: Service
metadata:
  name: grafana
  namespace: monitoring
spec:
  selector: { app: grafana }
  ports:
    - { name: http, port: 3000, targetPort: http }
```

## 9. Deploy

### 9.1 Tools (macOS)

```bash
brew install node pulumi doctl kubectl
# also install Docker Desktop and start it
```

Create a DigitalOcean API token with read and write access:

```bash
export DIGITALOCEAN_TOKEN=dop_v1_xxxxx
doctl auth init -t "$DIGITALOCEAN_TOKEN"
```

### 9.2 Create the cluster

```bash
cd code-runner/infra
npm install
pulumi login            # or: pulumi login --local  (state on your laptop)
pulumi stack init dev
pulumi up

doctl kubernetes cluster kubeconfig save "$(pulumi stack output clusterName)"
kubectl get nodes       # wait for 2 Ready nodes
cd ..
```

Optional settings: `pulumi config set region blr1`, `nodeSize s-2vcpu-4gb`, `nodeCount 2`.

### 9.3 Build and push the image

```bash
export REG=shiv-code-runner-123        # must be globally unique
doctl registry create $REG --subscription-tier starter
# already have a registry? skip the line above and set REG to its name

doctl registry login
docker build --platform linux/amd64 -t registry.digitalocean.com/$REG/code-runner-api:v1 app
docker push registry.digitalocean.com/$REG/code-runner-api:v1
```

`--platform linux/amd64` matters on an Apple Silicon Mac. The free Starter registry holds only one repository.

Now edit `newName` in `k8s/kustomization.yaml`, replacing `YOUR_REGISTRY` with your registry name.

### 9.4 Create the namespaces and the two Secrets

Secrets are created by command so they never end up in git.

```bash
kubectl apply -f k8s/00-namespaces.yaml

# lets the API's ServiceAccount pull the private image
doctl registry kubernetes-manifest $REG --name do-registry --namespace code-runner | kubectl apply -f -

kubectl create secret generic grafana-admin -n monitoring \
  --from-literal=password='choose-a-strong-one'
```

### 9.5 Deploy everything

```bash
kubectl apply -k k8s/
kubectl rollout status deploy/code-runner-api -n code-runner
kubectl get pods -n monitoring
kubectl port-forward -n code-runner svc/code-runner 8080:80
```

Open <http://localhost:8080/home>.

### 9.6 Ship a code change

```bash
docker build --platform linux/amd64 -t registry.digitalocean.com/$REG/code-runner-api:v2 app
docker push registry.digitalocean.com/$REG/code-runner-api:v2
# set newTag: v2 in k8s/kustomization.yaml
kubectl apply -k k8s/
kubectl rollout undo deploy/code-runner-api -n code-runner   # if v2 is broken
```

If you change only a Prometheus or Grafana ConfigMap, apply it and then run `kubectl rollout restart deploy/prometheus deploy/grafana -n monitoring`.

## 10. Test it

```bash
curl -s localhost:8080/execute -H 'Content-Type: application/json' \
  -d '{"code":"print(6*7)"}'
```

Paste these into the editor:

| Code | Expected |
|---|---|
| `while True: pass` | 408 timeout |
| `x = bytearray(500*1024*1024)` | `MemoryError` |
| `import urllib.request; urllib.request.urlopen("http://1.1.1.1", timeout=2)` | network error (NetworkPolicy works) |
| `open("/etc/x","w")` | read-only filesystem error |
| `import os; print(os.getuid(), os.path.exists("/var/run/secrets/kubernetes.io"))` | a random high UID and `False` |

Watch the Jobs come and go, and check the permissions:

```bash
kubectl get jobs,pods -n runner-jobs -w
SA=system:serviceaccount:code-runner:code-runner-api
kubectl auth can-i create jobs -n runner-jobs --as=$SA    # yes
kubectl auth can-i get secrets -n runner-jobs --as=$SA    # no
```

### Run the unit tests (no cluster needed)

These run on Linux or in a container. They use `/tmp` and Linux resource limits, which macOS does not enforce the same way.

```bash
docker run --rm -v "$PWD":/src -w /src python:3.12-slim sh -c \
  "pip install -q -r app/requirements.txt pytest && useradd -m t && su t -c 'python -m pytest -q -p no:cacheprovider tests'"
```

### `tests/test_api.py`

```python
"""No cluster needed: a fake Kubernetes client that runs the real wrapper locally as the 'pod'."""
import json
import os
import subprocess
import sys
from pathlib import Path
from types import SimpleNamespace as NS

sys.path.insert(0, str(Path(__file__).parent.parent / "app"))
from kubernetes.client.rest import ApiException  # noqa: E402

from app import create_app  # noqa: E402
from k8s_runner import K8sRunner  # noqa: E402


class FakeCluster:
    def __init__(self):
        self.jobs, self.logs, self.deleted = {}, {}, []
        self.quota_full = False
        self.oom = False

    def create_namespaced_job(self, ns, job):
        if self.quota_full:
            e = ApiException(status=403)
            e.body = "exceeded quota: jobs-quota"
            raise e
        c = job.spec.template.spec.containers[0]
        env = {"PATH": os.environ["PATH"], c.env[0].name: c.env[0].value}
        if not self.oom:
            out = subprocess.run([sys.executable, *c.command[1:]], env=env,
                                 capture_output=True, timeout=30)
            assert out.returncode == 0, out.stderr.decode()
            self.logs[job.metadata.name] = out.stdout.strip().splitlines()[-1]
        self.jobs[job.metadata.name] = job

    def read_namespaced_job(self, name, ns):
        return NS(status=NS(succeeded=None if self.oom else 1,
                            failed=1 if self.oom else None, conditions=None))

    def list_namespaced_pod(self, ns, label_selector):
        name = label_selector.split("=")[1]
        ended = NS(reason="OOMKilled" if self.oom else "Completed")
        status = NS(container_statuses=[NS(state=NS(terminated=ended))], reason=None)
        return NS(items=[NS(metadata=NS(name=name), status=status)])

    def read_namespaced_pod_log(self, name, ns, **kwargs):
        return NS(data=self.logs[name])

    def delete_namespaced_job(self, name, ns, **kwargs):
        self.deleted.append(name)


fake = FakeCluster()
web = create_app(K8sRunner(batch=fake, core=fake)).test_client()


def run(code):
    r = web.post("/execute", json={"code": code})
    return r.status_code, r.get_json()


def test_success():
    assert run("print(6*7)") == (200, {"stdout": "42\n", "stderr": "", "exit_code": 0})


def test_dollar_signs_and_json_survive():
    status, body = run('print("$$ $(HOME)"); print(\'{"a": true}\')')
    assert status == 200 and body["stdout"] == '$$ $(HOME)\n{"a": true}\n'


def test_error():
    status, body = run("raise ValueError('boom')")
    assert status == 200 and body["exit_code"] == 1 and "boom" in body["stderr"]


def test_timeout():
    assert run("while True: pass")[0] == 408


def test_output_is_capped():
    status, body = run("print('x' * 500000)")
    assert status == 200 and body["stdout"].endswith("[output truncated]")
    assert len(body["stdout"]) < 70000


def test_memory_limit():
    status, body = run("x = bytearray(500 * 1024 * 1024)")
    assert status == 200 and "MemoryError" in body["stderr"]


def test_oom_killed_pod():
    fake.oom = True
    try:
        status, body = run("pass")
    finally:
        fake.oom = False
    assert status == 200 and body["exit_code"] == 137


def test_quota_means_busy():
    fake.quota_full = True
    try:
        assert run("pass")[0] == 503
    finally:
        fake.quota_full = False


def test_bad_input():
    assert web.post("/execute", data="nope").status_code == 400
    assert web.post("/execute", json=[1]).status_code == 400
    assert web.post("/execute", json={"code": 5}).status_code == 400
    assert run("#" * 70000)[0] == 413


def test_pages_and_cleanup():
    assert web.get("/").get_json()["status"] == "ok"
    assert b"Code Runner" in web.get("/home").data
    assert set(fake.deleted) == set(fake.jobs)
```

## 11. Prometheus and Grafana

The API serves metrics on port **9100**, exposed only by the `code-runner-metrics` ClusterIP Service. Prometheus scrapes it every 15 s. Grafana gets its data source and dashboard from ConfigMaps, so there is nothing to click through.

| Metric | Type | Meaning |
|---|---|---|
| `runner_executions_total{status}` | counter | success, error, timeout, oom, busy, internal_error |
| `runner_execution_seconds` | histogram | request-to-result time |
| `runner_in_progress` | gauge | Jobs running now |

```bash
kubectl port-forward -n monitoring svc/grafana 3000:3000
# http://localhost:3000  user: admin, password: from step 9.4
# Dashboards -> "Code Runner"

kubectl port-forward -n monitoring svc/prometheus 9090:9090
# http://localhost:9090/targets  -> code-runner should be UP
```

Run a few snippets, then wait about 30 seconds. If you raise the API above one replica, switch Prometheus to Kubernetes service discovery, because a static target hits only one pod per scrape.

## 12. Troubleshooting

```bash
kubectl logs -n code-runner deploy/code-runner-api
kubectl describe pod -n code-runner -l app=code-runner-api
kubectl get events -n runner-jobs --sort-by=.lastTimestamp
kubectl describe resourcequota -n runner-jobs
```

| Symptom | Likely cause |
|---|---|
| `ImagePullBackOff` on the API | `do-registry` Secret missing from `code-runner`, or `newName` not edited |
| Grafana `CreateContainerConfigError` | `grafana-admin` Secret missing |
| `exec format error` | image built without `--platform linux/amd64` |
| 504 on the first run | runner image still pulling; retry |
| 504 every time | no room on the nodes, or Docker Hub rate limit; check events |
| 503 often | raise `MAX_CONCURRENT` and the quota together |

## 13. Cost and teardown

| Item | About |
|---|---|
| 2 × `s-2vcpu-4gb` nodes | $48 / month |
| Control plane | free |
| Registry (Starter) | free (Basic: $5) |
| Load balancer, only if you make the Service public | $12 / month |

These figures come from third-party 2026 pricing pages, so confirm them on DigitalOcean's pricing page. Droplets bill while they exist, so destroy the stack when you finish:

```bash
cd infra && pulumi destroy
doctl registry delete            # only if you created it just for this
```

Then check the DigitalOcean dashboard for leftover load balancers or volumes.

## 14. Next steps

1. Add authentication and per-user rate limits before exposing it.
2. Run user code under gVisor or Kata on its own node pool.
3. Replace "wait inside the HTTP request" with a queue: return a run ID and let the browser poll. That also allows more than one API replica.
4. Keep a pool of warm pods to cut start-up latency.
5. Add more languages: one runner image and wrapper command per language.

## What was tested

| Check | Result |
|---|---|
| API tests with a fake cluster that runs the real wrapper | 10 passed |
| Pulumi TypeScript type check | passed |
| All manifests rendered with Kustomize and applied to a local Kubernetes 1.32 API server | accepted |
| API and runner pod specs against `restricted` Pod Security | accepted; a privileged pod was rejected |
| RBAC using the API's ServiceAccount token | allowed what it needs, denied secrets and direct pod creation |
| Prometheus 3.5.0 scraping the API with a fake runner, and every dashboard query | returned data |

**Not tested:** there were no real nodes, so no pod from these manifests has started. `pulumi up`, the Docker build and push, registry pull, NetworkPolicy and quota enforcement and the Grafana screens are all untested. Sections 9 to 11 are where you confirm them.