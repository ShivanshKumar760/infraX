# Amazon Mini: Flask microservices on AWS ECS Fargate (ECR, CloudFormation, RDS PostgreSQL)

A tiny online shop built as **three small Python Flask services (Flask, Flask-JWT-Extended and Flask-SQLAlchemy)**. Users register and log in (they get a **JWT**), anyone can browse **10 pre-loaded products**, and a logged-in user can fill **their own cart**. Everything runs as containers on **Amazon ECS (Fargate)**, the images live in **ECR**, the data lives in **RDS PostgreSQL**, and **CloudFormation** builds the whole thing inside **your own VPC** (2 public subnets, 2 private subnets).

```
                              Internet
                                 |
                                 v
        +------------------------+------------------ VPC 10.0.0.0/16 -------------------------+
        |  PUBLIC subnets 10.0.0.0/24 and 10.0.1.0/24 (route: 0.0.0.0/0 -> Internet Gateway)   |
        |      Application Load Balancer  (port 80)          NAT gateway                       |
        |        /api/auth/*      -> auth service  :8081           ^                           |
        |        /api/products/*  -> product service :8082         | outgoing only             |
        |        /api/cart/*      -> cart service  :8083           | (pull images, AWS APIs)   |
        |                                                          |                           |
        |  PRIVATE subnets 10.0.10.0/24 and 10.0.11.0/24 (route: 0.0.0.0/0 -> NAT gateway)     |
        |      +----------------+   +------------------+   +----------------+                 |
        |      | auth service   |   | product service  |<--| cart service   |                 |
        |      | (ECS Fargate)  |   | (ECS Fargate)    |   | (ECS Fargate)  |                 |
        |      +-------+--------+   +--------+---------+   +--------+-------+                 |
        |              |   product.amazonmini.local (private DNS)   |                          |
        |              +------------------+-+-----------------------+                          |
        |                                 v                                                    |
        |                     RDS PostgreSQL (port 5432, no public address)                    |
        |                     schemas: auth | catalog | cart                                   |
        +--------------------------------------------------------------------------------------+
              Secrets Manager: JWT_SECRET, database password        ECR: the three images
```

| Service | Port | Does what | Needs a token? |
|---|---|---|---|
| **auth-service** | 8081 | `POST /api/auth/register`, `POST /api/auth/login` (returns the JWT), `GET /api/auth/me` | only `/me` |
| **product-service** | 8082 | `GET /api/products` (optional `?category=Books`), `GET /api/products/{id}` | no |
| **cart-service** | 8083 | `GET /api/cart`, `POST /api/cart/items`, `PUT /api/cart/items/{productId}`, `DELETE /api/cart/items/{productId}`, `DELETE /api/cart` | **yes** |

| Piece | What it does |
|---|---|
| **Custom VPC, 2 public + 2 private subnets** | Only the load balancer and the NAT gateway sit in the public subnets. The containers and the database sit in the private subnets and have **no public IP**. |
| **Internet gateway / NAT gateway** | The internet gateway is the VPC's door to the internet. The NAT gateway lets the private containers make **outgoing** calls (pulling their images from ECR). Nothing can start a connection **in** through it. |
| **Application Load Balancer** | The single public address. It looks at the URL path and forwards to the right service. |
| **ECS Fargate** | Runs your containers without you managing any servers. One ECS "service" per microservice keeps the wanted number of copies (tasks) running and replaces broken ones. |
| **ECR** | Private store for the three Docker images. |
| **RDS PostgreSQL** | One managed database server in the private subnets. Each service owns **its own schema** (`auth`, `catalog`, `cart`) and only sees its own tables. |
| **Secrets Manager** | CloudFormation generates the JWT signing key and the database password. ECS injects them into the containers as environment variables when they start. They are never in git, in the images or in the templates. |
| **Cloud Map (private DNS)** | Gives the product service the private name `product.amazonmini.local`, so the cart service can call it from inside the VPC. |
| **Flask-SQLAlchemy** | Each service creates its own schema and tables when it starts. The product service also inserts the **10 starter products**, but only when its table is empty. |

> **Cost warning.** The NAT gateway, the load balancer, the RDS database and the three Fargate tasks are billed **every hour**, even when nobody uses the shop. Expect very roughly **100 to 150 US dollars a month** if you leave it running (a rough estimate: prices differ by region, so check current pricing). **Delete both stacks when you are done experimenting** (section 11).

> **What was tested while writing this guide.**
> - **Run for real:** all three services were started against a real PostgreSQL 16 (Python 3.13, the library versions pinned in this guide) and `smoke-test.sh` passed against them. I also checked by hand: a duplicate username (409), a too-short password (400), broken JSON (400), a wrong password (401), a forged token and a token signed with a different secret (both 401), asking for more than the stock (409), a missing product (404) and the cart answering `502` while the product service was stopped. The services refuse to start without `JWT_SECRET` or with a short one.
> - **Cold start:** with an empty database, all three services were started with several gunicorn workers each at the same moment. Each created its schema and tables without errors and the catalog held exactly 10 products. A restart did not add products again.
> - **Also checked:** both CloudFormation templates pass `cfn-lint`, and `deploy.sh` was run against stand-ins for `aws` and `docker` and issues the right commands.
> - **Not tested:** building the Docker images (my environment had no Docker daemon) and **anything on AWS** (no account was available), including ECS, the load balancer and the RDS connection. The Dockerfile is plain, and the AWS parts follow AWS's documentation as I know it. Console wording changes, so verify against current docs if something does not match. If something fails, the error names the cause; paste it to me and I will fix it.
>
> **Version note.** The Docker image uses Python 3.12; I ran the services on 3.13. The libraries are pinned in each `requirements.txt` (Flask 3.1, Flask-SQLAlchemy 3.1, Flask-JWT-Extended 4.7, psycopg2-binary 2.9, gunicorn). SQLAlchemy itself is not pinned: Flask-SQLAlchemy pulls in the newest compatible version, and the code ran on 2.1. If a future SQLAlchemy ever breaks something, add `SQLAlchemy==2.0.*` to the three requirements files.

**Contents:** 1 Before you start · 2 Project structure · 3 How the pieces fit · 4 Auth service · 5 Product service · 6 Cart service · 7 Run it on your laptop · 8 Docker images · 9 The CloudFormation templates · 10 Deploy · 11 Test, operate and delete · 12 Troubleshooting · 13 What to add next

---

## 1. Before you start

| Need | Notes |
|---|---|
| **Python 3.12 or newer** | `python3 --version`. |
| **Docker** | Runs the local database and builds the images. |
| **AWS CLI v2** | Run `aws configure` (or `aws sso login`). Your AWS user must be allowed to create VPCs, IAM roles, ECR repositories, RDS databases, Secrets Manager secrets, load balancers and ECS services. An administrator user is simplest for learning. |
| An AWS account | Everything in section 9 onwards costs money while it runs. |

The commands are for macOS and Linux (on Windows use WSL). Pick a region and keep using it. Mumbai is shown here:

```bash
export AWS_REGION=ap-south-1
```

---

## 2. Project structure

Create a folder `amazon-mini/` (a single git repository) with this layout. Each service is a separate Flask project with its own database schema and its own image. A service is just **one `app.py`**, a list of libraries and a Dockerfile.

```
amazon-mini/
├── .gitignore
├── auth-service/
│   ├── app.py
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .dockerignore
├── product-service/
│   └── app.py, requirements.txt, Dockerfile, .dockerignore
├── cart-service/
│   └── app.py, requirements.txt, Dockerfile, .dockerignore
├── deploy/
│   ├── ecr.yaml
│   ├── amazon-mini.yaml
│   └── deploy.sh
└── scripts/
    ├── local-env.sh
    └── smoke-test.sh
```

`.gitignore`:

```text
__pycache__/
*.pyc
.venv/
venv/
.idea/
.vscode/
.DS_Store
```

---

## 3. How the pieces fit

**Login and the token.** `POST /api/auth/login` checks the password (stored as a salted hash, never as plain text) and returns a **JWT**: a small signed text that says "this is user 7, role USER, valid for 60 minutes". **Flask-JWT-Extended** makes and checks the token. The client sends it on every later request as `Authorization: Bearer <token>`. The **cart service never calls the auth service**: it checks the token's signature itself, using the same secret (`JWT_SECRET`). A forged or expired token is rejected with `401`, and the user id used for the cart always comes from the verified token, never from the request body, so nobody can read someone else's cart.

**One database server, three schemas.** All three services connect to the same RDS server (cheaper than three), but each uses its **own schema**: `auth.users`, `catalog.products`, `cart.cart_items`. **Flask-SQLAlchemy** maps Python classes to those tables. A service's models name their schema, and at startup the service runs `CREATE SCHEMA IF NOT EXISTS` and `create_all()`. The services never read each other's tables: the cart service asks the product service over HTTP for a product's name, price and stock. (Using one shared database user is a simplification; section 13 mentions separate users.)

**Starting up safely.** On AWS, several containers (and several gunicorn workers inside each) can start at the same moment on a brand-new database. A **PostgreSQL advisory lock** inside the startup code makes them take turns, so nobody creates the same table twice and the 10 products are inserted exactly once. A restart finds the tables and the products already there and does nothing. `create_all()` only creates what is **missing**: it never changes an existing table, so when you later change a model you need migrations (section 13).

**The 10 products.** `SEED_PRODUCTS` in the product service is the starter catalog. It is inserted only when the `products` table is empty.

**Why a price copy in the cart.** The cart stores the product's name and price **at the moment it was added**. It is simple and fast, but a price change later does not update carts that already hold the product. Adding the item again refreshes the copy.

**Service to service.** The cart service calls `http://product.amazonmini.local:8082/api/products/{id}` (a private DNS name that only exists inside the VPC) with the `requests` library and a short timeout. Locally it calls `http://localhost:8082`.

**Settings come from environment variables** (`DB_HOST`, `DB_PASSWORD`, `JWT_SECRET`, ...). On AWS, ECS provides them. On your laptop, `scripts/local-env.sh` sets them.

**Errors** always look like `{"error": "..."}`.

---

## 4. Auth service

**`auth-service/requirements.txt`**

