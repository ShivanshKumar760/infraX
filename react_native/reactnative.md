# Daily Developer Quote: Django DRF API on Kubernetes + React Native App on Google Play

A complete walk-through. You will build:

1. **A Django REST Framework API** (function-based `@api_view`, no authentication yet) that returns a developer quote of the day, plus random quotes.
2. **A Docker image** and deploy it to **Kubernetes on DigitalOcean (DOKS)** behind a load balancer, with HTTPS.
3. **A React Native (Expo, plain JavaScript) app** with a clean dark UI that shows the quote of the day.
4. **A release on the Google Play Store.**

> **What was tested while writing this guide.** The Django backend code below was run: all 10 tests pass, and the production-style steps (migrate, load quotes, gunicorn with 2 workers) were exercised with `curl`. The React Native files were syntax-checked, and the YAML/JSON files were parsed. **Not executed** (no Docker daemon, cloud accounts or Android device were available): `docker build`, the DigitalOcean, Cloudflare and EAS steps, and the Play Console steps. Those parts follow the vendors' documented flows as I know them; consoles change their wording often, so if a button is named differently, look for the closest one. Google's Play requirements in particular change, so re-check them in section 13.

---

## 0. Architecture and API

```
 Phone (Expo / React Native app)
        │  HTTPS  GET /api/quotes/today/?date=2026-12-19
        ▼
 Cloudflare (DNS + HTTPS)  ──►  DigitalOcean Load Balancer  ──►  Kubernetes Service
                                                                    │
                                                         2 × Pod (gunicorn + Django DRF)
                                                         SQLite file baked into the image
```

**Why SQLite baked into the image?** The quotes never change at runtime. Each image contains the quotes database, so every pod is identical, nothing needs a volume, and scaling is trivial. To add quotes you edit one JSON file, build a new image and roll it out (section 9). When you later add users or other writable data, move to PostgreSQL.

**How "quote of the day" works.** All quote ids are shuffled once with a fixed seed. The quote for a date is `shuffled_ids[date.toordinal() % number_of_quotes]`. Everyone gets the same quote on the same date, it needs no cron job or stored state, and nothing repeats until every quote has been shown once. The app sends *its own* local date (`?date=`), so the quote changes at the user's midnight, not the server's.

| Method | Path | What it returns |
|---|---|---|
| GET | `/health/` | `{"status": "ok"}` (used by Kubernetes probes) |
| GET | `/api/quotes/` | all quotes |
| GET | `/api/quotes/today/?date=YYYY-MM-DD` | `{"date": "...", "quote": {...}}` (date optional, defaults to today in UTC) |
| GET | `/api/quotes/random/?exclude=ID` | one random quote, optionally not the given id |
| GET | `/api/quotes/<id>/` | one quote, or 404 |

### Accounts and tools you need

| Need | Cost | Used for |
|---|---|---|
| Python 3.12+ and Node.js 20+ (LTS) | free | local development |
| Docker Desktop (or Docker Engine) | free | building the image |
| Docker Hub account | free | hosting the image |
| DigitalOcean account + `kubectl` (+ optional `doctl`) | paid, roughly $12 to $25 a month for a small cluster plus load balancer (check current pricing) | Kubernetes |
| A domain name | about $10 a year | HTTPS (required for the Play Store app, see section 7) |
| Cloudflare account | free | DNS and HTTPS |
| Expo account (`eas-cli`) | free tier | building the Android app bundle |
| Google Play Console account | **$25 one time** | publishing |

---

## 1. Create the Django project

```bash
mkdir quotes-backend && cd quotes-backend
python3 -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate
```

Create `requirements.txt`:

**`requirements.txt`**

```text
Django==5.2.20
djangorestframework==3.18.3
gunicorn==23.0.0
```

```bash
pip install -r requirements.txt
django-admin startproject config .
python manage.py startapp quotes
mkdir -p quotes/data quotes/management/commands
touch quotes/management/__init__.py quotes/management/commands/__init__.py
```

You now have `config/` (project settings) and `quotes/` (our app). The next steps replace or add specific files.

## 2. Settings

Replace the whole of `config/settings.py`. It reads its configuration from environment variables so the same code runs on your laptop and in the cluster, and it **refuses to start in production without a secret key**.

**`config/settings.py`**

```python
import os
from pathlib import Path

from django.core.exceptions import ImproperlyConfigured

BASE_DIR = Path(__file__).resolve().parent.parent

# ---------- Configuration comes from environment variables ----------
DEBUG = os.environ.get("DJANGO_DEBUG", "0") == "1"

SECRET_KEY = os.environ.get("DJANGO_SECRET_KEY")
if not SECRET_KEY:
    if DEBUG:
        SECRET_KEY = "dev-only-insecure-key"
    else:
        raise ImproperlyConfigured("Set the DJANGO_SECRET_KEY environment variable")

# "*" = accept any Host header. Fine for this open demo API (the load balancer and
# Cloudflare sit in front). Later, set it to your real domain, e.g. "quotes-api.example.com".
ALLOWED_HOSTS = [h.strip() for h in os.environ.get("DJANGO_ALLOWED_HOSTS", "*").split(",") if h.strip()]

# ---------- Apps ----------
INSTALLED_APPS = [
    "django.contrib.contenttypes",
    "django.contrib.auth",          # not used yet, but ready for when we add login later
    "rest_framework",
    "quotes",
]

MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django.middleware.common.CommonMiddleware",   # adds the trailing slash (/health -> /health/)
]

ROOT_URLCONF = "config.urls"
WSGI_APPLICATION = "config.wsgi.application"

# ---------- Database ----------
# The quotes are read-only data baked into the image, so a SQLite file is enough for now.
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.sqlite3",
        "NAME": BASE_DIR / "db.sqlite3",
    }
}

DEFAULT_AUTO_FIELD = "django.db.models.BigAutoField"
LANGUAGE_CODE = "en-us"
TIME_ZONE = "UTC"
USE_TZ = True

# ---------- Django REST framework ----------
REST_FRAMEWORK = {
    "DEFAULT_RENDERER_CLASSES": ["rest_framework.renderers.JSONRenderer"],   # JSON only: no HTML pages
    "DEFAULT_PARSER_CLASSES": ["rest_framework.parsers.JSONParser"],
    "DEFAULT_AUTHENTICATION_CLASSES": [],                                    # no login for now
    "DEFAULT_PERMISSION_CLASSES": ["rest_framework.permissions.AllowAny"],
    "UNAUTHENTICATED_USER": None,
}
```

