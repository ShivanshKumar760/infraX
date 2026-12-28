# Mini JSFiddle: microservices on DigitalOcean Kubernetes

Sign up, write HTML, CSS and JavaScript, run it in the browser, save it and share the link.

| Part | Stack | Job |
|---|---|---|
| `auth` | Flask, flask-jwt-extended, Flask-SQLAlchemy | register, log in, issue JWTs |
| `fiddle` | Express, jsonwebtoken, pg (raw SQL) | save, load, list, delete fiddles |
| `web` | React (Vite), served by nginx | editor and preview |
| Edge | Traefik + Let's Encrypt | HTTPS and path routing |
| Data | PostgreSQL StatefulSet | databases `authdb` and `fiddledb` |
| Monitoring | Prometheus + Grafana | the same three metrics from both APIs |

## 1. How it fits together

```mermaid
flowchart LR
  B[Browser] -->|HTTPS| T[Traefik]
  T -->|/api/auth| A[auth: Flask x2]
  T -->|/api/fiddles| F[fiddle: Express x2]
  T -->|/| W[web: nginx x2]
  A --> DA[(authdb)]
  F --> DF[(fiddledb)]
  P[Prometheus] -.scrape /metrics.-> A
  P -.scrape /metrics.-> F
  G[Grafana] --> P
```

**Login across two services:** `auth` signs a token with `JWT_SECRET`. `fiddle` verifies it with the same secret, so it never has to call `auth` or read the users table. The token carries the user id (`sub`) and `username`.

**Running user code safely:** the preview is an `<iframe sandbox="allow-scripts allow-modals">`. Without `allow-same-origin`, the code in it cannot read your page or the token in `localStorage`. Never add that flag.

## 2. API

| Method and path | Service | Login |
|---|---|---|
| `POST /api/auth/register` | auth | no |
| `POST /api/auth/login` | auth | no |
| `GET /api/auth/me` | auth | yes |
| `GET /api/fiddles` (your fiddles) | fiddle | yes |
| `POST /api/fiddles` | fiddle | yes |
| `GET /api/fiddles/:id` | fiddle | no, anyone with the link |
| `PUT /api/fiddles/:id` | fiddle | owner |
| `DELETE /api/fiddles/:id` | fiddle | owner |

The UI has no delete button; use the API for that.

## 3. Project layout

```text
jsfiddle/
├── auth/     app.py, requirements.txt, Dockerfile
├── fiddle/   server.js, metrics.js, package.json, Dockerfile
├── web/      index.html, vite.config.js, nginx.conf, Dockerfile, src/
└── k8s/      00-namespaces ... 70-grafana, kustomization.yaml
```

Put a `.dockerignore` in each service folder containing `node_modules`, `dist` and `__pycache__`, one per line.

## 4. Auth service (Flask)

The metrics block is your code, unchanged.

### `auth/app.py`

```python
"""Auth service: register, log in, and hand out JWTs."""
import os
import time
from datetime import timedelta

from flask import Flask, g, jsonify, request
from flask_jwt_extended import (JWTManager, create_access_token, get_jwt,
                                get_jwt_identity, jwt_required)
from flask_sqlalchemy import SQLAlchemy
from prometheus_client import (CONTENT_TYPE_LATEST, Counter, Gauge, Histogram,
                               generate_latest)
from sqlalchemy import text
from sqlalchemy.exc import IntegrityError
from werkzeug.security import check_password_hash, generate_password_hash

app = Flask(__name__)
app.config["SQLALCHEMY_DATABASE_URI"] = os.environ["DATABASE_URL"]
app.config["SQLALCHEMY_ENGINE_OPTIONS"] = {"pool_pre_ping": True}
app.config["JWT_SECRET_KEY"] = os.environ["JWT_SECRET"]
app.config["JWT_ACCESS_TOKEN_EXPIRES"] = timedelta(hours=12)
app.config["MAX_CONTENT_LENGTH"] = 10 * 1024
db = SQLAlchemy(app)
JWTManager(app)


class User(db.Model):
    __tablename__ = "users"
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(20), unique=True, nullable=False)
    password_hash = db.Column(db.Text, nullable=False)


# ---------------------------------------------------------------- metrics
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
    if request.path == "/metrics":
        return
    g.start = time.perf_counter()
    IN_FLIGHT.inc()


@app.after_request
def record_metrics(response):
    start = g.get("start")
    if start is not None:
        endpoint = request.url_rule.rule if request.url_rule else "unmatched"
        LATENCY.labels(endpoint).observe(time.perf_counter() - start)
        REQUESTS.labels(request.method, endpoint, str(response.status_code)).inc()
        IN_FLIGHT.dec()
    return response


@app.get("/metrics")
def metrics():
    return generate_latest(), 200, {"Content-Type": CONTENT_TYPE_LATEST}


@app.get("/healthz")
def healthz():
    db.session.execute(text("SELECT 1"))
    return jsonify(status="ok")


# ---------------------------------------------------------------- auth
def read_credentials():
    data = request.get_json(silent=True)
    if not isinstance(data, dict):
        return None, None
    username, password = data.get("username"), data.get("password")
    if not isinstance(username, str) or not isinstance(password, str):
        return None, None
    return username.strip().lower(), password


def token_response(user, status=200):
    token = create_access_token(identity=str(user.id),
                                additional_claims={"username": user.username})
    return jsonify(token=token, username=user.username), status


@app.post("/api/auth/register")
def register():
    username, password = read_credentials()
    if not username or not (3 <= len(username) <= 20 and username.isascii() and username.isalnum()):
        return jsonify(error="Username: 3-20 letters or digits"), 400
    if not 8 <= len(password) <= 128:
        return jsonify(error="Password: 8-128 characters"), 400
    user = User(username=username, password_hash=generate_password_hash(password))
    db.session.add(user)
    try:
        db.session.commit()
    except IntegrityError:
        db.session.rollback()
        return jsonify(error="Username already taken"), 409
    return token_response(user, 201)


@app.post("/api/auth/login")
def login():
    username, password = read_credentials()
    user = User.query.filter_by(username=username).first() if username else None
    if not user or not check_password_hash(user.password_hash, password):
        return jsonify(error="Wrong username or password"), 401
    return token_response(user)


@app.get("/api/auth/me")
@jwt_required()
def me():
    return jsonify(id=int(get_jwt_identity()), username=get_jwt()["username"])


def create_tables():
    """PostgreSQL may still be starting, and two replicas may race. Retry."""
    for attempt in range(30):
        try:
            with app.app_context():
                db.create_all()
            return
        except Exception:
            if attempt == 29:
                raise
            time.sleep(2)


create_tables()
```

