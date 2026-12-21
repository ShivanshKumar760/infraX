# Code Duel: 1v1 Live Coding Quiz (End-to-End Guide)

Two players join a room by a 4-letter code and answer 10 random DSA / backend / frontend questions. Scores update live. Faster correct answers score more (100 + up to 50 speed bonus).

**Stack:** React (Vite) on Vercel, Django + Channels (daphne) on Google Cloud Run **or** on a DigitalOcean Kubernetes cluster, Redis for game state and WebSocket pub/sub, Docker image in Artifact Registry (Cloud Run) or Docker Hub (DOKS), and YAML as infrastructure-as-code for both targets.

```
React (Vercel) --HTTPS POST /api/rooms-->  Django (Cloud Run or DOKS, daphne :8080)
      \----WebSocket /ws/duel/CODE/----->    |- game state: Redis (one JSON blob per room)
                                             |- cross-instance pub/sub: channels_redis
```

Design notes:

- **Server-authoritative:** the correct answer is only sent at the reveal. Timer and scoring live on the server.
- **Redis does two jobs:** room state (`duel:room:CODE`) and the Channels layer that tells both players "state changed", even if they are on different instances (Cloud Run instances or Kubernetes pods).
- **No database, no DRF:** not needed. One plain Django view creates rooms.

**How this guide is organised**

| Part | What you get |
|---|---|
| 1 to 4 | The complete project: every file, in full |
| 5 | Run it locally and test it |
| 6 | How the code works (read this to understand it, not just copy it) |
| 7 | Deploy to **Google Cloud Run** (frontend on Vercel) |
| 8 | Deploy to a **DigitalOcean Kubernetes (DOKS)** cluster (frontend on Vercel) |
| 9 and 10 | Troubleshooting and known limits |

> **What was tested while writing this guide.** The backend was run end to end with the included smoke test (two simulated players play a full game over WebSockets, using fakeredis and an in-memory channel layer), and the frontend was built with `vite build`. The Django host check (a probe with a pod IP as `Host` gets `400`) and the WebSocket origin check (a missing or foreign `Origin` is refused when `ALLOWED_HOSTS` is restricted) were also confirmed, and all YAML files were parsed. The Cloud Run, DigitalOcean, Cloudflare, Vercel and Redis-provider steps were **not** executed (no cloud accounts or Docker daemon were available), so they follow each vendor's documented flow as I know it. Console wording and annotation names change, so verify them against current docs when something does not match.

---

## 1. Project structure

```
quiz-duel/
├── docker-compose.yml
├── .gitignore
├── backend/
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── manage.py
│   ├── requirements.txt
│   ├── test_smoke.py
│   ├── config/
│   │   ├── __init__.py        (empty)
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── asgi.py
│   └── game/
│       ├── __init__.py        (empty)
│       ├── routing.py
│       ├── questions.py
│       ├── store.py
│       └── consumers.py
├── deploy/
│   ├── service.yaml           (Cloud Run)
│   └── k8s/                   (DigitalOcean Kubernetes)
│       ├── namespace.yaml
│       ├── redis.yaml
│       ├── backend.yaml
│       └── service.yaml
└── frontend/
    ├── package.json
    ├── vite.config.js
    ├── index.html
    ├── .env.example
    └── src/
        ├── main.jsx
        ├── useDuel.js
        ├── App.jsx
        └── styles.css
```

Create the folders:

```bash
mkdir -p quiz-duel/backend/config quiz-duel/backend/game quiz-duel/frontend/src quiz-duel/deploy/k8s
cd quiz-duel
touch backend/config/__init__.py backend/game/__init__.py
```

---

## 2. Backend code

### `backend/requirements.txt`

```text
Django>=5.0,<6.0
channels>=4.1,<5.0
channels-redis>=4.2,<5.0
daphne>=4.1,<5.0
redis>=5.0,<7.0
django-cors-headers>=4.3,<5.0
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

### `backend/config/settings.py`

```python
import os
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent.parent


def env_list(name, default=""):
    return [v.strip() for v in os.environ.get(name, default).split(",") if v.strip()]


SECRET_KEY = os.environ.get("SECRET_KEY", "dev-insecure-change-me")
DEBUG = os.environ.get("DEBUG", "0") == "1"

# Tighten in production: "your-app.vercel.app,your-service-xxxx.run.app"
# (also used by AllowedHostsOriginValidator to vet WebSocket origins)
ALLOWED_HOSTS = env_list("ALLOWED_HOSTS", "*")

INSTALLED_APPS = ["corsheaders", "channels", "game"]

MIDDLEWARE = [
    "corsheaders.middleware.CorsMiddleware",
    "django.middleware.common.CommonMiddleware",
]

ROOT_URLCONF = "config.urls"
ASGI_APPLICATION = "config.asgi.application"

# No database: all game state lives in Redis.
DATABASES = {}
USE_TZ = True
DEFAULT_AUTO_FIELD = "django.db.models.BigAutoField"

CORS_ALLOWED_ORIGINS = env_list("CORS_ALLOWED_ORIGINS", "http://localhost:5173")

# ---- Redis: game state + channel layer pub/sub ------------------------------
REDIS_URL = os.environ.get("REDIS_URL", "redis://localhost:6379/0")

if os.environ.get("INMEMORY_CHANNELS") == "1":  # tests only
    CHANNEL_LAYERS = {"default": {"BACKEND": "channels.layers.InMemoryChannelLayer"}}
else:
    CHANNEL_LAYERS = {
        "default": {
            "BACKEND": "channels_redis.core.RedisChannelLayer",
            "CONFIG": {"hosts": [REDIS_URL]},
        }
    }

# ---- Game tuning ------------------------------------------------------------
QUESTIONS_PER_GAME = int(os.environ.get("QUESTIONS_PER_GAME", "10"))
QUESTION_SECONDS = float(os.environ.get("QUESTION_SECONDS", "20"))
REVEAL_SECONDS = float(os.environ.get("REVEAL_SECONDS", "4"))
COUNTDOWN_SECONDS = float(os.environ.get("COUNTDOWN_SECONDS", "3"))
BASE_POINTS = 100
SPEED_BONUS_MAX = 50  # extra points for answering instantly, scales down to 0
```

### `backend/config/urls.py`

```python
from django.http import JsonResponse
from django.urls import path
from django.views.decorators.csrf import csrf_exempt
from django.views.decorators.http import require_GET, require_POST

from game import store


@require_GET
def healthz(request):
    return JsonResponse({"ok": True})


@csrf_exempt
@require_POST
async def create_room(request):
    code = await store.create_room()
    return JsonResponse({"code": code}, status=201)


urlpatterns = [
    path("healthz", healthz),
    path("api/rooms", create_room),
]
```

### `backend/config/asgi.py`

```python
import os

from django.core.asgi import get_asgi_application

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")
django_asgi_app = get_asgi_application()  # must run before importing consumers

from channels.routing import ProtocolTypeRouter, URLRouter  # noqa: E402
from channels.security.websocket import AllowedHostsOriginValidator  # noqa: E402

from game.routing import websocket_urlpatterns  # noqa: E402

application = ProtocolTypeRouter(
    {
        "http": django_asgi_app,
        "websocket": AllowedHostsOriginValidator(URLRouter(websocket_urlpatterns)),
    }
)
```

### `backend/game/routing.py`

```python
from django.urls import re_path

from .consumers import DuelConsumer

websocket_urlpatterns = [
    re_path(r"^ws/duel/(?P<code>[A-Za-z0-9]{4,8})/$", DuelConsumer.as_asgi()),
]
```

### `backend/game/questions.py`

Add your own questions to `BANK` as `(category, question, correct answer, [3 wrong answers])`. Options are shuffled per game.

```python
"""Question bank. Each entry: (category, question, correct answer, [3 wrong answers]).

Options are shuffled when a game is created, and the correct index stays on the
server until the reveal phase.
"""
import random

