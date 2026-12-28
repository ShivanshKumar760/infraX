# Mini LeetCode on Kubernetes

Sign up, solve Python problems in the browser, and climb a leaderboard. Flask + **flask-jwt-extended**, **PostgreSQL** through the **dataset** library, one Kubernetes Job per run, Prometheus + Grafana, Pulumi for the DOKS cluster and YAML for everything inside it.

## 1. Architecture

```mermaid
flowchart LR
    B[Browser] -->|JWT + code| A[API pod: Flask]
    A -->|users, questions, submissions| DB[(PostgreSQL StatefulSet)]
    A -->|create Job, read log| K[Kubernetes API]
    K --> J
    subgraph runner-jobs [namespace runner-jobs: no network]
        J[Job: your code + test inputs]
    end
    P[Prometheus] -->|scrape| A
    G[Grafana] --> P
```

## 2. Database

```mermaid
erDiagram
    users ||--o{ submissions : makes
    questions ||--o{ submissions : receives
    users {
        int id PK
        text username UK
        text password_hash
        timestamptz created_at
    }
    questions {
        int id PK
        text slug UK
        text title
        text difficulty
        int points
        text function_name
        jsonb tests
    }
    submissions {
        int submit_id PK
        int question_id FK
        int submitted_by FK
        int attempt_number
        text code
        text verdict
        int passed
        int total
        timestamptz created_at
    }
```

`attempt_number` counts per user and per question: 1, 2, 3 and so on. A PostgreSQL advisory lock stops two requests from getting the same number.

**Leaderboard order**

1. Higher score: the sum of points of the different questions solved. Solving one again adds nothing.
2. On a tie, fewer wrong attempts before the first Accepted (only for solved questions).
3. Then whoever reached that score first.

## 3. API

| Method and path | Login | What it does |
|---|---|---|
| `POST /api/signup` | no | create user, return JWT |
| `POST /api/login` | no | return JWT |
| `GET /api/questions` | yes | list with a solved flag |
| `GET /api/questions/<slug>` | yes | description, starter code, 2 sample tests |
| `POST /api/questions/<slug>/run` | yes | run the samples, show output; not recorded |
| `POST /api/questions/<slug>/submit` | yes | run all tests, record the attempt |
| `GET /api/submissions` | yes | your last 50 submissions |
| `GET /api/leaderboard` | no | top 50 |

Send the token as `Authorization: Bearer <token>`. It lasts 12 hours.

**Live leaderboard:** the web page also holds a Flask-SocketIO connection. The server sends a `leaderboard` event to a page when it connects, and to every page after an accepted submission. Each open page uses one gunicorn thread, hence `--threads 100`.

## 4. How judging works

The API builds one script from your function plus a small harness holding **only the test inputs**. The Job runs it and prints what your function returned. The API compares that with the expected answers, which never leave the server. So code in the pod can't read the answers or declare itself Accepted.

`submit` returns only the verdict and the pass count, so hidden inputs don't leak through output or tracebacks. All tests of one submission share the 5 second limit.

Verdicts: Accepted, Wrong Answer, Time Limit Exceeded, Memory Limit Exceeded, Output Limit Exceeded, Compile Error, Runtime Error.

## 5. Project layout

```text
mini-leetcode/
├── app/
│   ├── app.py              # routes, JWT, metrics
│   ├── db.py               # dataset + SQL
│   ├── questions.py        # seed problems
│   ├── judge.py            # build script, grade result
│   ├── k8s_runner.py       # Job lifecycle (same as the runner)
│   ├── runner_wrapper.py   # runs in the Job (same as the runner)
│   ├── templates/index.html
│   ├── requirements.txt
│   └── Dockerfile
├── infra/                  # Pulumi: cluster only
├── k8s/                    # YAML manifests
└── tests/test_api.py
```

## 6. Application code

### `app/app.py`