```text
Flask==3.1.3
Flask-SQLAlchemy==3.1.1
Flask-JWT-Extended==4.7.4
psycopg2-binary==2.9.13
gunicorn==27.0.1
```

**`auth-service/app.py`**

```python
import os
import re
import time
from datetime import timedelta

from flask import Flask, jsonify, request
from flask_jwt_extended import JWTManager, create_access_token, get_jwt_identity, jwt_required
from flask_sqlalchemy import SQLAlchemy
from sqlalchemy import text
from sqlalchemy.engine import URL
from sqlalchemy.exc import IntegrityError, OperationalError
from werkzeug.exceptions import HTTPException
from werkzeug.security import check_password_hash, generate_password_hash

SCHEMA = "auth"  # this service only uses its own schema
db = SQLAlchemy()


def env(name, default=None):
    value = os.environ.get(name, default)
    if value is None:
        raise RuntimeError(f"Environment variable {name} is required")
    return value


# ---------------------------------------------------------------- errors
class ApiError(Exception):
    def __init__(self, status, message):
        self.status = status
        self.message = message


def error(message, status):
    return jsonify({"error": message}), status


# ---------------------------------------------------------------- model
class User(db.Model):
    __tablename__ = "users"
    __table_args__ = {"schema": SCHEMA}

    id = db.Column(db.BigInteger, primary_key=True)
    username = db.Column(db.String(50), unique=True, nullable=False)
    password_hash = db.Column(db.String(255), nullable=False)
    role = db.Column(db.String(20), nullable=False, default="USER")
    created_at = db.Column(db.DateTime(timezone=True), server_default=db.func.now(), nullable=False)

    def to_dict(self):
        return {"id": self.id, "username": self.username, "role": self.role}


# ---------------------------------------------------------------- setup
def init_db():
    """Create the schema and the tables if they are missing. The advisory lock makes
    several containers starting at the same moment take turns instead of colliding."""
    for attempt in range(10):
        try:
            with db.engine.begin() as conn:
                conn.execute(text("SELECT pg_advisory_xact_lock(8081)"))
                conn.execute(text(f"CREATE SCHEMA IF NOT EXISTS {SCHEMA}"))
                db.metadata.create_all(conn)
            return
        except OperationalError:
            if attempt == 9:
                raise
            time.sleep(3)  # the database may still be starting


def create_app():
    app = Flask(__name__)

    secret = env("JWT_SECRET")  # no default on purpose: the service refuses to start without it
    if len(secret.encode()) < 32:
        raise RuntimeError("JWT_SECRET must be at least 32 characters long")

    app.config["SQLALCHEMY_DATABASE_URI"] = URL.create(
        "postgresql+psycopg2",
        username=env("DB_USER", "amazonmini"),
        password=env("DB_PASSWORD"),
        host=env("DB_HOST"),
        port=int(env("DB_PORT", "5432")),
        database=env("DB_NAME", "amazonmini"),
        query={"sslmode": env("DB_SSLMODE", "require")},
    )
    app.config["SQLALCHEMY_ENGINE_OPTIONS"] = {"pool_pre_ping": True}
    app.config["JWT_SECRET_KEY"] = secret
    app.config["JWT_ENCODE_ISSUER"] = "amazon-mini-auth"
    app.config["JWT_DECODE_ISSUER"] = "amazon-mini-auth"
    app.config["JWT_ACCESS_TOKEN_EXPIRES"] = timedelta(minutes=int(env("JWT_MINUTES", "60")))

    db.init_app(app)
    jwt = JWTManager(app)

    # Every error leaves the service as {"error": "..."}
    @jwt.unauthorized_loader
    def missing_token(reason):
        return error("Missing bearer token", 401)

    @jwt.invalid_token_loader
    def invalid_token(reason):
        return error("Invalid or expired token", 401)

    @jwt.expired_token_loader
    def expired_token(header, payload):
        return error("Invalid or expired token", 401)

    @app.errorhandler(ApiError)
    def api_error(e):
        return error(e.message, e.status)

    @app.errorhandler(HTTPException)
    def http_error(e):
        return error(e.name, e.code)

    @app.errorhandler(Exception)
    def unexpected(e):
        app.logger.exception("Unhandled error")
        return error("Internal server error", 500)

    # ------------------------------------------------------------ routes
    @app.get("/health")
    def health():
        try:
            db.session.execute(text("SELECT 1"))
        except Exception:
            return jsonify({"status": "DOWN"}), 503
        return jsonify({"status": "UP"})

    @app.post("/api/auth/register")
    def register():
        body = request.get_json(silent=True)
        if not isinstance(body, dict):
            raise ApiError(400, "Malformed JSON body")
        username = body.get("username")
        password = body.get("password")
        if not isinstance(username, str) or not re.fullmatch(r"[A-Za-z0-9_.-]{3,30}", username):
            raise ApiError(400, "username must be 3 to 30 characters: letters, digits, _ . -")
        if not isinstance(password, str) or not 8 <= len(password) <= 64:
            raise ApiError(400, "password must be 8 to 64 characters")
        if User.query.filter_by(username=username).first():
            raise ApiError(409, "Username already taken")
        user = User(username=username, password_hash=generate_password_hash(password), role="USER")
        db.session.add(user)
        try:
            db.session.commit()
        except IntegrityError:  # two people registering the same name at the same instant
            db.session.rollback()
            raise ApiError(409, "Username already taken")
        return jsonify(user.to_dict()), 201

    @app.post("/api/auth/login")
    def login():
        body = request.get_json(silent=True)
        if not isinstance(body, dict):
            raise ApiError(400, "Malformed JSON body")
        username = body.get("username")
        password = body.get("password")
        if not isinstance(username, str) or not isinstance(password, str) or not username or not password:
            raise ApiError(400, "username and password are required")
        user = User.query.filter_by(username=username).first()
        # The same message for "no such user" and "wrong password", so nobody can probe for usernames.
        if user is None or not check_password_hash(user.password_hash, password):
            raise ApiError(401, "Invalid username or password")
        token = create_access_token(
            identity=str(user.id),
            additional_claims={"username": user.username, "role": user.role},
        )
        expires = app.config["JWT_ACCESS_TOKEN_EXPIRES"]
        return jsonify({
            "access_token": token,
            "token_type": "Bearer",
            "expires_in": int(expires.total_seconds()),
        })

    @app.get("/api/auth/me")
    @jwt_required()
    def me():
        user = db.session.get(User, int(get_jwt_identity()))
        if user is None:
            raise ApiError(401, "User no longer exists")
        return jsonify(user.to_dict())

    with app.app_context():
        init_db()

    return app


app = create_app()

if __name__ == "__main__":
    app.run(port=8081)
```

**What to notice**

- `requirements.txt` : **Flask** (the web framework), **Flask-SQLAlchemy** (the database layer), **Flask-JWT-Extended** (make and check tokens), **psycopg2-binary** (the PostgreSQL driver) and **gunicorn** (the production web server the Dockerfile uses). Password hashing comes from `werkzeug.security`, which is installed with Flask.
- `env()` and the settings : the database address, user and password come from **environment variables**. `JWT_SECRET` has **no default**: if it is missing or shorter than 32 characters, the service refuses to start instead of silently using a weak key. `sslmode=require` (the default) makes the connection to RDS encrypted.
- `User` : the model for the table `auth.users`. `__table_args__ = {"schema": SCHEMA}` puts it in the `auth` schema.
- `init_db()` : under the advisory lock it creates the schema and the tables. If the database is not reachable yet, it retries for about 30 seconds.
- `create_access_token(...)` : signs the token (HS256). `identity` is the user id **as text** (the JWT standard wants the `sub` claim to be a string), and `additional_claims` adds `username` and `role`. `JWT_ENCODE_ISSUER` and `JWT_DECODE_ISSUER` stamp and check the issuer `amazon-mini-auth`.
- The three `@jwt...loader` functions : by default Flask-JWT-Extended answers `422` for a bad token and uses its own message format. These make every problem a `401 {"error": ...}`.
- `login` : returns the same `401` message for "no such user" and "wrong password", so nobody can use the login to find out which usernames exist.
- `/health` : a tiny page that runs `SELECT 1`. The load balancer calls it to decide whether the container is healthy (`503` if the database is unreachable).

---

## 5. Product service

**`product-service/requirements.txt`** : the same as the auth service's, without Flask-JWT-Extended (this service has no tokens and no passwords)

```text
Flask==3.1.3
Flask-SQLAlchemy==3.1.1
psycopg2-binary==2.9.13
gunicorn==27.0.1
```

**`product-service/app.py`**

