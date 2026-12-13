# From Zero to a Million Users: Scaling a Flask + PostgreSQL Todo API on DigitalOcean

A complete, self-contained walkthrough. You will:

1. Build a **JWT-authenticated Todo API** in Flask with **two PostgreSQL tables** (`users`, `todos`).
2. Deploy it on one DigitalOcean Droplet.
3. Scale it stage by stage: separate database, load balancer + many app servers, read replicas + cache, sharding, managed services + Kubernetes.

Inspired by the ByteByteGo article [Scale from Zero to Millions of Users](https://bytebytego.com/courses/system-design-interview/scale-from-zero-to-millions-of-users) and the Alex Xu "From 0 to Millions" series.

> **Rules this guide follows**
> - **No "redo Steps X–Y".** Every step that needs commands shows them in full, even if you ran similar ones earlier.
> - **Every IP address is explained**: which server it belongs to, how to look it up, and exactly which file or command it goes into.
> - Every provisioning action shows the `doctl` CLI command and explains each flag. Console click-paths are given for the key ones.

### What differs from the earlier "CodeBox" guide (and why)

| Change | Reason |
|---|---|
| App is a Todo API on **PostgreSQL only** (no MongoDB/RabbitMQ) | You asked for two Postgres tables. A todo API has no background jobs, so a queue would be dead weight. |
| Uses system **Python 3.10** (`python3 -m venv`) | Ubuntu 22.04 does not ship `python3.11` in its default repos; the old command fails. |
| Replicas use `standby.signal` + `pg_basebackup -R` | `recovery.conf` was removed in PostgreSQL 12+. Ubuntu 22.04 ships PostgreSQL 14. |
| Firewalls use **tags**, outbound allows **UDP/ICMP** too | Tags auto-cover new droplets. Blocking outbound UDP breaks DNS, so `apt` and `git` fail. |
| Load balancer forwards to **Nginx on port 80** | In the old guide the LB targeted port 5000, but gunicorn listened only on `127.0.0.1`, so it was unreachable. |
| Private IPs are **looked up**, never guessed | DigitalOcean picks VPC IPs for you; `10.10.0.5` in a tutorial will not be yours. |

---

## 0.1 Region

Pick the region closest to your users. You are in India, so **`blr1` (Bangalore)** is the natural choice. Other examples: `nyc3`, `sfo3`, `lon1`, `fra1`, `sgp1`. Check availability with `doctl compute region list`. The guide stores this in a variable called `$REGION`.

## 0.2 What exists at the end of each stage

| Stage | Users | Infrastructure at the end of the stage | Approx. cost/month* |
|---|---|---|---|
| 1 | 0 → 1K | 1 droplet: Nginx + Flask + PostgreSQL | ~$6 |
| 2 | 1K → 10K | App droplet + separate DB droplet in a private VPC, backups | ~$18 |
| 3 | 10K → 100K | Load balancer + 3 app droplets + DB droplet | ~$42 |
| 4 | 100K → 500K | + Redis cache + 2 PostgreSQL read replicas | ~$72 |
| 5 | 500K → 1M | Database split into 4 shards + shard-index (old DB retired) | ~$90 |
| 6 | 1M+ | Managed PostgreSQL + Valkey, app on Kubernetes (DOKS) with autoscaling | $250+ |

\*Rough list prices at time of writing; check [digitalocean.com/pricing](https://www.digitalocean.com/pricing). **Destroy resources when done** (Appendix D).

Don't skip stages. One well-tuned 1 GB droplet really can serve thousands of users. Scale when your metrics tell you to, not before.

## 0.3 Conventions used in this guide

- Commands marked **(laptop)** run on your own computer. Commands marked **(droplet: name)** run after `ssh root@<ip>` into that server.
- `$VARIABLES` come from a helper file you create in Step 15, so IPs and IDs are looked up by name instead of copy-pasted.
- On a droplet, you'll sometimes type `export X='<paste>'`. This tells you which value from your laptop to paste, and the "📍 IP check" box tells you how to obtain it.

### The IP address map (read this once)

Every server has up to two IPs. **Public IP**: reachable from the internet (you SSH to it; users hit it). **Private IP**: only reachable from inside your VPC (servers talk to each other here: DB traffic, Redis, replication).

| Variable | Which server | Public or private | Look it up (laptop) | Where it gets used |
|---|---|---|---|---|
| `APP1_PUB` | `todo-app-1` | public | `pub todo-app-1` | SSH, curl tests |
| `DB_PRIV` | `todo-db-1` (PostgreSQL primary) | **private** | `priv todo-db-1` | `DATABASE_URL` in every app server's `.env`; `pg_basebackup` on replicas |
| `REPLICA1_PRIV`, `REPLICA2_PRIV` | `todo-db-replica-1/2` | **private** | `priv todo-db-replica-1` | `pg_hba.conf` on the primary (allow replication); `READ_DATABASE_URL` |
| `REDIS_PRIV` | `todo-redis-1` | **private** | `priv todo-redis-1` | `REDIS_URL` in app `.env` |
| `LB_IP` | `todo-lb` load balancer | public | `doctl compute load-balancer list` | What users and curl tests call |
| `SHARD_i_PRIV` | `todo-shard-0..3` | **private** | `priv todo-shard-0` | `SHARD_URLS` in app `.env` |
| `INDEX_PRIV` | `todo-shard-index` | **private** | `priv todo-shard-index` | `SHARD_INDEX_URL` in app `.env` |
| `MY_IP` | your laptop's internet IP | public | `curl -s https://api.ipify.org` | Firewall rule allowing SSH only from you |
| *the droplet's own private IP* | whichever droplet you're logged into | private | on that droplet: `curl -s http://169.254.169.254/metadata/v1/interfaces/private/0/ipv4/address` | `listen_addresses` / `bind` so a service listens on the private network |

The `169.254.169.254` address is DigitalOcean's **metadata service**, a link-local endpoint every droplet can call to learn facts about itself (IPs, region, ID). Handy because a droplet doesn't otherwise "know" its VPC address by name.

## 0.4 Core concepts in 60 seconds

| Term | Meaning |
|---|---|
| **Droplet** | A virtual machine (Linux server). Billed hourly, capped monthly. |
| **VPC** | Private network inside a region. Droplets in the same VPC talk over private IPs that never touch the public internet. |
| **Cloud Firewall** | Rules applied at DigitalOcean's network edge (before traffic reaches the OS). Attached by **tag** or droplet ID. |
| **Tag** | A label on a droplet (`todo-app`). Firewalls and load balancers can target a tag, so new droplets get covered automatically. |
| **Snapshot** | A saved disk image of a droplet; you create new droplets from it (a "golden image"). |
| **Load balancer** | A managed entry point that spreads requests across droplets and drops unhealthy ones. |
| **Managed database** | DigitalOcean runs PostgreSQL/Valkey for you: backups, failover, patching. |
| **DOKS** | DigitalOcean Kubernetes Service. |
| **`doctl`** | DigitalOcean's CLI. Everything in the web console can be done with it (except Spaces buckets). |

---
# Part A: Build the API (Steps 1–11)

You write the whole app now, including optional hooks (read replica, Redis cache, sharding) that stay **dormant until you set an environment variable** in a later stage. So you never need to rewrite code mid-journey, only change configuration.

| Env var | Stage that turns it on | Effect |
|---|---|---|
| `JWT_SECRET_KEY`, `DATABASE_URL` | 1 | Required. |
| `REDIS_URL` | 4 | Cache the todo list per user. |
| `READ_DATABASE_URL` | 4 | Send list/read queries to a replica. |
| `SHARD_URLS`, `SHARD_INDEX_URL` | 5 | Partition users across multiple databases. |

## Step 1: Create the project and a virtualenv

**(laptop)**
```bash
mkdir todo-api && cd todo-api
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
mkdir app
```
`python3 -m venv venv` creates an isolated Python environment in `./venv` so your dependencies don't pollute the system.

## Step 2: `requirements.txt`

```text
Flask==3.0.3
flask-jwt-extended==4.6.0
psycopg2-binary==2.9.9
redis==5.0.8
gunicorn==22.0.0
```
Then `pip install -r requirements.txt`.

## Step 3: Database schema

`schema.sql`: the **two tables**.
```sql
CREATE TABLE IF NOT EXISTS users (
    id            SERIAL PRIMARY KEY,
    email         VARCHAR(255) UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE IF NOT EXISTS todos (
    id         SERIAL PRIMARY KEY,
    user_id    INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title      VARCHAR(255) NOT NULL,
    done       BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX IF NOT EXISTS idx_todos_user ON todos(user_id);
```
`index_schema.sql`: only used in Stage 5 (sharding), a lookup table that maps email to user ID:
```sql
CREATE TABLE IF NOT EXISTS users_index (
    user_id SERIAL PRIMARY KEY,
    email   VARCHAR(255) UNIQUE NOT NULL
);
```

## Step 4: `app/config.py`

```python
import os
from datetime import timedelta


class Config:
    JWT_SECRET_KEY = os.environ["JWT_SECRET_KEY"]          # must be identical on every app server
    JWT_ACCESS_TOKEN_EXPIRES = timedelta(
        seconds=int(os.getenv("JWT_EXPIRES_SECONDS", "3600"))
    )

    DATABASE_URL = os.getenv("DATABASE_URL")                # the primary (reads + writes)
    READ_DATABASE_URL = os.getenv("READ_DATABASE_URL")      # Stage 4: a read replica

    # Stage 5: comma-separated list; position in the list = shard number
    SHARD_URLS = [u.strip() for u in os.getenv("SHARD_URLS", "").split(",") if u.strip()]
    SHARD_INDEX_URL = os.getenv("SHARD_INDEX_URL")

    REDIS_URL = os.getenv("REDIS_URL")                      # Stage 4: cache
    CACHE_TTL_SECONDS = int(os.getenv("CACHE_TTL_SECONDS", "30"))
```

## Step 5: `app/db.py` (connection pools and routing)

This file decides **which database each query goes to**. It's the only place that knows about replicas and shards.

```python
from contextlib import contextmanager

from flask import current_app
from psycopg2.extras import RealDictCursor
from psycopg2.pool import ThreadedConnectionPool

_pools = {}  # one pool per database URL, created lazily inside each gunicorn worker


def _get_pool(url):
    pool = _pools.get(url)
    if pool is None:
        pool = ThreadedConnectionPool(1, 5, dsn=url)
        _pools[url] = pool
    return pool


@contextmanager
def cursor(url):
    """Borrow a connection, yield a dict-cursor, commit on success, rollback on error."""
    pool = _get_pool(url)
    conn = pool.getconn()
    if conn.closed:                      # stale connection (e.g. DB restarted)
        pool.putconn(conn, close=True)
        conn = pool.getconn()
    try:
        with conn.cursor(cursor_factory=RealDictCursor) as cur:
            yield cur
        conn.commit()
    except Exception:
        conn.rollback()
        raise
    finally:
        pool.putconn(conn)


def sharded():
    return bool(current_app.config["SHARD_URLS"])


def shard_url(user_id):
    urls = current_app.config["SHARD_URLS"]
    return urls[user_id % len(urls)]     # the sharding rule: user_id modulo number of shards


def write_url(user_id=None):
    """Where writes (and read-your-own-write reads) go."""
    if sharded():
        return shard_url(user_id)
    return current_app.config["DATABASE_URL"]


def read_url(user_id=None, fresh=False):
    """Where ordinary reads go. Falls back to the primary if no replica is configured."""
    if sharded():
        return shard_url(user_id)
    cfg = current_app.config
    if fresh:
        return cfg["DATABASE_URL"]
    return cfg["READ_DATABASE_URL"] or cfg["DATABASE_URL"]
```

## Step 6: `app/cache.py` (optional Redis cache)

```python
import json

import redis
from flask import current_app

_client = None


def _redis():
    global _client
    url = current_app.config.get("REDIS_URL")
    if not url:
        return None
    if _client is None:
        _client = redis.Redis.from_url(url, decode_responses=True, socket_timeout=1)
    return _client


def get_json(key):
    r = _redis()
    if r is None:
        return None
    try:
        raw = r.get(key)
        return json.loads(raw) if raw is not None else None
    except redis.RedisError:
        return None                      # cache down? just fall through to the database


def set_json(key, value):
    r = _redis()
    if r is None:
        return
    try:
        r.setex(key, current_app.config["CACHE_TTL_SECONDS"], json.dumps(value))
    except redis.RedisError:
        pass


def delete(key):
    r = _redis()
    if r is None:
        return
    try:
        r.delete(key)
    except redis.RedisError:
        pass
```

## Step 7: `app/auth.py` (register and login)

```python
import psycopg2.errors
from flask import Blueprint, current_app, jsonify, request
from flask_jwt_extended import create_access_token
from werkzeug.security import check_password_hash, generate_password_hash

from . import db

bp = Blueprint("auth", __name__)


def _credentials():
    data = request.get_json(silent=True) or {}
    return (data.get("email") or "").strip().lower(), data.get("password") or ""


def _register_sharded(email, pw_hash):
    """Allocate a globally unique user_id from the index DB, then store the user on its shard."""
    index_url = current_app.config["SHARD_INDEX_URL"]
    with db.cursor(index_url) as cur:
        cur.execute("INSERT INTO users_index (email) VALUES (%s) RETURNING user_id", (email,))
        user_id = cur.fetchone()["user_id"]
    try:
        with db.cursor(db.shard_url(user_id)) as cur:
            cur.execute(
                "INSERT INTO users (id, email, password_hash) VALUES (%s, %s, %s)",
                (user_id, email, pw_hash),
            )
    except Exception:
        with db.cursor(index_url) as cur:          # undo the index entry
            cur.execute("DELETE FROM users_index WHERE user_id = %s", (user_id,))
        raise
    return user_id


@bp.post("/register")
def register():
    email, password = _credentials()
    if "@" not in email or len(email) > 255:
        return jsonify(error="a valid email is required"), 400
    if len(password) < 8:
        return jsonify(error="password must be at least 8 characters"), 400

    pw_hash = generate_password_hash(password)
    try:
        if db.sharded():
            user_id = _register_sharded(email, pw_hash)
        else:
            with db.cursor(db.write_url()) as cur:
                cur.execute(
                    "INSERT INTO users (email, password_hash) VALUES (%s, %s) RETURNING id",
                    (email, pw_hash),
                )
                user_id = cur.fetchone()["id"]
    except psycopg2.errors.UniqueViolation:
        return jsonify(error="email already registered"), 409
    return jsonify(id=user_id, email=email), 201


@bp.post("/login")
def login():
    email, password = _credentials()

    # Login always reads the PRIMARY (never a replica): a user who registers and logs in
    # one second later must not be rejected because of replication lag.
    if db.sharded():
        with db.cursor(current_app.config["SHARD_INDEX_URL"]) as cur:
            cur.execute("SELECT user_id FROM users_index WHERE email = %s", (email,))
            row = cur.fetchone()
        if row is None:
            return jsonify(error="invalid credentials"), 401
        user_id = row["user_id"]
        with db.cursor(db.shard_url(user_id)) as cur:
            cur.execute("SELECT id, password_hash FROM users WHERE id = %s", (user_id,))
            user = cur.fetchone()
    else:
        with db.cursor(db.write_url()) as cur:
            cur.execute("SELECT id, password_hash FROM users WHERE email = %s", (email,))
            user = cur.fetchone()

    if user is None or not check_password_hash(user["password_hash"], password):
        return jsonify(error="invalid credentials"), 401

    token = create_access_token(identity=str(user["id"]))
    return jsonify(access_token=token)
```

## Step 8: `app/todos.py` (CRUD, all scoped to the logged-in user)

```python
from flask import Blueprint, jsonify, request
from flask_jwt_extended import get_jwt_identity, jwt_required

from . import cache, db

bp = Blueprint("todos", __name__)
COLS = "id, title, done, created_at, updated_at"


def _uid():
    return int(get_jwt_identity())


def _out(row):
    row = dict(row)
    row["created_at"] = row["created_at"].isoformat()
    row["updated_at"] = row["updated_at"].isoformat()
    return row


def _list_key(uid):
    return f"todos:{uid}"


def _valid_title(title):
    return isinstance(title, str) and 0 < len(title.strip()) <= 255


@bp.get("")
@jwt_required()
def list_todos():
    uid = _uid()
    fresh = request.args.get("fresh") == "1"       # ?fresh=1 skips cache and replica
    if not fresh:
        cached = cache.get_json(_list_key(uid))
        if cached is not None:
            resp = jsonify(cached)
            resp.headers["X-Cache"] = "HIT"
            return resp
    with db.cursor(db.read_url(uid, fresh)) as cur:
        cur.execute(
            f"SELECT {COLS} FROM todos WHERE user_id = %s ORDER BY id DESC LIMIT 200", (uid,)
        )
        items = [_out(r) for r in cur.fetchall()]
    if not fresh:
        cache.set_json(_list_key(uid), items)
    resp = jsonify(items)
    resp.headers["X-Cache"] = "BYPASS" if fresh else "MISS"
    return resp


@bp.post("")
@jwt_required()
def create_todo():
    title = (request.get_json(silent=True) or {}).get("title")
    if not _valid_title(title):
        return jsonify(error="title is required (max 255 chars)"), 400
    uid = _uid()
    with db.cursor(db.write_url(uid)) as cur:
        cur.execute(
            f"INSERT INTO todos (user_id, title) VALUES (%s, %s) RETURNING {COLS}",
            (uid, title.strip()),
        )
        row = cur.fetchone()
    cache.delete(_list_key(uid))
    return jsonify(_out(row)), 201


@bp.get("/<int:todo_id>")
@jwt_required()
def get_todo(todo_id):
    uid = _uid()
    fresh = request.args.get("fresh") == "1"
    with db.cursor(db.read_url(uid, fresh)) as cur:
        cur.execute(
            f"SELECT {COLS} FROM todos WHERE id = %s AND user_id = %s", (todo_id, uid)
        )
        row = cur.fetchone()
    if row is None:
        return jsonify(error="not found"), 404
    return jsonify(_out(row))


@bp.put("/<int:todo_id>")
@jwt_required()
def update_todo(todo_id):
    data = request.get_json(silent=True) or {}
    title, done = data.get("title"), data.get("done")
    if title is None and done is None:
        return jsonify(error="provide title and/or done"), 400
    if title is not None and not _valid_title(title):
        return jsonify(error="invalid title"), 400
    if done is not None and not isinstance(done, bool):
        return jsonify(error="done must be true or false"), 400
    uid = _uid()
    with db.cursor(db.write_url(uid)) as cur:
        cur.execute(
            f"""UPDATE todos
                   SET title = COALESCE(%s, title),
                       done = COALESCE(%s, done),
                       updated_at = now()
                 WHERE id = %s AND user_id = %s
             RETURNING {COLS}""",
            (title.strip() if title else None, done, todo_id, uid),
        )
        row = cur.fetchone()
    if row is None:
        return jsonify(error="not found"), 404
    cache.delete(_list_key(uid))
    return jsonify(_out(row))


@bp.delete("/<int:todo_id>")
@jwt_required()
def delete_todo(todo_id):
    uid = _uid()
    with db.cursor(db.write_url(uid)) as cur:
        cur.execute("DELETE FROM todos WHERE id = %s AND user_id = %s RETURNING id", (todo_id, uid))
        row = cur.fetchone()
    if row is None:
        return jsonify(error="not found"), 404
    cache.delete(_list_key(uid))
    return "", 204
```

## Step 9: `app/__init__.py` and `wsgi.py`

`app/__init__.py`:
```python
import socket

from flask import Flask, jsonify
from flask_jwt_extended import JWTManager

from . import db
from .config import Config

jwt = JWTManager()
HOSTNAME = socket.gethostname()


def create_app():
    app = Flask(__name__)
    app.config.from_object(Config)
    jwt.init_app(app)

    from .auth import bp as auth_bp
    from .todos import bp as todos_bp

    app.register_blueprint(auth_bp, url_prefix="/api/auth")
    app.register_blueprint(todos_bp, url_prefix="/api/todos")

    @app.get("/healthz")                 # liveness: "is this process up?" (load balancer uses it)
    def healthz():
        return jsonify(status="ok", host=HOSTNAME)

    @app.get("/readyz")                  # readiness: "can I reach the database?"
    def readyz():
        try:
            url = app.config["SHARD_INDEX_URL"] if db.sharded() else app.config["DATABASE_URL"]
            with db.cursor(url) as cur:
                cur.execute("SELECT 1")
            return jsonify(status="ready")
        except Exception:
            return jsonify(status="database unavailable"), 503

    @app.after_request
    def add_server_header(resp):         # lets you SEE load balancing in curl output
        resp.headers["X-Served-By"] = HOSTNAME
        return resp

    return app
```
`wsgi.py` (gunicorn's entry point):
```python
from app import create_app

app = create_app()
```

> **Why `/healthz` doesn't touch the database:** if it did, one database hiccup would make the load balancer mark *every* app server unhealthy and take the whole site down. Liveness answers "is the process alive?"; `/readyz` answers "is the database reachable?"

## Step 10: Run and test locally

**(laptop)**
```bash
docker run -d --name todo-pg -e POSTGRES_USER=todo -e POSTGRES_PASSWORD=todo \
  -e POSTGRES_DB=todo -p 5432:5432 postgres:14
sleep 5
docker exec -i todo-pg psql -U todo -d todo < schema.sql

export JWT_SECRET_KEY=dev-secret
export DATABASE_URL=postgresql://todo:todo@localhost:5432/todo
python -m flask --app wsgi run --port 5000 --debug
```
In another terminal (install `jq` first: `brew install jq` or `sudo apt install jq`):
```bash
BASE=http://localhost:5000
curl -s -X POST $BASE/api/auth/register -H 'Content-Type: application/json' \
  -d '{"email":"me@example.com","password":"password123"}'

TOKEN=$(curl -s -X POST $BASE/api/auth/login -H 'Content-Type: application/json' \
  -d '{"email":"me@example.com","password":"password123"}' | jq -r .access_token)

curl -s -X POST $BASE/api/todos -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' -d '{"title":"learn scaling"}'
curl -s $BASE/api/todos -H "Authorization: Bearer $TOKEN" | jq
curl -s -X PUT $BASE/api/todos/1 -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' -d '{"done":true}'
curl -s -X DELETE $BASE/api/todos/1 -H "Authorization: Bearer $TOKEN" -i | head -1   # 204
curl -s $BASE/api/todos                                                              # 401 without a token
```
Endpoints:

| Method + path | Auth | Purpose |
|---|---|---|
| `POST /api/auth/register` | none | `{email, password}` → 201 |
| `POST /api/auth/login` | none | → `{access_token}` |
| `GET /api/todos` | JWT | list your todos (`?fresh=1` bypasses cache/replica) |
| `POST /api/todos` | JWT | `{title}` |
| `GET/PUT/DELETE /api/todos/<id>` | JWT | read / update `{title?, done?}` / delete |
| `GET /healthz`, `GET /readyz` | none | liveness / readiness |

## Step 11: Push to GitHub

Create `.gitignore`:
```text
venv/
__pycache__/
.env
```
Add `migrate_to_shards.py` later (Stage 5), it lives in the same repo. Then **(laptop)**:
```bash
git init && git add . && git commit -m "todo api"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/todo-api.git
git push -u origin main
```
(Create the empty repo on github.com first. Use a **public** repo for simplicity, since secrets live in `.env`, never in git. For a private repo, add a read-only *deploy key* to each droplet.)

Stop the local test database when done: `docker rm -f todo-pg`.

---
# Part B: Account, Tooling & SSH (Steps 12–15)

## Step 12: Create your DigitalOcean account

Sign up at digitalocean.com → **Settings → Billing** → add a payment method. Droplets bill hourly, capped at the monthly price.

## Step 13: Install and authenticate `doctl`

**Console (get an API token):** left sidebar → **API → Tokens → Generate New Token** → name `todo-cli`, scope **Full Access** (Read+Write is not enough to create everything) → copy the token (shown once).

**(laptop)**
```bash
# macOS
brew install doctl
# Linux
sudo snap install doctl        # or download from github.com/digitalocean/doctl/releases

doctl auth init                # paste the token when prompted
doctl account get              # prints your email/limits if authentication worked
```
- `doctl auth init` stores the token in `~/.config/doctl/config.yaml`.
- `doctl account get` is the quickest "am I logged in?" test.

## Step 14: SSH key

An SSH key lets you log in without a password. You keep the private half; DigitalOcean installs the public half on every droplet you create.

**(laptop)**
```bash
ssh-keygen -t ed25519 -C "you@example.com"      # accept defaults; set a passphrase
cat ~/.ssh/id_ed25519.pub                       # the PUBLIC key (safe to share)
```
**Console:** **Settings → Security → SSH Keys → Add SSH Key** → paste the public key → name `todo-key`.
**CLI:**
```bash
doctl compute ssh-key import todo-key --public-key-file ~/.ssh/id_ed25519.pub
doctl compute ssh-key list --format ID,Name,FingerPrint
```
`--format` chooses output columns. The **fingerprint** is what you pass to `doctl compute droplet create --ssh-keys`.

## Step 15: Helper file and secrets

Create `~/todo-env.sh` **(laptop)**. You'll `source` it in every new terminal. It defines variables and small functions so you never copy IPs by hand.

```bash
cat > ~/todo-env.sh <<'EOF'
# source ~/todo-env.sh      <- run this in every new terminal
export REGION=blr1                        # change to nyc3, sfo3, lon1, ... if you prefer
export VPC_CIDR=10.10.0.0/16              # the private network range (created in Step 16)
export MY_IP=$(curl -s https://api.ipify.org)   # YOUR laptop's public IP (for SSH firewall rules)

# Outbound rules: allow ALL outbound TCP/UDP/ICMP. (UDP is needed for DNS; without it apt/git fail.)
export OUT_RULES="protocol:tcp,ports:all,address:0.0.0.0/0,address:::/0 protocol:udp,ports:all,address:0.0.0.0/0,address:::/0 protocol:icmp,address:0.0.0.0/0,address:::/0"

# --- lookup helpers: name in, IP/ID out ---
pub()   { doctl compute droplet get "$1" --format PublicIPv4  --no-header; }   # public IP of a droplet
priv()  { doctl compute droplet get "$1" --format PrivateIPv4 --no-header; }   # private (VPC) IP
did()   { doctl compute droplet get "$1" --format ID --no-header; }            # droplet ID
fwid()  { doctl compute firewall list --format ID,Name --no-header | awk -v n="$1" '$2==n{print $1}'; }
lbid()  { doctl compute load-balancer list --format ID,Name --no-header | awk -v n="$1" '$2==n{print $1}'; }
lbip()  { doctl compute load-balancer list --format IP,Name --no-header | awk -v n="$1" '$2==n{print $1}'; }

export VPC_ID=$(doctl vpcs list --format ID,Name --no-header 2>/dev/null | awk '$2=="todo-network"{print $1}')
export FP=$(doctl compute ssh-key list --format FingerPrint,Name --no-header 2>/dev/null | awk '$2=="todo-key"{print $1}')
[ -f ~/.todo-secrets ] && source ~/.todo-secrets
EOF
```
Generate secrets **once**:
```bash
cat > ~/.todo-secrets <<EOF
export JWT_SECRET=$(openssl rand -hex 32)
export DB_PASS=$(openssl rand -hex 16)
export REPL_PASS=$(openssl rand -hex 16)
export REDIS_PASS=$(openssl rand -hex 16)
EOF
chmod 600 ~/.todo-secrets
source ~/todo-env.sh
```
- `openssl rand -hex N` prints N random bytes as hex. Hex passwords avoid special characters that would break connection URLs.
- `JWT_SECRET` signs login tokens, and **every app server must use the same value**, or a token issued by server A is rejected by server B.
- Save a copy of `~/.todo-secrets` in a password manager.

---

# Part C: Stage 1: One Server (0 → 1,000 users)

Everything on one droplet: Nginx → gunicorn/Flask → PostgreSQL.

## Step 16: Create the VPC and tags

A VPC created *before* your first droplet means you never have to move or rebuild servers later. We won't *need* it until Stage 2, but it costs nothing.

**Console:** **Networking → VPC → Create VPC** → name `todo-network` → region → IP range `10.10.0.0/16` → Create.
**CLI (laptop):**
```bash
source ~/todo-env.sh
doctl vpcs create --name todo-network --region $REGION --ip-range $VPC_CIDR
source ~/todo-env.sh        # re-source so $VPC_ID is now filled in
echo $VPC_ID

doctl compute tag create todo-app
```
- `--ip-range 10.10.0.0/16` reserves ~65,000 private addresses for your droplets. DigitalOcean hands them out automatically, and **you do not choose a droplet's private IP**, which is why the guide always looks them up.
- `doctl compute tag create` makes a label; the firewall in the next step attaches to it.

## Step 17: Create the app firewall (before the droplet exists)

**Console:** **Networking → Firewalls → Create Firewall** → inbound: SSH (22) from *your IP*, HTTP (80) from All IPv4/IPv6 → outbound: all → apply to tag `todo-app`.
**CLI (laptop):**
```bash
doctl compute firewall create \
  --name todo-app-fw \
  --tag-names todo-app \
  --inbound-rules "protocol:tcp,ports:22,address:$MY_IP/32 protocol:tcp,ports:80,address:0.0.0.0/0,address:::/0" \
  --outbound-rules "$OUT_RULES"
```
| Part | Meaning |
|---|---|
| `--tag-names todo-app` | Applies to every droplet carrying that tag, including future ones |
| `--inbound-rules "…"` | Space-separated list of rules. Each is `protocol:…,ports:…,address:…` |
| `address:$MY_IP/32` | `/32` = exactly one IP, so only you can SSH in (use `/128` if `echo $MY_IP` shows an IPv6 address) |
| `address:0.0.0.0/0,address:::/0` | "everyone" (IPv4 and IPv6) |

> If your home IP changes you'll lock yourself out of SSH. Fix: Console → droplet → **Access → Launch Droplet Console**, or update the rule with the new `$MY_IP` (Step 39 shows `firewall update`).

## Step 18: Create the droplet

**Console:** **Create → Droplets** → region → image **Ubuntu 22.04 (LTS) x64** → **Basic / Regular / $6 (1 vCPU, 1 GB)** → VPC `todo-network` → authentication **SSH Key** `todo-key` → tag `todo-app` → hostname `todo-app-1` → Create.
**CLI (laptop):**
```bash
doctl compute droplet create todo-app-1 \
  --region $REGION \
  --image ubuntu-22-04-x64 \
  --size s-1vcpu-1gb \
  --ssh-keys $FP \
  --vpc-uuid $VPC_ID \
  --tag-names todo-app \
  --enable-monitoring \
  --wait

doctl compute droplet list --format ID,Name,PublicIPv4,PrivateIPv4,Tags,Status
```
| Flag | Meaning |
|---|---|
| `--image ubuntu-22-04-x64` | OS image slug (list with `doctl compute image list-distribution`). 22.04 pinned because its PostgreSQL 14 paths are used throughout. |
| `--size s-1vcpu-1gb` | CPU/RAM slug. `s-` = shared CPU. List: `doctl compute size list`. |
| `--ssh-keys $FP` | Installs your key. The fingerprint came from Step 14. |
| `--vpc-uuid $VPC_ID` | Places the droplet in your private network. |
| `--enable-monitoring` | Installs DO's metrics agent (free CPU/RAM/disk graphs). |
| `--wait` | Blocks until the droplet is active. |

## Step 19: Connect and update the OS

**(laptop)**
```bash
APP1_PUB=$(pub todo-app-1); echo $APP1_PUB
ssh root@$APP1_PUB
```
Type `yes` for the fingerprint prompt. (Connection refused? Wait 30 seconds; the droplet is still booting.)

📍 **IP check:** `APP1_PUB` is the **public** IP of `todo-app-1`, found by `pub todo-app-1` (which wraps `doctl compute droplet get todo-app-1 --format PublicIPv4`).

**(droplet: todo-app-1)**
```bash
apt-get update -y
DEBIAN_FRONTEND=noninteractive apt-get upgrade -y
```
`apt-get update` refreshes the package list; `upgrade` installs security fixes.

## Step 20: Install the software

**(droplet: todo-app-1)**
```bash
apt-get install -y python3-venv python3-pip git curl nginx \
  postgresql postgresql-contrib postgresql-client
systemctl status postgresql nginx --no-pager | head -20
```
Packages: **nginx** (public web server and reverse proxy), **postgresql** (database server), **postgresql-client** (the `psql`, `pg_dump`, `pg_restore` tools; you'll use them on this droplet through every later stage), **python3-venv/pip/git** (to run and fetch the app).

## Step 21: Create the application database and user

**(droplet: todo-app-1)**
```bash
export DB_PASS='<paste the output of: echo $DB_PASS   on your laptop>'

sudo -u postgres psql <<SQL
CREATE USER todo WITH PASSWORD '$DB_PASS';
CREATE DATABASE todo OWNER todo;
SQL
```
`sudo -u postgres` runs the command as the `postgres` OS user, which Postgres trusts for local admin access. The unquoted `<<SQL` heredoc lets the shell substitute `$DB_PASS` into the SQL.

## Step 22: Deploy the code

**(droplet: todo-app-1)**
```bash
export GIT_URL='https://github.com/YOUR_USERNAME/todo-api.git'

useradd --system --home-dir /opt/todo-api --shell /usr/sbin/nologin todoapp
git clone $GIT_URL /opt/todo-api
python3 -m venv /opt/todo-api/venv
/opt/todo-api/venv/bin/pip install -r /opt/todo-api/requirements.txt
chown -R todoapp:todoapp /opt/todo-api
```
`useradd --system … nologin` creates an unprivileged account the app will run as. If the app is ever compromised, the attacker is not root.

## Step 23: Environment file and schema

**(droplet: todo-app-1)**
```bash
export JWT_SECRET='<paste: echo $JWT_SECRET on laptop>'
export DB_PASS='<paste: echo $DB_PASS on laptop>'     # skip if still set from Step 21

cat > /opt/todo-api/.env <<EOF
JWT_SECRET_KEY=$JWT_SECRET
DATABASE_URL=postgresql://todo:$DB_PASS@127.0.0.1:5432/todo
EOF
chmod 600 /opt/todo-api/.env

psql "postgresql://todo:$DB_PASS@127.0.0.1:5432/todo" -f /opt/todo-api/schema.sql
```
Expected output: `CREATE TABLE`, `CREATE TABLE`, `CREATE INDEX`. `127.0.0.1` = "this same machine." In Stage 2 this becomes the database droplet's private IP.

## Step 24: Run the app forever with systemd

**(droplet: todo-app-1)**
```bash
cat > /etc/systemd/system/todo-api.service <<'EOF'
[Unit]
Description=Todo API (gunicorn)
After=network.target postgresql.service

[Service]
User=todoapp
Group=todoapp
WorkingDirectory=/opt/todo-api
EnvironmentFile=/opt/todo-api/.env
ExecStart=/opt/todo-api/venv/bin/gunicorn --workers 3 --bind 127.0.0.1:5000 --timeout 30 --access-logfile - wsgi:app
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now todo-api
systemctl status todo-api --no-pager
curl -s http://127.0.0.1:5000/healthz
```
| Command | Meaning |
|---|---|
| `daemon-reload` | Make systemd re-read unit files |
| `enable --now` | Start at boot **and** start immediately |
| `--workers 3` | Rule of thumb: 2×CPUs + 1 |
| `--bind 127.0.0.1:5000` | Listen only locally; Nginx is the public face |
| `Restart=always` | Auto-restart on crash |

## Step 25: Put Nginx in front

**(droplet: todo-app-1)**
```bash
cat > /etc/nginx/sites-available/todo <<'EOF'
server {
    listen 80 default_server;
    server_name _;
    client_max_body_size 1m;

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 35s;
    }
}
EOF
rm -f /etc/nginx/sites-enabled/default
ln -s /etc/nginx/sites-available/todo /etc/nginx/sites-enabled/todo
nginx -t && systemctl restart nginx
```
`server_name _` means "any hostname/IP" (so the same config works behind a load balancer later). `nginx -t` tests the config before applying. Log out with `exit`.

## Step 26: Test Stage 1 end to end

**(laptop)**
```bash
source ~/todo-env.sh
BASE=http://$(pub todo-app-1)

curl -s $BASE/healthz
curl -s -X POST $BASE/api/auth/register -H 'Content-Type: application/json' \
  -d '{"email":"test@example.com","password":"password123"}'
TOKEN=$(curl -s -X POST $BASE/api/auth/login -H 'Content-Type: application/json' \
  -d '{"email":"test@example.com","password":"password123"}' | jq -r .access_token)
curl -s -X POST $BASE/api/todos -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' -d '{"title":"first todo on DigitalOcean"}'
curl -s $BASE/api/todos -H "Authorization: Bearer $TOKEN" | jq
```
You should see your todo in the list. **Stage 1 works.**

> ⚠️ Over plain HTTP, passwords and JWTs travel unencrypted. Do Step 28 (HTTPS) before real users arrive.

## Step 27: Troubleshooting Stage 1

| Symptom | Check |
|---|---|
| `curl: connection refused` / timeout | `systemctl status nginx` on the droplet; confirm firewall allows port 80: `doctl compute firewall list` |
| `502 Bad Gateway` | `systemctl status todo-api`, then `journalctl -u todo-api -n 50 --no-pager` |
| Service crash-loops with `KeyError: 'JWT_SECRET_KEY'` | `.env` missing or wrong path; `cat /opt/todo-api/.env` |
| `password authentication failed for user "todo"` | `DB_PASS` in `.env` differs from the one used in `CREATE USER`; reset: `sudo -u postgres psql -c "ALTER USER todo PASSWORD '...'"` |
| `relation "users" does not exist` | Schema not applied (second half of Step 23) |
| SSH timeout | `$MY_IP` changed; update the firewall or use the web console |

## Step 28 (optional but recommended): HTTPS with a domain

Needs a domain. Create an **A record** `api.yourdomain.com → <todo-app-1 public IP>` (Console: **Networking → Domains**, or `doctl compute domain create yourdomain.com` then `doctl compute domain records create yourdomain.com --record-type A --record-name api --record-data <ip>`).

**(droplet: todo-app-1)**
```bash
apt-get install -y certbot python3-certbot-nginx
certbot --nginx -d api.yourdomain.com --agree-tos -m you@example.com --redirect
```
Certbot gets a free Let's Encrypt certificate, edits Nginx for HTTPS, and sets up auto-renewal. (From Stage 3 on, HTTPS is terminated at the load balancer instead; Step 42.)

---
# Part D: Stage 2: Separate Database Server (1K → 10K users)

**Why:** the database and the app fight over the same 1 GB of RAM and CPU, and if the droplet dies you lose both app and data. Splitting them lets each be sized, secured, and backed up independently.

```
Internet ──► [todo-app-1: Nginx + Flask] ──private IP──► [todo-db-1: PostgreSQL]
                         └────────────── VPC 10.10.0.0/16 ──────────────┘
```

## Step 29: Create the database tag and firewall (before the droplet)

**(laptop)**
```bash
source ~/todo-env.sh
doctl compute tag create todo-db

doctl compute firewall create \
  --name todo-db-fw \
  --tag-names todo-db \
  --inbound-rules "protocol:tcp,ports:22,address:$MY_IP/32 protocol:tcp,ports:5432,address:$VPC_CIDR" \
  --outbound-rules "$OUT_RULES"
```
This firewall lets **PostgreSQL (5432) in only from inside the VPC** (`$VPC_CIDR`, i.e. `10.10.0.0/16`) and SSH only from you. The database is unreachable from the internet at the network level, even before we configure Postgres itself. Every future database droplet (replicas, shards) gets the same protection just by carrying the `todo-db` tag.

## Step 30: Create the database droplet

**Console:** Create → Droplets → same region → Ubuntu 22.04 → **$12/mo (1 vCPU, 2 GB)** → VPC `todo-network` → SSH key → tag `todo-db` → hostname `todo-db-1`.
**CLI (laptop):**
```bash
doctl compute droplet create todo-db-1 \
  --region $REGION --image ubuntu-22-04-x64 --size s-1vcpu-2gb \
  --ssh-keys $FP --vpc-uuid $VPC_ID --tag-names todo-db \
  --enable-monitoring --wait

doctl compute droplet list --format ID,Name,PublicIPv4,PrivateIPv4,Tags
```
Example output (**yours will differ**):
```
ID         Name         Public IPv4     Private IPv4   Tags
4200001    todo-app-1   143.110.x.x     10.10.0.2      todo-app
4200002    todo-db-1    143.110.y.y     10.10.0.3      todo-db
```
📍 **IP check:** the **private IPv4** of `todo-db-1` is the value called `DB_PRIV` everywhere from now on. Print it any time with `priv todo-db-1`.

## Step 31: Install and configure PostgreSQL on the database droplet

**(laptop)**
```bash
echo "DB public IP (for SSH): $(pub todo-db-1)"
echo "DB_PASS: $DB_PASS"
ssh root@$(pub todo-db-1)
```
**(droplet: todo-db-1)**
```bash
apt-get update -y
DEBIAN_FRONTEND=noninteractive apt-get upgrade -y
apt-get install -y postgresql postgresql-contrib

export DB_PASS='<paste from laptop>'

# This droplet's OWN private IP, read from DigitalOcean's metadata service:
export MY_PRIV=$(curl -s http://169.254.169.254/metadata/v1/interfaces/private/0/ipv4/address)
echo "I am listening on $MY_PRIV"        # e.g. 10.10.0.3 (this is the same number as DB_PRIV)

# 1) Tell PostgreSQL to listen on the private network (default is localhost only)
cat > /etc/postgresql/14/main/conf.d/todo.conf <<EOF
listen_addresses = 'localhost,$MY_PRIV'
max_connections = 200
shared_buffers = 512MB
EOF

# 2) Allow the database user "todo" to log in to database "todo" from inside the VPC
echo "host todo todo 10.10.0.0/16 scram-sha-256" >> /etc/postgresql/14/main/pg_hba.conf

systemctl restart postgresql

# 3) Create the user and database
sudo -u postgres psql <<SQL
CREATE USER todo WITH PASSWORD '$DB_PASS';
CREATE DATABASE todo OWNER todo;
SQL
```
| Setting | Why |
|---|---|
| `conf.d/todo.conf` | Ubuntu's `postgresql.conf` includes this directory, so your overrides live in one file and never touch the original |
| `listen_addresses` | Which network interfaces Postgres accepts connections on. `localhost` + the private IP, **not** the public one |
| `pg_hba.conf` line | Host-based authentication: `host <database> <user> <client address range> <method>`. `10.10.0.0/16` = any VPC member; `scram-sha-256` = secure password check |
| `shared_buffers` | Postgres's memory cache, about 25% of RAM |

Verify from the droplet itself: `psql "postgresql://todo:$DB_PASS@$MY_PRIV:5432/todo" -c "SELECT 1"`. Then `exit`.

## Step 32: Migrate the data (maintenance window)

**(laptop)**: stop the app so nothing writes during the copy, then gather the IPs.
```bash
APP1_PUB=$(pub todo-app-1)
echo "DB_PRIV = $(priv todo-db-1)"       # you need this value in the next block
ssh root@$APP1_PUB "systemctl stop todo-api"
ssh root@$APP1_PUB
```
**(droplet: todo-app-1)**
```bash
export DB_PASS='<paste from laptop>'
export DB_PRIV='<paste the "DB_PRIV =" value printed above>'

# dump the local database in PostgreSQL's compressed "custom" format
sudo -u postgres pg_dump -Fc todo > /tmp/todo.dump

# restore it into the new server over the private network
PGPASSWORD=$DB_PASS pg_restore -h $DB_PRIV -U todo -d todo --no-owner /tmp/todo.dump

# check: row counts should match the old database
PGPASSWORD=$DB_PASS psql -h $DB_PRIV -U todo -d todo -c "SELECT (SELECT count(*) FROM users) users, (SELECT count(*) FROM todos) todos;"
sudo -u postgres psql -d todo -c "SELECT (SELECT count(*) FROM users) users, (SELECT count(*) FROM todos) todos;"
```
`-Fc` = custom format, `--no-owner` = don't try to reassign object owners (the `todo` user owns everything), `-h` = which host to connect to (here: the **private IP** of the DB droplet, which is why this works only inside the VPC).

## Step 33: Point the app at the new database

**(droplet: todo-app-1)**
```bash
# DB_PASS and DB_PRIV are still set from Step 32
sed -i "s|^DATABASE_URL=.*|DATABASE_URL=postgresql://todo:$DB_PASS@$DB_PRIV:5432/todo|" /opt/todo-api/.env
cat /opt/todo-api/.env                          # confirm the URL now contains the private IP

systemctl start todo-api
curl -s http://127.0.0.1/readyz                 # {"status":"ready"} means the app can reach the DB

# retire the local database (don't uninstall yet; keep it as a fallback for a few days)
systemctl disable --now postgresql
```
The URL format is `postgresql://USER:PASSWORD@HOST:PORT/DBNAME`. 📍 `HOST` here = **`DB_PRIV`, the private IP of `todo-db-1`**.

## Step 34: Nightly backups

**(droplet: todo-db-1)**
```bash
cat > /usr/local/bin/pg-backup.sh <<'EOF'
#!/bin/bash
set -euo pipefail
mkdir -p /var/backups/postgres
sudo -u postgres pg_dump -Fc todo > /var/backups/postgres/todo-$(date +%F).dump
find /var/backups/postgres -name 'todo-*.dump' -mtime +7 -delete
EOF
chmod +x /usr/local/bin/pg-backup.sh
echo "0 2 * * * root /usr/local/bin/pg-backup.sh" > /etc/cron.d/pg-backup
/usr/local/bin/pg-backup.sh && ls -lh /var/backups/postgres
```
Also enable DigitalOcean's whole-droplet backups **(laptop)**:
```bash
doctl compute droplet-action enable-backups $(did todo-db-1)
```
(Weekly full-disk backups, +20% of droplet price.) Dumps stored on the same droplet die with it, so occasionally copy them somewhere else (`scp`, or a Spaces bucket).

## Step 35: Re-test Stage 2

Run the Step 26 test block again. Log in as the user you registered *before* the migration. If it still works, your data came across.

---

# Part E: Stage 3: Load Balancer + Multiple App Servers (10K → 100K users)

**Why:** one app server is a CPU ceiling and a single point of failure. Because the API is **stateless** (JWT tokens carry identity; nothing is stored in server memory), any server can answer any request, so we simply clone it and spread traffic.

```
                       ┌► todo-app-1 ┐
Internet ─► todo-lb ───┼► todo-app-2 ┼──private──► todo-db-1
                       └► todo-app-3 ┘
```

## Step 36: Snapshot the app droplet (the "golden image")

**Console:** `todo-app-1` → **Snapshots** → Take Snapshot → name `todo-app-image`.
**CLI (laptop):**
```bash
doctl compute droplet-action snapshot $(did todo-app-1) --snapshot-name todo-app-image --wait
doctl compute image list-user --format ID,Name,Type
export IMAGE_ID=$(doctl compute image list-user --format ID,Name --no-header | awk '$2=="todo-app-image"{print $1}')
echo $IMAGE_ID
```
The snapshot contains the OS, packages, code, venv, `.env` (with the DB's private IP and your JWT secret), systemd units and Nginx config. Snapshots cost ~$0.06/GB-month.

## Step 37: Create two more app servers from the snapshot

**Console:** Create → Droplets → **Choose image → Snapshots** → `todo-app-image` → same size/VPC/key → tag `todo-app` → hostname `todo-app-2`. Repeat for `todo-app-3`.
**CLI (laptop):**
```bash
for N in 2 3; do
  doctl compute droplet create todo-app-$N \
    --region $REGION --image $IMAGE_ID --size s-1vcpu-1gb \
    --ssh-keys $FP --vpc-uuid $VPC_ID --tag-names todo-app \
    --enable-monitoring --wait
done
doctl compute droplet list --tag-name todo-app --format ID,Name,PublicIPv4,PrivateIPv4
```
`--image $IMAGE_ID` uses your snapshot instead of a stock OS. Each clone boots with the app already running. Check one:
```bash
curl -s http://$(pub todo-app-2)/healthz     # {"host":"todo-app-2","status":"ok"}
```
They already reach the database because the `.env` baked into the snapshot holds `DB_PRIV`, and the DB firewall allows the whole VPC range.

> **Same `JWT_SECRET_KEY` on every server** is what makes a token issued by app-1 valid on app-2. The snapshot guarantees this.

## Step 38: Create the load balancer

**Console:** **Networking → Load Balancers → Create** → region → VPC `todo-network` → **Droplets: tag `todo-app`** → forwarding rule **HTTP 80 → HTTP 80** → health check HTTP port 80 path `/healthz` → name `todo-lb` → Create.
**CLI (laptop):**
```bash
doctl compute load-balancer create \
  --name todo-lb \
  --region $REGION \
  --vpc-uuid $VPC_ID \
  --tag-name todo-app \
  --forwarding-rules "entry_protocol:http,entry_port:80,target_protocol:http,target_port:80" \
  --health-check "protocol:http,port:80,path:/healthz,check_interval_seconds:10,response_timeout_seconds:5,healthy_threshold:3,unhealthy_threshold:3"

doctl compute load-balancer list --format ID,Name,IP,Status      # repeat until Status = active (1–4 min)
```
| Flag | Meaning |
|---|---|
| `--tag-name todo-app` | **Every droplet with this tag joins automatically.** To scale, just create a droplet with the tag |
| `--forwarding-rules` | Listen on `entry_port` from users, send to `target_port` on a droplet. Target is **80 (Nginx)** because gunicorn listens only on `127.0.0.1` |
| `--health-check` | Every 10 s GET `/healthz`; 3 failures = out of rotation, 3 successes = back in |

📍 `LB_IP` = the **public IP of the load balancer** shown in the `IP` column (`lbip todo-lb` prints it). This is the address users, mobile apps, and your DNS record should use from now on, not any individual droplet.

## Step 39: Lock the app servers down to the load balancer

Until now port 80 was open to the world on each droplet. Now only the load balancer may reach them.

**(laptop)**
```bash
source ~/todo-env.sh
doctl compute firewall update $(fwid todo-app-fw) \
  --name todo-app-fw \
  --tag-names todo-app \
  --inbound-rules "protocol:tcp,ports:22,address:$MY_IP/32 protocol:tcp,ports:80,load_balancer_uid:$(lbid todo-lb)" \
  --outbound-rules "$OUT_RULES"
```
`firewall update` **replaces** the whole rule set, so you restate everything you want to keep. `load_balancer_uid:<id>` means "traffic coming from that load balancer." `$(lbid todo-lb)` looks up its ID. (This same command is how you change `$MY_IP` after your home IP changes.)

Check: `curl --max-time 5 http://$(pub todo-app-1)/healthz` now **times out**; `curl http://$(lbip todo-lb)/healthz` works.

## Step 40: Test through the load balancer and watch it balance

**(laptop)**
```bash
LB=http://$(lbip todo-lb)
curl -s $LB/healthz

# See which server answers (X-Served-By header). It should rotate across the 3 hosts:
for i in $(seq 1 9); do curl -s -o /dev/null -D - $LB/healthz | grep -i x-served-by; done

# Full flow
TOKEN=$(curl -s -X POST $LB/api/auth/login -H 'Content-Type: application/json' \
  -d '{"email":"test@example.com","password":"password123"}' | jq -r .access_token)
curl -s $LB/api/todos -H "Authorization: Bearer $TOKEN" | jq
```
**Failure drill:** kill one server and watch users not notice.
```bash
ssh root@$(pub todo-app-2) "systemctl stop todo-api"
sleep 40
for i in $(seq 1 9); do curl -s -o /dev/null -w "%{http_code} " $LB/healthz; done; echo   # all 200
ssh root@$(pub todo-app-2) "systemctl start todo-api"
```

## Step 41: Rolling deploys and config changes (two helper scripts)

**(laptop)** `~/deploy.sh`: updates servers **one at a time** so the site never goes down:
```bash
cat > ~/deploy.sh <<'EOF'
#!/bin/bash
# Usage: ./deploy.sh   (run after pushing to GitHub)
set -euo pipefail
for NAME in $(doctl compute droplet list --tag-name todo-app --format Name --no-header); do
  IP=$(doctl compute droplet get $NAME --format PublicIPv4 --no-header)
  echo "== Deploying to $NAME ($IP)"
  ssh -o StrictHostKeyChecking=accept-new root@$IP '
    sudo -u todoapp git -C /opt/todo-api pull --ff-only &&
    sudo -u todoapp /opt/todo-api/venv/bin/pip install -q -r /opt/todo-api/requirements.txt &&
    systemctl restart todo-api'
  for i in $(seq 1 30); do                       # wait until this server answers again
    ssh root@$IP 'curl -fs http://127.0.0.1/healthz' >/dev/null && break
    sleep 2
  done
  sleep 15                                       # give the load balancer time to see it healthy
done
echo "Done."
EOF
chmod +x ~/deploy.sh
```
`~/set-env.sh`: changes one setting on every app server (used heavily in Stages 4–6):
```bash
cat > ~/set-env.sh <<'EOF'
#!/bin/bash
# Usage: ./set-env.sh KEY VALUE [droplet-name]     (no droplet name = all app servers, one by one)
set -euo pipefail
KEY=$1; VALUE=$2; ONLY=${3:-}
for NAME in $(doctl compute droplet list --tag-name todo-app --format Name --no-header); do
  [ -n "$ONLY" ] && [ "$ONLY" != "$NAME" ] && continue
  IP=$(doctl compute droplet get $NAME --format PublicIPv4 --no-header)
  echo "== $NAME: setting $KEY"
  ssh -o StrictHostKeyChecking=accept-new root@$IP "
    if grep -q '^$KEY=' /opt/todo-api/.env; then
      sed -i 's|^$KEY=.*|$KEY=$VALUE|' /opt/todo-api/.env
    else
      echo '$KEY=$VALUE' >> /opt/todo-api/.env
    fi
    systemctl restart todo-api"
  sleep 15
done
EOF
chmod +x ~/set-env.sh
```
Both scripts find servers **by tag**, so new droplets are included automatically. (If a value contains `&`, escape it as `\&` for `sed`.)

> **A stale golden image:** servers cloned from the snapshot get the `.env` as it was *when you snapshotted*. After config changes in later stages, either re-run `set-env.sh` (it updates every *existing* server) or take a fresh snapshot (Step 36) before adding more servers.

## Step 42 (optional): HTTPS at the load balancer

Needs a domain whose DNS is managed by DigitalOcean (`doctl compute domain create yourdomain.com`, then point the registrar's nameservers to `ns1/2/3.digitalocean.com`).

**(laptop)**
```bash
doctl compute certificate create --name todo-cert --type lets_encrypt --dns-names api.yourdomain.com
CERT_ID=$(doctl compute certificate list --format ID,Name --no-header | awk '$2=="todo-cert"{print $1}')

doctl compute load-balancer update $(lbid todo-lb) \
  --name todo-lb --region $REGION --vpc-uuid $VPC_ID --tag-name todo-app \
  --forwarding-rules "entry_protocol:http,entry_port:80,target_protocol:http,target_port:80 entry_protocol:https,entry_port:443,target_protocol:http,target_port:80,certificate_id:$CERT_ID" \
  --health-check "protocol:http,port:80,path:/healthz,check_interval_seconds:10,response_timeout_seconds:5,healthy_threshold:3,unhealthy_threshold:3" \
  --redirect-http-to-https

doctl compute domain records create yourdomain.com --record-type A --record-name api --record-data $(lbip todo-lb)
```
The LB decrypts HTTPS and forwards plain HTTP to Nginx over the private network. Run `doctl compute load-balancer update --help` if your `doctl` version words a flag differently.

---
# Part F: Stage 4: Cache + Read Replicas (100K → 500K users)

**Why:** most API traffic is *reads* (listing todos). Two tools take that load off the primary database:
- **Redis cache**: serves repeated reads from memory.
- **Read replicas**: extra Postgres servers that continuously copy the primary and answer read queries.

```
app servers ──writes──────────────► todo-db-1 (primary) ──WAL stream──► replica-1, replica-2
     │  └──reads (uncached)────────────────────────────────────────────► replica-1 / replica-2
     └──cached reads──► todo-redis-1
```

## Step 43: Create the Redis droplet (tag, firewall, droplet)

**(laptop)**
```bash
source ~/todo-env.sh
doctl compute tag create todo-cache

doctl compute firewall create \
  --name todo-cache-fw \
  --tag-names todo-cache \
  --inbound-rules "protocol:tcp,ports:22,address:$MY_IP/32 protocol:tcp,ports:6379,address:$VPC_CIDR" \
  --outbound-rules "$OUT_RULES"

doctl compute droplet create todo-redis-1 \
  --region $REGION --image ubuntu-22-04-x64 --size s-1vcpu-1gb \
  --ssh-keys $FP --vpc-uuid $VPC_ID --tag-names todo-cache \
  --enable-monitoring --wait

echo "REDIS_PRIV = $(priv todo-redis-1)"
```
📍 **IP check:** `REDIS_PRIV` = private IP of `todo-redis-1`. It goes into `REDIS_URL` in Step 49.

## Step 44: Install and secure Redis

**(laptop)**: `echo "REDIS_PASS: $REDIS_PASS"; ssh root@$(pub todo-redis-1)`

**(droplet: todo-redis-1)**
```bash
apt-get update -y && apt-get install -y redis-server
export REDIS_PASS='<paste from laptop>'
export MY_PRIV=$(curl -s http://169.254.169.254/metadata/v1/interfaces/private/0/ipv4/address)
echo $MY_PRIV                                   # same value as REDIS_PRIV

sed -i "s/^bind .*/bind 127.0.0.1 $MY_PRIV/" /etc/redis/redis.conf       # listen on loopback + private IP only
sed -i "s/^# requirepass .*/requirepass $REDIS_PASS/" /etc/redis/redis.conf
cat >> /etc/redis/redis.conf <<EOF
maxmemory 256mb
maxmemory-policy allkeys-lru
EOF
systemctl restart redis-server
redis-cli -h $MY_PRIV -a $REDIS_PASS ping       # PONG
```
`maxmemory` + `allkeys-lru` makes Redis evict the least-recently-used keys when full (correct behaviour for a cache). `requirepass` is mandatory: anything in your VPC could otherwise read the cache.

## Step 45: Create the replica droplets

**(laptop)**
```bash
for N in 1 2; do
  doctl compute droplet create todo-db-replica-$N \
    --region $REGION --image ubuntu-22-04-x64 --size s-1vcpu-2gb \
    --ssh-keys $FP --vpc-uuid $VPC_ID --tag-names todo-db \
    --enable-monitoring --wait
done

echo "DB_PRIV       = $(priv todo-db-1)"
echo "REPLICA1_PRIV = $(priv todo-db-replica-1)"
echo "REPLICA2_PRIV = $(priv todo-db-replica-2)"
```
They get the `todo-db` tag, so the DB firewall (SSH from you, 5432 from the VPC) already covers them. Write the three printed IPs down; the next two steps use them.

## Step 46: Prepare the primary for replication

**(laptop)**: `echo "REPL_PASS: $REPL_PASS"; ssh root@$(pub todo-db-1)`

**(droplet: todo-db-1, the primary)**
```bash
export REPL_PASS='<paste from laptop>'
export REPLICA1_PRIV='<paste REPLICA1_PRIV printed in Step 45>'
export REPLICA2_PRIV='<paste REPLICA2_PRIV printed in Step 45>'

# 1) Replication settings (appended to our override file)
cat >> /etc/postgresql/14/main/conf.d/todo.conf <<EOF
wal_level = replica
max_wal_senders = 10
wal_keep_size = 1GB
EOF

# 2) Allow ONLY these two specific machines to connect as the replication user
cat >> /etc/postgresql/14/main/pg_hba.conf <<EOF
host replication replicator $REPLICA1_PRIV/32 scram-sha-256
host replication replicator $REPLICA2_PRIV/32 scram-sha-256
EOF

# 3) Create the replication user
sudo -u postgres psql -c "CREATE USER replicator WITH REPLICATION PASSWORD '$REPL_PASS';"

systemctl restart postgresql
```
📍 **Where these IPs come from:** `REPLICA1_PRIV` / `REPLICA2_PRIV` are the private IPs of `todo-db-replica-1` and `-2` (from `priv todo-db-replica-1`). The `/32` suffix means "exactly this one address." The special database name `replication` in `pg_hba.conf` is not a real database. It's the keyword that governs streaming-replication connections.

| Setting | Meaning |
|---|---|
| `wal_level = replica` | Write-ahead log carries enough detail for replicas |
| `max_wal_senders` | How many replicas can stream at once |
| `wal_keep_size = 1GB` | Keep recent log so a briefly-disconnected replica can catch up |

## Step 47: Build each replica

Do this on **replica-1**, then repeat on **replica-2** (only the hostname you SSH to changes).

**(laptop)**: `ssh root@$(pub todo-db-replica-1)`, then later `ssh root@$(pub todo-db-replica-2)`.

**(droplet: todo-db-replica-N)**
```bash
apt-get update -y
DEBIAN_FRONTEND=noninteractive apt-get upgrade -y
apt-get install -y postgresql postgresql-contrib

export REPL_PASS='<paste from laptop>'
export PRIMARY_PRIV='<paste DB_PRIV printed in Step 45 - the primary server's private IP>'
export MY_PRIV=$(curl -s http://169.254.169.254/metadata/v1/interfaces/private/0/ipv4/address)
echo "This replica is $MY_PRIV; copying from $PRIMARY_PRIV"

systemctl stop postgresql
rm -rf /var/lib/postgresql/14/main/*            # pg_basebackup needs an EMPTY data directory

# Copy the primary's entire data directory, and write standby settings (-R)
sudo -u postgres env PGPASSWORD="$REPL_PASS" pg_basebackup \
  -h $PRIMARY_PRIV -U replicator \
  -D /var/lib/postgresql/14/main \
  -Fp -Xs -P -R

# Local config (config files in /etc are NOT copied by pg_basebackup, so set them here)
cat > /etc/postgresql/14/main/conf.d/todo.conf <<EOF
listen_addresses = 'localhost,$MY_PRIV'
max_connections = 200
shared_buffers = 512MB
hot_standby = on
EOF
echo "host todo todo 10.10.0.0/16 scram-sha-256" >> /etc/postgresql/14/main/pg_hba.conf

systemctl start postgresql
sudo -u postgres psql -c "SELECT pg_is_in_recovery();"      # must print: t
```
| Flag / file | Meaning |
|---|---|
| `-h $PRIMARY_PRIV` | 📍 **The primary's private IP** (`priv todo-db-1`). The replica pulls data from here |
| `-U replicator` | The replication user from Step 46 |
| `-Xs` | Stream the WAL while copying so the backup is consistent |
| `-R` | Creates `standby.signal` and stores the connection details in `postgresql.auto.conf` = "boot as a replica" (this replaces the obsolete `recovery.conf`) |
| `hot_standby = on` | Allow read-only queries while in recovery |

## Step 48: Verify replication

**(droplet: todo-db-1, the primary)**
```bash
sudo -u postgres psql -c "SELECT client_addr, state, sync_state FROM pg_stat_replication;"
```
Expect **two rows** with `state = streaming`; the `client_addr` values are your replicas' private IPs.

**(droplet: replica-1)**
```bash
sudo -u postgres psql -d todo -c "SELECT now() - pg_last_xact_replay_timestamp() AS lag;"   # typically milliseconds
PGPASSWORD=$DB_PASS psql -h 127.0.0.1 -U todo -d todo -c "INSERT INTO todos (user_id,title) VALUES (1,'x');"
# ERROR: cannot execute INSERT in a read-only transaction   <- correct! replicas reject writes
```
(Set `export DB_PASS='<paste>'` first.)

> **Failover is manual here.** If the primary dies, promote a replica with `sudo -u postgres pg_ctlcluster 14 main promote`, then change `DATABASE_URL` on all app servers to that replica's private IP. Managed databases (Stage 6) automate this.

## Step 49: Point the app at the replicas and Redis

**(laptop)**: uses `~/set-env.sh` from Step 41, which updates every app server one at a time.
```bash
source ~/todo-env.sh

# Redis: REDIS_PRIV (= private IP of todo-redis-1) + the password
~/set-env.sh REDIS_URL "redis://:$REDIS_PASS@$(priv todo-redis-1):6379/0"
```
Reads: spread app servers across the two replicas (even/odd) so neither is overloaded:
```bash
READ_IPS=($(priv todo-db-replica-1) $(priv todo-db-replica-2))     # PRIVATE IPs of the two replicas
i=0
for NAME in $(doctl compute droplet list --tag-name todo-app --format Name --no-header); do
  R=${READ_IPS[$((i % 2))]}
  ~/set-env.sh READ_DATABASE_URL "postgresql://todo:$DB_PASS@$R:5432/todo" $NAME
  i=$((i+1))
done
```
The app's **write** URL (`DATABASE_URL`) still points at the primary, `DB_PRIV`. Only `GET` list/read queries use `READ_DATABASE_URL`.

## Step 50: Test the cache and replicas

**(laptop)**
```bash
LB=http://$(lbip todo-lb)
TOKEN=$(curl -s -X POST $LB/api/auth/login -H 'Content-Type: application/json' \
  -d '{"email":"test@example.com","password":"password123"}' | jq -r .access_token)

for i in 1 2 3; do curl -s -o /dev/null -D - $LB/api/todos -H "Authorization: Bearer $TOKEN" | grep -i -E 'x-cache|x-served-by'; done
# first request: X-Cache: MISS   then:  X-Cache: HIT

# Writes invalidate the cache:
curl -s -X POST $LB/api/todos -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"title":"cache test"}' >/dev/null
curl -s -o /dev/null -D - $LB/api/todos -H "Authorization: Bearer $TOKEN" | grep -i x-cache      # MISS again

# Bypass cache + replica when you need the absolute latest:
curl -s "$LB/api/todos?fresh=1" -H "Authorization: Bearer $TOKEN" | jq length
```
**Trade-off you just bought:** replicas lag the primary by milliseconds, and the cache can be up to 30 s old (`CACHE_TTL_SECONDS`). That's fine for a todo list, but it is why `login` always reads the primary and why `?fresh=1` exists.

---

# Part G: Stage 5: Sharding (500K → 1M users)

**When:** one primary can no longer keep up with **writes**. Replicas and caches don't help writes. Only splitting the data does.

## Step 51: Understand the design before building

- **Shard key = `user_id`.** A user and all their todos live on one shard, so every todo query hits exactly one database.
- **Rule:** `shard = user_id % NUMBER_OF_SHARDS` (in `db.shard_url`). With 4 shards, user 10 → shard 2.
- **Problem:** `email` is unique across all users, but each shard only sees its own users. **Solution:** a small **index database** (`users_index`: `user_id`, `email`). It hands out globally unique `user_id`s at registration (so IDs never collide between shards) and answers "which user is this email?" at login.
- **The position in `SHARD_URLS` is the shard number.** Keep the order forever. Changing the number of shards later reshuffles which user lives where, which means a full data migration (the cost of simple modulo sharding; consistent hashing or a lookup table avoid it).
- **Honest caveats:** you lose cross-shard queries and joins; one big customer can overload one shard; each shard is now its own single point of failure. Production setups give **each shard its own replicas**. To keep this guide finite, shards here have none, and Stage 6 solves durability with managed databases.

```
app ──► users_index DB (email → user_id)        register / login only
app ──► shard-(user_id % 4)  [todo-shard-0..3]   everything else
```

## Step 52: Create the shard and index droplets

**(laptop)**
```bash
source ~/todo-env.sh
for i in 0 1 2 3; do
  doctl compute droplet create todo-shard-$i \
    --region $REGION --image ubuntu-22-04-x64 --size s-1vcpu-2gb \
    --ssh-keys $FP --vpc-uuid $VPC_ID --tag-names todo-db \
    --enable-monitoring --wait
done

doctl compute droplet create todo-shard-index \
  --region $REGION --image ubuntu-22-04-x64 --size s-1vcpu-1gb \
  --ssh-keys $FP --vpc-uuid $VPC_ID --tag-names todo-db \
  --enable-monitoring --wait

doctl compute droplet list --tag-name todo-db --format Name,PublicIPv4,PrivateIPv4
```
All five carry `todo-db`, so the firewall already restricts them to SSH-from-you and 5432-from-VPC.

## Step 53: Install PostgreSQL on each (one reusable script)

This script is *exactly* what you typed by hand in Stage 2 (Step 31), packaged so you can run it 5 times.

**(laptop)** create `~/pg-bootstrap.sh`:
```bash
cat > ~/pg-bootstrap.sh <<'SCRIPT'
#!/bin/bash
# Usage (run ON the droplet): bash -s -- <database_name> <password>
set -euo pipefail
DBNAME=$1
DBPASS=$2
export DEBIAN_FRONTEND=noninteractive

apt-get update -y
apt-get install -y postgresql postgresql-contrib

MY_PRIV=$(curl -s http://169.254.169.254/metadata/v1/interfaces/private/0/ipv4/address)   # this droplet's private IP

cat > /etc/postgresql/14/main/conf.d/todo.conf <<EOF
listen_addresses = 'localhost,$MY_PRIV'
max_connections = 200
shared_buffers = 512MB
EOF

echo "host $DBNAME todo 10.10.0.0/16 scram-sha-256" >> /etc/postgresql/14/main/pg_hba.conf
systemctl restart postgresql

sudo -u postgres psql <<SQL
CREATE USER todo WITH PASSWORD '$DBPASS';
CREATE DATABASE $DBNAME OWNER todo;
SQL
echo "OK: $DBNAME is listening on $MY_PRIV"
SCRIPT
```
Run it on every droplet **from your laptop** (`ssh … "bash -s -- args" < file` feeds the local script to the remote shell):
```bash
for i in 0 1 2 3; do
  ssh -o StrictHostKeyChecking=accept-new root@$(pub todo-shard-$i) "bash -s -- todo_shard$i $DB_PASS" < ~/pg-bootstrap.sh
done
ssh -o StrictHostKeyChecking=accept-new root@$(pub todo-shard-index) "bash -s -- todo_index $DB_PASS" < ~/pg-bootstrap.sh
```
Mapping: `todo-shard-0` hosts database `todo_shard0`, and so on; `todo-shard-index` hosts `todo_index`.

## Step 54: Create the tables on every shard

The repo already has `schema.sql` and `index_schema.sql` on the app servers. We run `psql` **from `todo-app-1`** (it can reach private IPs; your laptop can't). The `$(priv …)` calls are evaluated on your laptop *before* the command is sent, which is how each private IP is filled in.

**(laptop)**
```bash
APP1=$(pub todo-app-1)
for i in 0 1 2 3; do
  ssh root@$APP1 "psql 'postgresql://todo:$DB_PASS@$(priv todo-shard-$i):5432/todo_shard$i' -f /opt/todo-api/schema.sql"
done
ssh root@$APP1 "psql 'postgresql://todo:$DB_PASS@$(priv todo-shard-index):5432/todo_index' -f /opt/todo-api/index_schema.sql"
```
Each should print `CREATE TABLE …`.

## Step 55: Migrate existing users and cut over (maintenance window)

**1. Add the migration script to your repo** **(laptop, in `todo-api/`)**: `migrate_to_shards.py`
```python
import os
import psycopg2
from psycopg2.extras import execute_values

SRC = os.environ["DATABASE_URL"]                       # the old single primary
SHARD_URLS = [u for u in os.environ["SHARD_URLS"].split(",") if u]
INDEX_URL = os.environ["SHARD_INDEX_URL"]
N = len(SHARD_URLS)

src = psycopg2.connect(SRC)
with src.cursor() as c:
    c.execute("SELECT id, email, password_hash, created_at FROM users ORDER BY id")
    users = c.fetchall()
    c.execute("SELECT id, user_id, title, done, created_at, updated_at FROM todos ORDER BY id")
    todos = c.fetchall()
print(f"source: {len(users)} users, {len(todos)} todos; target shards: {N}")

idx = psycopg2.connect(INDEX_URL)
with idx.cursor() as c:
    execute_values(c, "INSERT INTO users_index (user_id, email) VALUES %s ON CONFLICT DO NOTHING",
                   [(u[0], u[1]) for u in users])
    c.execute("SELECT setval(pg_get_serial_sequence('users_index','user_id'), "
              "COALESCE((SELECT MAX(user_id) FROM users_index), 1))")
idx.commit()

for i, url in enumerate(SHARD_URLS):
    conn = psycopg2.connect(url)
    mine_users = [u for u in users if u[0] % N == i]      # same rule the app uses
    mine_todos = [t for t in todos if t[1] % N == i]
    with conn.cursor() as c:
        execute_values(c, "INSERT INTO users (id,email,password_hash,created_at) VALUES %s "
                          "ON CONFLICT DO NOTHING", mine_users)
        execute_values(c, "INSERT INTO todos (id,user_id,title,done,created_at,updated_at) VALUES %s "
                          "ON CONFLICT DO NOTHING", mine_todos)
        c.execute("SELECT setval(pg_get_serial_sequence('users','id'), COALESCE((SELECT MAX(id) FROM users),1))")
        c.execute("SELECT setval(pg_get_serial_sequence('todos','id'), COALESCE((SELECT MAX(id) FROM todos),1))")
        c.execute("SELECT (SELECT count(*) FROM users), (SELECT count(*) FROM todos)")
        print(f"shard {i}: users/todos = {c.fetchone()} (expected {len(mine_users)}/{len(mine_todos)})")
    conn.commit()
    conn.close()
```
(It loads everything into memory, which is fine for this guide's scale. For millions of rows, migrate in batches.) Commit, push, then run `~/deploy.sh` so every app server has the file.

**2. Build the two config values.** Each URL's host is the **private IP of that shard droplet**, looked up by name.
**(laptop)**
```bash
source ~/todo-env.sh
SHARD_URLS=$(for i in 0 1 2 3; do echo -n "postgresql://todo:$DB_PASS@$(priv todo-shard-$i):5432/todo_shard$i,"; done | sed 's/,$//')
SHARD_INDEX_URL="postgresql://todo:$DB_PASS@$(priv todo-shard-index):5432/todo_index"
echo $SHARD_URLS; echo $SHARD_INDEX_URL        # sanity check: 4 URLs, ordered shard0..shard3
```
**3. Stop traffic**, migrate, enable sharding:
```bash
# stop every app server (users see 503s during this window)
for NAME in $(doctl compute droplet list --tag-name todo-app --format Name --no-header); do
  ssh root@$(pub $NAME) "systemctl stop todo-api"
done

# run the migration from app-1: .env supplies DATABASE_URL (old DB); the new URLs are passed in
ssh root@$(pub todo-app-1) "cd /opt/todo-api && set -a && . ./.env && set +a && \
  SHARD_URLS='$SHARD_URLS' SHARD_INDEX_URL='$SHARD_INDEX_URL' ./venv/bin/python migrate_to_shards.py"
```
Compare the printed counts with the source; they must match. Then turn sharding on (each call restarts that server, so the app comes back one server at a time):
```bash
~/set-env.sh SHARD_URLS "$SHARD_URLS"
~/set-env.sh SHARD_INDEX_URL "$SHARD_INDEX_URL"
```
Setting `SHARD_URLS` switches `db.sharded()` to true; the old `DATABASE_URL` is no longer used by the API. **Keep the old primary and replicas running for 1–2 weeks** as a rollback, then destroy them.

## Step 56: Verify sharding

**(laptop)**
```bash
LB=http://$(lbip todo-lb)
for n in 1 2 3 4 5 6; do
  curl -s -X POST $LB/api/auth/register -H 'Content-Type: application/json' \
    -d "{\"email\":\"shard$n@example.com\",\"password\":\"password123\"}"; echo
done
TOKEN=$(curl -s -X POST $LB/api/auth/login -H 'Content-Type: application/json' \
  -d '{"email":"shard1@example.com","password":"password123"}' | jq -r .access_token)
curl -s -X POST $LB/api/todos -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"title":"on a shard"}'

# Where did the users land?
APP1=$(pub todo-app-1)
ssh root@$APP1 "psql 'postgresql://todo:$DB_PASS@$(priv todo-shard-index):5432/todo_index' -c 'SELECT * FROM users_index ORDER BY user_id;'"
for i in 0 1 2 3; do
  echo "--- shard $i"
  ssh root@$APP1 "psql 'postgresql://todo:$DB_PASS@$(priv todo-shard-$i):5432/todo_shard$i' -c 'SELECT id,email FROM users ORDER BY id;'"
done
```
Every user must appear on exactly the shard where `user_id % 4` says it should.

---
# Part H: Stage 6: Managed Services + Kubernetes (1M+ users)

**Why:** at this size, hand-running databases and servers becomes a full-time job. Managed services give you automatic backups, failover and patching; Kubernetes gives you self-healing, autoscaling app servers.

```
Internet ─► DO Load Balancer ─► DOKS pods (todo-api ×3–10, autoscaled)
                                   ├──► Managed PostgreSQL (2 nodes, auto-failover)
                                   │      databases: todo_shard0..3 + todo_index
                                   └──► Managed Valkey (Redis-compatible cache)
```
We consolidate the five self-hosted database droplets into **one managed PostgreSQL cluster holding five *logical* shards** (five databases). The app logic is unchanged. Later, to scale writes further, move a database to its own cluster and just edit its URL in `SHARD_URLS`.

## Step 57: Create the managed PostgreSQL cluster

**Console:** **Databases → Create Database Cluster → PostgreSQL 16** → region → VPC `todo-network` → 2 nodes (primary + standby) → name `todo-pg` → Create.
**CLI (laptop):**
```bash
source ~/todo-env.sh
doctl databases create todo-pg \
  --engine pg --version 16 \
  --region $REGION --size db-s-2vcpu-4gb --num-nodes 2 \
  --private-network-uuid $VPC_ID

doctl databases list --format ID,Name,Engine,Status       # wait for Status = online (5–10 min)
export PG_ID=$(doctl databases list --format ID,Name --no-header | awk '$2=="todo-pg"{print $1}')
```
| Flag | Meaning |
|---|---|
| `--engine pg --version 16` | PostgreSQL 16 |
| `--size db-s-2vcpu-4gb` | Node size (`doctl databases options slugs --engine pg` lists them) |
| `--num-nodes 2` | 1 primary + 1 hot standby; DigitalOcean fails over automatically |
| `--private-network-uuid` | Attach to your VPC so the app connects over private IPs |

Create the five databases, an application user, and a trusted-source rule:
```bash
for i in 0 1 2 3; do doctl databases db create $PG_ID todo_shard$i; done
doctl databases db create $PG_ID todo_index

doctl databases user create $PG_ID todo_app
export APP_PASS=$(doctl databases user get $PG_ID todo_app --format Password --no-header)
echo "export APP_PASS=$APP_PASS" >> ~/.todo-secrets            # remember it

# Trusted sources = the managed DB's own firewall: only droplets tagged todo-app may connect
doctl databases firewalls append $PG_ID --rule tag:todo-app

# Connection details (private network): host and port
read PG_HOST PG_PORT ADMIN_PASS <<< $(doctl databases connection $PG_ID --private --format Host,Port,Password --no-header)
echo "$PG_HOST $PG_PORT"
```
📍 **Host/port:** `PG_HOST` is a **DNS name** (starting with `private-…`) rather than an IP. DigitalOcean manages the underlying IPs and moves them during failover, so always use the hostname. The port is `25060`, not 5432. Managed Postgres **requires TLS**, so URLs end in `?sslmode=require`.

## Step 58: Migrate the shard data into the managed cluster (maintenance window)

**(laptop)** `~/to-managed.sh`: copies each self-hosted database into its managed counterpart, running `pg_dump`/`pg_restore` from `todo-app-1` (the only machine that can reach both sides on private IPs):
```bash
cat > ~/to-managed.sh <<'EOF'
#!/bin/bash
set -euo pipefail
source ~/todo-env.sh
PG_ID=$(doctl databases list --format ID,Name --no-header | awk '$2=="todo-pg"{print $1}')
read PG_HOST PG_PORT ADMIN_PASS <<< $(doctl databases connection $PG_ID --private --format Host,Port,Password --no-header)
APP1=$(pub todo-app-1)
GRANTS='GRANT USAGE ON SCHEMA public TO todo_app; GRANT SELECT,INSERT,UPDATE,DELETE ON ALL TABLES IN SCHEMA public TO todo_app; GRANT USAGE,SELECT,UPDATE ON ALL SEQUENCES IN SCHEMA public TO todo_app;'

move() {   # move <source-url> <managed-database-name>
  local SRC=$1 DEST=$2
  local DEST_URL="postgresql://doadmin:$ADMIN_PASS@$PG_HOST:$PG_PORT/$DEST?sslmode=require"
  echo "== $DEST"
  ssh root@$APP1 "pg_dump '$SRC' -Fc -f /tmp/$DEST.dump \
    && pg_restore --no-owner --no-privileges -d '$DEST_URL' /tmp/$DEST.dump \
    && psql '$DEST_URL' -c '$GRANTS' \
    && rm /tmp/$DEST.dump"
}

for i in 0 1 2 3; do
  move "postgresql://todo:$DB_PASS@$(priv todo-shard-$i):5432/todo_shard$i" todo_shard$i
done
move "postgresql://todo:$DB_PASS@$(priv todo-shard-index):5432/todo_index" todo_index
EOF
chmod +x ~/to-managed.sh
```
Run it **with the app stopped** so no writes are lost:
```bash
source ~/todo-env.sh
for NAME in $(doctl compute droplet list --tag-name todo-app --format Name --no-header); do
  ssh root@$(pub $NAME) "systemctl stop todo-api"
done

~/to-managed.sh
```
- The source URLs use each shard's **private IP** (`priv todo-shard-i`), the destination uses the managed cluster's **hostname**.
- `doadmin` (the cluster's admin user) performs the restore; `todo_app` only gets data-manipulation rights, the least privilege the API needs.
- `pg_dump` from an older server version into PostgreSQL 16 is supported.

Now switch the app to the managed cluster (this also restarts the servers):
```bash
NEW_SHARDS=$(for i in 0 1 2 3; do echo -n "postgresql://todo_app:$APP_PASS@$PG_HOST:$PG_PORT/todo_shard$i?sslmode=require,"; done | sed 's/,$//')
NEW_INDEX="postgresql://todo_app:$APP_PASS@$PG_HOST:$PG_PORT/todo_index?sslmode=require"

~/set-env.sh SHARD_URLS "$NEW_SHARDS"
~/set-env.sh SHARD_INDEX_URL "$NEW_INDEX"

curl -s http://$(lbip todo-lb)/readyz        # {"status":"ready"}
```
Re-run the Step 56 login/todo test (logins from before the migration must still work). Keep the old shard droplets for a week, then destroy them (Appendix D).

> **Connection limits:** each gunicorn worker keeps one connection per database it touches (up to 5 here). Managed Postgres has a connection cap, so as app servers multiply, add a **connection pool** (PgBouncer): `doctl databases pool create $PG_ID todo_pool --db todo_shard0 --user todo_app --size 20 --mode transaction`, and point that shard's URL at the pool's connection string.

## Step 59: Managed Valkey (Redis-compatible cache)

DigitalOcean's managed Redis-compatible service is **Valkey** (a Redis fork; the `redis` Python library works unchanged).

**Console:** Databases → Create → **Valkey** → VPC `todo-network` → Create.
**CLI (laptop):**
```bash
doctl databases create todo-cache \
  --engine valkey --region $REGION --size db-s-1vcpu-1gb --num-nodes 1 \
  --private-network-uuid $VPC_ID

export CACHE_ID=$(doctl databases list --format ID,Name --no-header | awk '$2=="todo-cache"{print $1}')
doctl databases firewalls append $CACHE_ID --rule tag:todo-app
doctl databases connection $CACHE_ID --private --format URI --no-header
```
The URI looks like `rediss://default:PASSWORD@private-todo-cache-….db.ondigitalocean.com:25061` (`rediss` = Redis over TLS). Apply it, then retire your Redis droplet:
```bash
~/set-env.sh REDIS_URL "$(doctl databases connection $CACHE_ID --private --format URI --no-header)"
# once you've seen X-Cache: HIT again (Step 50's test), delete todo-redis-1 (Appendix D)
```

## Step 60: Containerize the app and push to a registry

**(laptop, in `todo-api/`)** `Dockerfile`:
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd --system app && chown -R app /app
USER app
EXPOSE 8000
CMD ["gunicorn", "--workers", "3", "--bind", "0.0.0.0:8000", "--timeout", "30", "wsgi:app"]
```
`.dockerignore`: `venv`, `__pycache__`, `.git`, `.env`.

```bash
export REG_NAME=todo-registry-yourname        # registry names are globally unique; pick your own
doctl registry create $REG_NAME --subscription-tier basic --region $REGION
doctl registry login                          # lets `docker push` authenticate

export IMAGE=registry.digitalocean.com/$REG_NAME/todo-api:v1
docker build --platform linux/amd64 -t $IMAGE .     # amd64 is required even if your laptop is an Apple-silicon Mac
docker push $IMAGE
```
Use a version tag (`v1`, `v2`), never `latest`, so rollbacks are exact.

## Step 61: Create the Kubernetes cluster (DOKS)

**Console:** **Kubernetes → Create Cluster** → region → VPC `todo-network` → node pool `s-2vcpu-4gb` × 3 (autoscale 2–6) → name `todo-cluster`.
**CLI (laptop):**
```bash
doctl kubernetes cluster create todo-cluster \
  --region $REGION --vpc-uuid $VPC_ID \
  --node-pool "name=todo-nodes;size=s-2vcpu-4gb;count=3;auto-scale=true;min-nodes=2;max-nodes=6"

doctl kubernetes cluster kubeconfig save todo-cluster     # configures kubectl (install: brew install kubectl)
kubectl get nodes

doctl kubernetes cluster registry add todo-cluster        # lets nodes pull images from your private registry
export K8S_ID=$(doctl kubernetes cluster list --format ID,Name --no-header | awk '$2=="todo-cluster"{print $1}')

# allow the cluster to reach the managed databases
doctl databases firewalls append $PG_ID --rule k8s:$K8S_ID
doctl databases firewalls append $CACHE_ID --rule k8s:$K8S_ID
```
The node-pool string: **size** = node type, **count** = starting nodes, **auto-scale** with **min/max** = DOKS adds or removes *servers* with load (the HPA in the next step adds or removes *pods*).

## Step 62: Deploy to Kubernetes

**(laptop)** Secrets go in a Kubernetes Secret, not the image:
```bash
cat > prod.env <<EOF
JWT_SECRET_KEY=$JWT_SECRET
SHARD_URLS=$NEW_SHARDS
SHARD_INDEX_URL=$NEW_INDEX
REDIS_URL=$(doctl databases connection $CACHE_ID --private --format URI --no-header)
EOF
kubectl create secret generic todo-env --from-env-file=prod.env
rm prod.env
```
`k8s.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: todo-api
spec:
  replicas: 3
  selector:
    matchLabels: {app: todo-api}
  template:
    metadata:
      labels: {app: todo-api}
    spec:
      containers:
        - name: api
          image: __IMAGE__
          ports: [{containerPort: 8000}]
          envFrom: [{secretRef: {name: todo-env}}]
          resources:
            requests: {cpu: 200m, memory: 192Mi}
            limits: {memory: 384Mi}
          readinessProbe: {httpGet: {path: /healthz, port: 8000}, initialDelaySeconds: 3, periodSeconds: 5}
          livenessProbe: {httpGet: {path: /healthz, port: 8000}, initialDelaySeconds: 10, periodSeconds: 10}
---
apiVersion: v1
kind: Service
metadata:
  name: todo-api
  annotations:
    service.beta.kubernetes.io/do-loadbalancer-healthcheck-path: "/healthz"
spec:
  type: LoadBalancer        # DigitalOcean creates a real load balancer for this
  selector: {app: todo-api}
  ports: [{port: 80, targetPort: 8000}]
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: todo-api
spec:
  scaleTargetRef: {apiVersion: apps/v1, kind: Deployment, name: todo-api}
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource: {name: cpu, target: {type: Utilization, averageUtilization: 70}}
```
```bash
sed "s|__IMAGE__|$IMAGE|" k8s.yaml | kubectl apply -f -
kubectl get pods -w                        # wait for 3/3 Running (Ctrl-C to stop watching)
kubectl get svc todo-api -w                # EXTERNAL-IP appears after ~2 min
kubectl get hpa                            # if TARGETS shows <unknown>, install metrics-server:
# kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```
| Kubernetes object | Role |
|---|---|
| Deployment | Keeps 3 identical pods running; replaces any that crash; rolling updates (`kubectl set image deployment/todo-api api=…:v2`) |
| Service `LoadBalancer` | Provisions a DO load balancer in front of the pods |
| HorizontalPodAutoscaler | Scales pods between 3 and 10 to hold ~70% CPU (needs the `requests` above) |

Test: `K8S_LB=$(kubectl get svc todo-api -o jsonpath='{.status.loadBalancer.ingress[0].ip}'); curl http://$K8S_LB/readyz`, then repeat the Step 56 login/todo flow against `$K8S_LB`. Roll back a bad release with `kubectl rollout undo deployment/todo-api`.

## Step 63: Cut over and decommission

1. Point your DNS `A` record at `$K8S_LB`. Lower the TTL beforehand so the switch is fast.
2. Watch for a day: `kubectl logs -l app=todo-api --tail=50`, `kubectl top pods`.
3. Then delete the old droplets, old load balancer, and old firewalls (commands in Appendix D).

## Step 64: What to add next

- **Monitoring and alerts:** Console → **Monitoring → Create alert policy** (CPU, memory, disk, LB errors); or `doctl monitoring alert create --help`.
- **Backups:** managed databases back up daily with point-in-time recovery. Test a restore into a scratch cluster at least once.
- **Rate limiting** (e.g. Flask-Limiter backed by Valkey) to stop abuse.
- **Observability:** structured logs plus Prometheus/Grafana. Watch p95 latency, error rate, DB connections, replication lag, slow queries.
- **CI/CD:** build image → push → `kubectl set image` on every merge.
- **Load testing** before real traffic: `hey -z 60s -c 100 -H "Authorization: Bearer $TOKEN" http://$K8S_LB/api/todos`.

---
# Appendix A: `doctl` command reference (what each command does)

Anatomy: `doctl <product> <resource> <action> [arguments] [flags]`, e.g. `doctl compute droplet create NAME --size …`.

| Command | What it does |
|---|---|
| `doctl auth init` / `doctl account get` | Store your API token / show account info |
| `doctl compute region list` | Available regions (slugs like `blr1`) |
| `doctl compute size list` | Droplet size slugs with price/CPU/RAM |
| `doctl compute image list-distribution` | Stock OS image slugs |
| `doctl compute image list-user` | Your own snapshots |
| `doctl compute ssh-key import/list` | Upload / list SSH public keys |
| `doctl compute droplet create NAME …` | Create a server. Key flags: `--region --image --size --ssh-keys --vpc-uuid --tag-names --enable-monitoring --enable-backups --user-data-file --wait` |
| `doctl compute droplet list [--tag-name T] [--format …]` | List servers; `--format` picks columns (`ID,Name,PublicIPv4,PrivateIPv4,Tags,Status`) |
| `doctl compute droplet get NAME-or-ID` | Details of one server (what `pub`/`priv` wrap) |
| `doctl compute droplet delete NAME-or-ID [-f]` / `--tag-name T` | Destroy servers (`-f` skips the confirmation). **Irreversible** |
| `doctl compute droplet-action snapshot ID --snapshot-name N` | Save a disk image |
| `doctl compute droplet-action enable-backups ID` | Weekly automated backups |
| `doctl compute droplet-action power-off / power-on / reboot ID` | Power control |
| `doctl compute snapshot list` / `doctl compute snapshot delete ID` | Manage snapshots |
| `doctl vpcs create/list/delete` | Private networks |
| `doctl compute tag create/list/delete` | Labels |
| `doctl compute firewall create/update/list/delete` | Cloud firewalls; `update` replaces the full rule set |
| `doctl compute firewall add-rules / remove-rules ID` | Change individual rules |
| `doctl compute load-balancer create/update/list/delete` | Load balancers |
| `doctl compute certificate create` | Upload or issue (Let's Encrypt) TLS certificates |
| `doctl compute domain create`, `domain records create` | DNS zones and records |
| `doctl databases create/list/get/delete` | Managed database clusters |
| `doctl databases db/user create` | Databases and users inside a cluster |
| `doctl databases firewalls append ID --rule type:value` | Trusted sources (`tag:`, `ip_addr:`, `droplet:`, `k8s:`) |
| `doctl databases connection ID [--private]` | Connection details/URI |
| `doctl databases pool create` | PgBouncer connection pool |
| `doctl databases replica create` | Managed read-only replica (alternative to the Stage 4 hand-built ones) |
| `doctl registry create/login` | Private container registry / authenticate Docker |
| `doctl kubernetes cluster create/delete/kubeconfig save/registry add` | Kubernetes clusters |

Global output flags: `--format COL1,COL2` (choose columns), `--no-header` (script-friendly), `-o json` (full JSON).

# Appendix B: Linux commands used, explained

| Command | Meaning |
|---|---|
| `ssh root@IP` | Open a remote shell. `ssh root@IP "cmd" < file` runs `cmd` remotely, feeding `file` to its input |
| `apt-get update / install -y / upgrade -y` | Refresh package index / install without prompts / apply updates |
| `systemctl start/stop/restart/enable/status NAME` | Control services. `enable` = start at boot; `--now` = also start immediately |
| `journalctl -u NAME -n 50 --no-pager` | Last 50 log lines of a service |
| `sudo -u USER cmd` | Run a command as another user |
| `cat > file <<'EOF' … EOF` | Write a file from a "heredoc". Quoted `'EOF'` = no variable substitution; unquoted `EOF` = `$VARS` are expanded |
| `export VAR=value` | Set a shell variable for the commands that follow |
| `sed -i 's/old/new/' file` | Edit a file in place |
| `chmod 600 file` / `chown user:group file` | Restrict permissions / change owner |
| `curl -s URL` / `-D -` / `-o /dev/null` | Quiet HTTP request / print headers / discard body |
| `psql URL -f file.sql` | Run SQL from a file |
| `pg_dump -Fc` / `pg_restore --no-owner` | Back up / restore a database (custom compressed format) |
| `pg_basebackup -R` | Clone a running Postgres server and configure the clone as a standby |
| `redis-cli -h HOST -a PASS ping` | Test a Redis connection |
| `kubectl get/apply/logs/rollout` | Inspect / create / read logs / roll back Kubernetes objects |

# Appendix C: Troubleshooting by stage

| Symptom | Likely cause and fix |
|---|---|
| App server `readyz` says database unavailable (Stage 2+) | Wrong IP in `DATABASE_URL`; run `priv todo-db-1` and compare. Or the DB firewall/`pg_hba.conf` is missing the VPC range. From the app server: `psql "$DATABASE_URL" -c "select 1"` (source the `.env` first) |
| `no pg_hba.conf entry for host …` | The client's IP/database/user doesn't match a `host` line; check the exact database and user names, then `systemctl reload postgresql` |
| `connection timed out` to a private IP | Firewall: private traffic is filtered too, so the destination's firewall must allow the VPC range on that port |
| Load balancer shows droplets *down* | Droplet firewall doesn't allow the LB (Step 39); Nginx not running; `/healthz` failing: `curl localhost/healthz` on the droplet |
| Token valid on one server, 401 on another | `JWT_SECRET_KEY` differs between servers: compare `.env` files |
| `pg_basebackup: directory exists but is not empty` | Run `rm -rf /var/lib/postgresql/14/main/*` first (Step 47) |
| Replica won't start / `pg_stat_replication` empty | Wrong `PRIMARY_PRIV`; replica's IP missing in the primary's `pg_hba.conf`; wrong `REPL_PASS`. Check `journalctl -u postgresql` on both |
| Stale data right after a write | Replica lag or cache. Use `?fresh=1`; keep reads-after-writes on the primary |
| Sharded login fails for old users | Migration not run, or `SHARD_URLS` order differs from what the migration used |
| Locked out of SSH | `$MY_IP` changed: use the Console droplet console, then update the firewall (Step 39 command) |
| `ImagePullBackOff` on Kubernetes | Run `doctl kubernetes cluster registry add todo-cluster`; check the image tag |

# Appendix D: Tear everything down (stop billing)

Order matters: delete things that use the VPC before the VPC itself. Double-check names before running; **all of this is irreversible**.

```bash
source ~/todo-env.sh
# Kubernetes (also deletes the LB it created)
kubectl delete svc todo-api
doctl kubernetes cluster delete todo-cluster -f
doctl registry delete $REG_NAME -f

# Managed databases
doctl databases delete $(doctl databases list --format ID,Name --no-header | awk '$2=="todo-pg"{print $1}') -f
doctl databases delete $(doctl databases list --format ID,Name --no-header | awk '$2=="todo-cache"{print $1}') -f

# Droplet load balancer, droplets (by tag), snapshots
doctl compute load-balancer delete $(lbid todo-lb) -f
for T in todo-app todo-db todo-cache; do doctl compute droplet delete --tag-name $T -f; done
doctl compute snapshot delete $(doctl compute image list-user --format ID,Name --no-header | awk '$2=="todo-app-image"{print $1}') -f

# Firewalls, tags, VPC (VPC last)
for F in todo-app-fw todo-db-fw todo-cache-fw; do doctl compute firewall delete $(fwid $F) -f; done
for T in todo-app todo-db todo-cache; do doctl compute tag delete $T -f; done
doctl vpcs delete $VPC_ID -f
```
Afterwards confirm in the Console's **Billing** page that nothing is still running.

---

## Cheat sheet: which problem → which fix

| Symptom (watch the metrics!) | Fix | Steps |
|---|---|---|
| High CPU on app servers | Add app droplets behind the LB (just create more with tag `todo-app`) | 36–38 |
| Slow reads, DB CPU high | Cache + read replicas | 43–50 |
| Slow writes, primary maxed out | Shard | 51–56 |
| One server's failure takes the site down | LB + multiple servers; managed DB with standby | 38, 57 |
| Hand-managing servers takes all your time | Managed DBs + Kubernetes | 57–63 |