```python
import logging
import os
import re
import threading
import time
from datetime import timedelta

from flask import Flask, jsonify, render_template, request
from flask_jwt_extended import JWTManager, create_access_token, get_jwt_identity, jwt_required
from flask_socketio import SocketIO, emit
from prometheus_client import Counter, Gauge, Histogram, start_http_server
from sqlalchemy.exc import IntegrityError
from werkzeug.security import check_password_hash, generate_password_hash

import db as store
from judge import build_script, grade
from k8s_runner import Busy, InfraTimeout, K8sRunner

MAX_CODE_BYTES = 32 * 1024
MAX_CONCURRENT = int(os.environ.get("MAX_CONCURRENT", "4"))
HASH_METHOD = "pbkdf2:sha256:600000"      # low memory use; fits the pod limit
USERNAME = re.compile(r"[A-Za-z0-9_]{3,20}")

EXECUTIONS = Counter("runner_executions_total", "Jobs by outcome", ["status"])
DURATION = Histogram("runner_execution_seconds", "Time to run one Job",
                     buckets=(0.5, 1, 2, 3, 5, 8, 13, 20, 30, 45))
IN_PROGRESS = Gauge("runner_in_progress", "Jobs currently being executed")
SUBMISSIONS = Counter("leetcode_submissions_total", "Submissions by verdict", ["verdict"])
SIGNUPS = Counter("leetcode_signups_total", "New users")
for _status in ("success", "error", "timeout", "oom", "busy", "internal_error"):
    EXECUTIONS.labels(_status)

log = logging.getLogger("api")


socketio = SocketIO(async_mode="threading")


class ApiError(Exception):
    def __init__(self, status, message):
        super().__init__(message)
        self.status, self.message = status, message


def create_app(runner=None, database_url=None, jwt_secret=None):
    app = Flask(__name__)
    app.config.update(
        MAX_CONTENT_LENGTH=100 * 1024,
        JWT_SECRET_KEY=jwt_secret or os.environ["JWT_SECRET_KEY"],
        JWT_ACCESS_TOKEN_EXPIRES=timedelta(hours=12),
    )
    JWTManager(app)
    socketio.init_app(app)
    db = store.connect(database_url or os.environ["DATABASE_URL"])
    runner = runner or K8sRunner()
    slots = threading.BoundedSemaphore(MAX_CONCURRENT)
    running_users, users_lock = set(), threading.Lock()

    @app.errorhandler(ApiError)
    def api_error(e):
        headers = {"Retry-After": "2"} if e.status in (429, 503) else {}
        return jsonify(error=e.message), e.status, headers

    def body():
        data = request.get_json(silent=True)
        if not isinstance(data, dict):
            raise ApiError(400, "Send a JSON object")
        return data

    def credentials():
        data = body()
        username, password = data.get("username"), data.get("password")
        if not isinstance(username, str) or not USERNAME.fullmatch(username):
            raise ApiError(400, "Username: 3-20 letters, digits or _")
        if not isinstance(password, str) or not 8 <= len(password) <= 128:
            raise ApiError(400, "Password: 8-128 characters")
        return username.lower(), password

    def token_for(user_id, username):
        return jsonify(token=create_access_token(identity=str(user_id)), username=username)

    def current_user():
        return int(get_jwt_identity())

    def question_or_404(slug):
        question = store.find_question(db, slug)
        if not question:
            raise ApiError(404, "No such question")
        return question

    def execute(user_id, script):
        """Run one Job, with a global limit and one run at a time per user."""
        with users_lock:
            if user_id in running_users:
                raise ApiError(429, "Your previous run is still in progress")
            running_users.add(user_id)
        try:
            if not slots.acquire(blocking=False):
                EXECUTIONS.labels("busy").inc()
                raise ApiError(503, "Server busy, retry shortly")
            started = time.monotonic()
            IN_PROGRESS.inc()
            try:
                result = runner.run(script)
            except Busy:
                EXECUTIONS.labels("busy").inc()
                raise ApiError(503, "Server busy, retry shortly")
            except InfraTimeout:
                EXECUTIONS.labels("internal_error").inc()
                raise ApiError(504, "The runner pod did not finish in time, retry")
            except Exception:
                log.exception("execution failed")
                EXECUTIONS.labels("internal_error").inc()
                raise ApiError(500, "Execution failed")
            finally:
                IN_PROGRESS.dec()
                slots.release()
        finally:
            with users_lock:
                running_users.discard(user_id)
        DURATION.observe(time.monotonic() - started)
        if result.get("timed_out"):
            EXECUTIONS.labels("timeout").inc()
        elif result.get("oom"):
            EXECUTIONS.labels("oom").inc()
        else:
            EXECUTIONS.labels("success" if result["exit_code"] == 0 else "error").inc()
        return result

    def submitted_code():
        code = body().get("code")
        if not isinstance(code, str) or not code.strip():
            raise ApiError(400, "Missing 'code' (string)")
        if "\x00" in code:
            raise ApiError(400, "'code' contains a null character")
        try:
            size = len(code.encode())
        except UnicodeEncodeError:
            raise ApiError(400, "'code' is not valid UTF-8")
        if size > MAX_CODE_BYTES:
            raise ApiError(413, "Code is larger than 32 KB")
        return code

    # ------------------------------------------------------------ pages and health
    @app.get("/")
    def health():
        return jsonify(status="ok", service="mini-leetcode")

    @app.get("/api/ready")
    def ready():
        with db:
            list(db.query("SELECT 1"))
        return jsonify(status="ready")

    @app.get("/home")
    def home():
        return render_template("index.html")

    # ------------------------------------------------------------ auth
    @app.post("/api/signup")
    def signup():
        username, password = credentials()
        try:
            user_id = store.create_user(db, username,
                                        generate_password_hash(password, method=HASH_METHOD))
        except IntegrityError:
            raise ApiError(409, "Username is taken")
        SIGNUPS.inc()
        return token_for(user_id, username), 201

    @app.post("/api/login")
    def login():
        username, password = credentials()
        user = store.find_user(db, username)
        if not user or not check_password_hash(user["password_hash"], password):
            raise ApiError(401, "Wrong username or password")
        return token_for(user["id"], username)

    # ------------------------------------------------------------ questions
    @app.get("/api/questions")
    @jwt_required()
    def questions():
        return jsonify(store.list_questions(db, current_user()))

    @app.get("/api/questions/<slug>")
    @jwt_required()
    def question(slug):
        item = question_or_404(slug)
        public = ("slug", "title", "difficulty", "points", "description", "starter_code")
        return jsonify({**{k: item[k] for k in public},
                        "samples": item["tests"][: item["samples"]]})

    @app.post("/api/questions/<slug>/run")
    @jwt_required()
    def run_samples(slug):
        item, code = question_or_404(slug), submitted_code()
        tests = item["tests"][: item["samples"]]
        result = execute(current_user(), build_script(code, item["function_name"], tests))
        return jsonify(grade(result, tests, item["unordered"]))

    @app.post("/api/questions/<slug>/submit")
    @jwt_required()
    def submit(slug):
        item, code = question_or_404(slug), submitted_code()
        user_id = current_user()
        result = execute(user_id, build_script(code, item["function_name"], item["tests"]))
        graded = grade(result, item["tests"], item["unordered"])
        submit_id, attempt = store.record_submission(
            db, user_id, item["id"], code,
            graded["verdict"], graded["passed"], graded["total"])
        SUBMISSIONS.labels(graded["verdict"]).inc()
        if graded["verdict"] == "Accepted":
            socketio.emit("leaderboard", store.leaderboard(db))   # to everyone
        # no inputs, outputs or tracebacks here: they would reveal the hidden tests
        return jsonify(submit_id=submit_id, attempt_number=attempt, verdict=graded["verdict"],
                       passed=graded["passed"], total=graded["total"])

    # ------------------------------------------------------------ history and ranking
    @app.get("/api/submissions")
    @jwt_required()
    def submissions():
        rows = store.my_submissions(db, current_user())
        return jsonify([{**r, "created_at": r["created_at"].isoformat()} for r in rows])

    @app.get("/api/leaderboard")
    def board():
        return jsonify(store.leaderboard(db))

    @socketio.on("connect")
    def on_connect(auth=None):
        emit("leaderboard", store.leaderboard(db))           # only to the new client

    return app


def wsgi():
    """Gunicorn entry point: 'app:wsgi()'."""
    logging.basicConfig(level=logging.INFO)
    start_http_server(int(os.environ.get("METRICS_PORT", "9100")))
    return create_app()
```

