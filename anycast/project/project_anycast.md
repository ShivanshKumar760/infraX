# Multi-region URL shortener: deploy, scale, fail over, monitor

Express + PM2 on DigitalOcean autoscale pools in **NYC1 (US)** and **BLR1 (India)**, a Turso primary in **US East**, a read replica on every Droplet, and a Cloudflare Worker on `api.multicluster.uk`.

## Contents

1. [Architecture](#1-architecture)
2. [What changed from the original guide](#2-what-changed-from-the-original-guide)
3. [Before you start](#3-before-you-start)
4. [Project files](#4-project-files)
5. [Which script, in which phase](#5-which-script-in-which-phase)
6. [Local setup with Docker Compose](#6-local-setup-with-docker-compose)
7. [Failover drills with Docker](#7-failover-drills-with-docker)
8. [Production deployment](#8-production-deployment)
9. [Monitoring](#9-monitoring)
10. [Failover drills in production](#10-failover-drills-in-production)
11. [Shell scripts and syntax explained](#11-shell-scripts-and-syntax-explained)
12. [Scaling](#12-scaling)
13. [Day to day, troubleshooting, teardown](#13-day-to-day-troubleshooting-teardown)

---

## 1. Architecture

```mermaid
flowchart TB
  U1[Users in Asia] --> CF
  U2[Users elsewhere] --> CF
  CF[Cloudflare anycast edge<br/>Worker: api.multicluster.uk]
  CF -->|Asia| LBIN[BLR1 load balancer<br/>origin-in]
  CF -->|everyone else| LBUS[NYC1 load balancer<br/>origin-us]
  subgraph BLR1[Autoscale pool urlshort-in: 2 to 5 Droplets]
    AIN[PM2 + Express<br/>local replica file]
  end
  subgraph NYC1[Autoscale pool urlshort-us: 2 to 5 Droplets]
    AUS[PM2 + Express<br/>local replica file]
  end
  LBIN --> AIN
  LBUS --> AUS
  AIN -->|writes| P[(Turso primary<br/>AWS us-east-1)]
  AUS -->|writes| P
  P -.->|sync every 10 s| AIN
  P -.->|sync every 10 s| AUS
```

### Two layers of routing

| Layer | What it does | What you configure |
|---|---|---|
| Cloudflare **anycast** | The same IPs are announced from every Cloudflare data center, so a user reaches a nearby one | Nothing. Proxied records and Workers get it automatically |
| The **Worker** | Picks the region: Asia goes to India, everyone else to the US. Skips a region that fails its health check | `edge/worker.js`, `edge/wrangler.jsonc` |

Anycast alone does not choose between your two load balancers. The Worker does that.

### Reads and writes

| Operation | Goes to |
|---|---|
| Redirect, list, login | The replica file on the Droplet that got the request |
| A redirect or login the replica can't find yet | The primary |
| Signup, create link | The primary, always |

### What happens when something fails

| Failure | Redirects and lists | Signup and create |
|---|---|---|
| One Droplet | Load balancer stops sending to it; the pool keeps at least 2 | Same |
| All of BLR1 | Served by US Droplets from their replicas | Served by US. A first write or two may get `502` while the edge notices |
| All of NYC1 | Served by BLR1 from its replicas | Served by BLR1, writing to the primary |
| BLR1 up, but cut off from the primary | Still served from `in` replicas | Writes from Asia fail: the Worker routes on `/health`, which only checks reads |
| Turso primary unreachable | Still served from replicas (data stops updating) | Fail until it returns |

The primary is in AWS, not in DigitalOcean NYC1, so losing NYC1 does not take the database with it. There is **one** primary: replicas protect reads, not writes.

---

## 2. What changed from the original guide

The file contents below are the guide's own, except for these changes.

| File | Problem or gap | Change |
|---|---|---|
| `src/db.js`, `src/server.js` | **Bug:** an app restarting while the primary is unreachable crashed, even with a usable replica on disk. A `pm2 reload` during an outage could take a region down | Serves reads from the old replica, and resumes syncing when the primary returns |
| `local/client.sh` | **Bug:** the redirect check printed nothing, because `nc` closed its sending side before the edge answered | Added `sleep 2` |
| `deploy/setup-image.sh` | `cloud-init status --wait` exits `2` on warnings, which stops a `set -e` script. No metrics agent for alerts | Accepts exit 2; installs the agent |
| `src/server.js` | No way to see that a region lost the primary | New `/health/db` |
| `edge/worker.js` | Failovers left no trace | Logs a `failover` line |
| `docker-compose.yml` | No monitoring | New `monitor` service |
| New | | `local/monitor.js`, `local/failover-test.sh`, `deploy/monitoring.sh`, `deploy/failover-watch.sh` |

### What was tested, and what was not

| Tested | How |
|---|---|
| `npm test` (auth, shortening, geo routing, failover) | Passes with these changes |
| Embedded replica sync, India down, primary down, restart during outage, recovery | A local libSQL server as the primary, with plain processes standing in for the containers |
| `local/failover-test.sh` | All 5 checks pass, with a stand-in for the `docker` command and a simple load balancer instead of Nginx |
| `docker-compose.yml` | Syntax only (`docker compose config`). **The containers were not run** |
| `deploy/failover-watch.sh` | Run against the local stand-in: it showed `in > us > in` |
| Console steps, Docker drills D2 to D5, production drills | **Not run** |
| Anything on Turso Cloud, DigitalOcean or Cloudflare | **Not run.** `doctl` flags were checked against its source code |

---

## 3. Before you start

- Node.js 22+ and Docker with Compose on your computer
- Turso, DigitalOcean and Cloudflare accounts, with `multicluster.uk` active on Cloudflare
- The `turso` CLI, logged in (`turso auth login`); `doctl` only if you use a quick setup
- An SSH key added in DigitalOcean under **Settings > Security**

Droplets and load balancers cost money for as long as they exist. The minimum setup is 4 Droplets and 2 load balancers.

### API

| Method | Path | Login needed | Does |
|---|---|---|---|
| POST | `/api/auth/signup` | no | creates an account, returns a `token` |
| POST | `/api/auth/login` | no | returns a `token` |
| POST | `/api/urls` | yes | creates a short link |
| GET | `/api/urls` | yes | lists your 50 newest links |
| GET | `/:code` | no | redirects to the long URL |
| GET | `/health` | no | can this instance serve reads |
| GET | `/health/db` | no | can this instance reach the primary |

"Login needed" means sending the header `Authorization: Bearer <token>`.

---

## 4. Project files

```text
url-shortener/
├── src/        server.js  auth.js  urls.js  db.js  env.js
├── scripts/    schema.sql  migrate.js
├── edge/       worker.js  wrangler.jsonc  worker-local.js
├── local/      nginx.conf.template  client.sh  monitor.js  failover-test.sh
├── deploy/     setup-image.sh  make-user-data.sh  create-region.sh  monitoring.sh  failover-watch.sh  deploy.env.example
├── test/       app.test.js
├── package.json  ecosystem.config.cjs  Dockerfile  docker-compose.yml
└── .env.example  .gitignore  .dockerignore
```

```bash
mkdir -p url-shortener/{src,scripts,test,edge,deploy,local}
cd url-shortener
```

All later commands run from the `url-shortener` folder unless they say otherwise.

### 4.1 Application

#### `package.json`

```json
{
  "name": "url-shortener",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "engines": {
    "node": ">=22"
  },
  "scripts": {
    "migrate": "node --env-file-if-exists=.env scripts/migrate.js",
    "start": "node --env-file-if-exists=.env src/server.js",
    "test": "node --test"
  },
  "dependencies": {
    "@libsql/client": "^0.18.0",
    "bcryptjs": "^3.0.3",
    "express": "^5.3.0",
    "jsonwebtoken": "^9.0.3"
  }
}
```

#### `.env.example`

```bash
PORT=3000
BASE_URL=http://localhost:3000
# Local development: file:local.db. Production: libsql://<db>-<org>.turso.io
TURSO_DATABASE_URL=file:local.db
TURSO_AUTH_TOKEN=
# Set on Droplets only, to read from a local embedded replica
TURSO_REPLICA_PATH=
# Same value on every Droplet: openssl rand -hex 32
JWT_SECRET=change-me-to-a-long-random-string-of-32-chars
# Shared with the Cloudflare Worker. Leave empty for local development.
ORIGIN_SECRET=
APP_REGION=local
```

#### `.gitignore`

```text
node_modules
.env
*.db*
.dev.vars
deploy/deploy.env
deploy/user-data-*.sh
certs/
.wrangler/
```

#### `scripts/schema.sql`

```sql
CREATE TABLE IF NOT EXISTS users (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  email         TEXT NOT NULL UNIQUE,
  password_hash TEXT NOT NULL,
  created_at    TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS urls (
  id         INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id    INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  code       TEXT NOT NULL UNIQUE,
  long_url   TEXT NOT NULL,
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_urls_user_id ON urls(user_id, id DESC);
```

#### `scripts/migrate.js`

```javascript
import { readFile } from 'node:fs/promises';
import { primary } from '../src/db.js';

await primary.executeMultiple(await readFile(new URL('./schema.sql', import.meta.url), 'utf8'));
console.log('Migration complete');
primary.close();
```

#### `src/env.js`

```javascript
// Imported first. On Droplets PM2 sets ENV_FILE; locally npm scripts load .env instead.
if (process.env.ENV_FILE) process.loadEnvFile(process.env.ENV_FILE);
```

#### `src/db.js`

```javascript
import { existsSync } from 'node:fs';
import { createClient } from '@libsql/client';

const url = process.env.TURSO_DATABASE_URL || 'file:local.db';
const authToken = process.env.TURSO_AUTH_TOKEN || undefined;

// Set on Droplets only. Each PM2 process needs its own replica file.
const replicaFile = process.env.TURSO_REPLICA_PATH
  && `${process.env.TURSO_REPLICA_PATH}-${process.env.NODE_APP_INSTANCE || 0}`;

// PRIMARY: the main database in the US. All writes go here.
export const primary = createClient({ url, authToken });

// REPLICA: a copy on this Droplet, updated from the primary every 10 seconds.
// Without TURSO_REPLICA_PATH (on your computer) it is simply the primary.
// The library contacts the primary while opening a replica, and throws if it can't.
const openSynced = () => createClient({ url: replicaFile, syncUrl: url, authToken, syncInterval: 10 });

function openReplica() {
  if (!replicaFile) return primary;
  try {
    return openSynced();
  } catch (err) {
    // Primary down. An existing copy can still serve reads; with no copy, fail to start.
    if (!existsSync(replicaFile.replace(/^file:/, ''))) throw err;
    console.error(`primary unreachable, serving the old replica: ${err.message}`);
    retryLater();
    return createClient({ url: replicaFile });
  }
}

// Ask the primary every 10 s (without blocking requests); when it answers, start syncing again.
function retryLater() {
  setTimeout(async () => {
    try {
      await primary.execute('SELECT 1');
      const old = replica;
      replica = openSynced();
      old.close();
      console.log('primary is back, replica syncing again');
    } catch {
      retryLater();
    }
  }, 10_000).unref();
}

export let replica = openReplica();

/** Change data: INSERT, UPDATE, DELETE. */
export const write = (sql, args = []) => primary.execute({ sql, args });

/** Read a list of rows from the nearby replica. */
export async function readAll(sql, args = []) {
  return (await replica.execute({ sql, args })).rows;
}

/** Read one row. If the replica doesn't have it yet, ask the primary. */
export async function readOne(sql, args = []) {
  const [row] = await readAll(sql, args);
  if (row || replica === primary) return row;
  return (await primary.execute({ sql, args })).rows[0];
}
```

#### `src/auth.js`

```javascript
import { Router } from 'express';
import bcrypt from 'bcryptjs';
import jwt from 'jsonwebtoken';
import { readOne, write } from './db.js';

const SECRET = process.env.JWT_SECRET;
if (!SECRET) throw new Error('JWT_SECRET is missing');

const createToken = (userId) => jwt.sign({ userId: Number(userId) }, SECRET, { expiresIn: '1h' });

/** Middleware: allow the request only with a valid token. */
export function requireAuth(req, res, next) {
  const token = req.get('authorization')?.replace('Bearer ', '');
  try {
    req.userId = jwt.verify(token, SECRET, { algorithms: ['HS256'] }).userId;
    next();
  } catch {
    res.status(401).json({ error: 'Please log in' });
  }
}

export const auth = Router();

auth.post('/signup', async (req, res) => {
  const { email, password } = req.body ?? {};
  if (!email?.includes('@') || !(password?.length >= 8)) {
    return res.status(400).json({ error: 'Send an email and a password of 8 or more characters' });
  }

  const passwordHash = await bcrypt.hash(password, 10); // never store the real password
  const { rows } = await write(
    'INSERT INTO users (email, password_hash) VALUES (?, ?) ON CONFLICT DO NOTHING RETURNING id',
    [email.toLowerCase(), passwordHash],
  );
  if (!rows.length) return res.status(409).json({ error: 'Email already registered' });

  res.status(201).json({ token: createToken(rows[0].id) });
});

auth.post('/login', async (req, res) => {
  const { email, password } = req.body ?? {};
  const user = await readOne('SELECT * FROM users WHERE email = ?', [String(email).toLowerCase()]);

  if (!user || !(await bcrypt.compare(String(password), user.password_hash))) {
    return res.status(401).json({ error: 'Wrong email or password' });
  }
  res.json({ token: createToken(user.id) });
});
```

#### `src/urls.js`

```javascript
import { randomBytes } from 'node:crypto';
import { Router } from 'express';
import { readAll, readOne, write } from './db.js';
import { requireAuth } from './auth.js';

const BASE_URL = process.env.BASE_URL || 'http://localhost:3000';

export const urls = Router();

// Create a short link
urls.post('/api/urls', requireAuth, async (req, res) => {
  const longUrl = req.body?.url;
  if (!/^https?:\/\//.test(longUrl)) {
    return res.status(400).json({ error: 'url must start with http:// or https://' });
  }

  const code = randomBytes(6).toString('base64url'); // 8 random characters
  await write('INSERT INTO urls (user_id, code, long_url) VALUES (?, ?, ?)', [req.userId, code, longUrl]);

  res.status(201).json({ code, shortUrl: `${BASE_URL}/${code}` });
});

// List my links
urls.get('/api/urls', requireAuth, async (req, res) => {
  const rows = await readAll(
    'SELECT code, long_url FROM urls WHERE user_id = ? ORDER BY id DESC LIMIT 50',
    [req.userId],
  );
  res.json(rows.map((row) => ({ shortUrl: `${BASE_URL}/${row.code}`, longUrl: row.long_url })));
});

// Open a short link
urls.get('/:code', async (req, res) => {
  const row = await readOne('SELECT long_url FROM urls WHERE code = ?', [req.params.code]);
  if (!row) return res.status(404).json({ error: 'Not found' });
  res.redirect(302, row.long_url);
});
```

#### `src/server.js`

```javascript
import './env.js'; // must be first: loads settings before other files read them
import express from 'express';
import { primary, replica } from './db.js';
import { auth } from './auth.js';
import { urls } from './urls.js';

const { PORT = 3000, APP_REGION = 'local', ORIGIN_SECRET } = process.env;
const app = express();

// 1. Health check for the load balancer and the Cloudflare Worker
app.get('/health', async (_req, res) => {
  await replica.execute('SELECT 1');
  res.json({ ok: true, region: APP_REGION });
});

// For monitoring only: can this region still reach the primary (needed for writes)?
app.get('/health/db', async (_req, res) => {
  try {
    await primary.execute('SELECT 1');
    res.json({ ok: true, region: APP_REGION });
  } catch {
    res.status(503).json({ ok: false, region: APP_REGION });
  }
});

// 2. In production, accept only requests that come through the Cloudflare Worker
app.use((req, res, next) => {
  if (ORIGIN_SECRET && req.get('x-origin-secret') !== ORIGIN_SECRET) {
    return res.status(403).json({ error: 'Forbidden' });
  }
  res.set('x-served-region', APP_REGION);
  next();
});

// 3. Routes
app.use(express.json());
app.use('/api/auth', auth);
app.use(urls);

// Opening the replica (db.js) has already copied the data, so we can serve at once.
app.listen(PORT, () => console.log(`listening on ${PORT} (${APP_REGION})`));
```

#### `ecosystem.config.cjs`

```javascript
module.exports = {
  apps: [{
    name: 'urlshort',
    script: 'src/server.js',
    cwd: __dirname,
    exec_mode: 'cluster',
    instances: process.env.PM2_INSTANCES || 'max', // default: one per vCPU
    max_memory_restart: '400M',
    kill_timeout: 12000,         // let in-flight requests finish
    exp_backoff_restart_delay: 200,
    time: true,                  // timestamps in logs
    env: { NODE_ENV: 'production', ENV_FILE: process.env.ENV_FILE || '/etc/urlshort.env' },
  }],
};
```


### 4.2 Edge (Cloudflare Worker)

#### `edge/worker.js`

```javascript
const HEALTH_TTL_MS = 10_000;
const health = new Map(); // per Worker isolate: origin -> { ok, until }

async function isHealthy(origin) {
  const cached = health.get(origin);
  if (cached && cached.until > Date.now()) return cached.ok;
  let ok = false;
  try {
    const res = await fetch(`${origin}/health`, { signal: AbortSignal.timeout(2500) });
    ok = res.ok;
  } catch {}
  health.set(origin, { ok, until: Date.now() + HEALTH_TTL_MS });
  return ok;
}

export default {
  async fetch(request, env) {
    const url = new URL(request.url);
    const asia = request.cf?.continent === 'AS';
    const origins = asia ? [env.ORIGIN_IN, env.ORIGIN_US] : [env.ORIGIN_US, env.ORIGIN_IN];
    const home = origins[0]; // the region this user should get when everything is up
    if (!(await isHealthy(origins[0])) && (await isHealthy(origins[1]))) origins.reverse();

    const headers = new Headers(request.headers);
    headers.set('x-origin-secret', env.ORIGIN_SECRET);

    // Reads are safe to retry. A write is sent once, so it can never be applied twice.
    const safe = request.method === 'GET' || request.method === 'HEAD';
    const attempts = safe ? origins : origins.slice(0, 1);

    for (const [i, origin] of attempts.entries()) {
      const last = i === attempts.length - 1;
      try {
        const res = await fetch(origin + url.pathname + url.search, {
          method: request.method,
          headers,
          body: safe ? undefined : request.body,
          redirect: 'manual', // pass the short link's 302 to the browser
          signal: AbortSignal.timeout(safe ? 5000 : 15_000),
        });
        if (res.status < 500 || last) {
          if (origin !== home) console.warn(JSON.stringify({ event: 'failover', home, served: origin }));
          return res;
        }
      } catch (err) {
        console.error(`origin ${origin} failed: ${err.message}`);
      }
      health.set(origin, { ok: false, until: Date.now() + HEALTH_TTL_MS });
    }
    return Response.json({ error: 'Service unavailable' }, { status: 502 });
  },
};
```

#### `edge/wrangler.jsonc`

```jsonc
{
  "name": "url-shortener-router",
  "main": "worker.js",
  "compatibility_date": "2026-12-01",
  "routes": [{ "pattern": "api.multicluster.uk", "custom_domain": true }],
  "vars": {
    "ORIGIN_US": "https://origin-us.multicluster.uk",
    "ORIGIN_IN": "https://origin-in.multicluster.uk"
  },
  "observability": { "enabled": true }
}
```

#### `edge/worker-local.js`

```javascript
// Runs the real Cloudflare Worker (worker.js) on your computer.
// Cloudflare tells the Worker the continent. Here we work it out from the client's IP address.
import { createServer } from 'node:http';
import worker from './worker.js';

const { PORT = 8787, ASIA_PREFIX = '172.30.1.', ORIGIN_US, ORIGIN_IN, ORIGIN_SECRET } = process.env;
const env = { ORIGIN_US, ORIGIN_IN, ORIGIN_SECRET };

// Node needs this extra option to forward a request body; Cloudflare does not.
const realFetch = globalThis.fetch;
globalThis.fetch = (url, options) => realFetch(url, { ...options, duplex: 'half' });

createServer(async (req, res) => {
  try {
    const clientIp = req.socket.remoteAddress.replace('::ffff:', '');
    const continent = clientIp.startsWith(ASIA_PREFIX) ? 'AS' : 'NA';

    const chunks = [];
    for await (const chunk of req) chunks.push(chunk);
    const headers = new Headers(req.headers);
    headers.delete('host');
    headers.delete('connection');
    headers.delete('content-length');

    const request = new Request(`http://edge${req.url}`, {
      method: req.method,
      headers,
      body: chunks.length ? Buffer.concat(chunks) : undefined,
    });
    Object.defineProperty(request, 'cf', { value: { continent } });

    const response = await worker.fetch(request, env);
    const region = response.headers.get('x-served-region') ?? 'none';
    console.log(`${clientIp} (${continent}) ${req.method} ${req.url} -> ${region} ${response.status}`);

    res.writeHead(response.status, Object.fromEntries(response.headers));
    res.end(Buffer.from(await response.arrayBuffer()));
  } catch (err) {
    console.error(err);
    res.writeHead(500).end();
  }
}).listen(PORT, () => console.log(`local edge on :${PORT}`));
```


### 4.3 Local Docker setup

#### `docker-compose.yml`

```yaml
# Local copy of the production layout. Needs TURSO_DATABASE_URL and TURSO_AUTH_TOKEN in .env
x-api: &api
  image: url-shortener-local
  pull_policy: never
  depends_on:
    migrate: { condition: service_completed_successfully }
  deploy: { replicas: 2 }          # two "Droplets" per region
  healthcheck:
    test: [CMD, node, -e, "fetch('http://localhost:3000/health').then(r=>process.exit(r.ok?0:1),()=>process.exit(1))"]
    interval: 5s
    retries: 12

x-env: &env
  TURSO_DATABASE_URL: ${TURSO_DATABASE_URL:?set it in .env}
  TURSO_AUTH_TOKEN: ${TURSO_AUTH_TOKEN:?set it in .env}
  TURSO_REPLICA_PATH: file:/data/replica.db   # each container gets its own copy
  JWT_SECRET: local-jwt-secret-for-testing-only
  ORIGIN_SECRET: local-origin-secret
  BASE_URL: http://localhost:8787
  ENV_FILE: /dev/null              # settings come from Compose, not a file
  PM2_INSTANCES: "1"

services:
  migrate:                         # creates the tables once, then exits
    build: .
    image: url-shortener-local
    command: [node, scripts/migrate.js]
    environment: *env
    networks: [us_net]

  api-us:
    <<: *api
    environment: { <<: *env, APP_REGION: us }
    networks: [us_net]

  api-in:
    <<: *api
    environment: { <<: *env, APP_REGION: in }
    networks: [in_net]

  lb-us:                           # stands in for the NYC1 load balancer
    image: nginx:1.28-alpine
    environment: { BACKEND: api-us }
    volumes: [./local/nginx.conf.template:/etc/nginx/templates/default.conf.template:ro]
    depends_on:
      api-us: { condition: service_healthy }
    networks: [us_net]

  lb-in:                           # stands in for the BLR1 load balancer
    image: nginx:1.28-alpine
    environment: { BACKEND: api-in }
    volumes: [./local/nginx.conf.template:/etc/nginx/templates/default.conf.template:ro]
    depends_on:
      api-in: { condition: service_healthy }
    networks: [in_net]

  edge:                            # stands in for the Cloudflare Worker
    image: url-shortener-local
    pull_policy: never
    command: [node, edge/worker-local.js]
    environment:
      ORIGIN_US: http://lb-us
      ORIGIN_IN: http://lb-in
      ORIGIN_SECRET: local-origin-secret
    ports: ["127.0.0.1:8787:8787"]
    depends_on: [lb-us, lb-in]
    networks: [us_net, in_net, asia_net, world_net]

  monitor:                         # prints UP/DOWN changes for both regions
    image: url-shortener-local
    pull_policy: never
    command: [node, local/monitor.js]
    depends_on: [lb-us, lb-in]
    networks: [us_net, in_net]

  client-asia:
    image: busybox:1.36
    command: [sleep, infinity]
    volumes: [./local/client.sh:/client.sh:ro]
    networks: [asia_net]

  client-world:                    # outside Asia
    image: busybox:1.36
    command: [sleep, infinity]
    volumes: [./local/client.sh:/client.sh:ro]
    networks: [world_net]

networks:
  us_net:
  in_net:
  asia_net:
    ipam: { config: [{ subnet: 172.30.1.0/24 }] }   # edge treats this range as Asia
  world_net:
    ipam: { config: [{ subnet: 172.30.2.0/24 }] }
```

#### `Dockerfile`

```dockerfile
FROM node:22-slim
# The database library needs the system's certificates to reach Turso over TLS
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates && rm -rf /var/lib/apt/lists/*
RUN npm install -g pm2
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
RUN mkdir /data
CMD ["pm2-runtime", "ecosystem.config.cjs"]
```

#### `.dockerignore`

```text
node_modules
edge/node_modules
.env
*.db*
.dev.vars
edge/.dev.vars
deploy/deploy.env
deploy/user-data-*.sh
certs
.git
```

#### `local/nginx.conf.template`

```nginx
resolver 127.0.0.11 valid=5s;      # Docker DNS finds both containers of a region

upstream api {
    zone api 64k;
    server ${BACKEND}:3000 resolve;
}

server {
    listen 80;
    location / {
        proxy_pass http://api;
        proxy_connect_timeout 2s;
    }
}
```

#### `local/client.sh`

```bash
#!/bin/sh
# Signs up, creates a short link, lists it and opens it, all through the edge.
HOST=${EDGE_HOST:-edge}
PORT=${EDGE_PORT:-8787}
BASE="http://$HOST:$PORT"
JSON='Content-Type: application/json'
BODY="{\"email\":\"user$(date +%s)$$@test.local\",\"password\":\"password123\"}"

# wget -S prints the response headers, which show the region that answered
region() { sed -n 's/.*x-served-region: *\([a-z]*\).*/\1/p' /tmp/headers | head -n 1; }

REPLY=$(wget -q -S -O - --header "$JSON" --post-data "$BODY" "$BASE/api/auth/signup" 2>/tmp/headers)
TOKEN=$(echo "$REPLY" | sed -n 's/.*"token":"\([^"]*\)".*/\1/p')
[ -n "$TOKEN" ] || { echo "signup failed"; cat /tmp/headers; exit 1; }
echo "signup      -> $(region)"

REPLY=$(wget -q -S -O - --header "$JSON" --header "Authorization: Bearer $TOKEN" \
  --post-data '{"url":"https://example.com/hello"}' "$BASE/api/urls" 2>/tmp/headers)
CODE=$(echo "$REPLY" | sed -n 's/.*"code":"\([^"]*\)".*/\1/p')
[ -n "$CODE" ] || { echo "create failed"; cat /tmp/headers; exit 1; }
echo "create link -> $(region)   code=$CODE"

wget -q -S -O /dev/null --header "Authorization: Bearer $TOKEN" "$BASE/api/urls" 2>/tmp/headers
echo "list links  -> $(region)"

# nc shows the raw redirect; wget would follow it out to the internet
# The sleep keeps nc's sending side open until the answer arrives.
(printf 'GET /%s HTTP/1.1\r\nHost: edge\r\nConnection: close\r\n\r\n' "$CODE"; sleep 2) \
  | nc "$HOST" "$PORT" | grep -iE '^(HTTP|location|x-served-region)'
```

#### `local/monitor.js`

```javascript
// Very simple monitor: checks both regions every 5 seconds and prints a line when something changes.
const targets = {
  us: process.env.US_URL || 'http://lb-us',
  in: process.env.IN_URL || 'http://lb-in',
};
const last = {};

async function check(url) {
  try {
    const res = await fetch(url, { signal: AbortSignal.timeout(3000) });
    return res.ok ? 'UP' : `DOWN (${res.status})`;
  } catch {
    return 'DOWN (no answer)';
  }
}

async function run() {
  for (const [region, base] of Object.entries(targets)) {
    for (const path of ['/health', '/health/db']) {
      const state = await check(base + path);
      const key = `${region} ${path}`;
      if (state !== last[key]) console.log(`${new Date().toISOString()} ${key} ${state}`);
      last[key] = state;
    }
  }
  setTimeout(run, 5000);
}
run();
```

#### `local/failover-test.sh`

```bash
#!/usr/bin/env bash
# Takes the India region down and proves Asian users are served by the US. Run from the project folder.
set -uo pipefail
fail=0

client() { docker compose exec -T "$1" sh /client.sh 2>&1; }

expect() { # expect <label> <client> <region>
  local out; out=$(client "$2")
  if [ "$(grep -cE "(-> |x-served-region: )$3" <<<"$out")" -ge 4 ]; then
    echo "PASS  $1"
  else
    echo "FAIL  $1"; echo "$out"; fail=1
  fi
}

expect "normal: Asia is served by in"      client-asia  in
expect "normal: world is served by us"     client-world us

echo "--- stopping the India region"
docker compose stop api-in
client client-asia >/dev/null   # the first write may fail while the edge notices
sleep 11
expect "India down: Asia is served by us"  client-asia  us
expect "India down: world still on us"     client-world us

echo "--- starting the India region"
docker compose up -d --wait api-in
sleep 16                        # Nginx DNS refresh + the edge's 10 s health cache
expect "recovered: Asia is back on in"     client-asia  in

exit $fail
```


### 4.4 Deployment scripts

#### `deploy/setup-image.sh`

```bash
#!/usr/bin/env bash
# Run once on the builder Droplet as root, before taking the snapshot.
set -euo pipefail
export HOME=/root
cloud-init status --wait || [ $? -eq 2 ]   # exit 2 = finished with warnings
curl -fsSL https://deb.nodesource.com/setup_22.x | bash -
apt-get install -y nodejs
npm install -g pm2
curl -sSL https://repos.insights.digitalocean.com/install.sh | bash   # metrics agent: CPU scaling and alerts
mkdir -p /var/lib/urlshort            # database replica files
cd /opt/urlshort
npm ci --omit=dev
pm2 startup systemd -u root --hp /root   # start PM2 on boot
pm2 install pm2-logrotate
pm2 kill
cloud-init clean
```

#### `deploy/deploy.env.example`

```bash
DOMAIN=multicluster.uk
TURSO_DATABASE_URL=libsql://urlshort-yourorg.turso.io
TURSO_AUTH_TOKEN=
JWT_SECRET=
ORIGIN_SECRET=
```

#### `deploy/make-user-data.sh`

```bash
#!/usr/bin/env bash
# Writes the boot script for each region from deploy/deploy.env
set -euo pipefail
cd "$(dirname "$0")"
set -a; source deploy.env; set +a

for region in us in; do
cat > "user-data-$region.sh" <<EOT
#!/bin/bash
umask 077
cat > /etc/urlshort.env <<'ENV'
PORT=3000
APP_REGION=$region
BASE_URL=https://api.$DOMAIN
TURSO_DATABASE_URL=$TURSO_DATABASE_URL
TURSO_AUTH_TOKEN=$TURSO_AUTH_TOKEN
TURSO_REPLICA_PATH=file:/var/lib/urlshort/replica.db
JWT_SECRET=$JWT_SECRET
ORIGIN_SECRET=$ORIGIN_SECRET
ENV
chmod 600 /etc/urlshort.env
export HOME=/root      # not set during boot; PM2 keeps its files in /root/.pm2
cd /opt/urlshort
pm2 start ecosystem.config.cjs
pm2 save
EOT
done
echo "Wrote user-data-us.sh and user-data-in.sh"
```

#### `deploy/create-region.sh`

```bash
#!/usr/bin/env bash
# Usage: deploy/create-region.sh <us|in> <do-region>
# Needs IMAGE_ID, SSH_KEY_ID, CERT_ID and MY_IP in the environment.
set -euo pipefail
NAME=$1; REGION=$2; TAG="urlshort-$NAME"

doctl compute tag create "$TAG"

LB_ID=$(doctl compute load-balancer create --name "$TAG" --region "$REGION" --tag-name "$TAG" \
  --forwarding-rules "entry_protocol:https,entry_port:443,target_protocol:http,target_port:3000,certificate_id:$CERT_ID" \
  --health-check "protocol:http,port:3000,path:/health,check_interval_seconds:10,response_timeout_seconds:5,healthy_threshold:3,unhealthy_threshold:3" \
  --format ID --no-header)

# Port 3000 is reachable only from this load balancer; SSH only from your IP.
doctl compute firewall create --name "$TAG" --tag-names "$TAG" \
  --inbound-rules "protocol:tcp,ports:3000,load_balancer_uid:$LB_ID protocol:tcp,ports:22,address:$MY_IP/32" \
  --outbound-rules "protocol:tcp,ports:all,address:0.0.0.0/0 protocol:udp,ports:all,address:0.0.0.0/0"

doctl compute droplet-autoscale create --name "$TAG" --region "$REGION" \
  --size s-1vcpu-1gb --image "$IMAGE_ID" --ssh-keys "$SSH_KEY_ID" --tag "$TAG" \
  --min-instances 2 --max-instances 5 --cpu-target 0.6 --cooldown-minutes 5 \
  --droplet-agent --user-data "$(cat "$(dirname "$0")/user-data-$NAME.sh")"

echo "Load balancer $TAG: $LB_ID"
```

#### `deploy/monitoring.sh`

```bash
#!/usr/bin/env bash
# Creates uptime checks, downtime alerts and Droplet alerts. Needs doctl and:
#   ALERT_EMAIL=you@example.com deploy/monitoring.sh
# The email must belong to your DigitalOcean account. Run once.
set -euo pipefail
: "${ALERT_EMAIL:?set ALERT_EMAIL}"
DOMAIN=${DOMAIN:-multicluster.uk}

watch() { # watch <name> <url>
  local id
  id=$(doctl monitoring uptime create "$1" --target "$2" --type https \
    --regions us_east,eu_west,se_asia --format ID --no-header)
  doctl monitoring uptime alert create "$id" --name "$1-down" --type down_global \
    --period 2m --emails "$ALERT_EMAIL"
}

watch api-public "https://api.$DOMAIN/health"
for r in us in; do
  watch "origin-$r"    "https://origin-$r.$DOMAIN/health"      # region can serve reads
  watch "origin-$r-db" "https://origin-$r.$DOMAIN/health/db"   # region can reach the primary
done

for r in us in; do
  for metric in cpu memory_utilization_percent disk_utilization_percent; do
    doctl monitoring alert create --type "v1/insights/droplet/$metric" \
      --description "urlshort-$r high $metric" --compare GreaterThan --value 80 \
      --window 5m --tags "urlshort-$r" --emails "$ALERT_EMAIL"
  done
done
```


#### `deploy/failover-watch.sh`

```bash
#!/usr/bin/env bash
# Run on your laptop during a drill. Usage: deploy/failover-watch.sh <short-code>
# Set TOKEN=<login token> to test writes too (each write creates a link).
set -u
CODE=${1:?usage: failover-watch.sh <short-code>}
API=${API:-https://api.multicluster.uk}
total=0
failed=0
last=""

summary() { echo; echo "requests=$total failed=$failed"; exit 0; }
trap summary INT TERM

probe() { # probe <label> <expected-status> <curl arguments...>
  local label=$1 want=$2 status region secs
  shift 2
  read -r status region secs <<<"$(curl -s -o /dev/null --max-time 20 \
    -w '%{http_code} [%header{x-served-region}] %{time_total}' "$@")"
  total=$((total + 1))
  [ "$status" = "$want" ] || failed=$((failed + 1))
  echo "$(date +%T) $label status=$status region=$region time=${secs}s"
  if [ "$label" = read ] && [ "$region" != "$last" ]; then
    echo "$(date +%T) >>> reads now answered by $region (was ${last:-nothing})"
    last=$region
  fi
}

while true; do
  probe read 302 "$API/$CODE"
  if [ -n "${TOKEN:-}" ]; then
    probe write 201 -X POST "$API/api/urls" -H "authorization: Bearer $TOKEN" \
      -H 'content-type: application/json' -d '{"url":"https://example.org/drill"}'
  fi
  sleep 2
done
```


### 4.5 Test

#### `test/app.test.js`

```javascript
// Starts two local API instances ("us" and "in") and drives them through the Worker's routing code.
import { test, before, after } from 'node:test';
import assert from 'node:assert/strict';
import { spawn, execFileSync } from 'node:child_process';
import { rmSync } from 'node:fs';
import { setTimeout as sleep } from 'node:timers/promises';
import worker from '../edge/worker.js';

const shared = {
  ...process.env,
  TURSO_DATABASE_URL: 'file:test.db', TURSO_AUTH_TOKEN: '', TURSO_REPLICA_PATH: '',
  BASE_URL: 'https://api.multicluster.uk', ORIGIN_SECRET: 'test-secret',
  JWT_SECRET: 'test-jwt-secret-that-is-long-enough-123',
};
const env = { ORIGIN_US: 'http://localhost:3101', ORIGIN_IN: 'http://localhost:3102', ORIGIN_SECRET: 'test-secret' };
let servers = {};

const start = (region, port) => spawn('node', ['src/server.js'], {
  env: { ...shared, APP_REGION: region, PORT: String(port) }, stdio: 'inherit',
});

before(async () => {
  rmSync('test.db', { force: true });
  execFileSync('node', ['scripts/migrate.js'], { env: shared });
  servers = { us: start('us', 3101), in: start('in', 3102) };
  for (const origin of [env.ORIGIN_US, env.ORIGIN_IN]) {
    for (let i = 0; i < 50; i++) {
      try { await fetch(`${origin}/health`); break; } catch { await sleep(100); }
    }
  }
});
after(() => Object.values(servers).forEach((s) => s.kill()));

async function call(continent, path, { method = 'GET', token, body } = {}) {
  const request = new Request(`https://api.multicluster.uk${path}`, {
    method,
    headers: {
      ...(body && { 'content-type': 'application/json' }),
      ...(token && { authorization: `Bearer ${token}` }),
    },
    body: body && JSON.stringify(body),
  });
  Object.defineProperty(request, 'cf', { value: { continent } });
  // Node needs duplex for streamed request bodies; the Workers runtime does not.
  const realFetch = globalThis.fetch;
  globalThis.fetch = (url, init) => realFetch(url, { ...init, duplex: 'half' });
  try {
    return await worker.fetch(request, env);
  } finally {
    globalThis.fetch = realFetch;
  }
}

test('auth, shorten, geo routing and failover', async () => {
  const account = { email: 'me@example.com', password: 'correct-horse-battery' };
  const signup = await call('AS', '/api/auth/signup', { method: 'POST', body: account });
  assert.equal(signup.status, 201);
  assert.equal(signup.headers.get('x-served-region'), 'in');

  const login = await call('NA', '/api/auth/login', { method: 'POST', body: account });
  assert.equal(login.headers.get('x-served-region'), 'us');
  const { token } = await login.json();

  const bad = await call('NA', '/api/auth/login', { method: 'POST', body: { ...account, password: 'wrong-password' } });
  assert.equal(bad.status, 401);
  assert.equal((await call('AS', '/api/urls')).status, 401);
  assert.equal((await call('AS', '/api/urls', { token: `${token}x` })).status, 401);

  const created = await call('AS', '/api/urls', { method: 'POST', token, body: { url: 'https://example.org/page' } });
  assert.equal(created.status, 201);
  const { code } = await created.json();

  const hop = await call('EU', `/${code}`);
  assert.equal(hop.status, 302);
  assert.equal(hop.headers.get('location'), 'https://example.org/page');
  assert.equal(hop.headers.get('x-served-region'), 'us');

  const list = await (await call('AS', '/api/urls', { token })).json();
  assert.equal(list.length, 1);

  assert.equal((await fetch(`${env.ORIGIN_US}/${code}`)).status, 403); // bypassing the Worker

  servers.in.kill(); // India goes down while the Worker still believes it is healthy
  await sleep(300);
  const read = await call('AS', `/${code}`);
  assert.equal(read.status, 302);
  assert.equal(read.headers.get('x-served-region'), 'us');
  const write = await call('AS', '/api/urls', { method: 'POST', token, body: { url: 'https://example.org/2' } });
  assert.equal(write.status, 201);
  assert.equal(write.headers.get('x-served-region'), 'us');
});
```


---

## 5. Which script, in which phase

| Phase | Script | Runs on | Console path | Quick setup path |
|---|---|---|---|---|
| Local test | `local/client.sh` | Inside a client container | Yes | Yes |
| Local drill | `local/failover-test.sh` | Your computer | Yes | Yes |
| Build the image | `deploy/setup-image.sh` | Builder Droplet, once per release | **Required** | **Required** |
| Startup scripts | `deploy/make-user-data.sh` | Your computer | **Required** | **Required** |
| Pools, load balancers, firewalls | `deploy/create-region.sh` | Your computer | **Don't run it** | Instead of the console steps |
| Monitoring | `deploy/monitoring.sh` | Your computer | Optional | Optional |
| Production drill | `deploy/failover-watch.sh` | Your computer, in India | Yes | Yes |

**Do I need `create-region.sh` if I use the console?** No. It creates the same load balancer, firewall and pool that you click together in 8.6 to 8.8. Running it as well would create a second, paid set.

**Do I need `monitoring.sh`?** No, but you can use it even if you built everything in the console. It only needs the URLs to work and the Droplets to be tagged `urlshort-us` and `urlshort-in`. Create monitoring **once**, either by clicking (9.1) or with the script (9.2). Both would give you duplicate alerts.

`ecosystem.config.cjs` is not a shell script; PM2 reads it. The `user-data-*.sh` files are generated, and each Droplet runs its own on first boot.

---

## 6. Local setup with Docker Compose

### 6.1 Install and test

```bash
npm install             # also creates package-lock.json
npm test                # auth, shortening, geo routing, failover
chmod +x deploy/*.sh local/*.sh
```

Continue only when the test passes.

### 6.2 Create a test database on Turso

Turso setup is explained in [step 8.2](#82-create-the-turso-primary-us-east). For local runs, use a separate database so test users don't reach production:

```bash
turso group create urlshort --location aws-us-east-1   # skip if you already have the group
turso db create urlshort-local --group urlshort
turso db show urlshort-local --url
turso db tokens create urlshort-local
cp .env.example .env     # put the libsql:// URL and token in it
```

A `file:` URL won't work with Compose, because the replicas need a server to sync from.

### 6.3 How local maps to production

| Production | Local |
|---|---|
| Cloudflare Worker | `edge`, running your `edge/worker.js` through `edge/worker-local.js` |
| Continent from Cloudflare | The client's network: `172.30.1.x` counts as Asia |
| NYC1 and BLR1 load balancers | `lb-us` and `lb-in` (Nginx) |
| 2 Droplets per region | 2 containers per region, each with PM2 and its own replica |
| Uptime checks | `monitor` |
| Turso primary | The same Turso Cloud |

### 6.4 Start and use it

```bash
docker compose up -d --build
docker compose ps
docker compose exec client-world sh /client.sh   # expect: us
docker compose exec client-asia  sh /client.sh   # expect: in
docker compose logs -f edge                      # every routing decision
```

### 6.5 Check isolation and replicas

```bash
docker compose exec client-asia wget -qO- -T 3 http://lb-in/health   # must fail: clients only reach the edge
docker compose exec api-us node -e "require('dns').lookup('api-in', e => console.log(e ? 'isolated' : 'reachable'))"
docker compose exec api-us ls -lh /data          # this container's replica
docker compose exec api-in ls -lh /data
```

Stop everything with `docker compose down`.

---

## 7. Failover drills with Docker

Start the stack:

```bash
docker compose up -d --build --wait api-us api-in lb-us lb-in edge client-asia client-world monitor
```

Keep this open in a second terminal:

```bash
docker compose logs -f monitor edge
```

| # | Simulates | Break it | Expected from `client-asia` | Restore |
|---|---|---|---|---|
| D1 | India app crashes | `docker compose stop api-in` | `us` | `docker compose up -d --wait api-in` |
| D2 | India stops answering (hangs) | `docker compose pause lb-in` | `us`, first request slower | `docker compose unpause lb-in` |
| D3 | One India server dies | `docker stop "$(docker compose ps -q api-in \| head -n 1)"` | still `in` | `docker compose up -d --wait api-in` |
| D4 | Both regions down | `docker compose stop api-us api-in` | `502` / signup failed | `docker compose up -d --wait api-us api-in` |

For each drill:

```bash
docker compose exec client-asia sh /client.sh     # before: in
# run the "Break it" command
docker compose exec client-asia sh /client.sh     # may fail once
sleep 11
docker compose exec client-asia sh /client.sh     # compare with the table
# run the "Restore" command, wait 20 s, run the client again: in
```

D1 is automated:

```bash
local/failover-test.sh
```

**D5, India down and primary unreachable:** see below. Reads should keep working from the US replica while signup and create fail.

**Tested so far:** the D1 sequence passed with a stand-in for Docker. D2 to D4 and the `/etc/hosts` method in D5 have not been run, so treat their "expected" column as a prediction to check.

### Expected output of the automated drill

```text
PASS  normal: Asia is served by in
PASS  normal: world is served by us
--- stopping the India region
PASS  India down: Asia is served by us
PASS  India down: world still on us
--- starting the India region
PASS  recovered: Asia is back on in
```

In a second terminal, `docker compose logs -f monitor edge` shows India going `DOWN`, `failover` lines from the Worker, then `UP`.

### D5: India down and primary unreachable

Create a link first and keep its code. To cut the US containers off from Turso without touching your database, point the name at a dead address inside them:

```bash
docker compose exec client-world sh /client.sh        # note the code=... value
sleep 11                                              # let every replica sync
docker compose stop api-in
HOST=<your-db>.turso.io                               # without libsql://
for c in $(docker compose ps -q api-us); do
  docker exec -u root $c sh -c "echo '127.0.0.1 $HOST' >> /etc/hosts"
  docker exec $c pm2 reload urlshort                  # drop open connections
done
docker compose exec client-world wget -S -qO- http://edge:8787/health
printf 'GET /<code> HTTP/1.1\r\nHost: edge\r\nConnection: close\r\n\r\n' |
  docker compose exec -T client-world sh -c '(cat; sleep 2) | nc edge 8787'   # expect 302, x-served-region: us
docker compose up -d --force-recreate api-us api-in   # undo
```

Expected: the redirect still works, signup and create fail, and the logs show `primary unreachable, serving the old replica`. The behavior was verified with a local database server; this `/etc/hosts` method itself was not run.

---

## 8. Production deployment

### 8.1 Push to GitHub

Create an empty **private** repository first.

```bash
git init
git add .
git status        # must NOT list .env, deploy/deploy.env, user-data-*.sh or certs/
git commit -m "URL shortener"
git branch -M main
git remote add origin git@github.com:<you>/url-shortener.git
git push -u origin main
```

`package-lock.json` must be committed, because `npm ci` needs it.

### 8.2 Create the Turso primary (US East)

```bash
turso group create urlshort --location aws-us-east-1
turso db create urlshort --group urlshort
turso db show urlshort --url        # TURSO_DATABASE_URL
turso db tokens create urlshort     # TURSO_AUTH_TOKEN
```

If you already have a group in US East, use it. `turso db locations` lists valid location codes.

Put the production URL and token in `.env`, run `npm run migrate`, then switch `.env` back to the local database.

### 8.3 How the read replicas are created

No Turso command creates them. Each app process does:

1. The startup script sets `TURSO_REPLICA_PATH=file:/var/lib/urlshort/replica.db`.
2. `src/db.js` opens that file with `syncUrl` pointing to the primary, which copies the database down.
3. It refreshes every 10 seconds.

With 2 Droplets per pool you have 4 copies, and every autoscaled Droplet makes its own. They don't appear as separate databases in Turso. Check one with `ls -lh /var/lib/urlshort/`.

These are Turso **embedded replicas**. Turso's docs say they are fully supported in production, and recommend the newer Turso Sync for new projects. Moving to it would change `src/db.js`.

### Before you open the console

| Task | Where |
|---|---|
| Push the code to a private GitHub repository | Your computer |
| Create the Turso primary in `aws-us-east-1` and run `npm run migrate` | Your computer |
| Run `deploy/make-user-data.sh` | Your computer. It only writes two text files that you paste into the console |
| Check whether `api.multicluster.uk` is already in use (for example by another API) | Cloudflare DNS |

Order matters: **builder > snapshot > certificate > startup scripts > pools > load balancers > firewalls > DNS > Worker**.

#### SSH key

**Settings > Security > SSH keys > Add SSH Key**. Paste the output of `cat ~/.ssh/id_ed25519.pub`.

### 8.4 Builder Droplet and image

1. **Create > Droplets**.
2. Region **New York**, datacenter **NYC1**.
3. Image **Ubuntu 24.04 LTS**.
4. Size **Basic**, 1 vCPU / 1 GB.
5. Authentication: your SSH key.
6. Hostname `urlshort-builder`, then **Create Droplet**.

Then from your terminal:

```bash
ssh root@<IP>
ssh-keygen -t ed25519 -N '' -f /root/.ssh/deploy_key
cat /root/.ssh/deploy_key.pub      # add in GitHub: repo > Settings > Deploy keys (read only)
GIT_SSH_COMMAND='ssh -i /root/.ssh/deploy_key -o StrictHostKeyChecking=accept-new' \
  git clone --depth 1 git@github.com:<you>/url-shortener.git /opt/urlshort
rm /root/.ssh/deploy_key /root/.ssh/deploy_key.pub
bash /opt/urlshort/deploy/setup-image.sh
exit
```

Delete the deploy key in GitHub.

#### Snapshot

1. Open the Droplet and switch it **off**.
2. **Backups & Snapshots** (or **Snapshots**) tab: name it `urlshort-v1`, **Take Snapshot**.
3. Open the Droplet snapshots list, **More > Add to Region > BLR1**.
4. When the copy finishes, destroy the builder. Keep the snapshot.

### 8.5 TLS certificate

In Cloudflare: **SSL/TLS > Origin Server > Create Certificate** for `multicluster.uk` and `*.multicluster.uk`. Keep the certificate, the private key and the [Origin CA root certificate](https://developers.cloudflare.com/ssl/origin-configuration/origin-ca/) ready for step 8.7. Then set **SSL/TLS > Overview** to **Full (strict)**, after checking your other sites on this domain.

#### Startup scripts

```bash
cp deploy/deploy.env.example deploy/deploy.env
openssl rand -hex 32    # JWT_SECRET
openssl rand -hex 32    # ORIGIN_SECRET
# fill in deploy/deploy.env, then:
deploy/make-user-data.sh
```

This writes `deploy/user-data-us.sh` and `deploy/user-data-in.sh`. They contain secrets and are git-ignored. Both regions must use the same `JWT_SECRET`, or a token from one region fails in the other.

### 8.6 Autoscale pools (do this twice)

1. **Droplets > Autoscale Pools** tab > **Create an Autoscale Pool**.
2. Fill in:

| Field | US pool | India pool |
|---|---|---|
| Pool type | Autoscale | Autoscale |
| Minimum / maximum | 2 / 5 | 2 / 5 |
| Target utilization | CPU 60% | CPU 60% |
| Cooldown | 5 minutes | 5 minutes |
| Datacenter region | NYC1 | BLR1 |
| VPC network | default for NYC1 | default for BLR1 |
| Image | snapshot `urlshort-v1` | snapshot `urlshort-v1` |
| Size | Basic 1 vCPU / 1 GB | same |
| SSH keys | yours | yours |
| Startup scripts | all of `deploy/user-data-us.sh` | all of `deploy/user-data-in.sh` |
| Name | `urlshort-us` | `urlshort-in` |
| Tags | `urlshort-us` | `urlshort-in` |

3. **Create Autoscale Pool** and wait for 2 Droplets in each.

Check one Droplet before going on:

```bash
ssh root@<droplet-ip>
pm2 status                                  # urlshort online
curl -s localhost:3000/health               # {"ok":true,"region":"us"}
curl -s localhost:3000/health/db
tail -n 30 /var/log/cloud-init-output.log   # if something is missing
```

### 8.7 Load balancers (do this twice)

1. **Networking > Load Balancers > Create Load Balancer**.
2. Type **Regional**; datacenter **NYC1** (then **BLR1**). Don't add more datacenters.
3. Traffic **HTTP**, visibility **External**.
4. Name `urlshort-us` (then `urlshort-in`), then **Create Load Balancer**.
5. On its page, add Droplets: search for the **tag** and select it, not individual Droplets. That way new autoscaled Droplets join by themselves.
6. **Settings > Forwarding rules**:

| From | To |
|---|---|
| HTTPS 443 | HTTP 3000 |

   For the certificate choose **New certificate > your own**: paste the certificate, private key and certificate chain (the root certificate). Remove the HTTP 80 rule.

7. **Settings > Health checks**:

| Field | Value |
|---|---|
| Protocol | HTTP |
| Port | 3000 |
| Path | `/health` |
| Check interval | 10 s |
| Response timeout | 5 s |
| Healthy / unhealthy threshold | 3 / 3 |

Write down each load balancer's IP.

### 8.8 Firewalls (do this twice)

**Networking > Firewalls > Create Firewall**, named like the pool.

| Direction | Type | Port | Source |
|---|---|---|---|
| Inbound | SSH | 22 | your IP only |
| Inbound | Custom TCP | 3000 | this region's load balancer |
| Outbound | keep the defaults | all | all |

Under **Apply to Droplets**, enter the tag. The load balancer's backends should turn **healthy**.

### 8.9 Quick setup with the command line (instead of 8.6 to 8.8)

**Skip this if you created the pools, load balancers and firewalls in the console.**

Sign in and get your SSH key ID:

```bash
doctl auth init
doctl compute ssh-key list
export SSH_KEY_ID=<id>
```

Then get the image ID. **If `urlshort-v1` already exists** (made in 8.4), run only this:

```bash
doctl compute image list-user            # snapshot ID
export IMAGE_ID=<snapshot-id>
```

**If there is no snapshot yet**, build it from the command line instead of 8.4:

```bash
doctl compute droplet create urlshort-builder --image ubuntu-24-04-x64 \
  --size s-1vcpu-1gb --region nyc1 --ssh-keys $SSH_KEY_ID --wait
doctl compute droplet list               # builder ID and IP
# clone and run the setup script as in 8.4, then:
doctl compute droplet-action power-off <BUILDER_ID> --wait
doctl compute droplet-action snapshot <BUILDER_ID> --snapshot-name urlshort-v1 --wait
doctl compute image list-user            # snapshot ID
export IMAGE_ID=<snapshot-id>
doctl compute image-action transfer $IMAGE_ID --region blr1 --wait
doctl compute droplet delete <BUILDER_ID>
```

Certificate: if you already uploaded it in the console, run `doctl compute certificate list` and `export CERT_ID=<id>`. Otherwise:

Save the three files in `certs/` (git-ignored):

```bash
doctl compute certificate create --name urlshort-origin --type custom \
  --leaf-certificate-path certs/origin.pem --private-key-path certs/origin.key \
  --certificate-chain-path certs/ca.pem
export CERT_ID=<certificate-id>
```

Then create both regions:

```bash
export MY_IP=$(curl -4 -s https://ifconfig.me)
deploy/create-region.sh us nyc1
deploy/create-region.sh in blr1
doctl compute load-balancer list         # IPs for DNS
```

### 8.10 DNS records

| Type | Name | Content | Proxy status |
|---|---|---|---|
| A | `origin-us` | NYC1 load balancer IP | Proxied |
| A | `origin-in` | BLR1 load balancer IP | Proxied |

Do **not** add `api`. Wrangler creates it, and the deploy fails if it already exists.

### 8.11 Deploy the Worker

```bash
cd edge
npm init -y
npm install --save-dev wrangler
npx wrangler login      # pick the account that owns multicluster.uk
npx wrangler deploy
npx wrangler secret put ORIGIN_SECRET    # the value from deploy/deploy.env
cd ..
```

Until the secret is set, the API answers `403`. Never put it in `wrangler.jsonc`. A Custom Domain Worker can `fetch` other hostnames in the same zone, which is how it reaches `origin-us` and `origin-in`.

### 8.12 Verify

```bash
API=https://api.multicluster.uk
curl -i $API/health
curl -i -X POST $API/api/auth/signup -H 'content-type: application/json' \
  -d '{"email":"me@multicluster.uk","password":"correct-horse-battery"}'
TOKEN=<token from the response>
curl -X POST $API/api/urls -H "authorization: Bearer $TOKEN" \
  -H 'content-type: application/json' -d '{"url":"https://example.org/hello"}'
curl -i $API/<code>
curl -i https://origin-us.multicluster.uk/<code>     # 403: the Worker can't be bypassed this way
```

`x-served-region` is `in` from Asia and `us` elsewhere. To check which you should get, open `https://multicluster.uk/cdn-cgi/trace` and read `loc`.

---

## 9. Monitoring

Four things, all built in or a few lines:

| Question | Tool |
|---|---|
| Is the API up? | DigitalOcean uptime check on `api.multicluster.uk/health` |
| Which region is down? | Uptime checks on `origin-us` and `origin-in` `/health` |
| Can a region write? | Uptime checks on each origin's `/health/db` |
| Are Droplets overloaded? | DigitalOcean alerts on CPU, memory, disk above 80% |

### 9.1 In the console

**Uptime checks:** **Monitoring > Uptime > Create Uptime Check**, type HTTPS, several regions. After creating each, add a **Downtime** alert with your email.

| Check name | URL |
|---|---|
| `api-public` | `https://api.multicluster.uk/health` |
| `origin-us` | `https://origin-us.multicluster.uk/health` |
| `origin-us-db` | `https://origin-us.multicluster.uk/health/db` |
| `origin-in` | `https://origin-in.multicluster.uk/health` |
| `origin-in-db` | `https://origin-in.multicluster.uk/health/db` |

**Resource alerts:** **Monitoring > Resource Alerts > Create Resource Alert** (newer accounts may show **Insights > Alerts**). For each tag, create CPU, memory and disk alerts: above 80% for 5 minutes, sent to your email. DigitalOcean may bill for extra uptime checks.

### 9.2 Quick setup with `monitoring.sh` (instead of 9.1)

```bash
doctl auth init
ALERT_EMAIL=you@example.com deploy/monitoring.sh
```

It creates 5 uptime checks with downtime alerts and 6 Droplet alerts. Run it once, after DNS and the Worker are live. It works on infrastructure made either way.

### 9.3 Using it

Point the `/health/db` checks at the `origin-*` hostnames, not `api.`: through the Worker, a `503` would count as a region failure.

### Where to look

| What | Where |
|---|---|
| Failovers and origin errors | Cloudflare **Workers & Pages > url-shortener-router > Logs**, or `npx wrangler tail`. Search `failover` |
| CPU, memory, Droplet count | DigitalOcean autoscale pool and load balancer graphs |
| App logs | `pm2 logs urlshort`, `pm2 monit` on a Droplet |
| Reads, writes, syncs | Turso dashboard usage page |

### A terminal view from your laptop

```bash
US_URL=https://origin-us.multicluster.uk IN_URL=https://origin-in.multicluster.uk node local/monitor.js
```

It prints a line only when a state changes.

---

## 10. Failover drills in production

### Setup

Run drills at a quiet time, ideally before real users arrive. Run the watcher **from India**, so you start on `in`:

```bash
# create a link first and note its code
TOKEN=<your login token> deploy/failover-watch.sh <code>
```

Leave `TOKEN` out to test reads only. Writes create real links. Press `Ctrl+C` for the totals. In another terminal: `cd edge && npx wrangler tail`.

The script is in [section 4](#4-project-files).

It needs curl 7.84 or newer (`curl --version`). It was run against the local setup, where it showed `in > us > in`.

Expected output shape:

```text
10:29:22 >>> reads now answered by [in] (was nothing)
10:29:28 >>> reads now answered by [us] (was [in])
10:29:48 >>> reads now answered by [in] (was [us])
```

These times come from the local setup. Production will be slower, because the load balancer needs 3 failed checks, 10 s apart.

### P1: whole region marked down (safest, start here)

1. **Networking > Load Balancers > urlshort-in > Settings > Health checks > Edit**.
2. Change the path from `/health` to `/nope` and save.
3. Within about a minute the watcher shows `us`; `wrangler tail` shows `failover`.
4. The `origin-in` uptime alert should email you.
5. Change the path back to `/health`. Traffic returns to `in`.

### P2: network cut between load balancer and Droplets

1. **Networking > Firewalls > urlshort-in > Rules**.
2. Delete the inbound **TCP 3000** rule and save.
3. Watch for `us`. Connections already open may last a while.
4. Add the rule back: TCP 3000, source = the BLR1 load balancer.

### P3: the application stops

On **every** BLR1 Droplet (get the IPs from the pool page):

```bash
ssh root@<ip> 'pm2 stop urlshort'     # break
ssh root@<ip> 'pm2 start urlshort'    # restore
```

If the pool scaled up during the drill, the new Droplet starts healthy and India comes back early.

### P4: one Droplet is lost

**Droplets**, destroy one `urlshort-in` Droplet. Reads should stay on `in`, and the pool should create a replacement to get back to 2. A few requests may fail until the load balancer notices.

### P5: India loses the primary (before launch only)

This shows a limit of the design.

1. In the `urlshort-in` firewall, delete the outbound **TCP** rule.
2. `origin-in/health` should stay `200` while `origin-in/health/db` fails.
3. Redirects should keep coming from `in`, using its replica.
4. **Writes from Asia are likely to fail or hang**, because the Worker routes by `/health`, which only checks reads.
5. Restore the rule: outbound TCP, all ports, all destinations.

I have not run this one. To close the gap, the Worker would have to send writes to a region only when its `/health/db` passes.

### Record the results

| Drill | Seconds until `us` | Failed reads | Failed writes | Seconds to return to `in` | Alert email? |
|---|---|---|---|---|---|
| P1 | | | | | |
| P2 | | | | | |
| P3 | | | | | |
| P4 | | | | | |
| P5 | | | | | |

The US region can be drilled the same way, but you need a client outside Asia to see the switch.

---

## 11. Shell scripts and syntax explained

### 11.1 Syntax you will see everywhere

| Syntax | Meaning |
|---|---|
| `#!/bin/sh`, `#!/usr/bin/env bash` | Which program runs the file. `sh` is minimal; `bash` has extras |
| `NAME=value` | Set a variable. No spaces around `=` |
| `"$NAME"` | Use it. Quotes keep spaces from splitting it |
| `${NAME:-default}` | Use `default` if unset or empty |
| `${NAME:?message}` | Stop with `message` if unset or empty |
| `$(command)` | Replace with the command's output |
| `$1`, `$2` | First and second argument of a script or function |
| `name() { ...; }` | Define a function; call it as `name arg1 arg2` |
| `a && b`, `a \|\| b` | Run `b` if `a` succeeds / fails |
| `a \| b` | Send the output of `a` into `b` |
| `> file`, `2> file` | Save normal output / error output to a file |
| `2>&1` | Send errors to the same place as normal output |
| `>/dev/null` | Throw the output away |
| `\` at line end | The command continues on the next line |
| `# text` | Comment |

Every command returns an **exit code**: `0` is success, anything else is failure. `&&`, `||`, `if` and `set -e` all use it.

### 11.2 `local/client.sh`

#### Header

```sh
#!/bin/sh
# Signs up, creates a short link, lists it and opens it, all through the edge.
```

- `#!/bin/sh`: run this file with `sh`, a small shell that the `busybox` container has.
- `#`: a comment. The shell ignores it.

#### Settings

```sh
HOST=${EDGE_HOST:-edge}
PORT=${EDGE_PORT:-8787}
BASE="http://$HOST:$PORT"
JSON='Content-Type: application/json'
BODY="{\"email\":\"user$(date +%s)$$@test.local\",\"password\":\"password123\"}"
```

- `HOST=...`: use `EDGE_HOST` if it is set, otherwise `edge`.
- `PORT=...`: the same idea, with `8787` as the default.
- `BASE=...`: joins them into `http://edge:8787`. Double quotes fill in variables.
- `JSON=...`: a header telling the server the body is JSON. Single quotes keep text exactly as written.
- `BODY=...`: the signup data.
  - `\"` is a literal quote inside a double-quoted string.
  - `$(date +%s)` is the current time in seconds.
  - `$$` is the script's process ID.
  - The result looks like `{"email":"user1798434000123@test.local","password":"password123"}`.

#### The `region` function

```sh
# wget -S prints the response headers, which show the region that answered
region() { sed -n 's/.*x-served-region: *\([a-z]*\).*/\1/p' /tmp/headers | head -n 1; }
```

It reads the saved response headers and prints only the region name. Nothing runs until something calls `region`.

If `/tmp/headers` contains:

```text
  HTTP/1.1 201 Created
  content-type: application/json; charset=utf-8
  x-served-region: in
```

the function prints `in`.

| Piece | Meaning |
|---|---|
| `region() { ...; }` | Defines a function named `region` |
| `sed` | A tool that reads text line by line and edits it |
| `-n` | Print nothing unless told to |
| `'...'` | Single quotes, so the shell leaves the pattern alone |
| `s/A/B/p` | Replace `A` with `B`, and print the line if it matched |
| `.*` | Any characters: whatever comes before the header name |
| `x-served-region:` | This exact text |
| ` *` (space, star) | Zero or more spaces |
| `\(` `\)` | Remember what matches in between |
| `[a-z]*` | A run of lowercase letters: `in` or `us` |
| `.*` | Anything left on the line |
| `\1` | The replacement: only the remembered part |
| `/tmp/headers` | The file to read |
| `\| head -n 1` | Keep only the first match |

So the whole line `  x-served-region: in` is replaced by `in`. Other lines don't match and are not printed.

#### Sign up

```sh
REPLY=$(wget -q -S -O - --header "$JSON" --post-data "$BODY" "$BASE/api/auth/signup" 2>/tmp/headers)
TOKEN=$(echo "$REPLY" | sed -n 's/.*"token":"\([^"]*\)".*/\1/p')
[ -n "$TOKEN" ] || { echo "signup failed"; cat /tmp/headers; exit 1; }
echo "signup      -> $(region)"
```

- Line 1: sends the signup request.
  - `wget`: downloads from a URL.
  - `-q`: no progress messages.
  - `-S`: show the server's response headers.
  - `-O -`: write the reply to the screen instead of a file.
  - `--header`: add a request header.
  - `--post-data`: send this body, which makes it a `POST`.
  - `2>/tmp/headers`: save error output, where the headers go, into a file.
  - `REPLY=$(...)`: store the reply body, for example `{"token":"eyJ..."}`.
- Line 2: takes the token out of the reply. `[^"]*` means "every character up to the next quote".
- Line 3: `[ -n "$TOKEN" ]` asks "is the token non-empty?". `||` means "if not". Then it prints a message and the headers, and `exit 1` stops with a failure.
- Line 4: prints the region that answered.

#### Create a link

```sh
REPLY=$(wget -q -S -O - --header "$JSON" --header "Authorization: Bearer $TOKEN" \
  --post-data '{"url":"https://example.com/hello"}' "$BASE/api/urls" 2>/tmp/headers)
CODE=$(echo "$REPLY" | sed -n 's/.*"code":"\([^"]*\)".*/\1/p')
[ -n "$CODE" ] || { echo "create failed"; cat /tmp/headers; exit 1; }
echo "create link -> $(region)   code=$CODE"
```

- Lines 1 and 2 are one command; `\` continues it. The `Authorization` header proves you are logged in.
- Line 3: takes the short `code` out of the reply.
- Line 4: stops if there is no code.
- Line 5: prints the region and the code. `/tmp/headers` was overwritten, so `region` shows this request.

#### List links

```sh
wget -q -S -O /dev/null --header "Authorization: Bearer $TOKEN" "$BASE/api/urls" 2>/tmp/headers
echo "list links  -> $(region)"
```

- There is no `--post-data`, so this is a `GET`.
- `-O /dev/null`: throw the reply away. Only the headers matter here.

#### Open the short link

```sh
# nc shows the raw redirect; wget would follow it out to the internet
# The sleep keeps nc's sending side open until the answer arrives.
(printf 'GET /%s HTTP/1.1\r\nHost: edge\r\nConnection: close\r\n\r\n' "$CODE"; sleep 2) \
  | nc "$HOST" "$PORT" | grep -iE '^(HTTP|location|x-served-region)'
```

- `printf`: writes an HTTP request by hand. `%s` becomes the code, `\r\n` ends a line, and the empty line ends the request.
- `sleep 2`: waits, so the input stays open while the answer comes back.
- `( ...; ... )`: runs both as one group, whose output goes down the pipe.
- `nc "$HOST" "$PORT"`: opens a network connection, sends what it receives, and prints the reply.
- `grep -iE`: keeps only matching lines. `-i` ignores upper and lower case, `-E` enables `(a|b|c)`.
- `^`: the line must start with one of these.

### 11.3 `local/failover-test.sh`

#### Header and settings

```bash
#!/usr/bin/env bash
# Takes the India region down and proves Asian users are served by the US. Run from the project folder.
set -uo pipefail
fail=0
```

- `#!/usr/bin/env bash`: run with `bash`, wherever it is installed.
- `set -u`: stop if an undefined variable is used.
- `set -o pipefail`: a pipeline counts as failed if any command in it fails.
- `fail=0`: no failures yet.

#### The `client` function

```bash
client() { docker compose exec -T "$1" sh /client.sh 2>&1; }
```

- `client client-asia` runs `client.sh` inside the `client-asia` container.
- `$1`: the first argument, here the container name.
- `exec`: run a command in a running container.
- `-T`: no interactive terminal, so the output can be captured.
- `2>&1`: include error messages in the output.

#### The `expect` function

```bash
expect() { # expect <label> <client> <region>
  local out; out=$(client "$2")
  if [ "$(grep -cE "(-> |x-served-region: )$3" <<<"$out")" -ge 4 ]; then
    echo "PASS  $1"
  else
    echo "FAIL  $1"; echo "$out"; fail=1
  fi
}
```

- `$1` is the label, `$2` the container, `$3` the expected region.
- `local out`: a variable that exists only inside this function.
- `out=$(client "$2")`: run the client and keep all its output.
- `grep -cE "..."`: **count** the lines that match.
- `(-> |x-served-region: )$3`: either `-> in` or `x-served-region: in`, when `$3` is `in`.
- `<<<"$out"`: give the text to `grep` as input.
- `-ge 4`: at least 4. A good run has four such lines: signup, create, list and redirect.
- `then` / `else` / `fi`: print `PASS`, or print `FAIL` with the output and set `fail=1`.

#### Before breaking anything

```bash
expect "normal: Asia is served by in"      client-asia  in
expect "normal: world is served by us"     client-world us
```

Asian users should reach India, and others the US.

#### Take India down

```bash
echo "--- stopping the India region"
docker compose stop api-in
client client-asia >/dev/null   # the first write may fail while the edge notices
sleep 11
expect "India down: Asia is served by us"  client-asia  us
expect "India down: world still on us"     client-world us
```

- `echo`: print a heading.
- `stop api-in`: stop both India app containers.
- `client client-asia >/dev/null`: one run to make the edge notice. Its output is discarded.
- `sleep 11`: the edge remembers health for 10 seconds, so wait a bit longer.
- Both clients should now be answered by `us`.

#### Bring India back

```bash
echo "--- starting the India region"
docker compose up -d --wait api-in
sleep 16                        # Nginx DNS refresh + the edge's 10 s health cache
expect "recovered: Asia is back on in"     client-asia  in

exit $fail
```

- `up -d`: start in the background.
- `--wait`: continue only when the containers are healthy.
- `sleep 16`: time for Nginx to find the containers and for the edge to check India again.
- `exit $fail`: `0` means all passed, `1` means something failed.

### 11.4 `setup-image.sh` and `make-user-data.sh` (needed on both paths)

**`deploy/setup-image.sh`** prepares the builder before the snapshot:

| Code | What it does |
|---|---|
| `cloud-init status --wait \|\| [ $? -eq 2 ]` | Wait for first-boot setup. `$?` is the last exit code; `2` means "finished with warnings" |
| `curl -fsSL URL \| bash -` | Download an installer and run it. `-f` fail on HTTP errors, `-sS` quiet but show errors, `-L` follow redirects |
| `npm ci --omit=dev` | Install exactly what `package-lock.json` lists, without dev tools |
| `pm2 startup systemd` | Start PM2 at boot |
| `cloud-init clean` | Make Droplets from the snapshot run their own startup script |

**`deploy/make-user-data.sh`** writes the startup scripts:

| Code | What it does |
|---|---|
| `cd "$(dirname "$0")"` | Go to the folder containing this script (`$0`) |
| `set -a; source deploy.env; set +a` | Load `deploy.env` and export every variable in it |
| `cat > file <<EOT ... EOT` | A "here document": write the lines up to `EOT` into the file, filling in variables |
| `<<'ENV' ... ENV` | Quoted marker: written literally when the Droplet runs it |
| `umask 077`, `chmod 600` | Only root can read the secrets |

### 11.5 `deploy/create-region.sh` (quick setup only)

`deploy/create-region.sh us nyc1` sets `$1` to `us` and `$2` to `nyc1`.

| Code | What it does |
|---|---|
| `set -euo pipefail` | Stop on any error or undefined variable, including a missing argument |
| `NAME=$1; REGION=$2; TAG="urlshort-$NAME"` | `;` puts several commands on one line. `TAG` becomes `urlshort-us` |
| `doctl compute tag create "$TAG"` | Creates the tag that ties pool, load balancer and firewall together |
| `LB_ID=$(doctl ... --format ID --no-header)` | Creates the load balancer and keeps only its ID |
| `--tag-name "$TAG"` | Every Droplet with this tag becomes a backend |
| `--forwarding-rules "...443...3000..."` | HTTPS in, HTTP to the app, using `$CERT_ID` |
| `--health-check "..."` | `/health` every 10 s, 3 results to change state |
| `firewall create ... load_balancer_uid:$LB_ID` | Port 3000 only from that load balancer |
| `address:$MY_IP/32` | SSH only from your IP; `/32` means exactly one address |
| `--outbound-rules` | The Droplets may connect out |
| `droplet-autoscale create` | Creates the pool: 2 to 5 Droplets, CPU target `0.6` (60%), 5 minute cooldown |
| `"$(cat "$(dirname "$0")/user-data-$NAME.sh")"` | `$0` is the script's path and `dirname` its folder; `cat` passes the startup script's text |

If it fails halfway, the resources already created remain. Delete them in the console before running it again.

### 11.6 `deploy/monitoring.sh`

It creates the alerts with `doctl`. **You don't need it if you use step 9.1.** Running it after that, or twice, creates duplicates.

| Code | What it does |
|---|---|
| `set -euo pipefail` | `-e` stop at the first failed command, plus `-u` and `pipefail` |
| `: "${ALERT_EMAIL:?set ALERT_EMAIL}"` | `:` does nothing, but its argument is still expanded, so this stops early if the email is missing |
| `DOMAIN=${DOMAIN:-multicluster.uk}` | Default domain |
| `watch() { ... }` | A function. Inside this script it replaces the system's `watch` command |
| `id=$(doctl ... --format ID --no-header)` | Creates a check and keeps only its ID |
| `--type down_global --period 2m` | Alert when the target is down from all checking regions for 2 minutes |
| `for r in us in; do ... done` | Runs once with `r=us`, once with `r=in`. The second `in` is just a list item |
| `"urlshort-$r"` | Becomes `urlshort-us` or `urlshort-in` |
| Nested `for metric in ...` | 2 regions x 3 metrics = 6 resource alerts |

`ALERT_EMAIL=you@example.com deploy/monitoring.sh` sets the variable for that one command.

### 11.7 `deploy/failover-watch.sh`

| Code | What it does |
|---|---|
| `CODE=${1:?usage: ...}` | The first argument is required |
| `API=${API:-https://api.multicluster.uk}` | Default address; override it for local testing |
| `trap summary INT TERM` | On `Ctrl+C`, print the totals before quitting |
| `probe() { ... }` | Sends one request and prints status, region and time |
| `shift 2` | Drops the first two arguments, so `"$@"` holds only the `curl` options |
| `read -r status region secs <<<"$(curl ...)"` | Splits `curl`'s one-line result into three variables |
| `curl -w '%{http_code} [%header{x-served-region}] %{time_total}'` | Print only these values |
| `total=$((total + 1))` | Arithmetic |
| `[ "$status" = "$want" ] \|\| failed=...` | Count a failure when the status is not the expected one |
| `while true; do ... done` | Repeat until you stop it |
| `[ -n "${TOKEN:-}" ]` | Test writes only if `TOKEN` is set |

To see each command as a script runs: `bash -x script.sh`. To check syntax without running: `bash -n script.sh`. `-x` output can contain secrets.

---

## 12. Scaling

| Step | When | How |
|---|---|---|
| Automatic: more Droplets | CPU above 60% | The pool adds up to 5 per region |
| Raise the ceiling | A pool sits at 5 | Raise the maximum |
| Bigger Droplets | Memory pressure, or CPU spikes faster than new Droplets boot | Choose a larger size in the pool; PM2 `max` starts one process per vCPU |
| Protect the primary | Abuse or signup floods | Cloudflare rate limiting rule on paths starting `/api/auth/` |
| Fewer replica reads | Very popular links | Cache the redirect in the Worker (delays deletes and changes) |
| Lower write latency in India | Writes from BLR1 feel slow | Writes must still cross to Virginia. Moving the primary only moves the cost to US users |
| Another region | Users far from both | New pool and load balancer, an `ORIGIN_*` variable, and a routing rule in the Worker |

Notes:

- **Stateless app:** logins are JWTs and all data is in Turso, so any Droplet can serve any request. The replica file is a disposable copy.
- **Each PM2 process has its own replica.** More vCPUs or Droplets means more sync traffic and disk. Watch Turso's sync usage against your plan.
- **Pagination:** the list is capped at 50. Add a cursor (`WHERE id < ?`) before users need more.
- **CPU-heavy work:** password hashing (`bcryptjs`) is the main CPU cost, so login floods are what will scale your pools. Rate limit first.

---

## 13. Day to day, troubleshooting, teardown

### PM2 (on a Droplet, as root)

```bash
pm2 status
pm2 logs urlshort
pm2 monit
pm2 reload urlshort    # zero-downtime restart with 2+ processes
```

With 1 vCPU there is one process, so a reload is not guaranteed to be seamless; the other Droplet in the pool covers it if the health check notices.

### Release new code

1. Push to GitHub.
2. Repeat 8.4 (or its `doctl` commands in 8.9) and name the snapshot `urlshort-v2`.
3. Edit each pool and select the new image.
4. Destroy old Droplets one at a time, waiting for each replacement to be healthy.

If the schema changed, run `npm run migrate` against production first. To change a setting on a running Droplet, edit `/etc/urlshort.env`, run `pm2 reload urlshort`, and update the pool's startup script too.

### Troubleshooting

| Symptom | Check |
|---|---|
| `403 Forbidden` | Worker secret `ORIGIN_SECRET` differs from the Droplets' |
| `502 Service unavailable` | Both regions failed: `wrangler tail`, then each `origin-*/health` |
| Backends unhealthy | On a Droplet: `cat /var/log/cloud-init-output.log`, `pm2 logs` |
| `522` on an origin hostname | Load balancer IP in DNS, forwarding rule, certificate |
| New Droplets never healthy | They need the primary for their first copy |
| Login works in one region only | `JWT_SECRET` differs between regions |

### Limits

- A deleted or changed row can be read for about 10 s. If the primary is down, replicas stay as old as the outage.
- While the primary is down, an unknown code returns an error instead of `404`, because the app asks the primary.
- Failover is not instant: health results are cached for 10 s in each Worker instance.
- If a region stays up but loses the primary, its writes fail instead of moving to the other region.
- A failed write is never retried, so clients may need to try again.
- No email verification or token revocation yet.

### Teardown

Delete in this order: the Worker (`cd edge && npx wrangler delete`), DNS records, autoscale pools (with their Droplets), load balancers, firewalls, uptime checks and alert policies, snapshot, certificate, then `turso db destroy urlshort`.