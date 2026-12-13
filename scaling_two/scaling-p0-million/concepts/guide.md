# Scaling Concepts, Hands-On: Load Balancers, VPCs, Replication, Sharding & Caching

A visual, runnable companion to the scaling guides. Every concept has: **what it is → a diagram → how it works → something you can run on your laptop with Docker**.

> All demos need only **Docker** (and Python 3 for two small scripts). Nothing here costs money or touches the cloud.
> Diagrams come in two flavours: **Mermaid** (renders on GitHub, GitLab, VS Code with the Mermaid extension, Obsidian, mermaid.live) and **ASCII** (renders anywhere).

## Contents

1. [The big picture](#1-the-big-picture)
2. [Load balancer: how it balances load](#2-load-balancer-how-it-balances-load)
3. [Load balancer vs API gateway](#3-load-balancer-vs-api-gateway)
4. [VPC and subnetting](#4-vpc-and-subnetting)
5. [Read vs write databases and read replicas (WAL sync)](#5-read-vs-write-databases-and-read-replicas), including a line-by-line walkthrough of the replica setup (5.6)
6. [Single database vs sharding](#6-single-database-vs-sharding)
7. [Caching](#7-caching)
8. [Putting it all together](#8-putting-it-all-together)
9. [Cheat sheet and decision order](#9-cheat-sheet-and-decision-order)

---

## 1. The big picture

Every technique in this guide removes one specific bottleneck. Knowing *which bottleneck* you have tells you which tool to reach for.

```mermaid
flowchart LR
    U[Users] --> LB[Load balancer]
    LB --> A1[API server 1]
    LB --> A2[API server 2]
    LB --> A3[API server 3]
    A1 & A2 & A3 --> C[(Cache: Redis)]
    A1 & A2 & A3 -->|writes| P[(Primary DB)]
    A1 & A2 & A3 -->|reads| R[(Read replicas)]
    P -. WAL stream .-> R
```

```
Users ─► Load balancer ─► API servers ─┬─► Cache (Redis)         "avoid asking the DB"
         "spread requests"             ├─► Primary DB  (writes) "one source of truth"
                                       └─► Replicas    (reads)  "spread the reading"
                                           Sharding: "spread the WRITING by splitting the data"
```

| Bottleneck | Symptom | Tool | Section |
|---|---|---|---|
| One app server is at 100% CPU / is a single point of failure | Slow responses, outages | Load balancer + many app servers | 2 |
| Who may talk to whom? | Database exposed to the internet | VPC, subnets, firewalls | 4 |
| Too many **reads** on the database | DB CPU high, read-heavy API | Read replicas | 5 |
| Same data read again and again | Identical queries repeated | Cache | 7 |
| Too many **writes** for one server | Write latency, disk maxed | Sharding | 6 |

---

## 2. Load balancer: how it balances load

### 2.1 What it is

A load balancer (LB) sits in front of several identical servers, gives clients **one address**, and decides **which server handles each request**. It also notices dead servers and stops sending them traffic.

```mermaid
flowchart TB
    C1[Client A] --> LB
    C2[Client B] --> LB
    C3[Client C] --> LB
    LB{{"Load balancer<br/>public IP 203.0.113.10"}}
    LB -->|health OK| S1["Server 1<br/>10.20.0.11"]
    LB -->|health OK| S2["Server 2<br/>10.20.0.12"]
    LB -. "health check failed: no traffic" .-> S3["Server 3<br/>10.20.0.13 (down)"]
```

```
 Client A ─┐                         ┌─► Server 1  ✔ healthy
 Client B ─┼─► [ Load Balancer ] ────┼─► Server 2  ✔ healthy
 Client C ─┘   203.0.113.10          └─✗ Server 3  ✘ failed health check → skipped
```

### 2.2 The three jobs of a load balancer

1. **Distribute** requests using an algorithm (below).
2. **Health-check** servers (e.g. `GET /healthz` every 10 s). Three failures = removed from rotation; three successes = back in.
3. **Terminate TLS** (optional): it decrypts HTTPS once, then forwards plain HTTP over the private network, so your app servers don't each need certificates.

### 2.3 Balancing algorithms

| Algorithm | How it picks | Good for | Watch out for |
|---|---|---|---|
| **Round robin** | 1, 2, 3, 1, 2, 3… | Equal servers, similar requests | Ignores how busy each server really is |
| **Weighted round robin** | Bigger servers get proportionally more | Mixed server sizes, canary releases (give a new version weight 1 of 20) | Weights are static |
| **Least connections** | Server with the fewest open connections | Long or uneven requests (uploads, websockets) | Needs the LB to track connection counts |
| **IP hash / consistent hash** | `hash(client IP or key) → server` | Keeping one client on one server (cache locality, sticky behaviour) | Uneven if a few IPs are very chatty; servers leaving reshuffles clients |
| **Least response time** | Fastest recent responder | Latency-sensitive services | Needs active measurement (commercial LBs, HAProxy, Envoy) |
| **Random (power of two choices)** | Pick two random servers, choose the less loaded | Very large fleets; cheap and surprisingly good | None significant |

```mermaid
sequenceDiagram
    participant C as Clients
    participant LB as Load balancer
    participant S1 as Server 1
    participant S2 as Server 2
    participant S3 as Server 3
    C->>LB: request 1
    LB->>S1: forward
    C->>LB: request 2
    LB->>S2: forward
    C->>LB: request 3
    LB->>S3: forward
    C->>LB: request 4
    LB->>S1: forward (round robin wraps around)
```

### 2.4 Layer 4 vs Layer 7

| | **L4 (transport)** | **L7 (application)** |
|---|---|---|
| Sees | IPs and TCP/UDP ports only | The full HTTP request: URL, headers, cookies |
| Decides by | Connection | Path (`/api/*`), host, header, cookie |
| Speed | Faster, less CPU | Slower, but smarter |
| Can do | Raw TCP balancing (Postgres, Redis, game servers) | Path routing, TLS termination, retries, sticky cookies, redirects |
| Examples | AWS NLB, HAProxy `mode tcp`, DigitalOcean LB (TCP mode) | AWS ALB, Nginx, HAProxy `mode http`, Envoy, DigitalOcean LB (HTTP mode) |

### 2.5 Why stateless servers matter

A load balancer may send your next request to a *different* server. If login state lived in server #1's memory, server #2 wouldn't know you. Two fixes:

- **Sticky sessions**: the LB pins you to one server (cookie or IP hash). It works, but it unbalances load and a dead server loses its users' sessions.
- **Stateless design** (what our Todo API does): the **JWT** carries identity, and any server verifies it with the shared secret. State lives in Postgres/Redis, never in the app server. Now any server can serve any request, so you can add or remove servers freely.

### 2.6 The LB itself must not be a single point of failure

Managed LBs (DigitalOcean, AWS, GCP) are redundant behind the scenes. Self-hosted: run two LBs sharing a **floating/virtual IP** (keepalived/VRRP), or publish several LB IPs in DNS.

### 2.7 Hands-on: build a load balancer with Docker + Nginx

Create a folder `lb-demo/` with two files.

`docker-compose.yml`
```yaml
services:
  api:                          # a tiny web app that answers with its own container hostname
    image: traefik/whoami
  lb:
    image: nginx:alpine
    ports: ["8080:80"]
    volumes: ["./nginx.conf:/etc/nginx/conf.d/default.conf:ro"]
    depends_on: [api]
```
`nginx.conf`
```nginx
upstream api_pool {
    # Docker DNS returns one IP per container of the scaled "api" service; Nginx load-balances across all of them.
    # Round robin is the default. Uncomment ONE of these to change the algorithm:
    # least_conn;
    # ip_hash;
    server api:80 max_fails=2 fail_timeout=10s;
}

server {
    listen 80;
    location / {
        proxy_pass http://api_pool;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```
Run it with **three** API containers:
```bash
docker compose up -d --scale api=3
for i in $(seq 1 9); do curl -s localhost:8080 | grep Hostname; done
```
You'll see three different hostnames, three times each: round robin in action.

**Experiment 1: kill a server.** Requests keep succeeding because Nginx retries the next one and marks the dead one as failed (passive health checking):
```bash
docker stop $(docker compose ps -q api | head -1)
for i in $(seq 1 9); do curl -s localhost:8080 | grep Hostname; done     # only 2 hostnames now, no errors
docker start $(docker ps -aq --filter "status=exited" --filter "name=api")   # bring it back
```
**Experiment 2: change the algorithm.** Uncomment `ip_hash;` in `nginx.conf`, then `docker compose exec lb nginx -s reload`. Now every `curl` from your machine lands on the **same** server (same client IP, same hash).

**Experiment 3: scale up live.**
```bash
docker compose up -d --scale api=5
docker compose exec lb nginx -s reload      # Nginx resolves names at (re)load, so reload to see the new containers
```
> Open-source Nginx only does **passive** health checks (it learns a server is dead when a real request fails). **Active** probing (`GET /healthz` on a timer, like DigitalOcean's LB) needs HAProxy, Envoy, Traefik, or Nginx Plus.

Clean up: `docker compose down`.

---

## 3. Load balancer vs API gateway

They overlap, which is why they're confused, but they answer different questions.

> **Load balancer:** *"Which healthy copy of this service should get the request?"*
> **API gateway:** *"Is this caller allowed to make this request, is it within their limit, and which service does it belong to?"*

```mermaid
flowchart LR
    C[Client] --> CDN["CDN / WAF"]
    CDN --> LB1["Load balancer<br/>public entry, TLS"]
    LB1 --> GW["API gateway<br/>auth, rate limit, routing"]
    GW -->|/users| US[User service]
    GW -->|/todos| TS[Todo service]
    GW -->|/billing| BS[Billing service]
    US --- LB2["internal LB per service"]
    LB2 --> U1[user-1]
    LB2 --> U2[user-2]
```

```
Client ─► CDN/WAF ─► Load balancer ─► API GATEWAY ─┬─/users──► [LB] ─► user-svc ×N
                      (spread, TLS)   (auth, limits,├─/todos──► [LB] ─► todo-svc ×N
                                       routing)     └─/billing► [LB] ─► billing-svc ×N
```

| | **Load balancer** | **API gateway** |
|---|---|---|
| Core purpose | Spread traffic across **identical** instances; survive failures | Single front door for **many different** APIs/services |
| Works at | L4 or L7 | L7 only |
| Routing | By server health/algorithm (optionally by path) | By path, version (`/v1`, `/v2`), method, header, API key, tenant |
| Authentication | Usually none | JWT/OAuth validation, API keys, mTLS |
| Rate limiting / quotas | Rarely, and coarse | Core feature, per user / key / plan |
| Request transformation | No | Yes: rewrite paths, add headers, aggregate responses, protocol translation |
| Observability | Connection/request counts | Per-API, per-consumer analytics, usage billing |
| Examples | DigitalOcean/AWS ALB/NLB, HAProxy, Nginx | Kong, AWS API Gateway, Apigee, Tyk, Traefik, Envoy/Istio gateway |

**Do you need a gateway for the Todo API? No.** One service means the LB is enough; Flask validates JWTs itself. Add a gateway when you have **several services** behind one domain, third-party developers calling your API with keys and quotas, or you want auth/rate limiting enforced in one place instead of in every service. Many tools do both (Nginx, Envoy, Traefik, Kong are all proxies at heart), so the real question is which *responsibilities* you need, not which product name.

**Cheap rate limiting without a gateway** (Nginx in front of Flask):
```nginx
limit_req_zone $binary_remote_addr zone=perip:10m rate=10r/s;
server {
    location /api/ {
        limit_req zone=perip burst=20 nodelay;
        proxy_pass http://api_pool;
    }
}
```

---
## 4. VPC and subnetting

### 4.1 Start with IP addresses and CIDR

An IPv4 address is 32 bits, written as four numbers (`10.20.1.7`). **CIDR notation** adds a slash and a number: `10.20.0.0/16` means *"the first 16 bits are fixed (the network); the remaining 16 bits are free for hosts."*

```
10.20.0.0/16
 └─ 10 . 20 . 0 . 0
    ├────────┤ ├────┤
    16 bits    16 bits free → 2^16 = 65,536 addresses
    fixed
    (10.20.x.x)
```
**Formula:** a `/N` block contains `2^(32−N)` addresses.

| CIDR | Addresses | Typical use |
|---|---|---|
| `/8` | 16,777,216 | Whole corporate network |
| `/16` | 65,536 | One VPC |
| `/20` | 4,096 | Large subnet |
| `/24` | 256 | A normal subnet |
| `/28` | 16 | Tiny subnet (e.g. load balancers) |
| `/32` | 1 | Exactly one machine (`203.0.113.7/32` in a firewall rule) |

**Private ranges** (never routed on the public internet; use these for VPCs): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.

### 4.2 What is a VPC?

A **Virtual Private Cloud** is *your own isolated network inside the provider's data center*. Servers in it talk over **private IPs** that never cross the public internet. Servers in other customers' VPCs (or other VPCs of yours) cannot reach them unless you explicitly allow it.

### 4.3 What is a subnet?

A **subnet** is a *slice* of the VPC's address range. You carve the VPC into subnets to build **zones with different rules**: who can reach the internet, who can reach whom.

```
VPC 10.20.0.0/16   (65,536 addresses)
├── public-subnet   10.20.1.0/24    256 addresses   load balancers, bastion host
├── app-subnet      10.20.10.0/24   256 addresses   API servers
├── data-subnet     10.20.20.0/24   256 addresses   PostgreSQL primary + replicas
└── cache-subnet    10.20.30.0/24   256 addresses   Redis
```
```mermaid
flowchart TB
    NET((Internet)) --> IGW[Internet gateway]
    subgraph VPC["VPC 10.20.0.0/16"]
        subgraph PUB["Public subnet 10.20.1.0/24"]
            LB["Load balancer"]
        end
        subgraph APP["Private app subnet 10.20.10.0/24"]
            A1["API 1"]
            A2["API 2"]
        end
        subgraph DATA["Private data subnet 10.20.20.0/24"]
            PG[("Postgres primary")]
            PR[("Replica")]
        end
        subgraph CACHE["Private cache subnet 10.20.30.0/24"]
            RD[("Redis")]
        end
    end
    IGW --> LB
    LB --> A1 & A2
    A1 & A2 --> PG
    A1 & A2 --> PR
    A1 & A2 --> RD
```

**Why bother?**
- **Blast radius:** a compromised web tier still cannot open a connection to the data tier unless a rule allows it.
- **Rules by zone:** "data subnet accepts port 5432 only from the app subnet" is one rule instead of one per server.
- **Routing:** a *public* subnet has a route to the internet; a *private* subnet has none (or reaches out only through a NAT gateway for updates, and cannot be reached from outside).

### 4.4 How the pieces fit: what lives where

| Tier | Subnet | Has public IP? | Reachable from | Reaches |
|---|---|---|---|---|
| Load balancer | public | Yes | Internet (80/443) | App subnet |
| **API servers** | **private (app)** | No (in AWS-style clouds) | **Only the load balancer**, on the app port | Data + cache subnets |
| Postgres primary/replicas | private (data) | No | **Only the app subnet**, port 5432; replicas ↔ primary for replication | Nothing external |
| Redis | private (cache) | No | **Only the app subnet**, port 6379 | Nothing external |

The **API server's own placement**: it sits in a private subnet *behind* the LB. Users never connect to it; the LB does. It uses its private IP to talk to the database and Redis. The only thing exposed to the internet is the LB.

### 4.5 Do the maths yourself (Python)

```python
import ipaddress

vpc = ipaddress.ip_network("10.20.0.0/16")
print(vpc.num_addresses)                              # 65536

# Split the VPC into /24 subnets (256 addresses each)
subnets = list(vpc.subnets(new_prefix=24))
print(len(subnets), subnets[:3])                      # 256 [10.20.0.0/24, 10.20.1.0/24, 10.20.2.0/24]

# Is an IP inside a subnet? (this is exactly what a firewall rule does)
print(ipaddress.ip_address("10.20.10.5") in ipaddress.ip_network("10.20.10.0/24"))   # True
print(ipaddress.ip_address("10.20.20.5") in ipaddress.ip_network("10.20.10.0/24"))   # False

app = ipaddress.ip_network("10.20.10.0/24")
print(app.network_address, app.broadcast_address, app.num_addresses - 2)   # first, last, usable hosts
```
> Clouds reserve a few addresses per subnet (AWS reserves 5), so a `/24` gives ~251 usable hosts, not 254.

### 4.6 How you "do subnetting" on each platform

| Platform | Subnets? | How segmentation is done |
|---|---|---|
| **AWS / GCP / Azure** | **Yes**: you create subnets, route tables, internet/NAT gateways, security groups | Public/private subnets as drawn above |
| **DigitalOcean** | **No user-defined subnets.** A VPC is one flat private range per region | Segment with **tags + cloud firewalls** (below), or separate VPCs per environment (dev/staging/prod; they cannot talk unless peered) |

**DigitalOcean equivalent of "data subnet accepts 5432 only from the app subnet":** firewalls by tag. This is tighter than allowing the whole VPC range, and it's the DO substitute for subnets (Terraform):
```hcl
resource "digitalocean_vpc" "main" {
  name     = "todo-network"
  region   = "blr1"
  ip_range = "10.20.0.0/16"
}

resource "digitalocean_tag" "api" { name = "todo-api" }
resource "digitalocean_tag" "db"  { name = "todo-db" }

# "data tier": Postgres only from droplets tagged todo-api (and from other DB nodes, for replication)
resource "digitalocean_firewall" "db" {
  name = "todo-db-fw"
  tags = [digitalocean_tag.db.name]

  inbound_rule {
    protocol    = "tcp"
    port_range  = "5432"
    source_tags = [digitalocean_tag.api.name, digitalocean_tag.db.name]
  }
}
```
Also keep services bound to the **private IP** (`listen_addresses = 'localhost,10.20.x.x'`) so even a firewall mistake doesn't expose them. (DigitalOcean droplets get a public IPv4 by default, so "no public IP" isn't an option the way it is in AWS private subnets; firewall + bind address are your protection.)

**AWS-style, for comparison** (conceptual Terraform):
```hcl
resource "aws_subnet" "app"  { vpc_id = aws_vpc.main.id  cidr_block = "10.20.10.0/24" }   # no route to an internet gateway
resource "aws_subnet" "data" { vpc_id = aws_vpc.main.id  cidr_block = "10.20.20.0/24" }
# security group on data: allow 5432 only from the app subnet's security group
```

### 4.7 Hands-on: feel subnets with Docker networks

Docker networks behave like subnets. We build three tiers: `web` can reach `api`, `api` can reach `db`, but **`web` cannot reach `db`**, and `db` cannot reach the internet.

`docker-compose.yml` (in a folder `subnet-demo/`)
```yaml
services:
  web:                           # "public tier": on the frontend network only
    image: alpine
    command: sleep infinity
    networks: [frontend]
  api:                           # "app tier": bridges both networks, like an API server with two NICs
    image: alpine
    command: sleep infinity
    networks: [frontend, backend]
  db:                            # "data tier": backend only
    image: postgres:16
    environment: { POSTGRES_PASSWORD: pw }
    networks: [backend]

networks:
  frontend:
    ipam: { config: [{ subnet: 10.30.1.0/24 }] }
  backend:
    internal: true               # no route to the outside world at all (a private subnet with no NAT)
    ipam: { config: [{ subnet: 10.30.2.0/24 }] }
```
```bash
docker compose up -d

docker compose exec api ping -c1 db                     # ✔ works: api is on the backend network
docker compose exec web ping -c1 db                     # ✘ "bad address": web has no path to the data tier
docker compose exec api wget -T3 -qO- http://example.com | head -3    # ✔ api is on frontend → internet works
docker compose exec db bash -c 'timeout 3 bash -c "</dev/tcp/1.1.1.1/53" && echo reachable || echo BLOCKED'   # BLOCKED

docker network inspect subnet-demo_backend | grep -E 'Subnet|IPv4Address'   # see the 10.30.2.x addresses
docker compose down
```
That's the same idea as a cloud VPC: **the DB has no door to the internet, the web tier has no door to the DB, and the API server is the only thing that straddles both.**

---

## 5. Read vs write databases and read replicas

### 5.1 Why separate reads and writes?

Most apps read far more than they write (often 90:10 or more). A normal database has **one** machine that accepts writes (the *primary*, or leader). Writes cannot be spread across copies without conflicts, but **reads can**: you make copies (*replicas*) that continuously mirror the primary and answer read queries.

```mermaid
flowchart LR
    APP[API servers]
    APP -->|"INSERT / UPDATE / DELETE"| P[("Primary<br/>read + write")]
    APP -->|"SELECT"| R1[("Replica 1<br/>read only")]
    APP -->|"SELECT"| R2[("Replica 2<br/>read only")]
    P -->|WAL stream| R1
    P -->|WAL stream| R2
```
```
            writes                                  reads
   API ───────────────► PRIMARY            API ───────────────► REPLICA 1
                           │ WAL stream                         REPLICA 2
                           ├────────────────► REPLICA 1         (add more replicas = more read capacity)
                           └────────────────► REPLICA 2
```
**What replicas do and don't fix:** more replicas = more **read** capacity and a hot spare. They do **nothing** for write capacity (every write still lands on the one primary). That's what sharding (section 6) is for.

### 5.2 What is the WAL, and how does it keep a replica in sync?

PostgreSQL never changes table files directly first. It first appends a description of the change to the **Write-Ahead Log (WAL)**, a sequential file of every modification, and only then updates the data pages. Originally for crash recovery ("replay the log to rebuild what was lost"), the same log powers replication:

1. The client commits a write on the **primary**; it is recorded in the WAL at a position called the **LSN** (log sequence number).
2. A **walsender** process on the primary streams new WAL records over a TCP connection.
3. A **walreceiver** on the replica receives them and writes them to its own WAL.
4. The replica's **startup process continuously replays** (applies) them to its data files.
5. Queries on the replica see the data once replay reaches that LSN.

```mermaid
sequenceDiagram
    participant App
    participant P as Primary
    participant W as WAL
    participant R as Replica
    App->>P: INSERT todo (COMMIT)
    P->>W: append change at LSN 0/3000148
    P-->>App: OK (does not wait for the replica: asynchronous)
    P->>R: walsender streams WAL up to 0/3000148
    R->>R: walreceiver stores, then replays it
    App->>R: SELECT todos
    R-->>App: includes the new row once replay passes LSN 0/3000148
```

| Concept | Meaning |
|---|---|
| **Physical (streaming) replication** | Copies WAL bytes: replica is an exact byte-for-byte clone; whole cluster; read-only. What we use. |
| **Logical replication** | Replays row changes per table; can replicate a subset, cross versions; target is writable. |
| **Asynchronous (default)** | Primary commits without waiting for replicas: fast, but replicas lag by milliseconds and a primary crash can lose the last few commits. |
| **Synchronous** | Primary waits for a replica to confirm (`synchronous_standby_names`): no lost commits, but slower writes, and writes stall if the replica is down. |
| **Replication slot** | Primary remembers what each replica has consumed and keeps WAL until it does. Safer for slow replicas, but an abandoned slot can fill the primary's disk. |
| **`wal_keep_size`** | Without slots, how much old WAL the primary keeps so a briefly disconnected replica can catch up. |
| **Hot standby** | A replica that answers read queries while replaying (`hot_standby = on`). |

### 5.3 Replication lag and read-your-writes

Because replication is asynchronous, a replica can be slightly behind. The classic bug: a user creates a todo (write → primary) and the next page load reads from a replica that hasn't caught up, so the todo appears missing. Fixes, from simplest to most precise:

1. **Read your own recent writes from the primary** (e.g. for a few seconds after a write, or on pages right after a form submit).
2. **A "fresh" flag** on endpoints (our API's `?fresh=1`).
3. **Always read the primary for sensitive paths** (login, payments).
4. **LSN tracking** (advanced): remember the primary's `pg_current_wal_lsn()` after a write and only use a replica whose `pg_last_wal_replay_lsn()` has passed it.

### 5.4 Read/write splitting in application code

```python
import random, psycopg2

PRIMARY  = "postgresql://app:pw@10.20.20.3:5432/todo"
REPLICAS = ["postgresql://app:pw@10.20.20.4:5432/todo",
            "postgresql://app:pw@10.20.20.5:5432/todo"]

def conn_for(write: bool):
    return psycopg2.connect(PRIMARY if write else random.choice(REPLICAS))

# writes
with conn_for(write=True) as c, c.cursor() as cur:
    cur.execute("INSERT INTO todos (user_id, title) VALUES (%s, %s)", (1, "buy milk"))

# reads
with conn_for(write=False) as c, c.cursor() as cur:
    cur.execute("SELECT * FROM todos WHERE user_id = %s", (1,))
```
(Production code uses connection **pools** per database. Our Todo API's `db.py` does exactly this routing.) Alternatives: ORM routers (Django `DATABASE_ROUTERS`, SQLAlchemy binds), or a proxy such as Pgpool-II or HAProxy that sends writes and reads to different ports.

### 5.5 Hands-on: a primary and a read replica in Docker, synced via WAL

Create a folder `replica-demo/` with three files.

`docker-compose.yml`
```yaml
services:
  primary:
    image: postgres:16
    container_name: pg-primary
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: todo
      REPL_PASSWORD: replpass
    command: >
      postgres
      -c wal_level=replica
      -c max_wal_senders=10
      -c wal_keep_size=256MB
      -c hot_standby=on
    volumes:
      - primary-data:/var/lib/postgresql/data
      - ./primary-init.sh:/docker-entrypoint-initdb.d/01-replication.sh:ro
    ports: ["5433:5432"]                    # primary on localhost:5433
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "postgres", "-d", "todo"]
      interval: 3s
      retries: 20

  replica:
    image: postgres:16
    container_name: pg-replica
    depends_on:
      primary: { condition: service_healthy }
    environment:
      PGPASSWORD: replpass                  # used by pg_basebackup to authenticate as "replicator"
    entrypoint: ["bash", "/replica-entrypoint.sh"]
    volumes:
      - replica-data:/var/lib/postgresql/data
      - ./replica-entrypoint.sh:/replica-entrypoint.sh:ro
    ports: ["5434:5432"]                    # replica on localhost:5434

volumes:
  primary-data:
  replica-data:
```
`primary-init.sh`: runs once when the primary is first created:
```bash
#!/bin/bash
set -e
# A dedicated role that is allowed to stream WAL
psql -v ON_ERROR_STOP=1 -U postgres <<SQL
CREATE ROLE replicator WITH REPLICATION LOGIN PASSWORD '$REPL_PASSWORD';
SQL
# "replication" is a pg_hba keyword (not a database). Allow the replicator from any address (OK for a local demo only).
echo "host replication replicator all scram-sha-256" >> "$PGDATA/pg_hba.conf"
```
`replica-entrypoint.sh`: turns an empty volume into a streaming standby:
```bash
#!/bin/bash
set -e
# 1) wait for the primary
until pg_isready -h primary -p 5432 -U postgres -q; do echo "waiting for primary..."; sleep 2; done

# 2) first boot only: take a base backup (a full copy of the primary's data directory)
if [ ! -s /var/lib/postgresql/data/PG_VERSION ]; then
  echo "cloning primary with pg_basebackup..."
  pg_basebackup -h primary -U replicator -D /var/lib/postgresql/data -Fp -Xs -P -R
  #   -Xs  stream WAL while copying so the copy is consistent
  #   -R   create standby.signal + write primary_conninfo => "start as a replica of this primary"
  chown -R postgres:postgres /var/lib/postgresql/data
  chmod 700 /var/lib/postgresql/data
fi

# 3) start Postgres normally; standby.signal makes it a hot-standby replica
exec docker-entrypoint.sh postgres -c hot_standby=on -c wal_level=replica -c max_wal_senders=10
```
```bash
docker compose up -d
docker compose logs -f replica        # watch it clone, then "database system is ready to accept read-only connections"  (Ctrl-C)
```

**Experiment 1: is replication running?**
```bash
docker exec pg-primary psql -U postgres -c "SELECT client_addr, state, sent_lsn, replay_lsn FROM pg_stat_replication;"
# one row, state = streaming
docker exec pg-replica psql -U postgres -c "SELECT pg_is_in_recovery();"      # t  (true: this is a replica)
```
**Experiment 2: a write on the primary appears on the replica**
```bash
docker exec pg-primary psql -U postgres -d todo -c "CREATE TABLE todos (id serial PRIMARY KEY, title text);"
docker exec pg-primary psql -U postgres -d todo -c "INSERT INTO todos (title) VALUES ('hello from the primary');"
docker exec pg-replica psql -U postgres -d todo -c "SELECT * FROM todos;"      # the row is there
```
**Experiment 3: the replica is read-only**
```bash
docker exec pg-replica psql -U postgres -d todo -c "INSERT INTO todos (title) VALUES ('nope');"
# ERROR:  cannot execute INSERT in a read-only transaction
```
**Experiment 4: *see* replication lag by pausing WAL replay**
```bash
docker exec pg-replica psql -U postgres -c "SELECT pg_wal_replay_pause();"
docker exec pg-primary psql -U postgres -d todo -c "INSERT INTO todos (title) VALUES ('written while replica paused');"
docker exec pg-replica psql -U postgres -d todo -c "SELECT * FROM todos;"      # new row is MISSING (stale read!)
docker exec pg-primary psql -U postgres -c "SELECT sent_lsn, replay_lsn FROM pg_stat_replication;"   # replay_lsn is behind sent_lsn
docker exec pg-replica psql -U postgres -c "SELECT pg_wal_replay_resume();"
sleep 1
docker exec pg-replica psql -U postgres -d todo -c "SELECT * FROM todos;"      # now it appears
```
This is exactly the stale-read bug from 5.3, reproduced on purpose.

**Experiment 5: failover (promote the replica to primary)**
```bash
docker stop pg-primary                                    # simulate primary crash
docker exec pg-replica psql -U postgres -c "SELECT pg_promote();"
docker exec pg-replica psql -U postgres -d todo -c "INSERT INTO todos (title) VALUES ('writes work on the promoted node');"   # succeeds now
```
In real life, you'd then repoint the app and rebuild the old primary as a new replica, which is the manual work that tools like **Patroni** or managed databases automate.

**Try it from Python** (`pip install psycopg2-binary`), with read/write splitting against the two ports:
```python
import psycopg2
w = psycopg2.connect("postgresql://postgres:postgres@localhost:5433/todo")   # primary
r = psycopg2.connect("postgresql://postgres:postgres@localhost:5434/todo")   # replica
w.autocommit = True
w.cursor().execute("INSERT INTO todos (title) VALUES ('via python')")
cur = r.cursor(); cur.execute("SELECT count(*) FROM todos"); print(cur.fetchone())
```
Clean up: `docker compose down -v` (the `-v` also deletes the volumes so the next run starts clean).

### 5.6 Line by line: how the replica demo actually works

Section 5.5 gave you three pieces that make replication happen. Here is every line explained, in the order Docker executes them.

```mermaid
sequenceDiagram
    participant D as docker compose
    participant P as primary container
    participant R as replica container
    D->>P: start (empty data volume)
    P->>P: 1. initdb creates a fresh database
    P->>P: 2. runs primary-init.sh (creates the replicator role, adds the pg_hba line)
    P->>P: 3. restarts as the real server with the -c settings
    P-->>D: healthcheck passes (pg_isready)
    D->>R: start (empty data volume)
    R->>P: 4. pg_isready loop until the primary answers
    R->>P: 5. pg_basebackup copies the whole data directory
    R->>R: 6. -R writes standby.signal and primary_conninfo
    R->>R: 7. chown, chmod, then exec postgres
    R->>P: 8. walreceiver connects and streams WAL for ever
```

#### A. The primary's start command

```yaml
command: >
  postgres
  -c wal_level=replica
  -c max_wal_senders=10
  -c wal_keep_size=256MB
  -c hot_standby=on
```

**How this line is executed.** The `postgres` image has an entrypoint script (`docker-entrypoint.sh`). Whatever you put in `command:` is passed to it as arguments. When the first argument is `postgres`, the script initialises the database (first run only) and then starts the server with the rest of the arguments. The `>` after `command:` is YAML's *folded* style: the four lines are joined into one long command line.

**What `-c name=value` means.** It sets one server configuration parameter for this run, exactly as if you had written `name = value` in `postgresql.conf`. Command-line settings override the config file. Because they are not stored in the data directory, they are **not copied** by `pg_basebackup`, which is why the replica's command repeats some of them.

| Setting | What it controls | Why we set it |
|---|---|---|
| `wal_level=replica` | How much detail goes into the WAL. Levels: `minimal` (crash recovery only), `replica` (enough for physical replication and backups), `logical` (adds what logical decoding needs) | A standby can only be fed from a primary that writes at least `replica`-level WAL. It's the default since PostgreSQL 10; we write it out so the demo doesn't rely on defaults. Changing it needs a server restart |
| `max_wal_senders=10` | Maximum number of simultaneous **walsender** processes, the primary-side workers that stream WAL to a client | **Every replica uses one, and so does every `pg_basebackup` run** (with `-Xs` it uses two briefly). Too low and new replicas are refused with `number of requested standby connections exceeds max_wal_senders`. 10 leaves room for several replicas plus backups |
| `wal_keep_size=256MB` | The minimum amount of recent WAL the primary keeps on disk even after it's no longer needed for its own recovery | If a replica disconnects briefly (restart, network blip), it must resume from where it stopped. If the primary has already deleted that WAL, the replica is stuck and has to be re-cloned (`requested WAL segment ... has already been removed`). WAL files are 16 MB each, so 256 MB is about 16 segments of slack. Replication *slots* are the alternative: the primary remembers each replica's position and keeps WAL until it's consumed (safer, but an abandoned slot can fill the disk) |
| `hot_standby=on` | Whether a server **in recovery** (a replica) accepts read-only queries | Without it a replica replicates happily but refuses every connection. It only has an effect on standbys, so on the primary it does nothing; we pass it so the same flags work on both. (Default is already `on` since PostgreSQL 10) |

#### B. `primary-init.sh`: what runs the first time the primary starts

The image runs every file in `/docker-entrypoint-initdb.d/` **once**, only when the data directory is empty (first start), after `initdb` and **before** the real server starts. During this phase a temporary server listens on a Unix socket only.

```bash
#!/bin/bash
set -e
```
`#!/bin/bash` says "run this file with bash". `set -e` makes the script stop at the first command that fails, so a broken setup fails loudly instead of leaving a half-configured primary.

```bash
psql -v ON_ERROR_STOP=1 -U postgres <<SQL
CREATE ROLE replicator WITH REPLICATION LOGIN PASSWORD '$REPL_PASSWORD';
SQL
```
- `psql -U postgres` connects as the superuser over the local socket (the image allows this during initialisation without a password).
- `-v ON_ERROR_STOP=1` makes `psql` exit non-zero if any SQL statement fails (by default it would carry on).
- `<<SQL ... SQL` is a *heredoc*: everything until the line `SQL` is fed to `psql` as input. The delimiter is **unquoted**, so the shell substitutes `$REPL_PASSWORD` (a variable we set in `docker-compose.yml`) before `psql` sees it.
- `CREATE ROLE replicator WITH REPLICATION LOGIN PASSWORD '...'` creates a dedicated account that can **only** log in and stream WAL (`REPLICATION` attribute). It is **not** a superuser and can't read your tables through normal queries. Never replicate with your application user or `postgres`.

```bash
# "replication" is a pg_hba keyword (not a database). Allow the replicator from any address (OK for a local demo only).
echo "host replication replicator all scram-sha-256" >> "$PGDATA/pg_hba.conf"
```

> ⚠️ **Copy-paste trap:** these are **two separate lines**. The first starts with `#`, so it is a comment. If your editor or clipboard merges them into one line (`# ... demo only). echo "host replication ..." >> ...`), the whole thing becomes a comment, the `echo` never runs, and the replica later fails with `no pg_hba.conf entry for replication connection`.

`pg_hba.conf` ("host-based authentication") is PostgreSQL's firewall-like rulebook: *who may connect, from where, to what, and how they must prove who they are.* Postgres reads it from the top and uses the **first** line that matches. Our line has five fields:

| Field | Value | Meaning |
|---|---|---|
| Connection type | `host` | A TCP/IP connection (encrypted or not). Other types: `hostssl` (TLS only), `local` (Unix socket) |
| Database | `replication` | **A special keyword, not a real database.** It matches only *replication* connections (WAL streaming and `pg_basebackup`). The keyword `all` does **not** match it, which is why the image's default `host all all all scram-sha-256` line doesn't help here and we need our own |
| User | `replicator` | Only this role |
| Address | `all` | Any source IP. **Local demo only.** In production use the exact replica IP (`10.20.0.5/32`) or your VPC range (`10.20.0.0/16`) |
| Method | `scram-sha-256` | Password check using SCRAM, a modern challenge-response method: the password never travels in clear text. (Avoid `trust`, which lets anyone in without a password) |

`>>` **appends** to the file (a single `>` would overwrite it and lock everyone out). `$PGDATA` is an environment variable set by the image: `/var/lib/postgresql/data`. The Docker image keeps `pg_hba.conf` inside the data directory, which matters in the next section. Because this script runs *before* the final server starts, the new rule is read at startup; on a running server you would need `SELECT pg_reload_conf();`.

#### C. `replica-entrypoint.sh`: turning an empty volume into a replica

**Why replace the entrypoint at all?** The normal image entrypoint sees an empty data directory and runs `initdb`, creating a brand-new, independent, empty database, which is the opposite of a replica. A replica must instead start from a **byte-for-byte copy of the primary's data directory**. So we override `entrypoint:` with our own script that performs the copy first and *then* hands over to the normal entrypoint.

```bash
#!/bin/bash
set -e
```
Same as before: run with bash; stop on first error (so the container exits visibly rather than running a broken replica).

```bash
until pg_isready -h primary -p 5432 -U postgres -q; do echo "waiting for primary..."; sleep 2; done
```
- `pg_isready` asks "is a server accepting connections there?" It needs **no password** and exits 0 when the answer is yes.
- `-h primary`: connect to host `primary`. Docker Compose creates a private network for the project and gives each service a DNS name equal to its service name, so `primary` resolves to the primary container's IP.
- `-p 5432`: the port **inside** the Docker network (the `5433` in `ports:` is only the mapping to your laptop).
- `-q`: quiet. `until ... do ... done` repeats every 2 seconds until the check succeeds.
- It's needed because the primary takes a few seconds to initialise, and `depends_on: condition: service_healthy` isn't a guarantee after later restarts. During the primary's init phase it listens only on the Unix socket, so this loop keeps failing until the **real** server is up.

```bash
if [ ! -s /var/lib/postgresql/data/PG_VERSION ]; then
```
`PG_VERSION` is a small file present in every initialised PostgreSQL data directory. `-s` is true if the file exists and is non-empty, so `! -s` means "this directory has never been set up". The clone therefore happens **only on the first boot**. On later restarts the volume already contains the replica's data and the script skips straight to starting Postgres, which then resumes streaming from where it left off.

```bash
pg_basebackup -h primary -U replicator -D /var/lib/postgresql/data -Fp -Xs -P -R
```
This one command makes the replica. It opens a replication connection to the primary (using one walsender and the `replication` rule from `pg_hba.conf`), asks the primary to checkpoint, and copies the entire data directory over the network.

| Flag | Meaning |
|---|---|
| `-h primary` | Where to copy from |
| `-U replicator` | Log in as the replication role. The password isn't on the command line: libpq reads the **`PGPASSWORD`** environment variable, which `docker-compose.yml` sets to `replpass` |
| `-D /var/lib/postgresql/data` | Destination directory. **Must be empty**, or `pg_basebackup` refuses (`exists but is not empty`) |
| `-Fp` | **P**lain format: files are written as ordinary files. (`-Ft` would produce tar archives) |
| `-Xs` | Include the WAL generated *while the copy runs*, **s**treamed over a second connection. The primary is changing during a multi-minute copy; without this WAL the copy would be internally inconsistent. This also means the backup doesn't depend on `wal_keep_size` |
| `-P` | Show progress |
| `-R` | **The key flag.** Writes the two things that make this directory a replica instead of an ordinary database: an empty file **`standby.signal`** (its presence at startup means "start in standby/recovery mode") and a line in **`postgresql.auto.conf`** such as `primary_conninfo = 'user=replicator password=replpass host=primary port=5432 ...'`, which tells the replica where to stream WAL from. (The password is stored there in plain text; production setups protect that file or use a `.pgpass`/certificate) |

The base backup includes a *backup label* recording the WAL position (LSN) at which the copy started. That's how the replica knows exactly where WAL replay must begin so that no change is missed or applied twice. Because the Docker image stores `postgresql.conf` and `pg_hba.conf` **inside** the data directory, the replica inherits the primary's `pg_hba.conf`, including the replication rule, for free. (On a Debian/Ubuntu install, config lives in `/etc/postgresql/...` and is **not** copied, so you must configure the replica yourself.)

```bash
chown -R postgres:postgres /var/lib/postgresql/data
chmod 700 /var/lib/postgresql/data
```
This container's script runs as **root**, so the files `pg_basebackup` just wrote belong to root. PostgreSQL refuses to start unless the data directory is owned by the user running it (`postgres`) and not accessible to anyone else (mode `700` = owner only). These two commands fix ownership and permissions. Without them you'd see `data directory has wrong ownership` or `has invalid permissions`.

```bash
fi
exec docker-entrypoint.sh postgres -c hot_standby=on -c wal_level=replica -c max_wal_senders=10
```
- `fi` closes the `if`.
- **`exec`** *replaces* the shell with the new program instead of running it as a child. Postgres therefore becomes the container's main process (PID 1) and receives `docker stop`'s shutdown signal directly, so it shuts down cleanly instead of being killed.
- **`docker-entrypoint.sh postgres ...`** is the image's original script. Seeing the first argument `postgres` while running as root, it fixes file ownership, drops privileges to the `postgres` user, notices `PG_VERSION` exists (so it **skips** `initdb` and the init scripts), and starts the server.
- Because `standby.signal` is present, the server starts in **recovery mode**: it connects to the primary using `primary_conninfo`, a **walreceiver** process starts streaming WAL, and the startup process replays it continuously. This continues for as long as the replica runs.
- The three `-c` flags: `hot_standby=on` lets it answer `SELECT`s while replaying (without it, connections are refused). `wal_level` and `max_wal_senders` are repeated because **command-line settings aren't stored in the data directory**, so the replica doesn't inherit them; they matter if you later promote it to primary or chain another replica from it. Also remember the rule for production: a standby's `max_connections`, `max_worker_processes`, `max_wal_senders`, `max_prepared_transactions` and `max_locks_per_transaction` must be **at least as high as the primary's**, or it refuses to start (`hot standby is not possible because max_connections = ... is a lower setting than on the primary`). Both containers here use the defaults, so they match.

#### D. The compose lines that tie it together

| Line | Why it matters |
|---|---|
| `entrypoint: ["bash", "/replica-entrypoint.sh"]` | Replaces the image's default entrypoint with our script |
| `volumes: replica-data:/var/lib/postgresql/data` | A named volume keeps the replica's data across restarts, so the clone happens only once |
| `./replica-entrypoint.sh:/replica-entrypoint.sh:ro` | Mounts our script into the container, read-only |
| `depends_on: primary: condition: service_healthy` | Don't start the replica until the primary's healthcheck (`pg_isready`) passes |
| `environment: PGPASSWORD: replpass` | Lets `pg_basebackup` authenticate without a prompt. Must equal `REPL_PASSWORD` on the primary |
| `ports: "5433:5432"` / `"5434:5432"` | Maps each container's port 5432 to a different port on your laptop so you can reach both |

#### E. Prove each step worked

```bash
# The two files that make it a replica:
docker exec pg-replica ls /var/lib/postgresql/data/standby.signal          # exists (empty file)
docker exec pg-replica cat /var/lib/postgresql/data/postgresql.auto.conf   # contains primary_conninfo = '... host=primary ...'

# The rule that let it in:
docker exec pg-primary tail -3 /var/lib/postgresql/data/pg_hba.conf        # shows: host replication replicator all scram-sha-256

# The processes doing the streaming:
docker exec pg-primary psql -U postgres -c "SELECT pid, usename, application_name, state FROM pg_stat_replication;"   # walsender side
docker exec pg-replica psql -U postgres -c "SELECT status, sender_host FROM pg_stat_wal_receiver;"                    # walreceiver side

# Compare positions (LSNs): replay should be at or just behind the primary
docker exec pg-primary psql -U postgres -c "SELECT pg_current_wal_lsn();"
docker exec pg-replica psql -U postgres -c "SELECT pg_last_wal_replay_lsn();"
```

#### F. When it breaks: error messages and what they mean

| Error (in `docker compose logs replica` or `primary`) | Cause | Fix |
|---|---|---|
| `no pg_hba.conf entry for replication connection from host "172.x.x.x", user "replicator"` | The `host replication ...` line is missing: the init script didn't run (the volume already existed from an earlier run) or the `echo` was swallowed by a comment (see the copy-paste trap) | Fix the script, then `docker compose down -v && docker compose up -d` (init scripts only run on an **empty** volume) |
| `password authentication failed for user "replicator"` | `PGPASSWORD` ≠ `REPL_PASSWORD`, or the role was created earlier with a different password | Make them match; `down -v` and restart |
| `pg_basebackup: error: directory ... exists but is not empty` | The replica volume has leftovers from a failed attempt | `docker compose down -v` |
| `number of requested standby connections exceeds max_wal_senders` | More replicas/backups than `max_wal_senders` | Raise it on the primary and restart |
| `requested WAL segment ... has already been removed` | The replica was offline longer than `wal_keep_size` covers | Re-clone it (`down -v` on the replica volume) or use a replication slot |
| `hot standby is not possible because max_connections = N is a lower setting than on the primary` | Standby settings lower than the primary's | Match the primary's values |
| `data directory "..." has wrong ownership` / `invalid permissions` | The `chown`/`chmod` lines didn't run | Re-check section C |
| Replica logs `the database system is starting up` for a while | Normal: it is replaying WAL until it reaches a consistent state, after which it accepts read-only connections | Wait a few seconds |

---
## 6. Single database vs sharding

### 6.1 The terms people mix up

| Technique | What it does | Fixes |
|---|---|---|
| **Replication** | Full **copies** of the same data on several servers | Read load, availability |
| **Partitioning** | Splits **one table into pieces inside one database server** | Huge tables, faster maintenance (vacuum, dropping old data) |
| **Sharding** | Splits the **data across several database servers**; each holds only its part | **Write load** and total data size beyond one machine |

```mermaid
flowchart TB
    subgraph SINGLE["Single database"]
        S[("All users<br/>1 to 1,000,000")]
    end
    subgraph SHARDED["Sharded: shard = user_id mod 3"]
        D0[("Shard 0<br/>ids 3, 6, 9 ...")]
        D1[("Shard 1<br/>ids 1, 4, 7 ...")]
        D2[("Shard 2<br/>ids 2, 5, 8 ...")]
    end
```
```
SINGLE DB                      SHARDED (3 shards, key = user_id)
┌───────────────┐              ┌────────────┐  ┌────────────┐  ┌────────────┐
│ users 1..1M   │              │ Shard 0    │  │ Shard 1    │  │ Shard 2    │
│ todos (all)   │      ──►     │ id % 3 = 0 │  │ id % 3 = 1 │  │ id % 3 = 2 │
│ ONE writer    │              │ own writer │  │ own writer │  │ own writer │
└───────────────┘              └────────────┘  └────────────┘  └────────────┘
 every write competes           writes spread ~evenly: 3 writers instead of 1
```

### 6.2 How a request finds its shard

The app (or a router in front of it) computes the shard from a **shard key** (e.g. `user_id`) and sends the query there.

```mermaid
flowchart LR
    REQ["GET /todos<br/>(token says user_id = 10)"] --> ROUTER{"shard = 10 mod 3<br/>= 1"}
    ROUTER --> D1[("Shard 1")]
    D1 --> RES[Response]
```
Everything belonging to a user (their row **and all their todos**) lives on the same shard, so the common queries touch exactly one server. Choose a key that matches your access pattern: `user_id` for a per-user app, `tenant_id` for B2B SaaS.

### 6.3 Sharding strategies

| Strategy | Rule | Pros | Cons |
|---|---|---|---|
| **Hash / modulo** | `shard = key % N` | Simple, even spread | Changing `N` moves almost all data (shown below) |
| **Range** | ids 1–1M → shard 0, 1M–2M → shard 1 | Easy, great for time-series | New range = hot shard (all new writes go to the last one) |
| **Directory / lookup table** | A small table says which shard owns each key | Fully flexible; can move one customer | Extra lookup; the directory is a critical dependency |
| **Consistent hashing** | Keys and shards placed on a ring; a key goes to the next shard clockwise | Adding a shard moves only ~1/N of keys | More complex |
| **Geo** | EU users → EU shard | Data residency, low latency | Uneven sizes |

### 6.4 Why sharding is the *last* resort

You trade simplicity for write capacity:
- **No cross-shard joins or foreign keys.** Joining users on shard 1 with todos on shard 2 is impossible in SQL; you'd do it in app code.
- **Cross-shard queries** (`COUNT(*)` of all users, "all todos due today") must **scatter-gather**: ask every shard, merge the results.
- **No simple multi-shard transactions** (needs two-phase commit or sagas).
- **Unique IDs:** each shard's `SERIAL` restarts at 1, so IDs collide. You need a central ID allocator, UUIDs, or Snowflake-style IDs.
- **Hot shards:** one huge customer overloads their shard.
- **Resharding** (changing the number of shards) is a major data migration.
- **Every shard is its own failure point** and needs its own replicas and backups.

### 6.5 Can sharding be done on a single VPS? Yes, with caveats

You can run **several PostgreSQL instances (or several databases) on one server** and route by key. This is called **logical sharding**.

| Question | Honest answer |
|---|---|
| Does it make the VPS faster? | **Not for hardware limits.** Same CPU, same disk, same RAM. It can reduce lock contention and per-table size, but you can't beat the machine's disk or CPU |
| Why do it then? | **(1)** Learn and test sharding logic safely. **(2)** **Future-proofing:** start with e.g. 16 logical shards on one server; when load grows, **move whole shards to new servers** by changing a connection string. No re-hashing, because `user_id % 16` never changes |
| What gives single-server wins instead? | **Native partitioning** (below), indexes, caching, tuning, a bigger server |

```
Today:    16 logical shards (databases) all on  [ Server A ]
Later:    shards 0-7 stay on [ Server A ],  shards 8-15 move to [ Server B ]   ← only the config changes
```
(This is the same trick as the "one managed cluster holding five logical shard databases" in the earlier guides.)

**Native partitioning: single server, one logical table, split storage:**
```sql
CREATE TABLE todos (
    id      bigserial,
    user_id int  NOT NULL,
    title   text NOT NULL,
    PRIMARY KEY (user_id, id)              -- the partition key MUST be part of the primary key
) PARTITION BY HASH (user_id);

CREATE TABLE todos_p0 PARTITION OF todos FOR VALUES WITH (MODULUS 4, REMAINDER 0);
CREATE TABLE todos_p1 PARTITION OF todos FOR VALUES WITH (MODULUS 4, REMAINDER 1);
CREATE TABLE todos_p2 PARTITION OF todos FOR VALUES WITH (MODULUS 4, REMAINDER 2);
CREATE TABLE todos_p3 PARTITION OF todos FOR VALUES WITH (MODULUS 4, REMAINDER 3);

EXPLAIN SELECT * FROM todos WHERE user_id = 42;      -- scans only ONE partition ("partition pruning")
```
Queries with `user_id = X` touch just one small table, while the app still sees a single `todos` table. Partitioning is the cheap step *before* sharding.

### 6.6 Hands-on: three shards on one machine

`docker-compose.yml` (folder `shard-demo/`):
```yaml
services:
  shard0:
    image: postgres:16
    environment: { POSTGRES_PASSWORD: postgres }
    ports: ["5440:5432"]
  shard1:
    image: postgres:16
    environment: { POSTGRES_PASSWORD: postgres }
    ports: ["5441:5432"]
  shard2:
    image: postgres:16
    environment: { POSTGRES_PASSWORD: postgres }
    ports: ["5442:5432"]
```
```bash
docker compose up -d && sleep 8          # give the three databases a few seconds to initialise
pip install psycopg2-binary
```
`shard_demo.py`
```python
import psycopg2

PORTS = [5440, 5441, 5442]
conns = [psycopg2.connect(f"postgresql://postgres:postgres@localhost:{p}/postgres") for p in PORTS]
for c in conns:
    c.autocommit = True
N = len(conns)

def shard_for(user_id: int) -> int:           # THE sharding rule
    return user_id % N

# 1) create the table on every shard
for c in conns:
    c.cursor().execute("CREATE TABLE IF NOT EXISTS users (id int PRIMARY KEY, email text)")

# 2) insert users: each row goes ONLY to its shard
for uid in range(1, 13):
    conns[shard_for(uid)].cursor().execute(
        "INSERT INTO users VALUES (%s, %s) ON CONFLICT DO NOTHING", (uid, f"user{uid}@example.com"))

# 3) point lookup: touches exactly ONE shard
uid = 10
cur = conns[shard_for(uid)].cursor()
cur.execute("SELECT * FROM users WHERE id = %s", (uid,))
print(f"user {uid} lives on shard {shard_for(uid)}:", cur.fetchone())

# 4) scatter-gather: a global question must ask EVERY shard and combine the answers
total = 0
for i, c in enumerate(conns):
    cur = c.cursor(); cur.execute("SELECT count(*), array_agg(id ORDER BY id) FROM users")
    n, ids = cur.fetchone()
    print(f"  shard {i}: {n} users {ids}")
    total += n
print("total users:", total)
```
```bash
python shard_demo.py
```
Expected: ids 3,6,9,12 on shard 0; 1,4,7,10 on shard 1; 2,5,8,11 on shard 2; and a total of 12 only after querying all three.

**Experiment: what happens when you add a shard?**
```python
# reshard_cost.py: how many of 10,000 keys change shard when going from 3 to 4 shards?
import bisect, hashlib

keys = range(10_000)

# modulo hashing
moved = sum(1 for k in keys if k % 3 != k % 4)
print(f"modulo 3 -> 4 shards: {moved / len(keys):.0%} of keys must move")      # ~75%

# consistent hashing with virtual nodes
def h(s): return int(hashlib.md5(str(s).encode()).hexdigest(), 16)

class Ring:
    def __init__(self, nodes, vnodes=100):
        self.ring = sorted((h(f"{n}#{i}"), n) for n in nodes for i in range(vnodes))
        self.points = [p for p, _ in self.ring]
    def get(self, key):
        return self.ring[bisect.bisect(self.points, h(key)) % len(self.ring)][1]

a, b = Ring(["s0", "s1", "s2"]), Ring(["s0", "s1", "s2", "s3"])
moved = sum(1 for k in keys if a.get(k) != b.get(k))
print(f"consistent hashing 3 -> 4 shards: {moved / len(keys):.0%} of keys move")   # ~25%
```
Modulo reshuffles about **75%** of your data; consistent hashing only about **25%** (the share that belongs on the new shard). That number is the whole reason resharding is feared, and why people start with *many logical shards* and never change `N`.

Clean up: `docker compose down -v`.

### 6.7 Single vs sharded: when to switch

| Situation | Choice |
|---|---|
| Under a few hundred GB, writes comfortably handled by one decent server | **Single database** (+ replicas + cache) |
| Reads are the problem | Replicas and caching, **not** sharding |
| One table is huge but a single server copes | **Native partitioning** |
| Primary maxed out on **writes** or disk, and you've already tuned queries/indexes and scaled vertically | **Shard** (start with many logical shards) |

---

## 7. Caching

### 7.1 What and why

A **cache** keeps copies of expensive-to-get data in something much faster, so repeated requests skip the slow path. Memory is roughly 1,000× faster than a disk-backed database query, and a cache hit costs the database nothing.

```mermaid
flowchart LR
    B["Browser cache"] --> CDN["CDN edge cache"] --> LB[Load balancer] --> APP["App server<br/>in-process cache"] --> RD[("Redis<br/>shared cache")] --> DB[("Database<br/>own buffer cache")]
```
```
Fastest/closest ◄───────────────────────────────────────────────► Slowest/most authoritative
Browser ─► CDN ─► App memory ─► Redis ─► DB buffer cache ─► DB disk
 (static)  (static) (tiny,      (shared,   (automatic)
                     per server) all servers)
```
Our Todo API uses the **Redis** layer: the todo list per user, cached for 30 seconds.

### 7.2 Caching patterns

| Pattern | Flow | Best for |
|---|---|---|
| **Cache-aside (lazy loading)** ← *what the Todo API does* | App checks cache; on miss, reads DB and **fills** cache | General purpose; cache failure is harmless |
| **Read-through** | Cache itself loads from DB on a miss | Simpler app code (needs a cache library/provider that supports it) |
| **Write-through** | Every write updates DB **and** cache together | Read-heavy data that must never be stale |
| **Write-behind (write-back)** | Write to cache, flush to DB later | Very high write rates; risk of losing data if the cache dies |
| **Refresh-ahead** | Reload hot keys shortly *before* they expire | Predictable hot data |

```mermaid
sequenceDiagram
    participant App
    participant Redis
    participant DB as Database
    App->>Redis: GET todos:42
    alt cache hit
        Redis-->>App: cached list (fast)
    else cache miss
        Redis-->>App: nil
        App->>DB: SELECT todos WHERE user_id = 42
        DB-->>App: rows
        App->>Redis: SETEX todos:42 30 rows
    end
    Note over App,Redis: on a write: update the DB, then DELETE todos:42
```

### 7.3 Invalidation: the hard part

> "There are only two hard things in computer science: cache invalidation and naming things."

| Strategy | How | Trade-off |
|---|---|---|
| **TTL (expiry)** | Every key dies after N seconds | Simple; data may be stale up to N seconds |
| **Explicit delete on write** | After writing, delete the key (the Todo API does this) | Fresh data; you must remember to do it everywhere |
| **Versioned keys** | Key includes a version (`todos:42:v7`); bump the version on change | No delete races; old keys expire naturally |
| **Event-driven** | A change event (queue, CDC) triggers invalidation | Works across services; more machinery |

Best practice: **combine TTL + delete-on-write** so a missed invalidation still self-heals.

Eviction (when memory is full): **LRU** (drop least recently used; best default for caches) and **LFU** (drop least frequently used). In Redis: `maxmemory-policy allkeys-lru`.

### 7.4 Classic cache failures and fixes

| Problem | What happens | Fix |
|---|---|---|
| **Stampede / thundering herd** | A hot key expires; 1,000 requests all miss and hit the DB at once | Lock so only one rebuilds (`SET key NX`), serve slightly stale data meanwhile, or refresh-ahead |
| **Avalanche** | Many keys with the same TTL expire together | **Jitter**: TTL = 30 s ± random |
| **Penetration** | Requests for data that doesn't exist always miss and hit the DB (a cheap attack) | Cache the "not found" result briefly; Bloom filter |
| **Stale after replica lag** | You cache a value read from a lagging replica | Short TTLs; fill the cache from the primary when freshness matters |
| **Cache down** | Redis outage | Treat the cache as optional: catch errors and fall through to the DB (the Todo API's `cache.py` does) |

### 7.5 What to cache, and what not to

**Good:** read-heavy, rarely-changing data, expensive queries and aggregations, per-user lists, session/rate-limit counters, rendered fragments.
**Bad:** rapidly changing data where staleness is unacceptable (account balances, stock counts at checkout), data that is cheap to compute, huge blobs.

### 7.6 Hands-on: Redis, the commands, then cache-aside in Python

```bash
docker run -d --name redis-demo -p 6379:6379 redis:7-alpine
docker exec -it redis-demo redis-cli
```
Inside `redis-cli`:
```redis
SET greeting "hello"
GET greeting
SETEX todos:42 30 "[{\"title\":\"buy milk\"}]"     # value with a 30-second expiry
TTL todos:42                                        # seconds left (counts down)
DEL todos:42                                        # explicit invalidation
SET lock:todos:42 1 NX EX 5                         # NX = only if absent => a simple lock (1st caller gets OK, 2nd gets nil)
INFO stats                                          # look at keyspace_hits / keyspace_misses (your hit ratio)
```
`cache_demo.py` (`pip install redis`): cache-aside with a deliberately slow "database", TTL jitter, and stampede protection:
```python
import json, random, time
import redis

r = redis.Redis(host="localhost", port=6379, decode_responses=True)

def slow_db_query(user_id):                    # stands in for a 200 ms database query
    time.sleep(0.2)
    return [{"id": 1, "title": f"todo for user {user_id}"}]

def get_todos(user_id):
    key = f"todos:{user_id}"

    cached = r.get(key)                         # 1) look in the cache
    if cached is not None:
        return json.loads(cached), "HIT"

    # 2) miss: take a short lock so only ONE caller rebuilds the value (stampede protection)
    got_lock = r.set(f"lock:{key}", 1, nx=True, ex=5)
    if not got_lock:
        time.sleep(0.05)                        # someone else is rebuilding: wait briefly, then re-check
        cached = r.get(key)
        if cached is not None:
            return json.loads(cached), "HIT (after wait)"

    data = slow_db_query(user_id)               # 3) read the real database
    ttl = 30 + random.randint(0, 10)            #    jitter avoids synchronized expiry (avalanche)
    r.setex(key, ttl, json.dumps(data))         # 4) fill the cache
    r.delete(f"lock:{key}")
    return data, "MISS"

def update_todo(user_id):
    # ... UPDATE the database here, THEN invalidate:
    r.delete(f"todos:{user_id}")

r.delete("todos:7")
for _ in range(3):
    t = time.perf_counter()
    _, status = get_todos(7)
    print(f"{status:<6} {1000 * (time.perf_counter() - t):7.1f} ms")
update_todo(7)
t = time.perf_counter(); _, status = get_todos(7)
print(f"after write -> {status:<6} {1000 * (time.perf_counter() - t):7.1f} ms")
```
```bash
python cache_demo.py
# MISS   ~205 ms  ← went to the "database"
# HIT      ~1 ms  ← served from Redis
# HIT      ~1 ms
# after write -> MISS ~205 ms  ← invalidated, so it reloads
```
Same pattern in the Todo API: `cache.get_json(key)` → on miss read from a replica → `cache.set_json(key, items)`; every write calls `cache.delete(key)`.

**HTTP-level caching** (free speed for public data): add `Cache-Control: public, max-age=60` to responses that are the same for everyone, and put a CDN in front. Don't do that for per-user data like todo lists. Use `Cache-Control: private` or `no-store`.

Clean up: `docker rm -f redis-demo`.

---

## 8. Putting it all together

One request through the whole stack:

```mermaid
sequenceDiagram
    participant U as User
    participant LB as Load balancer
    participant API as API server (private subnet)
    participant RD as Redis
    participant RP as Read replica
    participant PR as Primary
    U->>LB: GET /api/todos (JWT)
    LB->>API: pick a healthy server
    API->>API: verify JWT (no shared session needed)
    API->>RD: GET todos:42
    alt hit
        RD-->>API: list
    else miss
        API->>RP: SELECT (read)
        RP-->>API: rows
        API->>RD: SETEX todos:42 30
    end
    API-->>LB: 200 JSON
    LB-->>U: response
    U->>LB: POST /api/todos
    LB->>API: any server
    API->>PR: INSERT (write goes to the primary)
    API->>RD: DEL todos:42
    PR-->>RP: WAL stream (async)
```

```
                 ┌────────────── VPC 10.20.0.0/16 (private network) ──────────────┐
 User ──HTTPS──► │ [Load balancer]  public entry; health checks; TLS              │
                 │      │ round-robin to healthy servers                           │
                 │ ┌────▼─────┐ ┌──────────┐ ┌──────────┐                          │
                 │ │ API 1    │ │ API 2    │ │ API 3    │  stateless (JWT)        │
                 │ └─┬──┬──┬──┘ └──────────┘ └──────────┘                          │
                 │   │  │  └──► [Redis]  cache-aside, TTL + delete-on-write         │
                 │   │  └─────► [Replica 1][Replica 2]  reads (SELECT)              │
                 │   └────────► [Primary]  writes (INSERT/UPDATE/DELETE) ──WAL──► replicas
                 └──────────────────────────────────────────────────────────────────┘
        (later, if one primary can't take the writes: shard by user_id across several primaries)
```

## 9. Cheat sheet and decision order

**Add things in this order, only when metrics demand it:**

1. **Fix the queries:** indexes, `EXPLAIN`, N+1 queries. (Free and often the biggest win.)
2. **Cache** the repeated reads (Redis).
3. **Scale the app horizontally:** stateless servers behind a load balancer.
4. **Scale the database vertically:** a bigger machine is often cheaper than complexity.
5. **Add read replicas** when reads dominate.
6. **Partition** huge tables on the same server.
7. **Shard** only when a single primary cannot handle the writes.
8. **API gateway / service split** when you actually have multiple services or external API consumers.

| Concept | One-line summary | Runnable demo |
|---|---|---|
| Load balancer | Spreads requests across identical servers; removes dead ones | §2.7: Nginx + `--scale api=3` |
| API gateway | One front door for many services: auth, limits, routing | Nginx `limit_req` snippet, §3 |
| VPC / subnet | Private network sliced into zones; control who talks to whom | §4.7: Docker `internal` networks |
| CIDR maths | `/N` = `2^(32-N)` addresses | §4.5: Python `ipaddress` |
| Read replica | Streaming copy via WAL; scales reads only | §5.5: primary + replica compose |
| Replication lag | Async replicas are slightly behind | §5.5 Experiment 4 (`pg_wal_replay_pause`) |
| Sharding | Split data by key across servers; scales writes | §6.6: three Postgres + router script |
| Resharding cost | Modulo moves ~75%; consistent hashing ~25% | §6.6 `reshard_cost.py` |
| Caching | Fast copies in memory; TTL + delete-on-write | §7.6: Redis + `cache_demo.py` |

**Further reading:** the ByteByteGo article *Scale from Zero to Millions of Users*, the PostgreSQL manual chapters on *High Availability, Load Balancing, and Replication* and *Table Partitioning*, and *Designing Data-Intensive Applications* (Kleppmann) for replication, partitioning and caching in depth.