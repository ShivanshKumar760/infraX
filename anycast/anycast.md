# Django DRF Blog API on Fly.io

`@api_view` views, PostgreSQL, JWT auth written with PyJWT, config as code, GitHub Actions and anycast.

**Contents:** [Cost](#1-cost) · [Architecture](#2-architecture) · [Code](#3-code) · [Run locally](#4-run-locally) · [Deploy](#5-deploy) · [CI/CD](#6-github-actions) · [Verify anycast](#7-verify-anycast) · [Teardown](#8-teardown-and-limits) · [AWS](#9-the-same-app-on-aws) · [AWS console](#10-constructing-the-architecture-via-aws-console) · [Cloudflare + Terraform](#11-terraform-with-cloudflare-worker-and-proxy) · [Cloudflare + console](#12-aws-console-with-cloudflare-worker-and-proxy)

## 1. Cost

Prices checked on 24 December 2026. They can change, so confirm at https://fly.io/pricing/.

**It can be free, if the app sleeps when idle.** The Free plan gives $5 of usage a month once a card is added (only $1 without a card), with up to 3 Machines and one $4 Developer Postgres cluster.

| Setup (512MB Machines) | Compute | Database | Total per month | You pay |
|---|---|---|---|---|
| `sin` + `fra`, auto-stop (**this guide**) | usage | $4.00 | under $5 if combined run time stays near 130 hours or less | $0 |
| `sin` only, always on | $4.68 | $4.00 | about $8.68 | about $8.68 |
| `sin` + `fra`, always on | $8.94 | $4.00 | about $12.94 | about $12.94 |

- Compute figures are the $3.69 base price times the regional multiplier (`sin` 1.269, `fra` 1.154).
- Extra: stopped Machines cost $0.15 per GB of root filesystem per month. Outbound data per GB is $0.02 (Europe, North America), $0.04 (Asia Pacific), $0.12 (India, Africa).
- A shared IPv4 and anycast IPv6 are free. A dedicated IPv4 ($2/month) is not needed.
- **Billing:** usage is metered per second and invoiced monthly, per organization.
- **No hard cap:** going past $5 moves you to paid usage automatically and nothing stops. Fly's docs, as reported by a third-party tracker, say the whole month is then billed, not only the excess.

## 2. Architecture

```
            one anycast IP
                  |
     user -> nearest Fly edge
                  |
        +---------+---------+
        |                   |
  Machine (sin)        Machine (fra)
        |                   |
        +---> Postgres (sin) <--- cross-region from fra
```

- **Why not Mumbai?** Managed Postgres is not offered in `bom`. The app sits in `sin`, next to the database. Users in India still enter at a nearby edge.
- **Trade-off:** database requests served by `fra` cross to Singapore for every query, so they are slow. `fra` is here to show anycast. Drop it if you only care about speed for Indian users.

## 3. Code

```
.
├── manage.py  requirements.txt  Dockerfile  .dockerignore
├── docker-compose.yml  fly.toml
├── config/   __init__.py  settings.py  urls.py  wsgi.py
├── blog/     __init__.py  apps.py  models.py  tokens.py  authentication.py
│             throttles.py  serializers.py  views.py  urls.py  tests.py
├── infra/    setup.sh
└── .github/workflows/deploy.yml
```

`config/__init__.py` and `blog/__init__.py` are empty.

| Method | Path | Auth |
|---|---|---|
| GET | `/api/health/` | No |
| POST | `/api/auth/register/`, `login/` | No |
| POST | `/api/auth/refresh/`, `logout/` | Refresh token in body |
| GET | `/api/auth/me/` | Access token |
| GET | `/api/posts/`, `/api/posts/<id>/` | No |
| POST | `/api/posts/` | Access token |
| PUT, PATCH, DELETE | `/api/posts/<id>/` | Author only |

**JWT design:** access tokens last 15 minutes. Refresh tokens last 7 days, are stored by ID, work once, and are revoked on logout. Logout does not cancel an access token that is already issued. Passwords use Django's built-in hashing.

### `requirements.txt`

```text
Django>=5.2,<6.0
djangorestframework>=3.16,<4.0
PyJWT>=2.10,<3.0
psycopg[binary]>=3.2,<4.0
dj-database-url>=2.3
gunicorn>=23.0
```

### `manage.py`

```python
import os
import sys

if __name__ == "__main__":
    os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")
    from django.core.management import execute_from_command_line

    execute_from_command_line(sys.argv)
```

### `config/settings.py`

```python
import os
from datetime import timedelta
from pathlib import Path

import dj_database_url

BASE_DIR = Path(__file__).resolve().parent.parent

DEBUG = os.environ.get("DEBUG") == "1"
SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]
ALLOWED_HOSTS = os.environ.get("ALLOWED_HOSTS", "localhost,127.0.0.1").split(",")

JWT_SECRET = os.environ["JWT_SECRET"]  # separate from SECRET_KEY, 32+ bytes
JWT_ALGORITHM = "HS256"
JWT_ISSUER = "blog-api"
ACCESS_TOKEN_LIFETIME = timedelta(minutes=15)
REFRESH_TOKEN_LIFETIME = timedelta(days=7)

INSTALLED_APPS = [
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "rest_framework",
    "blog",
]
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django.middleware.common.CommonMiddleware",
]
ROOT_URLCONF = "config.urls"
WSGI_APPLICATION = "config.wsgi.application"

DATABASES = {
    "default": dj_database_url.config(
        default="postgres://postgres:postgres@localhost:5432/blog",
        conn_max_age=0,  # no idle connections, so the database can pause
    )
}
DEFAULT_AUTO_FIELD = "django.db.models.BigAutoField"
USE_TZ = True

AUTH_PASSWORD_VALIDATORS = [
    {"NAME": "django.contrib.auth.password_validation.MinimumLengthValidator"},
    {"NAME": "django.contrib.auth.password_validation.CommonPasswordValidator"},
    {"NAME": "django.contrib.auth.password_validation.NumericPasswordValidator"},
]

REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": ["blog.authentication.JWTAuthentication"],
    "DEFAULT_PERMISSION_CLASSES": ["rest_framework.permissions.IsAuthenticated"],
    "DEFAULT_RENDERER_CLASSES": ["rest_framework.renderers.JSONRenderer"],
    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.PageNumberPagination",
    "PAGE_SIZE": 10,
    "DEFAULT_THROTTLE_RATES": {"auth": "10/min"},
}
```

### `config/urls.py`

```python
from django.urls import include, path

urlpatterns = [path("api/", include("blog.urls"))]
```

### `config/wsgi.py`

```python
import os

from django.core.wsgi import get_wsgi_application

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")
application = get_wsgi_application()
```

### `blog/apps.py`

```python
from django.apps import AppConfig


class BlogConfig(AppConfig):
    name = "blog"
```

### `blog/models.py`

```python
from django.conf import settings
from django.db import models


class Post(models.Model):
    author = models.ForeignKey(
        settings.AUTH_USER_MODEL, on_delete=models.CASCADE, related_name="posts"
    )
    title = models.CharField(max_length=200)
    body = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        ordering = ["-created_at", "-id"]


class RefreshToken(models.Model):
    """One row per live refresh token, so it can be rotated and revoked."""

    jti = models.UUIDField(primary_key=True)
    user = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
    expires_at = models.DateTimeField()
```

### `blog/tokens.py`

```python
import uuid
from datetime import datetime, timezone

import jwt
from django.conf import settings

from .models import RefreshToken


def _encode(user_id, token_type, lifetime):
    now = datetime.now(timezone.utc)
    payload = {
        "sub": str(user_id),  # PyJWT requires sub to be a string
        "type": token_type,
        "jti": str(uuid.uuid4()),
        "iss": settings.JWT_ISSUER,
        "iat": now,
        "exp": now + lifetime,
    }
    token = jwt.encode(payload, settings.JWT_SECRET, algorithm=settings.JWT_ALGORITHM)
    return token, payload


def decode_token(token, expected_type):
    payload = jwt.decode(
        token,
        settings.JWT_SECRET,
        algorithms=[settings.JWT_ALGORITHM],  # never trust the header's alg
        issuer=settings.JWT_ISSUER,
        options={"require": ["sub", "type", "jti", "iss", "iat", "exp"]},
    )
    if payload["type"] != expected_type:
        raise jwt.InvalidTokenError("Wrong token type")
    return payload


def issue_pair(user):
    access, _ = _encode(user.pk, "access", settings.ACCESS_TOKEN_LIFETIME)
    refresh, payload = _encode(user.pk, "refresh", settings.REFRESH_TOKEN_LIFETIME)
    RefreshToken.objects.create(
        jti=payload["jti"], user=user, expires_at=payload["exp"]
    )
    return {"access": access, "refresh": refresh}
```

### `blog/authentication.py`

```python
import jwt
from django.contrib.auth.models import User
from rest_framework.authentication import BaseAuthentication, get_authorization_header
from rest_framework.exceptions import AuthenticationFailed

from .tokens import decode_token


class JWTAuthentication(BaseAuthentication):
    def authenticate(self, request):
        parts = get_authorization_header(request).split()
        if not parts or parts[0].lower() != b"bearer":
            return None  # anonymous; permissions decide what happens
        if len(parts) != 2:
            raise AuthenticationFailed("Invalid Authorization header")
        try:
            payload = decode_token(parts[1], "access")
        except jwt.ExpiredSignatureError:
            raise AuthenticationFailed("Token expired")
        except jwt.InvalidTokenError:
            raise AuthenticationFailed("Invalid token")

        user = User.objects.filter(pk=payload["sub"], is_active=True).first()
        if user is None:
            raise AuthenticationFailed("User not found")
        return (user, payload)

    def authenticate_header(self, request):
        return "Bearer"  # makes DRF answer 401 instead of 403
```

### `blog/throttles.py`

```python
import os

from rest_framework.throttling import SimpleRateThrottle


class AuthThrottle(SimpleRateThrottle):
    """Rate limit by real client IP. Counts are per Machine (in memory)."""

    scope = "auth"

    def get_cache_key(self, request, view):
        # Trust this header only on Fly; elsewhere a client could fake it
        ip = os.environ.get("FLY_APP_NAME") and request.headers.get("Fly-Client-IP")
        ip = ip or self.get_ident(request)
        return self.cache_format % {"scope": self.scope, "ident": ip}
```

### `blog/serializers.py`

```python
from django.contrib.auth.models import User
from django.contrib.auth.password_validation import validate_password
from rest_framework import serializers

from .models import Post


class RegisterSerializer(serializers.ModelSerializer):
    password = serializers.CharField(
        write_only=True, max_length=128, validators=[validate_password]
    )

    class Meta:
        model = User
        fields = ["id", "username", "password"]

    def create(self, validated_data):
        return User.objects.create_user(**validated_data)  # hashes the password


class PostSerializer(serializers.ModelSerializer):
    author = serializers.CharField(source="author.username", read_only=True)

    class Meta:
        model = Post
        fields = ["id", "author", "title", "body", "created_at", "updated_at"]
```

### `blog/views.py`

```python
import os

import jwt
from django.contrib.auth import authenticate
from django.contrib.auth.models import User
from django.db import transaction
from django.shortcuts import get_object_or_404
from rest_framework import status
from rest_framework.decorators import (
    api_view,
    authentication_classes,
    permission_classes,
    throttle_classes,
)
from rest_framework.pagination import PageNumberPagination
from rest_framework.permissions import AllowAny, IsAuthenticatedOrReadOnly
from rest_framework.response import Response

from .models import Post, RefreshToken
from .serializers import PostSerializer, RegisterSerializer
from .throttles import AuthThrottle
from .tokens import decode_token, issue_pair


def error(message, code):
    return Response({"detail": message}, status=code)


@api_view(["GET"])
@authentication_classes([])
@permission_classes([AllowAny])
def health(request):
    # No database query, so health checks do not keep Postgres awake
    region = os.environ.get("APP_REGION") or os.environ.get("FLY_REGION", "local")
    return Response({"status": "ok", "region": region})


@api_view(["POST"])
@authentication_classes([])
@permission_classes([AllowAny])
@throttle_classes([AuthThrottle])
def register(request):
    serializer = RegisterSerializer(data=request.data)
    serializer.is_valid(raise_exception=True)
    serializer.save()
    return Response(serializer.data, status=status.HTTP_201_CREATED)


@api_view(["POST"])
@authentication_classes([])
@permission_classes([AllowAny])
@throttle_classes([AuthThrottle])
def login(request):
    user = authenticate(
        username=request.data.get("username"), password=request.data.get("password")
    )
    if user is None:
        return error("Invalid credentials", status.HTTP_401_UNAUTHORIZED)
    return Response(issue_pair(user))


def _consume_refresh(request):
    """Delete the stored token. Returns its payload, or None if not usable."""
    try:
        payload = decode_token(str(request.data.get("refresh", "")), "refresh")
    except jwt.InvalidTokenError:
        return None
    deleted, _ = RefreshToken.objects.filter(jti=payload["jti"]).delete()
    return payload if deleted else None


@api_view(["POST"])
@authentication_classes([])
@permission_classes([AllowAny])
@throttle_classes([AuthThrottle])
def refresh(request):
    with transaction.atomic():
        payload = _consume_refresh(request)
        user = payload and User.objects.filter(pk=payload["sub"], is_active=True).first()
        if not user:
            return error("Invalid refresh token", status.HTTP_401_UNAUTHORIZED)
        return Response(issue_pair(user))


@api_view(["POST"])
@authentication_classes([])
@permission_classes([AllowAny])
def logout(request):
    _consume_refresh(request)
    return Response(status=status.HTTP_204_NO_CONTENT)


@api_view(["GET"])
def me(request):
    return Response({"id": request.user.id, "username": request.user.username})


@api_view(["GET", "POST"])
@permission_classes([IsAuthenticatedOrReadOnly])
def post_list(request):
    if request.method == "POST":
        serializer = PostSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        serializer.save(author=request.user)
        return Response(serializer.data, status=status.HTTP_201_CREATED)

    paginator = PageNumberPagination()
    page = paginator.paginate_queryset(Post.objects.select_related("author"), request)
    return paginator.get_paginated_response(PostSerializer(page, many=True).data)


@api_view(["GET", "PUT", "PATCH", "DELETE"])
@permission_classes([IsAuthenticatedOrReadOnly])
def post_detail(request, pk):
    post = get_object_or_404(Post.objects.select_related("author"), pk=pk)
    if request.method == "GET":
        return Response(PostSerializer(post).data)

    if post.author_id != request.user.id:
        return error("Not your post", status.HTTP_403_FORBIDDEN)

    if request.method == "DELETE":
        post.delete()
        return Response(status=status.HTTP_204_NO_CONTENT)

    serializer = PostSerializer(post, data=request.data, partial=request.method == "PATCH")
    serializer.is_valid(raise_exception=True)
    serializer.save()
    return Response(serializer.data)
```

### `blog/urls.py`

```python
from django.urls import path

from . import views

urlpatterns = [
    path("health/", views.health),
    path("auth/register/", views.register),
    path("auth/login/", views.login),
    path("auth/refresh/", views.refresh),
    path("auth/logout/", views.logout),
    path("auth/me/", views.me),
    path("posts/", views.post_list),
    path("posts/<int:pk>/", views.post_detail),
]
```

### `blog/tests.py`

```python
from django.core.cache import cache
from rest_framework.test import APITestCase


class BlogFlowTests(APITestCase):
    def setUp(self):
        cache.clear()  # reset rate limits between tests

    def signup(self, username):
        creds = {"username": username, "password": "s3cure-Passw0rd!"}
        self.assertEqual(self.client.post("/api/auth/register/", creds).status_code, 201)
        return self.client.post("/api/auth/login/", creds).data

    def bearer(self, token):
        return {"HTTP_AUTHORIZATION": f"Bearer {token}"}

    def test_crud_and_ownership(self):
        alice, bob = self.signup("alice"), self.signup("bob")
        post = {"title": "Hello", "body": "World"}

        self.assertEqual(self.client.post("/api/posts/", post).status_code, 401)
        created = self.client.post("/api/posts/", post, **self.bearer(alice["access"]))
        self.assertEqual(created.status_code, 201)
        url = f"/api/posts/{created.data['id']}/"

        self.assertEqual(self.client.get("/api/posts/").data["count"], 1)
        self.assertEqual(
            self.client.delete(url, **self.bearer(bob["access"])).status_code, 403
        )
        patched = self.client.patch(url, {"title": "Hi"}, **self.bearer(alice["access"]))
        self.assertEqual(patched.data["title"], "Hi")
        self.assertEqual(
            self.client.delete(url, **self.bearer(alice["access"])).status_code, 204
        )

    def test_tokens(self):
        tokens = self.signup("carol")
        me = "/api/auth/me/"
        self.assertEqual(self.client.get(me, **self.bearer(tokens["access"])).status_code, 200)
        # a refresh token must not work as an access token
        self.assertEqual(self.client.get(me, **self.bearer(tokens["refresh"])).status_code, 401)

        body = {"refresh": tokens["refresh"]}
        rotated = self.client.post("/api/auth/refresh/", body)
        self.assertEqual(rotated.status_code, 200)
        self.assertEqual(self.client.post("/api/auth/refresh/", body).status_code, 401)

        body = {"refresh": rotated.data["refresh"]}
        self.assertEqual(self.client.post("/api/auth/logout/", body).status_code, 204)
        self.assertEqual(self.client.post("/api/auth/refresh/", body).status_code, 401)
```

### `Dockerfile`

```dockerfile
FROM python:3.13-slim
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd --no-create-home appuser
USER appuser
EXPOSE 8000
CMD ["gunicorn", "config.wsgi", "--bind", "0.0.0.0:8000", "--workers", "2", "--threads", "4"]
```

### `.dockerignore`

```text
.git
.env
__pycache__
.venv
```

### `docker-compose.yml`

```yaml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: blog
    ports: ["5432:5432"]
```

## 4. Run locally

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
docker compose up -d
export DEBUG=1
export DJANGO_SECRET_KEY=local-dev-secret
export JWT_SECRET=local-dev-jwt-secret-at-least-32-bytes
python manage.py makemigrations blog    # commit the generated files
python manage.py migrate
python manage.py test
python manage.py runserver
```

## 5. Deploy

Fly.io has no official Terraform provider, so the infrastructure lives in two files: `fly.toml` (how the app runs) and `infra/setup.sh` (what gets created). There is no state file or drift detection.

Change the app name `shivansh-blog-api` in `fly.toml` (3 places) and `infra/setup.sh` if it is taken.

### `fly.toml`

```toml
app = "shivansh-blog-api"      # must be globally unique
primary_region = "sin"         # same region as the database

[build]

[deploy]
  release_command = "python manage.py migrate --noinput"

[env]
  ALLOWED_HOSTS = "shivansh-blog-api.fly.dev"

[http_service]
  internal_port = 8000
  force_https = true
  auto_stop_machines = "stop"
  auto_start_machines = true
  min_machines_running = 0

  [[http_service.checks]]
    method = "GET"
    path = "/api/health/"
    interval = "30s"
    timeout = "5s"
    grace_period = "15s"
    [http_service.checks.headers]
      Host = "shivansh-blog-api.fly.dev"

[[vm]]
  size = "shared-cpu-1x"
  memory = "512mb"
```

### `infra/setup.sh`

```bash
#!/usr/bin/env bash
# One-time infrastructure setup. Safe to run again.
set -euo pipefail

APP="shivansh-blog-api"
DB="shivansh-blog-db"
REGION="sin"

# 1. App
fly status -a "$APP" >/dev/null 2>&1 || fly apps create "$APP"

# 2. Database (first run creates it, then you pass its ID)
if [ -z "${CLUSTER_ID:-}" ]; then
  fly mpg list | grep -q "$DB" ||
    fly mpg create --name "$DB" --region "$REGION" --plan developer --volume-size 1
  fly mpg list
  echo "Now run: CLUSTER_ID=<id from the list> ./infra/setup.sh"
  exit 0
fi

# 3. Secrets (set only once, so tokens stay valid across runs)
secrets="$(fly secrets list -a "$APP")"
grep -q DATABASE_URL <<<"$secrets" || fly mpg attach "$CLUSTER_ID" -a "$APP"
grep -q JWT_SECRET <<<"$secrets" || fly secrets set --stage -a "$APP" \
  DJANGO_SECRET_KEY="$(openssl rand -hex 32)" \
  JWT_SECRET="$(openssl rand -hex 32)"

# 4. First deploy, then one Machine in each region
fly deploy -a "$APP" --ha=false --remote-only
fly scale count 1 --region sin -a "$APP" --yes
fly scale count 1 --region fra -a "$APP" --yes
fly ips list -a "$APP"
```

Install `flyctl` (a recent version, for the Developer database plan), add a card to get the $5, then:

```bash
curl -L https://fly.io/install.sh | sh
fly auth signup            # or: fly auth login
chmod +x infra/setup.sh
./infra/setup.sh                        # creates the app and database
CLUSTER_ID=<cluster-id> ./infra/setup.sh   # secrets, deploy, regions
```

## 6. GitHub Actions

Run section 5 once first. Then create a deploy token limited to this app:

```bash
fly tokens create deploy -a shivansh-blog-api -x 8760h
```

Save the whole output (including `FlyV1`) under **Settings → Secrets and variables → Actions** as `FLY_API_TOKEN`. Pull requests run tests; pushes to `main` test and then deploy.

### `.github/workflows/deploy.yml`

```yaml
name: test-and-deploy

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:17
        env:
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: blog
        ports: ["5432:5432"]
        options: >-
          --health-cmd pg_isready --health-interval 5s
          --health-timeout 5s --health-retries 10
    env:
      DJANGO_SECRET_KEY: ci-only-secret
      JWT_SECRET: ci-only-jwt-secret-at-least-32-bytes-long
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.13"
      - run: pip install -r requirements.txt
      - run: python manage.py makemigrations --check --dry-run
      - run: python manage.py test

  deploy:
    needs: test
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    concurrency: fly-deploy
    steps:
      - uses: actions/checkout@v4
      - uses: superfly/flyctl-actions/setup-flyctl@master
      - run: flyctl deploy --remote-only --ha=false
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
```

## 7. Verify anycast

```bash
URL=https://shivansh-blog-api.fly.dev
fly ips list -a shivansh-blog-api
curl -i $URL/api/health/          # body: app region; fly-request-id suffix: usually the edge
curl -H "fly-prefer-region: fra" $URL/api/health/   # ask for a specific region
```

From India you should normally reach `sin`; through a European VPN, `fra`.

Try the API:

```bash
curl -X POST $URL/api/auth/register/ -H "Content-Type: application/json" \
  -d '{"username":"demo","password":"s3cure-Passw0rd!"}'
curl -X POST $URL/api/auth/login/ -H "Content-Type: application/json" \
  -d '{"username":"demo","password":"s3cure-Passw0rd!"}'
ACCESS=<paste access token>
curl -X POST $URL/api/posts/ -H "Authorization: Bearer $ACCESS" \
  -H "Content-Type: application/json" -d '{"title":"Hello","body":"From Fly.io"}'
curl $URL/api/posts/
```

The first request after idle is slower while a Machine and the database wake.

## 8. Teardown and limits

```bash
fly apps destroy shivansh-blog-api
fly mpg list
fly mpg destroy <cluster-id>      # deleting the app does NOT delete the database
```

- **Check your first invoice.** Confirm how the temporary migration Machine, remote image builds and database members are counted against the Free plan.
- **Watch run time.** Bots and uptime monitors wake Machines and use up the free hours.
- **Rate limits** are kept in each Machine's memory and reset when it stops. Use Redis for real limits.
- **Expired refresh tokens** stay in the table. Delete rows with a past `expires_at` from time to time.
- **Developer Postgres** is small: daily backups, no point-in-time restore, no connection pooling.

## 9. The same app on AWS

Two app servers (Mumbai and US) behind **AWS Global Accelerator**, which gives both the same anycast IPs, plus a third US instance used as a SOCKS proxy to act as a US user.

**AWS has no Bangalore region**, so India uses Mumbai (`ap-south-1`).

```
 You in India                    You -> SOCKS -> US tester (us-east-1)
      |                                   |
      v                                   v
  AWS edge (India)                   AWS edge (US)
      \______ same 2 anycast IPs _______/
      |                                   |
      v                                   v
  EC2 ap-south-1  --- if unhealthy --->  EC2 us-east-1
      |                                   |
      +-------> RDS (ap-south-1) <--------+   (over VPC peering)
```

### 9.1 Cost

**This is not free by default.** Destroy it when you finish testing.

| Item | Rough cost |
|---|---|
| Global Accelerator | $0.025/hour (about $18/month) plus a per-GB premium, billed until deleted |
| 3 x `t3.micro` | about $8 each per month |
| `db.t4g.micro` + 20 GB | about $15-20/month |
| 3 public IPv4 addresses | about $11/month |

That is roughly **$70/month, or $2-3 a day**. Only the accelerator price was checked for this guide; the others are estimates, so confirm them in the AWS Pricing Calculator. Account credits may cover it. AWS bills by usage and invoices monthly.

### 9.2 Limits of this setup

- **HTTP only.** Passwords and tokens travel unencrypted, so use throwaway accounts. For real use, add a domain and HTTPS.
- **The database is only in Mumbai.** Stopping the India *instance* is survived. Losing the whole Mumbai *region* is not.
- `ALLOWED_HOSTS=*` and public app ports are demo shortcuts.
- **Terraform state holds the passwords.** Do not commit `terraform.tfstate`.
- The Terraform passes `validate` against the provider schemas, but has **not** been applied to a real account.

### 9.3 Code changes

Two files in section 3 were updated so one codebase runs on both platforms (the 2 tests still pass):

- `blog/views.py`: `/api/health/` reports `APP_REGION`, falling back to `FLY_REGION`.
- `blog/throttles.py`: the `Fly-Client-IP` header is trusted only on Fly, because on AWS a client could fake it.

### 9.4 Infrastructure


### `infra/aws/main.tf`

```hcl
terraform {
  required_providers {
    aws    = { source = "hashicorp/aws", version = "~> 5.90" }
    random = { source = "hashicorp/random", version = "~> 3.6" }
  }
}

provider "aws" {
  alias  = "india"
  region = "ap-south-1"
}

provider "aws" {
  alias  = "us"
  region = "us-east-1"
}

# Global Accelerator's API lives in us-west-2
provider "aws" {
  alias  = "ga"
  region = "us-west-2"
}

variable "repo_url" { type = string }    # public HTTPS clone URL
variable "github_repo" { type = string } # owner/name
variable "my_ip_cidr" { type = string }  # your IP, e.g. 1.2.3.4/32
variable "public_key_path" { default = "~/.ssh/id_ed25519.pub" }

# ---------- Networks and app servers ----------

module "india" {
  source    = "./region"
  providers = { aws = aws.india }
  cidr      = "10.0.0.0/16"
}

module "us" {
  source    = "./region"
  providers = { aws = aws.us }
  cidr      = "10.1.0.0/16"
}

# ---------- Private link between the two VPCs ----------

resource "aws_vpc_peering_connection" "this" {
  provider    = aws.india
  vpc_id      = module.india.vpc_id
  peer_vpc_id = module.us.vpc_id
  peer_region = "us-east-1"
}

resource "aws_vpc_peering_connection_accepter" "this" {
  provider                  = aws.us
  vpc_peering_connection_id = aws_vpc_peering_connection.this.id
  auto_accept               = true
}

# Lets the US server resolve the database name to its private IP
resource "aws_vpc_peering_connection_options" "india" {
  provider                  = aws.india
  vpc_peering_connection_id = aws_vpc_peering_connection_accepter.this.id
  requester {
    allow_remote_vpc_dns_resolution = true
  }
}

resource "aws_vpc_peering_connection_options" "us" {
  provider                  = aws.us
  vpc_peering_connection_id = aws_vpc_peering_connection_accepter.this.id
  accepter {
    allow_remote_vpc_dns_resolution = true
  }
}

resource "aws_route" "india_to_us" {
  provider                  = aws.india
  route_table_id            = module.india.route_table_id
  destination_cidr_block    = "10.1.0.0/16"
  vpc_peering_connection_id = aws_vpc_peering_connection.this.id
}

resource "aws_route" "us_to_india" {
  provider                  = aws.us
  route_table_id            = module.us.route_table_id
  destination_cidr_block    = "10.0.0.0/16"
  vpc_peering_connection_id = aws_vpc_peering_connection.this.id
}

# ---------- Database (India) ----------

resource "random_password" "db" {
  length  = 32
  special = false
}

resource "random_password" "django" { length = 50 }
resource "random_password" "jwt" {
  length  = 64
  special = false
}

resource "aws_db_subnet_group" "this" {
  provider   = aws.india
  name       = "blog"
  subnet_ids = module.india.subnet_ids
}

resource "aws_security_group" "db" {
  provider = aws.india
  name     = "blog-db"
  vpc_id   = module.india.vpc_id

  ingress {
    from_port   = 5432
    to_port     = 5432
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/16", "10.1.0.0/16"]
  }
}

resource "aws_db_instance" "this" {
  provider               = aws.india
  identifier             = "blog-db"
  engine                 = "postgres"
  engine_version         = "17"
  instance_class         = "db.t4g.micro"
  allocated_storage      = 20
  db_name                = "blog"
  username               = "blog"
  password               = random_password.db.result
  db_subnet_group_name   = aws_db_subnet_group.this.name
  vpc_security_group_ids = [aws_security_group.db.id]
  publicly_accessible    = false
  skip_final_snapshot    = true # demo only
}

# ---------- App settings, stored in each region ----------

locals {
  env = {
    for name, region in { india = "ap-south-1", us = "us-east-1" } : name => join("\n", [
      "DATABASE_URL=postgres://blog:${random_password.db.result}@${aws_db_instance.this.address}:5432/blog?sslmode=require",
      "DJANGO_SECRET_KEY=${random_password.django.result}",
      "JWT_SECRET=${random_password.jwt.result}", # same in both, so tokens work in both
      "ALLOWED_HOSTS=*",                          # demo only
      "APP_REGION=${region}",
    ])
  }
}

resource "aws_ssm_parameter" "india" {
  provider = aws.india
  name     = "/blog/env"
  type     = "SecureString"
  value    = local.env.india
}

resource "aws_ssm_parameter" "us" {
  provider = aws.us
  name     = "/blog/env"
  type     = "SecureString"
  value    = local.env.us
}

# ---------- IAM for the app servers ----------

resource "aws_iam_role" "app" {
  provider = aws.india
  name     = "blog-app"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "ssm" {
  provider   = aws.india
  role       = aws_iam_role.app.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_role_policy" "env" {
  provider = aws.india
  role     = aws_iam_role.app.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = "ssm:GetParameter"
      Resource = "arn:aws:ssm:*:*:parameter/blog/*"
    }]
  })
}