### `auth/requirements.txt`

```text
flask>=3.0,<4
flask-jwt-extended>=4.7,<5
flask-sqlalchemy>=3.1,<4
psycopg2-binary>=2.9
gunicorn>=23
prometheus-client>=0.21
```

### `auth/Dockerfile`

```dockerfile
FROM python:3.12-slim
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
USER 10001
EXPOSE 8000
# 1 worker with threads: prometheus_client counts live inside one process
CMD ["gunicorn", "-b", "0.0.0.0:8000", "-w", "1", "--threads", "8", "--worker-tmp-dir", "/tmp", "app:app"]
```

One gunicorn worker is deliberate. With several, each process keeps its own counters and `/metrics` returns whichever one answers.

## 5. Fiddle service (Express)

`metrics.js` is the Express version of your Flask hooks:

| Flask | Express |
|---|---|
| `@app.before_request` | code before `next()` in the first middleware |
| `@app.after_request` | `res.once("close", ...)` |
| `request.url_rule.rule` | `req.route.path` |
| `g.start` | a local variable the callback closes over |

### `fiddle/server.js`

```javascript
// Fiddle service: save and load code. Plain SQL through `pg`.
const crypto = require("crypto");
const express = require("express");
const jwt = require("jsonwebtoken");
const { Pool } = require("pg");
const metrics = require("./metrics");

const { DATABASE_URL, JWT_SECRET, PORT = 3000 } = process.env;
if (!DATABASE_URL || !JWT_SECRET) throw new Error("Set DATABASE_URL and JWT_SECRET");

const pool = new Pool({ connectionString: DATABASE_URL, max: 10 });
pool.on("error", (err) => console.error("idle database connection lost:", err.message));

const app = express();
app.use(metrics.middleware);            // first, so every request is counted
app.use(express.json({ limit: "200kb" }));

app.get("/metrics", metrics.handler);
app.get("/healthz", async (req, res) => {
  await pool.query("SELECT 1");
  res.json({ status: "ok" });
});

// The auth service signs the token; we only need the shared secret to verify it.
function auth(req, res, next) {
  const [type, token] = (req.headers.authorization || "").split(" ");
  try {
    if (type !== "Bearer") throw new Error("no token");
    const claims = jwt.verify(token, JWT_SECRET, { algorithms: ["HS256"] });
    if (claims.type !== "access") throw new Error("not an access token");
    req.user = { id: Number(claims.sub), username: claims.username };
    next();
  } catch {
    res.status(401).json({ error: "Please log in" });
  }
}

function readFiddle(req, res, next) {
  const { title = "Untitled", html = "", css = "", js = "" } = req.body || {};
  if (![title, html, css, js].every((v) => typeof v === "string" && !v.includes("\0")))
    return res.status(400).json({ error: "title, html, css and js must be text" });
  req.fiddle = [title.slice(0, 100) || "Untitled", html, css, js];
  next();
}

app.get("/api/fiddles", auth, async (req, res) => {
  const { rows } = await pool.query(
    "SELECT id, title, updated_at FROM fiddles WHERE owner_id = $1 ORDER BY updated_at DESC LIMIT 50",
    [req.user.id]);
  res.json(rows);
});

app.post("/api/fiddles", auth, readFiddle, async (req, res) => {
  const id = crypto.randomBytes(8).toString("base64url");
  const { rows } = await pool.query(
    `INSERT INTO fiddles (id, owner_id, owner_name, title, html, css, js)
     VALUES ($1, $2, $3, $4, $5, $6, $7) RETURNING *`,
    [id, req.user.id, req.user.username, ...req.fiddle]);
  res.status(201).json(rows[0]);
});

// No login: anyone who has the link can read a fiddle.
app.get("/api/fiddles/:id", async (req, res) => {
  const { rows } = await pool.query("SELECT * FROM fiddles WHERE id = $1", [req.params.id]);
  if (!rows.length) return res.status(404).json({ error: "Fiddle not found" });
  res.json(rows[0]);
});

app.put("/api/fiddles/:id", auth, readFiddle, async (req, res) => {
  const { rows } = await pool.query(
    `UPDATE fiddles SET title = $1, html = $2, css = $3, js = $4, updated_at = now()
     WHERE id = $5 AND owner_id = $6 RETURNING *`,
    [...req.fiddle, req.params.id, req.user.id]);
  if (!rows.length) return res.status(404).json({ error: "Not your fiddle" });
  res.json(rows[0]);
});

app.delete("/api/fiddles/:id", auth, async (req, res) => {
  const { rowCount } = await pool.query(
    "DELETE FROM fiddles WHERE id = $1 AND owner_id = $2", [req.params.id, req.user.id]);
  if (!rowCount) return res.status(404).json({ error: "Not your fiddle" });
  res.status(204).end();
});

app.use((err, req, res, next) => {
  const status = err.status || 500;
  if (status === 500) console.error(err);
  res.status(status).json({ error: status === 500 ? "Server error" : "Bad request" });
});

const SCHEMA = `
  CREATE TABLE IF NOT EXISTS fiddles (
    id         TEXT PRIMARY KEY,
    owner_id   INTEGER NOT NULL,
    owner_name TEXT NOT NULL,
    title      TEXT NOT NULL,
    html       TEXT NOT NULL,
    css        TEXT NOT NULL,
    js         TEXT NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
  );
  CREATE INDEX IF NOT EXISTS fiddles_owner ON fiddles (owner_id, updated_at DESC);