Notes on what matters here:

- `DEFAULT_AUTHENTICATION_CLASSES: []` and `AllowAny` mean no login at all for now. `django.contrib.auth` stays installed so you can add login later without a rebuild of the project.
- `DEFAULT_RENDERER_CLASSES` is JSON only, so there is no browsable HTML API in production.
- `DJANGO_ALLOWED_HOSTS` defaults to `*` because Kubernetes health probes call the pod by its IP address. Once everything works, you can tighten it to your domain plus whatever your probes need.

For local work, run this once per terminal so Django accepts the missing secret key:

```bash
export DJANGO_DEBUG=1               # Windows PowerShell: $env:DJANGO_DEBUG="1"
```

## 3. Model, serializer, views, URLs

`quotes/models.py`:

**`quotes/models.py`**

```python
from django.db import models


class Quote(models.Model):
    text = models.TextField(unique=True)
    author = models.CharField(max_length=100)

    class Meta:
        ordering = ["id"]

    def __str__(self):
        return f"{self.author}: {self.text[:40]}"
```

`quotes/serializers.py`:

**`quotes/serializers.py`**

```python
from rest_framework import serializers

from .models import Quote


class QuoteSerializer(serializers.ModelSerializer):
    class Meta:
        model = Quote
        fields = ["id", "text", "author"]
```

`quotes/views.py`. Every endpoint is a plain function with `@api_view`:

**`quotes/views.py`**

```python
import random
from datetime import date, datetime, timezone

from rest_framework.decorators import api_view
from rest_framework.response import Response

from .models import Quote
from .serializers import QuoteSerializer

# A fixed seed means every server shuffles the quotes into the SAME order,
# so every pod gives the same answer for the same day.
SHUFFLE_SEED = 20260101


@api_view(["GET"])
def health(request):
    return Response({"status": "ok"})


@api_view(["GET"])
def quote_list(request):
    quotes = Quote.objects.all()
    return Response(QuoteSerializer(quotes, many=True).data)


@api_view(["GET"])
def quote_detail(request, pk):
    quote = Quote.objects.filter(pk=pk).first()
    if quote is None:
        return Response({"error": "Quote not found"}, status=404)
    return Response(QuoteSerializer(quote).data)


@api_view(["GET"])
def quote_of_the_day(request):
    """One quote per calendar day. The app sends its own local date (?date=2026-12-18)
    so the quote changes at the user's midnight; without it we use today's date in UTC."""
    raw = request.query_params.get("date")
    if raw:
        try:
            day = date.fromisoformat(raw)
        except ValueError:
            return Response({"error": "date must look like 2026-12-18"}, status=400)
    else:
        day = datetime.now(timezone.utc).date()

    ids = list(Quote.objects.order_by("id").values_list("id", flat=True))
    if not ids:
        return Response({"error": "No quotes available"}, status=503)

    random.Random(SHUFFLE_SEED).shuffle(ids)         # random-looking order, but the same every time
    quote_id = ids[day.toordinal() % len(ids)]       # one step along the list per day: no repeats until it wraps
    quote = Quote.objects.get(pk=quote_id)

    return Response({"date": day.isoformat(), "quote": QuoteSerializer(quote).data})


@api_view(["GET"])
def random_quote(request):
    """A different random quote on every call. ?exclude=ID avoids repeating the one on screen."""
    queryset = Quote.objects.all()

    exclude = request.query_params.get("exclude")
    if exclude:
        try:
            queryset = queryset.exclude(pk=int(exclude))
        except ValueError:
            return Response({"error": "exclude must be a number"}, status=400)

    quote = queryset.order_by("?").first()
    if quote is None:
        return Response({"error": "No quotes available"}, status=503)
    return Response(QuoteSerializer(quote).data)
```

`quotes/urls.py`:

**`quotes/urls.py`**

```python
from django.urls import path

from . import views

urlpatterns = [
    path("quotes/", views.quote_list),
    path("quotes/today/", views.quote_of_the_day),
    path("quotes/random/", views.random_quote),
    path("quotes/<int:pk>/", views.quote_detail),
]
```

`config/urls.py` (replace the file):

**`config/urls.py`**

```python
from django.urls import include, path

from quotes import views

urlpatterns = [
    path("health/", views.health),
    path("api/", include("quotes.urls")),
]
```

## 4. The quotes and the loader command

`quotes/data/quotes.json`. This is the single source of truth for your quotes:

**`quotes/data/quotes.json`**