### `app/db.py`

```python
"""PostgreSQL access with `dataset`. All queries go through `with db:` (one transaction each)."""
import logging
import time

import dataset
from sqlalchemy.exc import OperationalError

from questions import QUESTIONS

SCHEMA = [
    """CREATE TABLE IF NOT EXISTS users (
        id            SERIAL PRIMARY KEY,
        username      TEXT NOT NULL UNIQUE,
        password_hash TEXT NOT NULL,
        created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
    )""",
    """CREATE TABLE IF NOT EXISTS questions (
        id            SERIAL PRIMARY KEY,
        slug          TEXT NOT NULL UNIQUE,
        title         TEXT NOT NULL,
        difficulty    TEXT NOT NULL,
        points        INTEGER NOT NULL,
        description   TEXT NOT NULL,
        function_name TEXT NOT NULL,
        starter_code  TEXT NOT NULL,
        unordered     BOOLEAN NOT NULL DEFAULT false,
        samples       INTEGER NOT NULL,
        tests         JSONB NOT NULL
    )""",
    """CREATE TABLE IF NOT EXISTS submissions (
        submit_id      SERIAL PRIMARY KEY,
        question_id    INTEGER NOT NULL REFERENCES questions(id),
        submitted_by   INTEGER NOT NULL REFERENCES users(id),
        attempt_number INTEGER NOT NULL,
        code           TEXT NOT NULL,
        verdict        TEXT NOT NULL,
        passed         INTEGER NOT NULL,
        total          INTEGER NOT NULL,
        created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
        UNIQUE (submitted_by, question_id, attempt_number)
    )""",
]

LEADERBOARD = """
WITH first_ac AS (          -- first accepted attempt per user and question
    SELECT submitted_by, question_id, MIN(attempt_number) AS ac_attempt
    FROM submissions WHERE verdict = 'Accepted'
    GROUP BY submitted_by, question_id
), totals AS (
    SELECT f.submitted_by,
           SUM(q.points)           AS score,
           COUNT(*)                AS solved,
           SUM(f.ac_attempt - 1)   AS wrong_attempts,
           MAX(s.created_at)       AS last_solve
    FROM first_ac f
    JOIN questions q   ON q.id = f.question_id
    JOIN submissions s ON s.submitted_by = f.submitted_by
                      AND s.question_id = f.question_id
                      AND s.attempt_number = f.ac_attempt
    GROUP BY f.submitted_by
)
SELECT RANK() OVER (ORDER BY score DESC, wrong_attempts, last_solve) AS rank,
       u.username, t.score, t.solved, t.wrong_attempts
FROM totals t JOIN users u ON u.id = t.submitted_by
ORDER BY rank, u.username
LIMIT 50
"""

log = logging.getLogger("db")


def connect(url, attempts=30):
    """Connect, wait for PostgreSQL to come up, create tables and seed the questions."""
    db = dataset.connect(
        url,
        ensure_schema=False,   # the schema above is the only source of truth
        engine_kwargs={"pool_size": 16, "max_overflow": 4, "pool_pre_ping": True},
    )
    for attempt in range(1, attempts + 1):
        try:
            with db:
                for statement in SCHEMA:
                    db.query(statement)
            break
        except OperationalError:
            if attempt == attempts:
                raise
            log.warning("database not ready, retrying")
            time.sleep(2)
    with db:
        for question in QUESTIONS:
            db["questions"].upsert(dict(question), ["slug"])
    return db


def create_user(db, username, password_hash):
    with db:
        return db["users"].insert({"username": username, "password_hash": password_hash})


def find_user(db, username):
    with db:
        return db["users"].find_one(username=username)


def find_question(db, slug):
    with db:
        return db["questions"].find_one(slug=slug)


def list_questions(db, user_id):
    with db:
        return list(db.query(
            """SELECT q.slug, q.title, q.difficulty, q.points,
                      EXISTS (SELECT 1 FROM submissions s WHERE s.question_id = q.id
                              AND s.submitted_by = :uid AND s.verdict = 'Accepted') AS solved
               FROM questions q ORDER BY q.points, q.id""", uid=user_id))


def record_submission(db, user_id, question_id, code, verdict, passed, total):
    """Store a submission with the next attempt number. Returns (submit_id, attempt_number)."""
    with db:
        # lock per (user, question) until commit, so two requests cannot get the same number
        db.query("SELECT pg_advisory_xact_lock(:u, :q)", u=user_id, q=question_id)
        rows = list(db.query(
            """SELECT COALESCE(MAX(attempt_number), 0) + 1 AS n FROM submissions
               WHERE submitted_by = :u AND question_id = :q""", u=user_id, q=question_id))
        attempt = rows[0]["n"]
        rows = list(db.query(
            """INSERT INTO submissions (question_id, submitted_by, attempt_number,
                                        code, verdict, passed, total)
               VALUES (:q, :u, :n, :code, :verdict, :passed, :total) RETURNING submit_id""",
            q=question_id, u=user_id, n=attempt, code=code,
            verdict=verdict, passed=passed, total=total))
        return rows[0]["submit_id"], attempt


def my_submissions(db, user_id):
    with db:
        return list(db.query(
            """SELECT s.submit_id, q.title AS question, s.attempt_number, s.verdict,
                      s.passed, s.total, s.created_at
               FROM submissions s JOIN questions q ON q.id = s.question_id
               WHERE s.submitted_by = :uid ORDER BY s.submit_id DESC LIMIT 50""", uid=user_id))


def leaderboard(db):
    with db:
        return list(db.query(LEADERBOARD))
```