`;

// PostgreSQL may still be starting, and two replicas may race. Retry.
async function start() {
  for (let attempt = 1; ; attempt++) {
    try {
      await pool.query(SCHEMA);
      break;
    } catch (err) {
      if (attempt === 30) throw err;
      console.log("database not ready, retrying:", err.message);
      await new Promise((r) => setTimeout(r, 2000));
    }
  }
  const server = app.listen(PORT, () => console.log(`fiddle service on :${PORT}`));
  process.on("SIGTERM", () => server.close(() => pool.end()));
}

start();
```

### `fiddle/metrics.js`

```javascript
// Same three metrics, names, labels and buckets as the Flask service.
const client = require("prom-client");

const REQUESTS = new client.Counter({
  name: "http_requests_total",
  help: "Total HTTP requests",
  labelNames: ["method", "endpoint", "status"],
});

const LATENCY = new client.Histogram({
  name: "http_request_duration_seconds",
  help: "Request duration in seconds",
  labelNames: ["endpoint"],
  buckets: [0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10],
});

const IN_FLIGHT = new client.Gauge({
  name: "http_requests_in_flight",
  help: "Requests being handled right now",
});

function middleware(req, res, next) {
  if (req.path === "/metrics") return next();
  const start = process.hrtime.bigint();       // "before request"
  IN_FLIGHT.inc();

  res.once("close", () => {                        // "after request", also if the client gave up
    // the route pattern (/api/fiddles/:id), never the raw URL, to keep the label set small
    const endpoint = req.route ? req.route.path : "unmatched";
    const seconds = Number(process.hrtime.bigint() - start) / 1e9;
    LATENCY.labels(endpoint).observe(seconds);
    REQUESTS.labels(req.method, endpoint, String(res.statusCode)).inc();
    IN_FLIGHT.dec();
  });
  next();
}

async function handler(req, res) {
  res.set("Content-Type", client.register.contentType);
  res.send(await client.register.metrics());
}

module.exports = { middleware, handler };
```

### `fiddle/package.json`

```json
{
  "name": "fiddle-service",
  "version": "1.0.0",
  "private": true,
  "scripts": { "start": "node server.js" },
  "dependencies": {
    "express": "^5.1.0",
    "jsonwebtoken": "^9.0.2",
    "pg": "^8.16.0",
    "prom-client": "^15.1.3"
  }
}
```

### `fiddle/Dockerfile`

```dockerfile
FROM node:22-alpine
ENV NODE_ENV=production
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev
COPY server.js metrics.js ./
USER 1000
EXPOSE 3000
CMD ["node", "server.js"]
```

## 6. Frontend (React)

### `web/package.json`

```json
{
  "name": "fiddle-web",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": { "dev": "vite", "build": "vite build" },
  "dependencies": { "react": "^19.0.0", "react-dom": "^19.0.0" },
  "devDependencies": { "vite": "^8.0.0", "@vitejs/plugin-react": "^6.0.0" }
}
```

### `web/vite.config.js`

```javascript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

// In development Vite plays the role of the Traefik Ingress.
export default defineConfig({
  plugins: [react()],
  server: {
    proxy: {
      "/api/auth": "http://localhost:8000",
      "/api/fiddles": "http://localhost:3000",
    },
  },
});
```

### `web/index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Mini Fiddle</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

### `web/src/main.jsx`

```jsx
import { createRoot } from "react-dom/client";
import App from "./App.jsx";
import "./style.css";

createRoot(document.getElementById("root")).render(<App />);
```

### `web/src/api.js`

```javascript
export async function api(path, method = "GET", body) {
  const token = localStorage.getItem("token");
  const res = await fetch(path, {
    method,
    headers: {
      ...(body && { "Content-Type": "application/json" }),
      ...(token && { Authorization: `Bearer ${token}` }),
    },
    body: body && JSON.stringify(body),
  });
  if (res.status === 204) return null;
  const data = await res.json().catch(() => ({}));
  if (!res.ok) throw new Error(data.error || `Request failed (${res.status})`);
  return data;
}
```

### `web/src/Login.jsx`

```jsx
import { api } from "./api.js";

export default function Login({ onLogin, onError }) {
  async function submit(event) {
    event.preventDefault();
    const action = event.nativeEvent.submitter.value; // "login" or "register"
    const form = Object.fromEntries(new FormData(event.target));
    try {
      const data = await api(`/api/auth/${action}`, "POST", form);
      localStorage.setItem("token", data.token);
      localStorage.setItem("username", data.username);
      onLogin(data.username);
    } catch (e) {
      onError(e.message);
    }
  }

  return (
    <form onSubmit={submit}>
      <input name="username" placeholder="username" required />
      <input name="password" type="password" placeholder="password" required />
      <button value="login">Log in</button>
      <button value="register">Sign up</button>
    </form>
  );
}
```

### `web/src/App.jsx`

