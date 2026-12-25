# JWT Notes App: React + Django DRF on Google App Engine and Vercel

Users register, log in, and receive a **JWT**. With that token they create, read, edit and delete **their own notes**. Nobody can see anybody else's notes.

- **Backend:** Django + Django REST Framework using function-based `@api_view`. The JWT code is **written from scratch** on top of the low-level `PyJWT` library (no `simplejwt`): one small utility file to create and verify tokens, and one decorator that protects views.
- **Frontend:** React (Vite) on **Vercel**.
- **Backend hosting:** **Google App Engine (standard environment)**, configured with a YAML file (`app.yaml`). Section 9 shows the same backend on **Google Cloud Run** instead (Docker image in Artifact Registry, configured with a YAML file).
- **Database:** PostgreSQL (Neon, free tier) in production, SQLite locally. App Engine has no persistent disk, so SQLite cannot be used in production.

```
React (Vercel)  --HTTPS + "Authorization: Bearer <jwt>"-->  Django DRF (App Engine, gunicorn)
                                                                 |
                                                                 +--> PostgreSQL (Neon)
```

| Method | Path | Auth | What it does |
|---|---|---|---|
| GET | `/health/` | no | `{"status": "ok"}` |
| POST | `/api/auth/register/` | no | create an account |
| POST | `/api/auth/login/` | no | returns the JWT |
| GET | `/api/auth/me/` | JWT | who am I |
| GET, POST | `/api/notes/` | JWT | list my notes, create a note |
| GET, PUT, PATCH, DELETE | `/api/notes/<id>/` | JWT | read, replace, edit, delete one of my notes |

**How this guide is organised**

| Part | Contents |
|---|---|
| 1 to 3 | Backend: structure, every file, run and test it |
| 4 | How the JWT code works and what it protects against |
| 5 and 6 | Frontend code and running it locally |
| 7 | Deploy by hand once: database, App Engine, Vercel, lock down CORS |
| 8 | **GitHub Actions**: automatic tests, migrations, App Engine deploy, smoke test and rollback, Vercel deploy |
| 9 | **Alternative backend host: Google Cloud Run** with Docker, Artifact Registry, a YAML file and Secret Manager (plus its own pipeline) |
| 10 and 11 | Troubleshooting and next steps |

> **What was tested while writing this guide.** The backend test suite passes, the login → token → notes flow was run against a real gunicorn server with `curl`, and the frontend was built with `vite build`. The GitHub Actions workflows were checked with a linter, the Cloud Run start-up command was run, the Cloud Run YAML was parsed, and the script that creates `app.yaml` from secrets was run. The Neon, Google Cloud, App Engine, Vercel and GitHub Actions runs themselves were **not** executed (no cloud accounts were available), so they follow each vendor's documented flow as I know it. Console wording changes, so verify against current docs when something does not match.

### Accounts and tools you need

| Need | Cost | Used for |
|---|---|---|
| Python 3.12+ and Node.js 20+ | free | local development |
| Google Cloud account + `gcloud` CLI | **App Engine requires a billing account**; a small app with a low instance cap stays within or near the free quota, but check current pricing | backend hosting |
| Neon account | free tier | PostgreSQL |
| Vercel account + GitHub | free | frontend hosting |

---

## 1. Project structure

```
notes-app/
├── .gitignore
├── .github/workflows/
│   ├── ci.yml                  (tests on every pull request)
│   ├── deploy-backend.yml      (deploy to App Engine on push to main)
│   ├── deploy-frontend.yml     (optional: deploy to Vercel from Actions)
│   └── deploy-cloud-run.yml    (only if you host the backend on Cloud Run, section 9)
├── deploy/cloudrun/
│   └── service.yaml            (Cloud Run configuration, section 9)
├── scripts/
│   └── setup-github-actions.sh (one-time Google Cloud + GitHub setup)
├── backend/
│   ├── manage.py
│   ├── requirements.txt
│   ├── app.example.yaml        (copy to app.yaml, gitignored: holds secrets)
│   ├── .gcloudignore
│   ├── Dockerfile              (Cloud Run only, section 9)
│   ├── .dockerignore
│   ├── scripts/
│   │   └── render_app_yaml.py  (used by the deploy workflow)
│   ├── config/
│   │   ├── __init__.py         (empty)
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   └── api/
│       ├── __init__.py         (empty)
│       ├── apps.py
│       ├── models.py
│       ├── serializers.py
│       ├── jwt_utils.py        <- the JWT utility, from scratch
│       ├── auth.py             <- the @jwt_required decorator
│       ├── views.py
│       ├── urls.py
│       └── tests.py
└── frontend/
    ├── package.json
    ├── vite.config.js
    ├── index.html
    ├── .env.example
    └── src/
        ├── main.jsx
        ├── api.js
        ├── App.jsx
        └── styles.css
```

```bash
mkdir -p notes-app/backend/config notes-app/backend/api notes-app/backend/scripts notes-app/frontend/src
mkdir -p notes-app/.github/workflows notes-app/scripts
cd notes-app
touch backend/config/__init__.py backend/api/__init__.py
```

---

## 2. Backend code

### `backend/requirements.txt`

```text
Django>=5.0,<6.0
djangorestframework>=3.15,<4.0
PyJWT>=2.8,<3.0
django-cors-headers>=4.3,<5.0
dj-database-url>=2.1,<4.0
psycopg[binary]>=3.1,<4.0
gunicorn>=22.0,<24.0
```

Set up a virtual environment and install:

```bash
cd backend
python3 -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### `backend/manage.py`

```python
#!/usr/bin/env python
import os
import sys

if __name__ == "__main__":
    os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")
    from django.core.management import execute_from_command_line

    execute_from_command_line(sys.argv)
```

### `backend/config/wsgi.py`

```python
import os

from django.core.wsgi import get_wsgi_application

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")
application = get_wsgi_application()
```

### `backend/config/settings.py`

All configuration comes from environment variables, so the same code runs on your laptop and on App Engine. **In production it refuses to start without `SECRET_KEY` and `JWT_SECRET`.**

```python
import os
from pathlib import Path

import dj_database_url
from django.core.exceptions import ImproperlyConfigured

BASE_DIR = Path(__file__).resolve().parent.parent


def env_list(name, default=""):
    return [v.strip() for v in os.environ.get(name, default).split(",") if v.strip()]


def required_secret(name, dev_default):
    """A secret from the environment. Only DEBUG mode may fall back to a dev value."""
    value = os.environ.get(name)
    if value:
        return value
    if DEBUG:
        return dev_default
    raise ImproperlyConfigured(f"Set the {name} environment variable")


DEBUG = os.environ.get("DEBUG", "0") == "1"

SECRET_KEY = required_secret("SECRET_KEY", "dev-only-django-secret-key-do-not-use-in-production-0123456789")

# Separate key for signing JWTs (so a leak of one does not break the other).
JWT_SECRET = required_secret("JWT_SECRET", "dev-only-jwt-secret-key-do-not-use-in-production-0123456789abcdef")
JWT_ACCESS_MINUTES = int(os.environ.get("JWT_ACCESS_MINUTES", "60"))

# Production example: "my-project.uc.r.appspot.com"
ALLOWED_HOSTS = env_list("ALLOWED_HOSTS", "localhost,127.0.0.1")

INSTALLED_APPS = [
    "django.contrib.contenttypes",
    "django.contrib.auth",  # User model + password hashing; no sessions or admin needed
    "corsheaders",
    "rest_framework",
    "api",
]

MIDDLEWARE = [
    "corsheaders.middleware.CorsMiddleware",
    "django.middleware.security.SecurityMiddleware",
    "django.middleware.common.CommonMiddleware",
]

ROOT_URLCONF = "config.urls"
WSGI_APPLICATION = "config.wsgi.application"

# SQLite locally; set DATABASE_URL to a PostgreSQL URL in production.
DATABASES = {
    "default": dj_database_url.config(
        default=f"sqlite:///{BASE_DIR / 'db.sqlite3'}",
        conn_max_age=0,
    )
}

AUTH_PASSWORD_VALIDATORS = [
    {"NAME": "django.contrib.auth.password_validation.MinimumLengthValidator", "OPTIONS": {"min_length": 8}},
    {"NAME": "django.contrib.auth.password_validation.CommonPasswordValidator"},
    {"NAME": "django.contrib.auth.password_validation.NumericPasswordValidator"},
]

DEFAULT_AUTO_FIELD = "django.db.models.BigAutoField"
USE_TZ = True
TIME_ZONE = "UTC"

# Origins allowed to call the API from a browser, e.g. "https://my-notes.vercel.app"
CORS_ALLOWED_ORIGINS = env_list("CORS_ALLOWED_ORIGINS", "http://localhost:5173")

REST_FRAMEWORK = {
    "DEFAULT_RENDERER_CLASSES": ["rest_framework.renderers.JSONRenderer"],
    "DEFAULT_PARSER_CLASSES": ["rest_framework.parsers.JSONParser"],
    # We do authentication ourselves with the @jwt_required decorator (api/auth.py),
    # so DRF's own authentication is switched off.
    "DEFAULT_AUTHENTICATION_CLASSES": [],
    "DEFAULT_PERMISSION_CLASSES": ["rest_framework.permissions.AllowAny"],
    "UNAUTHENTICATED_USER": None,
}
```

### `backend/api/apps.py`

```python
from django.apps import AppConfig


class ApiConfig(AppConfig):
    name = "api"
    default_auto_field = "django.db.models.BigAutoField"
```

### `backend/api/models.py`

```python
from django.conf import settings
from django.db import models


class Note(models.Model):
    owner = models.ForeignKey(settings.AUTH_USER_MODEL, related_name="notes", on_delete=models.CASCADE)
    title = models.CharField(max_length=200)
    content = models.TextField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        ordering = ["-updated_at", "-id"]

    def __str__(self):
        return self.title
```

### `backend/api/jwt_utils.py`

This is the JWT utility, written from scratch on top of PyJWT's `encode` and `decode`. Section 4 explains every line.

```python
"""Create and verify JWT access tokens (HS256) with PyJWT."""
import time
import uuid

import jwt
from django.conf import settings

ALGORITHM = "HS256"
TOKEN_TYPE = "access"


class TokenError(Exception):
    """Raised for any token that must not be trusted. The message is safe to show the client."""


def create_access_token(user_id, minutes=None):
    """Return a signed JWT for this user that expires after `minutes`."""
    if minutes is None:
        minutes = settings.JWT_ACCESS_MINUTES
    now = int(time.time())
    payload = {
        "sub": str(user_id),      # subject: who the token is about (must be a string)
        "iat": now,               # issued at
        "exp": now + minutes * 60,  # expires at
        "jti": uuid.uuid4().hex,  # unique id of this token (handy for revocation later)
        "type": TOKEN_TYPE,       # so a future refresh token cannot be used as an access token
    }
    return jwt.encode(payload, settings.JWT_SECRET, algorithm=ALGORITHM)


def decode_access_token(token):
    """Verify signature, expiry and type. Return the payload, or raise TokenError."""
    try:
        payload = jwt.decode(
            token,
            settings.JWT_SECRET,
            algorithms=[ALGORITHM],  # pinned: never trust the algorithm named in the token
            options={"require": ["exp", "iat", "sub"]},
        )
    except jwt.ExpiredSignatureError:
        raise TokenError("Token has expired")
    except jwt.InvalidTokenError:
        raise TokenError("Invalid token")

    if payload.get("type") != TOKEN_TYPE:
        raise TokenError("Wrong token type")
    return payload
```

### `backend/api/auth.py`

`@jwt_required` goes **under** `@api_view`. It reads the `Authorization: Bearer <token>` header, verifies the token, loads the user, and puts it on `request.jwt_user`. If anything is wrong the view never runs and the client gets a `401`.

```python
from functools import wraps

from django.contrib.auth import get_user_model
from rest_framework import status
from rest_framework.response import Response

