# Todo API: Express + Turso, deployed on AWS EC2

**Stack:** Node.js 24 LTS, Express 5, Turso (hosted SQLite), PM2, Nginx, Certbot, Ubuntu on EC2.

```
Client --HTTPS:443--> Nginx --HTTP:3000--> Express (run by PM2) --HTTPS--> Turso
```

**You need:** an AWS account, a Turso account, Node.js 22 or newer on your machine, and a domain or subdomain (only for HTTPS).

---

## 1. Create the Turso database

**Dashboard:** sign in at https://app.turso.tech, create a database named `todo-db`, then copy its **URL** (`libsql://...`) and create an **auth token**.

**Or CLI:**

```bash
curl -sSfL https://get.tur.so/install.sh | bash
turso auth login
turso db create todo-db
turso db show todo-db --url
turso db tokens create todo-db
```

---

## 2. Build the API

```bash
mkdir todo-api && cd todo-api
npm init -y
npm pkg set type=module scripts.start="node server.js"
npm install express @tursodatabase/serverless
```

### Project layout

```
todo-api/
├── server.js
├── db.js
├── .env          # secrets, never commit
├── .gitignore
└── package.json
```

### `.env`

```env
TURSO_DATABASE_URL=libsql://your-database-url
TURSO_AUTH_TOKEN=your-token
PORT=3000
```

### `.gitignore`

```gitignore
node_modules
.env
```

### `db.js`

```js
import { connect } from "@tursodatabase/serverless";

process.loadEnvFile(); // built into Node, no dotenv needed

export const db = connect({
  url: process.env.TURSO_DATABASE_URL,
  authToken: process.env.TURSO_AUTH_TOKEN,
});

export async function initDb() {
  await db.run(`
    CREATE TABLE IF NOT EXISTS todos (
      id    INTEGER PRIMARY KEY AUTOINCREMENT,
      title TEXT    NOT NULL,
      done  INTEGER NOT NULL DEFAULT 0
    )
  `);
}
```

### `server.js`

```js
import express from "express";
import { db, initDb } from "./db.js";

const app = express();
app.use(express.json());

const toTodo = (row) => ({ id: row.id, title: row.title, done: Boolean(row.done) });
const isTitle = (value) => typeof value === "string" && value.trim() !== "";

app.get("/health", (req, res) => res.json({ status: "ok" }));

app.get("/todos", async (req, res) => {
  const rows = await db.all("SELECT * FROM todos ORDER BY id");
  res.json(rows.map(toTodo));
});

app.get("/todos/:id", async (req, res) => {
  const row = await db.get("SELECT * FROM todos WHERE id = ?", req.params.id);
  if (!row) return res.status(404).json({ error: "Todo not found" });
  res.json(toTodo(row));
});

app.post("/todos", async (req, res) => {
  const { title } = req.body ?? {};
  if (!isTitle(title)) return res.status(400).json({ error: "title is required" });

  const row = await db.get("INSERT INTO todos (title) VALUES (?) RETURNING *", title.trim());
  res.status(201).json(toTodo(row));
});

app.patch("/todos/:id", async (req, res) => {
  const { title, done } = req.body ?? {};
  if (title !== undefined && !isTitle(title)) {
    return res.status(400).json({ error: "title must be a non-empty string" });
  }
  if (done !== undefined && typeof done !== "boolean") {
    return res.status(400).json({ error: "done must be true or false" });
  }

  // COALESCE keeps the old value when a field is not sent
  const row = await db.get(
    "UPDATE todos SET title = COALESCE(?, title), done = COALESCE(?, done) WHERE id = ? RETURNING *",
    title?.trim() ?? null,
    done === undefined ? null : Number(done),
    req.params.id
  );
  if (!row) return res.status(404).json({ error: "Todo not found" });
  res.json(toTodo(row));
});

app.delete("/todos/:id", async (req, res) => {
  const row = await db.get("DELETE FROM todos WHERE id = ? RETURNING id", req.params.id);
  if (!row) return res.status(404).json({ error: "Todo not found" });
  res.status(204).end();
});

// Express 5 sends errors from async handlers here
app.use((err, req, res, next) => {
  console.error(err);
  const status = err.status ?? 500;
  res.status(status).json({ error: status < 500 ? "Bad request" : "Internal server error" });
});

await initDb();

const port = process.env.PORT || 3000;
// 127.0.0.1: only this machine (and so Nginx) can reach the app directly
app.listen(port, "127.0.0.1", () => console.log(`API running on port ${port}`));
```

### Test locally

```bash
npm start
```

In another terminal:

```bash
curl http://localhost:3000/health
curl -X POST http://localhost:3000/todos -H "Content-Type: application/json" -d '{"title":"Learn EC2"}'
curl http://localhost:3000/todos
curl -X PATCH http://localhost:3000/todos/1 -H "Content-Type: application/json" -d '{"done":true}'
curl -i -X DELETE http://localhost:3000/todos/1
```