```jsx
import { useEffect, useState } from "react";
import { api } from "./api.js";
import Login from "./Login.jsx";

const NEW = {
  title: "Untitled",
  html: "<h1>Hello</h1>",
  css: "h1 { color: teal; }",
  js: "document.querySelector('h1').onclick = () => alert('hi');",
};

// One HTML document made of the three editors.
const page = ({ html, css, js }) =>
  `<!doctype html><style>${css}</style>${html}<script>${js}</script>`;

export default function App() {
  const [user, setUser] = useState(localStorage.getItem("username"));
  const [fiddle, setFiddle] = useState(NEW);
  const [list, setList] = useState([]);
  const [output, setOutput] = useState(page(NEW));
  const [message, setMessage] = useState("");

  const show = (f) => {
    setFiddle(f);
    setOutput(page(f));
    setMessage("");
  };

  // The URL hash is the fiddle id: https://site/#abc123 is a shareable link.
  useEffect(() => {
    const load = () => {
      const id = location.hash.slice(1);
      if (!id) return show(NEW);
      api(`/api/fiddles/${id}`).then(show).catch((e) => setMessage(e.message));
    };
    load();
    addEventListener("hashchange", load);
    return () => removeEventListener("hashchange", load);
  }, []);

  const refreshList = () =>
    api("/api/fiddles").then(setList).catch(() => logout());

  useEffect(() => {
    if (user) refreshList();
  }, [user]);

  function logout() {
    localStorage.clear();
    setUser(null);
    setList([]);
  }

  // Saving your own fiddle updates it; saving someone else's makes your copy.
  async function save() {
    const mine = list.some((f) => f.id === fiddle.id);
    try {
      const saved = await api(
        mine ? `/api/fiddles/${fiddle.id}` : "/api/fiddles",
        mine ? "PUT" : "POST",
        fiddle,
      );
      setFiddle(saved);
      history.replaceState(null, "", `#${saved.id}`);
      setMessage("Saved. Copy the address bar to share.");
      refreshList();
    } catch (e) {
      setMessage(e.message);
    }
  }

  const edit = (key) => (e) => setFiddle({ ...fiddle, [key]: e.target.value });

  return (
    <>
      <header>
        <input aria-label="title" value={fiddle.title} onChange={edit("title")} />
        <button onClick={() => setOutput(page(fiddle))}>Run</button>
        {user && <button onClick={save}>Save</button>}
        <button onClick={() => (location.hash ? (location.hash = "") : show(NEW))}>New</button>
        {user ? (
          <>
            <select value="" onChange={(e) => (location.hash = e.target.value)}>
              <option value="">My fiddles ({list.length})</option>
              {list.map((f) => (
                <option key={f.id} value={f.id}>{f.title}</option>
              ))}
            </select>
            <button onClick={logout}>Log out {user}</button>
          </>
        ) : (
          <Login onLogin={(name) => { setUser(name); setMessage(""); }} onError={setMessage} />
        )}
        <span role="status">{message}</span>
      </header>

      <main>
        {["html", "css", "js"].map((key) => (
          <textarea key={key} aria-label={key} placeholder={key} spellCheck="false"
            value={fiddle[key]} onChange={edit(key)} />
        ))}
        {/* No allow-same-origin: the user's code cannot read our localStorage token. */}
        <iframe title="output" sandbox="allow-scripts allow-modals" srcDoc={output} />
      </main>
    </>
  );
}
```

### `web/src/style.css`

```css
body { margin: 0; font-family: system-ui, sans-serif; }
#root { height: 100vh; display: flex; flex-direction: column; }
header, form { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
header { padding: 8px; border-bottom: 1px solid #ccc; }
main { flex: 1; display: grid; grid-template-columns: 1fr 1fr; grid-template-rows: 1fr 1fr; gap: 4px; padding: 4px; min-height: 0; }
textarea, iframe { width: 100%; height: 100%; box-sizing: border-box; border: 1px solid #ccc; }
textarea { font: 14px monospace; padding: 8px; resize: none; }
```

### `web/nginx.conf`

```nginx
server {
  listen 8080;
  root /usr/share/nginx/html;

  location / {
    try_files $uri /index.html;
  }
}
```

### `web/Dockerfile`

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginxinc/nginx-unprivileged:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
USER 101
EXPOSE 8080
```

## 7. Run it on your machine

```bash
docker run -d --name fiddle-pg -e POSTGRES_PASSWORD=dev -p 5432:5432 postgres:17-alpine
sleep 5
docker exec fiddle-pg psql -U postgres -c "CREATE DATABASE authdb" -c "CREATE DATABASE fiddledb"
```

Use the same secret in both API terminals.

```bash
# terminal 1
cd auth && python -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt
export JWT_SECRET=local-dev-secret-at-least-32-characters
export DATABASE_URL=postgresql+psycopg2://postgres:dev@localhost/authdb
gunicorn -b 127.0.0.1:8000 -w 1 --threads 8 app:app

# terminal 2
cd fiddle && npm install
export JWT_SECRET=local-dev-secret-at-least-32-characters
export DATABASE_URL=postgresql://postgres:dev@localhost/fiddledb
npm start

# terminal 3
cd web && npm install && npm run dev      # http://localhost:5173
```

## 8. Kubernetes manifests

Before applying, replace three placeholders: `YOUR_REGISTRY` (20, 30, 40), `fiddle.example.com` (50) and `you@example.com` (05).

### `k8s/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - 00-namespaces.yaml
  - 05-traefik.yaml
  - 10-postgres.yaml
  - 20-auth.yaml
  - 30-fiddle.yaml
  - 40-web.yaml
  - 50-ingress.yaml
  - 60-prometheus.yaml
  - 70-grafana.yaml
```

### `k8s/00-namespaces.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata: { name: traefik }
---
apiVersion: v1
kind: Namespace
metadata: { name: fiddle }
---
apiVersion: v1
kind: Namespace
metadata: { name: monitoring }
```

### `k8s/05-traefik.yaml`

```yaml
apiVersion: v1
kind: ServiceAccount
metadata: { name: traefik, namespace: traefik }
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata: { name: traefik }
rules:
  - apiGroups: [""]
    resources: [services, secrets]
    verbs: [get, list, watch]
  - apiGroups: [""]
    resources: [nodes]
    verbs: [get, list, watch]
  - apiGroups: [discovery.k8s.io]
    resources: [endpointslices]
    verbs: [get, list, watch]
  - apiGroups: [networking.k8s.io]
    resources: [ingresses, ingressclasses]
    verbs: [get, list, watch]
  - apiGroups: [networking.k8s.io]
    resources: [ingresses/status]
    verbs: [update]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata: { name: traefik }
roleRef: { apiGroup: rbac.authorization.k8s.io, kind: ClusterRole, name: traefik }
subjects: [{ kind: ServiceAccount, name: traefik, namespace: traefik }]
---
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata: { name: traefik }
spec: { controller: traefik.io/ingress-controller }
---
# Holds the Let's Encrypt account and certificates, so restarts don't request new ones.
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: traefik-acme, namespace: traefik }
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: do-block-storage
  resources: { requests: { storage: 1Gi } }
---
apiVersion: apps/v1
kind: Deployment
metadata: { name: traefik, namespace: traefik }
spec:
  replicas: 1                   # the built-in ACME client supports only one instance
  strategy: { type: Recreate }  # the volume can be attached to one pod at a time
  selector:
    matchLabels: { app: traefik }
  template:
    metadata:
      labels: { app: traefik }
    spec:
      serviceAccountName: traefik
      securityContext: { runAsNonRoot: true, runAsUser: 65532, runAsGroup: 65532, fsGroup: 65532 }
      initContainers:
        - name: acme-permissions    # Traefik refuses an acme.json that others can read
          image: busybox:1.37
          command: [sh, -c, "touch /data/acme.json && chmod 600 /data/acme.json"]
          volumeMounts: [{ name: acme, mountPath: /data }]
      containers:
        - name: traefik
          image: traefik:v3.8
          args:
            - --providers.kubernetesingress=true
            - --providers.kubernetesingress.ingressclass=traefik
            - --providers.kubernetesingress.ingressendpoint.publishedservice=traefik/traefik
            - --entrypoints.web.address=:8000
            - --entrypoints.web.http.redirections.entrypoint.to=:443
            - --entrypoints.web.http.redirections.entrypoint.scheme=https
            - --entrypoints.websecure.address=:8443
            - --certificatesresolvers.letsencrypt.acme.email=you@example.com
            - --certificatesresolvers.letsencrypt.acme.storage=/data/acme.json
            - --certificatesresolvers.letsencrypt.acme.httpchallenge.entrypoint=web
            # first try with Let's Encrypt staging; remove this line once it works
            - --certificatesresolvers.letsencrypt.acme.caserver=https://acme-staging-v02.api.letsencrypt.org/directory
            - --ping=true
            - --log.level=INFO
          ports:
            - { name: web, containerPort: 8000 }
            - { name: websecure, containerPort: 8443 }
            - { name: ping, containerPort: 8080 }
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: [ALL] }
          resources:
            requests: { cpu: 50m, memory: 64Mi }
            limits: { memory: 256Mi }
          volumeMounts: [{ name: acme, mountPath: /data }]
          readinessProbe:
            httpGet: { path: /ping, port: ping }
      volumes:
        - name: acme
          persistentVolumeClaim: { claimName: traefik-acme }
---
apiVersion: v1
kind: Service
metadata: { name: traefik, namespace: traefik }
spec:
  type: LoadBalancer            # DigitalOcean creates a load balancer with a public IP
  selector: { app: traefik }
  ports:
    - { name: web, port: 80, targetPort: web }
    - { name: websecure, port: 443, targetPort: websecure }
```

### `k8s/10-postgres.yaml`

```yaml
# One server, two databases: each service owns its own tables.
apiVersion: v1
kind: ConfigMap
metadata: { name: postgres-init, namespace: fiddle }
data:
  init.sql: |
    CREATE DATABASE authdb;
    CREATE DATABASE fiddledb;
---
apiVersion: v1
kind: Service
metadata: { name: postgres, namespace: fiddle }
spec:
  clusterIP: None
  selector: { app: postgres }
  ports: [{ port: 5432 }]
---
apiVersion: apps/v1
kind: StatefulSet
metadata: { name: postgres, namespace: fiddle }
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
      securityContext: { runAsNonRoot: true, runAsUser: 70, runAsGroup: 70, fsGroup: 70 }
      containers:
        - name: postgres
          image: postgres:17-alpine
          ports: [{ containerPort: 5432 }]
          env:
            - { name: PGDATA, value: /var/lib/postgresql/data/pgdata }
            - name: POSTGRES_PASSWORD
              valueFrom: { secretKeyRef: { name: app-secrets, key: POSTGRES_PASSWORD } }
          resources:
            requests: { cpu: 100m, memory: 256Mi }
            limits: { memory: 512Mi }
          volumeMounts:
            - { name: data, mountPath: /var/lib/postgresql/data }
            - { name: init, mountPath: /docker-entrypoint-initdb.d }   # runs only on an empty volume
          readinessProbe:
            exec: { command: [pg_isready, -h, 127.0.0.1, -U, postgres] }
            periodSeconds: 5
      volumes:
        - name: init
          configMap: { name: postgres-init }
  volumeClaimTemplates:
    - metadata: { name: data }
      spec:
        accessModes: [ReadWriteOnce]
        storageClassName: do-block-storage
        resources: { requests: { storage: 1Gi } }
---
# Only the two API services may connect to the database.
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: postgres, namespace: fiddle }
spec:
  podSelector: { matchLabels: { app: postgres } }
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchExpressions: [{ key: app, operator: In, values: [auth, fiddle] }]
      ports: [{ port: 5432 }]