from .jwt_utils import TokenError, decode_access_token

User = get_user_model()


def _unauthorized(message):
    return Response(
        {"detail": message},
        status=status.HTTP_401_UNAUTHORIZED,
        headers={"WWW-Authenticate": "Bearer"},
    )


def jwt_required(view):
    @wraps(view)
    def wrapper(request, *args, **kwargs):
        scheme, _, token = request.headers.get("Authorization", "").partition(" ")
        if scheme.lower() != "bearer" or not token.strip():
            return _unauthorized("Missing bearer token")

        try:
            payload = decode_access_token(token.strip())
        except TokenError as exc:
            return _unauthorized(str(exc))

        try:
            user = User.objects.get(pk=int(payload["sub"]), is_active=True)
        except (User.DoesNotExist, ValueError):
            return _unauthorized("User not found")

        request.jwt_user = user
        return view(request, *args, **kwargs)

    return wrapper
```

### `backend/api/serializers.py`

```python
from django.contrib.auth import get_user_model
from django.contrib.auth.password_validation import validate_password
from rest_framework import serializers

from .models import Note

User = get_user_model()


class RegisterSerializer(serializers.Serializer):
    username = serializers.CharField(min_length=3, max_length=150)
    password = serializers.CharField(write_only=True, max_length=128)
    email = serializers.EmailField(required=False, allow_blank=True)

    def validate_username(self, value):
        if User.objects.filter(username__iexact=value).exists():
            raise serializers.ValidationError("That username is already taken.")
        return value

    def validate(self, attrs):
        # Runs Django's password rules (length, common passwords, all-numeric)
        validate_password(attrs["password"], user=User(username=attrs["username"]))
        return attrs

    def create(self, validated_data):
        return User.objects.create_user(
            username=validated_data["username"],
            password=validated_data["password"],  # hashed (PBKDF2) by create_user
            email=validated_data.get("email", ""),
        )


class LoginSerializer(serializers.Serializer):
    username = serializers.CharField()
    password = serializers.CharField()


class NoteSerializer(serializers.ModelSerializer):
    class Meta:
        model = Note
        fields = ["id", "title", "content", "created_at", "updated_at"]
        read_only_fields = ["id", "created_at", "updated_at"]
```

### `backend/api/views.py`

Every endpoint is a plain function with `@api_view`. Notes are always looked up with `owner=request.jwt_user`, so another user's note id gives a `404`, never their data.

```python
from django.conf import settings
from django.contrib.auth import authenticate
from rest_framework import status
from rest_framework.decorators import api_view
from rest_framework.response import Response

from .auth import jwt_required
from .jwt_utils import create_access_token
from .models import Note
from .serializers import LoginSerializer, NoteSerializer, RegisterSerializer


def user_json(user):
    return {"id": user.id, "username": user.username, "email": user.email}


@api_view(["GET"])
def health(request):
    return Response({"status": "ok"})


# ----------------------------- accounts -------------------------------------
@api_view(["POST"])
def register(request):
    serializer = RegisterSerializer(data=request.data)
    serializer.is_valid(raise_exception=True)
    user = serializer.save()
    return Response(user_json(user), status=status.HTTP_201_CREATED)


@api_view(["POST"])
def login(request):
    serializer = LoginSerializer(data=request.data)
    serializer.is_valid(raise_exception=True)

    user = authenticate(
        username=serializer.validated_data["username"],
        password=serializer.validated_data["password"],
    )
    if user is None:
        # One message for "no such user" and "wrong password": do not reveal which
        return Response({"detail": "Invalid username or password"}, status=status.HTTP_401_UNAUTHORIZED)

    return Response(
        {
            "access_token": create_access_token(user.id),
            "token_type": "Bearer",
            "expires_in": settings.JWT_ACCESS_MINUTES * 60,
            "user": user_json(user),
        }
    )


@api_view(["GET"])
@jwt_required
def me(request):
    return Response(user_json(request.jwt_user))


# ------------------------------ notes ---------------------------------------
@api_view(["GET", "POST"])
@jwt_required
def note_list(request):
    if request.method == "GET":
        notes = Note.objects.filter(owner=request.jwt_user)
        return Response(NoteSerializer(notes, many=True).data)

    serializer = NoteSerializer(data=request.data)
    serializer.is_valid(raise_exception=True)
    serializer.save(owner=request.jwt_user)
    return Response(serializer.data, status=status.HTTP_201_CREATED)


@api_view(["GET", "PUT", "PATCH", "DELETE"])
@jwt_required
def note_detail(request, pk):
    try:
        note = Note.objects.get(pk=pk, owner=request.jwt_user)  # only MY notes
    except Note.DoesNotExist:
        return Response({"detail": "Note not found"}, status=status.HTTP_404_NOT_FOUND)

    if request.method == "GET":
        return Response(NoteSerializer(note).data)

    if request.method == "DELETE":
        note.delete()
        return Response(status=status.HTTP_204_NO_CONTENT)

    serializer = NoteSerializer(note, data=request.data, partial=request.method == "PATCH")
    serializer.is_valid(raise_exception=True)
    serializer.save()
    return Response(serializer.data)
```

### `backend/api/urls.py`

```python
from django.urls import path

from . import views

urlpatterns = [
    path("auth/register/", views.register),
    path("auth/login/", views.login),
    path("auth/me/", views.me),
    path("notes/", views.note_list),
    path("notes/<int:pk>/", views.note_detail),
]
```

### `backend/config/urls.py`

```python
from django.urls import include, path

from api import views

urlpatterns = [
    path("health/", views.health),
    path("api/", include("api.urls")),
]
```

### `backend/api/tests.py`

```python
import jwt
from django.conf import settings
from django.contrib.auth import get_user_model
from rest_framework.test import APITestCase

from .jwt_utils import create_access_token, decode_access_token, TokenError

User = get_user_model()
PASSWORD = "correct-horse-battery"


class AuthTests(APITestCase):
    def register(self, username="ada", password=PASSWORD):
        return self.client.post("/api/auth/register/", {"username": username, "password": password}, format="json")

    def login(self, username="ada", password=PASSWORD):
        return self.client.post("/api/auth/login/", {"username": username, "password": password}, format="json")

    def test_register_then_login_returns_token(self):
        r = self.register()
        self.assertEqual(r.status_code, 201)
        self.assertNotIn("password", r.json())

        r = self.login()
        self.assertEqual(r.status_code, 200)
        body = r.json()
        self.assertEqual(body["token_type"], "Bearer")
        self.assertEqual(decode_access_token(body["access_token"])["sub"], str(body["user"]["id"]))

    def test_password_is_hashed(self):
        self.register()
        self.assertNotEqual(User.objects.get(username="ada").password, PASSWORD)

    def test_duplicate_username_rejected_case_insensitive(self):
        self.register("ada")
        self.assertEqual(self.register("ADA").status_code, 400)

    def test_weak_passwords_rejected(self):
        self.assertEqual(self.register("bob", "short").status_code, 400)
        self.assertEqual(self.register("bob", "12345678").status_code, 400)

    def test_wrong_password_and_unknown_user_look_the_same(self):
        self.register()
        a = self.login(password="nope-nope-nope")
        b = self.login(username="ghost")
        self.assertEqual(a.status_code, 401)
        self.assertEqual(a.json(), b.json())

    def test_me_requires_token(self):
        self.assertEqual(self.client.get("/api/auth/me/").status_code, 401)

    def test_me_with_token(self):
        self.register()
        token = self.login().json()["access_token"]
        r = self.client.get("/api/auth/me/", HTTP_AUTHORIZATION=f"Bearer {token}")
        self.assertEqual(r.status_code, 200)
        self.assertEqual(r.json()["username"], "ada")


class TokenTests(APITestCase):
    def setUp(self):
        self.user = User.objects.create_user("ada", password=PASSWORD)

    def get_me(self, token):
        return self.client.get("/api/auth/me/", HTTP_AUTHORIZATION=f"Bearer {token}")

    def test_expired_token_rejected(self):
        token = create_access_token(self.user.id, minutes=-1)
        r = self.get_me(token)
        self.assertEqual(r.status_code, 401)
        self.assertEqual(r.json()["detail"], "Token has expired")

    def test_token_signed_with_other_secret_rejected(self):
        payload = {"sub": str(self.user.id), "iat": 1, "exp": 9999999999, "type": "access"}
        forged = jwt.encode(payload, "x" * 40, algorithm="HS256")
        self.assertEqual(self.get_me(forged).status_code, 401)

    def test_alg_none_rejected(self):
        payload = {"sub": str(self.user.id), "iat": 1, "exp": 9999999999, "type": "access"}
        forged = jwt.encode(payload, None, algorithm="none")
        self.assertEqual(self.get_me(forged).status_code, 401)

    def test_wrong_token_type_rejected(self):
        payload = {"sub": str(self.user.id), "iat": 1, "exp": 9999999999, "type": "refresh"}
        token = jwt.encode(payload, settings.JWT_SECRET, algorithm="HS256")
        with self.assertRaises(TokenError):
            decode_access_token(token)
        self.assertEqual(self.get_me(token).status_code, 401)

    def test_garbage_and_wrong_scheme_rejected(self):
        self.assertEqual(self.get_me("not.a.jwt").status_code, 401)
        token = create_access_token(self.user.id)
        r = self.client.get("/api/auth/me/", HTTP_AUTHORIZATION=f"Token {token}")
        self.assertEqual(r.status_code, 401)

    def test_deleted_user_token_rejected(self):
        token = create_access_token(self.user.id)
        self.user.delete()
        self.assertEqual(self.get_me(token).status_code, 401)


class NotesTests(APITestCase):
    def setUp(self):
        self.ada = User.objects.create_user("ada", password=PASSWORD)
        self.bob = User.objects.create_user("bob", password=PASSWORD)
        self.ada_h = {"HTTP_AUTHORIZATION": f"Bearer {create_access_token(self.ada.id)}"}
        self.bob_h = {"HTTP_AUTHORIZATION": f"Bearer {create_access_token(self.bob.id)}"}

    def test_notes_need_token(self):
        self.assertEqual(self.client.get("/api/notes/").status_code, 401)
        self.assertEqual(self.client.post("/api/notes/", {"title": "x"}, format="json").status_code, 401)

    def test_create_list_update_delete(self):
        r = self.client.post("/api/notes/", {"title": "Groceries", "content": "milk"}, format="json", **self.ada_h)
        self.assertEqual(r.status_code, 201)
        note_id = r.json()["id"]

        r = self.client.get("/api/notes/", **self.ada_h)
        self.assertEqual([n["title"] for n in r.json()], ["Groceries"])

        r = self.client.patch(f"/api/notes/{note_id}/", {"content": "milk, eggs"}, format="json", **self.ada_h)
        self.assertEqual(r.status_code, 200)
        self.assertEqual(r.json()["content"], "milk, eggs")
        self.assertEqual(r.json()["title"], "Groceries")

        r = self.client.put(f"/api/notes/{note_id}/", {"title": "Shopping", "content": ""}, format="json", **self.ada_h)
        self.assertEqual(r.json()["title"], "Shopping")

        self.assertEqual(self.client.delete(f"/api/notes/{note_id}/", **self.ada_h).status_code, 204)
        self.assertEqual(self.client.get(f"/api/notes/{note_id}/", **self.ada_h).status_code, 404)

    def test_title_is_required(self):
        r = self.client.post("/api/notes/", {"content": "no title"}, format="json", **self.ada_h)
        self.assertEqual(r.status_code, 400)

    def test_users_cannot_see_or_touch_each_others_notes(self):
        r = self.client.post("/api/notes/", {"title": "Secret"}, format="json", **self.ada_h)
        note_id = r.json()["id"]

        self.assertEqual(self.client.get("/api/notes/", **self.bob_h).json(), [])
        self.assertEqual(self.client.get(f"/api/notes/{note_id}/", **self.bob_h).status_code, 404)
        self.assertEqual(
            self.client.patch(f"/api/notes/{note_id}/", {"title": "hacked"}, format="json", **self.bob_h).status_code, 404
        )
        self.assertEqual(self.client.delete(f"/api/notes/{note_id}/", **self.bob_h).status_code, 404)
        # still intact for the owner
        self.assertEqual(self.client.get(f"/api/notes/{note_id}/", **self.ada_h).json()["title"], "Secret")

    def test_health_is_public(self):
        self.assertEqual(self.client.get("/health/").json(), {"status": "ok"})