resource "aws_iam_instance_profile" "app" {
  provider = aws.india
  name     = "blog-app"
  role     = aws_iam_role.app.name
}

# ---------- The two app servers ----------

data "aws_ssm_parameter" "ami_india" {
  provider = aws.india
  name     = "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64"
}

data "aws_ssm_parameter" "ami_us" {
  provider = aws.us
  name     = "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64"
}

resource "aws_instance" "india" {
  provider               = aws.india
  ami                    = nonsensitive(data.aws_ssm_parameter.ami_india.value)
  instance_type          = "t3.micro"
  subnet_id              = module.india.subnet_ids[0]
  vpc_security_group_ids = [module.india.app_sg_id]
  iam_instance_profile   = aws_iam_instance_profile.app.name
  user_data = templatefile("${path.module}/user_data.sh.tftpl", {
    region = "ap-south-1", repo_url = var.repo_url, migrate = true
  })
  tags       = { Name = "blog-india" }
  depends_on = [aws_ssm_parameter.india, module.india]
}

resource "aws_instance" "us" {
  provider               = aws.us
  ami                    = nonsensitive(data.aws_ssm_parameter.ami_us.value)
  instance_type          = "t3.micro"
  subnet_id              = module.us.subnet_ids[0]
  vpc_security_group_ids = [module.us.app_sg_id]
  iam_instance_profile   = aws_iam_instance_profile.app.name
  user_data = templatefile("${path.module}/user_data.sh.tftpl", {
    region = "us-east-1", repo_url = var.repo_url, migrate = false
  })
  tags       = { Name = "blog-us" }
  depends_on = [aws_ssm_parameter.us, module.us, aws_route.us_to_india]
}