```

### `k8s/20-auth.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: auth, namespace: fiddle }
spec:
  replicas: 2
  selector:
    matchLabels: { app: auth }
  template:
    metadata:
      labels: { app: auth }
      annotations: { prometheus.io/scrape: "true", prometheus.io/port: "8000" }
    spec:
      automountServiceAccountToken: false
      securityContext: { runAsNonRoot: true }
      containers:
        - name: auth
          image: registry.digitalocean.com/YOUR_REGISTRY/fiddle:auth-v1
          ports: [{ containerPort: 8000 }]
          env:
            - name: POSTGRES_PASSWORD     # must come before DATABASE_URL, which uses it
              valueFrom: { secretKeyRef: { name: app-secrets, key: POSTGRES_PASSWORD } }
            - name: DATABASE_URL
              value: postgresql+psycopg2://postgres:$(POSTGRES_PASSWORD)@postgres:5432/authdb
            - name: JWT_SECRET
              valueFrom: { secretKeyRef: { name: app-secrets, key: JWT_SECRET } }
          securityContext:
            allowPrivilegeEscalation: false
            capabilities: { drop: [ALL] }
          resources:
            requests: { cpu: 50m, memory: 128Mi }
            limits: { memory: 256Mi }
          readinessProbe:
            httpGet: { path: /healthz, port: 8000 }
            periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata: { name: auth, namespace: fiddle }