### Push to GitHub

Create an empty repo on GitHub, then:

```bash
git init
git add .
git status          # check that .env is NOT listed
git commit -m "Todo API"
git branch -M main
git remote add origin https://github.com/<your-username>/todo-api.git
git push -u origin main
```

---

## 3. Launch EC2 from the AWS Console

1. Open **EC2 → Instances → Launch instances**.
2. **Name:** `todo-api`.
3. **AMI:** Ubuntu Server 24.04 LTS.
4. **Instance type:** `t3.micro` (pick one marked free tier eligible for your account).
5. **Key pair:** create new, type RSA or ED25519, `.pem` format. Download it (`todo-key.pem`).
6. **Network settings → Edit**, and set these inbound rules:

   | Type  | Port | Source    |
   |-------|------|-----------|
   | SSH   | 22   | My IP     |
   | HTTP  | 80   | 0.0.0.0/0 |
   | HTTPS | 443  | 0.0.0.0/0 |

   Do **not** open port 3000. Nginx handles public traffic.
7. **Storage:** the default 8 GB is enough.
8. **Launch instance.**

### Give it a fixed IP

**EC2 → Elastic IPs → Allocate Elastic IP address → Allocate**, then **Actions → Associate Elastic IP address** and pick your instance. Without this, the public IP changes after a stop and start.

> AWS charges for public IPv4 addresses (free tier or credits may cover it). Release the Elastic IP when you delete the project.

### Connect

```bash
chmod 400 todo-key.pem
ssh -i todo-key.pem ubuntu@<ELASTIC_IP>
```

---

## 4. Set up the server with npm

Run these on the EC2 instance.

```bash
sudo apt update && sudo apt upgrade -y

# Node.js 24 LTS (includes npm)
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt install -y nodejs git

node -v
npm -v
```

### Get the code

```bash
cd ~
git clone https://github.com/<your-username>/todo-api.git
cd todo-api
npm ci --omit=dev
```

For a private repo, Git asks for your username and a [personal access token](https://github.com/settings/tokens) as the password.

### Create `.env` on the server

```bash
nano .env        # paste the three variables, then Ctrl+O, Enter, Ctrl+X
chmod 600 .env
```

Quick check, then stop it with `Ctrl+C`:

```bash
npm start
```

---

## 5. Keep it running with PM2

```bash
sudo npm install -g pm2

pm2 start server.js --name todo-api
pm2 status
curl http://127.0.0.1:3000/health
```

Start on reboot:

```bash
pm2 startup          # it prints a "sudo env ..." command: copy and run it
pm2 save
```

Useful commands:

```bash
pm2 logs todo-api
pm2 restart todo-api
pm2 stop todo-api
```

---

## 6. Nginx reverse proxy

First, at your DNS provider, add an **A record**: `api.yourdomain.com` → `<ELASTIC_IP>`.

```bash
sudo apt install -y nginx
sudo nano /etc/nginx/sites-available/todo-api
```

Paste (use your domain):

```nginx
server {
    listen 80;
    server_name api.yourdomain.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Enable it:

```bash
sudo ln -s /etc/nginx/sites-available/todo-api /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

Test: `curl http://api.yourdomain.com/health`

> **No domain?** Set `server_name _;`, open `http://<ELASTIC_IP>/health`, and skip step 7. Certbot here needs a domain name.

---

## 7. HTTPS with Certbot

```bash
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot

sudo certbot --nginx -d api.yourdomain.com
```

Enter your email and accept the terms. Certbot gets the certificate, edits the Nginx config and sets up HTTP to HTTPS redirection.

Check automatic renewal:

```bash
sudo certbot renew --dry-run
```

Done:

```bash
curl https://api.yourdomain.com/todos
```

---

## 8. Deploying updates

Push from your machine, then on the server:

```bash
cd ~/todo-api
git pull
npm ci --omit=dev
pm2 restart todo-api
```

---

## Troubleshooting

| Problem | Check |
|---|---|
| SSH times out | Your IP changed: update the port 22 rule in the security group |
| EC2 Instance Connect (browser) fails | The "My IP" SSH rule blocks it: use `ssh` from your terminal |
| `502 Bad Gateway` | App is down: `pm2 status`, `pm2 logs todo-api` |
| App crashes on start | `.env` missing or wrong URL/token. Start PM2 from inside `todo-api/` |
| Nginx welcome page | Remove the default site, check `server_name`, reload |
| Certbot fails | DNS A record not pointing to the Elastic IP yet, or port 80 closed |

## Before real use

This API has **no authentication**, so anyone with the URL can read and delete todos. Keep test data only, or add an API key or JWT first.

## Clean up

Terminate the instance, **release the Elastic IP**, and delete the Turso database if you no longer need it.