### `app/questions.py`

```python
"""Seed problems. The first `samples` tests are public; the rest stay on the server."""


def q(slug, title, difficulty, points, description, function_name, params, tests, unordered=False):
    return {
        "slug": slug, "title": title, "difficulty": difficulty, "points": points,
        "description": description, "function_name": function_name,
        "starter_code": f"def {function_name}({params}):\n    # write your code here\n    pass\n",
        "unordered": unordered, "samples": 2,
        "tests": [{"args": args, "expected": expected} for args, expected in tests],
    }


QUESTIONS = [
    q("two-sum", "Two Sum", "Easy", 100,
      "Return the indices of the two numbers in nums that add up to target. "
      "Exactly one answer exists.",
      "two_sum", "nums, target",
      [([[2, 7, 11, 15], 9], [0, 1]), ([[3, 2, 4], 6], [1, 2]), ([[3, 3], 6], [0, 1]),
       ([[-1, -2, -3, -4, -5], -8], [2, 4]), ([[0, 4, 3, 0], 0], [0, 3])],
      unordered=True),
    q("palindrome-number", "Palindrome Number", "Easy", 100,
      "Return True if the integer x reads the same forwards and backwards.",
      "is_palindrome", "x",
      [([121], True), ([-121], False), ([10], False), ([0], True), ([123454321], True),
       ([1000021], False)]),
    q("valid-parentheses", "Valid Parentheses", "Easy", 150,
      "The string s contains only ()[]{}. Return True if every bracket is closed in the right order.",
      "is_valid", "s",
      [(["()[]{}"], True), (["(]"], False), (["([)]"], False), (["{[]}"], True),
       (["("], False), (["]"], False), (["(((())))"], True)]),
    q("maximum-subarray", "Maximum Subarray", "Medium", 250,
      "Return the largest sum of any non-empty contiguous subarray of nums.",
      "max_sub_array", "nums",
      [([[-2, 1, -3, 4, -1, 2, 1, -5, 4]], 6), ([[1]], 1), ([[5, 4, -1, 7, 8]], 23),
       ([[-3, -1, -2]], -1), ([[8, -19, 5, -4, 20]], 21)]),
]
```

### `app/judge.py`