```

### `.gitignore` (project root)

```text
venv/
.venv/
__pycache__/
*.pyc
db.sqlite3
node_modules/
dist/
.env
# holds real secrets: never commit it
backend/app.yaml
```

---

## 3. Run and test the backend

```bash
cd backend
export DEBUG=1                      # Windows PowerShell: $env:DEBUG="1"
python manage.py makemigrations api
python manage.py migrate
python manage.py test               # expect: Ran 18 tests ... OK
python manage.py runserver
```

`DEBUG=1` lets Django use the built-in development secrets. Without it the server refuses to start, which is the point.

Commit the generated `backend/api/migrations/` folder to git.

Try the whole flow with `curl` (in another terminal):

```bash
# 1. Register
curl -s -X POST http://127.0.0.1:8000/api/auth/register/ \
  -H "Content-Type: application/json" \
  -d '{"username": "ada", "password": "correct-horse-battery"}'

# 2. Log in: the response contains "access_token"
curl -s -X POST http://127.0.0.1:8000/api/auth/login/ \
  -H "Content-Type: application/json" \
  -d '{"username": "ada", "password": "correct-horse-battery"}'

# 3. Put the token in a variable
TOKEN="paste-the-access_token-here"

# 4. Use it
curl -s http://127.0.0.1:8000/api/auth/me/ -H "Authorization: Bearer $TOKEN"
curl -s -X POST http://127.0.0.1:8000/api/notes/ \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"title": "First note", "content": "Hello JWT"}'
curl -s http://127.0.0.1:8000/api/notes/ -H "Authorization: Bearer $TOKEN"

# 5. Without a token you get 401
curl -i http://127.0.0.1:8000/api/notes/
```

---

## 4. How the JWT code works

### 4.1 What a JWT is

A JWT is three Base64URL strings joined by dots: `header.payload.signature`.

```
eyJhbGciOiJIUzI1NiJ9 . eyJzdWIiOiIxIiwiZXhwIjoxNzY2MTM2MDAwfQ . 5Kq...
   header                      payload (claims)                      signature
 {"alg":"HS256"}      {"sub":"1","exp":1766136000,...}       HMAC-SHA256(header.payload, secret)
```

- The payload is **encoded, not encrypted**. Anyone who has the token can read it. That is why it holds only a user id and times, never a password or other secrets.
- The signature is computed with `JWT_SECRET`, which only the server knows. If anyone changes a single character of the header or payload, the signature no longer matches and `jwt.decode` raises an error. That is what makes the token trustworthy without storing a session on the server.

### 4.2 Line by line: `jwt_utils.py`

| Code | Why |
|---|---|
| `"sub": str(user_id)` | The *subject*. PyJWT 2.10 and newer rejects a `sub` that is not a string. |
| `"iat"`, `"exp"` | Issued-at and expiry, in seconds since 1970. `exp` is checked automatically on decode. |
| `"jti"` | A random id per token. Not used yet; it is what you would store in a deny-list to revoke one token. |
| `"type": "access"` | Lets you add a `"refresh"` token later without it being accepted as an access token. |
| `algorithms=[ALGORITHM]` | **Pins** HS256. If you let the token choose its own algorithm, an attacker can send `alg: none` (no signature at all) or confuse HMAC with RSA keys. The tests include an `alg: none` forgery that must be rejected. |
| `options={"require": [...]}` | A token without `exp`, `iat` or `sub` is rejected, so a never-expiring token cannot be forged by omission. |
| `TokenError` | One exception type for every failure, so the view code never leaks library details. |

### 4.3 Line by line: `@jwt_required`

1. Read the `Authorization` header and split it into the scheme and the token (`Bearer eyJ...`).
2. Missing or not `Bearer`: `401`.
3. `decode_access_token`: bad signature, expired, wrong type: `401` with a message.
4. Load the user from the database from the `sub` claim. **A valid token for a deleted or deactivated user is still refused**, because the token alone is not enough.
5. Attach the user as `request.jwt_user` and run the real view.

The decorator order matters: `@api_view(...)` first (outermost), then `@jwt_required`. `@api_view` builds the request object that `@jwt_required` reads.

### 4.4 Passwords

`User.objects.create_user` hashes the password with PBKDF2 and a random salt, and `authenticate` verifies it. The login view returns the same message for "no such user" and "wrong password", so an attacker cannot discover which usernames exist.

### 4.5 Honest limits of this design

- **Where the browser keeps the token.** This app stores it in `localStorage`, which is simple but readable by any JavaScript on the page. A cross-site scripting (XSS) bug would expose it. React escapes output by default, and the notes are plain text, which helps. A more hardened design uses an `HttpOnly` cookie.
- **No logout on the server.** A JWT stays valid until it expires (60 minutes by default). "Logout" in the app just deletes the token in the browser. To revoke tokens early, keep a deny-list of `jti` values or switch to short-lived tokens plus refresh tokens.
- **No rate limiting on login.** Anyone can try passwords as fast as the server allows. Add throttling (for example `django-axes`, or limits at a gateway) before real use.
- **HTTPS is essential.** A bearer token sent over plain HTTP can be stolen. App Engine and Vercel both serve HTTPS, so the deployed app is fine.

---

## 5. Frontend code

### `frontend/package.json`

```json
{
  "name": "notes-frontend",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.0",
    "vite": "^5.4.0"
  }
}
```

### `frontend/vite.config.js`

```js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({ plugins: [react()] });
```

### `frontend/index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Notes</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

### `frontend/.env.example`

```bash
# Base URL of the Django API (no trailing slash).
# Local: http://localhost:8000    Deployed: https://YOUR-PROJECT.REGION.r.appspot.com
VITE_API_URL=http://localhost:8000
```

### `frontend/src/main.jsx`

```jsx
import React from "react";
import { createRoot } from "react-dom/client";
import App from "./App.jsx";
import "./styles.css";

createRoot(document.getElementById("root")).render(<App />);
```

### `frontend/src/api.js`

All network code lives here. It adds the `Authorization: Bearer` header to every request, turns Django's error JSON into one readable message, and tells the app when the server answers `401` so it can log the user out.

```js
const API_URL = (import.meta.env.VITE_API_URL || "http://localhost:8000").replace(/\/$/, "");
const TOKEN_KEY = "notes_token";
const USER_KEY = "notes_user";

// ---- token storage (localStorage can throw in private windows, so wrap it) ----
export function getToken() {
  try {
    return localStorage.getItem(TOKEN_KEY);
  } catch {
    return null;
  }
}

export function getSavedUser() {
  try {
    return JSON.parse(localStorage.getItem(USER_KEY) || "null");
  } catch {
    return null;
  }
}

function saveSession(token, user) {
  try {
    localStorage.setItem(TOKEN_KEY, token);
    localStorage.setItem(USER_KEY, JSON.stringify(user));
  } catch {
    /* storage unavailable: the user will simply have to log in again next time */
  }
}

export function clearSession() {
  try {
    localStorage.removeItem(TOKEN_KEY);
    localStorage.removeItem(USER_KEY);
  } catch {
    /* ignore */
  }
}

// App.jsx registers a function here that logs the user out when the server says 401
let onUnauthorized = () => {};
export function setUnauthorizedHandler(fn) {
  onUnauthorized = fn;
}

// ---- turn Django's error JSON into a single sentence ----
function messageFrom(body, status) {
  if (body && typeof body === "object") {
    if (typeof body.detail === "string") return body.detail;
    const parts = Object.entries(body).flatMap(([field, msgs]) =>
      (Array.isArray(msgs) ? msgs : [msgs]).map((m) => (field === "non_field_errors" ? m : `${field}: ${m}`))
    );
    if (parts.length) return parts.join(" ");
  }
  return `Request failed (${status})`;
}

async function request(path, { method = "GET", body, auth = true } = {}) {
  const headers = {};
  if (body !== undefined) headers["Content-Type"] = "application/json";
  const token = getToken();
  if (auth && token) headers.Authorization = `Bearer ${token}`;

  let response;
  try {
    response = await fetch(`${API_URL}${path}`, {
      method,
      headers,
      body: body === undefined ? undefined : JSON.stringify(body),
    });
  } catch {
    throw new Error("Can't reach the server. Check your connection and try again.");
  }

  if (response.status === 204) return null;
  const data = await response.json().catch(() => null);

  if (!response.ok) {
    // A 401 on a protected call means the token is missing, expired or invalid
    if (response.status === 401 && auth) onUnauthorized();
    throw new Error(messageFrom(data, response.status));
  }
  return data;
}

// ---- accounts ----
export async function register(username, password) {
  await request("/api/auth/register/", { method: "POST", body: { username, password }, auth: false });
  return login(username, password); // log in straight after registering
}

export async function login(username, password) {
  const data = await request("/api/auth/login/", { method: "POST", body: { username, password }, auth: false });
  saveSession(data.access_token, data.user);
  return data.user;
}

// ---- notes ----
export const listNotes = () => request("/api/notes/");
export const createNote = (note) => request("/api/notes/", { method: "POST", body: note });
export const updateNote = (id, note) => request(`/api/notes/${id}/`, { method: "PATCH", body: note });
export const deleteNote = (id) => request(`/api/notes/${id}/`, { method: "DELETE" });
```

### `frontend/src/App.jsx`

