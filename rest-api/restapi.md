# Flask REST APIs from Zero to Cloud: Docker, JWT, Neon, Droplet, AWS (EC2 and ECS) and Kubernetes

One small Python API, built up step by step and then deployed six different ways. Every cloud step is done in the web console, and every new idea is explained before it is used.

**The journey**

| Stage | What you build or learn |
|-------|-------------------------|
| 1 to 2 | How the web and REST work; your first Flask API |
| 3 | A blog API with **raw SQL** on a Postgres **Docker container** |
| 4 | Authentication with **Flask-JWT-Extended** |
| 5 | A **subprocess-based code runner** (JWT protected) using **python-dataset** |
| 6 | Swap the local database for **Neon** (only one URL changes) |
| 7 | Deploy on a **DigitalOcean Droplet** with **Pyker** as the process manager |
| 8 to 10 | **AWS**: CIDR and subnetting, a VPC with 4 subnets, IAM, EC2 in a private subnet behind a load balancer, NAT so it can reach Neon |
| 11 | **ECR + ECS (Fargate)**: delete the EC2 stuff, keep the VPC and subnets |
| 12 | **DigitalOcean Kubernetes (DOKS)** |

**Conventions in this guide**

- `UPPER_CASE` words inside commands (like `DROPLET_IP`) are placeholders you replace.
- Commands are for macOS/Linux unless marked. On Windows use PowerShell or Git Bash (Docker Desktop and WSL both work).
- Cloud resources cost money while they exist. Section 13 lists what to delete.

---

## Table of contents

