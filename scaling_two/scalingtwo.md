# Deploy an Express + React App to a Real Server — A Beginner's Step-by-Step Guide

> Based on the structure of the freeCodeCamp course *"Full-Stack Deployment"* by Imad Saddik (Ubuntu server on DigitalOcean, SSH hardening, firewall, Nginx, Supervisor, Let's Encrypt, Cloudflare, GitHub Actions CI/CD, monitoring and maintenance).
> Video timestamps are shown like `⏱ 0:57:00` so you can watch the matching part of the video next to each step.

---

## 0. Read this first (important and honest)

**What this guide is.** One markdown file that takes you from *"I have an app on my laptop"* to *"my app is live on the internet, secured, automatically deployed from GitHub, and tuned to handle more traffic."*

**What I changed compared to the video.** The video builds a **Python FastAPI + Vue/Vite + Meilisearch** project. You asked for a **simple Express backend with a frontend**, so:

| In the video | In this guide | Why |
|---|---|---|
| FastAPI (Python) | **Express (Node.js)** | You asked for Express |
| Gunicorn + Uvicorn workers | **Node `cluster` workers** (several copies of Express) | Same idea: many worker processes behind one port |
| Supervisord | **Supervisor** (same tool) | Keeps the app alive and restarts it if it crashes |
| Vue/Vite frontend | **React + Vite** frontend | Same build tool and same Vite proxy trick |
| Module 3 (Meilisearch search engine) | **Skipped** | Our app has no database. See the note in Part 3 |
| Bandit (Python security scan) | **CodeQL + `npm audit`** | Bandit only scans Python; these are the Node equivalents |
| Locust (Python load test) | **autocannon** (Node) | Same purpose, no Python needed |

**What "scaling" means in the video.** The course scales **one server** well; it does *not* use Kubernetes or many servers. The scaling tools are:

1. **Multiple worker processes** (use every CPU core)
2. **Swap memory** (survive memory spikes on a small server)
3. **Nginx** in front (serves static files fast, forwards only API calls to Node)
4. **Cloudflare CDN caching** (visitors get static files from a server near them)
5. **Rolling restarts** (deploy new code without downtime)
6. **Monitoring + load testing** (measure, then resize the server)

Part 7 explains each of these and what to do when one server is no longer enough.

**A note on how I built this guide.** I could not watch the video itself. I built the guide from the course description and the chapter list (timestamps and topics). The commands are the standard, widely used ways to do each step, and I wrote and checked them carefully, but your video author may do small things differently. When the video and this guide disagree, learn the idea from the video and use the guide's commands as a working reference.

**What you need before starting**

- A computer with a terminal (macOS, Linux, or Windows with PowerShell/Git Bash/WSL)
- [Node.js](https://nodejs.org/) LTS installed locally (check with `node -v`; version 22 or newer is ideal)
- [Git](https://git-scm.com/) and a [GitHub](https://github.com/) account
- A [DigitalOcean](https://www.digitalocean.com/) account (the video description links a free-credit offer for new accounts)
- A domain name (about $10/year, for example from [Porkbun](https://porkbun.com/)) — needed from Part 4 onward
- A free [Cloudflare](https://www.cloudflare.com/) account — needed in Part 4
- Time: plan 6–10 hours spread over several days. Do not rush the server parts; a typo there can lock you out.

**Words you will see everywhere**

| Word | Plain-English meaning |
|---|---|
| **Server / Droplet** | A computer in a data center that you rent. DigitalOcean calls its rented computers *Droplets*. |
| **SSH** | A secure way to type commands on that remote computer from your laptop. |
| **Firewall (UFW)** | A bouncer that decides which doors (ports) of the server are open. |
| **Reverse proxy (Nginx)** | A receptionist: visitors talk to Nginx, and Nginx passes work to your app. |
| **Process manager (Supervisor)** | A babysitter that restarts your app if it crashes and starts it when the server boots. |
| **CI/CD** | Robots that test your code (CI) and put it on the server (CD) every time you push to GitHub. |
| **CDN (Cloudflare)** | Copies of your files stored in many cities so visitors download from a nearby one. |

---

## 1. The Big Picture (your visual map)

### 1.1 What the finished system looks like

```
   VISITOR'S BROWSER
          │   https://yourdomain.com
          ▼
 ┌──────────────────────┐
 │      CLOUDFLARE      │  DNS + CDN cache + attack filtering + HTTPS to visitors
 └──────────┬───────────┘
            │  HTTPS (encrypted again, "Full (strict)")
            ▼
 ╔════════════════ DIGITALOCEAN DROPLET (Ubuntu 24.04) ═══════════════════╗
 ║                                                                        ║
 ║  🔥 UFW firewall: ONLY ports 22 (SSH), 80 (HTTP), 443 (HTTPS) are open ║
 ║  🛡  Fail2ban: bans IPs that keep guessing SSH passwords               ║
 ║                                                                        ║
 ║   ┌───────────────────────── NGINX (ports 80/443) ──────────────────┐  ║
 ║   │  /          → serves static React files  (current/frontend/dist)│  ║
 ║   │  /assets/*  → same, cached for a year                           │  ║
 ║   │  /api/*     → forwards to Express at 127.0.0.1:3000             │  ║
 ║   └────────────────────────────────┬────────────────────────────────┘  ║
 ║                                    ▼                                   ║
 ║   SUPERVISOR (babysitter) ──starts/restarts──►  Node "primary"        ║
 ║                                                   ├─► worker 1 (pid A) ║
 ║                                                   └─► worker 2 (pid B) ║
 ║                                                                        ║
 ║   /var/www/express-app/                                                ║
 ║      releases/2026…-abc123/   ← every deploy is a new folder           ║
 ║      current ─────────────────► (symlink to the active release)        ║
 ╚════════════════════════════════════════════════════════════════════════╝
            ▲
            │  rsync over SSH (only GitHub Actions does this, after CI passes)
 ┌──────────┴───────────┐
 │    GITHUB ACTIONS    │  test → audit → build → e2e → (you approve) → deploy
 └──────────┬───────────┘
            ▲  git push / pull request
          YOU
```

The same picture as a diagram (GitHub, VS Code preview, and Obsidian can draw this):

```mermaid
flowchart TD
    V[Visitor browser] -->|https| CF[Cloudflare CDN + DNS]
    CF -->|HTTPS Full strict| NG[Nginx :443]
    subgraph Droplet[Ubuntu Droplet]
      FW[UFW firewall: 22, 80, 443]
      F2B[Fail2ban]
      NG -->|/ and /assets| STATIC[React build files]
      NG -->|/api| PRIMARY[Node primary :3000]
      SUP[Supervisor] -.keeps alive.-> PRIMARY
      PRIMARY --> W1[Worker 1]
      PRIMARY --> W2[Worker 2]
    end
    GH[GitHub Actions] -->|rsync + ssh| Droplet
    DEV[You] -->|git push| GH
```

### 1.2 What happens when someone opens your site

```mermaid
sequenceDiagram
    participant B as Browser
    participant C as Cloudflare
    participant N as Nginx
    participant E as Express worker
    B->>C: GET https://yourdomain.com/
    C->>N: (cache miss) GET /
    N-->>C: index.html (static file, no Node involved)
    C-->>B: index.html
    B->>C: GET /assets/app-abc123.js
    C-->>B: cached copy (fast, from a nearby city)
    B->>C: GET /api/info
    C->>N: GET /api/info (API calls are never cached)
    N->>E: proxy to 127.0.0.1:3000
    E-->>N: JSON {message, workerPid...}
    N-->>C: JSON
    C-->>B: JSON
```

**Key idea:** Node/Express only does the *dynamic* work (`/api/...`). Nginx and Cloudflare handle all the boring static files. That alone is a big part of "scaling".

### 1.3 The security layers (like an onion)

```
 Layer 1  Cloudflare ........ hides your server, filters junk traffic
 Layer 2  UFW firewall ...... only 3 ports open
 Layer 3  SSH hardening ..... keys only, no root login, Fail2ban
 Layer 4  Nginx ............. security headers, Content-Security-Policy, hides version
 Layer 5  Express ........... listens on 127.0.0.1 only (not reachable from outside!)
 Layer 6  CI pipeline ....... dependency audit, CodeQL, ZAP scan before/after deploy
```

---

## 2. The Roadmap (follow in this order)

```
PART 1  Build the app on your laptop ............ (you are here first)
   │
PART 2  Rent + lock down a server ............... video Module 1  (⏱ 0:17:21)
   │
PART 3  Run the app on the server ............... video Module 2  (⏱ 1:19:28)
   │       Supervisor, Nginx, security headers
   │       (video Module 3, Meilisearch, skipped)
   │
PART 4  Domain + HTTPS + Cloudflare ............. video Module 4  (⏱ 4:16:52)
   │
PART 5  Automate with GitHub Actions ............ video Module 5  (⏱ 5:29:37)
   │
PART 6  Monitor, tune, maintain ................. video Module 6  (⏱ 9:09:23)
   │
PART 7  Scaling explained + what's next
```

**Why the course does everything by hand first:** if you type every command yourself, then later automate it, you understand what the robot is doing. If a deploy breaks at 2 a.m., you will know where to look.

### Progress checklist (copy this into your notes)

- [ ] Part 1: app works on my laptop (`localhost:5173`)
- [ ] Part 2: server created, I can log in as `deploy`, root login disabled, firewall on, Fail2ban on
- [ ] Part 3: app reachable at `http://SERVER_IP`
- [ ] Part 4: app reachable at `https://yourdomain.com` with a padlock, Cloudflare proxy on
- [ ] Part 5: pushing to `main` deploys automatically (after my approval)
- [ ] Part 6: analytics page, monitoring, load test done
- [ ] Part 7: I understand how to scale further

---

# PART 1 — Build the App on Your Laptop

**Goal:** a tiny but realistic app. The React page has buttons that call the Express API. The API answers with *which worker process* replied. Later this lets you literally **see** load balancing between workers.

### Final folder structure

```
express-droplet-app/
├── .github/
│   ├── dependabot.yml
│   └── workflows/
│       ├── ci.yml
│       ├── codeql.yml
│       ├── dast.yml
│       └── deploy.yml
├── .gitignore
├── .pre-commit-config.yaml
├── backend/
│   ├── package.json
│   ├── app.js            ← the Express app (routes)
│   ├── worker.js         ← starts ONE Express server
│   ├── primary.js        ← starts and supervises MANY workers (production)
│   └── test/
│       └── app.test.js
├── deploy/
│   └── activate.sh       ← runs on the server to switch to a new release
└── frontend/
    ├── package.json
    ├── vite.config.js
    ├── playwright.config.js
    ├── index.html
    ├── e2e/
    │   └── app.spec.js
    └── src/
        ├── main.jsx
        ├── App.jsx
        └── App.css
```

### Step 1.1 — Create the project folders

**What & why:** we make one folder (a *monorepo*) containing backend and frontend so one GitHub repository deploys everything together.

```bash
mkdir express-droplet-app
cd express-droplet-app
mkdir -p backend/test frontend/src frontend/e2e deploy .github/workflows
git init
```

**Expected result:** no output except a line like `Initialized empty Git repository`.

### Step 1.2 — Backend: `package.json`

**What & why:** this file names your project, lists dependencies (only Express), and defines three shortcuts:
- `npm run dev` → one Express process that restarts when you edit code (for development)
- `npm start` → the production launcher with several workers
- `npm test` → runs the tests

`"type": "module"` lets us use modern `import` syntax.

Create `backend/package.json`:

```json
{
  "name": "express-droplet-backend",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "main": "primary.js",
  "scripts": {
    "dev": "node --watch worker.js",
    "start": "node primary.js",
    "test": "node --test"
  },
  "dependencies": {
    "express": "^4.21.2"
  }
}
```

### Step 1.3 — Backend: the Express app (`app.js`)

**What & why:** this file only *describes* the app (its routes). It does not start a server. Keeping "what the app does" separate from "how it is started" lets tests and the worker both reuse it.

The routes:

| Route | Purpose |
|---|---|
| `GET /api/health` | Used by scripts to ask "are you alive?" |
| `GET /api/info` | Returns a greeting, the **worker process id**, app **version**, and **your IP** |
| `GET /api/work` | Burns ~50 ms of CPU on purpose, so we can load-test later |
| anything else under `/api` | Returns a clean JSON 404 |

`app.set("trust proxy", "loopback")` tells Express: *"the proxy sitting on this same machine (Nginx) is trusted, so believe its `X-Forwarded-For` header when you report the visitor's IP."*

Create `backend/app.js`:

```js
import express from "express";
import os from "node:os";

export function createApp() {
  const app = express();

  // Do not advertise that we use Express (tiny security win).
  app.disable("x-powered-by");

  // Trust Nginx running on the same machine, so req.ip is the real visitor IP.
  app.set("trust proxy", "loopback");

  app.get("/api/health", (req, res) => {
    res.json({ status: "ok" });
  });

  app.get("/api/info", (req, res) => {
    res.json({
      message: "Hello from Express!",
      workerPid: process.pid, // which worker process answered
      hostname: os.hostname(),
      version: process.env.APP_VERSION || "dev",
      yourIp: req.ip,
      time: new Date().toISOString(),
    });
  });

  // Burns CPU for ~50ms. Used only for load testing in Part 6.
  app.get("/api/work", (req, res) => {
    const end = Date.now() + 50;
    let x = 0;
    while (Date.now() < end) {
      x += Math.sqrt(Math.random());
    }
    res.json({ workerPid: process.pid, done: true });
  });

  // Unknown API routes -> JSON 404 (not an HTML page).
  app.use("/api", (req, res) => {
    res.status(404).json({ error: "Not found" });
  });

  // Last-resort error handler: never leak stack traces to visitors.
  // eslint-disable-next-line no-unused-vars
  app.use((err, req, res, next) => {
    console.error(err);
    res.status(500).json({ error: "Internal server error" });
  });

  return app;
}
```

### Step 1.4 — Backend: one worker (`worker.js`)

**What & why:** this starts **one** Express server. Important details:

- It listens on `127.0.0.1` (the machine itself), **not** `0.0.0.0` (the whole internet). Only Nginx on the same machine can talk to it. This is a security layer.
- It reads an optional `.env` file next to it. The deploy robot will write `APP_VERSION` into that file, so you can see which version is live.
- On `SIGTERM` (the polite "please stop" signal) it finishes current requests and exits. That is what makes deploys smooth.

Create `backend/worker.js`:

```js
import path from "node:path";
import { fileURLToPath } from "node:url";
import { createApp } from "./app.js";

const __dirname = path.dirname(fileURLToPath(import.meta.url));

// Load backend/.env if it exists (Node 20.12+). Missing file is fine on your laptop.
try {
  process.loadEnvFile(path.join(__dirname, ".env"));
} catch {
  /* no .env file: use defaults */
}

const PORT = Number(process.env.PORT || 3000);
const HOST = process.env.HOST || "127.0.0.1";

const server = createApp().listen(PORT, HOST, () => {
  console.log(`[worker ${process.pid}] listening on http://${HOST}:${PORT}`);
});

function shutdown() {
  // Stop accepting new requests, finish the running ones, then exit.
  server.close(() => process.exit(0));
  // If something hangs, force-exit after 10 seconds.
  setTimeout(() => process.exit(1), 10_000).unref();
}

process.on("SIGTERM", shutdown);
process.on("SIGINT", shutdown);
```

### Step 1.5 — Backend: many workers (`primary.js`)

**What & why:** Node runs your JavaScript on **one CPU core**. If your server has 2 cores, one Node process wastes one of them. Node's built-in **`cluster`** module fixes that: a **primary** process starts several **workers**, and the operating system hands each incoming connection to a worker in turn. This is the Node version of "Gunicorn with several Uvicorn workers" from the video (⏱ 1:52:01).

```
          port 3000
              │
        ┌─────┴─────┐
        │  PRIMARY  │  (does no web work, just manages workers)
        └─┬───────┬─┘
          ▼       ▼
     worker 1   worker 2      ← each is a full copy of your Express app
```

What this file does:

1. Starts `WORKERS` workers (default 2).
2. If a worker dies, starts a replacement (self-healing).
3. On signal **`SIGUSR2`** it does a **rolling restart**: start one *new* worker, wait until it is ready, then gracefully retire one *old* worker, and repeat. At every moment, at least one worker is serving visitors → **zero downtime**.
4. On **`SIGTERM`** (server shutdown) it retires all workers politely.
5. `WORKER_ENTRY` lets production point at `.../current/backend/worker.js`. Because `current` is a symlink that changes on each deploy, newly started workers automatically run the **new** code (Part 5 explains this in pictures).

Create `backend/primary.js`:

```js
import cluster from "node:cluster";
import path from "node:path";
import { fileURLToPath } from "node:url";

const __dirname = path.dirname(fileURLToPath(import.meta.url));
const WORKERS = Number(process.env.WORKERS || 2);
const WORKER_ENTRY = process.env.WORKER_ENTRY || path.join(__dirname, "worker.js");

// Tell the cluster module which file each worker should run.
cluster.setupPrimary({ exec: WORKER_ENTRY });

let shuttingDown = false;
let restarting = false;

console.log(`[primary ${process.pid}] starting ${WORKERS} worker(s) from ${WORKER_ENTRY}`);
for (let i = 0; i < WORKERS; i++) {
  cluster.fork();
}

// Self-healing: if a worker crashes, start a replacement.
cluster.on("exit", (worker, code, signal) => {
  if (shuttingDown) {
    if (Object.keys(cluster.workers).length === 0) process.exit(0);
    return;
  }
  // Workers we retired on purpose, or trial workers that failed, are not replaced.
  if (worker.exitedAfterDisconnect || worker.isTrial) return;

  console.log(
    `[primary] worker ${worker.process.pid} died (code=${code}, signal=${signal}). Starting a replacement.`
  );
  cluster.fork();
});

// Rolling restart: replace workers one at a time, never all at once.
async function rollingRestart() {
  if (restarting) return;
  restarting = true;
  console.log("[primary] rolling restart: begin");

  const oldWorkers = Object.values(cluster.workers);
  for (const oldWorker of oldWorkers) {
    // 1) start a fresh worker (marked "trial" until it proves it can start)
    const fresh = cluster.fork();
    fresh.isTrial = true;

    const started = await new Promise((resolve) => {
      fresh.once("listening", () => resolve(true));
      fresh.once("exit", () => resolve(false));
    });

    if (!started) {
      console.error("[primary] new worker failed to start. Aborting; old workers keep serving.");
      restarting = false;
      return;
    }
    fresh.isTrial = false;

    // 2) retire one old worker: finish its requests, then exit
    await new Promise((resolve) => {
      const killTimer = setTimeout(() => oldWorker.kill("SIGKILL"), 10_000);
      oldWorker.once("exit", () => {
        clearTimeout(killTimer);
        resolve();
      });
      oldWorker.disconnect();
    });
  }

  restarting = false;
  console.log("[primary] rolling restart: done");
}

function shutdown() {
  if (shuttingDown) return;
  shuttingDown = true;
  console.log("[primary] shutting down workers");
  for (const worker of Object.values(cluster.workers)) {
    worker.disconnect();
  }
  // Safety net: never hang forever.
  setTimeout(() => process.exit(0), 8_000).unref();
}

process.on("SIGUSR2", () => {
  rollingRestart().catch((err) => {
    console.error(err);
    restarting = false;
  });
});
process.on("SIGTERM", shutdown);
process.on("SIGINT", shutdown);
```

### Step 1.6 — Backend: a test (`test/app.test.js`)

**What & why:** CI (Part 5) will run this on every push. If someone breaks the API, the deploy is blocked. This test starts the app on a random free port and checks three behaviors, using only tools built into Node.

Create `backend/test/app.test.js`:

```js
import { test, before, after } from "node:test";
import assert from "node:assert/strict";
import { createApp } from "../app.js";

let server;
let baseUrl;

before(async () => {
  server = createApp().listen(0, "127.0.0.1"); // port 0 = pick any free port
  await new Promise((resolve) => server.once("listening", resolve));
  baseUrl = `http://127.0.0.1:${server.address().port}`;
});

after(() => {
  server.closeAllConnections();
  server.close();
});

test("GET /api/health returns ok", async () => {
  const res = await fetch(`${baseUrl}/api/health`);
  assert.equal(res.status, 200);
  assert.deepEqual(await res.json(), { status: "ok" });
});

test("GET /api/info returns greeting and worker pid", async () => {
  const res = await fetch(`${baseUrl}/api/info`);
  assert.equal(res.status, 200);
  const body = await res.json();
  assert.equal(body.message, "Hello from Express!");
  assert.equal(typeof body.workerPid, "number");
});

test("unknown /api route returns a JSON 404", async () => {
  const res = await fetch(`${baseUrl}/api/nope`);
  assert.equal(res.status, 404);
  assert.deepEqual(await res.json(), { error: "Not found" });
});
```

### Step 1.7 — Install and run the backend

```bash
cd backend
npm install        # creates node_modules and package-lock.json
npm test           # should print "pass 3"
npm run dev        # starts ONE worker on http://127.0.0.1:3000
```

In a **second terminal**:

```bash
curl http://127.0.0.1:3000/api/info
```

**Expected result:** JSON such as `{"message":"Hello from Express!","workerPid":12345,...}`.

Stop the dev server with `Ctrl + C`. Also try the multi-worker launcher once:

```bash
npm start
```

You will see two `[worker ...] listening` lines with two *different* pids. `Ctrl + C` stops everything.

> ✅ **Commit `package-lock.json`.** The server and CI use `npm ci`, which installs *exactly* the versions in that file. This makes your deploys repeatable.

### Step 1.8 — Frontend: `package.json`

**What & why:** React draws the page; **Vite** is the tool that runs a fast dev server and builds the final static files (`dist/`). Playwright (used in Part 5) tests the page in a real browser.

Create `frontend/package.json`:

```json
{
  "name": "express-droplet-frontend",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview --host 127.0.0.1 --port 4173",
    "test:e2e": "playwright test"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@playwright/test": "^1.48.0",
    "@vitejs/plugin-react": "^4.3.4",
    "vite": "^5.4.11"
  }
}
```

### Step 1.9 — Frontend: Vite config and the **proxy trick** (⏱ 2:21:08)

**What & why:** this is one of the most important ideas in the course ("Sync URLs with Vite proxy").

- In your code you always call a **relative** URL: `fetch("/api/info")`.
- On your laptop, Vite's dev server sees `/api/...` and **forwards it to Express on port 3000**.
- On the real server, **Nginx** sees `/api/...` and forwards it to Express.

So the exact same frontend code works in both places, with no URL changes and no CORS errors.

```
 LAPTOP:   browser ──► Vite :5173 ──(/api)──► Express :3000
 SERVER:   browser ──► Nginx :443 ──(/api)──► Express :3000
```

Create `frontend/vite.config.js`:

```js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

const backend = "http://127.0.0.1:3000";

export default defineConfig({
  plugins: [react()],
  server: {
    port: 5173,
    proxy: { "/api": backend }, // used by `npm run dev`
  },
  preview: {
    proxy: { "/api": backend }, // used by `npm run preview` (and the CI browser test)
  },
});
```

### Step 1.10 — Frontend: the page

Create `frontend/index.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Express on a Droplet</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

Create `frontend/src/main.jsx`:

```jsx
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App.jsx";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

Create `frontend/src/App.jsx`:

```jsx
import { useState } from "react";
import "./App.css";

export default function App() {
  const [result, setResult] = useState(null);
  const [pids, setPids] = useState([]);
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);

  async function callApi() {
    setLoading(true);
    setError("");
    try {
      const res = await fetch("/api/info");
      if (!res.ok) throw new Error(`Server answered with status ${res.status}`);
      setResult(await res.json());
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  }

  async function fireTen() {
    setLoading(true);
    setError("");
    try {
      const calls = Array.from({ length: 10 }, () =>
        fetch("/api/info").then((r) => r.json())
      );
      const answers = await Promise.all(calls);
      setPids(answers.map((a) => a.workerPid));
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  }

  const uniquePids = [...new Set(pids)];

  return (
    <main className="page">
      <h1>Express on a Droplet</h1>
      <p className="subtitle">
        A tiny app for learning deployment. Click a button and see which Express
        worker answers.
      </p>

      <div className="buttons">
        <button onClick={callApi} disabled={loading}>
          Call the API
        </button>
        <button onClick={fireTen} disabled={loading} className="secondary">
          Fire 10 requests
        </button>
      </div>

      {error && <p className="error">⚠ {error}</p>}

      <h2>Last response</h2>
      <pre data-testid="result">
        {result ? JSON.stringify(result, null, 2) : "Nothing yet. Click the button."}
      </pre>

      {pids.length > 0 && (
        <>
          <h2>Who answered the 10 requests?</h2>
          <p>
            {uniquePids.length} different worker(s): <b>{uniquePids.join(", ")}</b>
          </p>
          <p className="hint">
            With 2 workers you should usually see 2 different numbers. With 1
            worker you will always see 1.
          </p>
          <div className="pids">
            {pids.map((pid, i) => (
              <span key={i} className="pid">
                {pid}
              </span>
            ))}
          </div>
        </>
      )}
    </main>
  );
}
```

Create `frontend/src/App.css` (plain CSS, no inline styles, which keeps our strict security policy happy in Part 3):

```css
:root {
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  color: #1b1f24;
  background: #f5f7fa;
}

body {
  margin: 0;
}

.page {
  max-width: 720px;
  margin: 0 auto;
  padding: 2rem 1rem 4rem;
}

h1 {
  margin-bottom: 0.25rem;
}

.subtitle {
  color: #57606a;
  margin-top: 0;
}

.buttons {
  display: flex;
  gap: 0.75rem;
  margin: 1.5rem 0;
}

button {
  background: #0b6bcb;
  color: white;
  border: 0;
  border-radius: 8px;
  padding: 0.7rem 1.1rem;
  font-size: 1rem;
  cursor: pointer;
}

button.secondary {
  background: #1f883d;
}

button:disabled {
  opacity: 0.6;
  cursor: wait;
}

pre {
  background: #0d1117;
  color: #e6edf3;
  padding: 1rem;
  border-radius: 8px;
  overflow-x: auto;
}

.error {
  color: #cf222e;
  font-weight: 600;
}

.hint {
  color: #57606a;
  font-size: 0.9rem;
}

.pids {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}

.pid {
  background: #ddf4ff;
  border: 1px solid #54aeff;
  border-radius: 6px;
  padding: 0.2rem 0.5rem;
  font-family: ui-monospace, Menlo, monospace;
}
```

### Step 1.11 — Run both parts together

Open **two terminals**.

Terminal 1 (backend, with 2 workers so you can see the effect):

```bash
cd backend
npm start
```

Terminal 2 (frontend):

```bash
cd frontend
npm install
npm run dev
```

Open **http://localhost:5173** in your browser. Click **Call the API**, then **Fire 10 requests**.

**Expected result:** you see JSON on the page and (usually) two different process numbers in the "Who answered" box. 🎉 That is the same behavior you will see on the real server.

**Common problems**

| Symptom | Cause | Fix |
|---|---|---|
| Page shows "Server answered with status 500/502/504" | Backend not running | Start Terminal 1 |
| `EADDRINUSE :::3000` | Something already uses port 3000 | Stop the other process, or run with `PORT=3001` and update `vite.config.js` |
| `process.loadEnvFile is not a function` | Node is too old | Install Node 22 LTS |

### Step 1.12 — Git housekeeping

Create `.gitignore` in the project root:

```gitignore
node_modules/
dist/
.env
*.log
.DS_Store
playwright-report/
test-results/
app.tar.gz
```

Make the first commit:

```bash
cd ..            # back to express-droplet-app
git add .
git commit -m "Initial Express + React app"
```

(You will push to GitHub in Part 5. Part 3 uses a simple copy first, like the video.)

---

# PART 2 — Rent a Server and Lock It Down (video Module 1, ⏱ 0:17:21)

**Goal:** a fresh Ubuntu server where only *you* can log in, using a key (not a password), through a firewall, with automatic protection against password-guessing bots.

> ⚠ **Why security first?** A new public server is found by automated bots within minutes. They try thousands of passwords on `root`. We lock the doors *before* putting anything valuable inside.

```
 Part 2 steps
 2.1 Create droplet ─► 2.2 Make SSH key ─► 2.3 First login + updates
        ─► 2.4 Create sudo user ─► 2.5 Disable root/password login
        ─► 2.6 SSH shortcut ─► 2.7 UFW firewall ─► 2.8 Fail2ban
```

### Step 2.1 — Create the Droplet (⏱ 0:20:30)

1. In DigitalOcean click **Create → Droplets**.
2. **Region:** choose the one nearest to your visitors.
3. **Image:** **Ubuntu 24.04 (LTS) x64**. LTS means "long-term support": security updates for years.
4. **Size:** *Basic → Regular (shared CPU)* with **1 GB RAM / 1 vCPU** (about $6/month). It is small on purpose. We will hit a memory limit in Part 3 and fix it the way professionals do.
5. **Authentication:** choose **SSH Key** and add the key from Step 2.2 (do Step 2.2 first, then come back and paste the *public* key here). If you prefer, create the droplet first and use the password emailed to you only for Step 2.3. SSH keys are strongly recommended.
6. **Hostname:** `express-server`. Click **Create Droplet**.
7. Copy the droplet's **IPv4 address**. Below we call it `YOUR_SERVER_IP`.

> 💡 **Tip:** destroying a droplet stops billing. You pay while it exists, even if it is powered off.

### Step 2.2 — Generate an SSH key (ED25519) (⏱ 0:25:33)

**What & why:** an SSH key is a *pair* of files:

- **Private key** (`droplet_ed25519`): stays on your laptop. Never share it. Anyone who has it can log in as you.
- **Public key** (`droplet_ed25519.pub`): like a padlock you install on the server. Safe to share.

ED25519 is a modern, short, strong key type.

On **your laptop**:

```bash
ssh-keygen -t ed25519 -C "your_email@example.com" -f ~/.ssh/droplet_ed25519
```

- When it asks for a **passphrase**, set one. It encrypts the private key file on your disk. (A different key *without* a passphrase will be used by GitHub Actions in Part 5.)
- On Windows PowerShell, `~` works too (`C:\Users\you\.ssh\droplet_ed25519`).

Show the **public** key so you can paste it into DigitalOcean:

```bash
cat ~/.ssh/droplet_ed25519.pub
```

**Expected result:** one line starting with `ssh-ed25519 AAAA...`. Paste that into DigitalOcean (**Settings → Security → Add SSH Key**, or while creating the droplet).

### Step 2.3 — First login and updates (⏱ 0:35:15)

```bash
ssh -i ~/.ssh/droplet_ed25519 root@YOUR_SERVER_IP
```

The first time, SSH asks *"Are you sure you want to continue connecting?"*. Type `yes`. It is remembering the server's fingerprint, so it can warn you if someone ever impersonates it.

Your prompt changes to `root@express-server:~#`. You are now **inside the server**. Update everything:

```bash
apt update && apt upgrade -y
```

- `apt update` refreshes the list of available software.
- `apt upgrade -y` installs the newer versions (`-y` = say yes automatically).

If a purple screen asks which services to restart, accept the defaults with **Enter**. If it says *"A reboot is required"*, run `reboot`, wait a minute, and log in again.

### Step 2.4 — Create a normal "sudo" user (⏱ 0:40:05)

**What & why:** `root` can destroy the whole system with one typo, and every attacker targets that name. Instead, create a normal user named `deploy` who can borrow root powers only when typing `sudo` before a command.

Still logged in as root:

```bash
adduser deploy
```

Choose a **strong password** (you will need it for `sudo` and for the recovery console) and press Enter through the other questions.

```bash
usermod -aG sudo deploy
```

(Adds `deploy` to the `sudo` group.) Now copy your SSH key to the new user, so the same key logs in as `deploy`:

```bash
rsync --archive --chown=deploy:deploy ~/.ssh /home/deploy
```

**Test it before doing anything else.** Open a **new terminal on your laptop** (keep the old one open!):

```bash
ssh -i ~/.ssh/droplet_ed25519 deploy@YOUR_SERVER_IP
sudo whoami
```

**Expected result:** the second command asks for the password, then prints `root`. If it works, you have a safe way back in.

### Step 2.5 — Disable root login and password login

**What & why:** after this, bots cannot even *try* `root`, and passwords are useless because only keys work.

On the server as `deploy`:

```bash
sudo nano /etc/ssh/sshd_config.d/00-hardening.conf
```

Paste:

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
```

Save in nano with `Ctrl + O`, `Enter`, then exit with `Ctrl + X`.

> 🧠 **Why the name starts with `00-`:** the SSH server reads files in `/etc/ssh/sshd_config.d/` in alphabetical order and the **first** value it sees for a setting wins. Cloud images often ship `50-cloud-init.conf` containing `PasswordAuthentication yes`. Our `00-` file must be read first to override it.

Check what SSH will really use, then restart it:

```bash
sudo sshd -T | grep -E "permitrootlogin|passwordauthentication"
sudo systemctl restart ssh
```

**Expected result:**

```text
permitrootlogin no
passwordauthentication no
```

**Test from a third terminal** (keep your working session open until this passes):

```bash
ssh root@YOUR_SERVER_IP        # must say: Permission denied
ssh -i ~/.ssh/droplet_ed25519 deploy@YOUR_SERVER_IP   # must work
```

### Step 2.6 — SSH shortcuts (⏱ 0:49:56)

**What & why:** typing the long command every time is annoying. SSH has a config file for nicknames.

On your **laptop**:

```bash
nano ~/.ssh/config
```

Add:

```text
Host express-server
    HostName YOUR_SERVER_IP
    User deploy
    IdentityFile ~/.ssh/droplet_ed25519
    IdentitiesOnly yes
    ServerAliveInterval 60
```

Now simply:

```bash
ssh express-server
```

(`ServerAliveInterval 60` sends a tiny ping every minute so idle connections are not dropped. Later `scp`, `rsync` and tunnels also understand `express-server`.)

### Step 2.7 — Firewall with UFW (⏱ 0:57:00)

**What & why:** a server has 65,535 numbered "doors" (ports). A firewall closes all but the ones you need:

| Port | Used for |
|---|---|
| 22 | SSH (you logging in) |
| 80 | HTTP (plain web) |
| 443 | HTTPS (secure web) |

> ⚠ **Order matters.** If you enable the firewall without allowing SSH, you lock yourself out.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status verbose
```

When asked *"Command may disrupt existing SSH connections. Proceed?"*, type `y` (we allowed SSH just above).

**Expected result:**

```text
Status: active
Default: deny (incoming), allow (outgoing)
22/tcp (OpenSSH)   ALLOW IN   Anywhere
80/tcp             ALLOW IN   Anywhere
443/tcp            ALLOW IN   Anywhere
```

Notice that **port 3000 is not open**. Express will be reachable only through Nginx.

### Step 2.8 — Fail2ban (⏱ 1:07:59)

**What & why:** even with keys only, bots hammer port 22 and fill logs. Fail2ban reads the login log and **temporarily bans IPs that fail too often**.

```bash
sudo apt install fail2ban -y
sudo nano /etc/fail2ban/jail.local
```

Paste:

```ini
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5

[sshd]
enabled = true
backend = systemd
```

This means: *"5 failures within 10 minutes → ban that IP for 1 hour."* (`backend = systemd` because Ubuntu 24.04 keeps login logs in the system journal.)

```bash
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

**Expected result:** a jail named `sshd` with `Currently banned: 0` (it will grow over days on a public server, which shows it is working).

To un-ban yourself if you ever fat-finger the key too many times: `sudo fail2ban-client set sshd unbanip YOUR_HOME_IP`.

### Step 2.9 — Your emergency exit: the Recovery Console (⏱ 1:14:24)

If you lock yourself out (wrong firewall rule, broken SSH config), DigitalOcean has a **web console**: open your droplet → **Access → Launch Recovery Console**. It does not use SSH or the firewall. You log in with the `deploy` user **password** from Step 2.4 and fix the mistake with `sudo`. That is why we gave `deploy` a strong password and wrote it down.

### ✅ Part 2 checkpoint

- [ ] `ssh express-server` works
- [ ] `ssh root@YOUR_SERVER_IP` is refused
- [ ] `sudo ufw status` shows 22/80/443 only
- [ ] `sudo fail2ban-client status sshd` works

---

# PART 3 — Run the App on the Server (video Module 2, ⏱ 1:19:28)

**Goal:** `http://YOUR_SERVER_IP` shows your React page and the API works, and everything restarts by itself after a crash or reboot.

```
 3.1 Folder layout ─► 3.2 Copy code (scp) ─► 3.3 Install Node (NVM)
   ─► 3.4 Add swap (fix "Killed") ─► 3.5 Build frontend ─► 3.6 Test via SSH tunnel
   ─► 3.7 Supervisor ─► 3.8 Watch with btop ─► 3.9 Nginx ─► 3.10 Fix 502/permissions
   ─► 3.11 Security headers + CSP
```

> 📝 **About Module 3 of the video (Meilisearch, ⏱ 3:23:20).** The video self-hosts a search database there, with its own user, systemd service, backups and dashboard. Our app has **no database**, so we skip it. If you add a database later, the same *ideas* apply: run it as its own low-privilege user, bind it to `127.0.0.1`, protect it with secret keys, and back it up on a schedule.

### Step 3.1 — Plan the folders on the server

**What & why:** we use a layout that makes safe deploys easy later (Part 5). Even for the first manual deploy, we use it so you never have to change Nginx or Supervisor afterward.

```
/var/www/express-app/
├── releases/
│   ├── manual-1/            ← first release (copied by hand now)
│   │   ├── backend/
│   │   └── frontend/dist/
│   └── 20261202…-a1b2c3d/   ← later releases (made by GitHub Actions)
└── current  ──────────────► releases/manual-1   (a "symlink": a shortcut)
```

Nginx and Supervisor always use the path `.../current/...`. To release a new version, we just repoint the shortcut — **instantly and atomically**.

On the server (`ssh express-server`):

```bash
sudo mkdir -p /var/www/express-app/releases
sudo chown -R deploy:deploy /var/www/express-app
sudo chmod 755 /var/www /var/www/express-app
```

(`chmod 755` lets the Nginx user, `www-data`, walk through these folders. We will see what happens if you forget this in Step 3.10.)

### Step 3.2 — Copy your code with `scp` (⏱ 1:21:40)

**What & why:** `scp` copies files over SSH. We bundle the project into one archive, **leaving out** `node_modules` (huge, and rebuilt on the server) and `dist`.

On your **laptop**, in the `express-droplet-app` folder:

```bash
tar --exclude=node_modules --exclude=dist --exclude=.git -czf app.tar.gz backend frontend deploy
scp app.tar.gz express-server:/tmp/
```

On the **server**:

```bash
mkdir -p /var/www/express-app/releases/manual-1
tar -xzf /tmp/app.tar.gz -C /var/www/express-app/releases/manual-1
ls /var/www/express-app/releases/manual-1
```

**Expected result:** `backend  deploy  frontend`.

### Step 3.3 — Install Node.js with NVM (⏱ 1:34:14)

**What & why:** NVM (Node Version Manager) installs Node into your home folder so you can switch versions without `sudo`.

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
```

Close the SSH session and log in again (or run `source ~/.bashrc`), then:

```bash
nvm install --lts
node -v
npm -v
```

**Expected result:** two version numbers.

Supervisor and non-interactive SSH sessions (used by GitHub Actions later) do **not** load NVM, so give them stable shortcuts to Node:

```bash
sudo ln -sf "$(command -v node)" /usr/local/bin/node
sudo ln -sf "$(command -v npm)"  /usr/local/bin/npm
sudo ln -sf "$(command -v npx)"  /usr/local/bin/npx
```

> 🔁 If you ever upgrade Node with NVM, run those three commands again.

Install the **backend** dependencies for the manual release, and give it a version label:

```bash
cd /var/www/express-app/releases/manual-1/backend
npm ci --omit=dev
printf 'APP_VERSION=manual-1\n' > .env
```

(`--omit=dev` skips tools only needed for development. `.env` is read by `worker.js`.)

### Step 3.4 — Fix "out of memory" with swap (⏱ 1:38:16)

Now try to build the frontend:

```bash
cd /var/www/express-app/releases/manual-1/frontend
npm ci
npm run build
```

On a 1 GB droplet this may stop with the single word **`Killed`**. That is Linux's **OOM killer** ("out of memory") terminating the build because RAM ran out.

**What & why swap helps:** swap is a file on the disk that Linux can use as slow emergency memory. It will not make a busy app fast, but it turns a hard crash into a temporary slowdown. We create a 2 GB swap file:

```bash
free -h                                   # note Swap: 0B
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile                  # only root may read it
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
free -h                                   # now Swap: 2.0Gi
```

(The `/etc/fstab` line makes swap come back after a reboot.) Tell Linux to prefer real RAM and use swap only when needed:

```bash
echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swappiness.conf
sudo sysctl --system
```

### Step 3.5 — Build the frontend

```bash
cd /var/www/express-app/releases/manual-1/frontend
npm run build
ls dist
```

**Expected result:** `assets  index.html`. These static files are your whole frontend. Now activate this release:

```bash
ln -sfn /var/www/express-app/releases/manual-1 /var/www/express-app/current
ls -l /var/www/express-app/current
```

You should see `current -> /var/www/express-app/releases/manual-1`.

### Step 3.6 — Test the backend privately with an SSH tunnel (⏱ 1:46:53)

**What & why:** Express listens only on `127.0.0.1`, and the firewall blocks port 3000, so you cannot open it from outside. An **SSH tunnel** makes a private pipe from your laptop into the server. It is perfect for testing safely.

```
 your laptop :8080 ═══ encrypted SSH pipe ═══► server 127.0.0.1:3000
```

Terminal A (server): start the production launcher by hand:

```bash
cd /var/www/express-app/current/backend
npm start
```

Terminal B (laptop):

```bash
ssh -L 8080:127.0.0.1:3000 express-server
```

Terminal C (laptop) or your browser:

```bash
curl http://localhost:8080/api/info
```

**Expected result:** JSON with `"version":"manual-1"`. Stop the server in Terminal A with `Ctrl + C`, and close the tunnel in Terminal B with `exit`.

### Step 3.7 — Keep it alive with Supervisor (⏱ 2:00:46)

**What & why:** right now the app dies when you close the terminal, or if it crashes, or if the server reboots. Supervisor fixes all three.

```bash
sudo apt install supervisor -y
sudo mkdir -p /var/log/express-app
sudo nano /etc/supervisor/conf.d/express-app.conf
```

Paste:

```ini
[program:express-app]
command=/usr/local/bin/node /var/www/express-app/current/backend/primary.js
directory=/var/www/express-app
user=deploy
autostart=true
autorestart=true
startsecs=3
stopsignal=TERM
stopwaitsecs=15
stopasgroup=true
killasgroup=true
environment=NODE_ENV="production",HOST="127.0.0.1",PORT="3000",WORKERS="2",WORKER_ENTRY="/var/www/express-app/current/backend/worker.js"
stdout_logfile=/var/log/express-app/out.log
stderr_logfile=/var/log/express-app/err.log
```

Every line explained:

| Line | Meaning |
|---|---|
| `command` | What to run (our multi-worker launcher) |
| `directory` | Folder it runs from. It is a stable folder that never gets deleted |
| `user=deploy` | Run as a normal user, **not** root |
| `autostart` / `autorestart` | Start at boot; restart if it exits |
| `stopsignal=TERM`, `stopwaitsecs` | Stop politely, wait up to 15 s before force-killing |
| `stopasgroup` / `killasgroup` | When stopping, stop the workers too |
| `environment` | Settings for the app. **`WORKERS="2"`** controls how many copies run. **`WORKER_ENTRY`** points at the `current` symlink so new workers always run the newest release |
| `*_logfile` | Where output and errors are written |

Load it:

```bash
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl status
```

**Expected result:**

```text
express-app      RUNNING   pid 12345, uptime 0:00:05
```

Check everything:

```bash
curl http://127.0.0.1:3000/api/info
sudo tail -n 20 /var/log/express-app/out.log
pgrep -af "node"
```

`pgrep` shows **three** Node processes: 1 primary + 2 workers.

Useful Supervisor commands:

```bash
sudo supervisorctl restart express-app    # full restart (brief downtime)
sudo supervisorctl stop express-app
sudo supervisorctl start express-app
```

**Self-healing demo (do this, it is fun):** pick a worker pid from `/api/info` and kill it brutally:

```bash
curl -s http://127.0.0.1:3000/api/info
kill -9 PUT_A_WORKER_PID_HERE
sleep 1
sudo tail -n 5 /var/log/express-app/out.log
```

You will see `worker ... died` followed by a replacement worker starting. Visitors never noticed.

### Step 3.8 — Watch memory and zombies with btop (⏱ 2:06:01)

```bash
sudo apt install btop -y
btop
```

Use arrow keys to navigate, `q` to quit. In the process list you will see your three `node` processes.

What to learn here:

- **Memory (MEM):** each worker uses roughly 40–80 MB. Multiply by the number of workers to see your budget.
- **Swap:** if it fills up often, the server needs more RAM.
- **Zombie processes** are finished child processes whose parent never "collected" them. A few are harmless; a growing number means a buggy program. Check with `ps aux | awk '$8 ~ /Z/'`. Our `primary.js` reaps its workers properly, so you should see none.

### Step 3.9 — Nginx reverse proxy (⏱ 2:31:58)

**What & why:** Nginx will:

1. Listen on ports 80/443 (the only ones open to the world).
2. Serve the React files directly (very fast, no Node needed).
3. Forward `/api/...` to Express.
4. Later add HTTPS and security headers.

```bash
sudo apt install nginx -y
sudo systemctl status nginx --no-pager
```

Open `http://YOUR_SERVER_IP` in a browser: you should see **"Welcome to nginx!"**. Now replace the default site with ours:

```bash
sudo rm /etc/nginx/sites-enabled/default
sudo nano /etc/nginx/sites-available/express-app
```

Paste (this is the version **before** HTTPS; Part 4 upgrades it):

```nginx
upstream express_backend {
    server 127.0.0.1:3000;
    keepalive 32;
}

server {
    listen 80;
    listen [::]:80;
    server_name _;

    server_tokens off;

    root /var/www/express-app/current/frontend/dist;

    gzip on;
    gzip_types text/css application/javascript application/json image/svg+xml;

    # API calls -> Express
    location /api/ {
        proxy_pass http://express_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Built JS/CSS files have a hash in their name, so they can be cached "forever"
    location /assets/ {
        try_files $uri =404;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # The home page itself must never be cached for long (so new deploys appear)
    location = / {
        try_files /index.html =404;
        add_header Cache-Control "no-cache";
    }

    # Everything else: only real files exist. Unknown URLs get a real 404.
    location / {
        try_files $uri =404;
    }
}
```

Activate it:

```bash
sudo ln -s /etc/nginx/sites-available/express-app /etc/nginx/sites-enabled/express-app
sudo nginx -t
sudo systemctl reload nginx
```

`nginx -t` **tests the config first** and must say `syntax is ok` and `test is successful`. **Always run it before reloading.** Open `http://YOUR_SERVER_IP`, click the buttons. 🎉 **Your app is live** (still on plain HTTP).

How the file maps to the picture:

```
 request path        what Nginx does
 ─────────────────   ───────────────────────────────────────────
 /api/info      ───► proxy to Express (127.0.0.1:3000)
 /assets/x.js   ───► send file from dist/assets, cache 1 year
 /              ───► send dist/index.html, never cache long
 /anything-else ───► 404 (so search engines do not index junk)
```

### Step 3.10 — When it breaks: 502 and permission errors (⏱ 2:50:28)

| What you see | What it means | How to investigate and fix |
|---|---|---|
| **502 Bad Gateway** on `/api/...` | Nginx is fine, but Express did not answer | `sudo supervisorctl status`, then `curl http://127.0.0.1:3000/api/health`, then `sudo tail /var/log/express-app/err.log`, then `sudo tail /var/log/nginx/error.log` |
| **403 Forbidden** on `/` | Nginx user `www-data` cannot read the files | `namei -l /var/www/express-app/current/frontend/dist/index.html` shows each folder's permissions. Every folder needs `r-x` for "others". Fix: `sudo chmod 755 /var/www /var/www/express-app` |
| **404 on `/`** | `dist` missing or `current` points to the wrong place | `ls -l /var/www/express-app/current/frontend/dist` |
| **Default Nginx page** | Default site still enabled | `sudo rm /etc/nginx/sites-enabled/default`, then reload |

Make 502 happen on purpose to learn it: `sudo supervisorctl stop express-app`, reload the page, click the button (error!), then `sudo supervisorctl start express-app`.

### Step 3.11 — Security headers and a strict CSP (⏱ 3:01:55)

**What & why:** headers are instructions Nginx attaches to every response that tell the browser to protect your visitors. The most powerful is the **Content-Security-Policy (CSP)**: a whitelist of where scripts, styles and data may come from. If an attacker ever injects `<script src="evil.com">`, the browser refuses.

Create a reusable snippet:

```bash
sudo nano /etc/nginx/snippets/security-headers.conf
```

```nginx
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "DENY" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
add_header Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; connect-src 'self'; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'" always;
```

In plain words, the CSP says: *load everything only from my own domain; no plugins; nobody may embed my site in a frame.*

Now edit `/etc/nginx/sites-available/express-app` and add this line just under `server_tokens off;`:

```nginx
    include snippets/security-headers.conf;
```

and add the **same include line** inside the `location /assets/ { ... }` and `location = / { ... }` blocks.

> 🧠 **The famous Nginx gotcha:** if a `location` block contains **any** `add_header`, it **stops inheriting** the `add_header` lines from the parent `server` block. Those two locations have their own `Cache-Control` header, so they need the include again.

```bash
sudo nginx -t && sudo systemctl reload nginx
curl -sI http://YOUR_SERVER_IP/ | grep -iE "content-security|x-frame|nosniff"
```

Open the site again and the browser console (F12) should show **no CSP errors**. If it does, a script or style is coming from somewhere the policy forbids. That is exactly the policy doing its job.

> ⚠ We will add **HSTS** (a header that forces HTTPS) only *after* HTTPS works in Part 4. Adding it earlier can lock you out of your own site.

### ✅ Part 3 checkpoint

- [ ] `http://YOUR_SERVER_IP` shows the page; buttons work
- [ ] `sudo supervisorctl status` says `RUNNING`
- [ ] After `sudo reboot`, the site comes back by itself
- [ ] Response headers contain CSP

---

# PART 4 — Domain, HTTPS, and Cloudflare (video Module 4, ⏱ 4:16:52)

**Goal:** `https://yourdomain.com` with a padlock, served through Cloudflare's worldwide network, with the real visitor IPs still visible in your logs.

```
 4.1 Buy domain ─► 4.2 DNS records ─► 4.3 Nginx server_name ─► 4.4 Certbot (HTTPS)
    ─► 4.5 Auto-renewal ─► 4.6 Cloudflare ─► 4.7 Real visitor IPs
    ─► 4.8 No "soft 404" ─► 4.9 Scan yourself with Nmap
```

```
 Why DNS matters:   yourdomain.com ──DNS lookup──► 203.0.113.10 (your droplet)
 DNS is the internet's phone book. Cloudflare will soon run your phone book.
```

### Step 4.1 — Register a domain (⏱ 4:19:00)

Buy a domain at a registrar such as [Porkbun](https://porkbun.com/). Below we use `yourdomain.com`; replace it with yours. Turn on **WHOIS privacy** if offered (usually free) so your home address is not public.

### Step 4.2 — DNS A and CNAME records (⏱ 4:23:43)

**What & why:** you tell the phone book where your server lives.

| Type | Host | Value | Meaning |
|---|---|---|---|
| **A** | *(blank / `@`)* | `YOUR_SERVER_IP` | `yourdomain.com` → your droplet (A = "address" record, IPv4) |
| **CNAME** | `www` | `yourdomain.com` | `www.yourdomain.com` is just another name for the same place |

In the registrar's DNS page, **delete the default "parking" records** (for example an `ALIAS`/`CNAME` pointing to the registrar's own site), then add the two records above.

Wait a few minutes and check from your laptop:

```bash
dig +short yourdomain.com
dig +short www.yourdomain.com
```

**Expected result:** your server's IP address (and for `www`, the domain plus the IP). If `dig` is missing, use `nslookup yourdomain.com`. It can take up to an hour (rarely more) to spread worldwide.

### Step 4.3 — Tell Nginx the domain name

On the server:

```bash
sudo nano /etc/nginx/sites-available/express-app
```

Change `server_name _;` to:

```nginx
    server_name yourdomain.com www.yourdomain.com;
```

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Open `http://yourdomain.com`. It should show your app (still without a padlock).

### Step 4.4 — Free HTTPS with Let's Encrypt and Certbot (⏱ 4:29:07)

**What & why:** HTTPS encrypts traffic so nobody between visitor and server can read or change it. **Let's Encrypt** gives free certificates; **Certbot** is the tool that requests them and edits Nginx for you.

```bash
sudo apt install snapd -y
sudo snap install --classic certbot
sudo ln -sf /snap/bin/certbot /usr/bin/certbot
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

Answer the prompts: your email (for expiry warnings), agree to terms, and choose to **redirect HTTP to HTTPS** if asked.

How it proves you own the domain: Let's Encrypt asks your server to publish a secret file at `http://yourdomain.com/.well-known/acme-challenge/...`. Certbot does that through Nginx automatically. (That is also why port 80 must stay open.)

**Expected result:** *"Congratulations! You have successfully enabled HTTPS"*. Visit `https://yourdomain.com`: padlock. 🔒

### Step 4.5 — Automatic renewal every 90 days (⏱ 4:36:50)

Let's Encrypt certificates last **90 days** on purpose, so renewal must be automatic. The snap version of Certbot installs a timer. Prove it works:

```bash
systemctl list-timers | grep -i certbot
sudo certbot renew --dry-run
```

**Expected result:** a timer is listed, and the dry run ends with `Congratulations, all simulated renewals succeeded`. A dry run changes nothing; it just rehearses.

### Step 4.6 — Put Cloudflare in front (⏱ 4:42:09)

**What & why:** Cloudflare sits between visitors and your server. You get:

- A **CDN**: copies of your static files in hundreds of cities
- **Protection**: it absorbs a lot of junk and attack traffic and hides your server's real IP from casual scanners
- Free analytics and rules

**Steps:**

1. Create a free account at cloudflare.com and click **Add a domain**. Enter `yourdomain.com`. Choose the **Free** plan.
2. Cloudflare scans your DNS and shows the two records. Make sure both are present, with the **orange cloud ☁ (Proxied)** turned **on**.
3. Cloudflare gives you **two nameservers** (like `xxx.ns.cloudflare.com`). At your registrar, replace the existing nameservers with these two. This hands the "phone book" to Cloudflare.
4. Wait until Cloudflare says the domain is **Active** (minutes to hours).
5. In Cloudflare, go to **SSL/TLS → Overview** and choose **Full (strict)**.
   - *Flexible* = Cloudflare talks to your server unencrypted (bad).
   - *Full* = encrypted but does not verify your certificate.
   - **Full (strict)** = encrypted *and* verifies your Let's Encrypt certificate. ✅
6. **SSL/TLS → Edge Certificates**: turn on **Always Use HTTPS**.

```
 Visitor ══HTTPS══► Cloudflare ══HTTPS (verified)══► Your Nginx ──► Express
```

**Verify caching works.** Static files with a hash in their names are cached by Cloudflare automatically. Find a real file name:

```bash
curl -s https://yourdomain.com/ | grep -o '/assets/[^"]*\.js' | head -1
```

Then request it twice (replace the file name):

```bash
curl -sI https://yourdomain.com/assets/index-XXXX.js | grep -i cf-cache-status
curl -sI https://yourdomain.com/assets/index-XXXX.js | grep -i cf-cache-status
```

**Expected result:** first `MISS`, then `HIT`. A `HIT` means Cloudflare answered without touching your server at all — **that is scaling**: those requests cost your droplet nothing. `/api/...` is not cached (it is dynamic), and neither is the HTML page by default.

### Step 4.7 — Restore real visitor IPs in Nginx (⏱ 4:59:47)

**The problem:** now every request reaches Nginx *from a Cloudflare address*, so your logs, `req.ip`, and Fail2ban would all see Cloudflare instead of the visitor. Cloudflare passes the real IP in a header called `CF-Connecting-IP`.

**The fix:** tell Nginx *"only when a request comes from a Cloudflare address, trust that header."* Cloudflare's address list changes sometimes, so we generate the file from their official list instead of copying numbers by hand.

```bash
sudo nano /usr/local/bin/update-cloudflare-ips.sh
```

```bash
#!/usr/bin/env bash
set -euo pipefail

OUT=/etc/nginx/conf.d/cloudflare-real-ip.conf
TMP="$(mktemp)"

{
  echo "# Generated by update-cloudflare-ips.sh on $(date -u +%FT%TZ)"
  for ip in $(curl -fsS https://www.cloudflare.com/ips-v4); do echo "set_real_ip_from $ip;"; done
  for ip in $(curl -fsS https://www.cloudflare.com/ips-v6); do echo "set_real_ip_from $ip;"; done
  echo "real_ip_header CF-Connecting-IP;"
} > "$TMP"

install -m 644 "$TMP" "$OUT"
rm -f "$TMP"
nginx -t && systemctl reload nginx
echo "Cloudflare IP list updated."
```

```bash
sudo chmod +x /usr/local/bin/update-cloudflare-ips.sh
sudo /usr/local/bin/update-cloudflare-ips.sh
```

Test: open `https://yourdomain.com`, click **Call the API**; the `yourIp` field must show **your own public IP** (compare with a "what is my IP" site), not a Cloudflare address.

Refresh the list monthly (the cron job in Part 6 will do it).

### Step 4.8 — Remove the "soft 404" trap (⏱ 5:14:37)

**The trap:** many tutorials configure Nginx with `try_files $uri /index.html;` for single-page apps. Then *every* nonsense URL (`/wp-admin`, `/asdf`) returns **200 OK** with your home page. Scanners and search engines think thousands of pages exist. That is a **soft 404**.

**Our config avoids it:** `location / { try_files $uri =404; }` returns a genuine 404 for anything that is not a real file. Prove it:

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://yourdomain.com/this-page-does-not-exist
curl -s -o /dev/null -w "%{http_code}\n" https://yourdomain.com/
```

**Expected result:** `404` then `200`.

> If you later add real client-side pages (for example React Router paths like `/about`), list each one explicitly: `location = /about { try_files /index.html =404; }`. Do not turn the whole site into a catch-all.

### Step 4.9 — Final Nginx file with HTTPS, HSTS and redirects

Certbot edited your file. Open it and make it look like this (your certificate lines created by Certbot stay as they are; the important parts are the redirect, the `443` block, and the new `Strict-Transport-Security` header):

First add HSTS (only now that HTTPS works) to the snippet:

```bash
echo 'add_header Strict-Transport-Security "max-age=31536000" always;' | sudo tee -a /etc/nginx/snippets/security-headers.conf
```

Then `/etc/nginx/sites-available/express-app`:

```nginx
upstream express_backend {
    server 127.0.0.1:3000;
    keepalive 32;
}

# 1) Plain HTTP: only redirect to HTTPS (Certbot's renewal still works)
server {
    listen 80;
    listen [::]:80;
    server_name yourdomain.com www.yourdomain.com;
    return 301 https://yourdomain.com$request_uri;
}

# 2) www -> bare domain over HTTPS
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name www.yourdomain.com;

    ssl_certificate     /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    return 301 https://yourdomain.com$request_uri;
}

# 3) The real site
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name yourdomain.com;

    ssl_certificate     /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    server_tokens off;
    include snippets/security-headers.conf;

    root /var/www/express-app/current/frontend/dist;

    gzip on;
    gzip_types text/css application/javascript application/json image/svg+xml;

    location /api/ {
        proxy_pass http://express_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /assets/ {
        try_files $uri =404;
        expires 1y;
        add_header Cache-Control "public, immutable";
        include snippets/security-headers.conf;
    }

    location = / {
        try_files /index.html =404;
        add_header Cache-Control "no-cache";
        include snippets/security-headers.conf;
    }

    location / {
        try_files $uri =404;
    }
}
```

> 📝 The `http2 on;` line works on Nginx 1.25.1+, which is what Ubuntu 24.04 ships. If `nginx -t` complains about it, remove that line and write `listen 443 ssl http2;` instead.

```bash
sudo nginx -t && sudo systemctl reload nginx
curl -sI https://yourdomain.com | grep -iE "strict-transport|content-security"
```

Audit your site for free with [Security Headers](https://securityheaders.com/) and [Mozilla HTTP Observatory](https://observatory.mozilla.org/). Aim for an A grade.

### Step 4.10 — Scan your own server with Nmap (⏱ 5:23:48)

**What & why:** view your server the way an attacker does and confirm only the doors you intended are open. Only scan servers **you own**.

On your **laptop**:

```bash
sudo apt install nmap      # macOS: brew install nmap
nmap -Pn -p- YOUR_SERVER_IP
```

(`-Pn` = do not ping first, `-p-` = check all 65,535 ports. It can take a few minutes.)

**Expected result:**

```text
PORT    STATE SERVICE
22/tcp  open  ssh
80/tcp  open  http
443/tcp open  https
```

If you also see `3000` open, your firewall or Express `HOST` setting is wrong; fix it now.

### ✅ Part 4 checkpoint

- [ ] `https://yourdomain.com` loads with a padlock; `http://` redirects
- [ ] `sudo certbot renew --dry-run` passes
- [ ] `cf-cache-status: HIT` on an asset
- [ ] `yourIp` shows your real IP
- [ ] A made-up URL returns **404**
- [ ] Nmap shows only 22, 80, 443

---

# PART 5 — Automate Everything with GitHub Actions (video Module 5, ⏱ 5:29:37)

**Goal:** you push code → robots check it → you click **Approve** → the new version goes live with **no downtime** and **automatic rollback** if something is wrong.

```mermaid
flowchart LR
    A[Feature branch] --> B[Pull request]
    B --> C{CI checks}
    C -->|fail| X[Merge blocked]
    C -->|pass| D[Merge to main]
    D --> E[CI runs again]
    E --> F[Manual approval]
    F --> G[Upload release via rsync]
    G --> H[Smoke test on spare port]
    H --> I[Switch current symlink]
    I --> J[Rolling restart]
    J --> K{Health + version OK?}
    K -->|yes| L[Live ✅ clean up old releases]
    K -->|no| M[Rollback ⏪]
```

### Step 5.1 — Push the project to GitHub

1. On GitHub create an **empty private repository** named `express-droplet-app` (no README).
2. On your laptop:

```bash
cd express-droplet-app
git branch -M main
git remote add origin git@github.com:YOUR_USER/express-droplet-app.git
git push -u origin main
```

(If you use HTTPS instead of SSH for GitHub, use the HTTPS URL GitHub shows you.)

### Step 5.2 — Branch protection with Rulesets (⏱ 5:34:11)

**What & why:** nobody (including you on a tired Friday) should push straight to `main`. Every change goes through a pull request that must pass the tests.

GitHub → your repo → **Settings → Rules → Rulesets → New ruleset → New branch ruleset**:

- **Name:** `protect-main`; **Enforcement:** Active
- **Target branches:** *Include default branch*
- Tick **Restrict deletions** and **Block force pushes**
- Tick **Require a pull request before merging**
- Tick **Require status checks to pass**. The checks appear in the list after the CI workflow has run once (Step 5.6). Come back and add them then.

> Rulesets and some protections on **private repos** may need a paid GitHub plan; on public repos they are free. If a setting is unavailable on your plan, the rest of this guide still works.

### Step 5.3 — Pre-commit: catch mistakes before they leave your laptop (⏱ 5:39:14)

**What & why:** `pre-commit` runs quick checks every time you type `git commit`. Cheap problems (a leaked private key, trailing spaces, broken JSON) never even reach GitHub.

Install (the video uses `pipx`, a tool that installs Python programs in isolation):

```bash
pip install --user pipx          # or: brew install pipx / apt install pipx
pipx ensurepath
pipx install pre-commit
```

Create `.pre-commit-config.yaml` in the project root:

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-json
      - id: check-merge-conflict
      - id: detect-private-key
      - id: check-added-large-files
```

Turn it on and test it on all files once:

```bash
pre-commit install
pre-commit run --all-files
```

**Expected result:** a list of checks marked `Passed` (some may say `Failed` the first time because they *fixed* files; run again and commit the fixes).

### Step 5.4 — A dedicated deploy key for GitHub Actions (⏱ 8:11:05)

**What & why:** GitHub's robot needs its own key to log in to your server. Never reuse your personal key: if the robot's key leaks, you can delete just that one.

On your **laptop**:

```bash
ssh-keygen -t ed25519 -C "github-actions-deploy" -f ~/.ssh/github_deploy -N ""
ssh-copy-id -i ~/.ssh/github_deploy.pub express-server
ssh-keyscan -t ed25519 YOUR_SERVER_IP
```

- `-N ""` = no passphrase (a robot cannot type one).
- `ssh-copy-id` appends the public key to the server's `authorized_keys`. (If it is not available, paste the contents of `github_deploy.pub` as a new line in `/home/deploy/.ssh/authorized_keys` on the server.)
- `ssh-keyscan` prints the server's fingerprint line. We store it so the robot can verify it is talking to the real server (not an impostor).

In GitHub → **Settings → Secrets and variables → Actions → New repository secret**, create four secrets:

| Secret name | Value |
|---|---|
| `SSH_PRIVATE_KEY` | The full contents of `~/.ssh/github_deploy` (including the BEGIN/END lines) |
| `SSH_HOST` | `YOUR_SERVER_IP` (use the **IP**, not the domain: Cloudflare's proxy does not carry SSH) |
| `SSH_USER` | `deploy` |
| `SSH_KNOWN_HOSTS` | The line printed by `ssh-keyscan` |

### Step 5.5 — Require a human to approve deployments (⏱ 8:11:05)

GitHub → **Settings → Environments → New environment** → name it `production` → tick **Required reviewers** and add yourself → Save.

Now any job that says `environment: production` pauses until a reviewer clicks **Approve**. Tests run automatically, but *going live* needs a human.

### Step 5.6 — The CI workflow (⏱ 5:57:31)

**What & why:** CI = Continuous Integration: automatic checks. We make it **modular**: it is a reusable workflow, used both on pull requests and inside the deploy workflow, so the rules are written only once.

The jobs:

| Job | What it checks | Video topic |
|---|---|---|
| `backend-tests` | Runs `npm test` | Live integration tests (⏱ 7:13:40) |
| `dependency-audit` | `npm audit`: known vulnerabilities in libraries you use | Software Composition Analysis (⏱ 6:30:07) |
| `build-frontend` | Builds the React app; saves `dist` as an artifact | Frontend build and artifact (⏱ 8:00:43) |
| `e2e` | Opens the built site in a real browser (Playwright) and clicks the button | End-to-end tests (⏱ 7:26:55) |

Create `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  pull_request:
  workflow_call:

permissions:
  contents: read

jobs:
  backend-tests:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: backend
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: backend/package-lock.json
      - run: npm ci
      - run: npm test

  dependency-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - name: Audit backend dependencies
        working-directory: backend
        run: npm audit --omit=dev --audit-level=high
      - name: Audit frontend dependencies
        working-directory: frontend
        run: npm audit --omit=dev --audit-level=high

  build-frontend:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: frontend
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: frontend/package-lock.json
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: frontend-dist
          path: frontend/dist
          retention-days: 7

  e2e:
    needs: build-frontend
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - name: Install backend dependencies
        working-directory: backend
        run: npm ci
      - name: Install frontend dependencies
        working-directory: frontend
        run: npm ci
      - uses: actions/download-artifact@v4
        with:
          name: frontend-dist
          path: frontend/dist
      - name: Install the Playwright browser
        working-directory: frontend
        run: npx playwright install --with-deps chromium
      - name: Run browser tests
        working-directory: frontend
        run: npx playwright test
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: frontend/playwright-report
```

> ℹ In a YAML file, indentation is meaning. Use **spaces only**, never tabs.

**The browser test.** Playwright starts the backend and the built frontend, opens a real Chromium browser, clicks the button, and checks the text.

Create `frontend/playwright.config.js`:

```js
import { defineConfig, devices } from "@playwright/test";

export default defineConfig({
  testDir: "./e2e",
  timeout: 30_000,
  reporter: [["list"], ["html", { open: "never" }]],
  use: {
    baseURL: "http://127.0.0.1:4173",
  },
  projects: [{ name: "chromium", use: { ...devices["Desktop Chrome"] } }],
  webServer: [
    {
      command: "node ../backend/worker.js",
      url: "http://127.0.0.1:3000/api/health",
      reuseExistingServer: !process.env.CI,
    },
    {
      command: "npm run preview",
      url: "http://127.0.0.1:4173",
      reuseExistingServer: !process.env.CI,
    },
  ],
});
```

Create `frontend/e2e/app.spec.js`:

```js
import { test, expect } from "@playwright/test";

test("clicking the button shows the API response", async ({ page }) => {
  await page.goto("/");
  await page.getByRole("button", { name: "Call the API" }).click();
  await expect(page.getByTestId("result")).toContainText("Hello from Express");
});

test("firing 10 requests reports which workers answered", async ({ page }) => {
  await page.goto("/");
  await page.getByRole("button", { name: "Fire 10 requests" }).click();
  await expect(page.getByText("Who answered the 10 requests?")).toBeVisible();
});
```

(To try it locally first: `cd frontend && npm run build && npx playwright install chromium && npx playwright test`.)

### Step 5.7 — Code scanning (SAST) and website scanning (DAST) (⏱ 7:03:15 and ⏱ 7:41:48)

Two kinds of security scanners, two different questions:

| Type | Meaning | Looks at | Tool here |
|---|---|---|---|
| **SAST** (static) | "Is there a dangerous pattern in the *source code*?" | Your files, without running them | **CodeQL** (the course uses Bandit for Python; CodeQL covers JavaScript) |
| **DAST** (dynamic) | "Can I break the *running website*?" | The live site from outside, like an attacker | **OWASP ZAP** |

Create `.github/workflows/codeql.yml`:

```yaml
name: CodeQL

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: "0 4 * * 1"

permissions:
  contents: read
  security-events: write

jobs:
  analyze:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: github/codeql-action/init@v3
        with:
          languages: javascript-typescript
      - uses: github/codeql-action/analyze@v3
```

> CodeQL is free on **public** repositories. On private repositories it needs GitHub's paid code-security feature. If it is unavailable for you, delete this file; `npm audit` and ZAP still protect you.

Create `.github/workflows/dast.yml`. It scans your **live** site weekly (and on demand). **Only ever scan websites you own.**

```yaml
name: DAST (OWASP ZAP baseline)

on:
  schedule:
    - cron: "0 3 * * 1"
  workflow_dispatch:

permissions:
  contents: read
  issues: write

jobs:
  zap-baseline:
    runs-on: ubuntu-latest
    steps:
      - name: ZAP baseline scan
        uses: zaproxy/action-baseline@v0.14.0
        with:
          target: "https://yourdomain.com"
          allow_issue_writing: false
```

Create `.github/dependabot.yml` so GitHub opens pull requests when a library has a security update:

```yaml
version: 2
updates:
  - package-ecosystem: npm
    directory: /backend
    schedule:
      interval: weekly
  - package-ecosystem: npm
    directory: /frontend
    schedule:
      interval: weekly
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
```

Commit these on a **branch**, open a pull request, and watch the checks run:

```bash
git checkout -b add-ci
git add .
git commit -m "Add CI, security scans and Playwright test"
git push -u origin add-ci
```

On GitHub click **Compare & pull request**, wait for green ticks, merge. Then go back to Step 5.2 and add the job names (`backend-tests`, `dependency-audit`, `build-frontend`, `e2e`) as **required status checks**.

### Step 5.8 — Zero-downtime deploys: the idea (⏱ 8:41:35 – 8:58:56)

Three tricks make deploys safe.

**Trick 1: Release folders + atomic symlink switch** (the same idea as the video's "atomic venv swap").

```
 BEFORE                                  AFTER (one instant step)
 current ─► releases/20261201-aaa111     current ─► releases/20261202-bbb222
            releases/20261202-bbb222 ←(uploaded & prepared, invisible to visitors until the switch)
```

The upload and `npm ci` happen in the *new* folder while visitors still use the old one. The switch itself is `mv -T current.tmp current`, a single atomic operation: there is never a moment when `current` is missing or half-copied.

**Trick 2: Rolling restart.** Instead of stopping everything and starting again, replace workers one at a time:

```
 time ─────────────────────────────────────────────────────────────►
 worker 1 (old) ████████████████████░░ (retired after new #1 ready)
 worker 2 (old) ██████████████████████████████████░░ (retired after new #2 ready)
 worker 3 (new)             ░░░░░████████████████████████████████████
 worker 4 (new)                                ░░░░░███████████████████
 visitors served    ✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅  (always ≥ 2 workers)
```

We trigger it with `sudo supervisorctl signal USR2 express-app`, which delivers the `SIGUSR2` signal that `primary.js` listens for (Step 1.5). Since the Supervisor config sets `WORKER_ENTRY` to the `current` symlink, each *new* worker loads the **new** release's code.

**Trick 3: Check, and roll back if needed.** Before switching, we start the new release on a spare port (3999) and ask `/api/health`: a "smoke test". After switching, we poll `/api/info` and require **ten checks in a row** to report the *new version label*. If not, we point `current` back to the old release and restart workers again.

> 🧠 **Honest limits.** `primary.js` itself only restarts on a full `sudo supervisorctl restart express-app` (brief blip). Rolling restarts replace the *workers*, which is where all your app code lives. Changes to `primary.js` or to the Supervisor config need a full restart.

### Step 5.9 — Let the deploy user run only what it needs (⏱ 8:07:28)

**What & why:** the robot must run `supervisorctl` with `sudo`, but a robot with no human to type a password needs *passwordless* sudo. We grant it for **exactly three commands**, nothing else. If the key leaks, an attacker still cannot become root.

On the server, always edit sudoers with `visudo`, which refuses to save a broken file:

```bash
sudo visudo -f /etc/sudoers.d/deploy-express
```

Paste (one line):

```text
deploy ALL=(root) NOPASSWD: /usr/bin/supervisorctl signal USR2 express-app, /usr/bin/supervisorctl restart express-app, /usr/bin/supervisorctl status
```

Verify:

```bash
which supervisorctl            # should be /usr/bin/supervisorctl
sudo -n /usr/bin/supervisorctl status     # prints status with no password prompt
sudo -n apt update             # must be REFUSED (needs a password)
```

### Step 5.10 — The server-side activation script (⏱ 8:46:26, ⏱ 8:50:26)

This script is uploaded with every release and executed on the server. Create `deploy/activate.sh` in your repo:

```bash
#!/usr/bin/env bash
# Usage: activate.sh <release-name>
# Runs on the SERVER. Smoke-tests, switches, restarts, verifies, rolls back on failure.
set -euo pipefail

BASE="/var/www/express-app"
RELEASE="${1:?Usage: activate.sh <release-name>}"
NEW="$BASE/releases/$RELEASE"
KEEP=5
SUPERVISORCTL="/usr/bin/supervisorctl"

switch_to() {
  # Atomic switch: create a temporary link, then rename it over "current".
  ln -sfn "$1" "$BASE/current.tmp"
  mv -T "$BASE/current.tmp" "$BASE/current"
}

echo "==> 1/5 Smoke test: start release $RELEASE on spare port 3999"
cd "$NEW/backend"
PORT=3999 node worker.js >"/tmp/smoke-$RELEASE.log" 2>&1 &
SMOKE_PID=$!
cd "$BASE"
sleep 3
if curl -fsS http://127.0.0.1:3999/api/health >/dev/null; then
  kill "$SMOKE_PID" 2>/dev/null || true
  echo "    smoke test passed"
else
  echo "    SMOKE TEST FAILED. Output:"
  cat "/tmp/smoke-$RELEASE.log" || true
  kill "$SMOKE_PID" 2>/dev/null || true
  exit 1
fi

PREVIOUS="$(readlink -f "$BASE/current" 2>/dev/null || true)"

echo "==> 2/5 Switch 'current' to the new release"
switch_to "$NEW"

echo "==> 3/5 Rolling restart of the workers"
sudo -n "$SUPERVISORCTL" signal USR2 express-app

echo "==> 4/5 Verify the new version is serving (need 10 good checks in a row)"
ok=0
for _ in $(seq 1 80); do
  if curl -fsS http://127.0.0.1:3000/api/info 2>/dev/null | grep -q "\"version\":\"$RELEASE\""; then
    ok=$((ok + 1))
  else
    ok=0
  fi
  if [ "$ok" -ge 10 ]; then break; fi
  sleep 0.5
done

if [ "$ok" -lt 10 ]; then
  echo "    VERIFY FAILED. Rolling back."
  if [ -n "$PREVIOUS" ] && [ -d "$PREVIOUS" ]; then
    switch_to "$PREVIOUS"
    sudo -n "$SUPERVISORCTL" signal USR2 express-app
    echo "    rolled back to $PREVIOUS"
  fi
  exit 1
fi
echo "    new version is live"

echo "==> 5/5 Clean up: keep the newest $KEEP releases"
ls -1dt "$BASE"/releases/* | tail -n +"$((KEEP + 1))" | xargs -r rm -rf

echo "Deploy of $RELEASE finished OK."
```

> 🎯 This script is also your **backup/cleanup** automation from the course (⏱ 8:03:34) in the form that suits a stateless app. If you add a database later, add a backup step before the switch.

### Step 5.11 — The deploy workflow (⏱ 8:11:05, ⏱ 8:41:35)

It does, in order: run CI → **wait for your approval** → download the built frontend → connect with the deploy key → upload the release with `rsync` → install production dependencies on the server → write the `.env` file → run `activate.sh`.

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy

on:
  push:
    branches: [main]
  workflow_dispatch:

# Never run two deployments at the same time.
concurrency:
  group: production-deploy
  cancel-in-progress: false

permissions:
  contents: read

jobs:
  ci:
    uses: ./.github/workflows/ci.yml

  deploy:
    needs: ci
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://yourdomain.com
    steps:
      - uses: actions/checkout@v4

      - uses: actions/download-artifact@v4
        with:
          name: frontend-dist
          path: frontend/dist

      - name: Configure SSH
        env:
          SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
          SSH_KNOWN_HOSTS: ${{ secrets.SSH_KNOWN_HOSTS }}
        run: |
          install -m 700 -d ~/.ssh
          printf '%s\n' "$SSH_PRIVATE_KEY" > ~/.ssh/id_deploy
          chmod 600 ~/.ssh/id_deploy
          printf '%s\n' "$SSH_KNOWN_HOSTS" > ~/.ssh/known_hosts

      - name: Upload release and activate it
        env:
          SSH_HOST: ${{ secrets.SSH_HOST }}
          SSH_USER: ${{ secrets.SSH_USER }}
        run: |
          set -euo pipefail
          BASE=/var/www/express-app
          RELEASE="$(date -u +%Y%m%d%H%M%S)-${GITHUB_SHA::7}"
          TARGET="${SSH_USER}@${SSH_HOST}"
          SSH_CMD="ssh -i $HOME/.ssh/id_deploy -o IdentitiesOnly=yes"

          echo "Creating release $RELEASE"
          $SSH_CMD "$TARGET" "mkdir -p $BASE/releases/$RELEASE"

          echo "Uploading backend, frontend build and deploy scripts"
          rsync -az --delete -e "$SSH_CMD" \
            --exclude node_modules --exclude test --exclude .env \
            backend/ "$TARGET:$BASE/releases/$RELEASE/backend/"
          rsync -az --delete -e "$SSH_CMD" \
            frontend/dist/ "$TARGET:$BASE/releases/$RELEASE/frontend/dist/"
          rsync -az --delete -e "$SSH_CMD" \
            deploy/ "$TARGET:$BASE/releases/$RELEASE/deploy/"

          echo "Writing .env and installing production dependencies"
          $SSH_CMD "$TARGET" "printf 'APP_VERSION=%s\n' '$RELEASE' > $BASE/releases/$RELEASE/backend/.env && cd $BASE/releases/$RELEASE/backend && npm ci --omit=dev"

          echo "Activating release"
          $SSH_CMD "$TARGET" "bash $BASE/releases/$RELEASE/deploy/activate.sh $RELEASE"
```

Important details explained:

- **`rsync`** only sends what changed and checks files; it is faster and safer than `scp` for repeated uploads.
- **`--delete`** inside the *new, empty* release folder just keeps it an exact copy of the source.
- **Secrets are passed through `env:`** and not pasted directly into shell commands. This prevents a malicious secret value from being interpreted as code.
- **Dynamic env file** (⏱ 8:46:26): the `.env` file is *created on the server per release* and contains `APP_VERSION`. Real secrets (database passwords, API keys) would be added the same way, from GitHub Secrets, and **never committed to Git**.
- **Why the IP and not the domain** for SSH: Cloudflare's orange-cloud proxy only carries web traffic, not port 22.

### Step 5.12 — Your first automated deploy

```bash
git checkout main
git pull
# make a visible change, for example edit the <h1> text in frontend/src/App.jsx
git checkout -b change-title
git add . && git commit -m "Change title" && git push -u origin change-title
```

1. Open the pull request → CI turns green → **Merge**.
2. Go to the **Actions** tab → the **Deploy** run starts → CI runs again → the `deploy` job shows **Waiting for approval** → click **Review deployments → production → Approve and deploy**.
3. Watch the log; at the end you see `Deploy of ... finished OK.`
4. Reload `https://yourdomain.com`. Click **Call the API**: `version` now shows a release name like `20261202093011-a1b2c3d`. ✅

**See zero downtime with your own eyes** (optional): in a laptop terminal run

```bash
while true; do curl -s -o /dev/null -w "%{http_code} " https://yourdomain.com/api/health; sleep 0.2; done
```

and trigger a deploy. You should see a long line of `200` with no `502` gaps.

### Step 5.13 — Manual rollback (when you spot a problem later)

On the server:

```bash
ls -1dt /var/www/express-app/releases/*          # newest first
ln -sfn /var/www/express-app/releases/PICK_AN_OLDER_ONE /var/www/express-app/current.tmp
mv -T /var/www/express-app/current.tmp /var/www/express-app/current
sudo supervisorctl signal USR2 express-app
```

Because old releases are kept (the newest 5), going back takes seconds.

### ✅ Part 5 checkpoint

- [ ] I cannot push directly to `main`
- [ ] A pull request shows 4 CI checks
- [ ] A deploy waits for my approval, then goes live
- [ ] `version` in `/api/info` changes after each deploy
- [ ] I practiced a manual rollback

---

# PART 6 — Watch, Tune, and Maintain (video Module 6, ⏱ 9:09:23)

**Goal:** know what visitors do, see how healthy the server is, prove how much traffic it can take, and keep it tidy automatically.

```
 6.1 Traffic report (GoAccess) ─► 6.2 Live monitoring (btop) ─► 6.3 Block bad bots
    ─► 6.4 Load test ─► 6.5 Disk usage (ncdu) ─► 6.6 Log retention
    ─► 6.7 Monthly maintenance cron ─► 6.8 Scheduled security scans
```

### Step 6.1 — A visitor report with GoAccess (⏱ 9:10:22 – 9:33:05)

**What & why:** Nginx writes one line per request to `/var/log/nginx/access.log`. **GoAccess** turns those lines into a nice HTML dashboard: visitors, pages, errors, countries, browsers. Because of Step 4.7, the IPs in the log are real visitors.

```bash
sudo apt install goaccess apache2-utils -y
sudo mkdir -p /var/www/analytics
```

**Aggregate all logs (⏱ 9:29:57).** Nginx "rotates" logs: older ones become `access.log.1`, then compressed `access.log.2.gz`, and so on. To report on all of them, `zcat -f` reads both plain and compressed files. Create the script:

```bash
sudo nano /usr/local/bin/update-analytics.sh
```

```bash
#!/usr/bin/env bash
set -euo pipefail

OUT_DIR=/var/www/analytics

zcat -f /var/log/nginx/access.log* \
  | goaccess - --log-format=COMBINED --output="$OUT_DIR/index.html"

chmod 644 "$OUT_DIR/index.html"
```

```bash
sudo chmod +x /usr/local/bin/update-analytics.sh
sudo /usr/local/bin/update-analytics.sh
```

**Protect the page with a password (⏱ 9:14:58).** Visitor data is private. Create a password file and a username:

```bash
sudo htpasswd -c /etc/nginx/.htpasswd admin
```

Add this block **inside the HTTPS `server { ... }` block** for `yourdomain.com` in `/etc/nginx/sites-available/express-app`:

```nginx
    location /analytics/ {
        alias /var/www/analytics/;
        index index.html;

        auth_basic "Analytics";
        auth_basic_user_file /etc/nginx/.htpasswd;

        add_header X-Content-Type-Options "nosniff" always;
        add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; connect-src 'self'; frame-ancestors 'none'" always;
    }
```

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Open `https://yourdomain.com/analytics/`, enter the username and password.

**Why the special CSP (⏱ 9:20:51):** GoAccess builds a single HTML file with **inline** scripts and styles, which our strict site-wide CSP (Step 3.11) blocks, so the dashboard would look broken. We give only this password-protected path a looser rule. The video solves it more strictly with **CSP nonces**: a random one-time token that Nginx puts into both the header and the inline `<script nonce="...">`, so only *those* inline scripts run. That is stricter but needs extra Nginx modules or templating. For a private admin page behind a password, `'unsafe-inline'` limited to this one path is a reasonable trade-off. Your public pages keep the strict policy.

**Refresh it hourly (⏱ 9:33:05)** with cron, the Linux scheduler:

```bash
sudo crontab -e
```

Add the line (use [Crontab Guru](https://crontab.guru/) to understand any schedule):

```cron
0 * * * * /usr/local/bin/update-analytics.sh >> /var/log/update-analytics.log 2>&1
```

Meaning: *minute 0 of every hour, every day*.

### Step 6.2 — Live monitoring with btop (⏱ 9:34:21)

```bash
btop
```

While your app is under load (Step 6.4), watch:

| What to watch | Healthy | Worrying |
|---|---|---|
| CPU | Under ~70% average | Pinned at 100% for minutes |
| Memory | Plenty "available" | Swap climbing steadily |
| Network | Matches your traffic | Huge unexplained traffic |
| Processes | 1 primary + N node workers | Dozens of `node` processes |

### Step 6.3 — Blocking malicious bots (⏱ 9:42:26)

Find the noisiest IPs:

```bash
sudo awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head
```

and the paths bots are probing:

```bash
sudo awk '{print $7}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -20
```

Things like `/wp-login.php`, `/.env`, `/phpmyadmin` are bots hunting for common holes. They get 404s and cause no harm, but a *persistent* abuser can be blocked. There are three places to block, and **which one works depends on your setup**:

| Where | Command | Works when |
|---|---|---|
| **UFW** (firewall) | `sudo ufw deny from 203.0.113.50` | Traffic comes **directly** to your server IP |
| **Nginx** | `deny 203.0.113.50;` inside the `server` block | Works with Cloudflare, because Step 4.7 restored real IPs |
| **Cloudflare** | Security → WAF → Custom rules → *IP Source Address equals …* → Block | Stops it before it reaches you (best) |

> 🧠 **Why UFW alone is not enough now:** behind Cloudflare, your firewall only sees *Cloudflare's* addresses. Blocking an attacker's real IP there does nothing for proxied traffic. UFW is still right for bots that scan your IP directly (they appear in `sudo journalctl -u ssh` or in direct hits on port 80). Never block Cloudflare's own ranges.

Verify and undo UFW rules:

```bash
sudo ufw status numbered
sudo ufw delete NUMBER
```

### Step 6.4 — Load testing (⏱ 9:50:30)

**What & why:** "I think it can handle a lot" is not an answer. A load test hammers the server with many fake visitors and tells you how many requests per second it survives and how slow it gets. The course uses Locust (Python); we use **autocannon** (Node, no install needed).

> Only test **your own** server. Heavy tests through Cloudflare may trigger its protections, so measure two ways:
> 1. **Express alone** (through an SSH tunnel, skipping Nginx/Cloudflare)
> 2. **Full stack** (through your domain)

**Test 1: Express alone.** Terminal 1: `ssh -L 8080:127.0.0.1:3000 express-server`. Terminal 2 on your laptop:

```bash
npx autocannon -c 20 -d 15 http://localhost:8080/api/work
```

(`-c 20` = 20 simultaneous visitors, `-d 15` = for 15 seconds.) Remember `/api/work` deliberately burns about 50 ms of CPU, so **one core can do roughly 20 requests/second** of it.

**Test 2: A cheap endpoint through the full stack:**

```bash
npx autocannon -c 50 -d 15 https://yourdomain.com/api/info
```

Read the output: **Req/Sec** (higher is better), **Latency** (lower is better, look at the 99th percentile), and **errors / non-2xx** (should be 0).

**Experiment: does adding workers help?**

On the server, change `WORKERS` in `/etc/supervisor/conf.d/express-app.conf`, then apply it:

```bash
sudo nano /etc/supervisor/conf.d/express-app.conf
sudo supervisorctl reread
sudo supervisorctl update
```

Repeat Test 1 with `WORKERS="1"`, `"2"`, and `"4"` and write down the numbers.

| WORKERS | Droplet | Expected result for `/api/work` (approximate) |
|---|---|---|
| 1 | 1 vCPU | ≈ 20 req/s |
| 2 | 1 vCPU | ≈ 20 req/s (**no gain**: only one core exists to share) |
| 2 | 2 vCPU (after resize) | ≈ 40 req/s |
| 4 | 2 vCPU | ≈ 40 req/s (no more gain) |

**The lesson:** *CPU-heavy* work scales with the **number of CPU cores**, not the number of workers. A good rule is `WORKERS = number of vCPUs` (check with `nproc`). More workers than cores just adds memory use. For *light* requests (like `/api/info`), workers mostly wait on the network, so a second worker helps a little even on one core and mainly gives you resilience.

### Step 6.5 — Find what is eating your disk with ncdu (⏱ 10:05:38)

```bash
sudo apt install ncdu -y
df -h /                  # overall disk use
sudo ncdu /var           # interactive: arrow keys to enter folders, d to delete, q to quit
```

Common culprits: old releases (we keep 5), logs in `/var/log`, the journal, apt caches.

### Step 6.6 — Log retention: don't let logs fill the disk (⏱ 10:08:14)

**Nginx logs** are already rotated by `logrotate`. Look at the rules and adjust to rotate daily, keeping 14 days:

```bash
sudo nano /etc/logrotate.d/nginx
```

Change `weekly` to `daily`, keep `rotate 14` and `compress`. Rehearse safely:

```bash
sudo logrotate -d /etc/logrotate.d/nginx
```

**The system journal** (`journalctl`) can grow large. Cap it:

```bash
sudo mkdir -p /etc/systemd/journald.conf.d
sudo nano /etc/systemd/journald.conf.d/size.conf
```

```ini
[Journal]
SystemMaxUse=200M
MaxRetentionSec=1month
```

```bash
sudo systemctl restart systemd-journald
journalctl --disk-usage
```

### Step 6.7 — Monthly maintenance with cron (⏱ 10:10:40)

```bash
sudo nano /usr/local/bin/monthly-maintenance.sh
```

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "=== Monthly maintenance: $(date -u +%FT%TZ) ==="

# 1) Refresh Cloudflare's IP list for real-visitor-IP restoration
/usr/local/bin/update-cloudflare-ips.sh

# 2) Remove packages nobody needs and clear the download cache
apt-get autoremove -y
apt-get clean

# 3) Shrink the journal
journalctl --vacuum-size=200M

# 4) Check Nginx still parses
nginx -t

# 5) Report free disk space
df -h /

# 6) Warn if a reboot is pending (kernel updates)
if [ -f /var/run/reboot-required ]; then
  echo "NOTICE: a reboot is required to finish installing updates."
fi

echo "=== Done ==="
```

```bash
sudo chmod +x /usr/local/bin/monthly-maintenance.sh
sudo crontab -e
```

Add:

```cron
0 4 1 * * /usr/local/bin/monthly-maintenance.sh >> /var/log/monthly-maintenance.log 2>&1
```

(= 04:00 on the 1st of each month.) Ubuntu already installs **security updates automatically** (the `unattended-upgrades` package). Check with `systemctl status unattended-upgrades`. Once in a while, when `/var/run/reboot-required` exists, reboot at a quiet time with `sudo reboot`; Supervisor brings the app back up.

### Step 6.8 — Scheduled deep security scans (⏱ 10:14:10)

You already created `.github/workflows/dast.yml` (weekly OWASP ZAP baseline scan). To go deeper, ZAP also offers a **full scan** (`zaproxy/action-full-scan`) that actively attacks the site and takes much longer. Use it sparingly (for example monthly) against your **own** site, never on a schedule that hammers production at busy hours. Read each report: *warnings* are things to learn from; *failures* deserve a fix.

### ✅ Part 6 checkpoint

- [ ] `/analytics/` is password protected and updates hourly
- [ ] I ran a load test and wrote the results down
- [ ] I know my droplet's `nproc` and set `WORKERS` to match
- [ ] Logs and journal are capped; monthly cron exists

---

# PART 7 — Scaling Explained (and What Comes Next)

### 7.1 The scaling ladder (what you built, and in what order to use it)

```
 STEP 6  ┌──────────────────────────────────────────────────────┐
 (beyond │ MORE SERVERS: 2+ droplets behind a Load Balancer      │  ← the video stops
  video) │ + managed database                                    │    before this
         └──────────────────────────────────────────────────────┘
 STEP 5  Resize the droplet (more vCPU / RAM) ................ vertical scaling
 STEP 4  Match WORKERS to vCPU count ......................... use all your cores
 STEP 3  Cloudflare caching ................................ static files cost you nothing
 STEP 2  Nginx serves static files, Node only does /api ..... Node is spared boring work
 STEP 1  Swap + Supervisor ................................. survive spikes and crashes
```

Always start at the bottom: each step is cheaper and simpler than the one above.

### 7.2 Each tool, in one sentence

| Tool | How it helps you scale |
|---|---|
| **Cloudflare cache** | Most visitors' requests for JS/CSS/images never reach your server |
| **Nginx static serving** | The cheap, fast server does the cheap, fast work; Node is reserved for dynamic API calls |
| **Node cluster workers** | Uses every CPU core (a single Node process uses only one) |
| **Supervisor** | A crashed worker/primary comes back automatically |
| **Swap** | A short memory spike slows things down instead of crashing everything |
| **Rolling restart** | Deploy at any time of day without visitors noticing |
| **Load testing + btop** | Replace guesses with numbers so you resize at the right moment |

### 7.3 Resizing the droplet (vertical scaling)

1. DigitalOcean → your droplet → **Power → Turn off** (the site is down during the resize; pick a quiet time).
2. **Resize** → choose a bigger plan → select **"CPU and RAM only"**. This keeps the disk size, so you can shrink back later (disk resizes are permanent).
3. **Power on**. Supervisor starts the app automatically.
4. Check `nproc`, set `WORKERS` to that number in the Supervisor config, `sudo supervisorctl reread && sudo supervisorctl update`, and re-run the load test.

### 7.4 When one server is not enough (beyond the video)

You need more than one machine when: one server's biggest size is still saturated, you want **no downtime even if a server dies**, or you outgrow a single disk. The next architecture:

```
              Cloudflare
                  │
        ┌─────────▼─────────┐
        │   Load Balancer   │   (e.g., DigitalOcean Load Balancer)
        └───┬───────────┬───┘
            ▼           ▼
       Droplet A    Droplet B     ← both built exactly like this guide
       (Nginx +     (Nginx +
        Express)     Express)
            └─────┬─────┘
                  ▼
          Managed database  (state must NOT live on the web servers)
```

Your CI/CD would loop over both servers. Because our app is **stateless** (it stores nothing on disk), copies are easy to add. Things to plan for: a shared database/session store, centralized logs, and health checks on the load balancer using `/api/health`. Later steps in the DevOps world include containers (Docker), Terraform (servers as code), and Kubernetes. They are great next topics, but the single-server skills in this guide remain the foundation.

---

# APPENDIX A — Troubleshooting Table

| Symptom | Likely cause | Where to look / fix |
|---|---|---|
| Cannot SSH: `Permission denied (publickey)` | Wrong key, wrong user, or key not in `authorized_keys` | `ssh -v express-server`; confirm user `deploy`; use the Recovery Console (Step 2.9) |
| Cannot SSH: `Connection timed out` | Firewall blocking, wrong IP, or Fail2ban ban | Recovery Console: `sudo ufw status`, `sudo fail2ban-client status sshd` |
| `sudo: a password is required` in CI | sudoers line does not match the exact command | `sudo visudo -f /etc/sudoers.d/deploy-express`; check `which supervisorctl` |
| Build ends with `Killed` | Out of memory | Add swap (Step 3.4) |
| `502 Bad Gateway` | Express not running | `sudo supervisorctl status`; `sudo tail /var/log/express-app/err.log` |
| `403 Forbidden` | Nginx cannot read files | `namei -l .../index.html`; `chmod 755` on folders (Step 3.10) |
| `nginx -t` fails | Typo (missing `;` or `}`) | Read the line number in the error |
| Blank page + CSP errors in browser console | Policy blocks an external script/style | Self-host it, or add the exact source to the CSP |
| Padlock missing / certificate error | Certbot not run, or DNS not pointing to server yet | `sudo certbot certificates`; `dig +short yourdomain.com` |
| Cloudflare error 525/526 | Server certificate invalid while SSL mode is Full (strict) | Re-run Certbot; confirm port 443 is open |
| Cloudflare error 521 | Origin server down or port 443 blocked | `sudo systemctl status nginx`; `sudo ufw status` |
| `yourIp` shows a Cloudflare address | Real-IP file missing | Run `sudo /usr/local/bin/update-cloudflare-ips.sh` |
| Deploy: *smoke test failed* | New code crashes on startup | Read the printed log; fix; push again (nothing live was changed) |
| Deploy: *verify failed, rolled back* | New workers did not serve the new version | `sudo tail /var/log/express-app/out.log`; check `.env` and `WORKER_ENTRY` |
| Site shows the old version after a deploy | `current` not switched, or cached HTML | `ls -l /var/www/express-app/current`; hard refresh |
| `EADDRINUSE` on the server | An old process still holds port 3000 | `sudo ss -ltnp | grep 3000`; `sudo supervisorctl restart express-app` |
| GitHub Action: `Permission denied (publickey)` | Wrong secret or key not authorized | Re-do Step 5.4; remember `SSH_HOST` is the IP |

**Three habits that solve 90% of problems:** read the *whole* error message; check logs (`/var/log/express-app/`, `/var/log/nginx/error.log`, `journalctl -u ssh`); change **one** thing at a time.

---

# APPENDIX B — Command Cheat Sheet

**Server health**

```bash
sudo supervisorctl status                       # is the app running?
sudo supervisorctl restart express-app          # full restart (brief blip)
sudo supervisorctl signal USR2 express-app      # rolling restart (zero downtime)
sudo tail -f /var/log/express-app/out.log       # app logs, live
sudo tail -f /var/log/nginx/error.log           # Nginx errors, live
sudo nginx -t && sudo systemctl reload nginx    # test then apply Nginx config
sudo ufw status verbose                         # firewall
sudo fail2ban-client status sshd                # banned IPs
sudo certbot renew --dry-run                    # rehearse certificate renewal
free -h ; df -h / ; nproc                       # memory, disk, CPU cores
btop                                            # live resource monitor
```

**Releases**

```bash
ls -1dt /var/www/express-app/releases/*         # newest first
readlink -f /var/www/express-app/current        # which release is live
curl -s https://yourdomain.com/api/info         # shows version + worker pid
```

**From your laptop**

```bash
ssh express-server                                # log in
ssh -L 8080:127.0.0.1:3000 express-server         # private tunnel to Express
scp file express-server:/tmp/                     # copy a file up
npx autocannon -c 50 -d 15 https://yourdomain.com/api/info   # load test
nmap -Pn -p- YOUR_SERVER_IP                       # port scan (your own server only)
```

---

# APPENDIX C — Final "Am I Done?" Checklist

**Security**
- [ ] Root login disabled; password login disabled; key-only SSH
- [ ] UFW allows only 22, 80, 443; Fail2ban running
- [ ] Express listens on `127.0.0.1` only (Nmap shows no 3000)
- [ ] HTTPS everywhere; HSTS and CSP headers present; A grade on Security Headers
- [ ] Deploy key is separate from my personal key; deploy user can `sudo` only 3 commands
- [ ] No secrets in Git (`.env` is in `.gitignore`; pre-commit's `detect-private-key` is on)

**Reliability**
- [ ] App restarts after crash and after reboot (tested)
- [ ] Rolling restarts deliver zero-downtime deploys (tested with the `curl` loop)
- [ ] Rollback practiced
- [ ] Swap on; logs capped; monthly maintenance scheduled

**Automation**
- [ ] Pull requests required; CI must pass; deploys need approval
- [ ] Weekly ZAP scan and CodeQL (if available on my plan) running

**Understanding (can I explain these out loud?)**
- [ ] What Cloudflare, Nginx, Supervisor, and the Node workers each do
- [ ] Why the app calls `/api/...` with a relative URL
- [ ] Why `WORKERS` should match the number of CPU cores
- [ ] What an atomic symlink switch is, and why it prevents half-deployed states
- [ ] The difference between SAST and DAST

---

## Where to go next

1. Re-watch the matching video chapter after reading each Part; the explanations will now make more sense.
2. Replace the demo API with a real feature (for example notes saved in a managed database), keeping the same deployment pipeline.
3. Try the same pipeline with a second droplet and a load balancer (Part 7.4).
4. Then explore Docker, Terraform, and Kubernetes. You will know exactly which problems they solve because you have solved them by hand first.

*Resources linked in the course description: [DigitalOcean](https://www.digitalocean.com/), [Porkbun](https://porkbun.com/), [Let's Encrypt](https://letsencrypt.org/), [Certbot](https://certbot.eff.org/), [Cloudflare](https://www.cloudflare.com/), [Nmap](https://nmap.org/), [pre-commit](https://github.com/pre-commit/pre-commit), [pipx](https://github.com/pypa/pipx), [GitHub Actions docs](https://docs.github.com/en/actions), [GoAccess](https://goaccess.io/), [btop](https://github.com/aristocratos/btop), [Locust](https://docs.locust.io/), [ncdu](https://dev.yorhel.nl/ncdu/man), [OWASP ZAP](https://www.zaproxy.org/), [Crontab Guru](https://crontab.guru/), [Mozilla HTTP Observatory](https://observatory.mozilla.org/), [Security Headers](https://securityheaders.com/), [SSH config docs](https://www.ssh.com/academy/ssh/config).*