spec:
  selector: { app: auth }
  ports: [{ port: 80, targetPort: 8000 }]
```

### `k8s/30-fiddle.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: fiddle, namespace: fiddle }
spec:
  replicas: 2
  selector:
    matchLabels: { app: fiddle }
  template:
    metadata:
      labels: { app: fiddle }
      annotations: { prometheus.io/scrape: "true", prometheus.io/port: "3000" }
    spec:
      automountServiceAccountToken: false
      securityContext: { runAsNonRoot: true }
      containers:
        - name: fiddle
          image: registry.digitalocean.com/YOUR_REGISTRY/fiddle:fiddle-v1
          ports: [{ containerPort: 3000 }]
          env:
            - name: POSTGRES_PASSWORD     # must come before DATABASE_URL, which uses it
              valueFrom: { secretKeyRef: { name: app-secrets, key: POSTGRES_PASSWORD } }
            - name: DATABASE_URL
              value: postgresql://postgres:$(POSTGRES_PASSWORD)@postgres:5432/fiddledb
            - name: JWT_SECRET
              valueFrom: { secretKeyRef: { name: app-secrets, key: JWT_SECRET } }
          securityContext:
            allowPrivilegeEscalation: false
            capabilities: { drop: [ALL] }
          resources:
            requests: { cpu: 50m, memory: 96Mi }
            limits: { memory: 256Mi }
          readinessProbe:
            httpGet: { path: /healthz, port: 3000 }
            periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata: { name: fiddle, namespace: fiddle }
spec:
  selector: { app: fiddle }
  ports: [{ port: 80, targetPort: 3000 }]
```

### `k8s/40-web.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: web, namespace: fiddle }
spec:
  replicas: 2
  selector:
    matchLabels: { app: web }
  template:
    metadata:
      labels: { app: web }
    spec:
      automountServiceAccountToken: false
      securityContext: { runAsNonRoot: true }
      containers:
        - name: web
          image: registry.digitalocean.com/YOUR_REGISTRY/fiddle:web-v1
          ports: [{ containerPort: 8080 }]
          securityContext:
            allowPrivilegeEscalation: false
            capabilities: { drop: [ALL] }
          resources:
            requests: { cpu: 50m, memory: 32Mi }
            limits: { memory: 256Mi }
          readinessProbe:
            httpGet: { path: /, port: 8080 }
            periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata: { name: web, namespace: fiddle }
spec:
  selector: { app: web }
  ports: [{ port: 80, targetPort: 8080 }]
```

### `k8s/50-ingress.yaml`

```yaml
# One host, three services. /metrics and /healthz are not routed from outside.
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: fiddle
  namespace: fiddle
  annotations:
    traefik.ingress.kubernetes.io/router.entrypoints: websecure
    traefik.ingress.kubernetes.io/router.tls: "true"
    traefik.ingress.kubernetes.io/router.tls.certresolver: letsencrypt
spec:
  ingressClassName: traefik
  rules:
    - host: fiddle.example.com
      http:
        paths:
          - path: /api/auth
            pathType: Prefix
            backend: { service: { name: auth, port: { number: 80 } } }
          - path: /api/fiddles
            pathType: Prefix
            backend: { service: { name: fiddle, port: { number: 80 } } }
          - path: /
            pathType: Prefix
            backend: { service: { name: web, port: { number: 80 } } }
```

### `k8s/60-prometheus.yaml`

```yaml
apiVersion: v1
kind: ServiceAccount
metadata: { name: prometheus, namespace: monitoring }
---
# Prometheus finds pods by itself, but only in the app namespace (Role, not ClusterRole).
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: { name: prometheus, namespace: fiddle }
rules:
  - apiGroups: [""]
    resources: [pods]
    verbs: [get, list, watch]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: { name: prometheus, namespace: fiddle }
roleRef: { apiGroup: rbac.authorization.k8s.io, kind: Role, name: prometheus }
subjects: [{ kind: ServiceAccount, name: prometheus, namespace: monitoring }]
---
apiVersion: v1
kind: ConfigMap
metadata: { name: prometheus-config, namespace: monitoring }
data:
  prometheus.yml: |
    global:
      scrape_interval: 15s
    scrape_configs:
      - job_name: fiddle-apps
        kubernetes_sd_configs:
          - role: pod
            namespaces: { names: [fiddle] }
        relabel_configs:
          - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
            regex: "true"
            action: keep
          - source_labels: [__meta_kubernetes_pod_ip, __meta_kubernetes_pod_annotation_prometheus_io_port]
            separator: ":"
            target_label: __address__
          - source_labels: [__meta_kubernetes_pod_label_app]
            target_label: service
          - source_labels: [__meta_kubernetes_pod_name]
            target_label: pod