```python
import os
import time

from flask import Flask, jsonify, request
from flask_sqlalchemy import SQLAlchemy
from sqlalchemy import func, select, text
from sqlalchemy.engine import URL
from sqlalchemy.exc import OperationalError
from werkzeug.exceptions import HTTPException

SCHEMA = "catalog"  # this service only uses its own schema
db = SQLAlchemy()

# The 10 starter products. They are inserted once, when the products table is empty.
SEED_PRODUCTS = [
    ("Wireless Headphones", "Over-ear Bluetooth headphones with 30 hours of battery life.", "89.99", "Electronics", 60),
    ("Mechanical Keyboard", "Compact 75 percent keyboard with tactile switches and USB-C.", "74.50", "Electronics", 45),
    ("20000 mAh Power Bank", "Fast-charging power bank with two USB-C ports and one USB-A port.", "29.99", "Electronics", 120),
    ("Stainless Steel Water Bottle", "Insulated 1 litre bottle. Keeps drinks cold for 24 hours.", "18.00", "Home", 200),
    ("Ceramic Coffee Mug Set", "Set of four 350 ml mugs, dishwasher and microwave safe.", "24.50", "Home", 80),
    ("LED Desk Lamp", "Dimmable desk lamp with three colour temperatures and a USB port.", "32.75", "Home", 70),
    ("Learning Python: A Beginner Guide", "Paperback introduction to Python with exercises in every chapter.", "27.00", "Books", 90),
    ("Cloud Computing Handbook", "Paperback guide to servers, networks, storage and deployments.", "34.90", "Books", 55),
    ("Running Shoes", "Lightweight road running shoes with a cushioned sole.", "64.99", "Sports", 100),
    ("Yoga Mat 6 mm", "Non-slip 6 mm mat with a carrying strap.", "21.25", "Sports", 150),
]


def env(name, default=None):
    value = os.environ.get(name, default)
    if value is None:
        raise RuntimeError(f"Environment variable {name} is required")
    return value


class ApiError(Exception):
    def __init__(self, status, message):
        self.status = status
        self.message = message


def error(message, status):
    return jsonify({"error": message}), status


class Product(db.Model):
    __tablename__ = "products"
    __table_args__ = (
        db.CheckConstraint("price >= 0", name="products_price_check"),
        db.CheckConstraint("stock >= 0", name="products_stock_check"),
        {"schema": SCHEMA},
    )

    id = db.Column(db.BigInteger, primary_key=True)
    name = db.Column(db.String(120), nullable=False)
    description = db.Column(db.String(500), nullable=False)
    price = db.Column(db.Numeric(10, 2), nullable=False)
    category = db.Column(db.String(40), nullable=False, index=True)
    stock = db.Column(db.Integer, nullable=False, default=0)

    def to_dict(self):
        return {
            "id": self.id,
            "name": self.name,
            "description": self.description,
            "price": float(self.price),
            "category": self.category,
            "stock": self.stock,
        }


def init_db():
    """Create the schema and table if missing, and insert the 10 products if the table is empty.
    The advisory lock makes several containers starting together take turns."""
    for attempt in range(10):
        try:
            with db.engine.begin() as conn:
                conn.execute(text("SELECT pg_advisory_xact_lock(8082)"))
                conn.execute(text(f"CREATE SCHEMA IF NOT EXISTS {SCHEMA}"))
                db.metadata.create_all(conn)
                count = conn.execute(select(func.count()).select_from(Product.__table__)).scalar()
                if count == 0:
                    conn.execute(
                        Product.__table__.insert(),
                        [
                            {"name": n, "description": d, "price": p, "category": c, "stock": s}
                            for n, d, p, c, s in SEED_PRODUCTS
                        ],
                    )
            return
        except OperationalError:
            if attempt == 9:
                raise
            time.sleep(3)


def create_app():
    app = Flask(__name__)
    app.config["SQLALCHEMY_DATABASE_URI"] = URL.create(
        "postgresql+psycopg2",
        username=env("DB_USER", "amazonmini"),
        password=env("DB_PASSWORD"),
        host=env("DB_HOST"),
        port=int(env("DB_PORT", "5432")),
        database=env("DB_NAME", "amazonmini"),
        query={"sslmode": env("DB_SSLMODE", "require")},
    )
    app.config["SQLALCHEMY_ENGINE_OPTIONS"] = {"pool_pre_ping": True}
    db.init_app(app)

    @app.errorhandler(ApiError)
    def api_error(e):
        return error(e.message, e.status)

    @app.errorhandler(HTTPException)
    def http_error(e):
        return error(e.name, e.code)

    @app.errorhandler(Exception)
    def unexpected(e):
        app.logger.exception("Unhandled error")
        return error("Internal server error", 500)

    @app.get("/health")
    def health():
        try:
            db.session.execute(text("SELECT 1"))
        except Exception:
            return jsonify({"status": "DOWN"}), 503
        return jsonify({"status": "UP"})

    # GET /api/products or GET /api/products?category=Books
    @app.get("/api/products")
    def list_products():
        query = Product.query.order_by(Product.id)
        category = (request.args.get("category") or "").strip()
        if category:
            query = query.filter(func.lower(Product.category) == category.lower())
        return jsonify([p.to_dict() for p in query.all()])

    @app.get("/api/products/<product_id>")
    def get_product(product_id):
        if not product_id.isdigit():
            raise ApiError(400, "Invalid product id")
        product = db.session.get(Product, int(product_id))
        if product is None:
            raise ApiError(404, "Product not found")
        return jsonify(product.to_dict())

    with app.app_context():
        init_db()

    return app


app = create_app()

if __name__ == "__main__":
    app.run(port=8082)
```

**What to notice**

- `SEED_PRODUCTS` is the pre-loaded catalog: 10 products in 4 categories (Electronics, Home, Books, Sports). `init_db()` inserts them only if the table is empty, so restarts never duplicate them. To change the starter data on an existing database, edit the rows with SQL or (later) the admin page; changing the list does nothing once the table has data.
- Prices are `Numeric(10, 2)` in the database (exact decimals) and are sent as plain JSON numbers (`89.99`).
- `GET /api/products?category=books` ignores upper and lower case. `/api/products/abc` answers `400`, an unknown number `404`.
- There is no login on the product service: anyone can browse. Adding, editing and deleting products (the admin page you want later) will be new endpoints that check the `role` claim in the JWT (section 13).

---

## 6. Cart service

**`cart-service/requirements.txt`** : the same as the auth service's, plus `requests` (to call the product service)

```text
Flask==3.1.3
Flask-SQLAlchemy==3.1.1
Flask-JWT-Extended==4.7.4
psycopg2-binary==2.9.13
requests==2.34.2
gunicorn==27.0.1
```

**`cart-service/app.py`**

```python
import os
import time
from decimal import Decimal

import requests
from flask import Flask, jsonify, request
from flask_jwt_extended import JWTManager, get_jwt_identity, jwt_required
from flask_sqlalchemy import SQLAlchemy
from sqlalchemy import text
from sqlalchemy.engine import URL
from sqlalchemy.exc import IntegrityError, OperationalError
from werkzeug.exceptions import HTTPException

SCHEMA = "cart"  # this service only uses its own schema
db = SQLAlchemy()


def env(name, default=None):
    value = os.environ.get(name, default)
    if value is None:
        raise RuntimeError(f"Environment variable {name} is required")
    return value


class ApiError(Exception):
    def __init__(self, status, message):
        self.status = status
        self.message = message


def error(message, status):
    return jsonify({"error": message}), status


class CartItem(db.Model):
    __tablename__ = "cart_items"
    __table_args__ = (
        db.UniqueConstraint("user_id", "product_id", name="cart_items_user_product_key"),
        db.CheckConstraint("quantity > 0", name="cart_items_quantity_check"),
        {"schema": SCHEMA},
    )

    id = db.Column(db.BigInteger, primary_key=True)
    user_id = db.Column(db.BigInteger, nullable=False, index=True)
    product_id = db.Column(db.BigInteger, nullable=False)
    # A copy of the product's name and price at the moment it was added to the cart.
    product_name = db.Column(db.String(120), nullable=False)
    unit_price = db.Column(db.Numeric(10, 2), nullable=False)
    quantity = db.Column(db.Integer, nullable=False)


def init_db():
    """Create the schema and table if missing. The advisory lock makes containers take turns."""
    for attempt in range(10):
        try:
            with db.engine.begin() as conn:
                conn.execute(text("SELECT pg_advisory_xact_lock(8083)"))
                conn.execute(text(f"CREATE SCHEMA IF NOT EXISTS {SCHEMA}"))
                db.metadata.create_all(conn)
            return
        except OperationalError:
            if attempt == 9:
                raise
            time.sleep(3)


def cart_json(user_id):
    rows = CartItem.query.filter_by(user_id=user_id).order_by(CartItem.id).all()
    lines = [
        {
            "productId": r.product_id,
            "name": r.product_name,
            "unitPrice": float(r.unit_price),
            "quantity": r.quantity,
            "lineTotal": float(r.unit_price * r.quantity),
        }
        for r in rows
    ]
    total = sum((r.unit_price * r.quantity for r in rows), Decimal("0"))
    return {"items": lines, "itemCount": sum(r.quantity for r in rows), "total": float(total)}


def quantity_from(body):
    """Reads and checks "quantity" (a whole number from 1 to 99)."""
    quantity = body.get("quantity")
    if isinstance(quantity, bool) or not isinstance(quantity, int) or not 1 <= quantity <= 99:
        raise ApiError(400, "quantity must be a whole number from 1 to 99")
    return quantity


def json_body():
    body = request.get_json(silent=True)
    if not isinstance(body, dict):
        raise ApiError(400, "Malformed JSON body")
    return body


def create_app():
    app = Flask(__name__)

    secret = env("JWT_SECRET")  # must be the same value the auth service uses
    if len(secret.encode()) < 32:
        raise RuntimeError("JWT_SECRET must be at least 32 characters long")

    product_url = env("PRODUCT_SERVICE_URL", "http://localhost:8082").rstrip("/")

    app.config["SQLALCHEMY_DATABASE_URI"] = URL.create(
        "postgresql+psycopg2",
        username=env("DB_USER", "amazonmini"),
        password=env("DB_PASSWORD"),
        host=env("DB_HOST"),
        port=int(env("DB_PORT", "5432")),
        database=env("DB_NAME", "amazonmini"),
        query={"sslmode": env("DB_SSLMODE", "require")},
    )
    app.config["SQLALCHEMY_ENGINE_OPTIONS"] = {"pool_pre_ping": True}
    # The cart only VERIFIES tokens made by the auth service. Same secret, same issuer.
    app.config["JWT_SECRET_KEY"] = secret
    app.config["JWT_DECODE_ISSUER"] = "amazon-mini-auth"

    db.init_app(app)
    jwt = JWTManager(app)

    @jwt.unauthorized_loader
    def missing_token(reason):
        return error("Missing bearer token", 401)

    @jwt.invalid_token_loader
    def invalid_token(reason):
        return error("Invalid or expired token", 401)

    @jwt.expired_token_loader
    def expired_token(header, payload):
        return error("Invalid or expired token", 401)

    @app.errorhandler(ApiError)
    def api_error(e):
        return error(e.message, e.status)

    @app.errorhandler(HTTPException)
    def http_error(e):
        return error(e.name, e.code)

    @app.errorhandler(Exception)
    def unexpected(e):
        app.logger.exception("Unhandled error")
        return error("Internal server error", 500)

    def fetch_product(product_id):
        """Asks the product service about a product. None means "no such product"."""
        try:
            response = requests.get(f"{product_url}/api/products/{product_id}", timeout=(2, 3))
        except requests.RequestException:
            raise ApiError(502, "Product service is not available")
        if response.status_code == 404:
            return None
        if response.status_code != 200:
            raise ApiError(502, "Product service is not available")
        return response.json()

    def check_stock(product, wanted):
        stock = product.get("stock")
        if stock is not None and wanted > stock:
            raise ApiError(409, f"Only {stock} in stock")

    @app.get("/health")
    def health():
        try:
            db.session.execute(text("SELECT 1"))
        except Exception:
            return jsonify({"status": "DOWN"}), 503
        return jsonify({"status": "UP"})

    # The user id ALWAYS comes from the verified token, never from the request body.
    @app.get("/api/cart")
    @jwt_required()
    def get_cart():
        return jsonify(cart_json(int(get_jwt_identity())))

    @app.post("/api/cart/items")
    @jwt_required()
    def add_item():
        user_id = int(get_jwt_identity())
        body = json_body()
        product_id = body.get("productId")
        if isinstance(product_id, bool) or not isinstance(product_id, int):
            raise ApiError(400, "productId must be a whole number")
        quantity = quantity_from(body)

        product = fetch_product(product_id)
        if product is None:
            raise ApiError(404, "Product not found")
        item = CartItem.query.filter_by(user_id=user_id, product_id=product_id).first()
        new_quantity = (item.quantity if item else 0) + quantity
        check_stock(product, new_quantity)
        price = Decimal(str(product["price"]))
        if item is None:
            db.session.add(CartItem(user_id=user_id, product_id=product_id,
                                    product_name=product["name"], unit_price=price, quantity=new_quantity))
        else:  # adding again refreshes the copy of the name and price
            item.product_name = product["name"]
            item.unit_price = price
            item.quantity = new_quantity
        try:
            db.session.commit()
        except IntegrityError:  # two requests added the same new product at the same instant
            db.session.rollback()
            raise ApiError(409, "Please try again")
        return jsonify(cart_json(user_id))

    @app.put("/api/cart/items/<product_id>")
    @jwt_required()
    def set_quantity(product_id):
        user_id = int(get_jwt_identity())
        if not product_id.isdigit():
            raise ApiError(400, "Invalid productId")
        quantity = quantity_from(json_body())
        item = CartItem.query.filter_by(user_id=user_id, product_id=int(product_id)).first()
        if item is None:
            raise ApiError(404, "Item is not in your cart")
        product = fetch_product(int(product_id))
        if product is None:
            raise ApiError(404, "Product not found")
        check_stock(product, quantity)
        item.quantity = quantity
        db.session.commit()
        return jsonify(cart_json(user_id))

    @app.delete("/api/cart/items/<product_id>")
    @jwt_required()
    def remove_item(product_id):
        user_id = int(get_jwt_identity())
        if not product_id.isdigit():
            raise ApiError(400, "Invalid productId")
        deleted = CartItem.query.filter_by(user_id=user_id, product_id=int(product_id)).delete()
        db.session.commit()
        if deleted == 0:
            raise ApiError(404, "Item is not in your cart")
        return jsonify(cart_json(user_id))

    @app.delete("/api/cart")
    @jwt_required()
    def clear_cart():
        CartItem.query.filter_by(user_id=int(get_jwt_identity())).delete()
        db.session.commit()
        return "", 204

    with app.app_context():
        init_db()

    return app


app = create_app()

if __name__ == "__main__":
    app.run(port=8083)
```