```json
[
  {"text": "Premature optimization is the root of all evil.", "author": "Donald Knuth"},
  {"text": "Talk is cheap. Show me the code.", "author": "Linus Torvalds"},
  {"text": "Any fool can write code that a computer can understand. Good programmers write code that humans can understand.", "author": "Martin Fowler"},
  {"text": "Simplicity is prerequisite for reliability.", "author": "Edsger W. Dijkstra"},
  {"text": "Programs must be written for people to read, and only incidentally for machines to execute.", "author": "Harold Abelson"},
  {"text": "Everyone knows that debugging is twice as hard as writing a program in the first place. So if you're as clever as you can be when you write it, how will you ever debug it?", "author": "Brian Kernighan"},
  {"text": "The best way to predict the future is to invent it.", "author": "Alan Kay"},
  {"text": "There are only two hard things in Computer Science: cache invalidation and naming things.", "author": "Phil Karlton"},
  {"text": "Before software can be reusable it first has to be usable.", "author": "Ralph Johnson"},
  {"text": "Perfection is achieved, not when there is nothing more to add, but when there is nothing left to take away.", "author": "Antoine de Saint-Exupéry"},
  {"text": "A language that doesn't affect the way you think about programming is not worth knowing.", "author": "Alan Perlis"},
  {"text": "Make it correct, make it clear, make it concise, make it fast. In that order.", "author": "Wes Dyer"},
  {"text": "The function of good software is to make the complex appear to be simple.", "author": "Grady Booch"},
  {"text": "The only way to go fast is to go well.", "author": "Robert C. Martin"},
  {"text": "Controlling complexity is the essence of computer programming.", "author": "Brian Kernighan"},
  {"text": "Plan to throw one away; you will, anyhow.", "author": "Fred Brooks"},
  {"text": "Adding manpower to a late software project makes it later.", "author": "Fred Brooks"},
  {"text": "Good code is its own best documentation.", "author": "Steve McConnell"},
  {"text": "Don't comment bad code. Rewrite it.", "author": "Brian Kernighan and P. J. Plauger"},
  {"text": "If it hurts, do it more frequently, and bring the pain forward.", "author": "Jez Humble"},
  {"text": "The most important property of a program is whether it accomplishes the intention of its user.", "author": "C. A. R. Hoare"},
  {"text": "There are two ways of constructing a software design: one way is to make it so simple that there are obviously no deficiencies, and the other way is to make it so complicated that there are no obvious deficiencies.", "author": "C. A. R. Hoare"},
  {"text": "Software is a gas; it expands to fill its container.", "author": "Nathan Myhrvold"},
  {"text": "One of my most productive days was throwing away 1,000 lines of code.", "author": "Ken Thompson"},
  {"text": "Software is eating the world.", "author": "Marc Andreessen"},
  {"text": "Make it work, make it right, make it fast.", "author": "Kent Beck"},
  {"text": "I'm not a great programmer; I'm just a good programmer with great habits.", "author": "Kent Beck"},
  {"text": "Programming isn't about what you know; it's about what you can figure out.", "author": "Chris Pine"},
  {"text": "The only way to learn a new programming language is by writing programs in it.", "author": "Brian Kernighan and Dennis Ritchie"},
  {"text": "Code is like humor. When you have to explain it, it's bad.", "author": "Cory House"},
  {"text": "Truth can only be found in one place: the code.", "author": "Robert C. Martin"},
  {"text": "Nine people can't make a baby in a month.", "author": "Fred Brooks"},
  {"text": "Sometimes it pays to stay in bed on Monday, rather than spending the rest of the week debugging Monday's code.", "author": "Dan Salomon"},
  {"text": "Walking on water and developing software from a specification are easy if both are frozen.", "author": "Edward V. Berard"},
  {"text": "The computer programmer is a creator of universes for which he alone is responsible.", "author": "Joseph Weizenbaum"},
  {"text": "The art of programming is the art of organizing complexity.", "author": "Edsger W. Dijkstra"},
  {"text": "Debugging is like being the detective in a crime movie where you are also the murderer.", "author": "Filipe Fortes"},
  {"text": "The best code is no code at all.", "author": "Jeff Atwood"}
]
```

> Quote wording and attributions follow commonly circulated sources, and some are paraphrases or disputed. **Check each one before you publish**, and remove or correct any you cannot verify.

`quotes/management/commands/load_quotes.py` copies the JSON into the database. It is safe to run any number of times (it updates, adds and removes to match the file):

**`quotes/management/commands/load_quotes.py`**

```python
import json
from pathlib import Path

from django.core.management.base import BaseCommand

from quotes.models import Quote

DATA_FILE = Path(__file__).resolve().parent.parent.parent / "data" / "quotes.json"


class Command(BaseCommand):
    help = "Make the database match quotes/data/quotes.json (safe to run many times)"

    def handle(self, *args, **options):
        items = json.loads(DATA_FILE.read_text(encoding="utf-8"))

        created = 0
        for item in items:
            _, was_created = Quote.objects.update_or_create(
                text=item["text"], defaults={"author": item["author"]}
            )
            created += was_created

        removed, _ = Quote.objects.exclude(text__in=[i["text"] for i in items]).delete()
        self.stdout.write(self.style.SUCCESS(
            f"{len(items)} quotes in file, {created} created, {removed} removed"
        ))
```

Create the migration, apply it, and load the quotes:

```bash
python manage.py makemigrations quotes
python manage.py migrate
python manage.py load_quotes
```

Expected last line: `38 quotes in file, 38 created, 0 removed`. Commit the generated `quotes/migrations/0001_initial.py` to git, because the Docker build runs `migrate` and needs it.

## 5. Run it and try it

```bash
python manage.py runserver
```

In another terminal:

```bash
curl http://127.0.0.1:8000/health/
curl "http://127.0.0.1:8000/api/quotes/today/?date=2026-12-19"
curl http://127.0.0.1:8000/api/quotes/random/
curl "http://127.0.0.1:8000/api/quotes/random/?exclude=7"
curl -i "http://127.0.0.1:8000/api/quotes/today/?date=nope"      # 400
curl -i http://127.0.0.1:8000/api/quotes/9999/                    # 404
```

The first date example returns quote id 7 (Alan Kay) when run against the 38 quotes above, and the same date always gives the same quote.

### Tests

`quotes/tests.py` covers every endpoint, the no-repeat cycle, and the loader:

**`quotes/tests.py`**

```python
import json
from datetime import date, timedelta

from django.core.management import call_command
from django.test import TestCase
from rest_framework.test import APIClient

from .management.commands.load_quotes import DATA_FILE
from .models import Quote

TOTAL = len(json.loads(DATA_FILE.read_text(encoding="utf-8")))


class QuoteApiTests(TestCase):
    def setUp(self):
        call_command("load_quotes")
        self.client = APIClient()

    def test_health(self):
        r = self.client.get("/health/")
        self.assertEqual(r.status_code, 200)
        self.assertEqual(r.json(), {"status": "ok"})

    def test_list_returns_every_quote(self):
        r = self.client.get("/api/quotes/")
        self.assertEqual(r.status_code, 200)
        self.assertEqual(len(r.json()), TOTAL)
        self.assertEqual(set(r.json()[0]), {"id", "text", "author"})

    def test_detail_and_404(self):
        first = Quote.objects.first()
        r = self.client.get(f"/api/quotes/{first.id}/")
        self.assertEqual(r.status_code, 200)
        self.assertEqual(r.json()["text"], first.text)
        self.assertEqual(self.client.get("/api/quotes/999999/").status_code, 404)

    def test_today_is_stable_for_a_date(self):
        a = self.client.get("/api/quotes/today/?date=2026-12-18").json()
        b = self.client.get("/api/quotes/today/?date=2026-12-18").json()
        self.assertEqual(a, b)
        self.assertEqual(a["date"], "2026-12-18")

    def test_today_changes_every_day_and_cycles_through_all_quotes(self):
        start = date(2026, 12, 18)
        seen = []
        for i in range(TOTAL):
            day = start + timedelta(days=i)
            data = self.client.get(f"/api/quotes/today/?date={day.isoformat()}").json()
            seen.append(data["quote"]["id"])
        self.assertEqual(len(set(seen)), TOTAL)          # no repeats inside one full cycle
        # ...and the cycle then starts again
        again = self.client.get(f"/api/quotes/today/?date={(start + timedelta(days=TOTAL)).isoformat()}").json()
        self.assertEqual(again["quote"]["id"], seen[0])

    def test_today_without_date_uses_utc_today(self):
        r = self.client.get("/api/quotes/today/")
        self.assertEqual(r.status_code, 200)
        self.assertIn("quote", r.json())

    def test_today_rejects_a_bad_date(self):
        r = self.client.get("/api/quotes/today/?date=tomorrow")
        self.assertEqual(r.status_code, 400)
        self.assertIn("error", r.json())

    def test_random_and_exclude(self):
        self.assertEqual(self.client.get("/api/quotes/random/").status_code, 200)
        first_id = Quote.objects.first().id
        for _ in range(25):
            r = self.client.get(f"/api/quotes/random/?exclude={first_id}")
            self.assertNotEqual(r.json()["id"], first_id)
        self.assertEqual(self.client.get("/api/quotes/random/?exclude=abc").status_code, 400)

    def test_only_get_is_allowed(self):
        self.assertEqual(self.client.post("/api/quotes/today/", {}, format="json").status_code, 405)

    def test_load_quotes_is_safe_to_repeat(self):
        call_command("load_quotes")
        call_command("load_quotes")
        self.assertEqual(Quote.objects.count(), TOTAL)
```