```python
"""Builds the script that runs in the Job, and grades what comes back.

Only the test *inputs* go into the pod. Expected answers stay in the API, so user code
cannot read them or print itself an "Accepted".
"""
import json

MARKER = "__JUDGE_RESULT__"

HARNESS = '''

def __judge():
    import io, json, sys
    real_stdout, captured = sys.stdout, io.StringIO()
    sys.stdout = captured
    results = []
    try:
        for args in json.loads(%(cases)r):
            function = globals().get(%(name)r)
            if not callable(function):
                results.append({"error": "NameError", "detail": "define the function %(name)s"})
                break
            try:
                results.append({"value": json.loads(json.dumps(function(*args)))})
            except BaseException as exc:
                results.append({"error": type(exc).__name__, "detail": str(exc)[:200]})
                break
    finally:
        sys.stdout = real_stdout
    print(captured.getvalue()[:4000])
    print(%(marker)r + json.dumps(results))

__judge()
'''


def build_script(code, function_name, tests):
    cases = json.dumps([t["args"] for t in tests])
    return code + HARNESS % {"cases": cases, "name": function_name, "marker": MARKER}


def _same(got, expected, unordered):
    if unordered and isinstance(got, list):
        got, expected = sorted(got, key=json.dumps), sorted(expected, key=json.dumps)
    # compare as JSON text so that True is not accepted where 1 is expected
    return json.dumps(got, sort_keys=True) == json.dumps(expected, sort_keys=True)


def grade(run, tests, unordered):
    """`run` is the dict returned by K8sRunner.run()."""
    out = {"verdict": "Accepted", "passed": 0, "total": len(tests),
           "stdout": "", "stderr": run.get("stderr", ""), "cases": []}
    if run.get("timed_out"):
        return {**out, "verdict": "Time Limit Exceeded"}
    if run.get("oom"):
        return {**out, "verdict": "Memory Limit Exceeded"}

    stdout = run.get("stdout", "")
    before, found, after = stdout.rpartition(MARKER)
    try:
        results = json.loads(after.strip()) if found else None
    except ValueError:
        results = None
    if not isinstance(results, list):
        if "[output truncated]" in stdout:
            verdict = "Output Limit Exceeded"
        elif "SyntaxError" in out["stderr"] or "IndentationError" in out["stderr"]:
            verdict = "Compile Error"
        elif "MemoryError" in out["stderr"]:
            verdict = "Memory Limit Exceeded"
        else:
            verdict = "Runtime Error"
        return {**out, "verdict": verdict, "stdout": stdout}
    out["stdout"] = before.strip()

    for test, result in zip(tests, results):
        case = {"args": test["args"], "expected": test["expected"]}
        if not isinstance(result, dict) or "value" not in result:
            error = result.get("error", "Error") if isinstance(result, dict) else "Error"
            detail = result.get("detail", "") if isinstance(result, dict) else ""
            out["verdict"] = "Memory Limit Exceeded" if error == "MemoryError" else "Runtime Error"
            out["cases"].append({**case, "error": f"{error}: {detail}", "passed": False})
            break
        ok = _same(result["value"], test["expected"], unordered)
        out["cases"].append({**case, "got": result["value"], "passed": ok})
        out["passed"] += ok
        if not ok and out["verdict"] == "Accepted":
            out["verdict"] = "Wrong Answer"
    if out["verdict"] == "Accepted" and out["passed"] != len(tests):
        out["verdict"] = "Runtime Error"      # results are missing
    return out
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

### `app/templates/index.html`

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Mini LeetCode</title>
  <style>
    body { margin: 0; padding: 20px; background: #0f1117; color: #e6e6e6; font-family: system-ui, sans-serif; }
    main { max-width: 960px; margin: auto; }
    input, select, textarea, pre { box-sizing: border-box; background: #171a23; color: inherit;
      border: 1px solid #2b3040; border-radius: 6px; padding: 9px; font: 14px/1.5 ui-monospace, Menlo, monospace; }
    textarea, pre { width: 100%; }
    textarea { height: 280px; tab-size: 4; }
    pre { min-height: 80px; white-space: pre-wrap; }
    button { background: #3b82f6; color: #fff; border: 0; border-radius: 6px; padding: 9px 18px; cursor: pointer; }
    button:disabled { opacity: .5; cursor: wait; }
    table { width: 100%; border-collapse: collapse; margin-bottom: 24px; }
    th, td { text-align: left; padding: 6px 8px; border-bottom: 1px solid #2b3040; }
    nav { display: flex; gap: 8px; margin-bottom: 16px; align-items: center; }
    #who { margin-left: auto; color: #9aa3b2; }
  </style>
</head>
<body>
<main>
  <h1>Mini LeetCode</h1>

  <section id="auth">
    <form id="authForm">
      <input id="username" placeholder="username" autocomplete="username" required>
      <input id="password" type="password" placeholder="password (8+)" autocomplete="current-password" required>
      <button value="login">Log in</button>
      <button value="signup">Sign up</button>
    </form>
  </section>

  <section id="app" hidden>
    <nav>
      <button data-view="solve">Solve</button>
      <button data-view="history">My submissions</button>
      <button data-view="board">Leaderboard</button>
      <span id="who"></span>
      <button id="logout">Log out</button>
    </nav>

    <div id="solve">
      <p><select id="picker"></select></p>
      <p id="description"></p>
      <pre id="samples"></pre>
      <textarea id="code" spellcheck="false"></textarea>
      <p><button id="run">Run samples</button> <button id="submit">Submit</button></p>
      <pre id="output"></pre>
    </div>
    <div id="history" hidden><table id="historyTable"></table></div>
    <div id="board" hidden><table id="boardTable"></table></div>
  </section>
  <p id="message"></p>
</main>
<script src="https://cdn.jsdelivr.net/npm/socket.io-client@4.8.1/dist/socket.io.min.js"></script>
<script>
  const $ = (id) => document.getElementById(id);
  let token = sessionStorage.getItem("token");
  let slug = null;

  async function api(path, body) {
    const headers = {};
    if (token) headers.Authorization = `Bearer ${token}`;
    if (body) headers["Content-Type"] = "application/json";
    const res = await fetch(path, { method: body ? "POST" : "GET", headers, body: body && JSON.stringify(body) });
    const data = await res.json().catch(() => ({}));
    if (res.status === 401 && token) logout();
    if (!res.ok) throw new Error(data.error || data.msg || `HTTP ${res.status}`);
    return data;
  }

  const guard = (fn) => async (...args) => {
    $("message").textContent = "";
    try { await fn(...args); } catch (e) { $("message").textContent = e.message; }
  };

  // textContent only: usernames and program output never become HTML
  function table(el, headings, rows) {
    el.textContent = "";
    for (const [i, row] of [headings, ...rows].entries()) {
      const tr = el.insertRow();
      for (const value of row) {
        const cell = document.createElement(i === 0 ? "th" : "td");
        cell.textContent = value;
        tr.appendChild(cell);
      }
    }
  }

  async function loadQuestions() {
    const list = await api("/api/questions");
    $("picker").textContent = "";
    for (const q of list) {
      $("picker").add(new Option(`${q.solved ? "✔ " : ""}${q.title} (${q.difficulty}, ${q.points})`, q.slug));
    }
    if (slug) $("picker").value = slug;
    else await openQuestion($("picker").value);
  }

  async function openQuestion(next) {
    const q = await api(`/api/questions/${encodeURIComponent(next)}`);
    slug = q.slug;
    $("description").textContent = q.description;
    $("samples").textContent = q.samples
      .map((s) => `input: ${JSON.stringify(s.args)}  expected: ${JSON.stringify(s.expected)}`).join("\n");
    $("code").value = q.starter_code;
    $("output").textContent = "";
  }

  async function send(kind) {
    $("run").disabled = $("submit").disabled = true;
    $("output").textContent = "Running...";
    try {
      const r = await api(`/api/questions/${slug}/${kind}`, { code: $("code").value });
      let text = `${r.verdict}  (${r.passed}/${r.total} tests)`;
      if (kind === "submit") text += `\nsubmission #${r.submit_id}, attempt ${r.attempt_number}`;
      for (const c of r.cases || []) {
        text += `\n${c.passed ? "pass" : "FAIL"}  input ${JSON.stringify(c.args)}  ` +
                (c.error ? c.error : `got ${JSON.stringify(c.got)}`);
      }
      if (r.stdout) text += `\n\nstdout:\n${r.stdout}`;
      if (r.stderr) text += `\n\nstderr:\n${r.stderr}`;
      $("output").textContent = text;
      if (kind === "submit") await loadQuestions();
    } catch (e) {
      $("output").textContent = e.message;
    } finally {
      $("run").disabled = $("submit").disabled = false;
    }
  }

  // the server pushes the board on connect and after every accepted submission
  io().on("leaderboard", (rows) =>
    table($("boardTable"), ["Rank", "User", "Score", "Solved", "Wrong attempts"],
      rows.map((r) => [r.rank, r.username, r.score, r.solved, r.wrong_attempts])));

  async function show(view) {
    for (const id of ["solve", "history", "board"]) $(id).hidden = id !== view;
    if (view === "history") {
      const rows = await api("/api/submissions");
      table($("historyTable"), ["#", "Question", "Attempt", "Verdict", "Tests", "When"],
        rows.map((r) => [r.submit_id, r.question, r.attempt_number, r.verdict,
                         `${r.passed}/${r.total}`, new Date(r.created_at).toLocaleString()]));
    }
  }

  async function start() {
    $("auth").hidden = true;
    $("app").hidden = false;
    $("who").textContent = sessionStorage.getItem("username");
    await loadQuestions();
  }

  function logout() {
    sessionStorage.clear();
    location.reload();
  }

  $("authForm").addEventListener("submit", guard(async (e) => {
    e.preventDefault();
    const data = await api(`/api/${e.submitter.value}`,
      { username: $("username").value, password: $("password").value });
    token = data.token;
    sessionStorage.setItem("token", token);
    sessionStorage.setItem("username", data.username);
    await start();
  }));
  $("logout").addEventListener("click", logout);
  $("picker").addEventListener("change", guard(() => openQuestion($("picker").value)));
  $("run").addEventListener("click", () => send("run"));
  $("submit").addEventListener("click", () => send("submit"));
  document.querySelectorAll("[data-view]").forEach((b) =>
    b.addEventListener("click", guard(() => show(b.dataset.view))));
  $("code").addEventListener("keydown", (e) => {
    if (e.key === "Tab" && !e.shiftKey) {
      e.preventDefault();
      e.target.setRangeText("    ", e.target.selectionStart, e.target.selectionEnd, "end");
    }
  });
  if (token) guard(start)();