```jsx
import { useCallback, useEffect, useState } from "react";
import {
  clearSession,
  createNote,
  deleteNote,
  getSavedUser,
  getToken,
  listNotes,
  login,
  register,
  setUnauthorizedHandler,
  updateNote,
} from "./api.js";

export default function App() {
  const [user, setUser] = useState(() => (getToken() ? getSavedUser() : null));

  const logout = useCallback(() => {
    clearSession();
    setUser(null);
  }, []);

  // If the server ever answers 401 (e.g. the token expired), drop back to the login screen
  useEffect(() => {
    setUnauthorizedHandler(logout);
  }, [logout]);

  return (
    <main className="app">
      <header className="top">
        <h1>
          <span className="logo">&#9998;</span> Notes
        </h1>
        {user && (
          <div className="who">
            <span className="muted">{user.username}</span>
            <button onClick={logout}>Log out</button>
          </div>
        )}
      </header>
      {user ? <Notes /> : <AuthForm onAuthed={setUser} />}
    </main>
  );
}

function AuthForm({ onAuthed }) {
  const [mode, setMode] = useState("login"); // login | register
  const [username, setUsername] = useState("");
  const [password, setPassword] = useState("");
  const [busy, setBusy] = useState(false);
  const [error, setError] = useState("");

  const submit = async (e) => {
    e.preventDefault();
    setBusy(true);
    setError("");
    try {
      const action = mode === "login" ? login : register;
      onAuthed(await action(username.trim(), password));
    } catch (err) {
      setError(err.message);
      setBusy(false);
    }
  };

  return (
    <form className="card stack" onSubmit={submit}>
      <h2>{mode === "login" ? "Welcome back" : "Create your account"}</h2>

      <label>
        Username
        <input value={username} onChange={(e) => setUsername(e.target.value)} autoComplete="username" required minLength={3} />
      </label>

      <label>
        Password
        <input
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          autoComplete={mode === "login" ? "current-password" : "new-password"}
          required
          minLength={mode === "register" ? 8 : undefined}
        />
        {mode === "register" && <small className="muted">At least 8 characters, not a common password.</small>}
      </label>

      {error && <p className="error">{error}</p>}

      <button className="primary" disabled={busy}>
        {busy ? "Please wait…" : mode === "login" ? "Log in" : "Sign up"}
      </button>

      <p className="muted center">
        {mode === "login" ? "New here? " : "Already have an account? "}
        <button
          type="button"
          className="link"
          onClick={() => {
            setMode(mode === "login" ? "register" : "login");
            setError("");
          }}
        >
          {mode === "login" ? "Create an account" : "Log in"}
        </button>
      </p>
    </form>
  );
}

function Notes() {
  const [notes, setNotes] = useState(null); // null = still loading
  const [error, setError] = useState("");

  const load = useCallback(async () => {
    try {
      setNotes(await listNotes());
      setError("");
    } catch (err) {
      setError(err.message);
      setNotes((current) => current ?? []);
    }
  }, []);

  useEffect(() => {
    load();
  }, [load]);

  const add = async (note) => {
    const created = await createNote(note);
    setNotes((current) => [created, ...current]);
  };

  const save = async (id, note) => {
    const updated = await updateNote(id, note);
    setNotes((current) => current.map((n) => (n.id === id ? updated : n)));
  };

  const remove = async (id) => {
    await deleteNote(id);
    setNotes((current) => current.filter((n) => n.id !== id));
  };

  return (
    <>
      <NoteForm onSubmit={add} />
      {error && <p className="error">{error}</p>}
      {notes === null && <p className="muted center">Loading…</p>}
      {notes && notes.length === 0 && !error && <p className="muted center">No notes yet. Write your first one above.</p>}
      <ul className="notes">
        {notes?.map((note) => (
          <NoteItem key={note.id} note={note} onSave={save} onDelete={remove} />
        ))}
      </ul>
    </>
  );
}

function NoteForm({ onSubmit }) {
  const [title, setTitle] = useState("");
  const [content, setContent] = useState("");
  const [busy, setBusy] = useState(false);
  const [error, setError] = useState("");

  const submit = async (e) => {
    e.preventDefault();
    setBusy(true);
    setError("");
    try {
      await onSubmit({ title: title.trim(), content });
      setTitle("");
      setContent("");
    } catch (err) {
      setError(err.message);
    }
    setBusy(false);
  };

  return (
    <form className="card stack" onSubmit={submit}>
      <input placeholder="Title" value={title} maxLength={200} onChange={(e) => setTitle(e.target.value)} required />
      <textarea placeholder="Write something…" rows={3} value={content} onChange={(e) => setContent(e.target.value)} />
      {error && <p className="error">{error}</p>}
      <button className="primary" disabled={busy || !title.trim()}>
        {busy ? "Saving…" : "Add note"}
      </button>
    </form>
  );
}

function NoteItem({ note, onSave, onDelete }) {
  const [editing, setEditing] = useState(false);
  const [title, setTitle] = useState(note.title);
  const [content, setContent] = useState(note.content);
  const [busy, setBusy] = useState(false);
  const [error, setError] = useState("");

  const run = async (fn) => {
    setBusy(true);
    setError("");
    try {
      await fn();
      return true;
    } catch (err) {
      setError(err.message);
      return false;
    } finally {
      setBusy(false);
    }
  };

  const save = async () => {
    if (await run(() => onSave(note.id, { title: title.trim(), content }))) setEditing(false);
  };

  const cancel = () => {
    setTitle(note.title);
    setContent(note.content);
    setError("");
    setEditing(false);
  };

  if (editing) {
    return (
      <li className="card stack">
        <input value={title} maxLength={200} onChange={(e) => setTitle(e.target.value)} />
        <textarea rows={4} value={content} onChange={(e) => setContent(e.target.value)} />
        {error && <p className="error">{error}</p>}
        <div className="row">
          <button className="primary" disabled={busy || !title.trim()} onClick={save}>
            Save
          </button>
          <button disabled={busy} onClick={cancel}>
            Cancel
          </button>
        </div>
      </li>
    );
  }

  return (
    <li className="card stack">
      <h3>{note.title}</h3>
      {note.content && <p className="body">{note.content}</p>}
      <div className="meta">
        <span className="muted">{new Date(note.updated_at).toLocaleString()}</span>
        <span className="row">
          <button onClick={() => setEditing(true)}>Edit</button>
          <button className="danger" disabled={busy} onClick={() => run(() => onDelete(note.id))}>
            Delete
          </button>
        </span>
      </div>
      {error && <p className="error">{error}</p>}
    </li>
  );
}
```

### `frontend/src/styles.css`

```css
:root {
  --bg: #0f1218;
  --panel: #181d27;
  --panel-2: #212836;
  --line: #2d3547;
  --text: #e9edf5;
  --muted: #8c96aa;
  --accent: #7aa7ff;
  --bad: #ff6b6b;
  color-scheme: dark;
}

* { box-sizing: border-box; }

body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
  font: 16px/1.5 system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
}

.app { max-width: 680px; margin: 0 auto; padding: 20px 16px 56px; display: flex; flex-direction: column; gap: 16px; }

.top { display: flex; justify-content: space-between; align-items: center; gap: 12px; }
.top h1 { margin: 0; font-size: 1.5rem; }
.logo { color: var(--accent); }
.who { display: flex; align-items: center; gap: 10px; }

h2, h3 { margin: 0; }
h3 { font-size: 1.1rem; }

.card { background: var(--panel); border: 1px solid var(--line); border-radius: 14px; padding: 18px; }
.stack { display: flex; flex-direction: column; gap: 12px; }
.row { display: flex; gap: 8px; }
.center { text-align: center; }
.muted { color: var(--muted); margin: 0; font-size: 0.9rem; }
.error { color: var(--bad); margin: 0; }

label { display: flex; flex-direction: column; gap: 6px; font-size: 0.9rem; color: var(--muted); }

input, textarea {
  background: var(--panel-2); color: var(--text); border: 1px solid var(--line);
  border-radius: 10px; padding: 10px 12px; font: inherit; width: 100%; resize: vertical;
}
input:focus, textarea:focus { outline: 2px solid var(--accent); outline-offset: 1px; }

button {
  background: var(--panel-2); color: var(--text); border: 1px solid var(--line);
  border-radius: 10px; padding: 9px 14px; font: inherit; cursor: pointer;
}
button:hover:not(:disabled) { border-color: var(--accent); }
button:disabled { opacity: 0.5; cursor: not-allowed; }
button.primary { background: var(--accent); color: #0b1220; border-color: var(--accent); font-weight: 600; }
button.danger:hover:not(:disabled) { border-color: var(--bad); color: var(--bad); }
button.link { background: none; border: none; padding: 0; color: var(--accent); text-decoration: underline; }

.notes { list-style: none; margin: 0; padding: 0; display: grid; gap: 12px; }
.body { margin: 0; white-space: pre-wrap; overflow-wrap: anywhere; }
.meta { display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; }
```

---

## 6. Run the frontend locally

Keep the backend running (`DEBUG=1 python manage.py runserver`), then:

```bash
cd frontend
cp .env.example .env              # VITE_API_URL=http://localhost:8000
npm install
npm run dev
```

Open http://localhost:5173. Sign up, log in, add a few notes, edit one, delete one, then log out and sign up as a second user to see that their list starts empty.

Things to try that show the JWT at work:

- In the browser's developer tools (**Application → Local Storage**) you will see `notes_token`. Paste it into https://jwt.io to read the payload. Notice that it contains the user id and the times, and nothing secret.
- Delete the token from Local Storage and click around: the next request gets a `401` and the app drops you back to the login form.
- Set `JWT_ACCESS_MINUTES=1` when starting the backend, log in, wait a minute, and try to add a note: the token has expired, the server answers `401 Token has expired`, and the app returns to the login screen.

---

## 7. Deploy

Order: **database → App Engine → Vercel → tighten CORS**.

### 7.1 PostgreSQL on Neon

1. Create a free project at https://neon.tech.
2. Copy the **connection string**. It looks like `postgresql://USER:PASSWORD@HOST/DBNAME?sslmode=require`. Keep it private.
3. Create the tables in it **from your laptop** (the database is reachable from the internet):

```bash
cd backend
source venv/bin/activate
DEBUG=1 DATABASE_URL="postgresql://USER:PASSWORD@HOST/DBNAME?sslmode=require" python manage.py migrate
```

`DEBUG=1` is only here so Django does not demand the production secrets for this one command. Neon's free databases suspend when idle, so the first connection after a quiet period takes a few seconds.

> **Prefer Google's own database?** Cloud SQL for PostgreSQL works with App Engine too (using the `/cloudsql/PROJECT:REGION:INSTANCE` socket path and the `cloud_sql_instances` setting), but it costs money around the clock and takes more setup, so this guide uses Neon.

### 7.2 Set up Google Cloud and App Engine

```bash
gcloud auth login
gcloud projects create YOUR-PROJECT-ID          # or use an existing project
gcloud config set project YOUR-PROJECT-ID
```

In the Cloud Console, **link a billing account** to the project (App Engine will not deploy without one). Then:

```bash
gcloud services enable appengine.googleapis.com cloudbuild.googleapis.com
gcloud app create --region=us-central      # pick a region: it can NEVER be changed for this project
gcloud app describe --format="value(defaultHostname)"
```

The last command prints your backend's hostname, something like `your-project-id.uc.r.appspot.com`. Write it down: this is `APPENGINE_HOST`. Your API will be at `https://APPENGINE_HOST`, with HTTPS already working.

### 7.3 The App Engine configuration (YAML)

`app.yaml` tells App Engine which runtime to use, how to start the app, how far to scale, and what environment variables to set. Because it contains secrets, the repository holds a template, **`app.example.yaml`**, and you copy it to `app.yaml`, which is git-ignored.

### `backend/app.example.yaml`

```yaml
# Copy to app.yaml, fill in the values, then deploy from the backend/ folder:
#   gcloud app deploy app.yaml
runtime: python312

# gunicorn serves Django. App Engine sets $PORT.
entrypoint: gunicorn -b :$PORT -w 2 --timeout 30 config.wsgi:application

instance_class: F1

automatic_scaling:
  min_instances: 0      # scale to zero when idle (first request after a pause is slower)
  max_instances: 2      # cost cap: never more than two instances
  target_cpu_utilization: 0.65

handlers:
  - url: /.*
    script: auto
    secure: always      # redirect any http:// request to https://

env_variables:
  # python3 -c "import secrets; print(secrets.token_urlsafe(50))"   (run twice: two different values)
  SECRET_KEY: "REPLACE-WITH-A-LONG-RANDOM-STRING"
  JWT_SECRET: "REPLACE-WITH-A-DIFFERENT-LONG-RANDOM-STRING"
  JWT_ACCESS_MINUTES: "60"
  # The backend's own hostname from `gcloud app describe` (no https://)
  ALLOWED_HOSTS: "APPENGINE_HOST"
  # Your Vercel site, with https:// and no trailing slash (set the real value in step 7.6)
  CORS_ALLOWED_ORIGINS: "https://YOUR-APP.vercel.app"
  # The Neon connection string from step 7.1
  DATABASE_URL: "postgresql://USER:PASSWORD@HOST/DBNAME?sslmode=require"
```

What the important lines do:

- `runtime: python312` runs your code on Python 3.12 and installs everything in `requirements.txt` (which is why `gunicorn` is listed there).
- `entrypoint` is the command that starts your web server on the port App Engine gives you.
- `max_instances: 2` limits cost. With `min_instances: 0` you pay nothing for compute while nobody uses the app.
- `secure: always` forces HTTPS.
- `env_variables` become the environment variables that `settings.py` reads.

### `backend/.gcloudignore`

This lists what is **not** uploaded. Write your own file like this one rather than the auto-generated default, because the default includes `.gitignore`, and your `.gitignore` excludes `app.yaml`, which would make the deploy fail.