# ---------- Third instance: the US "user" (SOCKS proxy) ----------

resource "aws_key_pair" "tester" {
  provider   = aws.us
  key_name   = "blog-tester"
  public_key = file(pathexpand(var.public_key_path))
}

resource "aws_security_group" "tester" {
  provider = aws.us
  name     = "blog-tester"
  vpc_id   = module.us.vpc_id

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [var.my_ip_cidr]
  }
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "tester" {
  provider               = aws.us
  ami                    = nonsensitive(data.aws_ssm_parameter.ami_us.value)
  instance_type          = "t3.micro"
  subnet_id              = module.us.subnet_ids[0]
  vpc_security_group_ids = [aws_security_group.tester.id]
  key_name               = aws_key_pair.tester.key_name
  tags                   = { Name = "blog-us-tester" }
}

# ---------- Anycast ----------

resource "aws_globalaccelerator_accelerator" "this" {
  provider        = aws.ga
  name            = "blog"
  ip_address_type = "IPV4"
}

resource "aws_globalaccelerator_listener" "http" {
  provider        = aws.ga
  accelerator_arn = aws_globalaccelerator_accelerator.this.id
  protocol        = "TCP"
  port_range {
    from_port = 80
    to_port   = 80
  }
}

resource "aws_globalaccelerator_endpoint_group" "this" {
  provider = aws.ga
  for_each = {
    "ap-south-1" = aws_instance.india.id
    "us-east-1"  = aws_instance.us.id
  }

  listener_arn                  = aws_globalaccelerator_listener.http.id
  endpoint_group_region         = each.key
  health_check_protocol         = "HTTP"
  health_check_port             = 80
  health_check_path             = "/api/health/"
  health_check_interval_seconds = 10
  threshold_count               = 3

  endpoint_configuration {
    endpoint_id                    = each.value
    weight                         = 128
    client_ip_preservation_enabled = true
  }
}