</script>
</body>
</html>
```

### `app/requirements.txt`

```text
flask>=3.0,<4
flask-jwt-extended>=4.7,<5
dataset>=2.0,<3
psycopg2-binary>=2.9
gunicorn>=23
flask-socketio>=5.4,<6
simple-websocket>=1.0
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
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "1", "--threads", "100", "--timeout", "60", "--worker-tmp-dir", "/tmp", "app:wsgi()"]
```

`app/.dockerignore`:

```text
__pycache__
*.pyc
.venv
```

## 7. Cluster with Pulumi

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

### `k8s/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - 00-namespaces.yaml
  - 10-rbac.yaml
  - 20-sandbox.yaml
  - 25-postgres.yaml
  - 30-api.yaml
  - 40-prometheus.yaml
  - 50-grafana.yaml
images:
  - name: code-runner-api
    newName: registry.digitalocean.com/YOUR_REGISTRY/code-runner-api   # <-- edit this
    newTag: leetcode-v1                                                    # <-- bump on each release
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

### `k8s/25-postgres.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: code-runner
spec:
  clusterIP: None            # headless: gives the StatefulSet pod a stable DNS name
  selector: { app: postgres }
  ports:
    - { name: postgres, port: 5432 }
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: code-runner
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels: { app: postgres }
  template:
    metadata:
      labels: { app: postgres }
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 70          # the postgres user in the alpine image
        runAsGroup: 70
        fsGroup: 70
        seccompProfile: { type: RuntimeDefault }
      containers:
        - name: postgres
          image: postgres:16-alpine
          ports:
            - { name: postgres, containerPort: 5432 }
          env:
            - { name: POSTGRES_USER, value: leetcode }
            - { name: POSTGRES_DB, value: leetcode }
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef: { name: app-secrets, key: postgres-password }
            - { name: PGDATA, value: /var/lib/postgresql/data/pgdata }
          resources:
            requests: { cpu: 100m, memory: 256Mi }
            limits: { cpu: 500m, memory: 512Mi }
          securityContext:
            allowPrivilegeEscalation: false
            capabilities: { drop: ["ALL"] }
          volumeMounts:
            - { name: data, mountPath: /var/lib/postgresql/data }
          readinessProbe:
            exec: { command: ["pg_isready", "-U", "leetcode"] }
            periodSeconds: 5
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: do-block-storage
        resources:
          requests:
            storage: 1Gi
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: postgres-only-from-api
  namespace: code-runner