```text
venv/
.venv/
__pycache__/
*.pyc
db.sqlite3
.env
.git/
.gitignore
app.example.yaml
scripts/
```

Make your real configuration file and fill it in:

```bash
cd backend
cp app.example.yaml app.yaml
# edit app.yaml: SECRET_KEY, JWT_SECRET, ALLOWED_HOSTS, DATABASE_URL
```

### 7.4 Deploy the backend

```bash
cd backend
gcloud app deploy app.yaml
```

Confirm with `y`. The first deploy takes a few minutes (it builds your app with Cloud Build). Then:

```bash
curl https://APPENGINE_HOST/health/            # {"status": "ok"}
curl -i https://APPENGINE_HOST/api/notes/      # 401: protected
gcloud app logs tail -s default                # live logs (Ctrl+C to stop)
```

You can also test the full flow against the live API with the `curl` commands from section 3, replacing `http://127.0.0.1:8000` with `https://APPENGINE_HOST`.

### 7.5 Deploy the frontend to Vercel

1. Push the `notes-app` folder to a GitHub repository (make sure `backend/app.yaml` is **not** in it: `git status` should not list it).
2. On https://vercel.com choose **Add New → Project**, import the repository, and set **Root Directory** to `frontend`. Vercel detects Vite (build `npm run build`, output `dist`).
3. Add an environment variable: `VITE_API_URL` = `https://APPENGINE_HOST` (no trailing slash).
4. Deploy and note your production domain, for example `https://notes-app-xyz.vercel.app`.

CLI alternative:

```bash
cd frontend
npm i -g vercel
vercel --prod
```

`VITE_API_URL` is read when Vercel **builds** the site, so after you change it you must redeploy the frontend.

### 7.6 Allow your Vercel site to call the API (CORS) and redeploy

Browsers refuse to let a page on one site read responses from another unless the API explicitly allows that origin. Edit `backend/app.yaml`:

```yaml
  CORS_ALLOWED_ORIGINS: "https://notes-app-xyz.vercel.app"
```

(The exact origin: `https://` plus your domain, no trailing slash. To allow more than one, separate them with commas.) Then:

```bash
cd backend
gcloud app deploy app.yaml
```

Open your Vercel URL and use the app. Note that Vercel gives every preview deployment its own URL; only the production domain you listed is allowed.

### 7.7 Updating later

- **Backend code changed:** `cd backend && gcloud app deploy app.yaml`. If you changed models, create and commit the migration, then run `migrate` against Neon (step 7.1) **before** deploying.
- **Frontend changed:** push to GitHub; Vercel redeploys automatically.
- **Want all of this to happen by itself?** Section 8 turns the manual steps (test, migrate, deploy, smoke test, rollback) into GitHub Actions workflows.
- **Old versions pile up.** Each deploy creates a new App Engine version. List them and delete the ones you do not need:

```bash
gcloud app versions list
gcloud app versions delete OLD_VERSION_ID
```

### 7.8 Cleaning up

An App Engine app cannot be deleted on its own, only stopped or removed together with its project:

```bash
gcloud app update --serving-status=STOPPED     # stop serving (resume with SERVING)
# or delete everything:
gcloud projects delete YOUR-PROJECT-ID
```

Also delete the Neon project and the Vercel project if you no longer need them.

---


## 8. Automate everything with GitHub Actions

Up to now you deployed by hand. In this section every push does the work:

```
pull request  ──►  ci.yml              run backend tests, check migrations, build the frontend
push to main  ──►  deploy-backend.yml  test → migrate Neon → deploy to App Engine → smoke test → (roll back on failure)
push to main  ──►  Vercel              frontend deploys (automatically, or from Actions: see 8.6)
```

**The key ideas**

- **No secrets in git, and no key files.** GitHub authenticates to Google Cloud with **Workload Identity Federation**: GitHub proves "I am a workflow of repository OWNER/REPO" with a short-lived token, and Google trusts that. There is no service-account JSON key to leak or rotate.
- **`app.yaml` is generated in the pipeline.** A small script fills the `env_variables` of `app.example.yaml` from GitHub secrets, so the real `app.yaml` exists only on the runner for a few minutes.
- **Migrations run before the new code goes live.** The pipeline runs `migrate` against Neon, then deploys. Write migrations that the **old** code can live with (add columns and tables; do not rename or drop things in the same release), because the old version keeps serving while the migration runs.
- **A failed smoke test rolls back.** The previous App Engine version is put back in charge of the traffic.

### 8.1 New files

```
notes-app/
├── .github/workflows/
│   ├── ci.yml
│   ├── deploy-backend.yml
│   └── deploy-frontend.yml       (optional, see 8.6)
├── scripts/
│   └── setup-github-actions.sh   (run once from your laptop)
└── backend/
    └── scripts/
        └── render_app_yaml.py
```

### `backend/scripts/render_app_yaml.py`

Builds `backend/app.yaml` from `app.example.yaml`, taking the secrets from environment variables. It stops with a clear message if one is missing, and it never prints a value.

```python
"""Write backend/app.yaml from app.example.yaml, filling env_variables from the environment.

Used by the GitHub Actions deploy workflow so secrets never live in git.
Run from anywhere: python backend/scripts/render_app_yaml.py
"""
import os
import sys
from pathlib import Path

import yaml

REQUIRED = ["SECRET_KEY", "JWT_SECRET", "ALLOWED_HOSTS", "CORS_ALLOWED_ORIGINS", "DATABASE_URL"]
OPTIONAL = {"JWT_ACCESS_MINUTES": "60"}


def main():
    backend = Path(__file__).resolve().parent.parent

    missing = [name for name in REQUIRED if not os.environ.get(name)]
    if missing:
        sys.exit("Missing environment variables: " + ", ".join(missing))

    config = yaml.safe_load((backend / "app.example.yaml").read_text())

    env = {name: os.environ[name] for name in REQUIRED}
    for name, default in OPTIONAL.items():
        env[name] = os.environ.get(name) or default
    config["env_variables"] = env

    target = backend / "app.yaml"
    target.write_text(yaml.safe_dump(config, sort_keys=False))
    print(f"Wrote {target} with {len(env)} environment variables (values not shown)")


if __name__ == "__main__":
    main()
```

### `.github/workflows/ci.yml`

Runs on every pull request and on every push to a branch other than `main` (pushes to `main` are covered by the deploy workflow). `makemigrations api --check` fails the build if you changed a model, or forgot to commit the `migrations/` folder.

```yaml
name: CI

on:
  pull_request:
  push:
    branches-ignore: [main]

permissions:
  contents: read

jobs:
  backend:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: backend
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
          cache-dependency-path: backend/requirements.txt

      - run: pip install -r requirements.txt

      # DEBUG=1 only lets Django use its built-in development secrets in CI
      - name: Migrations are committed
        run: python manage.py makemigrations api --check --dry-run
        env:
          DEBUG: "1"

      - name: Tests
        run: python manage.py test
        env:
          DEBUG: "1"

  frontend:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: frontend
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - run: npm install --no-audit --no-fund

      - name: Build
        run: npm run build
        env:
          VITE_API_URL: https://example.invalid
```

### `.github/workflows/deploy-backend.yml`

Runs on a push to `main` that touches `backend/`, and can also be started by hand (**Actions → Deploy backend → Run workflow**). It reads these names, which you create in 8.3: secrets `GCP_WORKLOAD_IDENTITY_PROVIDER`, `GCP_SERVICE_ACCOUNT`, `DJANGO_SECRET_KEY`, `JWT_SECRET`, `DATABASE_URL`, and variables `GCP_PROJECT_ID`, `APPENGINE_HOST`, `CORS_ALLOWED_ORIGINS`.

```yaml
name: Deploy backend

on:
  push:
    branches: [main]
    paths:
      - "backend/**"
      - ".github/workflows/deploy-backend.yml"
  workflow_dispatch:

# Never run two deployments at once, and never cancel one half way through
concurrency:
  group: deploy-backend
  cancel-in-progress: false

permissions:
  contents: read
  id-token: write # lets the job ask GitHub for the OIDC token used to log in to Google Cloud

jobs:
  test:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: backend
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
          cache-dependency-path: backend/requirements.txt
      - run: pip install -r requirements.txt
      - run: python manage.py makemigrations api --check --dry-run
        env:
          DEBUG: "1"
      - run: python manage.py test
        env:
          DEBUG: "1"

  deploy:
    needs: test
    runs-on: ubuntu-latest
    # Optional: in Settings -> Environments -> production you can require a human approval here
    environment: production
    env:
      APPENGINE_HOST: ${{ vars.APPENGINE_HOST }}
    steps:
      - uses: actions/checkout@v4

      - name: Log in to Google Cloud (no key file)
        uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: ${{ secrets.GCP_WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ secrets.GCP_SERVICE_ACCOUNT }}

      - uses: google-github-actions/setup-gcloud@v2
        with:
          project_id: ${{ vars.GCP_PROJECT_ID }}

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
          cache-dependency-path: backend/requirements.txt

      - name: Install dependencies
        run: pip install -r backend/requirements.txt pyyaml

      # Same values the app reads in production; GitHub hides them in the logs
      - name: Create backend/app.yaml from the secrets
        run: python backend/scripts/render_app_yaml.py
        env:
          SECRET_KEY: ${{ secrets.DJANGO_SECRET_KEY }}
          JWT_SECRET: ${{ secrets.JWT_SECRET }}
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
          ALLOWED_HOSTS: ${{ vars.APPENGINE_HOST }}
          CORS_ALLOWED_ORIGINS: ${{ vars.CORS_ALLOWED_ORIGINS }}

      # The old version keeps serving traffic while this runs, so keep migrations backwards compatible
      - name: Migrate the database (Neon)
        working-directory: backend
        run: python manage.py migrate --noinput
        env:
          SECRET_KEY: ${{ secrets.DJANGO_SECRET_KEY }}
          JWT_SECRET: ${{ secrets.JWT_SECRET }}
          DATABASE_URL: ${{ secrets.DATABASE_URL }}

      - name: Remember the version that is serving now
        run: |
          PREV=$(gcloud app versions list --service=default --filter="traffic_split>0" --format="value(version.id)" | head -n 1)
          echo "PREVIOUS_VERSION=${PREV}" >> "$GITHUB_ENV"
          echo "Currently serving: ${PREV:-none (first deploy)}"

      - name: Deploy to App Engine
        working-directory: backend
        run: |
          VERSION="gh-${GITHUB_SHA::8}"
          echo "NEW_VERSION=${VERSION}" >> "$GITHUB_ENV"
          gcloud app deploy app.yaml --version="${VERSION}" --quiet

      - name: Smoke test the live API
        run: |
          set -euo pipefail
          BASE="https://${APPENGINE_HOST}"

          echo "1. health"
          curl --fail --silent --show-error --retry 6 --retry-delay 5 --retry-all-errors "${BASE}/health/"
          echo

          echo "2. protected route refuses a request without a token"
          code=$(curl --silent --output /dev/null --write-out "%{http_code}" "${BASE}/api/notes/")
          test "${code}" = "401" || { echo "expected 401, got ${code}"; exit 1; }

          echo "3. login reaches the database (wrong password must be a clean 401, not a 500)"
          code=$(curl --silent --output /dev/null --write-out "%{http_code}" \
            -X POST "${BASE}/api/auth/login/" -H "Content-Type: application/json" \
            -d '{"username":"smoke-test-nobody","password":"not-a-real-password"}')
          test "${code}" = "401" || { echo "expected 401, got ${code}"; exit 1; }

          echo "Smoke test passed"

      # If the smoke test failed, send traffic back to the version that worked before
      - name: Roll back
        if: failure() && env.PREVIOUS_VERSION != '' && env.NEW_VERSION != ''
        run: |
          echo "Rolling back to ${PREVIOUS_VERSION}"
          gcloud app services set-traffic default --splits="${PREVIOUS_VERSION}=1" --quiet

      # Keep the 3 newest idle versions, delete the rest (a failure here must not fail the deploy)
      - name: Delete old versions
        if: success()
        continue-on-error: true
        run: |
          gcloud app versions list --service=default --filter="traffic_split=0" \
            --sort-by="~version.createTime" --format="value(version.id)" \
            | tail -n +4 \
            | xargs --no-run-if-empty gcloud app versions delete --service=default --quiet
```