**What to notice**

- `@jwt_required()` in front of a route means: no valid token, no entry. Flask-JWT-Extended checks the signature, the expiry and the issuer, and the route then reads the user id with `get_jwt_identity()`. The health page has no `@jwt_required()`, so the load balancer can reach it without a token.
- The cart only has `JWT_SECRET_KEY` and `JWT_DECODE_ISSUER`: it can **check** tokens but has no code that makes them. The secret must be the same value the auth service uses.
- `add_item` first asks the product service whether the product exists (`404` if not) and how many are in stock (`409` if you ask for more), then adds to the quantity if the product is already in the cart.
- `fetch_product` uses `timeout=(2, 3)` (2 seconds to connect, 3 to read), so a slow product service cannot make the cart wait forever. If the product service is down, the cart answers a clean `502 {"error": "Product service is not available"}`.
- Money is added up with `Decimal`, not `float`, and converted to a number only for the JSON answer.
- A response looks like `{"itemCount":2,"items":[{"lineTotal":179.98,"name":"Wireless Headphones","productId":1,"quantity":2,"unitPrice":89.99}],"total":179.98}` (Flask sorts the keys alphabetically).

---

## 7. Run it on your laptop

**1. Start PostgreSQL** (the user, password and database name match `scripts/local-env.sh`):

```bash
docker run -d --name amazonmini-db -p 5432:5432 \
  -e POSTGRES_USER=amazonmini -e POSTGRES_PASSWORD=amazonmini -e POSTGRES_DB=amazonmini \
  postgres:16
```

**2. Install the libraries** into one virtual environment for all three services (from the `amazon-mini` folder):

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r auth-service/requirements.txt -r product-service/requirements.txt -r cart-service/requirements.txt
```

**3. The local settings.** Save this as **`scripts/local-env.sh`**:

```bash
# Settings for running the services on your laptop. Use it with:  source scripts/local-env.sh
export DB_HOST=localhost
export DB_PORT=5432
export DB_NAME=amazonmini
export DB_USER=amazonmini
export DB_PASSWORD=amazonmini
export DB_SSLMODE=disable          # the local Postgres container has no TLS; RDS does
export JWT_SECRET=local-dev-secret-local-dev-secret-0123456789
export PRODUCT_SERVICE_URL=http://localhost:8082
```

**4. Start the three services**, each in its own terminal. In **every** terminal, first go to the `amazon-mini` folder, then `source .venv/bin/activate` and `source scripts/local-env.sh`, and then:

```bash
cd auth-service    && flask --app app run --port 8081     # terminal 1
cd product-service && flask --app app run --port 8082     # terminal 2
cd cart-service    && flask --app app run --port 8083     # terminal 3
```

On the first start each service creates its schema and tables, and the product service inserts the 10 products. (`flask run` is the development server; the Docker images use gunicorn.)

**5. Run the smoke test** (a fourth terminal). It reads the catalog, registers a user, logs in, fills the cart, tries a product that does not exist, and empties the cart:

**`scripts/smoke-test.sh`**

```bash
#!/usr/bin/env bash
# End-to-end check of the three services: products, register, login, cart.
#
#   bash scripts/smoke-test.sh                       local run (ports 8081, 8082, 8083)
#   bash scripts/smoke-test.sh http://ALB-ADDRESS    AWS (everything is behind the load balancer)
set -euo pipefail

BASE="${1:-}"
if [ -n "$BASE" ]; then
  AUTH="$BASE"; PRODUCTS="$BASE"; CART="$BASE"
else
  AUTH=http://localhost:8081; PRODUCTS=http://localhost:8082; CART=http://localhost:8083
fi

NAME="shopper$(date +%s)"
PASS="correct-horse-battery"
JSON="Content-Type: application/json"

step() { echo; echo "== $1"; }
fail() { echo "FAILED: $1" >&2; exit 1; }
code() { curl -s -o /dev/null -w "%{http_code}" "$@"; }   # prints only the HTTP status code

step "1. The catalog has 10 products"
COUNT=$(curl -fsS "$PRODUCTS/api/products" | grep -o '"id"' | wc -l | tr -d ' ')
[ "$COUNT" = "10" ] || fail "expected 10 products, got $COUNT"
echo "10 products"

step "2. The cart refuses a request without a token"
[ "$(code "$CART/api/cart")" = "401" ] || fail "expected 401 from /api/cart without a token"
echo "401, as it should be"