BANK = [
    # ---- DSA ---------------------------------------------------------------
    ("DSA", "Time complexity of binary search on a sorted array of n items?",
     "O(log n)", ["O(n)", "O(n log n)", "O(1)"]),
    ("DSA", "Which data structure follows LIFO order?",
     "Stack", ["Queue", "Heap", "Hash table"]),
    ("DSA", "Average-case time to look up a key in a hash table?",
     "O(1)", ["O(log n)", "O(n)", "O(n log n)"]),
    ("DSA", "Worst-case time complexity of quicksort?",
     "O(n²)", ["O(n log n)", "O(n)", "O(log n)"]),
    ("DSA", "Breadth-first search is typically implemented with which structure?",
     "Queue", ["Stack", "Priority queue", "Binary tree"]),
    ("DSA", "Which traversal of a binary search tree visits keys in sorted order?",
     "In-order", ["Pre-order", "Post-order", "Level-order"]),
    ("DSA", "Time to extract the minimum from a binary min-heap with n items?",
     "O(log n)", ["O(1)", "O(n)", "O(n log n)"]),
    ("DSA", "Which algorithm detects a cycle in a linked list using O(1) extra space?",
     "Floyd's tortoise and hare", ["Kruskal's", "Kadane's", "Dijkstra's"]),
    ("DSA", "Dijkstra's shortest-path algorithm fails when the graph has...",
     "Negative edge weights", ["Cycles", "Disconnected nodes", "Parallel edges"]),
    ("DSA", "Worst-case time complexity of merge sort?",
     "O(n log n)", ["O(n²)", "O(n)", "O(log n)"]),
    ("DSA", "Which problem is the classic example solved with dynamic programming?",
     "Longest common subsequence", ["Binary search", "Topological sort", "Finding the median of a heap"]),
    ("DSA", "How many edges does a tree with n nodes have?",
     "n − 1", ["n", "n + 1", "2n"]),
    # ---- Backend -----------------------------------------------------------
    ("Backend", "Which HTTP status code means a resource was created?",
     "201", ["200", "204", "302"]),
    ("Backend", "Which HTTP method is NOT idempotent by specification?",
     "POST", ["GET", "PUT", "DELETE"]),
    ("Backend", "What is the main trade-off of adding a database index?",
     "Faster reads, slower writes", ["Faster writes, slower reads", "Less disk usage", "No trade-off"]),
    ("Backend", "In ACID, what does the 'I' stand for?",
     "Isolation", ["Integrity", "Idempotency", "Indexing"]),
    ("Backend", "In Redis Pub/Sub, what happens to a message published while nobody is subscribed?",
     "It is dropped", ["It is stored until someone subscribes", "It is written to disk", "Publish returns an error"]),
    ("Backend", "HTTP 401 Unauthorized most accurately means...",
     "Authentication is missing or invalid", ["The user lacks permission", "The resource doesn't exist", "The server crashed"]),
    ("Backend", "What is the 'N+1 query' problem?",
     "One query for a list, then one extra query per item", ["A query that returns N+1 rows", "N queries failing at once", "Using N indexes on one table"]),
    ("Backend", "The CAP theorem says that during a network partition you must choose between...",
     "Consistency and availability", ["Speed and cost", "Atomicity and durability", "Security and scalability"]),
    ("Backend", "The payload of a standard signed JWT is...",
     "Base64URL-encoded, not encrypted", ["AES-encrypted", "Hashed with SHA-256 only", "Stored on the server"]),
    # ---- Frontend ----------------------------------------------------------
    ("Frontend", "A React useEffect with an empty dependency array runs...",
     "Once after the first render", ["On every render", "Before the first render", "Only when state changes"]),
    ("Frontend", "What does CSS 'box-sizing: border-box' do?",
     "Width includes padding and border", ["Adds a border to every box", "Excludes padding from width", "Makes the box a flex container"]),
    ("Frontend", "In JavaScript, how does === differ from ==?",
     "=== does no type coercion", ["=== compares only references", "=== is faster only for strings", "They are identical"]),
    ("Frontend", "What is the output order?\nconsole.log('a');\nsetTimeout(() => console.log('b'), 0);\nPromise.resolve().then(() => console.log('c'));\nconsole.log('d');",
     "a d c b", ["a b c d", "a d b c", "a c d b"]),
    ("Frontend", "What does typeof null return in JavaScript?",
     "\"object\"", ["\"null\"", "\"undefined\"", "\"number\""]),
    ("Frontend", "Which component enforces the CORS policy?",
     "The browser", ["The server's firewall", "The DNS resolver", "The database driver"]),
    ("Frontend", "Why does React ask for a 'key' prop on list items?",
     "To identify which items changed between renders", ["To style items differently", "To sort the list", "To encrypt the item data"]),
    ("Frontend", "Which CSS declaration creates a flex container?",
     "display: flex", ["flex: container", "position: flex", "layout: flex"]),
    ("Frontend", "How do sessionStorage and localStorage differ?",
     "sessionStorage is cleared when the tab closes", ["localStorage is cleared on refresh", "sessionStorage is shared across all tabs", "They are identical"]),
]


def build_questions(n):
    """Pick n random questions with shuffled options. Returns server-side dicts."""
    picked = random.sample(BANK, min(n, len(BANK)))
    out = []
    for i, (cat, text, correct, wrong) in enumerate(picked):
        options = [correct] + list(wrong)
        random.shuffle(options)
        out.append(
            {
                "id": i,
                "category": cat,
                "text": text,
                "options": options,
                "answer": options.index(correct),
            }
        )
    return out
```

### `backend/game/store.py`

Game state in Redis (plain load, edit, save), the timer loop, and what each player may see. Section 6 walks through it.

```python
"""Game state lives in Redis: one JSON blob per room."""
import asyncio
import json
import secrets
import time

import redis.asyncio as aioredis
from django.conf import settings

from .questions import build_questions

ROOM_TTL = 60 * 60 * 2  # rooms expire after 2 hours
CODE_ALPHABET = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789"  # no 0/O/1/I

_client = None


def get_redis():
    global _client
    if _client is None:
        _client = aioredis.from_url(settings.REDIS_URL, decode_responses=True)
    return _client


def room_key(code):
    return f"duel:room:{code}"


# --------------------------------------------------------------------------- #
# Reading and writing a room
# --------------------------------------------------------------------------- #
async def create_room():
    r = get_redis()
    for _ in range(10):
        code = "".join(secrets.choice(CODE_ALPHABET) for _ in range(4))
        state = {
            "code": code,
            "status": "waiting",  # waiting | playing | finished
            "phase": "lobby",     # lobby | countdown | question | reveal | done
            "players": {},        # pid -> {"name", "score", "connected"}
            "order": [],          # pids in join order
            "questions": [],
            "idx": -1,            # index of the current question
            "phase_started": 0,
            "phase_ends": 0,
            "answers": {},        # pid -> {"choice", "points"} for the current question
            "history": [],
        }
        if await r.set(room_key(code), json.dumps(state), ex=ROOM_TTL, nx=True):
            return code
    raise RuntimeError("could not allocate a room code")


async def load(code):
    """Read a room from Redis as a dict (or None if it doesn't exist)."""
    raw = await get_redis().get(room_key(code))
    return json.loads(raw) if raw else None


async def save(code, s):
    """Write the dict back to Redis."""
    await get_redis().set(room_key(code), json.dumps(s), ex=ROOM_TTL)


# --------------------------------------------------------------------------- #
# Player actions. Each returns a short string saying what happened.
# --------------------------------------------------------------------------- #
async def join(code, pid, name):
    s = await load(code)
    if s is None:
        return "no_room"

    if pid in s["players"]:  # reconnecting
        s["players"][pid]["connected"] = True
        await save(code, s)
        return "ok"

    if len(s["order"]) >= 2:
        return "full"

    if any(p["name"] == name for p in s["players"].values()):
        name += " 2"
    s["players"][pid] = {"name": name, "score": 0, "connected": True}
    s["order"].append(pid)

    started = len(s["order"]) == 2  # second player arrived: start the game
    if started:
        now = time.time()
        s.update(
            status="playing",
            phase="countdown",
            questions=build_questions(settings.QUESTIONS_PER_GAME),
            phase_started=now,
            phase_ends=now + settings.COUNTDOWN_SECONDS,
        )

    await save(code, s)
    return "started" if started else "ok"


async def set_connected(code, pid, connected):
    s = await load(code)
    if s and pid in s["players"]:
        s["players"][pid]["connected"] = connected
        await save(code, s)


async def submit_answer(code, pid, choice):
    s = await load(code)
    if s is None or s["status"] != "playing" or s["phase"] != "question":
        return "not_open"
    if pid not in s["players"] or pid in s["answers"]:
        return "ignored"  # not a player, or already answered

    q = s["questions"][s["idx"]]
    # bool is a subclass of int in Python, so reject it explicitly
    if isinstance(choice, bool) or not isinstance(choice, int) or not 0 <= choice < len(q["options"]):
        return "bad_choice"

    now = time.time()
    if now > s["phase_ends"]:
        return "too_late"

    points = 0
    if choice == q["answer"]:
        fraction_left = (s["phase_ends"] - now) / (s["phase_ends"] - s["phase_started"])
        points = settings.BASE_POINTS + round(settings.SPEED_BONUS_MAX * fraction_left)

    s["answers"][pid] = {"choice": choice, "points": points}
    await save(code, s)
    return "ok"


# --------------------------------------------------------------------------- #
# Game phases: small functions that edit the state dict `s`
# --------------------------------------------------------------------------- #
def start_question(s, i):
    now = time.time()
    s.update(idx=i, phase="question", answers={},
             phase_started=now, phase_ends=now + settings.QUESTION_SECONDS)


def reveal(s):
    q = s["questions"][s["idx"]]
    for pid, a in s["answers"].items():
        s["players"][pid]["score"] += a["points"]
    s["history"].append({
        "text": q["text"],
        "correct": {p: s["answers"].get(p, {}).get("choice") == q["answer"] for p in s["order"]},
    })
    now = time.time()
    s.update(phase="reveal", phase_started=now, phase_ends=now + settings.REVEAL_SECONDS)


def finish(s):
    now = time.time()
    s.update(status="finished", phase="done", phase_started=now, phase_ends=now)


async def wait_for_answers(code):
    """Return when both players answered or the question timer ran out."""
    while True:
        await asyncio.sleep(0.25)
        s = await load(code)
        if s is None or len(s["answers"]) >= 2 or time.time() >= s["phase_ends"]:
            return


async def run_game(code, notify):
    """Background loop: countdown, then question -> reveal for every question."""
    await asyncio.sleep(settings.COUNTDOWN_SECONDS)
    total = len((await load(code))["questions"])

    for i in range(total):
        s = await load(code)
        start_question(s, i)
        await save(code, s)
        await notify(code)

        await wait_for_answers(code)

        s = await load(code)
        reveal(s)
        await save(code, s)
        await notify(code)
        await asyncio.sleep(settings.REVEAL_SECONDS)

    s = await load(code)
    finish(s)
    await save(code, s)
    await notify(code)