# ---------- GitHub Actions login without stored keys ----------

resource "aws_iam_openid_connect_provider" "github" {
  provider        = aws.india
  url             = "https://token.actions.githubusercontent.com"
  client_id_list  = ["sts.amazonaws.com"]
  thumbprint_list = ["6938fd4d98bab03faadb97b34396831e3780aea1"]
}

resource "aws_iam_role" "deploy" {
  provider = aws.india
  name     = "blog-github-deploy"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Federated = aws_iam_openid_connect_provider.github.arn }
      Action    = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = {
          "token.actions.githubusercontent.com:aud" = "sts.amazonaws.com"
          "token.actions.githubusercontent.com:sub" = "repo:${var.github_repo}:ref:refs/heads/main"
        }
      }
    }]
  })
}

resource "aws_iam_role_policy" "deploy" {
  provider = aws.india
  role     = aws_iam_role.deploy.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = "ssm:SendCommand"
        Resource = [
          "arn:aws:ssm:*::document/AWS-RunShellScript",
          aws_instance.india.arn,
          aws_instance.us.arn,
        ]
      },
      { Effect = "Allow", Action = "ssm:GetCommandInvocation", Resource = "*" },
    ]
  })
}

# ---------- Outputs ----------

output "anycast_ips" {
  value = aws_globalaccelerator_accelerator.this.ip_sets[0].ip_addresses
}
output "india_instance_id" { value = aws_instance.india.id }
output "us_instance_id" { value = aws_instance.us.id }
output "tester_ip" { value = aws_instance.tester.public_ip }
output "deploy_role_arn" { value = aws_iam_role.deploy.arn }
```

### `infra/aws/region/main.tf`

```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws" }
  }
}