step "3. Register $NAME"
[ "$(code -X POST "$AUTH/api/auth/register" -H "$JSON" -d "{\"username\":\"$NAME\",\"password\":\"$PASS\"}")" = "201" ] \
  || fail "register did not return 201"
echo "registered"

step "4. Log in and keep the token"
LOGIN=$(curl -fsS -X POST "$AUTH/api/auth/login" -H "$JSON" -d "{\"username\":\"$NAME\",\"password\":\"$PASS\"}")
TOKEN=$(echo "$LOGIN" | sed -n 's/.*"access_token":"\([^"]*\)".*/\1/p')
[ -n "$TOKEN" ] || fail "no access_token in: $LOGIN"
AUTHZ="Authorization: Bearer $TOKEN"
echo "got a token (${#TOKEN} characters)"

step "5. Add 2 x product 1 and 1 x product 4 to the cart"
curl -fsS -X POST "$CART/api/cart/items" -H "$AUTHZ" -H "$JSON" -d '{"productId":1,"quantity":2}' > /dev/null
curl -fsS -X POST "$CART/api/cart/items" -H "$AUTHZ" -H "$JSON" -d '{"productId":4,"quantity":1}' > /dev/null
CARTJSON=$(curl -fsS "$CART/api/cart" -H "$AUTHZ")
echo "$CARTJSON"
echo "$CARTJSON" | grep -q '"itemCount":3'  || fail "expected itemCount 3"
echo "$CARTJSON" | grep -q '"total":197.98' || fail "expected total 197.98 (2 x 89.99 + 18.00)"

step "6. A product that does not exist is a 404"
[ "$(code -X POST "$CART/api/cart/items" -H "$AUTHZ" -H "$JSON" -d '{"productId":9999,"quantity":1}')" = "404" ] \
  || fail "expected 404 for an unknown product"
echo "404, as it should be"

step "7. Remove product 4, then empty the cart"
curl -fsS -X DELETE "$CART/api/cart/items/4" -H "$AUTHZ" > /dev/null
[ "$(code -X DELETE "$CART/api/cart" -H "$AUTHZ")" = "204" ] || fail "expected 204 when emptying the cart"
curl -fsS "$CART/api/cart" -H "$AUTHZ" | grep -q '"itemCount":0' || fail "cart should be empty"
echo "cart is empty"

echo
echo "All checks passed."
```

```bash
bash scripts/smoke-test.sh          # ends with "All checks passed."
```

**6. Or try it by hand:**

```bash
curl http://localhost:8082/api/products                 # all 10 products
curl "http://localhost:8082/api/products?category=Books"

curl -X POST http://localhost:8081/api/auth/register -H "Content-Type: application/json" \
  -d '{"username":"ada","password":"correct-horse-battery"}'

TOKEN=$(curl -s -X POST http://localhost:8081/api/auth/login -H "Content-Type: application/json" \
  -d '{"username":"ada","password":"correct-horse-battery"}' | sed -n 's/.*"access_token":"\([^"]*\)".*/\1/p')

curl -X POST http://localhost:8083/api/cart/items -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -d '{"productId":1,"quantity":2}'
curl http://localhost:8083/api/cart -H "Authorization: Bearer $TOKEN"
```

To look inside the database: `docker exec -it amazonmini-db psql -U amazonmini -c "select id, name, price from catalog.products"`. When you are finished: `docker rm -f amazonmini-db`.

---

## 8. Docker images

Every service gets the same Dockerfile apart from the port. It starts from a small official Python image, installs the pinned libraries (this layer is cached, so rebuilding after a code change is fast), copies `app.py`, runs as a normal user (not root) and starts the app with **gunicorn** with 2 worker processes.

**`auth-service/Dockerfile`**

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

# Run as a normal user, not root
RUN useradd --system --uid 10001 app

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .

USER app
EXPOSE 8081
# 2 worker processes; gunicorn is the production web server (flask run is for development only)
CMD ["gunicorn", "--bind", "0.0.0.0:8081", "--workers", "2", "--access-logfile", "-", "app:app"]
```

Create the other two from it, and add the same `.dockerignore` to each service folder:

```bash
sed 's/8081/8082/g' auth-service/Dockerfile > product-service/Dockerfile
sed 's/8081/8083/g' auth-service/Dockerfile > cart-service/Dockerfile
cp auth-service/.dockerignore product-service/.dockerignore
cp auth-service/.dockerignore cart-service/.dockerignore
```

`.dockerignore` (keeps virtual environments and editor files out of the image build):

```text
__pycache__/
*.pyc
.venv/
venv/
.git/
.idea/
.vscode/
```

(`deploy.sh` builds the images for you in section 10. Build with `--platform linux/amd64`: a Mac with an Apple chip would otherwise build ARM images, which the x86 Fargate tasks cannot run. You do not need to build them by hand.)

---

## 9. The CloudFormation templates

There are **two** templates because ECS cannot start a service before its image exists, and the image needs a repository to be pushed to:

1. `ecr.yaml` : the three image repositories. Deployed first.
2. `amazon-mini.yaml` : everything else. It takes the three image addresses as parameters.

### 9.1 `deploy/ecr.yaml`

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: Amazon Mini - the three image repositories (ECR). Deploy this first, then push the images.

Resources:
  AuthRepository:
    Type: AWS::ECR::Repository
    Properties:
      RepositoryName: amazon-mini/auth-service
      EmptyOnDelete: true            # deleting the stack also deletes the images
      ImageScanningConfiguration: { ScanOnPush: true }
      LifecyclePolicy:
        LifecyclePolicyText: '{"rules":[{"rulePriority":1,"description":"Keep the last 10 images","selection":{"tagStatus":"any","countType":"imageCountMoreThan","countNumber":10},"action":{"type":"expire"}}]}'

  ProductRepository:
    Type: AWS::ECR::Repository
    Properties:
      RepositoryName: amazon-mini/product-service
      EmptyOnDelete: true
      ImageScanningConfiguration: { ScanOnPush: true }
      LifecyclePolicy:
        LifecyclePolicyText: '{"rules":[{"rulePriority":1,"description":"Keep the last 10 images","selection":{"tagStatus":"any","countType":"imageCountMoreThan","countNumber":10},"action":{"type":"expire"}}]}'

  CartRepository:
    Type: AWS::ECR::Repository
    Properties:
      RepositoryName: amazon-mini/cart-service
      EmptyOnDelete: true
      ImageScanningConfiguration: { ScanOnPush: true }
      LifecyclePolicy:
        LifecyclePolicyText: '{"rules":[{"rulePriority":1,"description":"Keep the last 10 images","selection":{"tagStatus":"any","countType":"imageCountMoreThan","countNumber":10},"action":{"type":"expire"}}]}'

Outputs:
  AuthRepositoryUri:
    Value: !GetAtt AuthRepository.RepositoryUri
  ProductRepositoryUri:
    Value: !GetAtt ProductRepository.RepositoryUri
  CartRepositoryUri:
    Value: !GetAtt CartRepository.RepositoryUri
```

`EmptyOnDelete: true` lets CloudFormation delete a repository that still holds images. The lifecycle rule keeps only the last 10 images per repository, so old ones do not pile up.

### 9.2 `deploy/amazon-mini.yaml`

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: Amazon Mini - VPC, RDS PostgreSQL, load balancer and three ECS Fargate services (auth, product, cart)

Parameters:
  AuthImage:
    Type: String
    Description: Full image address with tag, for example 123456789012.dkr.ecr.ap-south-1.amazonaws.com/amazon-mini/auth-service:20261230-101500
  ProductImage:
    Type: String
    Description: Full image address with tag for the product service
  CartImage:
    Type: String
    Description: Full image address with tag for the cart service
  DesiredCount:
    Type: Number
    Default: 1
    MinValue: 1
    MaxValue: 4
    Description: How many copies (tasks) of each service to run
  DbInstanceClass:
    Type: String
    Default: db.t4g.micro
    Description: Size of the RDS database

Resources:
  # ------------------------------------------------------------------ network
  Vpc:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
      EnableDnsSupport: true
      EnableDnsHostnames: true
      Tags: [{ Key: Name, Value: amazon-mini-vpc }]

  InternetGateway:
    Type: AWS::EC2::InternetGateway
    Properties:
      Tags: [{ Key: Name, Value: amazon-mini-igw }]

  InternetGatewayAttachment:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref Vpc
      InternetGatewayId: !Ref InternetGateway

  # Two public subnets: the load balancer and the NAT gateway live here
  PublicSubnetA:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      CidrBlock: 10.0.0.0/24
      AvailabilityZone: !Select [0, !GetAZs ""]
      MapPublicIpOnLaunch: true
      Tags: [{ Key: Name, Value: amazon-mini-public-a }]

  PublicSubnetB:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      CidrBlock: 10.0.1.0/24
      AvailabilityZone: !Select [1, !GetAZs ""]
      MapPublicIpOnLaunch: true
      Tags: [{ Key: Name, Value: amazon-mini-public-b }]

  # Two private subnets: the containers and the database live here (no public IP)
  PrivateSubnetA:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      CidrBlock: 10.0.10.0/24
      AvailabilityZone: !Select [0, !GetAZs ""]
      Tags: [{ Key: Name, Value: amazon-mini-private-a }]

  PrivateSubnetB:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      CidrBlock: 10.0.11.0/24
      AvailabilityZone: !Select [1, !GetAZs ""]
      Tags: [{ Key: Name, Value: amazon-mini-private-b }]

  # Public route table: everything that is not inside the VPC goes to the internet gateway
  PublicRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref Vpc
      Tags: [{ Key: Name, Value: amazon-mini-public-rt }]

  PublicDefaultRoute:
    Type: AWS::EC2::Route
    DependsOn: InternetGatewayAttachment
    Properties:
      RouteTableId: !Ref PublicRouteTable
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId: !Ref InternetGateway

  PublicSubnetARouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PublicSubnetA
      RouteTableId: !Ref PublicRouteTable

  PublicSubnetBRouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PublicSubnetB
      RouteTableId: !Ref PublicRouteTable

  # NAT gateway: sits in a public subnet. The containers use it to pull their images from ECR.
  NatEip:
    Type: AWS::EC2::EIP
    DependsOn: InternetGatewayAttachment
    Properties:
      Domain: vpc
      Tags: [{ Key: Name, Value: amazon-mini-nat-ip }]

  NatGateway:
    Type: AWS::EC2::NatGateway
    Properties:
      AllocationId: !GetAtt NatEip.AllocationId
      SubnetId: !Ref PublicSubnetA
      Tags: [{ Key: Name, Value: amazon-mini-nat }]

  # Private route table: everything that is not inside the VPC goes to the NAT gateway
  PrivateRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref Vpc
      Tags: [{ Key: Name, Value: amazon-mini-private-rt }]

  PrivateDefaultRoute:
    Type: AWS::EC2::Route
    Properties:
      RouteTableId: !Ref PrivateRouteTable
      DestinationCidrBlock: 0.0.0.0/0
      NatGatewayId: !Ref NatGateway

  PrivateSubnetARouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PrivateSubnetA
      RouteTableId: !Ref PrivateRouteTable

  PrivateSubnetBRouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PrivateSubnetB
      RouteTableId: !Ref PrivateRouteTable

  # ----------------------------------------------------------------- firewalls
  # 1. The load balancer accepts web traffic from anywhere
  LoadBalancerSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Web traffic to the load balancer
      VpcId: !Ref Vpc
      SecurityGroupIngress:
        - { IpProtocol: tcp, FromPort: 80, ToPort: 80, CidrIp: 0.0.0.0/0 }
      Tags: [{ Key: Name, Value: amazon-mini-alb-sg }]

  # 2. The containers accept traffic only from the load balancer (and from each other, see below)
  ServiceSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: The three services (ports 8081 to 8083)
      VpcId: !Ref Vpc
      SecurityGroupIngress:
        - { IpProtocol: tcp, FromPort: 8081, ToPort: 8083, SourceSecurityGroupId: !Ref LoadBalancerSecurityGroup }
      Tags: [{ Key: Name, Value: amazon-mini-service-sg }]

  # The cart service calls the product service directly, so the containers may talk to each other
  ServiceToServiceIngress:
    Type: AWS::EC2::SecurityGroupIngress
    Properties:
      GroupId: !Ref ServiceSecurityGroup
      IpProtocol: tcp
      FromPort: 8081
      ToPort: 8083
      SourceSecurityGroupId: !Ref ServiceSecurityGroup

  # 3. The database accepts connections only from the containers
  DatabaseSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: PostgreSQL from the services only
      VpcId: !Ref Vpc
      SecurityGroupIngress:
        - { IpProtocol: tcp, FromPort: 5432, ToPort: 5432, SourceSecurityGroupId: !Ref ServiceSecurityGroup }
      Tags: [{ Key: Name, Value: amazon-mini-db-sg }]

  # ------------------------------------------------------------------ secrets
  JwtSecret:
    Type: AWS::SecretsManager::Secret
    Properties:
      Description: Key that signs the JWTs (generated, nobody ever sees it)
      GenerateSecretString:
        PasswordLength: 64
        ExcludePunctuation: true

  DbPassword:
    Type: AWS::SecretsManager::Secret
    Properties:
      Description: Password of the RDS database user (generated, nobody ever sees it)
      GenerateSecretString:
        PasswordLength: 32
        ExcludePunctuation: true

  # ----------------------------------------------------------------- database
  DbSubnetGroup:
    Type: AWS::RDS::DBSubnetGroup
    Properties:
      DBSubnetGroupDescription: Private subnets for the Amazon Mini database
      SubnetIds: [!Ref PrivateSubnetA, !Ref PrivateSubnetB]

  Database:
    Type: AWS::RDS::DBInstance
    # A learning stack: deleting the stack deletes the data. For real data use Snapshot here.
    DeletionPolicy: Delete
    Properties:
      Engine: postgres
      EngineVersion: "16"
      DBInstanceClass: !Ref DbInstanceClass
      AllocatedStorage: "20"
      StorageType: gp3
      StorageEncrypted: true
      DBName: amazonmini
      MasterUsername: amazonmini
      MasterUserPassword: !Sub "{{resolve:secretsmanager:${DbPassword}:SecretString}}"
      DBSubnetGroupName: !Ref DbSubnetGroup
      VPCSecurityGroups: [!Ref DatabaseSecurityGroup]
      PubliclyAccessible: false
      MultiAZ: false
      BackupRetentionPeriod: 1
      Tags: [{ Key: Name, Value: amazon-mini-db }]

  # ------------------------------------------------------------ load balancer
  LoadBalancer:
    Type: AWS::ElasticLoadBalancingV2::LoadBalancer
    Properties:
      Name: amazon-mini-alb
      Type: application
      Scheme: internet-facing
      Subnets: [!Ref PublicSubnetA, !Ref PublicSubnetB]
      SecurityGroups: [!Ref LoadBalancerSecurityGroup]

  # Anything that matches no rule below gets a 404
  Listener:
    Type: AWS::ElasticLoadBalancingV2::Listener
    Properties:
      LoadBalancerArn: !Ref LoadBalancer
      Port: 80
      Protocol: HTTP
      DefaultActions:
        - Type: fixed-response
          FixedResponseConfig:
            StatusCode: "404"
            ContentType: application/json
            MessageBody: '{"error":"Not found"}'

  AuthTargetGroup:
    Type: AWS::ElasticLoadBalancingV2::TargetGroup
    Properties:
      Name: amazon-mini-auth
      VpcId: !Ref Vpc
      TargetType: ip
      Protocol: HTTP
      Port: 8081
      HealthCheckPath: /health
      HealthCheckIntervalSeconds: 15
      HealthyThresholdCount: 2
      UnhealthyThresholdCount: 5
      TargetGroupAttributes:
        - { Key: deregistration_delay.timeout_seconds, Value: "30" }

  ProductTargetGroup:
    Type: AWS::ElasticLoadBalancingV2::TargetGroup
    Properties:
      Name: amazon-mini-product
      VpcId: !Ref Vpc
      TargetType: ip
      Protocol: HTTP
      Port: 8082
      HealthCheckPath: /health
      HealthCheckIntervalSeconds: 15
      HealthyThresholdCount: 2
      UnhealthyThresholdCount: 5
      TargetGroupAttributes:
        - { Key: deregistration_delay.timeout_seconds, Value: "30" }

  CartTargetGroup:
    Type: AWS::ElasticLoadBalancingV2::TargetGroup
    Properties:
      Name: amazon-mini-cart
      VpcId: !Ref Vpc
      TargetType: ip
      Protocol: HTTP
      Port: 8083
      HealthCheckPath: /health
      HealthCheckIntervalSeconds: 15
      HealthyThresholdCount: 2
      UnhealthyThresholdCount: 5
      TargetGroupAttributes:
        - { Key: deregistration_delay.timeout_seconds, Value: "30" }

  # The routing table of the whole shop: which URL goes to which service
  AuthRule:
    Type: AWS::ElasticLoadBalancingV2::ListenerRule
    Properties:
      ListenerArn: !Ref Listener
      Priority: 10
      Conditions:
        - Field: path-pattern
          PathPatternConfig: { Values: ["/api/auth/*"] }
      Actions:
        - { Type: forward, TargetGroupArn: !Ref AuthTargetGroup }

  ProductRule:
    Type: AWS::ElasticLoadBalancingV2::ListenerRule
    Properties:
      ListenerArn: !Ref Listener
      Priority: 20
      Conditions:
        - Field: path-pattern
          PathPatternConfig: { Values: ["/api/products", "/api/products/*"] }
      Actions:
        - { Type: forward, TargetGroupArn: !Ref ProductTargetGroup }

  CartRule:
    Type: AWS::ElasticLoadBalancingV2::ListenerRule
    Properties:
      ListenerArn: !Ref Listener
      Priority: 30
      Conditions:
        - Field: path-pattern
          PathPatternConfig: { Values: ["/api/cart", "/api/cart/*"] }
      Actions:
        - { Type: forward, TargetGroupArn: !Ref CartTargetGroup }

  # ------------------------------------------- private DNS: product.amazonmini.local
  PrivateNamespace:
    Type: AWS::ServiceDiscovery::PrivateDnsNamespace
    Properties:
      Name: amazonmini.local
      Vpc: !Ref Vpc

  ProductDiscovery:
    Type: AWS::ServiceDiscovery::Service
    Properties:
      Name: product
      NamespaceId: !GetAtt PrivateNamespace.Id
      DnsConfig:
        RoutingPolicy: MULTIVALUE
        DnsRecords:
          - { Type: A, TTL: 10 }
      HealthCheckCustomConfig:
        FailureThreshold: 1

  # --------------------------------------------------------------------- ecs
  Cluster:
    Type: AWS::ECS::Cluster
    Properties:
      ClusterName: amazon-mini

  AuthLogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: /ecs/amazon-mini/auth
      RetentionInDays: 7

  ProductLogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: /ecs/amazon-mini/product
      RetentionInDays: 7

  CartLogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: /ecs/amazon-mini/cart
      RetentionInDays: 7

  # The role ECS uses to START a container: pull the image, write logs, read the two secrets
  ExecutionRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal: { Service: ecs-tasks.amazonaws.com }
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
      Policies:
        - PolicyName: read-app-secrets
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action: secretsmanager:GetSecretValue
                Resource:
                  - !Ref JwtSecret
                  - !Ref DbPassword

  # ------------------------------------------------------------ the three services
  AuthTaskDefinition:
    Type: AWS::ECS::TaskDefinition
    Properties:
      Family: amazon-mini-auth
      RequiresCompatibilities: [FARGATE]
      NetworkMode: awsvpc
      Cpu: "512"
      Memory: "1024"
      ExecutionRoleArn: !GetAtt ExecutionRole.Arn
      RuntimePlatform: { OperatingSystemFamily: LINUX, CpuArchitecture: X86_64 }
      ContainerDefinitions:
        - Name: auth
          Image: !Ref AuthImage
          Essential: true
          PortMappings:
            - ContainerPort: 8081
          Environment:
            - { Name: DB_HOST, Value: !GetAtt Database.Endpoint.Address }
            - { Name: DB_NAME, Value: amazonmini }
            - { Name: DB_USER, Value: amazonmini }
          Secrets:
            - { Name: DB_PASSWORD, ValueFrom: !Ref DbPassword }
            - { Name: JWT_SECRET, ValueFrom: !Ref JwtSecret }
          LogConfiguration:
            LogDriver: awslogs
            Options:
              awslogs-group: !Ref AuthLogGroup
              awslogs-region: !Ref AWS::Region
              awslogs-stream-prefix: auth

  AuthService:
    Type: AWS::ECS::Service
    # The load balancer rule must exist before the service, and the NAT route is needed to pull the image
    DependsOn: [Listener, AuthRule, PrivateDefaultRoute, PrivateSubnetARouteTableAssociation, PrivateSubnetBRouteTableAssociation]
    Properties:
      ServiceName: amazon-mini-auth
      Cluster: !Ref Cluster
      LaunchType: FARGATE
      TaskDefinition: !Ref AuthTaskDefinition
      DesiredCount: !Ref DesiredCount
      HealthCheckGracePeriodSeconds: 120
      DeploymentConfiguration:
        MinimumHealthyPercent: 100
        MaximumPercent: 200
        DeploymentCircuitBreaker: { Enable: true, Rollback: true }
      NetworkConfiguration:
        AwsvpcConfiguration:
          AssignPublicIp: DISABLED
          Subnets: [!Ref PrivateSubnetA, !Ref PrivateSubnetB]
          SecurityGroups: [!Ref ServiceSecurityGroup]
      LoadBalancers:
        - ContainerName: auth
          ContainerPort: 8081
          TargetGroupArn: !Ref AuthTargetGroup

  ProductTaskDefinition:
    Type: AWS::ECS::TaskDefinition
    Properties:
      Family: amazon-mini-product
      RequiresCompatibilities: [FARGATE]
      NetworkMode: awsvpc
      Cpu: "512"
      Memory: "1024"
      ExecutionRoleArn: !GetAtt ExecutionRole.Arn
      RuntimePlatform: { OperatingSystemFamily: LINUX, CpuArchitecture: X86_64 }
      ContainerDefinitions:
        - Name: product
          Image: !Ref ProductImage
          Essential: true
          PortMappings:
            - ContainerPort: 8082
          Environment:
            - { Name: DB_HOST, Value: !GetAtt Database.Endpoint.Address }
            - { Name: DB_NAME, Value: amazonmini }
            - { Name: DB_USER, Value: amazonmini }
          Secrets:
            - { Name: DB_PASSWORD, ValueFrom: !Ref DbPassword }
          LogConfiguration:
            LogDriver: awslogs
            Options:
              awslogs-group: !Ref ProductLogGroup
              awslogs-region: !Ref AWS::Region
              awslogs-stream-prefix: product

  ProductService:
    Type: AWS::ECS::Service
    # The load balancer rule must exist before the service, and the NAT route is needed to pull the image
    DependsOn: [Listener, ProductRule, PrivateDefaultRoute, PrivateSubnetARouteTableAssociation, PrivateSubnetBRouteTableAssociation]
    Properties:
      ServiceName: amazon-mini-product
      Cluster: !Ref Cluster
      LaunchType: FARGATE
      TaskDefinition: !Ref ProductTaskDefinition
      DesiredCount: !Ref DesiredCount
      HealthCheckGracePeriodSeconds: 120
      DeploymentConfiguration:
        MinimumHealthyPercent: 100
        MaximumPercent: 200
        DeploymentCircuitBreaker: { Enable: true, Rollback: true }
      NetworkConfiguration:
        AwsvpcConfiguration:
          AssignPublicIp: DISABLED
          Subnets: [!Ref PrivateSubnetA, !Ref PrivateSubnetB]
          SecurityGroups: [!Ref ServiceSecurityGroup]
      LoadBalancers:
        - ContainerName: product
          ContainerPort: 8082
          TargetGroupArn: !Ref ProductTargetGroup
      ServiceRegistries:
        - RegistryArn: !GetAtt ProductDiscovery.Arn

  CartTaskDefinition:
    Type: AWS::ECS::TaskDefinition
    Properties:
      Family: amazon-mini-cart
      RequiresCompatibilities: [FARGATE]
      NetworkMode: awsvpc
      Cpu: "512"
      Memory: "1024"
      ExecutionRoleArn: !GetAtt ExecutionRole.Arn
      RuntimePlatform: { OperatingSystemFamily: LINUX, CpuArchitecture: X86_64 }
      ContainerDefinitions:
        - Name: cart
          Image: !Ref CartImage
          Essential: true
          PortMappings:
            - ContainerPort: 8083
          Environment:
            - { Name: DB_HOST, Value: !GetAtt Database.Endpoint.Address }
            - { Name: DB_NAME, Value: amazonmini }
            - { Name: DB_USER, Value: amazonmini }
            - { Name: PRODUCT_SERVICE_URL, Value: "http://product.amazonmini.local:8082" }
          Secrets:
            - { Name: DB_PASSWORD, ValueFrom: !Ref DbPassword }
            - { Name: JWT_SECRET, ValueFrom: !Ref JwtSecret }
          LogConfiguration:
            LogDriver: awslogs
            Options:
              awslogs-group: !Ref CartLogGroup
              awslogs-region: !Ref AWS::Region
              awslogs-stream-prefix: cart

  CartService:
    Type: AWS::ECS::Service
    # The load balancer rule must exist before the service, and the NAT route is needed to pull the image
    DependsOn: [Listener, CartRule, PrivateDefaultRoute, PrivateSubnetARouteTableAssociation, PrivateSubnetBRouteTableAssociation]
    Properties:
      ServiceName: amazon-mini-cart
      Cluster: !Ref Cluster
      LaunchType: FARGATE
      TaskDefinition: !Ref CartTaskDefinition
      DesiredCount: !Ref DesiredCount
      HealthCheckGracePeriodSeconds: 120
      DeploymentConfiguration:
        MinimumHealthyPercent: 100
        MaximumPercent: 200
        DeploymentCircuitBreaker: { Enable: true, Rollback: true }
      NetworkConfiguration:
        AwsvpcConfiguration:
          AssignPublicIp: DISABLED
          Subnets: [!Ref PrivateSubnetA, !Ref PrivateSubnetB]
          SecurityGroups: [!Ref ServiceSecurityGroup]
      LoadBalancers:
        - ContainerName: cart
          ContainerPort: 8083
          TargetGroupArn: !Ref CartTargetGroup

Outputs:
  ApiUrl:
    Description: The address of your shop API (HTTP; see "What to add next" for HTTPS)
    Value: !Sub "http://${LoadBalancer.DNSName}"
  DatabaseEndpoint:
    Description: Address of the RDS database (reachable only from inside the VPC)
    Value: !GetAtt Database.Endpoint.Address
  ClusterName:
    Value: !Ref Cluster
```

**How to read it**

| Part of the template | What it creates |
|---|---|
| `Vpc`, `InternetGateway`, `InternetGatewayAttachment` | The network and its door to the internet. |
| `PublicSubnetA/B`, `PrivateSubnetA/B` | The four subnets over two availability zones (`!Select [0, !GetAZs ""]` means "the first zone in this region"). |
| `PublicRouteTable` + route + two associations | Public subnets send internet traffic to the internet gateway. |
| `NatEip`, `NatGateway` | The NAT gateway with a fixed public IP, in a public subnet. |
| `PrivateRouteTable` + route + two associations | Private subnets send internet traffic to the NAT gateway. |
| `LoadBalancerSecurityGroup`, `ServiceSecurityGroup`, `DatabaseSecurityGroup` | Three firewalls chained together: the internet may reach only the load balancer (port 80); only the load balancer may reach the containers (8081 to 8083); only the containers may reach the database (5432). The containers may also reach each other (`ServiceToServiceIngress`), which the cart service needs to call the product service. |
| `JwtSecret`, `DbPassword` | Secrets that **CloudFormation generates**. You never see or type them. |
| `DbSubnetGroup`, `Database` | The RDS PostgreSQL 16 server: 20 GB, encrypted, one zone, no public address. Its password is read from the `DbPassword` secret. |
| `LoadBalancer`, `Listener` | The public entry point on port 80. A request that matches no rule gets `404 {"error":"Not found"}`. |
| `*TargetGroup` | Each service's list of healthy containers. The health check calls `/health` on the container. |
| `AuthRule`, `ProductRule`, `CartRule` | The routing table: `/api/auth/*` to auth, `/api/products*` to product, `/api/cart*` to cart. |
| `PrivateNamespace`, `ProductDiscovery` | The private DNS name `product.amazonmini.local`. |
| `Cluster`, `*LogGroup` | The ECS cluster, and where each service's logs go (CloudWatch, kept 7 days). |
| `ExecutionRole` | The role ECS uses to **start** a container: pull the image, write logs, read the two secrets. The containers themselves have no AWS permissions at all. |
| `*TaskDefinition` | The recipe for one container: image, CPU and memory (0.5 vCPU, 1 GB), port, environment variables (plain) and secrets (read from Secrets Manager at start). |
| `*Service` | Keeps `DesiredCount` copies running in the private subnets and registers them with the load balancer. |

Things worth understanding:

1. **How a request travels.** Browser, then the load balancer (public subnet), then a container in a private subnet, then the database. The containers have no public IP and their firewall only admits the load balancer.
2. **Why the NAT gateway.** Fargate containers in a private subnet must reach ECR to download their image, and Secrets Manager to read secrets. The NAT gateway gives them that outgoing path. (VPC endpoints are a cheaper alternative, see section 13.)
3. **How the database wiring works.** `DB_HOST` is the database's address (`!GetAtt Database.Endpoint.Address`) and is a plain environment variable. `DB_PASSWORD` and `JWT_SECRET` are **secrets**: the task definition only holds their ARNs, and ECS fetches the values when it starts the container. This is exactly what `app.py` reads.
4. **Safe deployments.** A new version starts **before** the old one stops (`MinimumHealthyPercent: 100`, `MaximumPercent: 200`). The **circuit breaker** (`DeploymentCircuitBreaker`) rolls back automatically if the new containers keep failing, instead of leaving CloudFormation waiting for hours.
5. **`DependsOn` on the services.** A service must wait for its load balancer rule (otherwise ECS refuses to create it) and for the NAT route (otherwise the first container cannot pull its image).

> **Simplifications to know about.** (1) **One** NAT gateway, in zone A: if that zone fails the containers lose their outgoing path. (2) `MultiAZ: false`: one database server in one zone. (3) HTTP only; section 13 lists what HTTPS needs. (4) The three services share one database user and one execution role. (5) The database has `DeletionPolicy: Delete`, so deleting the stack deletes the data. That suits a learning project; use `Snapshot` for real data.

---

## 10. Deploy

Save this as **`deploy/deploy.sh`**. It does the three steps in order: create the repositories, build and push the images, create the application stack.

```bash
#!/usr/bin/env bash
# Deploy Amazon Mini in three steps:
#   1. create the image repositories (ECR)
#   2. build the three Docker images and push them
#   3. create or update the application stack (network, database, load balancer, ECS)
#
# Run from the repository root:  bash deploy/deploy.sh
set -euo pipefail

: "${AWS_REGION:?set AWS_REGION, e.g. ap-south-1}"
export AWS_DEFAULT_REGION="$AWS_REGION"

ECR_STACK="${ECR_STACK:-amazon-mini-ecr}"
APP_STACK="${APP_STACK:-amazon-mini}"
TAG="${TAG:-$(date +%Y%m%d-%H%M%S)}"          # every deploy gets its own image tag

echo "==> 1/3 Image repositories (stack ${ECR_STACK})"
aws cloudformation deploy \
  --stack-name "$ECR_STACK" \
  --template-file deploy/ecr.yaml \
  --no-fail-on-empty-changeset

repo_uri() {
  aws cloudformation describe-stacks --stack-name "$ECR_STACK" \
    --query "Stacks[0].Outputs[?OutputKey=='$1'].OutputValue" --output text
}
AUTH_REPO="$(repo_uri AuthRepositoryUri)"
PRODUCT_REPO="$(repo_uri ProductRepositoryUri)"
CART_REPO="$(repo_uri CartRepositoryUri)"
REGISTRY="${AUTH_REPO%%/*}"                    # 123456789012.dkr.ecr.ap-south-1.amazonaws.com

echo "==> 2/3 Build and push the images (tag ${TAG})"
aws ecr get-login-password | docker login --username AWS --password-stdin "$REGISTRY"

build_and_push() {   # build_and_push <folder> <repository address>
  # --platform linux/amd64: the Fargate tasks are x86. Without it, a Mac with an Apple chip builds ARM images.
  docker build --platform linux/amd64 -t "$2:${TAG}" "$1"
  docker push "$2:${TAG}"
}
build_and_push auth-service    "$AUTH_REPO"
build_and_push product-service "$PRODUCT_REPO"
build_and_push cart-service    "$CART_REPO"

echo "==> 3/3 Application stack (stack ${APP_STACK}); the first run takes 15 to 25 minutes"
aws cloudformation deploy \
  --stack-name "$APP_STACK" \
  --template-file deploy/amazon-mini.yaml \
  --capabilities CAPABILITY_IAM \
  --no-fail-on-empty-changeset \
  --parameter-overrides \
    "AuthImage=${AUTH_REPO}:${TAG}" \
    "ProductImage=${PRODUCT_REPO}:${TAG}" \
    "CartImage=${CART_REPO}:${TAG}" \
    "DesiredCount=${DESIRED_COUNT:-1}"

echo "==> Outputs"
aws cloudformation describe-stacks --stack-name "$APP_STACK" \
  --query "Stacks[0].Outputs[].[OutputKey,OutputValue]" --output table
```

Run it from the `amazon-mini` folder, with Docker running:

```bash
export AWS_REGION=ap-south-1
bash deploy/deploy.sh
```

**The first run takes 15 to 25 minutes**, mostly because of the database (5 to 10 minutes) and the first time the services start. You can watch **CloudFormation → Stacks → amazon-mini → Events**.

When it ends, the script prints a table:

| Output | Meaning |
|---|---|
| `ApiUrl` | Your shop's address: `http://amazon-mini-alb-....elb.amazonaws.com` |
| `DatabaseEndpoint` | The RDS address. It only works from **inside** the VPC, so you cannot connect from your laptop. That is the point. |
| `ClusterName` | `amazon-mini`, for the `aws ecs` commands below. |

---

## 11. Test, operate and delete

**Test the live shop** with the same smoke test, giving it the `ApiUrl`:

```bash
API=$(aws cloudformation describe-stacks --stack-name amazon-mini \
  --query "Stacks[0].Outputs[?OutputKey=='ApiUrl'].OutputValue" --output text)

curl $API/api/products
bash scripts/smoke-test.sh $API       # ends with "All checks passed."
```

A successful register, login and cart proves the whole chain: load balancer, three services, the secrets, the database, the private DNS call from cart to product.

**Look at the services**

```bash
aws ecs describe-services --cluster amazon-mini \
  --services amazon-mini-auth amazon-mini-product amazon-mini-cart \
  --query "services[].[serviceName,runningCount,desiredCount,deployments[0].rolloutState]" --output table

aws logs tail /ecs/amazon-mini/cart --follow --since 10m       # also /ecs/amazon-mini/auth and /product
```

**Update the code.** Change the code and run `bash deploy/deploy.sh` again. It builds all three images with a new tag and updates the stack; ECS starts the new containers, waits until they are healthy, then stops the old ones. If the new version cannot start, the circuit breaker rolls back to the old one.

**Run more copies.** `DESIRED_COUNT=2 bash deploy/deploy.sh` runs two copies of each service, spread over both zones.

**Restart a service** without changing anything: `aws ecs update-service --cluster amazon-mini --service amazon-mini-auth --force-new-deployment`.

**Change the JWT secret.** Containers read secrets only when they **start**:

```bash
SECRET=$(aws secretsmanager list-secrets --query "SecretList[?contains(Name,'JwtSecret')].ARN | [0]" --output text)
printf %s "A-NEW-RANDOM-VALUE-AT-LEAST-32-CHARACTERS-LONG" | aws secretsmanager put-secret-value --secret-id "$SECRET" --secret-string file:///dev/stdin
for s in auth cart; do aws ecs update-service --cluster amazon-mini --service amazon-mini-$s --force-new-deployment > /dev/null; done
```

Restart **both** auth and cart (they must always share the same secret), and every user has to log in again. Do **not** change the database password by hand: the database would keep the old one.

**Delete everything** (the application stack first, then the repositories):

```bash
aws cloudformation delete-stack --stack-name amazon-mini
aws cloudformation wait stack-delete-complete --stack-name amazon-mini

aws cloudformation delete-stack --stack-name amazon-mini-ecr
aws cloudformation wait stack-delete-complete --stack-name amazon-mini-ecr
```

This removes the services, the load balancer, the NAT gateway, the database **and its data**, the VPC, the logs and the images. Secrets Manager keeps the two deleted secrets for a recovery period before removing them; that is harmless and free of charge once deleted. If a delete gets stuck, look at **CloudFormation → Events** for the resource: a leftover network interface from the load balancer is the usual cause, and running the delete again after a few minutes normally succeeds.

---

## 12. Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `ModuleNotFoundError: No module named 'flask'` | The virtual environment is not active: `source .venv/bin/activate`. |
| `RuntimeError: Environment variable DB_HOST is required` (or `DB_PASSWORD`, `JWT_SECRET`) | Locally: you forgot `source scripts/local-env.sh` in **this** terminal. On AWS: the variable did not reach the container (see the task definition's `Environment` and `Secrets`). |
| `JWT_SECRET must be at least 32 characters long` | You changed the secret to something short. |
| `OperationalError ... Connection refused` locally | PostgreSQL is not running (`docker ps`). The service retries for about 30 seconds and then stops. |
| `server does not support SSL` | Locally `DB_SSLMODE=disable` must be set (`local-env.sh` does it). On AWS leave it at the default `require`. |
| `Address already in use` / `Port 8081 is in use` | Another copy is still running. Stop it, or find it with `lsof -i :8081`. |
| `exec format error` in the logs on AWS | The image was built for ARM. Use `deploy.sh`, which builds with `--platform linux/amd64`. |
| ECS event: `CannotPullContainerError` | The image address or tag is wrong, or the private subnets have no route to the NAT gateway (check the private route table and that the NAT gateway is **Available**). |
| ECS event: `ResourceInitializationError: unable to pull secrets` | Same causes as above (no path to Secrets Manager), or the `ExecutionRole` cannot read the secrets. |
| Tasks start, then stop after a minute or two | Read the logs (`aws logs tail /ecs/amazon-mini/auth --since 15m`); a Python traceback names the problem. Usual causes: a database connection error (check `DatabaseSecurityGroup` allows port 5432 from `ServiceSecurityGroup`), `password authentication failed` (the secret was changed by hand) or a missing setting. |
| Target group shows `unhealthy` | The container is still starting (the grace period is 2 minutes), or `/health` returns `503` because the database is unreachable. |
| The service never becomes stable and the deployment rolls back | The circuit breaker saw the new tasks fail. Read the service events: `aws ecs describe-services --cluster amazon-mini --services amazon-mini-auth --query "services[0].events[:8]"`, then the logs. |
| `{"error":"Not found"}` from the load balancer | The URL matches no rule. The paths are `/api/auth/...`, `/api/products...` and `/api/cart...` (note `products`, plural). |
| `502`/`503` from the load balancer | No healthy container yet (wait a few minutes after a deploy) or all of them are failing (read the logs). |
| `401` from the cart right after login | The token expired (60 minutes), or auth and cart hold different `JWT_SECRET` values (restart both after changing the secret). |
| `502 {"error":"Product service is not available"}` from the cart | The product service is down, or the cart cannot resolve or reach `product.amazonmini.local:8082`. Check that the product service is running and that `ServiceToServiceIngress` exists. Locally: is the product service running on port 8082? |
| `409 Username already taken` | That username exists. Pick another. |
| `409 Only N in stock` | You asked for more than the product's stock. |
| Stack stuck on `Database` for about 10 minutes | Normal: RDS takes 5 to 10 minutes. |
| Rerunning after a failed **first** create says `ROLLBACK_COMPLETE` | A stack that failed on creation cannot be updated. Delete it (section 11) and run `deploy.sh` again. |
| `docker login` / `docker push` fails | Check Docker is running and `AWS_REGION` is set. The login token lasts 12 hours. |

---

## 13. What to add next

- **The admin page.** The JWT already carries the user's `role` (`USER` today). Add `POST`, `PUT` and `DELETE` endpoints to the product service. Give it the same JWT settings as the cart service (`JWT_SECRET_KEY`, `JWT_DECODE_ISSUER`, the three `@jwt...loader` functions and the `JWT_SECRET` variable in its task definition), protect the routes with `@jwt_required()` and refuse anyone whose `get_jwt()["role"]` is not `ADMIN`. To make an admin, change the role of one row in `auth.users` once (`update auth.users set role = 'ADMIN' where username = '...'`) or give the auth service an admin-only endpoint for it. The admin page itself can be a React app calling the same API.
- **Database migrations.** `create_all()` never changes an existing table. Once the shop holds real data, add **Flask-Migrate** (Alembic) to each service and run the migrations when the service starts or as a one-off ECS task.
- **Checkout and orders.** A fourth service (`order-service`, its own schema) that turns the cart into an order and empties the cart. Reduce stock in the product service when an order is placed.
- **HTTPS.** Request a certificate for your domain in ACM, add a port-443 listener to the load balancer with the same three rules, allow port 443 in `LoadBalancerSecurityGroup`, and point your domain at the load balancer. A browser frontend on an `https://` site needs this.
- **A frontend.** The API is ready for a React app; allow its origin with **Flask-CORS** in the three services (or serve everything from one domain through the load balancer).
- **Private connectivity without a NAT gateway.** VPC endpoints for ECR (`ecr.api`, `ecr.dkr`), S3, CloudWatch Logs and Secrets Manager remove the NAT gateway's hourly cost and keep that traffic inside AWS.
- **One database user per service** (each limited to its own schema), and a **Multi-AZ** database.
- **Autoscaling** the ECS services on CPU (`AWS::ApplicationAutoScaling::ScalableTarget` and a target-tracking policy).
- **Tests.** `pytest` tests for the services, with a real PostgreSQL in Docker (for example with the `testcontainers` package).
- **CI/CD.** A GitHub Actions workflow that builds, pushes and runs `aws cloudformation deploy`, using GitHub's OIDC login to AWS instead of stored keys.