```bash
python manage.py test
```

Expected: `Ran 10 tests ... OK`.

## 6. Docker image

`Dockerfile`. The `RUN` line builds the database into the image. The secret key given there (`build-only`) exists only for that one command and is **not** stored for runtime:

**`Dockerfile`**

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Build the database INSIDE the image: create the tables, then load the quotes.
# The key is only used for this build step; the real one is injected at run time.
RUN DJANGO_SECRET_KEY=build-only python manage.py migrate --noinput \
 && DJANGO_SECRET_KEY=build-only python manage.py load_quotes

# Run as a normal user, not root
RUN useradd -m -u 10001 appuser && chown -R appuser /app
USER 10001

EXPOSE 8000
CMD ["gunicorn", "config.wsgi:application", "--bind", "0.0.0.0:8000", "--workers", "2", "--access-logfile", "-"]
```

`.dockerignore` keeps junk and local databases out of the image:

**`.dockerignore`**

```text
venv/
__pycache__/
*.pyc
db.sqlite3
.git/
.env
k8s/
```

`.gitignore`:

**`.gitignore`**

```text
venv/
__pycache__/
*.pyc
db.sqlite3
.env
```

Build and test locally (replace `YOUR_DOCKERHUB_USER`):

```bash
docker build -t YOUR_DOCKERHUB_USER/dev-quotes-api:v1 .
docker run --rm -p 8000:8000 -e DJANGO_SECRET_KEY=local-test-key YOUR_DOCKERHUB_USER/dev-quotes-api:v1
curl http://127.0.0.1:8000/health/
```

Push it to Docker Hub:

```bash
docker login
docker push YOUR_DOCKERHUB_USER/dev-quotes-api:v1
```

The repository is public by default, which is fine here since the image contains no secrets (the secret key is supplied at runtime). If you make it private you must also give the cluster pull credentials (`kubectl create secret docker-registry ...` plus `imagePullSecrets`).

> If your computer is an Apple Silicon Mac, build for the cluster's CPU type: `docker build --platform linux/amd64 -t ... .` (DigitalOcean nodes are amd64).

---

## 7. Deploy to Kubernetes (DigitalOcean DOKS)

### 7.1 Create the cluster

1. In the DigitalOcean console choose **Kubernetes → Create Cluster**.
2. Pick the region nearest your users, keep the default Kubernetes version, and choose a small node pool (2 nodes of the cheapest Basic size is enough for this API; the default `Fixed size` pool is fine).
3. Name it `quotes-cluster` and create it. It takes a few minutes.
4. Download the **kubeconfig** from the cluster page ("Download Config File") and point `kubectl` at it:

```bash
export KUBECONFIG=$PWD/quotes-cluster-kubeconfig.yaml
kubectl get nodes
```

Both nodes should show `Ready`. **Never commit the kubeconfig to git**; it grants admin access to your cluster.

### 7.2 The manifests

Create a `k8s/` folder in the backend project.

`k8s/namespace.yaml`:

**`k8s/namespace.yaml`**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: quotes
```

`k8s/deployment.yaml`. Edit the `image:` line to your Docker Hub user. Two replicas with `maxUnavailable: 0` mean updates never take the API down, and the probes only send traffic to pods that are ready:

**`k8s/deployment.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: quotes-api
  namespace: quotes
spec:
  replicas: 2
  selector:
    matchLabels:
      app: quotes-api
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  template:
    metadata:
      labels:
        app: quotes-api
    spec:
      containers:
        - name: api
          image: YOUR_DOCKERHUB_USER/dev-quotes-api:v1
          ports:
            - containerPort: 8000
          env:
            - name: DJANGO_SECRET_KEY
              valueFrom:
                secretKeyRef:
                  name: django-secret
                  key: secret-key
          readinessProbe:
            httpGet:
              path: /health/
              port: 8000
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health/
              port: 8000
            initialDelaySeconds: 10
            periodSeconds: 10
          resources:
            requests:
              cpu: 50m
              memory: 96Mi
            limits:
              cpu: 300m
              memory: 256Mi
```

`k8s/service.yaml`. `type: LoadBalancer` makes DigitalOcean create a real load balancer with a public IP (this is what adds to your monthly bill):

**`k8s/service.yaml`**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: quotes-api
  namespace: quotes
spec:
  type: LoadBalancer
  selector:
    app: quotes-api
  ports:
    - port: 80
      targetPort: 8000
```

### 7.3 Apply

```bash
kubectl apply -f k8s/namespace.yaml

# The secret key lives in the cluster, never in git or the image
kubectl create secret generic django-secret -n quotes \
  --from-literal=secret-key="$(python3 -c 'import secrets; print(secrets.token_urlsafe(50))')"