1. [How the web and REST APIs work](#1-how-the-web-and-rest-apis-work)
2. [Your first Flask API](#2-your-first-flask-api)
3. [Blog API: Docker Postgres and raw SQL](#3-blog-api-docker-postgres-and-raw-sql)
4. [Adding JWT authentication](#4-adding-jwt-authentication)
5. [Code runner API with python-dataset](#5-code-runner-api-with-python-dataset)
6. [Moving the database to Neon](#6-moving-the-database-to-neon)
7. [Deploy on a DigitalOcean Droplet with Pyker](#7-deploy-on-a-digitalocean-droplet-with-pyker)
8. [AWS networking: CIDR, subnetting and the VPC](#8-aws-networking-cidr-subnetting-and-the-vpc)
9. [IAM: users, roles and policies](#9-iam-users-roles-and-policies)
10. [Deploy on EC2 in a private subnet behind a load balancer](#10-deploy-on-ec2-in-a-private-subnet-behind-a-load-balancer)
11. [Deploy with ECR and ECS (Fargate)](#11-deploy-with-ecr-and-ecs-fargate)
12. [Deploy on DigitalOcean Kubernetes](#12-deploy-on-digitalocean-kubernetes)
13. [Cleanup and what to learn next](#13-cleanup-and-what-to-learn-next)
- [Appendix A: Create an SSH key with a custom name](#appendix-a-create-an-ssh-key-with-a-custom-name)
- [Appendix B: Linux and tool commands used here](#appendix-b-linux-and-tool-commands-used-here)

---

## 1. How the web and REST APIs work

### 1.1 Client and server

A **client** (browser, phone app, `curl`) sends a **request**. A **server** (your Flask app) sends back a **response**. That is the whole model. An **API** is a server that returns *data* (usually JSON) instead of web pages, so that other programs can use it.

### 1.2 Anatomy of an HTTP request

```
POST /posts HTTP/1.1                      <- method + path
Host: api.example.com
Content-Type: application/json            <- headers (metadata)
Authorization: Bearer eyJhbGciOi...

{"title": "Hello", "body": "First post"}  <- body (optional)
```

And the response:

```
HTTP/1.1 201 Created                      <- status code
Content-Type: application/json

{"id": 1, "title": "Hello", "body": "First post"}
```

### 1.3 Methods (the verbs)

| Method | Meaning | Has body? | Safe to repeat? |
|--------|---------|-----------|-----------------|
| `GET` | Read something | no | yes |
| `POST` | Create something | yes | no (creates another each time) |
| `PUT` | Replace/update something | yes | yes |
| `DELETE` | Remove something | no | yes |

### 1.4 Status codes (the first digit tells the story)

| Code | Meaning | When you use it |
|------|---------|-----------------|
| 200 | OK | Successful read or update |
| 201 | Created | Successful `POST` that made something |
| 204 | No Content | Successful delete (nothing to return) |
| 400 | Bad Request | Client sent invalid or missing data |
| 401 | Unauthorized | Not logged in / bad credentials / bad token |
| 403 | Forbidden | Logged in, but not allowed to do this |
| 404 | Not Found | That thing does not exist |
| 409 | Conflict | e.g. email already registered |
| 500 | Server Error | Your code crashed |

Rule of thumb: **2xx** worked, **4xx** the client made a mistake, **5xx** the server made a mistake.

### 1.5 What "REST" means

REST is a set of habits for designing APIs:

1. **Resources are nouns in the URL**: `/posts`, `/posts/7`, not `/getPost` or `/deletePost`.
2. **The HTTP method is the verb**: `GET /posts/7` reads, `DELETE /posts/7` deletes.
3. **Stateless**: every request carries everything the server needs (for example the token). The server does not remember you between requests.
4. **Data travels as JSON** and status codes report the outcome.

The blog API we build looks like this:

| Request | Meaning |
|---------|---------|
| `GET /posts` | List all posts |
| `GET /posts/7` | Get post 7 |
| `POST /posts` | Create a post |
| `PUT /posts/7` | Update post 7 |
| `DELETE /posts/7` | Delete post 7 |

### 1.6 Where Flask fits

Flask is a small Python web framework. It does three jobs for you: **routing** (match a URL + method to a Python function), **parsing** (turn the request into Python objects), and **responding** (turn Python data into JSON + status code). Everything else (database, auth) you add yourself, which is why it is a good way to learn.

---

## 2. Your first Flask API

### 2.1 Setup

```bash
mkdir flask-intro && cd flask-intro
python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install Flask==3.0.3
```

A **virtual environment** (`venv`) keeps this project's packages separate from the rest of your computer.

### 2.2 Hello, API

**app.py**

```python
from flask import Flask, jsonify

app = Flask(__name__)

@app.get("/")
def home():
    return jsonify(message="Hello from Flask")
```

Run it:

```bash
flask --app app run --debug
```

Open <http://127.0.0.1:5000/> or run `curl http://127.0.0.1:5000/`. You get `{"message":"Hello from Flask"}`.

- `@app.get("/")` is a **decorator**: it tells Flask "when a `GET` request arrives for `/`, call the function below".
- `jsonify(...)` turns Python data into a JSON response with the right headers.
- `--debug` reloads the server when you save the file and shows detailed errors. Never use debug mode in production.
- On macOS, port 5000 can be taken by AirPlay. Use `--port 5001` if you see "address already in use".

### 2.3 A tiny notes API (no database yet)

This shows every Flask feature you need: path parameters, query parameters, JSON bodies, and status codes. Data lives in a Python list, so it disappears when the server restarts.

```python
from flask import Flask, jsonify, request

app = Flask(__name__)

notes = []          # our fake "database"
next_id = 1


@app.get("/notes")
def list_notes():
    # Query parameter: /notes?q=milk
    q = request.args.get("q")
    if q:
        return jsonify([n for n in notes if q.lower() in n["text"].lower()])
    return jsonify(notes)


@app.get("/notes/<int:note_id>")           # path parameter, converted to int
def get_note(note_id):
    for n in notes:
        if n["id"] == note_id:
            return jsonify(n)
    return jsonify(error="Note not found"), 404


@app.post("/notes")
def create_note():
    global next_id
    data = request.get_json(silent=True) or {}      # JSON body (or {} if missing/invalid)
    text = data.get("text")
    if not text:
        return jsonify(error="text is required"), 400

    note = {"id": next_id, "text": text}
    next_id += 1
    notes.append(note)
    return jsonify(note), 201                       # body, status code


@app.delete("/notes/<int:note_id>")
def delete_note(note_id):
    for n in notes:
        if n["id"] == note_id:
            notes.remove(n)
            return "", 204
    return jsonify(error="Note not found"), 404
```

Try it:

```bash
curl -s -X POST http://127.0.0.1:5000/notes \
  -H "Content-Type: application/json" -d '{"text":"buy milk"}'

curl -s http://127.0.0.1:5000/notes
curl -s "http://127.0.0.1:5000/notes?q=milk"
curl -s http://127.0.0.1:5000/notes/1
curl -i -X DELETE http://127.0.0.1:5000/notes/1        # 204
curl -i -X POST http://127.0.0.1:5000/notes -H "Content-Type: application/json" -d '{}'   # 400
```

What to notice:

| Piece | Meaning |
|-------|---------|
| `request.args` | Query string values (`?q=milk`) |
| `request.get_json(silent=True)` | The JSON body; `None` instead of a crash if it is invalid |
| `<int:note_id>` | Part of the URL captured as a variable; `int:` rejects non-numbers with a 404 |
| `return body, status` | A Flask view can return a tuple of response and status code |
| `-H "Content-Type: application/json"` | Tells the server the body is JSON; always send it with `-d` |

The in-memory list is the limitation: restart the server and the notes are gone, and two server processes would not share them. That is why next we add a real database.

---

## 3. Blog API: Docker Postgres and raw SQL

### 3.1 Run Postgres in a Docker container

Install Docker Desktop (Windows/macOS) or Docker Engine (Linux) from <https://docs.docker.com/get-docker/>, then:

```bash
docker run --name blog-pg \
  -e POSTGRES_USER=blog \
  -e POSTGRES_PASSWORD=blogpass \
  -e POSTGRES_DB=blogdb \
  -p 5432:5432 \
  -v blog_pgdata:/var/lib/postgresql/data \
  -d postgres:16
```

| Flag | Meaning |
|------|---------|
| `--name blog-pg` | A name so you can refer to the container later |
| `-e ...` | Environment variables the Postgres image reads to create the user, password and database |
| `-p 5432:5432` | Map your computer's port 5432 to the container's port 5432 |
| `-v blog_pgdata:/var/lib/postgresql/data` | A **volume**: data survives if you remove the container |
| `-d` | Run in the background |

Handy container commands:

```bash
docker ps                          # running containers
docker logs blog-pg                # Postgres output
docker stop blog-pg                # stop it
docker start blog-pg               # start it again (data is kept)
docker exec -it blog-pg psql -U blog -d blogdb    # open a SQL prompt inside
```

### 3.2 Create the table

Save as **schema.sql** in your project folder:

```sql
CREATE TABLE IF NOT EXISTS posts (
    id         BIGSERIAL PRIMARY KEY,
    title      TEXT NOT NULL,
    body       TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Load it into the container:

```bash
# macOS / Linux / Git Bash
docker exec -i blog-pg psql -U blog -d blogdb < schema.sql

# Windows PowerShell
Get-Content schema.sql | docker exec -i blog-pg psql -U blog -d blogdb
```

`BIGSERIAL PRIMARY KEY` means "an automatically increasing unique id".

### 3.3 Project files

```
blog-api/
├── app.py
├── schema.sql
├── requirements.txt
├── .env            <- secrets, never commit
└── .gitignore
```

**requirements.txt**

```
Flask==3.0.3
Flask-JWT-Extended==4.7.1
psycopg[binary]==3.2.3
python-dotenv==1.0.1
```

**.gitignore**

```
.env
venv/
__pycache__/
```

**.env**

```
DATABASE_URL=postgresql://blog:blogpass@localhost:5432/blogdb
JWT_SECRET_KEY=change-me-later
```

```bash
mkdir blog-api && cd blog-api
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

The URL format is `postgresql://USER:PASSWORD@HOST:PORT/DATABASE`.

### 3.4 What "raw SQL" means

Instead of an ORM or a helper library, we write the SQL text ourselves and send it to Postgres with the **psycopg** driver. Three rules:

1. **Always pass values separately** using `%s` placeholders. The SQL text and the values travel apart, so user input can never become SQL.

   ```python
   # BAD  (SQL injection):  f"SELECT * FROM posts WHERE id = {post_id}"
   # GOOD:                  conn.execute("SELECT * FROM posts WHERE id = %s", (post_id,))
   ```
2. **Writes need a commit.** `with psycopg.connect(...) as conn:` commits automatically when the block ends without an error, rolls back if there was an error, and closes the connection.
3. **`row_factory=dict_row`** makes each row a dictionary (`row["title"]`) instead of a tuple (`row[1]`).

### 3.5 The blog API (no authentication yet)

**app.py**

```python
import os

import psycopg
from psycopg.rows import dict_row
from dotenv import load_dotenv
from flask import Flask, request, jsonify

load_dotenv()

app = Flask(__name__)
DATABASE_URL = os.environ["DATABASE_URL"]


@app.get("/")
def health():
    return jsonify(status="Ok")


@app.get("/posts")
def list_posts():
    with psycopg.connect(DATABASE_URL, row_factory=dict_row) as conn:
        rows = conn.execute(
            "SELECT id, title, body, created_at FROM posts ORDER BY id DESC"
        ).fetchall()
    return jsonify(rows)


@app.get("/posts/<int:post_id>")
def get_post(post_id):
    with psycopg.connect(DATABASE_URL, row_factory=dict_row) as conn:
        row = conn.execute(
            "SELECT id, title, body, created_at FROM posts WHERE id = %s",
            (post_id,),
        ).fetchone()
    if row is None:
        return jsonify(error="Post not found"), 404
    return jsonify(row)


@app.post("/posts")
def create_post():
    data = request.get_json(silent=True) or {}
    title, body = data.get("title"), data.get("body")
    if not title or not body:
        return jsonify(error="title and body are required"), 400

    with psycopg.connect(DATABASE_URL, row_factory=dict_row) as conn:
        row = conn.execute(
            "INSERT INTO posts (title, body) VALUES (%s, %s) "
            "RETURNING id, title, body, created_at",
            (title, body),
        ).fetchone()
    return jsonify(row), 201


@app.put("/posts/<int:post_id>")
def update_post(post_id):
    data = request.get_json(silent=True) or {}
    title, body = data.get("title"), data.get("body")
    if not title or not body:
        return jsonify(error="title and body are required"), 400

    with psycopg.connect(DATABASE_URL, row_factory=dict_row) as conn:
        row = conn.execute(
            "UPDATE posts SET title = %s, body = %s WHERE id = %s "
            "RETURNING id, title, body, created_at",
            (title, body, post_id),
        ).fetchone()
    if row is None:
        return jsonify(error="Post not found"), 404
    return jsonify(row)


@app.delete("/posts/<int:post_id>")
def delete_post(post_id):
    with psycopg.connect(DATABASE_URL) as conn:
        cur = conn.execute("DELETE FROM posts WHERE id = %s", (post_id,))
        deleted = cur.rowcount          # how many rows were removed
    if deleted == 0:
        return jsonify(error="Post not found"), 404
    return "", 204


if __name__ == "__main__":
    app.run(port=5000, debug=True)
```

`RETURNING ...` makes Postgres give back the row it just inserted or updated, so you don't need a second query.

Run and test:

```bash
python app.py

curl -s -X POST http://127.0.0.1:5000/posts -H "Content-Type: application/json" \
  -d '{"title":"Hello","body":"My first post"}'
curl -s http://127.0.0.1:5000/posts
curl -s -X PUT http://127.0.0.1:5000/posts/1 -H "Content-Type: application/json" \
  -d '{"title":"Hello again","body":"Edited"}'
curl -i -X DELETE http://127.0.0.1:5000/posts/1
```

Check the data really lives in Postgres:

```bash
docker exec -it blog-pg psql -U blog -d blogdb -c "SELECT * FROM posts;"
```

Stop the Flask server, start it again, and `GET /posts`: the data is still there. That is the difference from section 2.

The problem now: **anybody can create, edit and delete any post.** Next we fix that.

---

## 4. Adding JWT authentication

### 4.1 The idea

After login, the server gives the client a **token**. The client sends it with every request. The server checks the token and knows who is calling, **without a database lookup**.

A token has 3 parts: `HEADER . PAYLOAD . SIGNATURE`

| Part | Example (decoded) | Meaning |
|------|-------------------|---------|
| Header | `{"alg":"HS256","typ":"JWT"}` | How it was signed |
| Payload | `{"sub":"12","exp":1760000900,...}` | **sub** = user id, **exp** = expiry time |
| Signature | `HMAC-SHA256(header + "." + payload, SECRET_KEY)` | A fingerprint made with the server's secret |

The payload is only **encoded**, not encrypted: anyone can read it (paste a token into [jwt.io](https://jwt.io)). Never put passwords in a token.

**Why tampering fails.** If you change `"sub":"12"` to `"sub":"1"`, the server recalculates the signature from what you sent using its secret key. The result differs from the signature in your token, so the request is rejected. You can't forge a valid signature without the secret, and only the server has it.

The same check in plain Python:

```python
import hmac, hashlib, base64

def b64e(raw):
    return base64.urlsafe_b64encode(raw).rstrip(b"=").decode()

secret = "THE_SECRET_KEY"
head, payload, real_signature = token.split(".")
expected = b64e(hmac.new(secret.encode(), f"{head}.{payload}".encode(), hashlib.sha256).digest())
print(expected == real_signature)     # True only if nobody changed the token
```

**Honest limitation:** if someone *steals* a real token, they can use it until it expires. The signature stops *forging*, not *theft*. That is why tokens expire (Flask-JWT-Extended's default is **15 minutes**) and why real apps use HTTPS.

What the library returns by default (you write no code for these; `@jwt_required()` handles it):

| Situation | Status | Body |
|-----------|--------|------|
| No `Authorization` header | 401 | `{"msg":"Missing Authorization Header"}` |
| Token changed (bad signature) | 422 | `{"msg":"Signature verification failed"}` |
| Token expired | 401 | `{"msg":"Token has expired"}` |

### 4.2 Passwords: never store the real one

We store a **hash** (a one-way scramble) using Werkzeug, which Flask already installed:

```python
from werkzeug.security import generate_password_hash, check_password_hash

h = generate_password_hash("supersecret1")       # store this
check_password_hash(h, "supersecret1")           # True
check_password_hash(h, "wrong")                  # False
```

### 4.3 New schema

We need a `users` table, and each post now belongs to an author. This is development data, so we drop and recreate `posts`. Replace **schema.sql**:

```sql
DROP TABLE IF EXISTS posts;

CREATE TABLE IF NOT EXISTS users (
    id            BIGSERIAL PRIMARY KEY,
    name          TEXT NOT NULL,
    email         TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE posts (
    id         BIGSERIAL PRIMARY KEY,
    title      TEXT NOT NULL,
    body       TEXT NOT NULL,
    author_id  BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

`REFERENCES users(id)` is a **foreign key**: Postgres refuses a post whose author doesn't exist.

```bash
docker exec -i blog-pg psql -U blog -d blogdb < schema.sql
```

Generate a real secret for `.env`:

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(64))"
```

### 4.4 The authenticated blog API

Reading posts stays public. Creating, editing and deleting require a token, and only the **author** may edit or delete their own post.

**app.py** (complete file, replace the old one)

```python
import os

import psycopg
from psycopg.rows import dict_row
from dotenv import load_dotenv
from flask import Flask, request, jsonify
from flask_jwt_extended import (
    JWTManager, create_access_token, jwt_required, get_jwt_identity,
)
from werkzeug.security import generate_password_hash, check_password_hash

load_dotenv()

app = Flask(__name__)
app.config["JWT_SECRET_KEY"] = os.environ["JWT_SECRET_KEY"]   # signs every token
jwt = JWTManager(app)

DATABASE_URL = os.environ["DATABASE_URL"]


@app.get("/")
def health():
    return jsonify(status="Ok")


# ---------------- Auth ----------------
@app.post("/auth/signup")
def signup():
    data = request.get_json(silent=True) or {}
    name, email, password = data.get("name"), data.get("email"), data.get("password")
    if not name or not email or not password:
        return jsonify(error="name, email and password are required"), 400

    password_hash = generate_password_hash(password)

    try:
        with psycopg.connect(DATABASE_URL, row_factory=dict_row) as conn:
            user = conn.execute(
                "INSERT INTO users (name, email, password_hash) VALUES (%s, %s, %s) "
                "RETURNING id, name, email",
                (name, email.lower(), password_hash),
            ).fetchone()
    except psycopg.errors.UniqueViolation:
        return jsonify(error="Email already registered"), 409

    return jsonify(message="User created", user=user), 201


@app.post("/auth/login")
def login():
    data = request.get_json(silent=True) or {}
    email = data.get("email") or ""
    password = data.get("password") or ""

    with psycopg.connect(DATABASE_URL, row_factory=dict_row) as conn:
        user = conn.execute(
            "SELECT id, password_hash FROM users WHERE email = %s",
            (email.lower(),),
        ).fetchone()

    # Same message for "no such user" and "wrong password"
    if user is None or not check_password_hash(user["password_hash"], password):
        return jsonify(error="Invalid email or password"), 401

    token = create_access_token(identity=str(user["id"]))     # identity must be a string
    return jsonify(access_token=token)


@app.get("/auth/me")
@jwt_required()
def me():
    user_id = int(get_jwt_identity())          # the "sub" claim of the verified token
    with psycopg.connect(DATABASE_URL, row_factory=dict_row) as conn:
        user = conn.execute(
            "SELECT id, name, email FROM users WHERE id = %s", (user_id,)
        ).fetchone()
    if user is None:
        return jsonify(error="User not found"), 404
    return jsonify(user)


# ---------------- Posts ----------------
POST_SELECT = (
    "SELECT p.id, p.title, p.body, p.created_at, p.author_id, u.name AS author "
    "FROM posts p JOIN users u ON u.id = p.author_id "
)


@app.get("/posts")
def list_posts():
    with psycopg.connect(DATABASE_URL, row_factory=dict_row) as conn:
        rows = conn.execute(POST_SELECT + "ORDER BY p.id DESC").fetchall()
    return jsonify(rows)


@app.get("/posts/<int:post_id>")
def get_post(post_id):
    with psycopg.connect(DATABASE_URL, row_factory=dict_row) as conn:
        row = conn.execute(POST_SELECT + "WHERE p.id = %s", (post_id,)).fetchone()
    if row is None:
        return jsonify(error="Post not found"), 404
    return jsonify(row)


@app.post("/posts")
@jwt_required()
def create_post():
    user_id = int(get_jwt_identity())
    data = request.get_json(silent=True) or {}
    title, body = data.get("title"), data.get("body")
    if not title or not body:
        return jsonify(error="title and body are required"), 400

    with psycopg.connect(DATABASE_URL, row_factory=dict_row) as conn:
        row = conn.execute(
            "INSERT INTO posts (title, body, author_id) VALUES (%s, %s, %s) "
            "RETURNING id, title, body, author_id, created_at",
            (title, body, user_id),
        ).fetchone()
    return jsonify(row), 201


@app.put("/posts/<int:post_id>")
@jwt_required()
def update_post(post_id):
    user_id = int(get_jwt_identity())
    data = request.get_json(silent=True) or {}
    title, body = data.get("title"), data.get("body")
    if not title or not body:
        return jsonify(error="title and body are required"), 400

    with psycopg.connect(DATABASE_URL, row_factory=dict_row) as conn:
        post = conn.execute(
            "SELECT author_id FROM posts WHERE id = %s", (post_id,)
        ).fetchone()
        if post is None:
            return jsonify(error="Post not found"), 404
        if post["author_id"] != user_id:
            return jsonify(error="You can only edit your own posts"), 403

        row = conn.execute(
            "UPDATE posts SET title = %s, body = %s WHERE id = %s "
            "RETURNING id, title, body, author_id, created_at",
            (title, body, post_id),
        ).fetchone()
    return jsonify(row)


@app.delete("/posts/<int:post_id>")
@jwt_required()
def delete_post(post_id):
    user_id = int(get_jwt_identity())
    with psycopg.connect(DATABASE_URL, row_factory=dict_row) as conn:
        post = conn.execute(
            "SELECT author_id FROM posts WHERE id = %s", (post_id,)
        ).fetchone()
        if post is None:
            return jsonify(error="Post not found"), 404
        if post["author_id"] != user_id:
            return jsonify(error="You can only delete your own posts"), 403
        conn.execute("DELETE FROM posts WHERE id = %s", (post_id,))
    return "", 204


if __name__ == "__main__":
    app.run(port=5000, debug=True)
```

Key points:

- **`create_access_token(identity=...)`** builds and signs the token.
- **`@jwt_required()`** reads `Authorization: Bearer <token>`, checks signature and expiry, and rejects the request if anything is wrong.
- **`get_jwt_identity()`** returns the `sub` claim. You can trust it because the signature was already verified, so the client can't claim to be someone else.
- **401 vs 403:** 401 means "we don't know who you are", 403 means "we know who you are, and you may not do this".

### 4.5 Test it

```bash
B=http://127.0.0.1:5000

curl -s -X POST $B/auth/signup -H "Content-Type: application/json" \
  -d '{"name":"Asha","email":"asha@example.com","password":"supersecret1"}'

curl -s -X POST $B/auth/login -H "Content-Type: application/json" \
  -d '{"email":"asha@example.com","password":"supersecret1"}'
# copy the access_token

TOKEN="paste_token_here"

curl -i -X POST $B/posts -H "Content-Type: application/json" \
  -d '{"title":"No token","body":"x"}'                      # 401 Missing Authorization Header

curl -s -X POST $B/posts -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"Hello","body":"My first authenticated post"}'

curl -s $B/posts
```

To test the 403, sign up a second user (`ben@example.com`), log in as Ben and try `PUT /posts/1` with Ben's token.

GUI option: **Postman** -> Authorization tab -> *Bearer Token*.

### 4.6 Try to break the token (class demo)

Save as **tamper.py** (standard library only):

```python
import base64, json, sys

token = sys.argv[1]
header, payload, signature = token.split(".")

def b64decode(s):
    return base64.urlsafe_b64decode(s + "=" * (-len(s) % 4))

def b64encode(b):
    return base64.urlsafe_b64encode(b).rstrip(b"=").decode()

data = json.loads(b64decode(payload))
print("Original payload:", data)

data["sub"] = "1"                                   # pretend to be user 1
fake_payload = b64encode(json.dumps(data).encode())
print("\nTampered token:")
print(header + "." + fake_payload + "." + signature)    # old signature, new payload
```

```bash
python tamper.py "$TOKEN"
curl -i http://127.0.0.1:5000/auth/me -H "Authorization: Bearer <tampered token>"
# -> 422  {"msg":"Signature verification failed"}
```

More experiments: paste a token into jwt.io and try a wrong secret vs the right one; set `app.config["JWT_ACCESS_TOKEN_EXPIRES"] = timedelta(seconds=20)` (import `timedelta` from `datetime`) and watch the token expire; run a second server with a *different* `JWT_SECRET_KEY` and show that it rejects tokens from the first.

---

## 5. Code runner API with python-dataset

Now a new project. Users sign up, log in, and send Python code to `POST /execute`. The server runs it in a separate process and returns the output. Every run is saved, so users can list their history.

Two new ideas:

1. **`subprocess`**: run another program (here, Python) from inside your program.
2. **python-dataset**: a small library that lets you use Postgres with plain Python dictionaries, without writing SQL for everyday work. (You can still drop to raw SQL when you want, and we will.)

### 5.1 What `subprocess` does

```python
import subprocess, sys

result = subprocess.run(
    [sys.executable, "script.py"],   # the command, as a list (no shell, no injection)
    capture_output=True,             # collect stdout and stderr instead of printing them
    text=True,                       # give us strings, not bytes
    timeout=5,                       # kill it if it runs longer than 5 seconds
)
print(result.stdout, result.stderr, result.returncode)
```

`returncode` is `0` when the script succeeded and non-zero when it crashed.

Our safety measures (a **speed bump, not a sandbox**):

| Measure | Why |
|---------|-----|
| A fresh temporary folder per run | Scripts can't clutter or read each other's files by accident |
| `timeout=5` | Stops infinite loops |
| `env={"PATH": ...}` | The child process can't read our `DATABASE_URL` or `JWT_SECRET_KEY` from its environment |
| `ulimit` limits (CPU time, memory, file size) | A greedy script can't eat the whole machine |
| Output truncated to 10,000 characters | `print("x" * 10**9)` can't blow up the response |
| Code length limit and JWT login | Only signed-up users can run anything |

> **`/execute` is dangerous.** Code from users runs *as the same OS user as your app*, so it can still read files the app can read, use the network, and so on. Treat everything in this guide that exposes it as a **short demo on throwaway machines**. A real service runs user code in a locked-down container or microVM with no network.

### 5.2 Project setup

```
runner-api/
├── app.py
├── schema.sql
├── requirements.txt
├── Dockerfile          <- used later (section 11 and 12)
├── .env                <- never commit
└── .gitignore
```

**requirements.txt**

```
Flask==3.0.3
Flask-JWT-Extended==4.7.1
dataset==1.6.2
SQLAlchemy==1.4.54
psycopg2-binary==2.9.9
python-dotenv==1.0.1
waitress==3.0.0
```

Why those extras: `dataset` is built on **SQLAlchemy** and talks to Postgres through **psycopg2**. We pin SQLAlchemy to the 1.4 series because it is the version dataset 1.6 is known to work with. **waitress** is a real production-grade server written in pure Python, so we don't run Flask's development server on the cloud machines.

**.gitignore**

```
.env
venv/
__pycache__/
```

### 5.3 A local database for this project

Reuse the Postgres container from section 3 and add a second database:

```bash
docker start blog-pg        # if it is not running
docker exec -it blog-pg psql -U blog -d blogdb -c "CREATE DATABASE runnerdb;"
```

**schema.sql**

```sql
CREATE TABLE IF NOT EXISTS users (
    id            BIGSERIAL PRIMARY KEY,
    name          TEXT NOT NULL,
    email         TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE IF NOT EXISTS runs (
    id         BIGSERIAL PRIMARY KEY,
    user_id    BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    code       TEXT NOT NULL,
    stdout     TEXT,
    stderr     TEXT,
    exit_code  INTEGER,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

```bash
docker exec -i blog-pg psql -U blog -d runnerdb < schema.sql
# Windows PowerShell:  Get-Content schema.sql | docker exec -i blog-pg psql -U blog -d runnerdb
```

**.env**

```
DATABASE_URL=postgresql://blog:blogpass@localhost:5432/runnerdb
JWT_SECRET_KEY=PASTE_A_LONG_RANDOM_STRING
PORT=5000
```

```bash
mkdir runner-api && cd runner-api
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

### 5.4 The dataset cheat sheet

```python
import dataset
db = dataset.connect("postgresql://USER:PASS@HOST/DB")
users = db["users"]                                  # a table object
```

| You want | dataset call | SQL it runs |
|----------|--------------|-------------|
| Insert (returns the new id) | `users.insert({"name": "Asha", "email": "a@x.com"})` | `INSERT INTO users ...` |
| One row | `users.find_one(email="a@x.com")` | `SELECT ... WHERE email = ... LIMIT 1` |
| Many rows | `users.find(user_id=7, order_by="-id", _limit=20)` | `SELECT ... ORDER BY id DESC LIMIT 20` |
| Update | `users.update({"id": 1, "name": "New"}, ["id"])` | `UPDATE ... SET name=... WHERE id=1` |
| Delete | `users.delete(id=1)` | `DELETE ... WHERE id = 1` |
| Raw SQL | `db.query("SELECT ... WHERE id = :id", id=1)` | whatever you wrote |

Rows come back as dictionary-like objects, and values are always sent as parameters, so these calls are injection-safe too (that includes the `:id` placeholders in `db.query`).

Two behaviours worth knowing: if a table does **not** exist, dataset will quietly create it (and add columns as you insert new keys). We create our tables ourselves in `schema.sql` so we control the types and constraints. And `db.query(...)` returns a lazy result: wrap it in `list(...)` to actually run and read it.

### 5.5 The code

**app.py**

```python
import os
import sys
import time
import shutil
import socket
import tempfile
import subprocess

from dotenv import load_dotenv
load_dotenv()

import dataset
from sqlalchemy.exc import IntegrityError
from flask import Flask, request, jsonify
from flask_jwt_extended import JWTManager, create_access_token, jwt_required, get_jwt_identity
from werkzeug.security import generate_password_hash, check_password_hash
from waitress import serve

app = Flask(__name__)
app.config["JWT_SECRET_KEY"] = os.environ["JWT_SECRET_KEY"]     # must be identical on every server
jwt = JWTManager(app)

DATABASE_URL = os.environ["DATABASE_URL"]
HOSTNAME = socket.gethostname()      # droplet name, EC2 hostname, container id or pod name

# pool_pre_ping: test a connection before using it (cloud databases close idle ones)
# pool_recycle:  replace connections older than 5 minutes
db = dataset.connect(
    DATABASE_URL,
    engine_kwargs={"pool_pre_ping": True, "pool_recycle": 300},
)
users = db["users"]
runs = db["runs"]

MAX_CODE_CHARS = 10_000
MAX_OUTPUT_CHARS = 10_000
# Applied inside a shell right before Python starts: 5s CPU, 512 MB memory, ~1 MB files
LIMITS = "ulimit -t 5; ulimit -v 524288; ulimit -f 2048;"


@app.after_request
def add_server_header(response):
    response.headers["X-Served-By"] = HOSTNAME       # shows which machine answered
    return response


# ---------------- Public routes ----------------
@app.get("/")
def health():
    return jsonify(status="Ok", host=HOSTNAME)


@app.get("/health/db")
def health_db():
    start = time.perf_counter()
    list(db.query("SELECT 1"))                      # raw SQL, one round trip
    ms = round((time.perf_counter() - start) * 1000, 1)
    return jsonify(status="Ok", host=HOSTNAME, db_ms=ms)


@app.post("/auth/signup")
def signup():
    data = request.get_json(silent=True) or {}
    name, email, password = data.get("name"), data.get("email"), data.get("password")
    if not name or not email or not password:
        return jsonify(error="name, email and password are required"), 400

    email = email.lower()
    if users.find_one(email=email):
        return jsonify(error="Email already registered"), 409

    try:
        user_id = users.insert(dict(
            name=name,
            email=email,
            password_hash=generate_password_hash(password),
        ))
    except IntegrityError:              # two signups at the same moment: the UNIQUE constraint wins
        return jsonify(error="Email already registered"), 409

    return jsonify(message="User created", user={"id": user_id, "name": name, "email": email}), 201


@app.post("/auth/login")
def login():
    data = request.get_json(silent=True) or {}
    email = (data.get("email") or "").lower()
    password = data.get("password") or ""

    user = users.find_one(email=email)               # None if there is no such user
    if user is None or not check_password_hash(user["password_hash"], password):
        return jsonify(error="Invalid email or password"), 401

    token = create_access_token(identity=str(user["id"]))
    return jsonify(access_token=token)


# ---------------- Protected routes ----------------
@app.get("/auth/me")
@jwt_required()
def me():
    user = users.find_one(id=int(get_jwt_identity()))
    if user is None:
        return jsonify(error="User not found"), 404
    return jsonify(id=user["id"], name=user["name"], email=user["email"])


@app.post("/execute")
@jwt_required()
def execute():
    user_id = int(get_jwt_identity())
    data = request.get_json(silent=True) or {}
    code = data.get("code")

    if not code or not isinstance(code, str):
        return jsonify(error="Please provide code to run"), 400
    if len(code) > MAX_CODE_CHARS:
        return jsonify(error=f"Code is longer than {MAX_CODE_CHARS} characters"), 413

    tmp_dir = tempfile.mkdtemp()
    try:
        with open(os.path.join(tmp_dir, "script.py"), "w") as f:
            f.write(code)

        try:
            result = subprocess.run(
                ["/bin/sh", "-c", LIMITS + ' exec "$0" script.py', sys.executable],
                cwd=tmp_dir,
                capture_output=True,
                text=True,
                errors="replace",
                timeout=5,                              # wall-clock limit
                env={"PATH": "/usr/bin:/bin"},          # hide DATABASE_URL and JWT_SECRET_KEY
            )
        except subprocess.TimeoutExpired:
            runs.insert(dict(user_id=user_id, code=code, stdout="",
                             stderr="Timed out after 5 seconds", exit_code=-1))
            return jsonify(error="Code took longer than 5 seconds"), 408

        stdout = result.stdout[:MAX_OUTPUT_CHARS]
        stderr = result.stderr[:MAX_OUTPUT_CHARS]
        run_id = runs.insert(dict(user_id=user_id, code=code, stdout=stdout,
                                  stderr=stderr, exit_code=result.returncode))
        return jsonify(run_id=run_id, exit_code=result.returncode, stdout=stdout, stderr=stderr)
    finally:
        shutil.rmtree(tmp_dir, ignore_errors=True)


@app.get("/runs")
@jwt_required()
def my_runs():
    user_id = int(get_jwt_identity())
    rows = list(runs.find(user_id=user_id, order_by="-id", _limit=20))   # newest 20
    return jsonify(rows)


@app.get("/runs/stats")
@jwt_required()
def run_stats():
    user_id = int(get_jwt_identity())
    # When SQL is clearer than the dataset helpers, just write SQL:
    rows = list(db.query(
        "SELECT count(*) AS total, "
        "       count(*) FILTER (WHERE exit_code = 0) AS succeeded "
        "FROM runs WHERE user_id = :uid",
        uid=user_id,
    ))
    return jsonify(rows[0])


if __name__ == "__main__":
    serve(app, host="0.0.0.0", port=int(os.getenv("PORT", "5000")), threads=8)
```

How the pieces fit:

- **`users.insert(...)`** returns the new row's id (Postgres generated it).
- **`@jwt_required()` + `get_jwt_identity()`** are exactly as in section 4. The user id comes from the verified token, never from the request body, so a user can only ever see their own runs.
- **`["/bin/sh", "-c", LIMITS + ' exec "$0" script.py', sys.executable]`**: starts a shell, applies the `ulimit` limits, then `exec` *replaces* the shell with Python, so the timeout kills Python directly. `$0` is the last list item (the path to our Python).
- **`serve(app, ...)`** is waitress: a multi-threaded production server. Each request runs in one of 8 threads, which also means 8 simultaneous `/execute` calls at most.

### 5.6 Test locally

```bash
python app.py
```

```bash
B=http://127.0.0.1:5000

curl -s -X POST $B/auth/signup -H "Content-Type: application/json" \
  -d '{"name":"Asha","email":"asha@example.com","password":"supersecret1"}'

curl -s -X POST $B/auth/login -H "Content-Type: application/json" \
  -d '{"email":"asha@example.com","password":"supersecret1"}'

TOKEN="paste_token_here"

curl -s -X POST $B/execute -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -d '{"code":"print(2+2)"}'

curl -s -X POST $B/execute -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -d '{"code":"while True: pass"}'     # 408 after ~5s

curl -s -X POST $B/execute -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"code":"import os; print(os.environ.get(\"JWT_SECRET_KEY\"))"}'    # prints None: secrets are hidden

curl -s $B/runs -H "Authorization: Bearer $TOKEN"
curl -s $B/runs/stats -H "Authorization: Bearer $TOKEN"
curl -i $B/execute                                                         # 405: GET not allowed
curl -i -X POST $B/execute -H "Content-Type: application/json" -d '{}'     # 401: no token
```

Look at the data: `docker exec -it blog-pg psql -U blog -d runnerdb -c "SELECT id, user_id, exit_code, left(code, 30) FROM runs;"`.

---

## 6. Moving the database to Neon

[Neon](https://neon.tech) is Postgres in the cloud. Your Droplets, EC2 instances and pods can all reach it, because it has a public address. **The only thing that changes in your app is `DATABASE_URL`.**

1. Create a project at neon.tech. Pick the region closest to where you will run the servers.
2. Click **Connect** and copy the connection string. It looks like:

   ```
   postgresql://USER:PASSWORD@ep-xxxx.REGION.aws.neon.tech/neondb?sslmode=require
   ```

   Use the normal (non-pooled) connection string. If the string contains `&channel_binding=require` and you get an SSL error, delete that part.
3. Open **SQL Editor** in the Neon dashboard, paste the contents of `schema.sql`, and run it. Your local data does not move by itself; Neon starts empty.
4. Change `.env`:

   ```
   DATABASE_URL=postgresql://USER:PASSWORD@ep-xxxx.REGION.aws.neon.tech/neondb?sslmode=require
   ```
5. Run `python app.py` again and repeat the tests from 5.6. Check Neon's **Tables** page to see the new rows.

Things to know:

- **`sslmode=require`**: Neon only accepts encrypted connections.
- **Scale to zero.** On the free tier the database sleeps when idle, so the first request after a pause can take a second or two. This is also why we set `pool_pre_ping`: connections that Neon closed while sleeping are replaced automatically instead of causing an error.
- **Latency.** Every query is now a trip over the internet. Check `GET /health/db`: the `db_ms` value grows with the distance between your server and Neon. It is a great way to see why "put the app close to the database" matters.
- **Where the settings live** from here on:

| Setting | Local | Droplet / EC2 | ECS | Kubernetes |
|---------|-------|---------------|-----|------------|
| `DATABASE_URL`, `JWT_SECRET_KEY` | `.env` file | `.env` file (or systemd) | SSM Parameter Store, injected into the task | Kubernetes Secret |

Never commit these values, never bake them into a Docker image.

---

## 7. Deploy on a DigitalOcean Droplet with Pyker

A **Droplet** is a virtual machine you rent. We will put the code on it, run it, and keep it running with **Pyker**.

### 7.1 What a process manager does

If you start `python app.py` in an SSH terminal, the app is tied to that terminal. Close the terminal or lose Wi-Fi and the app dies. A **process manager** runs the program in the background, remembers it, collects its logs, and (optionally) restarts it when it crashes.

**Pyker** is a lightweight process manager for Python scripts (think PM2, but for Python). Its main commands:

| Command | What it does |
|---------|--------------|
| `pyker start NAME script.py --venv ./venv` | Run a script in the background under a name, using that virtual environment |
| `pyker start ... --auto-restart` | Restart it if it crashes |
| `pyker list` | Show all managed processes |
| `pyker logs NAME -f` | Follow its logs live (`Ctrl+C` to stop watching) |
| `pyker restart NAME` | Restart it (after a code or config change) |
| `pyker stop NAME` | Stop it |

> Pyker is a small project; run `pyker --help` on your server for the exact options in the version you install. I could not confirm that Pyker brings your app back after a **server reboot**, so treat that as *not* covered. Section 10 uses `systemd` on AWS, which does handle reboots.

### 7.2 Put the code on GitHub

```bash
cd runner-api
git init && git add . && git commit -m "code runner api"
git remote add origin https://github.com/YOU/runner-api.git
git push -u origin main
```

Check that `.env` is **not** in the repository. (Appendix B explains these git commands.)

### 7.3 SSH key

Follow [Appendix A](#appendix-a-create-an-ssh-key-with-a-custom-name) to create a key named `do_runner` and add the public key in DigitalOcean (**Settings -> Security -> SSH Keys**).

### 7.4 Create the Droplet and firewall

**Create -> Droplets**:

| Setting | Value |
|---------|-------|
| Region | Bangalore (BLR1), or the one closest to you and to Neon |
| Image | Ubuntu 24.04 LTS |
| Size | Basic, the smallest shared CPU plan is enough |
| Authentication | SSH key (`do_runner`) |
| Hostname | `runner-blr1` |

**Networking -> Firewalls -> Create firewall**, inbound rules:

- SSH (22): **your IP only**
- HTTP (80): all IPv4 and IPv6

Apply it to the Droplet (by name or by a tag such as `runner`).

### 7.5 Set up the server

```bash
ssh -i ~/.ssh/do_runner root@DROPLET_IP

apt update && apt install -y python3-venv git curl
git clone https://github.com/YOU/runner-api.git
cd runner-api
python3 -m venv venv
./venv/bin/pip install -r requirements.txt
nano .env
```

`.env` on the server (Neon URL; port 80 so the browser needs no port number):

```
DATABASE_URL=postgresql://USER:PASSWORD@ep-xxxx.REGION.aws.neon.tech/neondb?sslmode=require
JWT_SECRET_KEY=A_LONG_RANDOM_STRING_DIFFERENT_FROM_YOUR_LAPTOP
PORT=80
```

In nano: **Ctrl+O**, Enter to save; **Ctrl+X** to exit. You are logged in as **root**, so the app is allowed to listen on port 80. That is fine for a throwaway demo; real deployments use a normal user behind nginx (section 13).

### 7.6 Install and start with Pyker

Install Pyker. It's good practice to read an installer before running it, so download first:

```bash
curl -fsSL https://raw.githubusercontent.com/mrvi0/pyker/main/install.sh -o install-pyker.sh
less install-pyker.sh            # read it, press q to quit
bash install-pyker.sh
```

If `pyker: command not found` afterwards, open a new SSH session (or run `source ~/.bashrc`): the installer puts Pyker in your user folder and adds it to your PATH. Note: do **not** `pip install pyker`; a different, unrelated package with that name (a poker game) lives on PyPI.

Start the app:

```bash
cd ~/runner-api
pyker start runner app.py --venv ./venv --auto-restart
pyker list
pyker logs runner -f             # Ctrl+C to stop watching; the app keeps running
```

Close the SSH session, reconnect, and run `pyker list`: the app is still there. That is the point.

### 7.7 Test it

From your laptop:

```bash
curl -i http://DROPLET_IP/                     # look for the X-Served-By header
curl -s http://DROPLET_IP/health/db            # db_ms = time to reach Neon from this Droplet
```

Sign up, log in, and run code against `http://DROPLET_IP` exactly as in 5.6. Check Neon's table viewer: the rows appear there, not on the Droplet. The Droplet stores no data, which is why you can delete and recreate it freely.

### 7.8 Updating the app

```bash
ssh -i ~/.ssh/do_runner root@DROPLET_IP
cd ~/runner-api
git pull
./venv/bin/pip install -r requirements.txt      # only if requirements changed
pyker restart runner
pyker logs runner -f
```

Changing `.env` (for example `JWT_SECRET_KEY`) also needs `pyker restart runner`. Changing the secret logs everyone out, because old tokens no longer verify.

### 7.9 Trouble?

| Symptom | Check |
|---------|-------|
| Can't reach `http://DROPLET_IP/` | Firewall allows port 80? `pyker list` shows it running? |
| App not running | `pyker logs runner -f` shows the Python error |
| `KeyError: 'DATABASE_URL'` | `.env` is in `~/runner-api` and spelled correctly |
| Database timeouts | Neon sleeping (retry), or the URL is missing `?sslmode=require` |
| Port already in use | An old copy is running: `ss -tlnp \| grep :80` |

---

## 8. AWS networking: CIDR, subnetting and the VPC

Before clicking anything in AWS you need to understand IP addresses, because a **VPC** (Virtual Private Cloud) is your own private network, and you design its address space yourself.

### 8.1 IPv4 addresses are 32 bits

An IPv4 address is 32 bits, written as 4 numbers (octets) of 8 bits each:

```
10.0.2.37
= 00001010 . 00000000 . 00000010 . 00100101
```

Each octet is 0 to 255 (`2^8 = 256` values). Part of the address names the **network**, the rest names the **host** (the device) inside it. The question is always: *where is the dividing line?*

### 8.2 Classful addressing (the old way)

Originally the line was fixed by the first bits of the address:

| Class | First octet | Default mask | Network bits | Hosts per network | Example |
|-------|-------------|--------------|--------------|-------------------|---------|
| A | 1 to 126 | 255.0.0.0 (`/8`) | 8 | 16,777,214 | 10.5.3.1 |
| B | 128 to 191 | 255.255.0.0 (`/16`) | 16 | 65,534 | 172.16.4.9 |
| C | 192 to 223 | 255.255.255.0 (`/24`) | 24 | 254 | 192.168.1.20 |
| D | 224 to 239 | (multicast) | | | |
| E | 240 to 255 | (reserved) | | | |

(127.x.x.x is loopback, your own machine.) The problem: sizes were only 16 million, 65 thousand or 254. A company needing 500 addresses had to take a whole Class B and waste 65,000. So the world moved to **CIDR**.

**Private ranges** (RFC 1918) are never routed on the public internet, so every VPC uses them:

| Range | CIDR | Size |
|-------|------|------|
| 10.0.0.0 to 10.255.255.255 | `10.0.0.0/8` | 16.7 million |
| 172.16.0.0 to 172.31.255.255 | `172.16.0.0/12` | 1 million |
| 192.168.0.0 to 192.168.255.255 | `192.168.0.0/16` | 65,536 |

### 8.3 CIDR: the prefix can be any length

**CIDR** (Classless Inter-Domain Routing) writes the network size as a **prefix length**: `10.0.0.0/16` means "the first 16 bits are the network, the remaining 16 bits are for hosts". Any length from `/0` to `/32` is allowed.

Two formulas run everything:

```
host bits       = 32 - prefix
total addresses = 2 ^ host bits
```

| Prefix | Mask | Host bits | Total addresses | Usable in AWS (minus 5) |
|--------|------|-----------|-----------------|-------------------------|
| `/16` | 255.255.0.0 | 16 | 65,536 | (largest VPC allowed) |
| `/20` | 255.255.240.0 | 12 | 4,096 | 4,091 |
| `/24` | 255.255.255.0 | 8 | 256 | 251 |
| `/25` | 255.255.255.128 | 7 | 128 | 123 |
| `/26` | 255.255.255.192 | 6 | 64 | 59 |
| `/27` | 255.255.255.224 | 5 | 32 | 27 |
| `/28` | 255.255.255.240 | 4 | 16 | 11 (smallest subnet allowed) |

AWS reserves **5 addresses in every subnet**. For `10.0.2.0/24`: `.0` network address, `.1` the VPC router, `.2` DNS, `.3` reserved for future use, `.255` broadcast (not usable). Classic networking only reserves 2 (network and broadcast), so AWS usable count = total - 5.

A VPC CIDR must be between `/16` and `/28`.

### 8.4 How subnets are calculated

**Subnetting** = cutting one network into smaller ones by moving the dividing line to the right (borrowing host bits and turning them into network bits).

Borrow `n` bits and you get `2^n` subnets, each with `2^(host bits)` addresses.

**Method (the "block size" trick):**

1. Find the **interesting octet**, the one where the prefix ends (for `/26` it is the 4th octet, because `/24` is the end of the 3rd).
2. Compute the mask value in that octet, then **block size = 256 - mask value**.
3. Subnets start at multiples of the block size in that octet.

**Worked example 1: split `192.168.10.0/24` (a Class C) into 4 subnets.**

- 4 subnets = `2^2`, so borrow 2 bits: `/24 + 2 = /26`.
- `/26` mask in the 4th octet = 192 (`11000000`). Block size = 256 - 192 = **64**.
- Hosts per subnet: `2^6 = 64` addresses (62 usable by classic rules).

| Subnet | Network | First host | Last host | Broadcast |
|--------|---------|------------|-----------|-----------|
| 1 | 192.168.10.0/26 | .1 | .62 | .63 |
| 2 | 192.168.10.64/26 | .65 | .126 | .127 |
| 3 | 192.168.10.128/26 | .129 | .190 | .191 |
| 4 | 192.168.10.192/26 | .193 | .254 | .255 |

**Worked example 2: carve `10.0.0.0/16` into `/24` subnets.**

- Borrow 8 bits (`/16` to `/24`) = `2^8` = **256 subnets** of 256 addresses.
- Interesting octet is the 3rd; mask `255` there, so the 3rd octet simply counts up: `10.0.0.0/24`, `10.0.1.0/24`, `10.0.2.0/24`, ... `10.0.255.0/24`.

**Worked example 3: a `/20` inside `10.0.0.0/16`.**

- `/20` ends in the 3rd octet: mask there is 240 (`11110000`), block size = 256 - 240 = **16**.
- So `/20` subnets start at third-octet values 0, 16, 32, 48, ...: `10.0.0.0/20` (covers 10.0.0.0 to 10.0.15.255), `10.0.16.0/20` (10.0.16.0 to 10.0.31.255), and so on.

**Is an IP inside a network?** Check that its octet falls in the block. Is `10.0.5.20` in `10.0.4.0/22`? `/22` has mask 252 in the 3rd octet, block size 4, so the block starting at 4 covers third-octet values 4 to 7. 5 is in range, so yes.

**Practice (answers below):**

1. How many addresses are in a `/20`?
2. What range does `10.0.16.0/20` cover?
3. What is the smallest subnet (prefix) that fits 50 instances in AWS?
4. How many `/24` subnets fit in a `/16`? How many `/26` subnets fit in a `/24`?

*Answers:* (1) `2^12` = 4,096. (2) 10.0.16.0 to 10.0.31.255. (3) 50 + 5 reserved = 55, next power of two = 64, so `/26`. (4) 256; 4.

### 8.5 Our VPC design

We use `10.0.0.0/16` for the VPC (65,536 addresses) and four `/24` subnets, two Availability Zones (AZs, separate data centers in one region), one public and one private subnet in each. I use **ap-south-1 (Mumbai)**; any region works, just keep AZ letters consistent.

| Subnet name | AZ | CIDR | Type | What lives here |
|-------------|----|------|------|-----------------|
| `public-a` | ap-south-1a | `10.0.0.0/24` | public | NAT gateway, load balancer |
| `public-b` | ap-south-1b | `10.0.1.0/24` | public | Load balancer (needs 2 AZs) |
| `private-a` | ap-south-1a | `10.0.2.0/24` | private | EC2 / Fargate tasks |
| `private-b` | ap-south-1b | `10.0.3.0/24` | private | EC2 / Fargate tasks |

```
                         Internet
                            |
                    [ Internet Gateway ]
                            |
      +---------------------+----------------------+
      |  VPC 10.0.0.0/16                           |
      |                                            |
      |  public-a 10.0.0.0/24    public-b 10.0.1.0/24
      |   [NAT GW] [ALB node]     [ALB node]       |
      |       ^                                    |
      |       | (private route table: 0.0.0.0/0 -> NAT)
      |  private-a 10.0.2.0/24   private-b 10.0.3.0/24
      |   [EC2 / tasks]           [EC2 / tasks]    |
      +--------------------------------------------+
                            |
        NAT's Elastic IP ---+---> Neon (public internet)
```

**What makes a subnet "public" or "private"?** Only its **route table**:

- **Public subnet:** has a route `0.0.0.0/0 -> Internet Gateway (IGW)`. Resources there can be reached from the internet (if they have a public IP).
- **Private subnet:** has *no* route to the IGW. Its default route `0.0.0.0/0` goes to a **NAT gateway**. Instances can start connections out (to Neon, to package servers) but nothing on the internet can start a connection in.

The NAT gateway itself sits in a *public* subnet, because it needs the IGW to reach the internet.

### 8.6 Build the VPC in the console

Console: **VPC** service, region selector set to your region.

**Step 1. Create the VPC.** *Your VPCs -> Create VPC -> VPC only.* Name `runner-vpc`, IPv4 CIDR manual input `10.0.0.0/16`, no IPv6, tenancy Default. Create. Then *Actions -> Edit VPC settings -> Enable DNS hostnames*.

**Step 2. Create four subnets.** *Subnets -> Create subnet*, pick `runner-vpc`, and add all four in one go (*Add new subnet*):

| Name | AZ | CIDR |
|------|----|------|
| `public-a` | ap-south-1a | `10.0.0.0/24` |
| `public-b` | ap-south-1b | `10.0.1.0/24` |
| `private-a` | ap-south-1a | `10.0.2.0/24` |
| `private-b` | ap-south-1b | `10.0.3.0/24` |

**Step 3. Internet Gateway.** *Internet gateways -> Create* (`runner-igw`), then *Actions -> Attach to VPC -> runner-vpc*.

**Step 4. Public route table.** *Route tables -> Create route table*: `public-rt`, VPC `runner-vpc`. Open it:
- *Routes -> Edit routes -> Add route*: destination `0.0.0.0/0`, target **Internet Gateway** `runner-igw`.
- *Subnet associations -> Edit*: tick `public-a` and `public-b`.

**Step 5. NAT gateway.** *NAT gateways -> Create*: name `runner-nat`, subnet **`public-a`**, connectivity type *Public*, click **Allocate Elastic IP**. Create and wait until the status is *Available*. Note the Elastic IP: it is the fixed public address all your private servers appear to come from.

**Step 6. Private route table.** *Create route table*: `private-rt`, VPC `runner-vpc`. Then:
- *Routes -> Edit routes -> Add route*: `0.0.0.0/0`, target **NAT Gateway** `runner-nat`.
- *Subnet associations*: `private-a` and `private-b`.

(Every route table automatically has `10.0.0.0/16 -> local`: that is what lets all subnets in the VPC talk to each other.)

**Step 7. Security groups.** A **security group** is a firewall attached to a resource. It only has *allow* rules and is stateful (replies are allowed automatically). *Security groups -> Create* in `runner-vpc`:

| Name | Inbound rule | Why |
|------|--------------|-----|
| `alb-sg` | HTTP, port 80, source `0.0.0.0/0` | Anyone on the internet may reach the load balancer |
| `app-sg` | Custom TCP, port 5000, source **`alb-sg`** (choose the group, not an IP) | Only the load balancer may reach the app |

Leave outbound as the default (all traffic): the app needs to reach Neon.

> **Cost warning.** A NAT gateway is billed per hour while it exists (plus per GB of data), even when idle. The load balancer is billed per hour too. Do the work, then delete (section 13).

---

## 9. IAM: users, roles and policies

**IAM** (Identity and Access Management) decides *who* may do *what* to *which* AWS resource. You need it for the next sections, so here are the ideas.

| Term | Meaning |
|------|---------|
| **Principal** | Whoever is making a request: a person, an application, or an AWS service |
| **User** | A permanent identity for a person (password and/or access keys) |
| **Role** | An identity with **no password**. Something trusted *assumes* the role and gets temporary credentials. Used by AWS services (EC2, ECS) |
| **Policy** | A JSON document listing permissions |
| **Root user** | The account owner. Protect it with MFA and don't use it for daily work |

### 9.1 What a policy looks like

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ssm:GetParameters"],
      "Resource": ["arn:aws:ssm:ap-south-1:123456789012:parameter/runner/*"]
    }
  ]
}
```

| Field | Meaning |
|-------|---------|
| `Effect` | `Allow` or `Deny` (deny always wins) |
| `Action` | The API calls permitted, as `service:Operation`. `*` is a wildcard |
| `Resource` | Which things, by **ARN** (Amazon Resource Name, a unique id for any AWS object) |

**Least privilege:** grant only the actions and resources the thing really needs. `"Action": "*", "Resource": "*"` is full admin, and is what you must avoid for an app.

### 9.2 Two kinds of policy on a role

A role needs two separate ideas:

1. **Trust policy** (*who may assume this role?*): for an EC2 role it says "the EC2 service may assume me". The console writes this for you when you choose the "trusted entity".
2. **Permission policies** (*what may the role do?*): attached policies. **AWS managed** policies are ready-made (for example `AmazonSSMManagedInstanceCore`); **customer managed** and **inline** policies are ones you write.

### 9.3 Roles we will create

| Role | Used by | Permissions | Section |
|------|---------|-------------|---------|
| `runner-ec2-role` | The EC2 instance (through an *instance profile*, which the console creates for you with the same name; see 10.1) | `AmazonSSMManagedInstanceCore`, so you can open a shell with Session Manager without any SSH key or open port | 10 |
| `ecsTaskExecutionRole` | **ECS itself**, to start your task | Pull the image from ECR, write logs to CloudWatch (`AmazonECSTaskExecutionRolePolicy`), plus read our two SSM parameters (inline policy) | 11 |
| *Task role* (optional) | **Your code** inside the container | Nothing, because our app only talks to Neon, not to AWS | 11 |

The difference between the last two trips people up: the **execution role** is for the ECS agent *before and around* your container starts; the **task role** is what your *Python code* can do with AWS SDK calls.

For the lessons, sign in with an IAM user (or Identity Center user) that has administrator access, with MFA enabled, instead of the root user.

---

## 10. Deploy on EC2 in a private subnet behind a load balancer

Goal: the EC2 instance has **no public IP**. Users reach it only through an **Application Load Balancer (ALB)** in the public subnets. The instance reaches Neon through the **NAT gateway**.

```
Browser --> ALB (public-a, public-b) --> EC2 :5000 (private-a) --> NAT --> Neon
```

### 10.1 Create the instance role

**IAM -> Roles -> Create role** -> Trusted entity: *AWS service*, use case **EC2** -> attach **`AmazonSSMManagedInstanceCore`** -> name `runner-ec2-role` -> Create.

#### Where is the instance profile? (AWS creates it for you)

An EC2 instance can't use a role directly. It needs an **instance profile**, a small container that holds the role, and EC2 attaches the profile to the instance. Through the API or CLI these are two separate objects: you create the role, create the profile, and add the role to the profile.

When you create a role in the IAM **console** with **AWS service -> EC2** as the trusted entity, the console quietly makes an instance profile with the **same name** as the role (`runner-ec2-role`) and puts the role inside it. You never see this step, which is why the steps above only say "role".

You can see the effect at launch. In **Advanced details -> IAM instance profile** (10.2), the dropdown lists `runner-ec2-role`. That entry is the instance profile, not the role itself. In the EC2 console it is just labeled with the role name.

Two cases where this does not happen:

| Case | What to know |
|------|--------------|
| CLI, Terraform or CloudFormation | You must create the instance profile yourself and add the role to it |
| Roles made for other services (like ECS in section 11) | No instance profile is created, because ECS doesn't use one |

### 10.2 Launch the instance

**EC2 -> Instances -> Launch instances**:

| Setting | Value |
|---------|-------|
| Name | `runner-ec2-1` |
| AMI | Ubuntu Server 24.04 LTS |
| Instance type | `t3.micro` (or the free-tier eligible one shown) |
| Key pair | **Proceed without a key pair** (we use Session Manager) |
| Network settings -> Edit | VPC `runner-vpc`, subnet **`private-a`**, Auto-assign public IP **Disable** |
| Security group | Select existing: `app-sg` |
| Advanced details -> IAM instance profile | `runner-ec2-role` |
| Advanced details -> User data | the script below |

**User data** is a script AWS runs once as root when the instance first boots. It clones the code, installs it and starts it with **systemd**. Replace the three placeholders:

```bash
#!/bin/bash
set -euxo pipefail

apt-get update -y
apt-get install -y python3-venv git

# A normal user to run the app (not root)
useradd -m -s /bin/bash runner

cd /home/runner
sudo -u runner git clone https://github.com/YOU/runner-api.git app
cd app
sudo -u runner python3 -m venv venv
sudo -u runner ./venv/bin/pip install -r requirements.txt

cat > .env <<'EOF'
DATABASE_URL=postgresql://USER:PASSWORD@ep-xxxx.REGION.aws.neon.tech/neondb?sslmode=require
JWT_SECRET_KEY=A_LONG_RANDOM_STRING
PORT=5000
EOF
chown runner:runner .env
chmod 600 .env

cat > /etc/systemd/system/runner.service <<'EOF'
[Unit]
Description=Code runner API
After=network-online.target
Wants=network-online.target

[Service]
User=runner
WorkingDirectory=/home/runner/app
ExecStart=/home/runner/app/venv/bin/python app.py
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now runner
```

Why this works from a private subnet: `git clone`, `apt` and `pip` all go out through the NAT gateway. The app listens on **5000** as the non-root user `runner`, so no root powers are needed. `systemd` restarts the app if it crashes (`Restart=always`) and starts it at boot (`enable`), which is what Pyker did not promise for us.

> **About secrets in user data:** anyone who can describe the instance can read the user data, so this is acceptable for a lesson only. Section 11 does it properly with Parameter Store and IAM.

### 10.3 Target group and load balancer

**EC2 -> Target Groups -> Create target group:**

| Setting | Value |
|---------|-------|
| Target type | **Instances** |
| Name | `runner-tg` |
| Protocol : Port | HTTP : **5000** |
| VPC | `runner-vpc` |
| Health check path | `/` |

On the next page tick `runner-ec2-1`, **Include as pending below** (port 5000), then Create.

**EC2 -> Load Balancers -> Create -> Application Load Balancer:**

| Setting | Value |
|---------|-------|
| Name | `runner-alb` |
| Scheme | **Internet-facing**, IPv4 |
| VPC / Mappings | `runner-vpc`; tick both AZs and choose the **public** subnets `public-a` and `public-b` |
| Security group | `alb-sg` (remove the default one) |
| Listener | HTTP : 80 -> forward to `runner-tg` |

Create it, wait for the state **Active**, and copy its **DNS name**. In *Target groups -> runner-tg -> Targets* the instance changes from *initial* to **healthy** after a minute or two (the health check calls `/` on port 5000).

### 10.4 Test

```bash
curl -i http://ALB_DNS_NAME/
curl -s http://ALB_DNS_NAME/health/db
```

Sign up, log in and run code against the ALB name as in 5.6. Try `ssh` or `curl` to the instance's private address from your laptop: impossible, which is the point.

### 10.5 Looking inside a private instance

**EC2 -> select the instance -> Connect -> Session Manager -> Connect** gives a shell in your browser: no key, no open port 22.

```bash
sudo systemctl status runner              # is the app running?
sudo journalctl -u runner -e              # the app's logs
sudo tail -n 50 /var/log/cloud-init-output.log   # did the user-data script finish?
curl -s ifconfig.me                       # prints the NAT gateway's Elastic IP
```

The last command proves the NAT works: that Elastic IP is the address Neon sees. If you ever want Neon to accept connections only from known addresses, allow-list that IP (check whether your Neon plan has IP allow lists).

### 10.6 Updating, and making it more available

```bash
# in a Session Manager shell
cd /home/runner/app
sudo -u runner git pull
sudo systemctl restart runner
```

For a second server, launch `runner-ec2-2` the same way in `private-b` and register it in `runner-tg`; the ALB spreads traffic across both and `X-Served-By` shows two hostnames. Our single NAT gateway lives in one AZ, so it is a single point of failure; a production design has one NAT per AZ.

| Symptom | Likely cause |
|---------|--------------|
| Target stays *unhealthy* | App not running (`journalctl`), `app-sg` doesn't allow 5000 from `alb-sg`, or health check path/port wrong |
| `502` / `504` from ALB | Same as above, or the app crashed |
| `cloud-init-output.log` shows `git clone` failing | Private subnet has no route to the NAT (check `private-rt` and that the NAT is *Available*) |
| Session Manager "not connected" | Role missing `AmazonSSMManagedInstanceCore`, or no outbound route through the NAT |
| `db_ms` huge or DB errors | Neon sleeping, or wrong `DATABASE_URL` in `/home/runner/app/.env` |

---

## 11. Deploy with ECR and ECS (Fargate)

Now we stop managing servers. We package the app as a **Docker image**, store it in **ECR**, and let **ECS on Fargate** run containers for us. We keep the VPC, subnets, IGW, NAT, route tables, the ALB and both security groups.

### 11.1 The vocabulary

| Term | Meaning |
|------|---------|
| **Image** | A packaged, read-only snapshot of the app and its dependencies |
| **ECR** (Elastic Container Registry) | AWS's private storage for images |
| **Cluster** | A logical group for your containers |
| **Task definition** | The recipe: which image, how much CPU/memory, ports, env vars, roles |
| **Task** | One running copy made from a task definition |
| **Service** | Keeps N tasks running, replaces failed ones, registers them with the load balancer |
| **Fargate** | AWS runs the underlying machines; you never see an EC2 instance |

### 11.2 Remove the EC2 setup (keep the network)

Do it in this order so nothing is "in use":

1. **Create a new target group** for ECS: EC2 -> Target Groups -> Create: target type **IP addresses** (Fargate tasks register by IP), name `runner-ecs-tg`, HTTP : 5000, VPC `runner-vpc`, health check `/`. On the "register targets" page register nothing and just create it.
2. **Point the ALB at it:** Load Balancers -> `runner-alb` -> Listeners -> HTTP:80 -> Edit -> forward to `runner-ecs-tg`. (The site now answers `503` until tasks exist; that's expected.)
3. **Delete the old target group** `runner-tg`.
4. **Terminate the instance(s):** EC2 -> Instances -> select -> Instance state -> Terminate. Its disk is deleted with it.
5. **Delete the role** `runner-ec2-role` (IAM -> Roles).

**Keep:** `runner-vpc`, all four subnets, `runner-igw`, `runner-nat`, `public-rt`, `private-rt`, `runner-alb`, `alb-sg`, and `app-sg`. We reuse `app-sg` for the Fargate tasks (port 5000 from `alb-sg`). Tasks in the private subnets still need the NAT, both to pull images from ECR and to reach Neon.

### 11.3 Dockerfile

**Dockerfile** (in the `runner-api` folder)

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

# Run as a normal user, not root (numeric id so Kubernetes can verify it)
RUN useradd -m -u 10001 appuser
USER 10001

ENV PORT=5000
EXPOSE 5000

CMD ["python", "app.py"]
```

**.dockerignore** (keeps secrets and junk out of the image)

```
.env
venv/
__pycache__/
.git/
```

Line by line: start from a small official Python image; copy `requirements.txt` first so Docker **caches** the slow install layer and only reinstalls when requirements change; copy the code; switch to an unprivileged user; document the port; define the start command. There is no `.env` in the image. Configuration arrives as **environment variables** at run time.

Build and test it locally (the database can be Neon):

```bash
docker build -t runner-api:v1 .
docker run --rm -p 5000:5000 --env-file .env runner-api:v1
curl -s http://127.0.0.1:5000/
```

### 11.4 Push the image to ECR

**ECR -> Private registry -> Repositories -> Create repository**: name `runner-api`. Open it and click **View push commands** to see commands with your account id filled in. They look like this:

```bash
aws ecr get-login-password --region ap-south-1 \
  | docker login --username AWS --password-stdin ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com

docker build --platform linux/amd64 -t runner-api .
docker tag runner-api:latest ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/runner-api:v1
docker push ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/runner-api:v1
```

This is the only step that can't be done by clicking, because an image has to be uploaded by Docker. Two ways to run it:

- **On your computer:** install the AWS CLI, then run `aws configure` with an access key of an IAM user. (`--platform linux/amd64` matters if you build on an Apple Silicon Mac: Fargate runs x86 by default and an ARM image fails with `exec format error`.)
- **Without installing anything:** open **AWS CloudShell** (the terminal icon in the console's top bar). It is already signed in and has Docker. `git clone` your repo there and run the same commands.

Refresh the repository page: image tag `v1` should be listed. Use version tags (`v1`, `v2`) rather than only `latest`, so you know what is running and can roll back.

### 11.5 Parameters and IAM roles

**Store the secrets.** *Systems Manager -> Parameter Store -> Create parameter*, twice:

| Name | Type | Value |
|------|------|-------|
| `/runner/DATABASE_URL` | **SecureString** | your Neon URL |
| `/runner/JWT_SECRET_KEY` | **SecureString** | your long random string |

SecureString values are encrypted. Copy each parameter's **ARN** from its detail page.

**Create the execution role.** *IAM -> Roles -> Create role* -> *AWS service* -> use case **Elastic Container Service Task** -> attach **`AmazonECSTaskExecutionRolePolicy`** (pull from ECR, write logs) -> name `ecsTaskExecutionRole` (if one already exists in your account, reuse it).

**Let it read our parameters.** Open the role -> *Add permissions -> Create inline policy -> JSON*:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ssm:GetParameters"],
      "Resource": ["arn:aws:ssm:ap-south-1:ACCOUNT_ID:parameter/runner/*"]
    }
  ]
}
```

Name it `read-runner-params`. This is least privilege in action: the role can read exactly the parameters under `/runner/` and nothing else. (If you encrypt with your own KMS key instead of the default one, the role also needs `kms:Decrypt` on that key.)

**Task role:** leave it empty. The app calls no AWS APIs.

### 11.6 Cluster, task definition, service

**ECS -> Clusters -> Create cluster:** name `runner-cluster`, infrastructure **AWS Fargate (serverless)**.

**ECS -> Task definitions -> Create new task definition:**

| Setting | Value |
|---------|-------|
| Family | `runner-task` |
| Launch type | AWS Fargate, Linux/X86_64 |
| CPU / Memory | 0.25 vCPU / 0.5 GB |
| Task role | none |
| Task execution role | `ecsTaskExecutionRole` |
| Container name | `runner` |
| Image URI | `ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/runner-api:v1` |
| Container port | 5000, TCP |
| Environment variables | `PORT` = `5000` (type *Value*) |
| Environment variables | `DATABASE_URL` -> type **ValueFrom** -> the parameter's ARN |
| Environment variables | `JWT_SECRET_KEY` -> type **ValueFrom** -> the parameter's ARN |
| Logging | awslogs (on by default) with auto-created log group |

At start, ECS uses the execution role to fetch the two parameters and hands them to your container as normal environment variables, so `app.py` doesn't change.

**ECS -> Clusters -> runner-cluster -> Services -> Create:**

| Setting | Value |
|---------|-------|
| Compute | Launch type **FARGATE** |
| Task definition | `runner-task`, latest revision |
| Service name | `runner-service` |
| Desired tasks | **2** |
| Networking: VPC | `runner-vpc` |
| Networking: subnets | **`private-a` and `private-b`** (remove the public ones) |
| Networking: security group | `app-sg` (remove default) |
| Public IP | **Turned off** |
| Load balancing | Application Load Balancer -> **Use an existing load balancer** `runner-alb`, container `runner 5000:5000`, listener `HTTP:80` (existing), target group `runner-ecs-tg` (existing) |

(Creating the ALB beforehand, as we did, avoids the wizard placing a new one in the wrong subnets.) Create the service and watch **Tasks**: *Provisioning -> Pending -> Running*. In the target group, both IPs become **healthy**.

### 11.7 Test

```bash
for i in 1 2 3 4 5 6; do curl -s -o /dev/null -D - http://ALB_DNS_NAME/ | grep -i x-served-by; done
```

You should see two different values (the two container ids), because the ALB alternates between the two tasks. Sign up, log in and run code as before.

### 11.8 Releasing a new version

```bash
docker build --platform linux/amd64 -t runner-api .
docker tag runner-api:latest ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/runner-api:v2
docker push ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/runner-api:v2
```

Then in the console: **Task definitions -> runner-task -> Create new revision** (change the image tag to `v2`) -> **Update service** on `runner-service` with the new revision. ECS starts new tasks, waits for them to pass the health check, then stops the old ones: a **rolling deployment**. To roll back, update the service to the previous revision.

### 11.9 Debugging ECS

| Symptom | Where to look / fix |
|---------|---------------------|
| Task stops immediately | *Service -> Tasks -> Stopped* -> click the task -> **Stopped reason**; and the **Logs** tab (CloudWatch) |
| `CannotPullContainerError` | Wrong image URI/tag, or no route to ECR (private subnets need the NAT) |
| `ResourceInitializationError ... secrets` | Execution role lacks the inline policy, or the parameter ARN/region is wrong |
| `exec format error` in logs | Image built for ARM; rebuild with `--platform linux/amd64` |
| Target group shows *unhealthy* | `app-sg` must allow 5000 from `alb-sg`; health check path `/` on port 5000 |
| `503` from ALB | No healthy targets yet (tasks starting) or the service isn't attached to `runner-ecs-tg` |

---

## 12. Deploy on DigitalOcean Kubernetes

**Kubernetes** (K8s) runs containers across a group of machines and keeps them healthy. **DOKS** is DigitalOcean's managed Kubernetes: DigitalOcean runs the control plane, you pay only for the worker nodes (Droplets) and any load balancer.

### 12.1 Concepts in one table

| Object | What it is | Our use |
|--------|------------|---------|
| **Pod** | One or more containers running together; the smallest unit | One copy of our API |
| **Deployment** | "Keep N identical pods running; roll out updates gradually" | `runner` with 2 replicas |
| **Service** | A stable address that load-balances across matching pods | Type `LoadBalancer` makes DigitalOcean create a real load balancer |
| **Secret** | Sensitive config, injected into pods | `DATABASE_URL`, `JWT_SECRET_KEY` |
| **Node** | A worker machine (a Droplet) | Pods are scheduled onto them |

You describe the **desired state** in YAML; Kubernetes continuously works to make reality match it. If a pod dies, it starts another.

### 12.2 Tools you need locally

- **doctl** (DigitalOcean CLI): <https://docs.digitalocean.com/reference/doctl/how-to/install/>. Then create a token (*DigitalOcean -> API -> Generate New Token*, read and write) and run `doctl auth init`.
- **kubectl** (Kubernetes CLI): <https://kubernetes.io/docs/tasks/tools/>.
- **Docker**, as before.

### 12.3 Create the cluster and registry (console)

**Kubernetes -> Create Kubernetes cluster:**

| Setting | Value |
|---------|-------|
| Region | Bangalore (BLR1) |
| Version | the recommended/latest |
| Node pool | Basic nodes, smallest size that works, **2 nodes**, no autoscaling |
| Name | `runner-k8s` |

Provisioning takes a few minutes. Connect `kubectl` to it:

```bash
doctl kubernetes cluster kubeconfig save runner-k8s
kubectl get nodes                    # should list 2 nodes, STATUS Ready
```

**Container Registry -> Create registry** (a free starter tier exists). Choose a unique name, for example `yourname-registry`. Then let the cluster pull from it: in the registry's **Settings -> DigitalOcean Kubernetes integration**, tick `runner-k8s` and save (CLI equivalent: `doctl kubernetes cluster registry add runner-k8s`).

### 12.4 Build and push the image

The same `Dockerfile` from section 11 is used unchanged.

```bash
doctl registry login

docker build --platform linux/amd64 -t registry.digitalocean.com/REGISTRY_NAME/runner-api:v1 .
docker push registry.digitalocean.com/REGISTRY_NAME/runner-api:v1
```

### 12.5 The manifests

Make a folder `k8s/` with two files.

**k8s/deployment.yaml**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: runner
spec:
  replicas: 2
  selector:
    matchLabels:
      app: runner
  template:
    metadata:
      labels:
        app: runner
    spec:
      securityContext:
        runAsNonRoot: true
      containers:
        - name: runner
          image: registry.digitalocean.com/REGISTRY_NAME/runner-api:v1
          ports:
            - containerPort: 5000
          env:
            - name: PORT
              value: "5000"
          envFrom:
            - secretRef:
                name: runner-secrets
          securityContext:
            allowPrivilegeEscalation: false
          readinessProbe:            # only send traffic when this passes
            httpGet:
              path: /
              port: 5000
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:             # restart the container if this keeps failing
            httpGet:
              path: /
              port: 5000
            initialDelaySeconds: 10
            periodSeconds: 10
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 512Mi
```

**k8s/service.yaml**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: runner
spec:
  type: LoadBalancer
  selector:
    app: runner          # sends traffic to pods with this label
  ports:
    - port: 80           # the load balancer listens here
      targetPort: 5000   # the container port
```

How the label link works: the Deployment stamps its pods with `app: runner`; the Service's `selector` finds every pod carrying that label. `readinessProbe` makes sure a pod only receives traffic once it answers `/`.

### 12.6 Deploy

Create the secret **from the command line** (never put real values in a YAML file you commit):

```bash
kubectl create secret generic runner-secrets \
  --from-literal=DATABASE_URL='postgresql://USER:PASSWORD@ep-xxxx.REGION.aws.neon.tech/neondb?sslmode=require' \
  --from-literal=JWT_SECRET_KEY='A_LONG_RANDOM_STRING'
```

Apply the manifests and watch:

```bash
kubectl apply -f k8s/
kubectl get pods                     # 2 pods, STATUS Running
kubectl get svc runner -w            # wait until EXTERNAL-IP changes from <pending> to an IP
```

Creating the Service makes DigitalOcean build a Load Balancer (visible under **Networking -> Load Balancers**). Test:

```bash
for i in 1 2 3 4 5 6; do curl -s -o /dev/null -D - http://EXTERNAL_IP/ | grep -i x-served-by; done
curl -s http://EXTERNAL_IP/health/db
```

`X-Served-By` now shows the **pod names**. Sign up, log in and run code as in 5.6. The worker nodes have public addresses, so pods reach Neon directly, with no NAT to set up.

### 12.7 Day-to-day commands

```bash
kubectl get pods -o wide                       # which node each pod is on
kubectl logs deploy/runner --tail=50           # app logs (add -f to follow)
kubectl describe pod POD_NAME                  # events: why a pod won't start
kubectl scale deploy/runner --replicas=4       # scale up or down
kubectl delete pod POD_NAME                    # self-healing demo: a new one appears at once
```

**Releasing a new version:**

```bash
docker build --platform linux/amd64 -t registry.digitalocean.com/REGISTRY_NAME/runner-api:v2 .
docker push registry.digitalocean.com/REGISTRY_NAME/runner-api:v2

kubectl set image deploy/runner runner=registry.digitalocean.com/REGISTRY_NAME/runner-api:v2
kubectl rollout status deploy/runner           # rolling update, pod by pod
kubectl rollout undo deploy/runner             # roll back if it goes wrong
```

To change a secret: `kubectl delete secret runner-secrets`, create it again, then `kubectl rollout restart deploy/runner` (pods read environment variables only at start).

| Symptom | Fix |
|---------|-----|
| `ImagePullBackOff` | Wrong image name/tag, or the registry isn't connected to the cluster (12.3) |
| `CreateContainerConfigError` | The secret `runner-secrets` doesn't exist yet |
| `CrashLoopBackOff` | `kubectl logs POD_NAME`; usually a bad `DATABASE_URL` |
| `EXTERNAL-IP` stays `<pending>` for many minutes | `kubectl describe svc runner` shows the load balancer error |

### 12.8 All the ways compared

| | Droplet + Pyker | EC2 + ALB | ECS Fargate | DOKS |
|---|---|---|---|---|
| Who patches the OS | You | You | AWS | DigitalOcean (nodes: you upgrade) |
| Keeps app alive | Pyker `--auto-restart` | systemd | ECS service | Deployment + probes |
| Scale out | Make more Droplets by hand | Add instances to target group | Change desired count | `kubectl scale` |
| Rolling updates | Manual | Manual | Built in | Built in |
| Private networking | Firewall only | VPC, private subnet, NAT | VPC, private subnet, NAT | Cluster network |
| Effort to learn | Lowest | Medium | Medium | Highest |

---

## 13. Cleanup and what to learn next

### 13.1 Cleanup (to stop billing)

**DigitalOcean**

1. `kubectl delete -f k8s/` first (this removes the Service and its **Load Balancer**), then delete the cluster `runner-k8s` in the console (choose to delete associated resources).
2. Delete the Droplet `runner-blr1` and its firewall.
3. Delete the container registry if you don't need it.

**AWS** (in this order):

1. **ECS:** service `runner-service` (set desired tasks to 0, then delete), then the cluster.
2. **EC2:** delete the load balancer `runner-alb`, then target group `runner-ecs-tg`.
3. **VPC:** delete the NAT gateway `runner-nat` (wait for *Deleted*), then **release the Elastic IP** (EC2 -> Elastic IPs), detach and delete `runner-igw`, delete the security groups, subnets, route tables, and finally the VPC.
4. **ECR:** delete the repository. **Parameter Store:** delete `/runner/*`. **CloudWatch:** delete the log group. **IAM:** delete `ecsTaskExecutionRole` if it is only used here.

**Neon:** pause or delete the project.

### 13.2 What to add next

| Next lesson | What it adds |
|-------------|--------------|
| **HTTPS** | Encrypted traffic (ALB listener with an ACM certificate; cert-manager on Kubernetes). Today tokens travel in clear text |
| **Non-root + nginx on a Droplet** | Run Pyker/systemd as a normal user behind a reverse proxy |
| **Refresh tokens and logout** | Short access tokens plus revocation |
| **Connection pooling** | Reuse DB connections to cut latency (Neon's pooled connection string) |
| **A real sandbox for `/execute`** | Containers per run with no network, gVisor or Firecracker |
| **CI/CD** | GitHub Actions: test, build, push the image, deploy on every merge |
| **Infrastructure as code** | Recreate the VPC, ECS and cluster with Terraform or Pulumi instead of clicking |
| **Monitoring** | CloudWatch alarms, Prometheus/Grafana |

---

## Appendix A: Create an SSH key with a custom name

An SSH key is a pair of files. The **private key** stays on your computer and is never shared. The **public key** (`.pub`) is copied to servers. The server uses it to check that you hold the matching private key, so no password is needed.

By default `ssh-keygen` names the key `id_ed25519`, and would offer to overwrite one you already use for GitHub. A custom name keeps keys separate.

Check that SSH exists: `ssh -V`. If not, on Windows: *Settings -> System -> Optional features -> Add a feature -> OpenSSH Client*; on Ubuntu: `sudo apt install openssh-client`; macOS has it.

```bash
# macOS / Linux / Git Bash
ssh-keygen -t ed25519 -C "do-runner" -f ~/.ssh/do_runner

# Windows PowerShell
ssh-keygen -t ed25519 -C "do-runner" -f $env:USERPROFILE\.ssh\do_runner
```

| Part | Meaning |
|------|---------|
| `-t ed25519` | Modern, short, secure key type |
| `-C "do-runner"` | A label stored in the public key so you can recognise it |
| `-f ~/.ssh/do_runner` | **The file name**: change `do_runner` to anything |

A **passphrase** encrypts the private key on disk. Enter one for real work; skip it only for a throwaway demo.

This creates `~/.ssh/do_runner` (private, never share) and `~/.ssh/do_runner.pub` (public).

**Add the public key to DigitalOcean:** print it with `cat ~/.ssh/do_runner.pub` (PowerShell: `type $env:USERPROFILE\.ssh\do_runner.pub`), copy the whole line, and paste it in **Settings -> Security -> SSH Keys -> Add SSH Key**. Tick it when creating the Droplet.

**Connect:** SSH only finds `id_ed25519` by itself, so name the key with `-i`:

```bash
ssh -i ~/.ssh/do_runner root@DROPLET_IP
```

**Or save it once** in `~/.ssh/config` and just type `ssh runner`:

```
Host runner
    HostName DROPLET_IP
    User root
    IdentityFile ~/.ssh/do_runner
    IdentitiesOnly yes
```

If SSH says *"permissions are too open"*: `chmod 600 ~/.ssh/do_runner && chmod 700 ~/.ssh`.

---

## Appendix B: Linux and tool commands used here

> **Symbols:** `#` starts a comment. `&&` runs the next command only if the first succeeded. `\` at the end of a line continues the command on the next line. `|` (pipe) sends one command's output into the next. `~` is your home folder. `sudo` runs a command as administrator (you are already root on a fresh Droplet).

| Command | What it does | Install |
|---------|--------------|---------|
| `ssh`, `scp` | Log in to a server; copy files over SSH | Built in |
| `apt update && apt install -y X` | Refresh package list, install `X` without prompting | Ubuntu built in |
| `cd`, `ls -la`, `pwd`, `cat`, `mkdir -p`, `rm`, `rm -r` | Move around, list, show folder, print file, make folder, delete file, delete folder | Built in |
| `nano FILE` | Simple editor (Ctrl+O save, Ctrl+X exit) | Built in on Ubuntu |
| `chmod 600 FILE` | Set permissions (4 read, 2 write, 1 run; digits are owner, group, everyone) | Built in |
| `grep WORD` | Keep only lines containing `WORD` (`-i` ignores case) | Built in |
| `curl` | Send HTTP requests (`-i` show headers, `-s` quiet, `-X` method, `-H` header, `-d` body, `-o /dev/null -D -` show only headers) | `apt install curl` |
| `ss -tlnp \| grep :80` | Which process is listening on port 80 | Built in |
| `systemctl status/restart NAME`, `journalctl -u NAME -e` | Manage a systemd service and read its logs | Built in |

**git**

```bash
git init                       # make this folder a repository
git add .                      # stage all files
git commit -m "message"        # save a snapshot
git remote add origin URL      # name the GitHub address "origin"
git push -u origin main        # upload the main branch
git clone URL folder           # download a repository
git pull                       # fetch and apply new commits
```

First time only: `git config --global user.name "Your Name"` and `git config --global user.email "you@example.com"`. Install: <https://git-scm.com/downloads> or `apt install git`.

**Python environment**

```bash
python3 -m venv venv                     # create an isolated environment in ./venv
source venv/bin/activate                 # turn it on (Windows: venv\Scripts\activate)
pip install -r requirements.txt          # install everything listed
./venv/bin/python app.py                 # run using that environment without activating it
```

**Docker**

```bash
docker build -t NAME:TAG .               # build an image from the Dockerfile here
docker run --rm -p 5000:5000 --env-file .env NAME:TAG   # run it, mapping host:container port
docker ps / docker logs NAME / docker stop NAME          # list, read logs, stop
docker exec -it NAME bash                # open a shell inside a running container
```