### `.github/workflows/deploy-frontend.yml` (optional)

**You only need this file if you do not use Vercel's built-in Git integration** (see 8.6, which also explains how to avoid deploying twice). It builds and deploys the `frontend/` folder to Vercel with the Vercel CLI whenever `frontend/` changes on `main`.

```yaml
name: Deploy frontend

on:
  push:
    branches: [main]
    paths:
      - "frontend/**"
      - ".github/workflows/deploy-frontend.yml"
  workflow_dispatch:

concurrency:
  group: deploy-frontend
  cancel-in-progress: false

permissions:
  contents: read

env:
  VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
  VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Install the Vercel CLI
        run: npm install --global vercel@latest

      # Run from the repository root: the project's "Root Directory" setting (frontend) is applied by Vercel.
      # VITE_API_URL comes from the Vercel project's environment variables.
      - name: Pull Vercel settings
        run: vercel pull --yes --environment=production --token="${{ secrets.VERCEL_TOKEN }}"

      - name: Build
        run: vercel build --prod --token="${{ secrets.VERCEL_TOKEN }}"

      - name: Deploy
        run: vercel deploy --prebuilt --prod --token="${{ secrets.VERCEL_TOKEN }}"
```

### 8.2 One-time setup script

### `scripts/setup-github-actions.sh`

Run it **once** from your laptop. It creates a deploy-only service account in Google Cloud, sets up Workload Identity Federation limited to **your repository**, and stores the secrets and variables in GitHub with the `gh` CLI. You need `gcloud` logged in as a project owner, `gh` logged in with admin rights on the repo, and `python3`.

```bash
#!/usr/bin/env bash
# One-time setup so GitHub Actions can deploy to App Engine without a stored key.
# Needs: gcloud (project owner), gh (admin on the repo), python3.
set -euo pipefail

PROJECT_ID="${PROJECT_ID:?set PROJECT_ID, e.g. my-notes-project}"
REPO="${REPO:?set REPO as OWNER/NAME, e.g. ada/notes-app}"
APPENGINE_HOST="${APPENGINE_HOST:?set APPENGINE_HOST, e.g. my-notes-project.uc.r.appspot.com}"
VERCEL_ORIGIN="${VERCEL_ORIGIN:?set VERCEL_ORIGIN, e.g. https://notes-app-xyz.vercel.app}"

SA_NAME="github-deployer"
POOL="github"
PROVIDER="github-provider"

PROJECT_NUMBER="$(gcloud projects describe "$PROJECT_ID" --format='value(projectNumber)')"
SA_EMAIL="${SA_NAME}@${PROJECT_ID}.iam.gserviceaccount.com"
WIF_PROVIDER="projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/${POOL}/providers/${PROVIDER}"

echo "==> Enabling APIs"
gcloud services enable \
  iam.googleapis.com iamcredentials.googleapis.com sts.googleapis.com \
  cloudresourcemanager.googleapis.com appengine.googleapis.com cloudbuild.googleapis.com \
  --project "$PROJECT_ID"

echo "==> Service account ${SA_EMAIL}"
if ! gcloud iam service-accounts describe "$SA_EMAIL" --project "$PROJECT_ID" >/dev/null 2>&1; then
  gcloud iam service-accounts create "$SA_NAME" --project "$PROJECT_ID" \
    --display-name "GitHub Actions deployer"
fi

echo "==> Granting the roles needed to deploy to App Engine"
for ROLE in roles/appengine.deployer roles/appengine.serviceAdmin roles/cloudbuild.builds.editor roles/storage.objectAdmin; do
  gcloud projects add-iam-policy-binding "$PROJECT_ID" \
    --member "serviceAccount:${SA_EMAIL}" --role "$ROLE" --condition=None --quiet >/dev/null
done
# Deploying runs the app as App Engine's default service account, so the deployer must be allowed to act as it
gcloud iam service-accounts add-iam-policy-binding "${PROJECT_ID}@appspot.gserviceaccount.com" \
  --project "$PROJECT_ID" --member "serviceAccount:${SA_EMAIL}" --role roles/iam.serviceAccountUser --quiet >/dev/null

echo "==> Workload Identity Federation (only workflows of ${REPO} may use this account)"
if ! gcloud iam workload-identity-pools describe "$POOL" --location=global --project "$PROJECT_ID" >/dev/null 2>&1; then
  gcloud iam workload-identity-pools create "$POOL" --location=global --project "$PROJECT_ID" \
    --display-name "GitHub Actions"
fi
if ! gcloud iam workload-identity-pools providers describe "$PROVIDER" --location=global \
     --workload-identity-pool="$POOL" --project "$PROJECT_ID" >/dev/null 2>&1; then
  gcloud iam workload-identity-pools providers create-oidc "$PROVIDER" --location=global \
    --workload-identity-pool="$POOL" --project "$PROJECT_ID" \
    --issuer-uri="https://token.actions.githubusercontent.com" \
    --attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository" \
    --attribute-condition="assertion.repository=='${REPO}'"
fi
gcloud iam service-accounts add-iam-policy-binding "$SA_EMAIL" --project "$PROJECT_ID" \
  --member "principalSet://iam.googleapis.com/projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/${POOL}/attribute.repository/${REPO}" \
  --role roles/iam.workloadIdentityUser --quiet >/dev/null

echo "==> GitHub variables (not secret)"
gh variable set GCP_PROJECT_ID --repo "$REPO" --body "$PROJECT_ID"
gh variable set APPENGINE_HOST --repo "$REPO" --body "$APPENGINE_HOST"
gh variable set CORS_ALLOWED_ORIGINS --repo "$REPO" --body "$VERCEL_ORIGIN"

echo "==> GitHub secrets (values are piped in, never printed)"
printf %s "$WIF_PROVIDER" | gh secret set GCP_WORKLOAD_IDENTITY_PROVIDER --repo "$REPO"
printf %s "$SA_EMAIL" | gh secret set GCP_SERVICE_ACCOUNT --repo "$REPO"

# Generate the two app secrets only if they do not exist yet:
# changing JWT_SECRET logs every user out.
existing="$(gh secret list --repo "$REPO" | awk '{print $1}')"
for NAME in DJANGO_SECRET_KEY JWT_SECRET; do
  if ! grep -qx "$NAME" <<<"$existing"; then
    python3 -c "import secrets; print(secrets.token_urlsafe(50), end='')" | gh secret set "$NAME" --repo "$REPO"
    echo "    created ${NAME}"
  else
    echo "    kept existing ${NAME}"
  fi
done

if ! grep -qx "DATABASE_URL" <<<"$existing"; then
  read -r -s -p "Paste your Neon DATABASE_URL (input hidden): " DATABASE_URL
  echo
  printf %s "$DATABASE_URL" | gh secret set DATABASE_URL --repo "$REPO"
else
  echo "    kept existing DATABASE_URL"
fi

echo "Done. Push to main (or run the workflow by hand) to deploy."
```

### 8.3 Do the setup

1. Make sure the **manual** setup from section 7 already happened once: the App Engine app exists (`gcloud app create`), the Neon database exists, and the Vercel project exists. Automation replaces the repeated work, not the one-time creation.
2. Push the project to GitHub (`backend/app.yaml` must not be committed).
3. Run the script:

```bash
export PROJECT_ID=your-project-id
export REPO=your-github-username/notes-app
export APPENGINE_HOST=your-project-id.uc.r.appspot.com
export VERCEL_ORIGIN=https://notes-app-xyz.vercel.app
bash scripts/setup-github-actions.sh
```

4. In GitHub, **Settings → Secrets and variables → Actions** should now list the five secrets and three variables below. (You can also create them by hand there.)

| Kind | Name | Value |
|---|---|---|
| Secret | `GCP_WORKLOAD_IDENTITY_PROVIDER` | `projects/NUMBER/locations/global/workloadIdentityPools/github/providers/github-provider` |
| Secret | `GCP_SERVICE_ACCOUNT` | `github-deployer@PROJECT_ID.iam.gserviceaccount.com` |
| Secret | `DJANGO_SECRET_KEY` | random string |
| Secret | `JWT_SECRET` | a different random string |
| Secret | `DATABASE_URL` | your Neon connection string |
| Variable | `GCP_PROJECT_ID` | your project id |
| Variable | `APPENGINE_HOST` | `your-project-id.uc.r.appspot.com` |
| Variable | `CORS_ALLOWED_ORIGINS` | `https://notes-app-xyz.vercel.app` |

5. Optional safety gate: **Settings → Environments → New environment → `production` → Required reviewers**. The deploy job then waits for your approval after the tests pass.

### 8.4 Try it

```bash
git checkout -b try-ci
# change something small, e.g. a note title placeholder in the frontend
git commit -am "Try CI" && git push -u origin try-ci
```

Open a pull request: **CI** runs the backend and frontend jobs. Merge it into `main`: **Deploy backend** runs. In the **Actions** tab you can follow each step: test, log in, create `app.yaml`, migrate, deploy, smoke test.

### 8.5 Roll back by hand

The pipeline rolls back automatically when the smoke test fails. If you notice a problem later:

```bash
gcloud app versions list --service=default                         # find the previous good version
gcloud app services set-traffic default --splits=gh-1a2b3c4d=1     # send all traffic to it
```

Or re-run **Deploy backend** on an older commit, or revert the commit on `main`. Database migrations are not undone by a rollback, which is why they should be backwards compatible.

### 8.6 The frontend: two ways

**Option A (simplest, recommended): let Vercel do it.** Because the Vercel project is connected to your GitHub repository (step 7.5), every push to `main` is deployed automatically and every pull request gets a preview URL. Skip `deploy-frontend.yml`. Make sure `VITE_API_URL` is set in the Vercel project, once.

**Option B: deploy from GitHub Actions.** Use this if you want one place that controls the whole pipeline, or want the frontend to deploy only after the backend did. Steps:

1. In Vercel, **disconnect the Git repository** (project **Settings → Git**) or turn off automatic deployments, otherwise every push deploys twice.
2. In the Vercel project settings, set **Root Directory** to `frontend` and add `VITE_API_URL` (your `https://APPENGINE_HOST`) for the Production environment.
3. Create a Vercel access token (**Account Settings → Tokens**). Get the organisation and project ids with `cd frontend && npx vercel link` and read them from `.vercel/project.json` (`orgId` and `projectId`). Add these three as GitHub secrets: `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID`:

```bash
gh secret set VERCEL_TOKEN --repo OWNER/REPO
gh secret set VERCEL_ORG_ID --repo OWNER/REPO
gh secret set VERCEL_PROJECT_ID --repo OWNER/REPO
```

4. Keep `.github/workflows/deploy-frontend.yml`. The next push to `main` that changes `frontend/` deploys it.

### 8.7 Notes on this pipeline

- **Action versions.** The workflows use `actions/checkout@v4`, `setup-python@v5`, `setup-node@v4`, and `google-github-actions/auth@v2` and `setup-gcloud@v2`. Newer major versions may exist by the time you read this; Dependabot can keep them current with a `.github/dependabot.yml` entry for the `github-actions` ecosystem.
- **Permissions are minimal.** The service account can deploy App Engine versions and nothing else, and only workflows of your repository can use it. Review the four roles in the script before using it on a project that holds other resources.
- **Secrets are not shown in logs**, but anyone who can edit the workflow files on a branch that can run with those secrets could print them. Protect `main` (branch protection, required reviews) and use the `production` environment with required reviewers.
- **Secret Manager.** For stricter handling, keep the secrets in Google Secret Manager and read them at start-up instead of putting them in `env_variables`. That is a larger change than this guide covers.