kubectl apply -f k8s/deployment.yaml -f k8s/service.yaml
kubectl get pods -n quotes -w          # wait for 2/2 Running, then Ctrl+C
kubectl get svc -n quotes -w           # wait for an EXTERNAL-IP, then Ctrl+C
```

Test it with the external IP (over plain HTTP, only for this check):

```bash
curl http://EXTERNAL_IP/health/
curl "http://EXTERNAL_IP/api/quotes/today/?date=2026-12-19"
```

If pods are not ready: `kubectl describe pod -n quotes <pod>` and `kubectl logs -n quotes <pod>` (see the troubleshooting table in section 14).

## 8. HTTPS with your own domain (required for Play Store)

Android apps block plain `http://` calls by default, so the released app must talk to an `https://` address. A load balancer IP has no certificate, so you need a domain name.

### Option A: Cloudflare in front of the load balancer (simplest)

1. Buy a domain (any registrar) and add it to a free Cloudflare account; change the registrar's nameservers to the two Cloudflare gives you.
2. In Cloudflare **DNS**, add an **A** record: name `quotes`, content `EXTERNAL_IP`, **Proxy status: Proxied** (orange cloud).
3. In **SSL/TLS**, set the encryption mode to **Flexible**.
4. After a few minutes test: `curl https://quotes.yourdomain.com/health/`.

> **Be aware:** with *Flexible*, traffic is encrypted between the phone and Cloudflare, but travels **unencrypted** from Cloudflare to your load balancer. For a public quotes API with no logins this is an acceptable start. Before you add authentication or any private data, upgrade to end-to-end encryption (Cloudflare *Full* mode with a certificate on the load balancer, or Option B).

### Option B: a certificate on the DigitalOcean load balancer

If your domain's DNS is managed at DigitalOcean, you can create a free Let's Encrypt certificate in the DO console (**Networking → Load Balancers → Certificates** or **Settings → Security**) and tell the Service to use it with annotations on `service.yaml`, such as `service.beta.kubernetes.io/do-loadbalancer-certificate-id`, `...-tls-ports: "443"`, `...-protocol: "http"` and `...-redirect-http-to-https: "true"`, adding `443` to the Service ports. Annotation names are specific to DigitalOcean, so **copy them from DigitalOcean's current load balancer annotations documentation** rather than from this guide.

> Do not install the `ingress-nginx` controller for new projects. It was retired in March 2026 and no longer receives security fixes. If you need an Ingress later, choose a currently maintained controller or the Gateway API.

From here on this guide assumes your API is at `https://quotes.yourdomain.com`.

## 9. Adding or changing quotes later (rolling update)

1. Edit `quotes/data/quotes.json`.
2. Build and push a new tag, and roll it out:

```bash
docker build -t YOUR_DOCKERHUB_USER/dev-quotes-api:v2 .
docker push YOUR_DOCKERHUB_USER/dev-quotes-api:v2
kubectl set image deployment/quotes-api api=YOUR_DOCKERHUB_USER/dev-quotes-api:v2 -n quotes
kubectl rollout status deployment/quotes-api -n quotes
```

Pods are replaced one at a time and never all at once. To undo: `kubectl rollout undo deployment/quotes-api -n quotes`.

> **Important:** the day's quote is `ids[day % count]`. Adding quotes changes `count`, so **the quote of the day can change when you deploy a new list**. Do it at a time when that doesn't matter.

---

## 10. The React Native app (Expo, JavaScript)

### 10.1 Create the project

```bash
npx create-expo-app@latest dev-quote --template blank
cd dev-quote
npx expo install expo-linear-gradient react-native-safe-area-context
mkdir src assets
```

`--template blank` gives a JavaScript project (not TypeScript). Check that the installed Expo SDK still lists `react-native-safe-area-context` and `expo-status-bar` in `package.json`; `npx expo install` picks versions that match your SDK.

### 10.2 The files

`src/theme.js`: colours and sizes in one place:

**`src/theme.js`**

```javascript
export const colors = {
  gradientTop: "#0f172a",
  gradientMiddle: "#1e1b4b",
  gradientBottom: "#312e81",
  card: "rgba(255, 255, 255, 0.07)",
  cardBorder: "rgba(255, 255, 255, 0.14)",
  text: "#f8fafc",
  muted: "#94a3b8",
  accent: "#a78bfa",
  accentDark: "#7c3aed",
  danger: "#fca5a5",
};

export const radius = {
  card: 28,
  button: 16,
};
```

`src/api.js`: talks to the backend. The address comes from `EXPO_PUBLIC_API_URL`; the fallback `10.0.2.2` is how the Android emulator reaches your computer's `localhost`. It sends the phone's **local** date, has a 10 second timeout, and turns network failures into readable messages:

**`src/api.js`**

```javascript
// The address of the Django API. It is set per build (see section 11 / eas.json).
// 10.0.2.2 is how the Android emulator reaches the computer it runs on.
const BASE_URL = (process.env.EXPO_PUBLIC_API_URL ?? "http://10.0.2.2:8000").replace(/\/$/, "");

const pad = (n) => String(n).padStart(2, "0");

// The user's OWN calendar date as 2026-12-18, so the quote changes at their midnight.
export function localDateString(d = new Date()) {
  return `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}`;
}

async function request(path) {
  const controller = new AbortController();
  const timer = setTimeout(() => controller.abort(), 10000);

  try {
    const response = await fetch(`${BASE_URL}${path}`, { signal: controller.signal });
    if (!response.ok) {
      throw new Error(`The server answered with an error (${response.status})`);
    }
    return await response.json();
  } catch (error) {
    if (error.name === "AbortError") {
      throw new Error("The server took too long to answer.");
    }
    if (error.message === "Network request failed") {
      throw new Error("Can't reach the server. Check your internet connection.");
    }
    throw error;
  } finally {
    clearTimeout(timer);
  }
}

export async function getQuoteOfTheDay() {
  const data = await request(`/api/quotes/today/?date=${localDateString()}`);
  return { ...data.quote, date: data.date };
}

export function getRandomQuote(excludeId) {
  const query = excludeId ? `?exclude=${excludeId}` : "";
  return request(`/api/quotes/random/${query}`);
}
```

`src/QuoteCard.js`: the card, with a fade-in animation each time the quote changes:

**`src/QuoteCard.js`**