# --------------------------------------------------------------------------- #
# What each player is allowed to see
# --------------------------------------------------------------------------- #
def view_for(s, pid):
    phase = s["phase"]
    revealing = phase == "reveal"

    question = None
    if phase in ("question", "reveal"):
        q = s["questions"][s["idx"]]
        question = {
            "index": s["idx"],
            "total": len(s["questions"]),
            "category": q["category"],
            "text": q["text"],
            "options": q["options"],
        }
        if revealing:  # the correct answer is never sent before the reveal
            question["answer"] = q["answer"]

    players = []
    for p in s["order"]:
        info = s["players"][p]
        a = s["answers"].get(p)
        players.append({
            "id": p,
            "name": info["name"],
            "score": info["score"],
            "connected": info["connected"],
            "you": p == pid,
            "answered": a is not None and phase in ("question", "reveal"),
            # you see your own pick right away; the opponent's only at the reveal
            "choice": a["choice"] if a and (p == pid or revealing) else None,
            "points": a["points"] if a and revealing else None,
        })

    winner = None
    if s["status"] == "finished":
        first, second = (s["players"][p]["score"] for p in s["order"])
        winner = "draw" if first == second else s["order"][0 if first > second else 1]

    now = time.time()
    return {
        "code": s["code"],
        "status": s["status"],
        "phase": phase,
        "you": pid,
        "players": players,
        "question": question,
        "remaining_ms": max(0, int((s["phase_ends"] - now) * 1000)),
        "limit_ms": max(1, int((s["phase_ends"] - s["phase_started"]) * 1000)),
        "winner": winner,
        "history": s["history"] if s["status"] == "finished" else None,
    }
```

### `backend/game/consumers.py`

```python
import asyncio
import json
import logging
from urllib.parse import parse_qs

from channels.generic.websocket import AsyncWebsocketConsumer
from channels.layers import get_channel_layer

from . import store

log = logging.getLogger(__name__)
_game_tasks = set()  # keep strong refs so background tasks aren't garbage collected


def group_name(code):
    return f"duel_{code}"


async def notify(code):
    """Tell every consumer in the room (on any instance, via Redis) to push fresh state."""
    await get_channel_layer().group_send(group_name(code), {"type": "state.changed"})


def start_game(code):
    """Run the timer loop in the background. `notify` is handed to store.run_game."""
    task = asyncio.create_task(store.run_game(code, notify))
    _game_tasks.add(task)

    def done(t):
        _game_tasks.discard(t)
        if not t.cancelled() and t.exception():
            log.error("game loop for %s crashed", code, exc_info=t.exception())

    task.add_done_callback(done)


class DuelConsumer(AsyncWebsocketConsumer):
    async def connect(self):
        self.code = self.scope["url_route"]["kwargs"]["code"].upper()
        self.group = group_name(self.code)
        self.joined = False

        qs = parse_qs(self.scope["query_string"].decode())
        self.pid = (qs.get("pid") or [""])[0][:64]
        self.name = ((qs.get("name") or ["Player"])[0].strip()[:20]) or "Player"

        await self.accept()  # accept first so we can still send an error message
        if not self.pid:
            await self._fail("bad_request", 4400)
            return

        result = await store.join(self.code, self.pid, self.name)
        if result == "no_room":
            await self._fail("no_room", 4404)
            return
        if result == "full":
            await self._fail("full", 4409)
            return

        self.joined = True
        await self.channel_layer.group_add(self.group, self.channel_name)
        if result == "started":  # second player arrived: launch the timer loop
            start_game(self.code)
        await notify(self.code)

    async def _fail(self, reason, code):
        await self.send(text_data=json.dumps({"type": "error", "reason": reason}))
        await self.close(code=code)

    async def disconnect(self, close_code):
        if not self.joined:
            return
        await self.channel_layer.group_discard(self.group, self.channel_name)
        await store.set_connected(self.code, self.pid, False)
        await notify(self.code)

    async def receive(self, text_data=None, bytes_data=None):
        try:
            data = json.loads(text_data or "")
        except ValueError:
            return
        kind = data.get("type")
        if kind == "ping":
            await self.send(text_data=json.dumps({"type": "pong"}))
        elif kind == "answer":
            if await store.submit_answer(self.code, self.pid, data.get("choice")) == "ok":
                await notify(self.code)

    async def state_changed(self, event):
        """Runs for every consumer in the group when notify() is called."""
        state = await store.load(self.code)
        if state is None:
            return
        await self.send(
            text_data=json.dumps({"type": "state", "state": store.view_for(state, self.pid)})
        )
```

### `backend/Dockerfile`

The container must listen on `$PORT` (Cloud Run sets it to 8080; on Kubernetes we set the same port ourselves). If it listens on a different port, the startup probe fails and the revision or pod never becomes healthy.

```dockerfile
FROM python:3.12-slim

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .

RUN useradd --create-home app && chown -R app /app
USER app

# Cloud Run injects $PORT (8080). Listen on it, otherwise the startup probe fails.
CMD ["sh", "-c", "daphne -b 0.0.0.0 -p ${PORT:-8080} config.asgi:application"]
```

### `backend/.dockerignore`

```text
__pycache__/
*.pyc
.env
.venv/
test_smoke.py
```

### `backend/test_smoke.py` (optional)

Plays a full 2-player game over WebSockets using fakeredis (no Redis server needed). Run with `pip install fakeredis && python test_smoke.py`.

```python
"""End-to-end smoke test: two simulated players play a full game.

Run:  cd backend && python test_smoke.py
Uses fakeredis + in-memory channel layer, so no Redis server is needed.
"""
import asyncio
import json
import os

os.environ["INMEMORY_CHANNELS"] = "1"
os.environ["QUESTIONS_PER_GAME"] = "3"
os.environ["QUESTION_SECONDS"] = "2"
os.environ["REVEAL_SECONDS"] = "0.3"
os.environ["COUNTDOWN_SECONDS"] = "0.3"
os.environ["DJANGO_SETTINGS_MODULE"] = "config.settings"

import fakeredis.aioredis  # noqa: E402

from channels.testing import WebsocketCommunicator  # noqa: E402

from config.asgi import application  # noqa: E402
from game import store  # noqa: E402


async def drain(comm, until, timeout=6):
    """Read messages until predicate(state) is true; returns (state, all_states)."""
    seen = []
    end = asyncio.get_event_loop().time() + timeout
    while True:
        left = end - asyncio.get_event_loop().time()
        assert left > 0, f"timed out; last state: {seen[-1] if seen else None}"
        msg = json.loads(await asyncio.wait_for(comm.receive_from(timeout=left), left))
        if msg["type"] != "state":
            continue
        seen.append(msg["state"])
        if until(msg["state"]):
            return msg["state"], seen


async def main():
    store._client = fakeredis.aioredis.FakeRedis(decode_responses=True)

    code = await store.create_room()
    print("room", code)

    a = WebsocketCommunicator(application, f"/ws/duel/{code}/?pid=alice&name=Alice")
    b = WebsocketCommunicator(application, f"/ws/duel/{code}/?pid=bob&name=Bob")
    c = WebsocketCommunicator(application, f"/ws/duel/{code}/?pid=eve&name=Eve")
    assert (await a.connect())[0]

    s, _ = await drain(a, lambda s: s["status"] == "waiting")
    assert len(s["players"]) == 1
    print("alice waiting OK")

    assert (await b.connect())[0]
    # third player must be rejected
    ok, _ = await c.connect()
    err = json.loads(await c.receive_from())
    assert err == {"type": "error", "reason": "full"}, err
    print("third player rejected OK")

    # unknown room
    d = WebsocketCommunicator(application, "/ws/duel/ZZZZ/?pid=x&name=X")
    await d.connect()
    assert json.loads(await d.receive_from())["reason"] == "no_room"
    print("unknown room rejected OK")

    # game starts
    await drain(a, lambda s: s["phase"] == "countdown")
    print("countdown OK")

    total_alice = total_bob = 0
    for qi in range(3):
        sa, seen = await drain(a, lambda s: s["phase"] == "question" and s["question"]["index"] == qi)
        sb, _ = await drain(b, lambda s: s["phase"] == "question" and s["question"]["index"] == qi)
        assert "answer" not in sa["question"], "correct answer leaked before reveal!"

        # Peek at the truth server-side to drive both players.
        truth = (await store.load(code))["questions"][qi]["answer"]
        wrong = (truth + 1) % 4

        await a.send_to(text_data=json.dumps({"type": "answer", "choice": truth}))
        # Bob should see Alice answered, but not WHAT she answered
        sb2, _ = await drain(b, lambda s: any(p["answered"] and not p["you"] for p in s["players"]))
        opp = [p for p in sb2["players"] if not p["you"]][0]
        assert opp["choice"] is None and opp["points"] is None, "opponent choice leaked"

        if qi < 2:
            await b.send_to(text_data=json.dumps({"type": "answer", "choice": wrong}))
            # double answer must be ignored
            await b.send_to(text_data=json.dumps({"type": "answer", "choice": truth}))
        # on the last question Bob never answers -> deadline path

        ra, _ = await drain(a, lambda s: s["phase"] == "reveal", timeout=6)
        assert ra["question"]["answer"] == truth
        me = [p for p in ra["players"] if p["you"]][0]
        assert 100 <= me["points"] <= 150, me
        bob = [p for p in ra["players"] if not p["you"]][0]
        assert not bob["points"]  # wrong answer -> 0, no answer -> None
        if qi < 2:
            assert bob["choice"] == wrong
        else:
            assert bob["answered"] is False  # deadline path: never answered
        total_alice += me["points"]
        print(f"q{qi+1}: alice +{me['points']}, bob +{bob['points']}")

    fa, _ = await drain(a, lambda s: s["status"] == "finished")
    assert fa["winner"] == "alice"
    scores = {p["name"]: p["score"] for p in fa["players"]}
    assert scores["Alice"] == total_alice and scores["Bob"] == 0, scores
    assert len(fa["history"]) == 3
    print("final", scores, "winner", fa["winner"])

    # reconnect keeps identity
    a2 = WebsocketCommunicator(application, f"/ws/duel/{code}/?pid=alice&name=Alice")
    assert (await a2.connect())[0]
    s, _ = await drain(a2, lambda s: s["status"] == "finished")
    assert s["you"] == "alice"
    print("reconnect OK")

    for comm in (a, b, a2):
        await comm.disconnect()
    print("ALL OK")