---

## 9. Alternative: deploy the same backend on Google Cloud Run (Docker + YAML)

The Django code does not change. Instead of App Engine's `app.yaml`, you package the backend in a **Docker image**, store it in **Artifact Registry**, and describe the service in a Cloud Run **YAML** file. The service runs as your existing service account, `cloud-run-deployer@notely-517621.iam.gserviceaccount.com`, and reads its secrets from **Secret Manager**.

The values below come from your `cd.yaml` and your project: project `notely-517621`, region `us-central1`, service account `cloud-run-deployer`. Replace them if yours differ. Your existing `notely` service is untouched: this guide creates a new service called `notes-api` and a new repository called `notes-repo`.

> **About the "role" line you gave.** `shivansh-mac@Shivansh-Macs-MacBook github_action %` is a shell prompt (your Mac, in a folder called `github_action`), not an IAM role, so I did not use it as one. The roles used here are the ones listed for `cloud-run-deployer`. Everything that must run on **Linux** is built for `linux/amd64`: on your Mac with `docker build --platform linux/amd64`, and in GitHub Actions on an `ubuntu-latest` runner through Cloud Build.

| | App Engine (section 7 and 8) | Cloud Run (this section) |
|---|---|---|
| What you ship | source code + `app.yaml` | Docker image + `service.yaml` |
| Image storage | managed for you | Artifact Registry |
| Secrets | `env_variables` in a generated `app.yaml` | Secret Manager, referenced in the YAML |
| Runs as | App Engine default service account | `cloud-run-deployer` (set in the YAML) |
| Scale to zero | yes | yes |
| URL | `PROJECT.REGION.r.appspot.com` | `https://notes-api-....run.app` |

### 9.1 New files

```
notes-app/
├── .github/workflows/deploy-cloud-run.yml
├── deploy/cloudrun/service.yaml
└── backend/
    ├── Dockerfile
    └── .dockerignore
```

### `backend/Dockerfile`

Cloud Run tells the container which port to listen on through `$PORT` (8080). `gunicorn` binds to it.

```dockerfile
FROM python:3.12-slim

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Do not run as root inside the container
RUN useradd --create-home app && chown -R app /app
USER app

EXPOSE 8080

# Cloud Run sets $PORT. Listen on it, otherwise the startup check fails.
CMD ["sh", "-c", "exec gunicorn --bind 0.0.0.0:${PORT:-8080} --workers 2 --threads 4 --timeout 30 config.wsgi:application"]
```

### `backend/.dockerignore`

```text
venv/
.venv/
__pycache__/
*.pyc
db.sqlite3
.env
.git/
app.yaml
app.example.yaml
scripts/
```

### `deploy/cloudrun/service.yaml`

The Cloud Run configuration. `IMAGE_TAG` is replaced with a real tag when you deploy (a version like `v1`, or the git commit in CI). Use a **different tag for every deploy**: if the YAML is identical to what is already running, Cloud Run does not create a new revision, which is why this guide does not deploy `:latest` with a YAML file.

```yaml
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: notes-api
spec:
  template:
    metadata:
      annotations:
        autoscaling.knative.dev/minScale: "0"   # scale to zero when idle
        autoscaling.knative.dev/maxScale: "4"   # cost cap
    spec:
      # The identity the running app uses (needs Secret Manager Secret Accessor)
      serviceAccountName: cloud-run-deployer@notely-517621.iam.gserviceaccount.com
      containerConcurrency: 80
      timeoutSeconds: 60
      containers:
        - image: us-central1-docker.pkg.dev/notely-517621/notes-repo/notes-api:IMAGE_TAG
          ports:
            - containerPort: 8080 # must match what gunicorn listens on ($PORT)
          env:
            - name: JWT_ACCESS_MINUTES
              value: "60"
            # ".run.app" accepts any Cloud Run host. Tighten to your exact host once you know it.
            - name: ALLOWED_HOSTS
              value: ".run.app"
            # Your Vercel site: https://, no trailing slash (comma-separate several)
            - name: CORS_ALLOWED_ORIGINS
              value: "https://YOUR-APP.vercel.app"
            # The three secrets come from Secret Manager, never from this file
            - name: SECRET_KEY
              valueFrom:
                secretKeyRef:
                  name: notes-django-secret-key
                  key: latest
            - name: JWT_SECRET
              valueFrom:
                secretKeyRef:
                  name: notes-jwt-secret
                  key: latest
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: notes-database-url
                  key: latest
          resources:
            limits:
              cpu: "1"
              memory: 512Mi
          # A plain TCP check avoids Django's Host-header check: it only asks "is the port open?"
          startupProbe:
            tcpSocket:
              port: 8080
            periodSeconds: 3
            failureThreshold: 10
```

What the important lines do:

- `serviceAccountName` makes the running container act as `cloud-run-deployer`. Its `secretmanager.secretAccessor` role is what lets the service read the three secrets.
- `secretKeyRef` with `key: latest` injects the newest version of the secret as an environment variable when an instance starts. After you change a secret, deploy a new revision to pick it up.
- `maxScale: "4"` matches the `--max-instances=4` in your `cd.yaml`.
- The `.run.app` entry in `ALLOWED_HOSTS` is Django's suffix match (a leading dot allows the domain and its subdomains).

### 9.2 Understand the roles of `cloud-run-deployer`

You listed these roles with `gcloud projects get-iam-policy`. Here is what each is used for in this section:

| Role | Used for |
|---|---|
| `roles/run.admin` | create and update the Cloud Run service, and make it public (`allUsers` as invoker) |
| `roles/iam.serviceAccountUser` | deploy a service that **runs as** another (here: the same) service account |
| `roles/secretmanager.secretAccessor` | the running service reads the three secrets |
| `roles/cloudbuild.builds.builder`, `roles/cloudbuild.editor` | `gcloud builds submit` builds the image on Google's Linux workers |
| `roles/viewer` | read access to look at the project's resources (for example, `gcloud run services describe`) |

You are the project owner on your Mac, so you create the repository and the secrets yourself (9.3). The deployer account only deploys.

To see them again: `gcloud projects get-iam-policy notely-517621 --flatten="bindings[].members" --filter="bindings.members:serviceAccount:cloud-run-deployer@notely-517621.iam.gserviceaccount.com" --format="table(bindings.role)"`.

> **Two roles that may be missing.** Pushing an image **directly** from a runner with `docker push` needs `roles/artifactregistry.writer`, which this account does not have; that is why the pipeline in 9.7 builds with Cloud Build (like your `cd.yaml`), where the push is done by Cloud Build itself. And if `gcloud builds submit` fails with a Storage permission error, add `roles/storage.objectAdmin` to the account.

### 9.3 One-time setup (from your Mac)

Set the variables you will reuse (a terminal on your Mac, logged in with `gcloud auth login` as an owner of the project):

```bash
export PROJECT_ID=notely-517621
export REGION=us-central1
export REPO=notes-repo
export SERVICE=notes-api
export SA=cloud-run-deployer@${PROJECT_ID}.iam.gserviceaccount.com
export IMAGE=${REGION}-docker.pkg.dev/${PROJECT_ID}/${REPO}/notes-api

gcloud config set project $PROJECT_ID
gcloud services enable run.googleapis.com artifactregistry.googleapis.com \
  cloudbuild.googleapis.com secretmanager.googleapis.com
```

**Create the Artifact Registry repository** (a private Docker image store):

```bash
gcloud artifacts repositories create $REPO \
  --repository-format=docker \
  --location=$REGION \
  --description="Notes API images"

gcloud artifacts repositories list --location=$REGION
```

**Store the three secrets in Secret Manager** and let the service account read them (it already has the project-wide `secretAccessor` role, so the extra binding is optional but makes the intent explicit):

```bash
# Two random secrets
python3 -c "import secrets; print(secrets.token_urlsafe(50), end='')" | gcloud secrets create notes-django-secret-key --data-file=-
python3 -c "import secrets; print(secrets.token_urlsafe(50), end='')" | gcloud secrets create notes-jwt-secret --data-file=-

# Your Neon connection string (type or paste it, then press Ctrl+D)
gcloud secrets create notes-database-url --data-file=-

for S in notes-django-secret-key notes-jwt-secret notes-database-url; do
  gcloud secrets add-iam-policy-binding $S \
    --member="serviceAccount:${SA}" --role=roles/secretmanager.secretAccessor
done
```

Create the tables in Neon once, from your Mac, as in step 7.1 (`DEBUG=1 DATABASE_URL=... python manage.py migrate` in `backend/`). The pipeline in 9.7 does this for you afterwards on every deploy.

### 9.4 Build the image for Linux and push it

Your Mac may be Apple Silicon (ARM), but Cloud Run runs Linux on **amd64**. Always set the platform, or the service fails with `exec format error`.

```bash
cd backend

# Let Docker push to Artifact Registry
gcloud auth configure-docker ${REGION}-docker.pkg.dev

# Build for Linux/amd64 and tag the image
docker build --platform linux/amd64 -t ${IMAGE}:v1 .

# Optional: try it locally (DEBUG=1 gives it throw-away secrets, and it uses SQLite)
docker run --rm -p 8080:8080 -e DEBUG=1 ${IMAGE}:v1
# in another terminal: curl http://localhost:8080/health/

docker push ${IMAGE}:v1
gcloud artifacts docker images list ${REGION}-docker.pkg.dev/${PROJECT_ID}/${REPO}
```

If you prefer not to use Docker on your Mac at all, let Google build it on Linux: `gcloud builds submit --tag ${IMAGE}:v1 backend`.

### 9.5 Deploy with the YAML file

Put your Vercel origin into `deploy/cloudrun/service.yaml` (`CORS_ALLOWED_ORIGINS`), then:

```bash
cd ..    # back to the repository root

sed "s|IMAGE_TAG|v1|" deploy/cloudrun/service.yaml > /tmp/notes-api.rendered.yaml
gcloud run services replace /tmp/notes-api.rendered.yaml --region=$REGION

# Make it public (the app itself checks the JWT). Same as --allow-unauthenticated
gcloud run services add-iam-policy-binding $SERVICE --region=$REGION \
  --member=allUsers --role=roles/run.invoker

CLOUD_RUN_URL=$(gcloud run services describe $SERVICE --region=$REGION --format='value(status.url)')
echo $CLOUD_RUN_URL
curl $CLOUD_RUN_URL/health/                 # {"status":"ok"}
curl -i $CLOUD_RUN_URL/api/notes/           # 401: protected
```

Then repeat the `curl` register / login / notes flow from section 3 against `$CLOUD_RUN_URL`.

### 9.6 Point the frontend at Cloud Run

In Vercel, set `VITE_API_URL` to `$CLOUD_RUN_URL` (no trailing slash) and redeploy the frontend. In `service.yaml`, `CORS_ALLOWED_ORIGINS` must be exactly your Vercel production origin. After changing the YAML, deploy again with a new tag (9.5 with `v2`, or let the pipeline do it).

### 9.7 Automate it with GitHub Actions (modelled on your `cd.yaml`)

Same steps as your pipeline: log in with Workload Identity Federation, build with Cloud Build, migrate, deploy. The differences: it tests first, tags the image with the commit (not `latest`), deploys with the YAML file, makes the service public, and smoke-tests the result, rolling back if that fails.

### `.github/workflows/deploy-cloud-run.yml`