```javascript
import { useEffect, useRef } from "react";
import { Animated, StyleSheet, Text, View } from "react-native";

import { colors, radius } from "./theme";

export default function QuoteCard({ quote, label }) {
  const opacity = useRef(new Animated.Value(0)).current;
  const lift = useRef(new Animated.Value(14)).current;

  // Fade and slide the card in every time a new quote arrives
  useEffect(() => {
    opacity.setValue(0);
    lift.setValue(14);
    Animated.parallel([
      Animated.timing(opacity, { toValue: 1, duration: 450, useNativeDriver: true }),
      Animated.timing(lift, { toValue: 0, duration: 450, useNativeDriver: true }),
    ]).start();
  }, [quote.id]);

  const isLong = quote.text.length > 110;

  return (
    <Animated.View style={[styles.card, { opacity, transform: [{ translateY: lift }] }]}>
      <Text style={styles.label}>{label}</Text>
      <Text style={styles.mark}>“</Text>
      <Text style={[styles.text, isLong && styles.textLong]}>{quote.text}</Text>
      <View style={styles.divider} />
      <Text style={styles.author}>{quote.author}</Text>
    </Animated.View>
  );
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: colors.card,
    borderColor: colors.cardBorder,
    borderWidth: 1,
    borderRadius: radius.card,
    paddingHorizontal: 26,
    paddingTop: 22,
    paddingBottom: 28,
  },
  label: {
    color: colors.accent,
    fontSize: 12,
    fontWeight: "700",
    letterSpacing: 1.6,
    textTransform: "uppercase",
  },
  mark: {
    color: colors.accentDark,
    fontSize: 84,
    lineHeight: 84,
    marginTop: 6,
    marginBottom: -26,
    fontWeight: "700",
  },
  text: {
    color: colors.text,
    fontSize: 28,
    lineHeight: 38,
    fontWeight: "600",
  },
  textLong: {
    fontSize: 22,
    lineHeight: 32,
  },
  divider: {
    width: 44,
    height: 3,
    borderRadius: 2,
    backgroundColor: colors.accent,
    marginTop: 24,
    marginBottom: 14,
  },
  author: {
    color: colors.muted,
    fontSize: 16,
    fontWeight: "500",
  },
});
```

`App.js` (replace the generated file): the screen. It loads today's quote, has *Another one* (random), *Share* (the phone's share sheet), a link back to today's quote, pull-to-refresh, a loading spinner and an error screen with *Try again*:

**`App.js`**

```javascript
import { useCallback, useEffect, useState } from "react";
import {
  ActivityIndicator,
  Pressable,
  RefreshControl,
  ScrollView,
  Share,
  StyleSheet,
  Text,
  View,
} from "react-native";
import { LinearGradient } from "expo-linear-gradient";
import { StatusBar } from "expo-status-bar";
import { SafeAreaProvider, useSafeAreaInsets } from "react-native-safe-area-context";

import { getQuoteOfTheDay, getRandomQuote, localDateString } from "./src/api";
import QuoteCard from "./src/QuoteCard";
import { colors, radius } from "./src/theme";

function prettyToday() {
  try {
    return new Date().toLocaleDateString(undefined, {
      weekday: "long",
      day: "numeric",
      month: "long",
    });
  } catch {
    return localDateString();
  }
}

function AppButton({ title, onPress, variant = "primary", disabled }) {
  const primary = variant === "primary";
  return (
    <Pressable
      onPress={onPress}
      disabled={disabled}
      android_ripple={{ color: "rgba(255,255,255,0.2)" }}
      style={({ pressed }) => [
        styles.button,
        primary ? styles.buttonPrimary : styles.buttonSecondary,
        (pressed || disabled) && { opacity: 0.6 },
      ]}
    >
      <Text style={[styles.buttonText, !primary && styles.buttonTextSecondary]}>{title}</Text>
    </Pressable>
  );
}

function Screen() {
  const insets = useSafeAreaInsets();

  const [quote, setQuote] = useState(null);
  const [mode, setMode] = useState("today"); // "today" or "random"
  const [loading, setLoading] = useState(true);
  const [refreshing, setRefreshing] = useState(false);
  const [busy, setBusy] = useState(false);
  const [error, setError] = useState(null);

  const loadToday = useCallback(async () => {
    setError(null);
    try {
      setQuote(await getQuoteOfTheDay());
      setMode("today");
    } catch (e) {
      setError(e.message);
    }
  }, []);

  useEffect(() => {
    loadToday().finally(() => setLoading(false));
  }, [loadToday]);

  const onRefresh = async () => {
    setRefreshing(true);
    await loadToday();
    setRefreshing(false);
  };

  const onAnother = async () => {
    setBusy(true);
    setError(null);
    try {
      setQuote(await getRandomQuote(quote?.id));
      setMode("random");
    } catch (e) {
      setError(e.message);
    }
    setBusy(false);
  };

  const onShare = () => {
    if (!quote) return;
    Share.share({ message: `“${quote.text}”\n— ${quote.author}` });
  };

  return (
    <LinearGradient
      colors={[colors.gradientTop, colors.gradientMiddle, colors.gradientBottom]}
      style={styles.fill}
    >
      <StatusBar style="light" />
      <ScrollView
        contentContainerStyle={[
          styles.content,
          { paddingTop: insets.top + 24, paddingBottom: insets.bottom + 24 },
        ]}
        refreshControl={
          <RefreshControl refreshing={refreshing} onRefresh={onRefresh} tintColor={colors.accent} />
        }
      >
        <View style={styles.header}>
          <Text style={styles.brand}>{"</> Dev Quote"}</Text>
          <Text style={styles.date}>{prettyToday()}</Text>
        </View>

        {loading ? (
          <ActivityIndicator size="large" color={colors.accent} style={styles.loader} />
        ) : quote ? (
          <>
            <QuoteCard
              quote={quote}
              label={mode === "today" ? "Quote of the day" : "Random quote"}
            />
            <View style={styles.actions}>
              <AppButton title={busy ? "Loading..." : "Another one"} onPress={onAnother} disabled={busy} />
              <AppButton title="Share" onPress={onShare} variant="secondary" />
            </View>
            {mode === "random" && (
              <Pressable onPress={loadToday} style={styles.linkWrap}>
                <Text style={styles.link}>Back to today's quote</Text>
              </Pressable>
            )}
            {error && <Text style={styles.error}>{error}</Text>}
          </>
        ) : (
          <View style={styles.errorBox}>
            <Text style={styles.errorTitle}>Couldn't load your quote</Text>
            <Text style={styles.errorText}>{error}</Text>
            <AppButton
              title="Try again"
              onPress={async () => {
                setLoading(true);
                await loadToday();
                setLoading(false);
              }}
            />
          </View>
        )}

        <Text style={styles.footer}>Pull down to refresh</Text>
      </ScrollView>
    </LinearGradient>
  );
}

export default function App() {
  return (
    <SafeAreaProvider>
      <Screen />
    </SafeAreaProvider>
  );
}

const styles = StyleSheet.create({
  fill: { flex: 1 },
  content: {
    flexGrow: 1,
    justifyContent: "center",
    paddingHorizontal: 22,
  },
  header: { marginBottom: 28 },
  brand: { color: colors.text, fontSize: 22, fontWeight: "800", letterSpacing: 0.4 },
  date: { color: colors.muted, fontSize: 15, marginTop: 4 },
  loader: { marginVertical: 80 },
  actions: { flexDirection: "row", gap: 12, marginTop: 22 },
  button: {
    flex: 1,
    alignItems: "center",
    justifyContent: "center",
    paddingVertical: 15,
    borderRadius: radius.button,
    overflow: "hidden",
  },
  buttonPrimary: { backgroundColor: colors.accentDark },
  buttonSecondary: { borderWidth: 1, borderColor: colors.cardBorder, backgroundColor: colors.card },
  buttonText: { color: "#ffffff", fontSize: 16, fontWeight: "700" },
  buttonTextSecondary: { color: colors.text },
  linkWrap: { alignSelf: "center", marginTop: 18, padding: 6 },
  link: { color: colors.accent, fontSize: 15, fontWeight: "600" },
  error: { color: colors.danger, textAlign: "center", marginTop: 16 },
  errorBox: {
    backgroundColor: colors.card,
    borderColor: colors.cardBorder,
    borderWidth: 1,
    borderRadius: radius.card,
    padding: 24,
    gap: 12,
  },
  errorTitle: { color: colors.text, fontSize: 20, fontWeight: "700" },
  errorText: { color: colors.danger, fontSize: 15, marginBottom: 6 },
  footer: { color: colors.muted, textAlign: "center", fontSize: 12, marginTop: 36, opacity: 0.7 },
});
```