variable "cidr" { type = string }

data "aws_availability_zones" "this" {
  state = "available"
}

resource "aws_vpc" "this" {
  cidr_block           = var.cidr
  enable_dns_support   = true
  enable_dns_hostnames = true
  tags                 = { Name = "blog" }
}

resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.this.id
}

resource "aws_subnet" "this" {
  count                   = 2 # RDS needs two availability zones
  vpc_id                  = aws_vpc.this.id
  cidr_block              = cidrsubnet(var.cidr, 8, count.index)
  availability_zone       = data.aws_availability_zones.this.names[count.index]
  map_public_ip_on_launch = true
}

resource "aws_route_table" "this" {
  vpc_id = aws_vpc.this.id
}

resource "aws_route" "internet" {
  route_table_id         = aws_route_table.this.id
  destination_cidr_block = "0.0.0.0/0"
  gateway_id             = aws_internet_gateway.this.id
}

resource "aws_route_table_association" "this" {
  count          = 2
  subnet_id      = aws_subnet.this[count.index].id
  route_table_id = aws_route_table.this.id
}

resource "aws_security_group" "app" {
  name   = "blog-app"
  vpc_id = aws_vpc.this.id

  # Real client IPs and health checkers both arrive on port 80
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

output "vpc_id" { value = aws_vpc.this.id }
output "subnet_ids" {
  value      = aws_subnet.this[*].id
  depends_on = [aws_route.internet, aws_route_table_association.this]
}
output "route_table_id" { value = aws_route_table.this.id }
output "app_sg_id" { value = aws_security_group.app.id }
```

### `infra/aws/user_data.sh.tftpl`

```bash
#!/bin/bash
set -euxo pipefail
dnf install -y docker git
systemctl enable --now docker
git clone ${repo_url} /opt/app

cat > /opt/deploy.sh <<'SCRIPT'
#!/bin/bash
set -euo pipefail
cd /opt/app
git pull --ff-only
umask 077
aws ssm get-parameter --region ${region} --name /blog/env \
  --with-decryption --query Parameter.Value --output text > /opt/app.env
docker build -t blog .
%{ if migrate ~}
docker run --rm --env-file /opt/app.env blog python manage.py migrate --noinput
%{ endif ~}
docker rm -f blog 2>/dev/null || true
docker run -d --name blog --restart always -p 80:8000 --env-file /opt/app.env blog
SCRIPT

chmod 700 /opt/deploy.sh
/opt/deploy.sh
```

### 9.5 Deploy

You need Terraform, the AWS CLI with admin credentials, an SSH key, and this project (with `blog/migrations/`) pushed to a **public** GitHub repo.

```bash
cd infra/aws
terraform init
terraform apply \
  -var repo_url=https://github.com/ShivanshKumar760/<repo>.git \
  -var github_repo=ShivanshKumar760/<repo> \
  -var my_ip_cidr=$(curl -s https://checkip.amazonaws.com)/32
echo 'terraform.tfstate*' >> ../../.gitignore
echo '.terraform/' >> ../../.gitignore
```

Wait about 10 minutes for the database, servers and accelerator. If your AWS account already has the GitHub OIDC provider, import it or replace that resource with a `data` block.

### 9.6 GitHub Actions for AWS

Under **Settings → Secrets and variables → Actions → Variables**, add:

| Variable | Terraform output |
|---|---|
| `AWS_DEPLOY_ROLE_ARN` | `deploy_role_arn` |
| `INDIA_INSTANCE_ID` | `india_instance_id` |
| `US_INSTANCE_ID` | `us_instance_id` |


### `.github/workflows/deploy-aws.yml`

```yaml
name: deploy-aws

on: workflow_dispatch # run by hand, after tests pass on main

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    strategy:
      max-parallel: 1 # India first (it runs migrations), then US
      matrix:
        include:
          - region: ap-south-1
            instance_var: INDIA_INSTANCE_ID
          - region: us-east-1
            instance_var: US_INSTANCE_ID
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_DEPLOY_ROLE_ARN }}
          aws-region: ${{ matrix.region }}
      - name: Run deploy script on the instance
        env:
          ID: ${{ vars[matrix.instance_var] }}
        run: |
          cmd=$(aws ssm send-command --instance-ids "$ID" \
            --document-name AWS-RunShellScript \
            --parameters 'commands=["/opt/deploy.sh"]' \
            --query Command.CommandId --output text)
          aws ssm wait command-executed --command-id "$cmd" --instance-id "$ID"