```yaml
name: Deploy backend (Cloud Run)

on:
  push:
    branches: [main]
    paths:
      - "backend/**"
      - "deploy/cloudrun/**"
      - ".github/workflows/deploy-cloud-run.yml"
  workflow_dispatch:

concurrency:
  group: deploy-cloud-run
  cancel-in-progress: false

permissions:
  contents: read
  id-token: write

env:
  PROJECT_ID: notely-517621
  REGION: us-central1
  REPOSITORY: notes-repo
  SERVICE: notes-api
  IMAGE: us-central1-docker.pkg.dev/notely-517621/notes-repo/notes-api

jobs:
  test:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: backend
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
          cache-dependency-path: backend/requirements.txt
      - run: pip install -r requirements.txt
      - run: python manage.py makemigrations api --check --dry-run
        env:
          DEBUG: "1"
      - run: python manage.py test
        env:
          DEBUG: "1"

  deploy:
    name: Deploy
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Check out code
        uses: actions/checkout@v6

      - name: Authenticate to GCP
        uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: "projects/893861634345/locations/global/workloadIdentityPools/github/providers/my-repo"
          service_account: "cloud-run-deployer@notely-517621.iam.gserviceaccount.com"

      - name: Set up gcloud
        uses: google-github-actions/setup-gcloud@v2

      # Cloud Build runs on Linux (amd64), so the image matches Cloud Run
      - name: Build and push Docker image
        run: gcloud builds submit --tag "${IMAGE}:${GITHUB_SHA}" --project "${PROJECT_ID}" backend

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
          cache-dependency-path: backend/requirements.txt

      - name: Install dependencies
        run: pip install -r backend/requirements.txt

      # DEBUG=1 only gives Django throw-away secrets for this command; the real database is DATABASE_URL.
      # The old revision keeps serving meanwhile, so keep migrations backwards compatible.
      - name: Migration
        working-directory: backend
        run: python manage.py migrate --noinput
        env:
          DEBUG: "1"
          DATABASE_URL: ${{ secrets.DATABASE_URL }}

      - name: Remember the revision that is serving now
        run: |
          PREV=$(gcloud run services describe "${SERVICE}" --region "${REGION}" --project "${PROJECT_ID}" \
            --format="value(status.traffic[0].revisionName)" 2>/dev/null || true)
          echo "PREVIOUS_REVISION=${PREV}" >> "$GITHUB_ENV"
          echo "Currently serving: ${PREV:-none (first deploy)}"

      - name: Deploy to Cloud Run
        run: |
          sed "s|IMAGE_TAG|${GITHUB_SHA}|" deploy/cloudrun/service.yaml > "${RUNNER_TEMP}/service.yaml"
          gcloud run services replace "${RUNNER_TEMP}/service.yaml" --region "${REGION}" --project "${PROJECT_ID}"
          gcloud run services add-iam-policy-binding "${SERVICE}" --region "${REGION}" --project "${PROJECT_ID}" \
            --member=allUsers --role=roles/run.invoker >/dev/null

      - name: Smoke test the live API
        run: |
          set -euo pipefail
          BASE=$(gcloud run services describe "${SERVICE}" --region "${REGION}" --project "${PROJECT_ID}" --format="value(status.url)")
          echo "Testing ${BASE}"

          echo "1. health"
          curl --fail --silent --show-error --retry 6 --retry-delay 5 --retry-all-errors "${BASE}/health/"
          echo

          echo "2. protected route refuses a request without a token"
          code=$(curl --silent --output /dev/null --write-out "%{http_code}" "${BASE}/api/notes/")
          test "${code}" = "401" || { echo "expected 401, got ${code}"; exit 1; }

          echo "3. login reaches the database (wrong password must be a clean 401, not a 500)"
          code=$(curl --silent --output /dev/null --write-out "%{http_code}" \
            -X POST "${BASE}/api/auth/login/" -H "Content-Type: application/json" \
            -d '{"username":"smoke-test-nobody","password":"not-a-real-password"}')
          test "${code}" = "401" || { echo "expected 401, got ${code}"; exit 1; }

          echo "Smoke test passed"

      - name: Roll back
        if: failure() && env.PREVIOUS_REVISION != ''
        run: |
          echo "Rolling back to ${PREVIOUS_REVISION}"
          gcloud run services update-traffic "${SERVICE}" --region "${REGION}" --project "${PROJECT_ID}" \
            --to-revisions="${PREVIOUS_REVISION}=100"
```

**Setting it up**

1. Add one GitHub secret, `DATABASE_URL` (your Neon connection string), as in your `cd.yaml`. Nothing else is needed: the three secrets the running service uses live in Secret Manager.
2. **Check the Workload Identity Federation provider.** The provider `.../providers/my-repo` was probably created with an attribute condition that only accepts your **notely** repository. If this guide's repository is a different one, the login step fails with a permission error. Fix it by adding the new repository to the provider's condition (`gcloud iam workload-identity-pools providers update-oidc my-repo --location=global --workload-identity-pool=github --attribute-condition="assertion.repository in ['OWNER/notely','OWNER/notes-app']"`) and by granting that repository the `roles/iam.workloadIdentityUser` binding on `cloud-run-deployer` (principalSet `.../attribute.repository/OWNER/notes-app`).
3. Push to `main` (or **Actions → Deploy backend (Cloud Run) → Run workflow**).

> **Do not run both pipelines.** `deploy-backend.yml` (App Engine, section 8) and `deploy-cloud-run.yml` both trigger on a push to `main` that changes `backend/`. Pick one backend host. If you move to Cloud Run, delete `deploy-backend.yml` or change its `on:` section to only `workflow_dispatch`, and point `VITE_API_URL` at the Cloud Run URL.

### 9.8 Update, roll back, clean up

- **Update:** push to `main`; the pipeline builds a new image tagged with the commit and creates a new revision.
- **Roll back by hand:** `gcloud run revisions list --service=notes-api --region=us-central1`, then `gcloud run services update-traffic notes-api --region=us-central1 --to-revisions=REVISION_NAME=100`.
- **Change a secret:** `printf %s "NEW" | gcloud secrets versions add notes-jwt-secret --data-file=-`, then deploy again so a new revision reads `latest`. Changing `JWT_SECRET` logs every user out.
- **Old images:** Artifact Registry keeps every tag. Delete ones you do not need, for example `gcloud artifacts docker images delete ${IMAGE}:v1`, or set a cleanup policy on the repository.
- **Remove everything:**

```bash
gcloud run services delete notes-api --region=us-central1
gcloud artifacts repositories delete notes-repo --location=us-central1
gcloud secrets delete notes-django-secret-key
gcloud secrets delete notes-jwt-secret
gcloud secrets delete notes-database-url
```

---

## 10. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `ImproperlyConfigured: Set the SECRET_KEY environment variable` (locally) | Run `export DEBUG=1` first. In production the variable is missing from `app.yaml`. |
| App Engine shows `502` / `500` right after deploy | Read the logs: `gcloud app logs tail -s default`. Usually a missing secret, a bad `DATABASE_URL`, or tables not created yet (run `migrate`, step 7.1). |
| `DisallowedHost` / `400 Bad Request` from the API | `ALLOWED_HOSTS` in `app.yaml` does not exactly match the host you are calling (no `https://`, no path). |
| `relation "api_note" does not exist` | You never ran `migrate` against the production database. |
| Browser console: *blocked by CORS policy* | `CORS_ALLOWED_ORIGINS` is not exactly your Vercel origin (scheme included, no trailing slash). Fix and redeploy the backend. |
| Frontend still calls `localhost:8000` | `VITE_API_URL` was missing when Vercel built the site. Add it and **redeploy** the frontend. |
| Every request is `401` right after logging in | The token is not being sent, or the backend's `JWT_SECRET` changed between deploys. Changing the secret invalidates all existing tokens; users just log in again. |
| `gcloud app deploy` says it cannot find `app.yaml` or the build fails oddly | Run it from the `backend/` folder, and check that `.gcloudignore` does not include `.gitignore` or `app.yaml`. |
| `gcloud app create` asks for billing / errors on API | Link a billing account to the project and enable `appengine.googleapis.com` and `cloudbuild.googleapis.com`. |
| First request after a pause takes several seconds | Cold start: App Engine scaled to zero and Neon's free database was suspended. Set `min_instances: 1` if you want it warm (it costs money). |
| `psycopg` install fails on deploy | Check `requirements.txt` still contains `psycopg[binary]`, not plain `psycopg`. |
| Actions: `Unable to acquire impersonated credentials` / `permission denied` at the login step | The service account, provider or repository name is wrong, or the workflow lacks `id-token: write`. Check `GCP_WORKLOAD_IDENTITY_PROVIDER` and `GCP_SERVICE_ACCOUNT`, and that the `REPO` you gave the setup script is exactly `OWNER/NAME`. |
| Actions: `gcloud app deploy` fails with a permission error | The deploy service account is missing one of the roles from `scripts/setup-github-actions.sh`, or cannot act as `PROJECT_ID@appspot.gserviceaccount.com`. Re-run the script. |
| Actions: `Missing environment variables: ...` | A GitHub secret or variable is not set (names are case-sensitive). Secrets: `DJANGO_SECRET_KEY`, `JWT_SECRET`, `DATABASE_URL`. Variables: `APPENGINE_HOST`, `CORS_ALLOWED_ORIGINS`. |
| Actions: migrate step cannot connect to the database | Wrong `DATABASE_URL` secret, or Neon is still waking up; re-run the workflow. |
| Actions: smoke test fails and the pipeline rolled back | Read the deploy step and `gcloud app logs read --service=default --limit=50`. Fix forward on `main`. |
| Cloud Run: `exec format error` in the logs | The image was built for ARM on an Apple Silicon Mac. Rebuild with `docker build --platform linux/amd64`, or use `gcloud builds submit`. |
| Cloud Run: revision fails, `container failed to start and listen on the port` | gunicorn must listen on `$PORT` (8080): keep the Dockerfile `CMD` as written, and check the logs with `gcloud run services logs read notes-api --region us-central1`. |
| Cloud Run: `Permission denied on secret` | The service account running the service cannot read the secret. Check `serviceAccountName` in `service.yaml` and the `secretmanager.secretAccessor` role, and that the secret names match. |
| Cloud Run: browser gets `403 Forbidden` from Google's front end (an HTML page, not JSON) | The service is not public. Run the `add-iam-policy-binding ... allUsers ... roles/run.invoker` command (9.5). If it is refused, an organisation policy may block public access. |
| Cloud Run: deploy says the YAML changed nothing / no new revision | The image tag did not change. Deploy a new tag (the commit SHA in the pipeline). |
| Cloud Run + Actions: `Unable to acquire impersonated credentials` | The Workload Identity provider only accepts another repository. See "Setting it up", step 2, in 9.7. |
| Vercel deploys twice for every push | You use both Vercel's Git integration and `deploy-frontend.yml`. Pick one (section 8.6). |
| Registering fails with "password is too common" | Django's password rules: at least 8 characters, not a common password, not all digits. |

## 11. What to add next

- **Refresh tokens.** Issue a short-lived access token (about 15 minutes) and a longer-lived refresh token, with a `/api/auth/refresh/` endpoint. The `type` claim in `jwt_utils.py` is already there to keep the two apart.
- **Server-side logout / revocation.** Store the `jti` of revoked tokens (a small table or Redis) and check it in `@jwt_required`.
- **Rate limiting** on `/api/auth/login/` (for example `django-axes`).
- **`HttpOnly` cookie** instead of `localStorage` for the token, which needs CSRF protection and `SameSite` settings.
- **Secrets in Secret Manager** instead of `app.yaml`: store `SECRET_KEY`, `JWT_SECRET` and `DATABASE_URL` there, give the App Engine service account access, and read them at start-up.
- **Custom domain** for the API and the frontend (App Engine and Vercel both support them), then update `ALLOWED_HOSTS` and `CORS_ALLOWED_ORIGINS`.
- **Staging environment:** a second App Engine service (or project) that the pipeline deploys to first, with the production deploy gated on approval.
- **Search, tags, pagination** for notes (`?search=`, `?page=`).