---
apiVersion: apps/v1
kind: Deployment
metadata: { name: prometheus, namespace: monitoring }
spec:
  replicas: 1
  selector:
    matchLabels: { app: prometheus }
  template:
    metadata:
      labels: { app: prometheus }
    spec:
      serviceAccountName: prometheus
      securityContext: { runAsNonRoot: true, runAsUser: 65534, fsGroup: 65534 }
      containers:
        - name: prometheus
          image: prom/prometheus:v3.5.0
          args:
            - --config.file=/etc/prometheus/prometheus.yml
            - --storage.tsdb.path=/prometheus
            - --storage.tsdb.retention.time=3d
          ports: [{ containerPort: 9090 }]
          resources:
            requests: { cpu: 100m, memory: 256Mi }
            limits: { memory: 512Mi }
          volumeMounts:
            - { name: config, mountPath: /etc/prometheus }
            - { name: data, mountPath: /prometheus }
          readinessProbe:
            httpGet: { path: /-/ready, port: 9090 }
      volumes:
        - name: config
          configMap: { name: prometheus-config }
        - name: data
          emptyDir: {}       # history is lost if the pod restarts
---
apiVersion: v1
kind: Service
metadata: { name: prometheus, namespace: monitoring }
spec:
  selector: { app: prometheus }
  ports: [{ port: 9090 }]
```

### `k8s/70-grafana.yaml`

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
  fiddle.json: |
    {
      "title": "Fiddle services",
      "uid": "fiddle",
      "refresh": "10s",
      "time": {
        "from": "now-1h",
        "to": "now"
      },
      "templating": {
        "list": [
          {
            "name": "service",
            "type": "query",
            "datasource": {
              "type": "prometheus",
              "uid": "prometheus"
            },
            "query": "label_values(http_requests_total, service)",
            "refresh": 2,
            "includeAll": true,
            "multi": true,
            "current": {
              "text": "All",
              "value": "$__all"
            }
          }
        ]
      },
      "panels": [
        {
          "id": 1,
          "type": "timeseries",
          "title": "Requests per second",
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
          "fieldConfig": {
            "defaults": {
              "unit": "reqps"
            }
          },
          "targets": [
            {
              "refId": "A",
              "expr": "sum by (service) (rate(http_requests_total{service=~\"$service\", endpoint!=\"/healthz\"}[5m]))",
              "legendFormat": "{{service}}"
            }
          ]
        },
        {
          "id": 2,
          "type": "timeseries",
          "title": "Latency p95 by endpoint",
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
          "fieldConfig": {
            "defaults": {
              "unit": "s"
            }
          },
          "targets": [
            {
              "refId": "A",
              "expr": "histogram_quantile(0.95, sum by (le, service, endpoint) (rate(http_request_duration_seconds_bucket{service=~\"$service\", endpoint!=\"/healthz\"}[5m])))",
              "legendFormat": "{{service}} {{endpoint}}"
            }
          ]
        },
        {
          "id": 3,
          "type": "timeseries",
          "title": "Share of 5xx responses",
          "datasource": {
            "type": "prometheus",
            "uid": "prometheus"
          },
          "gridPos": {
            "x": 0,
            "y": 8,
            "w": 12,
            "h": 8
          },
          "fieldConfig": {
            "defaults": {
              "unit": "percentunit"
            }
          },
          "targets": [
            {
              "refId": "A",
              "expr": "sum by (service) (rate(http_requests_total{service=~\"$service\", endpoint!=\"/healthz\", status=~\"5..\"}[5m])) / sum by (service) (rate(http_requests_total{service=~\"$service\", endpoint!=\"/healthz\"}[5m]))",
              "legendFormat": "{{service}}"
            }
          ]
        },
        {
          "id": 4,
          "type": "timeseries",
          "title": "Requests in flight",
          "datasource": {
            "type": "prometheus",
            "uid": "prometheus"
          },
          "gridPos": {
            "x": 12,
            "y": 8,
            "w": 12,
            "h": 8
          },
          "fieldConfig": {
            "defaults": {
              "unit": "short"
            }
          },
          "targets": [
            {
              "refId": "A",
              "expr": "sum by (service) (http_requests_in_flight{service=~\"$service\"})",
              "legendFormat": "{{service}}"
            }
          ]
        },
        {
          "id": 5,
          "type": "timeseries",
          "title": "Requests per second by status",
          "datasource": {
            "type": "prometheus",
            "uid": "prometheus"
          },
          "gridPos": {
            "x": 0,
            "y": 16,
            "w": 12,
            "h": 8
          },
          "fieldConfig": {
            "defaults": {
              "unit": "reqps"
            }
          },
          "targets": [
            {
              "refId": "A",
              "expr": "sum by (status) (rate(http_requests_total{service=~\"$service\", endpoint!=\"/healthz\"}[5m]))",
              "legendFormat": "{{status}}"
            }
          ]
        },
        {
          "id": 6,
          "type": "timeseries",
          "title": "Latency p50 by service",
          "datasource": {
            "type": "prometheus",
            "uid": "prometheus"
          },
          "gridPos": {
            "x": 12,
            "y": 16,
            "w": 12,
            "h": 8
          },
          "fieldConfig": {
            "defaults": {
              "unit": "s"
            }
          },
          "targets": [
            {
              "refId": "A",
              "expr": "histogram_quantile(0.5, sum by (le, service) (rate(http_request_duration_seconds_bucket{service=~\"$service\", endpoint!=\"/healthz\"}[5m])))",
              "legendFormat": "{{service}}"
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

Traefik uses the standard `Ingress` resource, so no Helm chart or custom resource definitions are needed.

## 9. Deploy

You need `doctl` (logged in), `kubectl`, `docker` and a domain. The cluster nodes, load balancer and volumes are billed by DigitalOcean, so check current prices first.

### 9.1 Cluster and registry

```bash
doctl kubernetes cluster create fiddle --region blr1 --size s-2vcpu-4gb --count 2
export REG=your-registry-name
doctl registry create $REG --subscription-tier starter    # skip if you have one
doctl registry login
doctl kubernetes cluster registry add fiddle              # lets the cluster pull images
```

### 9.2 Images

The free registry tier allows one repository, so the three images are tags of one repository.

```bash
for s in auth fiddle web; do
  docker build --platform linux/amd64 -t registry.digitalocean.com/$REG/fiddle:$s-v1 $s
  docker push registry.digitalocean.com/$REG/fiddle:$s-v1