```

### 9.7 Test: same IP, different server

```bash
terraform output anycast_ips
IP=<one of the two IPs>
```

**From India (your laptop):**
```bash
curl http://$IP/api/health/        # expect "ap-south-1"
```

**As a US user.** In a second terminal, open the SOCKS tunnel and leave it running:
```bash
ssh -i ~/.ssh/id_ed25519 -N -D 1080 ec2-user@$(terraform output -raw tester_ip)
```

Then, in the first terminal:
```bash
curl --socks5-hostname localhost:1080 https://checkip.amazonaws.com   # tester's US IP
curl --socks5-hostname localhost:1080 http://$IP/api/health/          # expect "us-east-1"
```

Same IP, different region. You can also point Firefox at SOCKS5 `localhost:1080`. If your laptop shows `us-east-1` without the proxy, check for a VPN or unusual ISP routing.

### 9.8 Test: fail India over to the US

**Terminal A**, watch continuously from India:
```bash
while true; do
  echo "$(date +%T) $(curl -s -m 3 http://$IP/api/health/ || echo FAILED)"
  sleep 2
done
```

**Terminal B**, create a user and a post first (the same requests as section 7, with `URL=http://$IP`), then stop the India server:
```bash
aws ec2 stop-instances --region ap-south-1 \
  --instance-ids $(terraform output -raw india_instance_id)
```

Expected in terminal A: `ap-south-1`, then some failures, then `us-east-1`. With a 10 second interval and a threshold of 3, detection takes roughly 30 seconds.

**Check that the data survived:**
```bash
curl http://$IP/api/posts/         # your post, now served by the US instance
```

The same access token keeps working because both servers share `JWT_SECRET`. These requests are slower, since the US server queries the database in Mumbai.

**See health from AWS's side:**
```bash
LB=$(aws globalaccelerator list-accelerators --region us-west-2 \
  --query "Accelerators[?Name=='blog'].AcceleratorArn" --output text)
L=$(aws globalaccelerator list-listeners --region us-west-2 \
  --accelerator-arn $LB --query "Listeners[0].ListenerArn" --output text)
aws globalaccelerator list-endpoint-groups --region us-west-2 --listener-arn $L \
  --query "EndpointGroups[].[EndpointGroupRegion,EndpointDescriptions[0].HealthState]"
```

**Fail back:**
```bash
aws ec2 start-instances --region ap-south-1 \
  --instance-ids $(terraform output -raw india_instance_id)
```

The container restarts on boot, and India traffic returns once health checks pass. If **both** servers are unhealthy, Global Accelerator still sends requests to them, so you will see errors rather than a clean refusal.

### 9.9 Destroy

```bash
terraform destroy -var repo_url=x -var github_repo=x/y -var my_ip_cidr=127.0.0.1/32
```

Check the console afterwards in both regions, and confirm the accelerator is gone.

## 10. Constructing the architecture via AWS console

This builds the same setup as section 9 by clicking. **Use either Terraform or the console, not both**, or you will get duplicate names and double the bill. Costs and limits are the same as 9.1 and 9.2. Console labels change from time to time, so a button may be worded slightly differently.

```mermaid
flowchart LR
    A[1 VPCs] --> B[2 Peering and routes] --> C[3 Security groups] --> D[4 RDS]
    D --> E[5 Settings] --> F[6 IAM role] --> G[7 App servers]
    G --> H[8 Tester] --> I[9 Global Accelerator] --> J[10 GitHub deploy]
```

**Watch the region selector** (top right) at every step. Mumbai is `ap-south-1`, US is N. Virginia `us-east-1`.

### 10.1 VPCs (do this in both regions)

**VPC → Create VPC → VPC and more**

| Field | Mumbai | US |
|---|---|---|
| Name tag | `blog-india` | `blog-us` |
| IPv4 CIDR | `10.0.0.0/16` | `10.1.0.0/16` |
| Availability Zones | 2 | 2 |
| Public subnets | 2 | 2 |
| Private subnets | 0 | 0 |
| NAT gateways | None | None |
| VPC endpoints | None | None |
| DNS hostnames and DNS resolution | Both enabled | Both enabled |

The wizard also creates the internet gateway, the route table and its internet route.

### 10.2 VPC peering and routes

1. **Mumbai:** VPC → Peering connections → Create. Name `blog-peering`, requester `blog-india-vpc`, **Another Region** → `us-east-1`, and paste the US VPC ID.
2. **US:** Peering connections → select the pending request → **Actions → Accept request**.
3. **Both regions:** select the connection → **Actions → Edit DNS settings** → allow the other VPC to resolve to private IPs.
4. **Add the routes:** VPC → Route tables → the public route table → **Routes → Edit routes → Add route**.

| Region | Destination | Target |
|---|---|---|
| Mumbai | `10.1.0.0/16` | Peering connection |
| US | `10.0.0.0/16` | Peering connection |

### 10.3 Security groups

**EC2 → Security Groups → Create**. Pick the `blog` VPC of that region and keep the default outbound rule.

| Name | Region | Inbound rule |
|---|---|---|
| `blog-app` | Mumbai and US | HTTP 80 from `0.0.0.0/0` |
| `blog-db` | Mumbai | PostgreSQL 5432 from `10.0.0.0/16` and `10.1.0.0/16` |
| `blog-tester` | US | SSH 22 from **My IP** |

### 10.4 Database (Mumbai)

1. **RDS → Subnet groups → Create:** name `blog`, VPC `blog-india-vpc`, both zones and both subnets.
2. **RDS → Create database → Standard (full) create:**

| Field | Value |
|---|---|
| Engine | PostgreSQL 17 |
| Template | Dev/Test or Free tier, single instance |
| DB identifier | `blog-db` |
| Master username | `blog` |
| Credentials | Self managed. Use a long password of **letters and digits only** |
| Instance class | `db.t4g.micro` |
| Storage | 20 GB |
| VPC / subnet group | `blog-india-vpc` / `blog` |
| Public access | **No** |
| Security group | `blog-db` only |
| Additional configuration → Initial database name | `blog` (**easy to miss**) |

When it is **Available**, copy the **endpoint** hostname.

### 10.5 App settings in Parameter Store (both regions)

Generate two secrets on your laptop:

```bash
openssl rand -hex 32   # DJANGO_SECRET_KEY
openssl rand -hex 32   # JWT_SECRET
```

**Systems Manager → Parameter Store → Create parameter:** name `/blog/env`, type **SecureString**, default key, value:

```text
DATABASE_URL=postgres://blog:DB_PASSWORD@RDS_ENDPOINT:5432/blog?sslmode=require
DJANGO_SECRET_KEY=FIRST_SECRET
JWT_SECRET=SECOND_SECRET
ALLOWED_HOSTS=*
APP_REGION=ap-south-1
```

Create it again in `us-east-1` with the **same values**, changing only `APP_REGION=us-east-1`. No quotes around values.

### 10.6 IAM role for the app servers

**IAM → Roles → Create role → AWS service → EC2.** Attach `AmazonSSMManagedInstanceCore` and name it `blog-app`. Then **Add permissions → Create inline policy → JSON**:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "ssm:GetParameter",
    "Resource": "arn:aws:ssm:*:*:parameter/blog/*"
  }]
}
```

### 10.7 The two app servers

**EC2 → Launch instance** in each region:

| Field | Value |
|---|---|
| Name | `blog-india` / `blog-us` |
| AMI | Amazon Linux 2023 |
| Type | `t3.micro` |
| Key pair | Proceed without one (use Session Manager) |
| VPC / subnet | That region's `blog` VPC, first public subnet |
| Auto-assign public IP | **Enable** |
| Security group | `blog-app` |
| Advanced → IAM instance profile | `blog-app` |
| Advanced → User data | The script below |

Launch India first. Set the three lines at the top for each server:

```bash
#!/bin/bash
set -euxo pipefail
REPO_URL="https://github.com/ShivanshKumar760/YOUR_REPO.git"
REGION="ap-south-1"   # US server: us-east-1
MIGRATE="yes"         # US server: no

dnf install -y docker git
systemctl enable --now docker
git clone "$REPO_URL" /opt/app
printf 'REGION=%s\nMIGRATE=%s\n' "$REGION" "$MIGRATE" > /opt/blog.conf

cat > /opt/deploy.sh <<'SCRIPT'
#!/bin/bash
set -euo pipefail
source /opt/blog.conf
cd /opt/app
git pull --ff-only
umask 077
aws ssm get-parameter --region "$REGION" --name /blog/env \
  --with-decryption --query Parameter.Value --output text > /opt/app.env
docker build -t blog .
if [ "$MIGRATE" = "yes" ]; then
  docker run --rm --env-file /opt/app.env blog python manage.py migrate --noinput
fi
docker rm -f blog 2>/dev/null || true
docker run -d --name blog --restart always -p 80:8000 --env-file /opt/app.env blog
SCRIPT

chmod 700 /opt/deploy.sh
/opt/deploy.sh
```

After about 5 minutes, check each server at `http://SERVER_PUBLIC_IP/api/health/`. If it does not answer, choose **Connect → Session Manager** and run:

```bash
sudo tail -50 /var/log/cloud-init-output.log
```

After fixing the cause, run `sudo /opt/deploy.sh`. If the clone itself failed, terminate the instance and launch it again.

### 10.8 US tester instance

In `us-east-1`, launch `blog-us-tester`: Amazon Linux 2023, `t3.micro`, the US VPC's public subnet, public IP enabled, security group `blog-tester`. Create a key pair named `blog-tester` and download the `.pem` file.

```bash
chmod 400 blog-tester.pem
ssh -i blog-tester.pem -N -D 1080 ec2-user@TESTER_PUBLIC_IP
```

### 10.9 Global Accelerator

**Global Accelerator → Create accelerator → Standard.**

1. **Name:** `blog`, IPv4.
2. **Listener:** port 80, protocol TCP, client affinity none.
3. **Endpoint groups:** add `ap-south-1` and `us-east-1`, traffic dial 100. For each, set the health check to **HTTP**, port `80`, path `/api/health/`, interval `10`, threshold `3`.
4. **Endpoints:** in each group add an **EC2 instance** (`blog-india` or `blog-us`), weight 128, **preserve client IP address** on.
5. Create, wait for **Deployed** and both endpoints **Healthy**, then copy the **two static IPs**.

### 10.10 GitHub deploy access (optional)

1. **IAM → Identity providers → Add provider → OpenID Connect.** URL `https://token.actions.githubusercontent.com`, audience `sts.amazonaws.com`.
2. **IAM → Roles → Create role → Web identity:** choose that provider, your GitHub owner, repository and branch `main`. Name it `blog-github-deploy`.
3. Add this inline policy, replacing `ACCOUNT_ID` and the instance IDs:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ssm:SendCommand",
      "Resource": [
        "arn:aws:ssm:*::document/AWS-RunShellScript",
        "arn:aws:ec2:ap-south-1:ACCOUNT_ID:instance/INDIA_INSTANCE_ID",
        "arn:aws:ec2:us-east-1:ACCOUNT_ID:instance/US_INSTANCE_ID"
      ]
    },
    { "Effect": "Allow", "Action": "ssm:GetCommandInvocation", "Resource": "*" }
  ]
}
```

4. Add the three repository variables from 9.6 (role ARN and both instance IDs) and use the same `deploy-aws.yml` workflow.

### 10.11 Test

Follow 9.7 and 9.8 with these replacements:

| Terraform command | Console equivalent |
|---|---|
| `terraform output anycast_ips` | Global Accelerator → `blog` → static IPs |
| `terraform output -raw tester_ip` | EC2 (US) → `blog-us-tester` → public IPv4 |
| `aws ec2 stop-instances ...` | EC2 (Mumbai) → `blog-india` → Instance state → **Stop** |
| `aws ec2 start-instances ...` | Same menu → **Start** |
| Endpoint health commands | Global Accelerator → listener → endpoint groups |

### 10.12 Delete everything, in this order

1. **Global Accelerator:** disable it, then delete it.
2. **EC2:** terminate all three instances.
3. **RDS:** delete `blog-db` (skip the final snapshot for a demo), then the subnet group.
4. **Parameter Store:** delete `/blog/env` in both regions.
5. **VPC:** delete the peering connection.
6. **VPC:** delete both VPCs. If a security group blocks this, delete it first.
7. **IAM:** delete both roles and the identity provider, if nothing else uses it.
8. **EC2 → Key pairs:** delete `blog-tester`.

## 11. Terraform with Cloudflare Worker and proxy

The alternative to AWS Global Accelerator. The EC2 servers, database and VPCs from section 9 stay. Cloudflare supplies the anycast entrance, and a Worker picks the server.

```mermaid
flowchart LR
    I([User in India]) --> E[blog.multicluster.uk<br/>Cloudflare anycast + Worker]
    U([User in US]) --> E
    E -->|India first| IN[EC2 Mumbai]
    E -->|others: US first| US[EC2 US]
    IN --> DB[(RDS Mumbai)]
    US --> DB
```

The diagram shows one box for the edge, but each user runs the Worker at a location near them.

| | Global Accelerator (section 9) | Cloudflare Worker |
|---|---|---|
| Fixed fee | about $18/month | $0 on the free plan, 100,000 requests a day |
| Routing | AWS network and health checks | Your code, health check on each request |
| Edge to server | AWS private network, TCP | Public internet, plain HTTP |
| User to edge | HTTP in this guide | HTTPS |

**AWS still costs money:** EC2, RDS and public IPv4 come to roughly $50 a month if left running (an estimate). Credits can cover it.

### 11.1 What you need

- `multicluster.uk` active on Cloudflare.
- **No existing** `blog`, `origin-in` or `origin-us` DNS records.
- Your **Account ID** and **Zone ID** (domain overview page in the dashboard).
- An API token (**My Profile → API Tokens → Create**) with: Account → Workers Scripts → Edit; Zone → DNS → Edit; Zone → Workers Routes → Edit. Limit it to this account and zone.

### 11.2 Changes to `infra/aws/main.tf`

These switch Global Accelerator off by default.

**a. Add the provider** inside `required_providers`:
```hcl
cloudflare = { source = "cloudflare/cloudflare", version = "~> 5.11" }
```

**b. Accelerator and listener:** add `count`, and use `[0]` in references.
```hcl
resource "aws_globalaccelerator_accelerator" "this" {
  count = var.enable_global_accelerator ? 1 : 0
  # ...rest unchanged
}