### 10.3 Run it

Start the backend on all interfaces so a phone can reach it (use the DEBUG flag for local work):

```bash
# in quotes-backend/
DJANGO_DEBUG=1 python manage.py runserver 0.0.0.0:8000
```

Then, in the app folder:

**Android emulator** (Android Studio's Device Manager):

```bash
npx expo start --android
```

The default `http://10.0.2.2:8000` works with no setup.

**Real phone with Expo Go** (install it from the Play Store, same Wi-Fi as your computer). Find your computer's LAN IP (`ipconfig` / `ifconfig`) and:

```bash
EXPO_PUBLIC_API_URL=http://192.168.1.50:8000 npx expo start
```

Scan the QR code. Plain `http` works here only because it is a development build. If the quote does not load, check that `ALLOWED_HOSTS` allows it (the default `*` does), and that your firewall allows port 8000.

**Against your deployed API:**

```bash
EXPO_PUBLIC_API_URL=https://quotes.yourdomain.com npx expo start
```

(Windows PowerShell: `$env:EXPO_PUBLIC_API_URL="https://quotes.yourdomain.com"; npx expo start`.) Expo reads `EXPO_PUBLIC_*` variables when it bundles, so **restart** `expo start` after changing one (add `--clear` if it still shows the old value).

You can also copy `.env.example` to `.env` with your URL.

---

## 11. Get the app ready for release

### 11.1 `app.json`

Replace `app.json`. Change `name` if you like, and **choose your own `android.package`** (reverse-domain style, lower case, e.g. `com.shivansh.devquote`). It is the app's permanent identity on Google Play and **cannot be changed after you publish**:

**`app.json`**

```json
{
  "expo": {
    "name": "Dev Quote",
    "slug": "dev-quote",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/icon.png",
    "userInterfaceStyle": "dark",
    "backgroundColor": "#0f172a",
    "android": {
      "package": "com.yourname.devquote",
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#0f172a"
      }
    }
  }
}
```

### 11.2 Images

Put these in `assets/`:

| File | Size | Notes |
|---|---|---|
| `icon.png` | 1024 × 1024 | the app icon, no transparency |
| `adaptive-icon.png` | 1024 × 1024 | only the logo, centred in the middle ~66%, transparent background; Android crops it into a circle or squircle |

The blank template already generates placeholder versions of both; replace them with your own design. For the Play listing you also need (made separately, not in the app): a **512 × 512** store icon, a **1024 × 500** feature graphic, and **at least 2 phone screenshots**. Take screenshots from the emulator.

### 11.3 EAS (Expo's build service)

```bash
npm install -g eas-cli
eas login
eas build:configure
```

Then replace the generated `eas.json` with this, and put **your real API address** in both `env` blocks:

**`eas.json`**

```json
{
  "cli": {
    "version": ">= 16.0.0",
    "appVersionSource": "remote"
  },
  "build": {
    "preview": {
      "distribution": "internal",
      "android": { "buildType": "apk" },
      "env": { "EXPO_PUBLIC_API_URL": "https://quotes.example.com" }
    },
    "production": {
      "autoIncrement": true,
      "android": { "buildType": "app-bundle" },
      "env": { "EXPO_PUBLIC_API_URL": "https://quotes.example.com" }
    }
  },
  "submit": {
    "production": {}
  }
}
```

- `preview` builds an **.apk** you can install directly on a phone to test the real release setup.
- `production` builds an **.aab** (Android App Bundle), the format Google Play requires.
- `autoIncrement` raises the internal version code on each production build; Google rejects an upload whose version code was already used.
- `EXPO_PUBLIC_API_URL` is baked into the app at build time, so a wrong URL means a rebuild.

## 12. Build and test the release

```bash
eas build --platform android --profile preview
```

When it finishes, EAS prints a link and a QR code for the `.apk`. Install it on your phone and check that the quote of the day loads over HTTPS. Then build the real one:

```bash
eas build --platform android --profile production
```

The first production build asks whether to generate an Android **keystore**; say yes and let EAS manage it. Download the `.aab` file from the build page when it completes.

> Expo's build system occasionally asks you to bump `eas-cli` or the SDK, and free-tier builds can queue for a while. That is normal.

---

## 13. Publish on Google Play

> Google's rules for new developer accounts, target API levels, and the Data safety form change regularly. **Treat the specifics below as a checklist to verify against the current Play Console help pages.**

### 13.1 Developer account

1. Go to <https://play.google.com/console> and sign up as a developer. Pay the one-time **$25** fee.
2. Complete **identity verification** (personal accounts need an ID document and a verified contact phone and email). This can take days, so start it early.

### 13.2 Create the app

1. **Create app**. Set name (`Dev Quote`), default language, **App** (not Game), **Free**, and accept the declarations.
2. Fill in the **Dashboard "Set up your app"** tasks (these are required before any release):
   - **Privacy policy URL**: you need a public page. A one-page policy is enough for this app. Say that the app fetches a quote from your server, collects no accounts or personal data, and that server logs may record IP addresses. Host it on GitHub Pages or any static host.
   - **App access**: "All functionality is available without special access" (no login).
   - **Ads**: No ads.
   - **Content rating**: complete the questionnaire (IARF). A quotes app with no user content is normally rated for everyone.
   - **Target audience**: choose adults (18+) to avoid the extra rules for apps aimed at children.
   - **Data safety**: answer honestly. The app itself collects no personal data and has no accounts. Your servers may log IP addresses in access logs; read each question carefully, and when in doubt declare it.
   - **Government apps / financial features / health**: No.
3. **Store listing**: short description (80 chars), full description, the 512 icon, the feature graphic and the screenshots. Choose the category (for example *Lifestyle* or *Productivity*).

### 13.3 Upload your build

You must upload the **first** build by hand in the console (the API can only be used after that).

1. **Testing → Internal testing → Create new release**. Accept Play App Signing when asked.
2. Upload the `.aab`. Give the release a name and notes ("First version").
3. **Testers**: create an email list (your own Google account), save, **Review release → Start rollout**.
4. Open the opt-in link on your phone and install through Play to confirm everything works.

### 13.4 Go to production

For **new personal developer accounts**, Google has required a **closed test** before you may apply for production, with a minimum number of testers (it was **12 testers opted in for 14 continuous days**) at the time of writing. Check the current requirement on your Dashboard, which shows exactly what is needed.

1. **Testing → Closed testing**, create a release with the same `.aab`, add at least the required number of testers' email addresses (friends, family, colleagues), and ask them to opt in and keep the app installed for the required period.
2. When the Dashboard allows it, choose **Apply for production access** and answer the questions about your testing.
3. **Production → Create new release**, select the `.aab`, review, **Start rollout to Production**.
4. Google reviews the app. The first review commonly takes a few days, sometimes longer.

Organisation accounts are not subject to the closed-testing rule.

### 13.5 Releasing new versions

```bash
eas build --platform android --profile production      # version code goes up automatically
```

Upload the new `.aab` as a new release (Testing, then Production). Over-the-air updates are a separate Expo feature (EAS Update) that you can add later; Play Store policy still applies.

Keep your **Expo SDK reasonably current**. Google raises the minimum Android target API level every year, and an outdated SDK eventually can't be published or updated.

---

## 14. Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `ImproperlyConfigured: Set the DJANGO_SECRET_KEY` | Locally run `export DJANGO_DEBUG=1`; in the cluster check the `django-secret` Secret exists in the `quotes` namespace. |
| Pod `CrashLoopBackOff` | `kubectl logs -n quotes <pod>`. Usually the secret is missing or the image tag is wrong. |
| Pod `ImagePullBackOff` | Misspelled image name or tag, or the Docker Hub repo is private. |
| Pod `exec format error` | Image built on Apple Silicon. Rebuild with `--platform linux/amd64`. |
| Pods running but not Ready | Probe failing. `kubectl describe pod` shows the probe error; check `/health/` has the trailing slash. |
| `EXTERNAL-IP` stays `<pending>` | The load balancer takes a few minutes; check the DO account has a free load balancer slot. |
| `301` on `/health` | Django wants the trailing slash: `/health/`. |
| `400 DisallowedHost` | `DJANGO_ALLOWED_HOSTS` doesn't include the host. The default `*` accepts all. |
| App says "Can't reach the server" in the emulator | The backend isn't running on `0.0.0.0:8000`, or you used `localhost` (use `10.0.2.2`). |
| App works in Expo Go but not in the release build | Release builds block `http://`. Use the HTTPS domain in `EXPO_PUBLIC_API_URL`. |
| Release app still calls the old URL | The URL is fixed at build time. Rebuild and upload a new version. |
| Cloudflare `521`/`522` | Cloudflare cannot reach the load balancer; check the A record IP, and that the Service is up (`curl http://EXTERNAL_IP/health/`). |
| Cloudflare redirect loop | Don't use *Full* mode unless the load balancer serves HTTPS; use *Flexible* for this setup. |
| Play: "version code already used" | Every upload needs a higher version code. Rebuild with `autoIncrement`. |
| Play: package name taken | Pick a different `android.package`, and rebuild. |
| Quote of the day changed after a deploy | Expected when the number of quotes changes (see section 9). |

## 15. Clean up (to stop paying)

```bash
kubectl delete namespace quotes        # removes pods, service and the DigitalOcean load balancer
```

Then destroy the cluster in the DO console (**Kubernetes → your cluster → Destroy**) and check **Networking → Load Balancers** to make sure none is left over. Delete DNS records you no longer need.

## 16. What to add next

- **Authentication.** `django.contrib.auth` is already installed. Add `djangorestframework-simplejwt` or token authentication, `@permission_classes([IsAuthenticated])` on the views that need it, and tighten `ALLOWED_HOSTS` and move HTTPS to end-to-end first.
- **PostgreSQL** (DigitalOcean Managed Database or Neon) once data becomes writable, favourites for example.
- **A daily notification** at a time the user picks (`expo-notifications`, local scheduled notification, no server needed).
- **Offline cache** of the last quote with `@react-native-async-storage/async-storage`.
- **CI/CD**: a GitHub Actions workflow that builds the image, pushes it and runs `kubectl set image` on each tag.
- **Throttling** (`DEFAULT_THROTTLE_CLASSES` in DRF) before the API gets popular.