asyncio.run(main())
```

---

## 3. Frontend code

### `frontend/package.json`

```json
{
  "name": "quiz-duel-frontend",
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
    <title>Code Duel</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

### `frontend/.env.example`

```bash
# Base URL of the backend (http for local, https for deployed).
# The WebSocket URL is derived from it (http -> ws, https -> wss).
VITE_API_URL=http://localhost:8080
```

### `frontend/src/main.jsx`

```jsx
import React from "react";
import { createRoot } from "react-dom/client";
import App from "./App.jsx";
import "./styles.css";

createRoot(document.getElementById("root")).render(<App />);
```

### `frontend/src/useDuel.js`

WebSocket hook with auto-reconnect (needed because Cloud Run cuts each connection at the request timeout, and any proxy or rolling update can drop a socket).

```js
import { useCallback, useEffect, useRef, useState } from "react";

export const API_URL = (import.meta.env.VITE_API_URL || "http://localhost:8080").replace(/\/$/, "");
const WS_URL = API_URL.replace(/^http/, "ws");

// Stable anonymous identity, so a refresh or a reconnect rejoins the same seat.
export function getPid() {
  let pid = localStorage.getItem("duel_pid");
  if (!pid) {
    pid = crypto.randomUUID();
    localStorage.setItem("duel_pid", pid);
  }
  return pid;
}

export async function createRoom() {
  const res = await fetch(`${API_URL}/api/rooms`, { method: "POST" });
  if (!res.ok) throw new Error("Could not create a room");
  return (await res.json()).code;
}

// Close codes the server uses to say "don't retry".
const FATAL = new Set([4400, 4404, 4409]);

export function useDuel(code, name) {
  const [state, setState] = useState(null);
  const [conn, setConn] = useState("connecting"); // connecting | open | reconnecting | closed
  const [error, setError] = useState(null);
  const wsRef = useRef(null);

  useEffect(() => {
    if (!code) return undefined;
    let stopped = false;
    let attempt = 0;
    let retryTimer;
    let pingTimer;

    const connect = () => {
      const url = `${WS_URL}/ws/duel/${code}/?pid=${encodeURIComponent(getPid())}&name=${encodeURIComponent(name)}`;
      const ws = new WebSocket(url);
      wsRef.current = ws;

      ws.onopen = () => {
        attempt = 0;
        setConn("open");
        // Keeps idle proxies from closing the socket.
        pingTimer = setInterval(() => {
          if (ws.readyState === WebSocket.OPEN) ws.send(JSON.stringify({ type: "ping" }));
        }, 25000);
      };

      ws.onmessage = (e) => {
        const msg = JSON.parse(e.data);
        if (msg.type === "state") setState(msg.state);
        else if (msg.type === "error") setError(msg.reason);
      };

      ws.onclose = (e) => {
        clearInterval(pingTimer);
        if (stopped) return;
        if (FATAL.has(e.code)) {
          setConn("closed");
          return;
        }
        // Cloud Run cuts long requests at the timeout; reconnect with backoff.
        setConn("reconnecting");
        attempt += 1;
        retryTimer = setTimeout(connect, Math.min(5000, 400 * 2 ** attempt));
      };
    };

    connect();
    return () => {
      stopped = true;
      clearTimeout(retryTimer);
      clearInterval(pingTimer);
      wsRef.current?.close();
    };
  }, [code, name]);

  const answer = useCallback((choice) => {
    const ws = wsRef.current;
    if (ws && ws.readyState === WebSocket.OPEN) {
      ws.send(JSON.stringify({ type: "answer", choice }));
    }
  }, []);

  return { state, conn, error, answer };
}
```

### `frontend/src/App.jsx`

```jsx
import { useEffect, useState } from "react";
import { createRoom, useDuel } from "./useDuel.js";

const LETTERS = ["A", "B", "C", "D"];

function roomFromUrl() {
  return (new URLSearchParams(window.location.search).get("room") || "").toUpperCase();
}

function setRoomInUrl(code) {
  const url = new URL(window.location.href);
  if (code) url.searchParams.set("room", code);
  else url.searchParams.delete("room");
  window.history.replaceState({}, "", url);
}

export default function App() {
  const [room, setRoom] = useState(roomFromUrl());
  const [name, setName] = useState(localStorage.getItem("duel_name") || "");
  const [joined, setJoined] = useState(false);

  const enter = (code) => {
    localStorage.setItem("duel_name", name.trim());
    setRoomInUrl(code);
    setRoom(code);
    setJoined(true);
  };

  const leave = () => {
    setRoomInUrl("");
    setRoom("");
    setJoined(false);
  };

  return (
    <main className="app">
      <header className="brand">
        <span className="logo">{"</>"}</span> Code Duel
      </header>
      {joined && room ? (
        <Game code={room} name={name.trim() || "Player"} onLeave={leave} />
      ) : (
        <Home name={name} setName={setName} initialRoom={room} onEnter={enter} />
      )}
    </main>
  );
}

function Home({ name, setName, initialRoom, onEnter }) {
  const [code, setCode] = useState(initialRoom);
  const [busy, setBusy] = useState(false);
  const [err, setErr] = useState("");
  const ready = name.trim().length > 0;

  const create = async () => {
    setBusy(true);
    setErr("");
    try {
      onEnter(await createRoom());
    } catch (e) {
      setErr(e.message);
      setBusy(false);
    }
  };

  return (
    <section className="card stack">
      <h1>1v1 coding quiz</h1>
      <p className="muted">DSA, backend and frontend questions. Faster correct answers score more.</p>

      <label>
        Your name
        <input value={name} maxLength={20} placeholder="e.g. Ada" onChange={(e) => setName(e.target.value)} />
      </label>

      <button className="primary" disabled={!ready || busy} onClick={create}>
        {busy ? "Creating…" : "Create a room"}
      </button>

      <div className="divider">or join a friend</div>

      <div className="row">
        <input
          className="code-input"
          value={code}
          maxLength={4}
          placeholder="CODE"
          onChange={(e) => setCode(e.target.value.toUpperCase())}
        />
        <button disabled={!ready || code.length !== 4} onClick={() => onEnter(code)}>
          Join
        </button>
      </div>
      {err && <p className="error">{err}</p>}
    </section>
  );
}

function useCountdown(state) {
  const [left, setLeft] = useState(0);
  useEffect(() => {
    if (!state) return undefined;
    const end = Date.now() + state.remaining_ms;
    const tick = () => setLeft(Math.max(0, end - Date.now()));
    tick();
    const id = setInterval(tick, 100);
    return () => clearInterval(id);
  }, [state]);
  return left;
}

const ERRORS = {
  no_room: "That room doesn't exist (or it expired).",
  full: "That room already has two players.",
  bad_request: "Something went wrong joining the room.",
};

function Game({ code, name, onLeave }) {
  const { state, conn, error, answer } = useDuel(code, name);
  const left = useCountdown(state);

  if (conn === "closed") {
    return (
      <section className="card stack">
        <h1>Can't join</h1>
        <p className="error">{ERRORS[error] || "The connection was closed."}</p>
        <button onClick={onLeave}>Back</button>
      </section>
    );
  }

  if (!state) {
    return (
      <section className="card stack">
        <p className="muted">Connecting…</p>
      </section>
    );
  }

  const me = state.players.find((p) => p.you);
  const opp = state.players.find((p) => !p.you);

  return (
    <>
      {conn === "reconnecting" && <div className="banner">Connection lost. Reconnecting…</div>}

      {state.status !== "waiting" && <Scoreboard me={me} opp={opp} phase={state.phase} />}

      {state.status === "waiting" && <Waiting code={code} />}
      {state.phase === "countdown" && (
        <section className="card center stack">
          <p className="muted">Get ready</p>
          <div className="big">{Math.max(1, Math.ceil(left / 1000))}</div>
          <p>{me.name} vs {opp.name}</p>
        </section>
      )}
      {(state.phase === "question" || state.phase === "reveal") && (
        <Question state={state} me={me} opp={opp} left={left} onAnswer={answer} />
      )}
      {state.status === "finished" && <Results state={state} me={me} opp={opp} onLeave={onLeave} />}
    </>
  );
}

function Waiting({ code }) {
  const link = `${window.location.origin}${window.location.pathname}?room=${code}`;
  const [copied, setCopied] = useState(false);
  const copy = async () => {
    try {
      await navigator.clipboard.writeText(link);
      setCopied(true);
      setTimeout(() => setCopied(false), 1500);
    } catch {
      /* clipboard may be blocked; the link is visible anyway */
    }
  };
  return (
    <section className="card center stack">
      <p className="muted">Share this code with your opponent</p>
      <div className="room-code">{code}</div>
      <button onClick={copy}>{copied ? "Copied!" : "Copy invite link"}</button>
      <p className="muted pulse">Waiting for opponent…</p>
    </section>
  );
}

function Scoreboard({ me, opp, phase }) {
  const chip = (p) => (
    <div className={`player ${p.you ? "you" : ""}`}>
      <div className="pname">
        {p.name}
        {p.you ? " (you)" : ""}
        {!p.connected && <span className="away"> · away</span>}
      </div>
      <div className="pscore">{p.score}</div>
      {phase === "question" && (
        <div className={`status ${p.answered ? "done" : ""}`}>{p.answered ? "Answered ✓" : "Thinking…"}</div>
      )}
      {phase === "reveal" && (
        <div className={`status ${p.points ? "good" : "bad"}`}>{p.points ? `+${p.points}` : p.answered ? "Wrong" : "No answer"}</div>
      )}
    </div>
  );
  return (
    <section className="scoreboard">
      {chip(me)}
      <div className="vs">VS</div>
      {chip(opp)}
    </section>
  );
}

function Question({ state, me, opp, left, onAnswer }) {
  const q = state.question;
  const reveal = state.phase === "reveal";
  const locked = reveal || me.choice !== null;
  const pct = Math.max(0, Math.min(100, (left / state.limit_ms) * 100));

  const cls = (i) => {
    const c = ["option"];
    if (reveal) {
      if (i === q.answer) c.push("correct");
      else if (i === me.choice) c.push("wrong");
      if (i === opp.choice) c.push("opp");
    } else if (i === me.choice) {
      c.push("picked");
    }
    return c.join(" ");
  };

  return (
    <section className="card stack">
      <div className="qmeta">
        <span className="pill">{q.category}</span>
        <span className="muted">
          Question {q.index + 1} / {q.total}
        </span>
      </div>
      {!reveal && (
        <div className="timer">
          <div className="bar" style={{ width: `${pct}%` }} />
          <span>{Math.ceil(left / 1000)}s</span>
        </div>
      )}
      <h2 className="qtext">{q.text}</h2>
      <div className="options">
        {q.options.map((opt, i) => (
          <button key={i} className={cls(i)} disabled={locked} onClick={() => onAnswer(i)}>
            <span className="letter">{LETTERS[i]}</span>
            <span>{opt}</span>
            {reveal && i === opp.choice && <span className="tag">{opp.name}</span>}
          </button>
        ))}
      </div>
      {reveal && <p className="muted center">Next question coming up…</p>}
    </section>
  );
}

function Results({ state, me, opp, onLeave }) {
  const won = state.winner === me.id;
  const draw = state.winner === "draw";
  return (
    <section className="card stack center">
      <div className="big">{draw ? "🤝" : won ? "🏆" : "💪"}</div>
      <h1>{draw ? "It's a draw" : won ? "You win!" : `${opp.name} wins`}</h1>
      <p className="final">
        {me.score} <span className="muted">–</span> {opp.score}
      </p>
      <ol className="history">
        {state.history.map((h, i) => (
          <li key={i}>
            <span className={h.correct[me.id] ? "good" : "bad"}>{h.correct[me.id] ? "✓" : "✗"}</span>
            <span className="htext">{h.text.split("\n")[0]}</span>
            <span className={h.correct[opp.id] ? "good" : "bad"}>{h.correct[opp.id] ? "✓" : "✗"}</span>
          </li>
        ))}
      </ol>
      <button className="primary" onClick={onLeave}>Play again</button>
    </section>
  );
}
```

### `frontend/src/styles.css`

```css
:root {
  --bg: #0e1116;
  --panel: #171b23;
  --panel-2: #1f2430;
  --line: #2b3242;
  --text: #e8ecf3;
  --muted: #8b94a7;
  --accent: #6ea8ff;
  --good: #3ecf8e;
  --bad: #ff6b6b;
  --warn: #f5c451;
  color-scheme: dark;
}

* { box-sizing: border-box; }

body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
  font: 16px/1.5 system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
}

.app { max-width: 640px; margin: 0 auto; padding: 20px 16px 48px; display: flex; flex-direction: column; gap: 16px; }

.brand { font-weight: 700; letter-spacing: 0.02em; display: flex; align-items: center; gap: 8px; }
.logo { font-family: ui-monospace, Menlo, monospace; color: var(--accent); }

h1 { margin: 0; font-size: 1.5rem; }
h2 { margin: 0; }

.card { background: var(--panel); border: 1px solid var(--line); border-radius: 14px; padding: 20px; }
.stack { display: flex; flex-direction: column; gap: 14px; }
.row { display: flex; gap: 10px; }
.center { text-align: center; align-items: center; }
.muted { color: var(--muted); margin: 0; }
.error { color: var(--bad); margin: 0; }
.good { color: var(--good); }
.bad { color: var(--bad); }

label { display: flex; flex-direction: column; gap: 6px; font-size: 0.9rem; color: var(--muted); }

input {
  background: var(--panel-2); color: var(--text); border: 1px solid var(--line);
  border-radius: 10px; padding: 11px 12px; font: inherit; width: 100%;
}
input:focus { outline: 2px solid var(--accent); outline-offset: 1px; }
.code-input { text-transform: uppercase; letter-spacing: 0.3em; text-align: center; font-family: ui-monospace, Menlo, monospace; }

button {
  background: var(--panel-2); color: var(--text); border: 1px solid var(--line);
  border-radius: 10px; padding: 11px 16px; font: inherit; cursor: pointer;
}
button:hover:not(:disabled) { border-color: var(--accent); }
button:disabled { opacity: 0.5; cursor: not-allowed; }
button.primary { background: var(--accent); color: #0b1220; border-color: var(--accent); font-weight: 600; }

.divider { display: flex; align-items: center; gap: 12px; color: var(--muted); font-size: 0.85rem; }
.divider::before, .divider::after { content: ""; flex: 1; height: 1px; background: var(--line); }

.banner { background: #3a2f12; border: 1px solid var(--warn); color: var(--warn); border-radius: 10px; padding: 8px 12px; text-align: center; }

.room-code { font: 700 3rem ui-monospace, Menlo, monospace; letter-spacing: 0.3em; padding-left: 0.3em; color: var(--accent); }
.pulse { animation: pulse 1.6s ease-in-out infinite; }
@keyframes pulse { 50% { opacity: 0.4; } }
.big { font-size: 4rem; font-weight: 700; line-height: 1; }

.scoreboard { display: grid; grid-template-columns: 1fr auto 1fr; gap: 10px; align-items: stretch; }
.player { background: var(--panel); border: 1px solid var(--line); border-radius: 12px; padding: 10px 12px; text-align: center; }
.player.you { border-color: var(--accent); }
.pname { font-size: 0.85rem; color: var(--muted); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.away { color: var(--warn); }
.pscore { font-size: 1.8rem; font-weight: 700; font-variant-numeric: tabular-nums; }
.status { font-size: 0.8rem; color: var(--muted); min-height: 1.2em; }
.status.done, .status.good { color: var(--good); }
.status.bad { color: var(--bad); }
.vs { align-self: center; color: var(--muted); font-weight: 700; font-size: 0.8rem; }

.qmeta { display: flex; justify-content: space-between; align-items: center; }
.pill { background: var(--panel-2); border: 1px solid var(--line); border-radius: 999px; padding: 2px 10px; font-size: 0.8rem; color: var(--accent); }
.timer { position: relative; height: 22px; background: var(--panel-2); border-radius: 999px; overflow: hidden; }
.timer .bar { position: absolute; inset: 0 auto 0 0; background: var(--accent); opacity: 0.35; transition: width 0.1s linear; }
.timer span { position: relative; display: block; text-align: center; font-size: 0.8rem; line-height: 22px; font-variant-numeric: tabular-nums; }
.qtext { font-size: 1.2rem; white-space: pre-wrap; font-family: inherit; }

.options { display: grid; gap: 10px; }
.option { display: flex; align-items: center; gap: 12px; text-align: left; padding: 12px 14px; }
.option .letter { font: 700 0.85rem ui-monospace, Menlo, monospace; color: var(--muted); width: 1.4em; }
.option .tag { margin-left: auto; font-size: 0.75rem; color: var(--warn); }
.option.picked { border-color: var(--accent); background: #1a2740; }
.option.correct { border-color: var(--good); background: #12301f; opacity: 1; }
.option.wrong { border-color: var(--bad); background: #3a1717; opacity: 1; }
.option.opp:not(.correct):not(.wrong) { border-color: var(--warn); }
.option:disabled { opacity: 0.85; }

.final { font-size: 2.4rem; font-weight: 700; margin: 0; font-variant-numeric: tabular-nums; }
.history { list-style: none; margin: 0; padding: 0; width: 100%; display: grid; gap: 6px; text-align: left; }
.history li { display: grid; grid-template-columns: 1.5em 1fr 1.5em; gap: 8px; align-items: center; background: var(--panel-2); border-radius: 8px; padding: 6px 10px; font-size: 0.9rem; }
.history .htext { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; color: var(--muted); }
.history li > span:last-child { text-align: right; }
```

---

## 4. Infrastructure files shared by both targets

### `docker-compose.yml` (local dev)

```yaml
# Local dev: Redis + backend. Run the frontend separately with `npm run dev`.
services:
  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]

  backend:
    build: ./backend
    ports: ["8080:8080"]
    environment:
      REDIS_URL: redis://redis:6379/0
      CORS_ALLOWED_ORIGINS: http://localhost:5173
      ALLOWED_HOSTS: "*"
    depends_on: [redis]
```

### `.gitignore`

```text
*.pyc
__pycache__/
node_modules/
dist/
.env
```

---

## 5. Run it locally

Prerequisites: Docker, Node 18+.

```bash
# Terminal 1: Redis + backend on :8080
docker compose up --build

# Terminal 2: frontend on :5173
cd frontend
cp .env.example .env
npm install
npm run dev
```

Open http://localhost:5173 in two windows (use a private window for the second one so it gets its own player id). Create a room in one, join with the 4-letter code in the other.

Optional backend test (no Redis server needed):

```bash
cd backend
pip install -r requirements.txt fakeredis
python test_smoke.py     # prints "ALL OK"
```

Without Docker you can also run the backend directly: start any Redis on `localhost:6379`, then `cd backend && daphne -b 0.0.0.0 -p 8080 config.asgi:application`.

---

## 6. How the code works

Read this once and the whole project makes sense.

### 6.1 The big picture

- The **browser** keeps one WebSocket open to the server for the whole game. It never decides anything. It sends two kinds of messages: `{"type": "answer", "choice": 2}` and `{"type": "ping"}`.
- The **server** sends one kind of message: `{"type": "state", "state": {...}}`, a complete snapshot of the game *as that player is allowed to see it*. The React app simply draws whatever the latest snapshot says.
- **Redis** holds the truth. Each room is one JSON blob at `duel:room:CODE` that expires after 2 hours.

### 6.2 The life of a room

```
POST /api/rooms            -> create_room()   writes the empty room, returns "K7QX"
WS connect (player 1)      -> join()          status "waiting"
WS connect (player 2)      -> join()          builds the questions, phase "countdown", returns "started"
                                              the consumer then launches run_game() in the background
run_game():
   countdown (3 s)
   for each question:
       phase "question" (20 s, or earlier when both have answered)
       phase "reveal"   (4 s, correct answer shown, scores added)
   status "finished", phase "done"
```

`run_game` is a plain `async` loop that edits the room in Redis and calls `notify(code)` after every change.

### 6.3 The "notify, then pull" pattern (why Redis pub/sub is there)

Imagine player 1 is connected to instance A and player 2 to instance B. When the game loop on A changes the state, B's player must hear about it. So:

1. `notify(code)` does `group_send("duel_CODE", {"type": "state.changed"})`. This message goes through the **channels_redis layer**, which uses Redis pub/sub, so it reaches every consumer in the group on **every** instance.
2. Each consumer's `state_changed()` runs, reads the room from Redis, builds that player's private view with `view_for()` and sends it down its own socket.

The pub/sub message carries no game data, only "something changed". Everything else is read from Redis, so there is only one source of truth.

### 6.4 Scoring

When a player answers, `submit_answer` computes the points at once on the server:

```
points = 100 + round(50 * time_left / time_limit)     # only if correct, otherwise 0
```

Answering instantly gives about 150, answering at the last moment gives about 100. Scores are added to the player's total at the reveal, not before, so nobody can read the scoreboard to learn that the opponent answered correctly.

### 6.5 What each player may see (`view_for`)

| Data | Before reveal | At reveal |
|---|---|---|
| The correct answer | never sent | sent |
| Your own pick | sent right away | sent |
| Opponent's pick and points | hidden (only "answered ✓") | sent |
| Question history | hidden | sent at the end |

`test_smoke.py` asserts that the correct answer and the opponent's pick do not leak early.

### 6.6 Identity and reconnecting

There are no accounts. The browser makes a random id (`crypto.randomUUID()`), stores it in `localStorage`, and sends it as `?pid=...` when it connects. If the same `pid` connects again (page refresh, flaky Wi-Fi, a Cloud Run or proxy timeout), `join()` sees it is already in the room, marks it connected, and the player continues with the same seat and score. The hook in `useDuel.js` reconnects automatically with exponential backoff (400 ms, 800 ms, ... capped at 5 s), except for the fatal close codes 4400, 4404 and 4409.

### 6.7 Small details worth noticing

- The consumer calls `await self.accept()` **before** it validates the room, so it can send `{"type": "error", ...}` and then close with a custom code. Rejecting during the handshake would give the browser only an opaque failure.
- `AllowedHostsOriginValidator` in `asgi.py` rejects WebSocket connections whose `Origin` header is not in `ALLOWED_HOSTS`. That is why the Vercel domain must be listed there, not only in the CORS setting (CORS does not apply to WebSockets).
- `_game_tasks` keeps a reference to each background task. Python only keeps weak references to tasks, so an unreferenced one can be garbage collected mid-game.
- The client pings every 25 seconds so idle proxies and load balancers do not close the connection.
- `bool` is a subclass of `int` in Python, so `submit_answer` rejects `true`/`false` explicitly before range-checking the choice.

### 6.8 Known weakness: no locking

`store.py` reads the room, edits it in Python and writes it back. If both players answer within a millisecond or two of each other, the second write can overwrite the first. It is rare for a casual game. The usual fix is a short per-room lock around each read-edit-write, for example redis-py's `async with get_redis().lock(f"duel:lock:{code}", timeout=5):` (not included in this project, and not tested here), or moving the edit into a Redis Lua script.

---

## 7. Deploy to Google Cloud Run (frontend on Vercel)

### 7.1 `deploy/service.yaml` (Cloud Run IaC)

Replace `REGION`, `PROJECT_ID`, `REPO`, `VERCEL_DOMAIN`, `RUN_HOST` and the Redis settings (see step 7.3).

```yaml
# Cloud Run service (Knative YAML). Deploy with:
#   gcloud run services replace deploy/service.yaml --region=REGION
#
# Replace: REGION, PROJECT_ID, REPO, VERCEL_DOMAIN, RUN_HOST, REDIS_HOST.
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: quiz-duel-api
spec:
  template:
    metadata:
      annotations:
        autoscaling.knative.dev/minScale: "0"
        autoscaling.knative.dev/maxScale: "3"
        # The game timer is a background task; keep CPU allocated even between requests.
        run.googleapis.com/cpu-throttling: "false"
        # --- Memorystore (private Redis) only: direct VPC egress. ---------------
        # Remove these two lines if you use a hosted Redis with a public rediss:// URL.
        run.googleapis.com/network-interfaces: '[{"network":"default","subnetwork":"default"}]'
        run.googleapis.com/vpc-access-egress: private-ranges-only
    spec:
      # Each WebSocket is one long request. 3600 s is the Cloud Run maximum;
      # the frontend auto-reconnects when it is cut.
      timeoutSeconds: 3600
      containerConcurrency: 250
      containers:
        - image: REGION-docker.pkg.dev/PROJECT_ID/REPO/quiz-duel-api:v1
          ports:
            - containerPort: 8080 # must match what daphne listens on ($PORT)
          env:
            - name: REDIS_URL
              value: "redis://REDIS_HOST:6379/0" # for hosted Redis use rediss://default:PASSWORD@HOST:PORT
            - name: SECRET_KEY
              value: "change-me"
            - name: CORS_ALLOWED_ORIGINS
              value: "https://VERCEL_DOMAIN"
            # Django host check + WebSocket origin check
            - name: ALLOWED_HOSTS
              value: "VERCEL_DOMAIN,RUN_HOST"
          resources:
            limits:
              cpu: "1"
              memory: 512Mi
          startupProbe:
            httpGet:
              path: /healthz
              port: 8080
              # Django rejects Host headers that are not in ALLOWED_HOSTS. Sending
              # the real host keeps the probe working after you tighten ALLOWED_HOSTS.
              httpHeaders:
                - name: Host
                  value: "RUN_HOST"
            periodSeconds: 5
            failureThreshold: 6
```

> **One change from a bare-bones version:** the `httpHeaders` Host line in the probe. Without it, once `ALLOWED_HOSTS` is tightened (step 7.7) Django can answer the probe with `400 DisallowedHost` and the new revision never becomes healthy. For the very first deploy you do not know `RUN_HOST` yet, so leave `ALLOWED_HOSTS: "*"` and set this header after step 7.5 (it is harmless to set it to any value while `ALLOWED_HOSTS` is `*`).

Notes on the important settings:

- `timeoutSeconds: 3600` is the maximum request length, so each WebSocket is cut after at most an hour (default is 5 minutes). The React hook reconnects automatically.
- `containerConcurrency: 250` means one instance serves up to 250 simultaneous connections before Cloud Run starts another. Idle sockets cost little CPU, so you can go higher (up to 1000).
- `cpu-throttling: "false"` keeps CPU allocated while a request is open and also between requests, which the background game loop needs.
- `minScale: "0"` scales to zero when nobody is playing. The first player after a quiet period waits for a cold start of a few seconds.
- `SECRET_KEY` as a plain value is fine for a demo. For anything real, store it in Secret Manager and reference it with `valueFrom.secretKeyRef` (Cloud Run supports this) instead of committing it.

### 7.2 Set variables, log in, enable APIs

```bash
export PROJECT_ID=your-gcp-project-id
export REGION=asia-south1          # pick your region
export REPO=quiz                   # Artifact Registry repo name
export IMAGE=$REGION-docker.pkg.dev/$PROJECT_ID/$REPO/quiz-duel-api:v1

gcloud auth login
gcloud config set project $PROJECT_ID
gcloud services enable run.googleapis.com artifactregistry.googleapis.com
```

### 7.3 Redis (pick one)

**Option A: hosted Redis (simplest).** Create a free database on Upstash or Redis Cloud and copy its `rediss://default:PASSWORD@HOST:PORT` URL. Use that as `REDIS_URL` in `service.yaml` and **delete the two VPC annotations** (`network-interfaces` and `vpc-access-egress`).

**Option B: Memorystore (private, costs more).**

```bash
gcloud services enable redis.googleapis.com compute.googleapis.com
gcloud redis instances create quiz-redis --region=$REGION --tier=basic --size=1 --network=default
gcloud redis instances describe quiz-redis --region=$REGION --format="value(host)"
```

Use the printed host in `REDIS_URL: redis://HOST:6379/0` and keep the VPC annotations in `service.yaml`. The `default` network and subnetwork names must exist in your project (they do unless you deleted them).

### 7.4 Build and push the image to Artifact Registry

```bash
gcloud artifacts repositories create $REPO --repository-format=docker --location=$REGION   # once
gcloud auth configure-docker $REGION-docker.pkg.dev

# --platform matters if you build on an Apple Silicon Mac: Cloud Run needs amd64
docker build --platform linux/amd64 -t $IMAGE backend
docker push $IMAGE
```

### 7.5 Edit `deploy/service.yaml` and deploy

Replace the placeholders:

| Placeholder | Value |
|---|---|
| `REGION-docker.pkg.dev/PROJECT_ID/REPO/...` | your `$IMAGE` value |
| `REDIS_HOST` / `REDIS_URL` | from step 7.3 |
| `SECRET_KEY` | a long random string (`python -c "import secrets;print(secrets.token_urlsafe(50))"`) |
| `VERCEL_DOMAIN` | your Vercel domain, e.g. `quiz-duel.vercel.app` (no `https://` in `ALLOWED_HOSTS`, with `https://` in `CORS_ALLOWED_ORIGINS`) |
| `RUN_HOST` | the `*.run.app` hostname, without `https://` (you only learn it after the first deploy) |

For the first deploy, set `ALLOWED_HOSTS` to `"*"` and `CORS_ALLOWED_ORIGINS` to `"https://placeholder.vercel.app"`. You will tighten both in step 7.7.

```bash
gcloud run services replace deploy/service.yaml --region=$REGION

gcloud run services add-iam-policy-binding quiz-duel-api --region=$REGION \
  --member=allUsers --role=roles/run.invoker

gcloud run services describe quiz-duel-api --region=$REGION --format="value(status.url)"
```

The last command prints the service URL (`https://quiz-duel-api-xxxx-xx.a.run.app`). Check it:

```bash
curl https://YOUR-RUN-URL/healthz     # {"ok": true}
```

### 7.6 Deploy the frontend to Vercel

1. Push the `quiz-duel` folder to a GitHub repo.
2. On vercel.com choose **Add New → Project**, import the repo, and set **Root Directory** to `frontend`. Vercel auto-detects Vite (build: `npm run build`, output: `dist`).
3. Add an environment variable: `VITE_API_URL` = `https://YOUR-RUN-URL` (no trailing slash).
4. Deploy. Note the production domain.

CLI alternative:

```bash
cd frontend
npm i -g vercel
vercel --prod        # when asked, add VITE_API_URL under Environment Variables, or: vercel env add VITE_API_URL production
```

`VITE_API_URL` is read when Vercel **builds** the site, so after changing it you must redeploy the frontend.

### 7.7 Lock down CORS and hosts, then redeploy

Edit `deploy/service.yaml`:

```yaml
- name: CORS_ALLOWED_ORIGINS
  value: "https://quiz-duel.vercel.app"
- name: ALLOWED_HOSTS
  value: "quiz-duel.vercel.app,quiz-duel-api-xxxx-xx.a.run.app"
```

and set the probe's Host header value to the same `quiz-duel-api-xxxx-xx.a.run.app`. Then:

```bash
gcloud run services replace deploy/service.yaml --region=$REGION
```

Open your Vercel URL in two browsers and play.

### 7.8 Updating later

```bash
docker build --platform linux/amd64 -t $REGION-docker.pkg.dev/$PROJECT_ID/$REPO/quiz-duel-api:v2 backend
docker push $REGION-docker.pkg.dev/$PROJECT_ID/$REPO/quiz-duel-api:v2
# change the image tag in deploy/service.yaml to :v2, then
gcloud run services replace deploy/service.yaml --region=$REGION
```

---

## 8. Deploy to a DigitalOcean Kubernetes cluster (frontend on Vercel)

Same app, same image, different home. The differences from Cloud Run:

| | Cloud Run | DigitalOcean Kubernetes (DOKS) |
|---|---|---|
| Image registry | Artifact Registry | Docker Hub (public) or DigitalOcean Container Registry |
| IaC | one `service.yaml` | four small manifests in `deploy/k8s/` |
| Redis | Upstash or Memorystore | a Redis pod inside the cluster |
| HTTPS / `wss://` | built in on `*.run.app` | you add a domain and a certificate (step 8.7) |
| Connection limit | cut every 60 min at most | no such cut (but the load balancer has an idle timeout, see below) |
| Scale to zero | yes | no, you pay for the nodes and the load balancer all the time |
| Background timer | needs `cpu-throttling: "false"` | no extra setting, a pod always has its CPU |

**Why you need HTTPS here.** Your React app on Vercel is served over `https://`. A browser refuses to open an insecure `ws://` connection from an HTTPS page (mixed content), and also blocks insecure `fetch` calls. So the backend must be reachable over `https://` and `wss://`, which means a domain name and a certificate. A raw load balancer IP is not enough.

### 8.1 Create the cluster

1. DigitalOcean console: **Kubernetes → Create Cluster**.
2. Pick the region closest to your players, the default Kubernetes version, and a small node pool (2 of the cheapest Basic nodes is enough for this app).
3. Name it `duel-cluster` and create it. Wait a few minutes.
4. Download the cluster's **kubeconfig** from the cluster page and use it:

```bash
export KUBECONFIG=$PWD/duel-cluster-kubeconfig.yaml
kubectl get nodes          # both nodes should be Ready
```

Never commit the kubeconfig to git (it gives admin access to your cluster).

### 8.2 Build and push the image to Docker Hub

```bash
export IMAGE=YOUR_DOCKERHUB_USER/quiz-duel-api:v1

docker login
# --platform matters on Apple Silicon: DOKS nodes are amd64
docker build --platform linux/amd64 -t $IMAGE backend
docker push $IMAGE
```

The image contains no secrets (the Django secret key arrives at runtime), so a public repository is fine. If you make it private you also need `kubectl create secret docker-registry ...` and `imagePullSecrets` in the Deployment.

### 8.3 The manifests

#### `deploy/k8s/namespace.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: duel
```

#### `deploy/k8s/redis.yaml`

One Redis pod with a ClusterIP Service named `redis`. Inside the namespace the backend reaches it as `redis://redis:6379/0`. Persistence is turned off on purpose: game rooms live for at most two hours and losing them on a Redis restart only ends the games in progress. The Service is **not** exposed outside the cluster.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  namespace: duel
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis:7-alpine
          args: ["--save", "", "--appendonly", "no"]
          ports:
            - containerPort: 6379
          readinessProbe:
            exec:
              command: ["redis-cli", "ping"]
            initialDelaySeconds: 2
            periodSeconds: 5
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 250m
              memory: 192Mi
---
apiVersion: v1
kind: Service
metadata:
  name: redis
  namespace: duel
spec:
  type: ClusterIP
  selector:
    app: redis
  ports:
    - port: 6379
      targetPort: 6379
```

#### `deploy/k8s/backend.yaml`

Two replicas, so Redis pub/sub between pods is genuinely exercised. `PORT` is set to 8080 for the Dockerfile's `${PORT:-8080}`. The probes send the real API host in the `Host` header so they pass the Django host check. `maxUnavailable: 0` keeps both pods up while a new version starts.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: quiz-duel-api
  namespace: duel
spec:
  replicas: 2
  selector:
    matchLabels:
      app: quiz-duel-api
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  template:
    metadata:
      labels:
        app: quiz-duel-api
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: api
          image: YOUR_DOCKERHUB_USER/quiz-duel-api:v1
          ports:
            - containerPort: 8080
          env:
            - name: PORT
              value: "8080"
            - name: REDIS_URL
              value: "redis://redis:6379/0"
            - name: SECRET_KEY
              valueFrom:
                secretKeyRef:
                  name: duel-secret
                  key: secret-key
            - name: CORS_ALLOWED_ORIGINS
              value: "https://VERCEL_DOMAIN"
            # Django host check + WebSocket origin check
            - name: ALLOWED_HOSTS
              value: "VERCEL_DOMAIN,API_DOMAIN"
          readinessProbe:
            httpGet:
              path: /healthz
              port: 8080
              httpHeaders:
                - name: Host
                  value: "API_DOMAIN"
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: 8080
              httpHeaders:
                - name: Host
                  value: "API_DOMAIN"
            initialDelaySeconds: 10
            periodSeconds: 10
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: "1"
              memory: 512Mi
```

#### `deploy/k8s/service.yaml`

`type: LoadBalancer` makes DigitalOcean create a real load balancer with a public IP (this is the part of the bill that does not shrink to zero). WebSockets work through the load balancer's HTTP protocol. The annotation raises the idle timeout, so a quiet socket is not closed (the client also pings every 25 s).

```yaml
apiVersion: v1
kind: Service
metadata:
  name: quiz-duel-api
  namespace: duel
  annotations:
    # Idle timeout for connections through the load balancer. Verify the exact
    # annotation name and its allowed range in DigitalOcean's current docs.
    service.beta.kubernetes.io/do-loadbalancer-http-idle-timeout-seconds: "300"
spec:
  type: LoadBalancer
  selector:
    app: quiz-duel-api
  ports:
    - name: http
      port: 80
      targetPort: 8080
```

### 8.4 Apply the manifests

Edit `backend.yaml` first: set the image to your Docker Hub user, `VERCEL_DOMAIN` to your Vercel domain (e.g. `quiz-duel.vercel.app`) and `API_DOMAIN` to the hostname you will use for the API (e.g. `api.yourdomain.com`; you create that DNS record in step 8.7).

> **Chicken and egg:** you do not know the Vercel domain until you create the Vercel project, and the frontend wants the API URL. Break the loop by creating the Vercel project first (it can deploy with a dummy `VITE_API_URL`; you set the real one in step 8.8), or use a `*.vercel.app` name you already own.

```bash
kubectl apply -f deploy/k8s/namespace.yaml

# The Django secret key lives in the cluster, never in git or in the image
kubectl create secret generic duel-secret -n duel \
  --from-literal=secret-key="$(python3 -c 'import secrets; print(secrets.token_urlsafe(50))')"

kubectl apply -f deploy/k8s/redis.yaml
kubectl apply -f deploy/k8s/backend.yaml
kubectl apply -f deploy/k8s/service.yaml

kubectl get pods -n duel -w        # wait: redis 1/1, quiz-duel-api 2/2 Running; Ctrl+C
kubectl get svc  -n duel -w        # wait for an EXTERNAL-IP; Ctrl+C
```

Check the API through the load balancer. Because the pods check the `Host` header, send the host you configured:

```bash
curl -H "Host: API_DOMAIN" http://EXTERNAL_IP/healthz           # {"ok": true}
curl -X POST -H "Host: API_DOMAIN" http://EXTERNAL_IP/api/rooms  # {"code": "K7QX"}
```

### 8.5 Prove that the two pods talk through Redis

```bash
kubectl get pods -n duel -l app=quiz-duel-api -o wide      # two pods
kubectl logs -n duel -l app=quiz-duel-api --prefix -f      # follow both pods' logs
```

Create a room and play in two browsers (after step 8.8). With two pods and a load balancer, the two players frequently land on **different** pods, and the game still works, because the state is in Redis and the "state changed" message travels through Redis pub/sub. You can also scale to see it hold up:

```bash
kubectl scale deployment quiz-duel-api -n duel --replicas=3
```

### 8.6 Test a WebSocket from the terminal (optional)

```bash
CODE=$(curl -s -X POST -H "Host: API_DOMAIN" http://EXTERNAL_IP/api/rooms | python3 -c 'import sys,json;print(json.load(sys.stdin)["code"])')
npx wscat -c "ws://EXTERNAL_IP/ws/duel/$CODE/?pid=tester&name=Tester" -H "Host: API_DOMAIN" -o https://VERCEL_DOMAIN
```

The `-o` origin must be listed in `ALLOWED_HOSTS` (a missing `Origin` header is rejected when `ALLOWED_HOSTS` is not `*`). You should receive a `{"type":"state", ...}` message with `"status":"waiting"`.

### 8.7 HTTPS and the domain (required for Vercel)

**Option A: Cloudflare in front of the load balancer (simplest)**

1. Add your domain to a free Cloudflare account and switch the registrar's nameservers to Cloudflare's.
2. In Cloudflare **DNS**, add an **A** record: name `api`, content `EXTERNAL_IP`, **Proxied** (orange cloud). That makes `api.yourdomain.com`, which is your `API_DOMAIN`.
3. In **SSL/TLS** set the mode to **Flexible**.
4. Test: `curl https://api.yourdomain.com/healthz`.

Cloudflare supports WebSockets on the free plan, and its proxy closes an idle connection after a while (about 100 seconds, as I recall), which the client's 25-second ping prevents.

> **Be aware:** with *Flexible*, traffic is encrypted from the browser to Cloudflare but travels **unencrypted** from Cloudflare to your load balancer. This quiz has no logins or private data, so it is acceptable to start. Move to end-to-end encryption (Option B, or Cloudflare *Full* with a certificate on the load balancer) before you add authentication.

**Option B: certificate on the DigitalOcean load balancer**

If your domain's DNS is managed at DigitalOcean, create a free Let's Encrypt certificate in the DO console (**Networking → Load Balancers → Certificates**, or under **Settings → Security**), and add annotations to the Service so the load balancer terminates TLS: `service.beta.kubernetes.io/do-loadbalancer-certificate-id`, `...-tls-ports: "443"`, `...-protocol: "http"`, and optionally `...-redirect-http-to-https: "true"`, plus a `443` port in the Service. **Copy the exact annotation names from DigitalOcean's current load balancer annotations documentation**, because I have not run this variant.

> Do not install the `ingress-nginx` controller for new projects: it was retired in March 2026. If you want an Ingress later, pick a maintained controller or the Gateway API.

### 8.8 Point the frontend at the API

In Vercel, set `VITE_API_URL` = `https://api.yourdomain.com` (no trailing slash) and **redeploy** (the variable is read at build time). The app derives `wss://api.yourdomain.com/ws/duel/...` from it automatically. Open the Vercel site in two browsers and play.

### 8.9 Updating later (rolling update)

```bash
export IMAGE=YOUR_DOCKERHUB_USER/quiz-duel-api:v2
docker build --platform linux/amd64 -t $IMAGE backend
docker push $IMAGE

kubectl set image deployment/quiz-duel-api api=$IMAGE -n duel
kubectl rollout status deployment/quiz-duel-api -n duel
# undo if something is wrong:
kubectl rollout undo deployment/quiz-duel-api -n duel
```

> **Games in progress during a rollout.** The timer loop of a game runs inside the pod that started it. When Kubernetes replaces that pod, the loop stops and that game stalls (the players reconnect to another pod, but nothing advances the game). Deploy while nobody is playing, or accept that a few games end. A worker process that owns the timers would fix it (see section 10).

### 8.10 Clean up (to stop paying)

```bash
kubectl delete namespace duel          # removes the pods and the DigitalOcean load balancer
```

Then destroy the cluster in the DO console (**Kubernetes → your cluster → Destroy**), check **Networking → Load Balancers** that none is left over, and remove the DNS record.

---

## 9. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Cloud Run: `Container failed to become healthy ... STARTUP TCP probe failed on port 8080` | The container listens on a different port than Cloud Run probes (for example stock `nginx` listens on 80). This project's Dockerfile uses `$PORT` and the YAML declares 8080, so they match. |
| Cloud Run revision fails after tightening `ALLOWED_HOSTS` | The startup probe's Host header is not allowed (`400 DisallowedHost` in the logs). Set the probe's `httpHeaders` Host to `RUN_HOST`, as in step 7.1. |
| `exec format error` (either platform) | You built on Apple Silicon without `--platform linux/amd64`. |
| Home page works but "Could not create a room" | `CORS_ALLOWED_ORIGINS` does not exactly match your Vercel origin (scheme included, no trailing slash), or `VITE_API_URL` is wrong. Redeploy Vercel after changing env vars. |
| WebSocket closes immediately (code 403 in the browser console) | `ALLOWED_HOSTS` does not include the Vercel domain (the WebSocket origin check uses it). |
| Create room returns 500, or games hang | The backend cannot reach Redis. Check `REDIS_URL`. Cloud Run + Memorystore needs the VPC annotations; Cloud Run + hosted Redis needs `rediss://` and no VPC annotations. Logs: `gcloud run services logs read quiz-duel-api --region=$REGION`. |
| "Connection lost. Reconnecting…" banner now and then | Cloud Run: expected, it cuts each WebSocket at `timeoutSeconds` (max 3600 s) and the client reconnects and rejoins its seat. DOKS: a rolling update, a pod restart, or the load balancer idle timeout. |
| DOKS: pod `CrashLoopBackOff` | `kubectl logs -n duel <pod>`. Usually the `duel-secret` Secret is missing, or `REDIS_URL` is wrong. |
| DOKS: pod `ImagePullBackOff` | Misspelled image name or tag, or the Docker Hub repository is private. |
| DOKS: pods Running but never Ready | The probe gets `400`. Check that the probe's Host header (`API_DOMAIN`) is also in `ALLOWED_HOSTS`. `kubectl describe pod -n duel <pod>` shows the probe failure. |
| DOKS: `EXTERNAL-IP` stays `<pending>` | The load balancer takes a few minutes; check that your DigitalOcean account has a free load balancer slot. |
| DOKS: browser says mixed content / blocked `ws://` | The API is not on HTTPS. Complete step 8.7 and use an `https://` `VITE_API_URL`. |
| DOKS + Cloudflare: `521` / `522` | Cloudflare cannot reach the load balancer. Check the A record IP and that `curl -H "Host: API_DOMAIN" http://EXTERNAL_IP/healthz` works. |
| DOKS + Cloudflare: redirect loop | Do not use *Full* mode unless the load balancer serves HTTPS; use *Flexible* with this setup. |
| Players on different pods never see each other's moves | Redis pub/sub is not connecting the pods. Check both pods use the same `REDIS_URL` pointing at the `redis` Service, and `kubectl get pods -n duel` shows Redis Running. |

## 10. Things worth knowing

- **The game timer is a background task** inside the instance (Cloud Run instance or pod) that started the game (`store.run_game`). If that instance is killed mid-game, the game stalls. Fine for a hobby project; a separate worker process, or Cloud Tasks on Google Cloud, would be the next step up.
- **No locking:** see section 6.8.
- **No accounts:** identity is a random id in `localStorage`, so it is not real authentication. Someone who copies another player's `pid` could take over their seat.
- **Cost:** on Cloud Run with `minScale: 0` the service scales to zero when idle, and a free hosted Redis tier is cheaper than Memorystore for a demo. On DOKS you pay for the nodes and the load balancer around the clock.
- **Redis on DOKS has no password and no persistence.** It is only reachable inside the cluster, which is enough for a demo. Add a password and a NetworkPolicy before storing anything that matters.
- **Add questions** in `backend/game/questions.py`. Tune timers and question count with the env vars `QUESTIONS_PER_GAME`, `QUESTION_SECONDS`, `REVEAL_SECONDS`, `COUNTDOWN_SECONDS` (in `service.yaml` or `backend.yaml`).