resource "aws_globalaccelerator_listener" "http" {
  count           = var.enable_global_accelerator ? 1 : 0
  accelerator_arn = aws_globalaccelerator_accelerator.this[0].id
  # ...rest unchanged
}
```

**c. Endpoint groups:**
```hcl
  for_each = {
    for region, id in {
      "ap-south-1" = aws_instance.india.id
      "us-east-1"  = aws_instance.us.id
    } : region => id if var.enable_global_accelerator
  }
  listener_arn = aws_globalaccelerator_listener.http[0].id
```

**d. Output:**
```hcl
output "anycast_ips" {
  value = try(aws_globalaccelerator_accelerator.this[0].ip_sets[0].ip_addresses, [])
}
```

### 11.3 New files


### `infra/aws/cloudflare.tf`

```hcl
provider "cloudflare" {} # reads CLOUDFLARE_API_TOKEN

variable "enable_global_accelerator" { default = false }
variable "cloudflare_account_id" { type = string }
variable "cloudflare_zone_id" { type = string }
variable "domain" { default = "multicluster.uk" }

# ---------- Fixed public IPs, so DNS stays correct after stop/start ----------

resource "aws_eip" "india" {
  provider = aws.india
  domain   = "vpc"
  instance = aws_instance.india.id
}

resource "aws_eip" "us" {
  provider = aws.us
  domain   = "vpc"
  instance = aws_instance.us.id
}

# ---------- Grey cloud records, used only by the Worker ----------

resource "cloudflare_dns_record" "origin" {
  for_each = {
    "origin-in" = aws_eip.india.public_ip
    "origin-us" = aws_eip.us.public_ip
  }
  zone_id = var.cloudflare_zone_id
  name    = "${each.key}.${var.domain}"
  type    = "A"
  content = each.value
  ttl     = 60
  proxied = false
}

# ---------- The Worker ----------

resource "cloudflare_workers_script" "router" {
  account_id         = var.cloudflare_account_id
  script_name        = "blog-router"
  content_file       = "${path.module}/worker/worker.js"
  content_sha256     = filesha256("${path.module}/worker/worker.js")
  main_module        = "worker.js"
  compatibility_date = "2026-12-01"

  bindings = [
    { type = "plain_text", name = "INDIA", text = "http://origin-in.${var.domain}" },
    { type = "plain_text", name = "US", text = "http://origin-us.${var.domain}" },
  ]
}

# Binds the hostname to the Worker; creates the proxied record and certificate
resource "cloudflare_workers_custom_domain" "blog" {
  account_id  = var.cloudflare_account_id
  zone_id     = var.cloudflare_zone_id
  hostname    = "blog.${var.domain}"
  service     = cloudflare_workers_script.router.script_name
  environment = "production"
  depends_on  = [cloudflare_dns_record.origin]
}

output "app_url" { value = "https://blog.${var.domain}" }
output "origin_ips" { value = [aws_eip.india.public_ip, aws_eip.us.public_ip] }
```

### `infra/aws/worker/worker.js`

```js
export default {
  async fetch(request, env) {
    const inIndia = request.cf?.country === "IN";
    const order = inIndia ? [env.INDIA, env.US] : [env.US, env.INDIA];
    const url = new URL(request.url);

    for (const origin of order) {
      try {
        const health = await fetch(origin + "/api/health/", {
          signal: AbortSignal.timeout(2000),
        });
        if (!health.ok) continue;
      } catch {
        continue; // server down, try the other one
      }
      return fetch(new Request(origin + url.pathname + url.search, request));
    }
    return new Response("Both servers are down", { status: 503 });
  },
};
```

### 11.4 Deploy

```bash
cd infra/aws
export CLOUDFLARE_API_TOKEN=<token>
export TF_VAR_cloudflare_account_id=<account-id>
export TF_VAR_cloudflare_zone_id=<zone-id>
export TF_VAR_repo_url=https://github.com/ShivanshKumar760/<repo>.git
export TF_VAR_github_repo=ShivanshKumar760/<repo>
export TF_VAR_my_ip_cidr=$(curl -s https://checkip.amazonaws.com)/32

terraform init
terraform validate
terraform plan      # no aws_globalaccelerator_* resources should appear
terraform apply
```

The Elastic IPs attach while the servers are still booting. If a server does not answer after 10 minutes, open Session Manager, read `/var/log/cloud-init-output.log`, then run `sudo /opt/deploy.sh`.

The GitHub deploy workflow from 9.6 works unchanged.

### 11.5 Test

```bash
URL=https://blog.multicluster.uk
dig +short blog.multicluster.uk          # Cloudflare IPs, not your EC2 IPs
curl $URL/cdn-cgi/trace                  # colo= shows which edge served you
curl $URL/api/health/                    # from India: ap-south-1
```

**As a US user**, open the SOCKS tunnel from 9.7, then:
```bash
curl --socks5-hostname localhost:1080 $URL/cdn-cgi/trace     # a US edge
curl --socks5-hostname localhost:1080 $URL/api/health/       # us-east-1
```

**Failover:** run the watch loop from 9.8 against `$URL`, then stop the India instance:
```bash
aws ec2 stop-instances --region ap-south-1 \
  --instance-ids $(terraform output -raw india_instance_id)
```

Responses switch to `us-east-1`. While India is down, each request from India is about 2 seconds slower, because the Worker waits for the health check to time out. Start the instance again to fail back; the Elastic IP keeps DNS correct.

The Worker's routing and failover logic was tested with simulated servers, not on Cloudflare itself.

### 11.6 Destroy

```bash
terraform destroy
```
Keep the same variables exported. This removes the Worker, DNS records and AWS resources.

## 12. AWS console with Cloudflare Worker and proxy

The same design as section 11, built by clicking. **Use either section 11 or this one.**

### 12.1 AWS side

1. Follow **10.1 to 10.8** (VPCs, peering, security groups, RDS, settings, IAM role, app servers, tester).
2. **Skip 10.9** (Global Accelerator).
3. **In each region:** EC2 → **Elastic IPs → Allocate**, then **Actions → Associate** with that region's app server.
4. Check both: `http://ELASTIC_IP/api/health/` should report the right region.

### 12.2 DNS records (grey cloud)

**Cloudflare dashboard → `multicluster.uk` → DNS → Records → Add record**

| Type | Name | IPv4 address | Proxy status |
|---|---|---|---|
| A | `origin-in` | Mumbai Elastic IP | **DNS only** |
| A | `origin-us` | US Elastic IP | **DNS only** |

Do not create a `blog` record.

### 12.3 Create the Worker

1. **Workers & Pages → Create → Worker**, starting from the Hello World template.
2. Name it `blog-router` and **Deploy**.
3. **Edit code**, replace everything with `worker.js` from 11.3, and **Deploy**.

### 12.4 Add the two variables

**blog-router → Settings → Variables and Secrets → Add** (type: Text), then deploy:

| Name | Value |
|---|---|
| `INDIA` | `http://origin-in.multicluster.uk` |
| `US` | `http://origin-us.multicluster.uk` |

### 12.5 Bind the domain (this turns on the proxy)

**blog-router → Settings → Domains & Routes → Add → Custom domain** → `blog.multicluster.uk`.

Cloudflare creates the proxied DNS record and the HTTPS certificate. Allow a few minutes.

### 12.6 GitHub deploy and test

- For deploys, follow **10.10**.
- Test as in **11.5**. Get the tester's IP from the EC2 console, and stop or start Mumbai with **Instance state**.

### 12.7 Delete everything

1. **Cloudflare:** remove the custom domain, delete the `blog-router` Worker, delete both `origin-` records.
2. **AWS:** terminate the instances, then **release both Elastic IPs** (they keep billing otherwise).
3. Follow **10.12** from step 3 onwards, skipping Global Accelerator.

Dashboard labels change from time to time, so wording may differ slightly.