spec:
  podSelector:
    matchLabels: { app: postgres }
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - podSelector:
            matchLabels: { app: code-runner-api }
      ports:
        - { port: 5432 }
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
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef: { name: app-secrets, key: database-url }
            - name: JWT_SECRET_KEY
              valueFrom:
                secretKeyRef: { name: app-secrets, key: jwt-secret }
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits: { cpu: 500m, memory: 256Mi }
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
          volumeMounts:
            - { name: tmp, mountPath: /tmp }
          startupProbe:            # allows time to wait for PostgreSQL
            httpGet: { path: /, port: http }
            periodSeconds: 3
            failureThreshold: 30
          readinessProbe:          # checks the database too
            httpGet: { path: /api/ready, port: http }
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /, port: http }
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
      "title": "Mini LeetCode",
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
        },
        {
          "id": 6,
          "type": "timeseries",
          "title": "Submissions by verdict (last hour)",
          "datasource": {
            "type": "prometheus",
            "uid": "prometheus"
          },
          "gridPos": {
            "x": 0,
            "y": 14,
            "w": 12,
            "h": 7
          },
          "targets": [
            {
              "refId": "A",
              "expr": "sum by (verdict) (increase(leetcode_submissions_total[1h]))",
              "legendFormat": "{{verdict}}"
            }
          ]
        },
        {
          "id": 7,
          "type": "timeseries",
          "title": "Signups",
          "datasource": {
            "type": "prometheus",
            "uid": "prometheus"
          },
          "gridPos": {
            "x": 12,
            "y": 14,
            "w": 12,
            "h": 7
          },
          "targets": [
            {
              "refId": "A",
              "expr": "sum(leetcode_signups_total)",
              "legendFormat": "users"
            }
          ]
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

### 9.1 Tools and cluster

```bash
brew install node pulumi doctl kubectl     # plus Docker Desktop, running
export DIGITALOCEAN_TOKEN=dop_v1_xxxxx
doctl auth init -t "$DIGITALOCEAN_TOKEN"

cd mini-leetcode/infra
npm install
pulumi login
pulumi stack init dev
pulumi up
doctl kubernetes cluster kubeconfig save "$(pulumi stack output clusterName)"
cd ..
```

**Already running the code-runner cluster?** Skip the Pulumi commands. This app uses the same resource names, so applying it replaces the runner API.

### 9.2 Image

```bash
export REG=your-registry-name
doctl registry create $REG --subscription-tier starter   # skip if you have one
doctl registry login
docker build --platform linux/amd64 -t registry.digitalocean.com/$REG/code-runner-api:leetcode-v1 app
docker push registry.digitalocean.com/$REG/code-runner-api:leetcode-v1
```

Edit `newName` in `k8s/kustomization.yaml` and replace `YOUR_REGISTRY`.

### 9.3 Secrets

```bash
kubectl apply -f k8s/00-namespaces.yaml
doctl registry kubernetes-manifest $REG --name do-registry --namespace code-runner | kubectl apply -f -

PGPASS=$(openssl rand -hex 16)
kubectl create secret generic app-secrets -n code-runner \
  --from-literal=postgres-password="$PGPASS" \
  --from-literal=database-url="postgresql+psycopg2://leetcode:$PGPASS@postgres:5432/leetcode" \
  --from-literal=jwt-secret="$(openssl rand -hex 32)"

# skip if it already exists
kubectl create secret generic grafana-admin -n monitoring --from-literal=password='choose-a-strong-one'
```

PostgreSQL reads the password only when it first creates its data. Changing the Secret later does not change the database password.

### 9.4 Apply

```bash
kubectl apply -k k8s/
kubectl rollout status statefulset/postgres -n code-runner
kubectl rollout status deploy/code-runner-api -n code-runner
kubectl rollout restart deploy/grafana -n monitoring      # picks up dashboard changes
kubectl port-forward -n code-runner svc/code-runner 8080:80
```

Open <http://localhost:8080/home>, sign up and solve.

The connection is plain HTTP, which is fine through `port-forward`. **Before making it public, put HTTPS in front** (an Ingress with cert-manager) and add login rate limits, or passwords and tokens travel unencrypted.

## 10. Try it with curl

```bash
TOKEN=$(curl -s localhost:8080/api/signup -H 'Content-Type: application/json' \
  -d '{"username":"shiv","password":"password123"}' | python3 -c 'import sys,json;print(json.load(sys.stdin)["token"])')

curl -s localhost:8080/api/questions/palindrome-number/submit \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"code":"def is_palindrome(x):\n    return str(x) == str(x)[::-1]"}'

curl -s localhost:8080/api/leaderboard
```

Look inside the database:

```bash
kubectl exec -it -n code-runner postgres-0 -- psql -U leetcode -d leetcode \
  -c 'SELECT submit_id, question_id, submitted_by, attempt_number, verdict FROM submissions'
```

### Add a question

Add a `q(...)` entry in `app/questions.py`, then build, push and roll out a new tag. Questions are upserted by slug at start-up. Use plenty of tests for True/False problems, so that guessing answers doesn't pass.

### Run the tests

They need an **empty, disposable** database, because they drop the tables.

```bash
docker network create t
docker run -d --rm --name tpg --network t -e POSTGRES_PASSWORD=t postgres:16-alpine
sleep 8   # let PostgreSQL start
docker run --rm --network t -v "$PWD":/src -w /src \
  -e TEST_DATABASE_URL=postgresql+psycopg2://postgres:t@tpg:5432/postgres python:3.12-slim sh -c \
  "pip install -q -r app/requirements.txt pytest && useradd -m t && su t -c 'python -m pytest -q -p no:cacheprovider tests'"
docker stop tpg && docker network rm t
```

### `tests/test_api.py`

```python
"""Real PostgreSQL + a fake Kubernetes client that runs the real wrapper locally.

TEST_DATABASE_URL must point to an EMPTY, disposable database: the tables are dropped.
"""
import json
import os
import subprocess
import sys
from concurrent.futures import ThreadPoolExecutor
from pathlib import Path
from types import SimpleNamespace as NS

import dataset
import pytest

sys.path.insert(0, str(Path(__file__).parent.parent / "app"))
import db as store  # noqa: E402
from app import create_app  # noqa: E402
from k8s_runner import K8sRunner  # noqa: E402

URL = os.environ["TEST_DATABASE_URL"]


class FakeCluster:
    logs = {}

    def create_namespaced_job(self, ns, job):
        c = job.spec.template.spec.containers[0]
        env = {"PATH": os.environ["PATH"], c.env[0].name: c.env[0].value}
        out = subprocess.run([sys.executable, *c.command[1:]], env=env,
                             capture_output=True, timeout=30)
        assert out.returncode == 0, out.stderr.decode()
        self.logs[job.metadata.name] = out.stdout.strip().splitlines()[-1]

    def read_namespaced_job(self, name, ns):
        return NS(status=NS(succeeded=1, failed=None, conditions=None))

    def list_namespaced_pod(self, ns, label_selector):
        return NS(items=[NS(metadata=NS(name=label_selector.split("=")[1]))])

    def read_namespaced_pod_log(self, name, ns, **kwargs):
        return NS(data=self.logs[name])

    def delete_namespaced_job(self, name, ns, **kwargs):
        pass


GOOD = """
def two_sum(nums, target):
    seen = {}
    for i, n in enumerate(nums):
        if target - n in seen:
            return [i, seen[target - n]]
        seen[n] = i
"""


@pytest.fixture(scope="module")
def web():
    old = dataset.connect(URL)
    with old:
        old.query("DROP TABLE IF EXISTS submissions, questions, users")
    old.close()
    fake = FakeCluster()
    return create_app(K8sRunner(batch=fake, core=fake), URL, "x" * 40).test_client()


def signup(web, name):
    r = web.post("/api/signup", json={"username": name, "password": "password123"})
    assert r.status_code == 201, r.get_json()
    return {"Authorization": "Bearer " + r.get_json()["token"]}


def send(web, who, code, kind="submit", slug="two-sum"):
    r = web.post(f"/api/questions/{slug}/{kind}", json={"code": code}, headers=who)
    assert r.status_code == 200, r.get_json()
    return r.get_json()


def test_auth(web):
    signup(web, "carol")
    again = web.post("/api/signup", json={"username": "Carol", "password": "password123"})
    assert again.status_code == 409
    assert web.post("/api/login", json={"username": "carol", "password": "password123"}).status_code == 200
    assert web.post("/api/login", json={"username": "carol", "password": "wrongpass1"}).status_code == 401
    assert web.get("/api/questions").status_code == 401
    assert web.get("/api/ready").status_code == 200


def test_judge_and_attempts(web):
    alice = signup(web, "alice")
    wrong = send(web, alice, "def two_sum(nums, target):\n    return [0, 0]")
    assert (wrong["verdict"], wrong["attempt_number"]) == ("Wrong Answer", 1)
    assert "cases" not in wrong and "stdout" not in wrong
    right = send(web, alice, GOOD)
    assert (right["verdict"], right["attempt_number"], right["passed"]) == ("Accepted", 2, 5)


def test_other_verdicts(web):
    dan = signup(web, "dan")
    assert send(web, dan, "def two_sum(a, b)\n    pass")["verdict"] == "Compile Error"
    assert send(web, dan, "def two_sum(a, b):\n    raise ValueError(a)")["verdict"] == "Runtime Error"
    assert send(web, dan, "def two_sum(a, b):\n    while True: pass")["verdict"] == "Time Limit Exceeded"
    assert send(web, dan, "def two_sum(a, b):\n    return bytearray(10**9)")["verdict"] == "Memory Limit Exceeded"
    assert send(web, dan, "x = 1")["verdict"] == "Runtime Error"
    assert send(web, dan, "print('a' * 200000)\n" + GOOD)["verdict"] == "Output Limit Exceeded"
    fake = "print('__JUDGE_RESULT__[]')\nimport os\nos._exit(0)"
    assert send(web, dan, fake)["verdict"] != "Accepted"


def test_run_shows_samples_and_is_not_recorded(web):
    erin = signup(web, "erin")
    result = send(web, erin, "def two_sum(n, t):\n    print('debug')\n    return [1, 0]", kind="run")
    assert result["total"] == 2 and result["stdout"].startswith("debug") and result["cases"][0]["passed"]
    assert web.get("/api/submissions", headers=erin).get_json() == []
    detail = web.get("/api/questions/two-sum", headers=erin).get_json()
    assert len(detail["samples"]) == 2 and "tests" not in detail


def test_leaderboard(web):
    bob = signup(web, "bob")
    assert send(web, bob, GOOD)["verdict"] == "Accepted"      # first try: ranks above alice
    send(web, bob, GOOD)                                      # solving again adds nothing
    board = web.get("/api/leaderboard").get_json()
    assert [(r["rank"], r["username"], r["score"], r["wrong_attempts"]) for r in board] == [
        (1, "bob", 100, 0), (2, "alice", 100, 1)]
    history = web.get("/api/submissions", headers=bob).get_json()
    assert [h["attempt_number"] for h in history] == [2, 1]


def test_attempt_numbers_under_concurrency(web):
    db = store.connect(URL)
    uid = store.create_user(db, "racer", "x")
    qid = store.find_question(db, "two-sum")["id"]
    with ThreadPoolExecutor(12) as pool:
        numbers = list(pool.map(
            lambda _: store.record_submission(db, uid, qid, "c", "Wrong Answer", 0, 5)[1], range(36)))
    assert sorted(numbers) == list(range(1, 37))
    db.close()
```

## 11. Monitoring

```bash
kubectl port-forward -n monitoring svc/grafana 3000:3000       # user admin
kubectl port-forward -n monitoring svc/prometheus 9090:9090
```

The "Mini LeetCode" dashboard adds `leetcode_submissions_total{verdict}` and `leetcode_signups_total` to the runner metrics.

## 12. Troubleshooting

| Symptom | Check |
|---|---|
| API pod not Ready | `kubectl logs -n code-runner deploy/code-runner-api`: usually the database URL |
| `postgres-0` Pending | `kubectl describe pvc -n code-runner` |
| `ImagePullBackOff` | `do-registry` Secret, `newName`, tag `leetcode-v1` |
| 429 | your previous run hasn't finished |
| 503 / 504 | runner pods are full or slow: `kubectl get events -n runner-jobs` |

## 13. Data, cost and teardown

Back up the database:

```bash
kubectl exec -n code-runner postgres-0 -- pg_dump -U leetcode leetcode > backup.sql
```

Cost is about the same as the runner (two nodes at about $24 each per month) plus a 1 GiB volume, which costs cents.

The volume is **not** removed with the cluster, so delete it first. This erases all data.

```bash
kubectl delete statefulset postgres -n code-runner
kubectl delete pvc data-postgres-0 -n code-runner
kubectl get pv                      # wait until it is gone
cd infra && pulumi destroy
```

## 14. Limits of this prototype

- The live leaderboard needs one replica and one worker. With more, add a Redis message queue (`SocketIO(message_queue=...)`) and possibly sticky sessions.
- One API replica and one PostgreSQL pod, with no automatic backups. A managed database is safer for real users.
- Tables are created with `CREATE TABLE IF NOT EXISTS`. Changing a column later needs a migration.
- Containers are not a hard security boundary. Use gVisor or Kata before opening this to strangers.
- Python only, and no contests or time windows yet.

## What was tested

| Check | Result |
|---|---|
| 6 API tests on a real PostgreSQL 16, with a fake cluster running the real wrapper: auth, verdicts, attempts, leaderboard, 36 concurrent inserts | passed |
| gunicorn start-up against PostgreSQL, readiness and metrics | worked |
| All manifests applied to a local Kubernetes 1.32 API server; API and PostgreSQL pod specs against `restricted` Pod Security; RBAC | accepted |
| Frontend JavaScript syntax | passed |
| Live leaderboard in headless Chromium under gunicorn: a new solver's row appeared without a click | passed |

**Not tested:** nothing has run on real nodes. The PostgreSQL pod and volume, NetworkPolicies, Docker build, `pulumi up`, the new dashboard panels and the rest of the web page in a browser are unverified.