done
sed -i "s/YOUR_REGISTRY/$REG/" k8s/20-auth.yaml k8s/30-fiddle.yaml k8s/40-web.yaml
sed -i "s/fiddle.example.com/fiddle.yourdomain.com/" k8s/50-ingress.yaml
sed -i "s/you@example.com/you@yourdomain.com/" k8s/05-traefik.yaml
```

On macOS use `sed -i ''`.

### 9.3 Secrets

```bash
kubectl apply -f k8s/00-namespaces.yaml
kubectl create secret generic app-secrets -n fiddle \
  --from-literal=POSTGRES_PASSWORD=$(openssl rand -hex 16) \
  --from-literal=JWT_SECRET=$(openssl rand -hex 32)
kubectl create secret generic grafana-admin -n monitoring \
  --from-literal=password=$(openssl rand -hex 12)
```

Keep the password hex or alphanumeric because it goes inside a database URL.

### 9.4 Apply and point DNS

```bash
kubectl apply -k k8s/
kubectl get svc -n traefik traefik -w      # wait for EXTERNAL-IP
```

Create an `A` record for your host pointing to that IP. On Cloudflare set it to **DNS only** (grey cloud) while the certificate is issued.

```bash
kubectl rollout status statefulset/postgres -n fiddle
kubectl rollout status deploy/auth -n fiddle
kubectl rollout status deploy/fiddle -n fiddle
kubectl logs -n traefik deploy/traefik -f
```

If the record did not exist when Traefik first tried, restart it: `kubectl rollout restart deploy/traefik -n traefik`.

### 9.5 Switch to a real certificate

The manifest starts on Let's Encrypt **staging**, so your browser warns about the certificate. This protects you from the production rate limits while DNS is still wrong. Once the logs show no ACME errors:

1. Delete the `acme.caserver` line in `k8s/05-traefik.yaml`.
2. Remove the stored staging certificate, then apply and restart:

```bash
kubectl exec -n traefik deploy/traefik -- rm /data/acme.json
kubectl apply -k k8s/
kubectl rollout restart deploy/traefik -n traefik
```

## 10. Try the API

```bash
H=https://fiddle.yourdomain.com
TOKEN=$(curl -s $H/api/auth/register -H 'Content-Type: application/json' \
  -d '{"username":"alice","password":"password123"}' | python3 -c 'import sys,json;print(json.load(sys.stdin)["token"])')

curl -s $H/api/fiddles -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"title":"hello","html":"<h1>hi</h1>"}'
curl -s $H/api/fiddles -H "Authorization: Bearer $TOKEN"
```

## 11. Monitoring

Neither `/metrics` endpoint is routed by the Ingress. Prometheus reads them inside the cluster, from every pod annotated `prometheus.io/scrape`.

```bash
kubectl port-forward -n monitoring svc/grafana 3001:3000
kubectl get secret grafana-admin -n monitoring -o jsonpath='{.data.password}' | base64 -d
kubectl port-forward -n monitoring svc/prometheus 9090:9090      # optional, see Status > Targets
```

Open <http://localhost:3001>, log in as `admin`, and open the **Fiddle services** dashboard. It shows requests per second, p95 and p50 latency, share of 5xx responses, requests in flight and requests by status. The 5xx panel stays empty until something fails.

## 12. Troubleshooting

| Symptom | Check |
|---|---|
| `ImagePullBackOff` | the registry was added to the cluster and `YOUR_REGISTRY` was replaced |
| Pod stuck in `CreateContainerConfigError` | `app-secrets` or `grafana-admin` is missing |
| Certificate warning | staging is still on (9.5), DNS is wrong, or port 80 is blocked |
| `404 page not found` | the host in `50-ingress.yaml` does not match the URL |
| `502 Bad Gateway` | the pods behind that path are not ready |
| Every `/api/fiddles` call returns 401 | the two services have different `JWT_SECRET` values; restart both |
| Database password changed, logins fail | the volume keeps the first password |

## 13. Limits of this version

- One Traefik pod and one PostgreSQL pod, with no backups.
- No rate limiting or per-user quota.
- Both services share one signing secret, so `fiddle` could also create tokens. RS256 with a key pair would prevent that.
- The token is in `localStorage`, so a cross-site scripting bug in the React app would expose it.

## 14. Teardown

```bash
kubectl delete -k k8s/                 # removes the load balancer and Traefik's volume
kubectl delete pvc --all -n fiddle     # deletes the database for good
doctl kubernetes cluster delete fiddle
```

Then check the DigitalOcean control panel for leftover volumes or load balancers.

## What was tested

| Check | Result |
|---|---|
| Both APIs on a real PostgreSQL 16: register, login, ownership, bad tokens, bad JSON | passed |
| Browser run with the Vite dev server: sign up, run, save, share link, sandbox cannot read the token | passed |
| All manifests applied to a local Kubernetes 1.32 API server, pod specs accepted | passed |
| Traefik 3.8.3 with the shipped permissions routing `/api/auth` and `/api/fiddles` over HTTPS, and redirecting HTTP | passed |
| Prometheus 3.5.0 finding both APIs with the shipped config; dashboard queries | passed |

**Not tested:** Docker builds, the nginx image, a real DigitalOcean cluster, Let's Encrypt issuance, volume permissions, NetworkPolicy enforcement and the Grafana screens.