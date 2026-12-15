# Build and Deploy a Fiber (Go) Todo CRUD API to DigitalOcean Kubernetes

In this tutorial you build a Fiber (Go) REST API with full CRUD for todos (no authentication), use GORM to talk to PostgreSQL, package everything as a Docker image, push it to DigitalOcean Container Registry, and run it on a DigitalOcean Kubernetes (DOKS) cluster using `kubectl` and YAML manifests. Along the way you set up the DigitalOcean cluster and container registry, build a Linux image from a Mac, give the cluster permission to pull it, package the app as a Helm chart, and finish with GitOps: Argo CD deploys the Helm chart and GitHub Actions updates it, so pushing changed code to Git deploys it automatically.

Every file you need is included below, so you can copy each one straight into place.

Todos are stored in PostgreSQL. This matters on Kubernetes: with several API pods behind a load balancer, an in-memory list would give each pod its own separate data. A shared database keeps every replica consistent.

## The big picture

```
Your Mac                         DigitalOcean
---------                        ------------------------------------------
write code
build linux/amd64 image  ---->   Container Registry (DOCR)  <---- pulls image ----+
git push                 ---->   GitHub (source of truth)                         |
                                    |                                              |
                                    | Argo CD watches the chart                    |
                                    v                                              |
                                 Kubernetes cluster (DOKS)  -----------------------+
                                    todo-api pods  ->  PostgreSQL (block storage)
                                    LoadBalancer   ->  the internet
```

The order of this guide follows that picture: set up the cluster, registry and repository first, then write the app, build and push a Linux image from your Mac, let the cluster pull it, deploy it once by hand with `kubectl`, package it as a Helm chart, and finally let Argo CD do the deploying from Git.

## Project layout

```
todo-api/
├── main.go
├── go.mod
├── go.sum
├── Dockerfile
├── .dockerignore
├── .gitignore
├── k8s/
│   ├── 01-postgres.yaml
│   ├── 02-todo-api-deployment.yaml
│   └── 03-todo-api-service.yaml
├── helm/
│   └── todo-api/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│           ├── postgres.yaml
│           ├── deployment.yaml
│           ├── service.yaml
│           └── NOTES.txt
├── argocd/
│   └── application.yaml
└── .github/
    └── workflows/
        └── deploy.yaml
```

## Prerequisites

This guide assumes a Mac (Apple Silicon or Intel). On Linux or Windows the same commands work; only the install commands differ.

- A [DigitalOcean account](https://cloud.digitalocean.com/registrations/new) with a payment method. The cluster and load balancer are billed while they exist; step 15 deletes them
- A [GitHub account](https://github.com/signup)
- [Homebrew](https://brew.sh), the Mac package manager
- [Docker Desktop](https://docs.docker.com/desktop/setup/install/mac-install/), running (the whale icon in the menu bar)

Install the command-line tools with Homebrew:

```bash
brew install doctl kubectl helm git gh
```

| Tool | What it does |
|------|--------------|
| `doctl` | DigitalOcean CLI: creates the cluster and registry |
| `kubectl` | Talks to any Kubernetes cluster |
| `helm` | Packages and installs Kubernetes apps (step 12) |
| `git` / `gh` | Version control / GitHub's CLI |

Check they all work:

```bash
doctl version && kubectl version --client && helm version --short && git --version && gh --version
```

## Step 1: Install doctl and connect it to your DigitalOcean account

`doctl` is DigitalOcean's command-line tool. Everything you do in the control panel (clusters, registries, load balancers) can be done with it.

### 1.1 Install doctl

```bash
brew install doctl          # macOS
doctl version
```

On Linux, `sudo snap install doctl` works, or download the release from the doctl GitHub page. On Windows, use `scoop install doctl` or `choco install doctl`.

### 1.2 Create an API token and log in

1. In the DigitalOcean control panel go to **API > Tokens > Generate New Token**.
2. Give it a name such as `doctl-laptop`, choose an expiry, and give it **read and write** scope.
3. Copy the token right away. It is shown only once.

Then run:

```bash
doctl auth init
```

Paste the token when asked. Confirm it works:

```bash
doctl account get
```

Treat the token like a password: never commit it to Git. You will create a second one later for GitHub Actions (step 13.4).

## Step 2: Create the DigitalOcean Kubernetes cluster

A Kubernetes cluster is a control plane (managed for you by DigitalOcean) plus worker nodes (virtual machines) where your pods run.

### 2.1 Pick a region and node size

```bash
doctl kubernetes options regions
doctl kubernetes options sizes
doctl kubernetes options versions
```

Choose a region close to you (for example `nyc1`, `fra1`, `blr1`) and a node size. `s-2vcpu-4gb` is a sensible small size for this tutorial. Check DigitalOcean's pricing page for the current cost of nodes and load balancers.

### 2.2 Create the cluster

```bash
doctl kubernetes cluster create <your-cluster-name> \
  --region <your-region> \
  --tag do-tutorial --auto-upgrade=true \
  --node-pool "name=mypool;size=s-2vcpu-4gb;count=2;auto-scale=true;min-nodes=1;max-nodes=3;tag=do-tutorial"
```

This takes several minutes. When it finishes, `doctl` saves the cluster's connection details into your `~/.kube/config` and switches `kubectl` to it.

### 2.3 Check that kubectl can reach it

```bash
kubectl get nodes
kubectl config current-context
```

You should see your worker nodes with status `Ready`. The context name looks like `do-<region>-<your-cluster-name>`.

If you open a new terminal later, or switch machines, reconnect with:

```bash
doctl kubernetes cluster kubeconfig save <your-cluster-name>
```

If you have several clusters, `kubectl config get-contexts` lists them and `kubectl config use-context <name>` switches between them. Always check `kubectl config current-context` before running destructive commands.

You can also confirm the CPU architecture of your nodes, which matters in step 8:

```bash
kubectl get nodes -o jsonpath='{.items[*].status.nodeInfo.architecture}'; echo
```

It prints `amd64` (the same as `x86_64`).

## Step 3: Create the container registry

DigitalOcean Container Registry (DOCR) stores your Docker images. The cluster pulls your app from here. One registry holds many repositories (one per app, here `todo-api`), and each repository holds many tags (`v1`, `v2`, ...).

### 3.1 Create it with doctl

```bash
export REGISTRY_NAME=<your-registry-name>

doctl registry create $REGISTRY_NAME
```

- The name must be unique across all of DigitalOcean (lowercase letters, numbers and dashes). If it is taken, pick another.
- If `doctl` asks for (or accepts) a subscription tier or region, see them with `doctl registry create --help`, and choose the smallest/cheapest tier that fits. Check the tier limits and prices on DigitalOcean's pricing page, because they change.

Check it exists:

```bash
doctl registry get
```

### 3.2 Or create it in the control panel

Go to **Container Registry > Create Registry**, enter the name, choose a plan, and click **Create**. Both methods give the same result.

### 3.3 Log Docker in to the registry

```bash
doctl registry login
```

This writes a credential into Docker so `docker push` can authenticate. If a later push says `unauthorized`, run it again.

Your images will live at `registry.digitalocean.com/$REGISTRY_NAME/todo-api:<tag>`.

Keep using the same terminal for the next steps, or run the `export REGISTRY_NAME=...` line again in any new terminal.

## Step 4: Set up the Git repository

Argo CD and GitHub Actions both work from a Git repository, so create it now.

### 4.1 Create the project folder and local repository

```bash
mkdir -p todo-api/k8s todo-api/helm todo-api/argocd todo-api/.github/workflows
cd todo-api
git init -b main
```

Tell Git who you are (once per machine):

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### 4.2 Log in to GitHub

The easiest way is the GitHub CLI:

```bash
gh auth login
```

Choose **GitHub.com**, then **HTTPS** (or SSH if you prefer), and follow the browser prompts. Check with `gh auth status`.

If you prefer SSH keys, make one and add the public key at **GitHub > Settings > SSH and GPG keys**:

```bash
ssh-keygen -t ed25519 -C "you@example.com"
pbcopy < ~/.ssh/id_ed25519.pub     # copies the public key to your clipboard
```

### 4.3 Create the GitHub repository

Pick **one** of these:

**With the GitHub CLI** (creates the repo and links it as `origin`):

```bash
gh repo create <your-repo-name> --private --source=. --remote=origin
```

**Or in the browser:** create an empty repository (no README, no .gitignore) at github.com/new, then link it:

```bash
git remote add origin https://github.com/<your-github-username>/<your-repo-name>.git
```

Check the link with `git remote -v`. You will make the first commit and push in step 7, once there is code to push.

Use a **private** repository while you learn. Keep passwords out of Git: the database password is created with `kubectl` in step 10.1 and never written into a file in the repository.

## Step 5: Write the Fiber API

### 5.1 `main.go`

This file defines the following endpoints:

| Method | Path | Description |
|--------|------|-------------|
| GET | `/todos` | List all todos |
| GET | `/todos/<id>` | Get one todo |
| POST | `/todos` | Create a todo (`title` required) |
| PUT (or PATCH) | `/todos/<id>` | Update a todo; only the fields you send change |
| DELETE | `/todos/<id>` | Delete a todo |
| GET | `/health` | Health check |

How it works:

- [Fiber](https://gofiber.io/) is the web framework and [GORM](https://gorm.io/) is the database library. `Todo` is a Go struct, and GORM maps it to the `todos` table.
- `c.BodyParser(&in)` reads the JSON request body into a struct.
- `todoInput` uses pointer fields (`*string`, `*bool`). A pointer is `nil` when the client didn't send that field, which is how `PUT` changes only the fields you send.
- Database settings come from the environment variables `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER` and `DB_PASSWORD`. Setting `DATABASE_URL` overrides them.
- `connectDB()` retries until Postgres is ready and `AutoMigrate` creates the table, so the pod survives starting before the database.
- GORM uses placeholders under the hood, so user input is never pasted into SQL.

This guide uses Fiber v2 (the `github.com/gofiber/fiber/v2` import path).

```go
package main

import (
	"fmt"
	"log"
	"os"
	"os/signal"
	"strconv"
	"syscall"
	"time"

	"github.com/gofiber/fiber/v2"
	"gorm.io/driver/postgres"
	"gorm.io/gorm"
)

// Todo is the database model. GORM stores it in a table called "todos".
type Todo struct {
	ID          uint   `json:"id" gorm:"primaryKey"`
	Title       string `json:"title" gorm:"not null"`
	Description string `json:"description"`
	Completed   bool   `json:"completed"`
}

// todoInput is the JSON body for create and update. Pointers let us tell
// "field not sent" (nil) apart from "sent as empty/false".
type todoInput struct {
	Title       *string `json:"title"`
	Description *string `json:"description"`
	Completed   *bool   `json:"completed"`
}

func getenv(key, fallback string) string {
	if v := os.Getenv(key); v != "" {
		return v
	}
	return fallback
}

// connectDB opens the database and creates the table.
// It retries because Postgres may still be starting up.
func connectDB() *gorm.DB {
	// DATABASE_URL wins if set (e.g. postgres://todo:todo@localhost:5432/todos)
	dsn := os.Getenv("DATABASE_URL")
	if dsn == "" {
		dsn = fmt.Sprintf("host=%s port=%s user=%s password=%s dbname=%s sslmode=disable",
			getenv("DB_HOST", "localhost"), getenv("DB_PORT", "5432"),
			getenv("DB_USER", "todo"), getenv("DB_PASSWORD", "todo"),
			getenv("DB_NAME", "todos"))
	}

	var db *gorm.DB
	var err error
	for attempt := 1; attempt <= 30; attempt++ {
		db, err = gorm.Open(postgres.Open(dsn), &gorm.Config{})
		if err == nil {
			err = db.AutoMigrate(&Todo{})
		}
		if err == nil {
			return db
		}
		log.Printf("Database not ready (attempt %d/30): %v", attempt, err)
		time.Sleep(2 * time.Second)
	}
	log.Fatal("Could not connect to the database")
	return nil
}

func errorJSON(c *fiber.Ctx, status int, msg string) error {
	return c.Status(status).JSON(fiber.Map{"error": msg})
}

func main() {
	db := connectDB()
	app := fiber.New()

	app.Get("/", func(c *fiber.Ctx) error {
		return c.JSON(fiber.Map{"service": "todo-api", "hostname": getenv("HOSTNAME", "unknown")})
	})

	app.Get("/health", func(c *fiber.Ctx) error {
		return c.JSON(fiber.Map{"status": "ok"})
	})

	// GET all todos
	app.Get("/todos", func(c *fiber.Ctx) error {
		todos := []Todo{}
		if err := db.Order("id").Find(&todos).Error; err != nil {
			return errorJSON(c, fiber.StatusInternalServerError, "database error")
		}
		return c.JSON(todos)
	})

	// GET one todo
	app.Get("/todos/:id", func(c *fiber.Ctx) error {
		var todo Todo
		if !findTodo(db, c.Params("id"), &todo) {
			return errorJSON(c, fiber.StatusNotFound, "todo not found")
		}
		return c.JSON(todo)
	})

	// POST (create) a todo
	app.Post("/todos", func(c *fiber.Ctx) error {
		var in todoInput
		if err := c.BodyParser(&in); err != nil {
			return errorJSON(c, fiber.StatusBadRequest, "invalid JSON body")
		}
		if in.Title == nil || *in.Title == "" {
			return errorJSON(c, fiber.StatusBadRequest, "title is required")
		}
		todo := Todo{Title: *in.Title}
		if in.Description != nil {
			todo.Description = *in.Description
		}
		if in.Completed != nil {
			todo.Completed = *in.Completed
		}
		if err := db.Create(&todo).Error; err != nil {
			return errorJSON(c, fiber.StatusInternalServerError, "database error")
		}
		return c.Status(fiber.StatusCreated).JSON(todo)
	})

	// PUT/PATCH (update) a todo - only the fields you send are changed
	update := func(c *fiber.Ctx) error {
		var todo Todo
		if !findTodo(db, c.Params("id"), &todo) {
			return errorJSON(c, fiber.StatusNotFound, "todo not found")
		}
		var in todoInput
		if err := c.BodyParser(&in); err != nil {
			return errorJSON(c, fiber.StatusBadRequest, "invalid JSON body")
		}
		if in.Title != nil {
			if *in.Title == "" {
				return errorJSON(c, fiber.StatusBadRequest, "title must be a non-empty string")
			}
			todo.Title = *in.Title
		}
		if in.Description != nil {
			todo.Description = *in.Description
		}
		if in.Completed != nil {
			todo.Completed = *in.Completed
		}
		if err := db.Save(&todo).Error; err != nil {
			return errorJSON(c, fiber.StatusInternalServerError, "database error")
		}
		return c.JSON(todo)
	}
	app.Put("/todos/:id", update)
	app.Patch("/todos/:id", update)

	// DELETE a todo
	app.Delete("/todos/:id", func(c *fiber.Ctx) error {
		id, err := strconv.ParseUint(c.Params("id"), 10, 32)
		if err != nil {
			return errorJSON(c, fiber.StatusNotFound, "todo not found")
		}
		result := db.Delete(&Todo{}, id)
		if result.Error != nil {
			return errorJSON(c, fiber.StatusInternalServerError, "database error")
		}
		if result.RowsAffected == 0 {
			return errorJSON(c, fiber.StatusNotFound, "todo not found")
		}
		return c.JSON(fiber.Map{"message": fmt.Sprintf("todo %d deleted", id)})
	})

	// Anything else is a 404
	app.Use(func(c *fiber.Ctx) error {
		return errorJSON(c, fiber.StatusNotFound, "not found")
	})

	// Kubernetes sends SIGTERM when stopping a pod
	go func() {
		stop := make(chan os.Signal, 1)
		signal.Notify(stop, syscall.SIGTERM, os.Interrupt)
		<-stop
		_ = app.Shutdown()
	}()

	if err := app.Listen(":" + getenv("PORT", "3000")); err != nil {
		log.Fatal(err)
	}
}

// findTodo loads a todo by its id string. It returns false if the id is not a
// number or no such todo exists.
func findTodo(db *gorm.DB, idStr string, todo *Todo) bool {
	id, err := strconv.ParseUint(idStr, 10, 32)
	if err != nil {
		return false
	}
	return db.First(todo, id).Error == nil
}
```

### 5.2 Dependencies: `go.mod` and `go.sum`

Don't write these by hand. Go generates them. You need Go 1.24 or newer installed. From the project folder run:

```bash
go mod init todo-api
go mod tidy
```

`go mod init` creates `go.mod` (the module name and Go version) and `go mod tidy` reads the imports in `main.go`, downloads Fiber, GORM and the Postgres driver, and records them in `go.mod` and `go.sum`. Commit both files. The Dockerfile copies them to download dependencies reproducibly.

### 5.3 `.gitignore`

```text
# .gitignore
/todo-api
*.exe
.env
```

## Step 6: Containerize the app

### 6.1 `Dockerfile`

A multi-stage build. The first stage compiles a static binary with the full Go toolchain. The second stage copies just that binary into a tiny [distroless](https://github.com/GoogleContainerTools/distroless) image that has no shell or package manager and runs as a non-root user. The result is a much smaller and safer image than a Python or Node one.

```dockerfile
# Dockerfile
# ---- Stage 1: build a static Go binary ----
FROM golang:1.24-alpine AS build
WORKDIR /src

# Download dependencies first so Docker can cache this layer
COPY go.mod go.sum ./
RUN go mod download

COPY main.go .
RUN CGO_ENABLED=0 go build -o /todo-api .

# ---- Stage 2: tiny runtime image, no shell, runs as non-root ----
FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /todo-api /todo-api

# The API listens on port 3000
EXPOSE 3000

ENTRYPOINT ["/todo-api"]
```

### 6.2 `.dockerignore`

```text
# .dockerignore
k8s/
helm/
argocd/
.github/
README.md
.git
```

### 6.3 Build the image for local testing

```bash
docker build -t todo-api .
```

On an Apple Silicon Mac this builds an `arm64` image, which runs fine on your Mac. It would **not** run on the cluster; step 8 builds the version for the cluster.

## Step 7: Test locally

Start a Postgres container (published on port 5432 so your machine can reach it):

```bash
docker network create todo-net

docker run -d --name todo-db --network todo-net -p 5432:5432 \
  -e POSTGRES_DB=todos -e POSTGRES_USER=todo -e POSTGRES_PASSWORD=todo \
  postgres:16-alpine
```

The app's defaults (`localhost:5432`, user `todo`, password `todo`, database `todos`) match this container.

Run the API on your machine:

```bash
go run .
```

In another terminal, try every endpoint:

```bash
curl -X POST localhost:3000/todos -H "Content-Type: application/json" \
  -d '{"title":"Buy milk","description":"2 litres"}'

curl localhost:3000/todos
curl localhost:3000/todos/1
curl -X PUT localhost:3000/todos/1 -H "Content-Type: application/json" -d '{"completed":true}'
curl -X PUT localhost:3000/todos/1 -H "Content-Type: application/json" -d '{"title":"Buy oat milk"}'
curl -X DELETE localhost:3000/todos/1
```

Stop the API with Ctrl+C. To test the container image itself instead, run it on the same Docker network as the database:

```bash
docker run -ti --network todo-net -p 3000:3000 -e DB_HOST=todo-db todo-api
```

Then run the same `curl` commands. Clean up when done:

```bash
docker rm -f todo-db && docker network rm todo-net
```

### 7.1 Make the first commit and push

Now that the code works, commit it and push it to GitHub:

```bash
git add .
git commit -m "Initial commit"
git push -u origin main
```

If `git push` asks you to log in over HTTPS, use the credentials from `gh auth login` (or a personal access token with `repo` scope).

## Step 8: Build a Linux image on your Mac and push it to DigitalOcean

### 8.1 Why this step exists

DigitalOcean's worker nodes are 64-bit x86 machines (`linux/amd64`). Apple Silicon Macs (M1, M2, M3, M4) are `arm64`. An image built the normal way on an M-series Mac is an arm64 image, and when Kubernetes starts it on an amd64 node the pod fails with `exec format error`. Check your Mac:

```bash
uname -m
```

`arm64` means Apple Silicon (you must build for amd64); `x86_64` means an Intel Mac (a normal build already works, but the commands below are still correct).

### 8.2 Build and push in one command

`docker buildx` is included with Docker Desktop. Make sure Docker Desktop is running, log in to the registry, and build for the cluster's platform:

```bash
doctl registry login

docker buildx build --platform linux/amd64 \
  -t registry.digitalocean.com/$REGISTRY_NAME/todo-api:v1 \
  --push .
```

- `--platform linux/amd64` is the important part: it builds a Linux x86 image no matter what your Mac is.
- `-t ...:v1` names and tags the image with the registry address, so Docker knows where to send it.
- `--push` uploads it as soon as it is built.

### 8.3 Or build first, push second

If you want a local copy of the amd64 image too:

```bash
docker buildx build --platform linux/amd64 --load \
  -t registry.digitalocean.com/$REGISTRY_NAME/todo-api:v1 .

docker push registry.digitalocean.com/$REGISTRY_NAME/todo-api:v1
```

(`--load` places the result in your local Docker. It works for a single platform only.)

### 8.4 Check the image is amd64 and in the registry

```bash
docker buildx imagetools inspect registry.digitalocean.com/$REGISTRY_NAME/todo-api:v1
doctl registry repository list-v2
```

The first command should list `Platform: linux/amd64`. The second shows the `todo-api` repository. You can also see it in the control panel under **Container Registry**.

### 8.5 Optional: an image for both Mac and cluster

To publish one tag that works on both architectures:

```bash
docker buildx build --platform linux/amd64,linux/arm64 \
  -t registry.digitalocean.com/$REGISTRY_NAME/todo-api:v1 --push .
```

This is slower, because one of the two builds runs under emulation, and is not needed for this tutorial.

### 8.6 Tags

This guide uses the tag `v1` by hand. Later, GitHub Actions tags every image with the Git commit SHA, so each deploy is traceable. Avoid relying on `latest`: Kubernetes cannot tell when it changed.

### 8.7 Optional: faster builds for Go

Docker Desktop on Apple Silicon runs `linux/amd64` builds through emulation, which makes `go build` noticeably slower. Go can cross-compile instead: the build stage runs natively on your Mac and only produces an amd64 binary. In the `Dockerfile`, change the first line of the build stage and the `go build` line so they read like this (keep the rest of your Dockerfile as it is):

```dockerfile
FROM --platform=$BUILDPLATFORM golang:1.24-alpine AS build
ARG TARGETOS TARGETARCH
# ... your existing COPY / go mod download lines ...
RUN CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH go build -o /app .
```

Look at your own `go build` line first: keep its output path and flags, and only add the `GOOS=$TARGETOS GOARCH=$TARGETARCH` variables. The runtime stage needs no change.

## Step 9: Let the cluster pull from your private registry

The registry is private, so the cluster needs credentials to pull images. In Kubernetes these are stored in a Secret of type `kubernetes.io/dockerconfigjson`, and a pod refers to it through `imagePullSecrets`. A Secret belongs to one namespace, and only pods in that namespace can use it. This guide deploys to the `default` namespace.

Make sure `kubectl` points at your cluster (`kubectl config current-context`) and `REGISTRY_NAME` is set.

### 9.1 Create the secret with kubectl

```bash
kubectl create secret docker-registry registry-$REGISTRY_NAME \
  --docker-server=registry.digitalocean.com \
  --docker-username=<your-do-api-token> \
  --docker-password=<your-do-api-token>
```

- `registry-$REGISTRY_NAME` is the secret's name. The Deployment and the Helm chart refer to exactly this name.
- `--docker-server` is the registry address, and the username and password are both a DigitalOcean API token (create one in the control panel under **API > Tokens**; use the least access that still lets the pull work, and test it in step 11).
- Add `-n <namespace>` to create it in another namespace.

To avoid pasting the token into your shell history, put it in a variable by typing it silently:

```bash
read -s DO_TOKEN
kubectl create secret docker-registry registry-$REGISTRY_NAME \
  --docker-server=registry.digitalocean.com \
  --docker-username=$DO_TOKEN \
  --docker-password=$DO_TOKEN
unset DO_TOKEN
```

Check it:

```bash
kubectl get secret registry-$REGISTRY_NAME
kubectl describe secret registry-$REGISTRY_NAME
```

The type should be `kubernetes.io/dockerconfigjson`.

### 9.2 Or let doctl create it

If you would rather not handle a token yourself, `doctl` can generate the same secret for you:

```bash
doctl registry kubernetes-manifest | kubectl apply -f -
kubectl get secret registry-$REGISTRY_NAME
```

`doctl registry kubernetes-manifest` prints a Secret manifest named `registry-<your-registry-name>`, and `kubectl apply -f -` creates it. Add `--namespace my-namespace` to the `doctl` command for another namespace. Use either 9.1 or 9.2, not both (if the secret exists, `kubectl create` says `AlreadyExists`; delete it with `kubectl delete secret registry-$REGISTRY_NAME` and try again).

### 9.3 How the pods use it

The Deployment (and the Helm chart) refer to the secret by name:

```yaml
imagePullSecrets:
  - name: registry-<your-registry-name>
```

Optionally, attach the secret to the namespace's default service account, so every pod in the namespace can pull without listing `imagePullSecrets`:

```bash
kubectl patch serviceaccount default \
  -p '{"imagePullSecrets": [{"name": "registry-'$REGISTRY_NAME'"}]}'
```

### 9.4 Alternative: let DigitalOcean wire up the cluster

DigitalOcean can also connect a registry to a cluster for you. See what your `doctl` version offers:

```bash
doctl kubernetes cluster registry --help
doctl kubernetes cluster registry add <your-cluster-name>
```

Check what it creates (`kubectl get secrets -A | grep registry`) before relying on it, and keep `imagePullSecrets` in your manifests either way. This guide uses the explicit method above because you can see exactly what it does.

### 9.5 Good to know

- The secret is created outside Git on purpose. It contains a credential, so it must not be committed. Argo CD does not delete it, because Argo only prunes resources that came from Git.
- If pods later fail with `ImagePullBackOff` and a `401`/`unauthorized` message in `kubectl describe pod`, the credential is wrong, expired or revoked. Delete the secret and create it again (9.1 or 9.2).
- The secret holds the token base64-encoded, not encrypted. Anyone who can read secrets in the namespace can recover it. Never paste the output of `kubectl get secret -o yaml` anywhere public.

## Step 10: Write the Kubernetes manifests

First create the database credentials with `kubectl` (10.1), then write three files in the `k8s/` folder. They are numbered so `kubectl apply -f k8s/` applies them in the right order.

### 10.1 Create the database secret with kubectl

The database user, password and name live in a Kubernetes Secret called `todo-db-secret`. You create it with a command instead of a YAML file, so the password never ends up in a file or in Git. Choose your own password:

```bash
kubectl create secret generic todo-db-secret \
  --from-literal=POSTGRES_DB=todos \
  --from-literal=POSTGRES_USER=todo \
  --from-literal=POSTGRES_PASSWORD='<choose-a-strong-password>'
```

To keep the password out of your shell history, read it silently instead:

```bash
read -s DB_PASSWORD
kubectl create secret generic todo-db-secret \
  --from-literal=POSTGRES_DB=todos \
  --from-literal=POSTGRES_USER=todo \
  --from-literal=POSTGRES_PASSWORD="$DB_PASSWORD"
unset DB_PASSWORD
```

Check it exists (and that the keys are there):

```bash
kubectl get secret todo-db-secret
kubectl describe secret todo-db-secret
```

How it is used (you will see these references in the files below):

- The Postgres StatefulSet loads all three keys as environment variables with `envFrom: secretRef: name: todo-db-secret`. Postgres uses them to create the database the first time it starts.
- The API Deployment reads each key with `secretKeyRef` and turns them into `DB_NAME`, `DB_USER` and `DB_PASSWORD`.
- The name `todo-db-secret` must match everywhere it is used.

Things to know:

- A Secret belongs to a namespace; pods can only use secrets from their own. This guide uses `default`.
- Postgres only reads the password the first time it initializes its volume. Changing the secret later does not change the database password.
- To change the secret later: `kubectl delete secret todo-db-secret`, then create it again, and restart the pods with `kubectl rollout restart deploy/todo-api`.
- Secret values are base64-encoded, not encrypted. Read one back with `kubectl get secret todo-db-secret -o jsonpath='{.data.POSTGRES_USER}' | base64 -d; echo`.
- Like the registry secret from step 9, it lives only in the cluster. Argo CD never deletes it, because it is not in Git.

### 10.2 `k8s/01-postgres.yaml`

A headless Service plus a single-replica StatefulSet running Postgres with a 1 GiB DigitalOcean block storage volume, so data survives pod restarts.

```yaml
# k8s/01-postgres.yaml
apiVersion: v1
kind: Service
metadata:
  name: todo-db
  labels:
    app: todo-db
spec:
  clusterIP: None          # headless service for the StatefulSet
  selector:
    app: todo-db
  ports:
    - name: postgres
      port: 5432
      targetPort: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: todo-db
spec:
  serviceName: todo-db
  replicas: 1
  selector:
    matchLabels:
      app: todo-db
  template:
    metadata:
      labels:
        app: todo-db
    spec:
      containers:
        - name: postgres
          image: postgres:16-alpine
          ports:
            - containerPort: 5432
              name: postgres
          envFrom:
            - secretRef:
                name: todo-db-secret
          env:
            # DO block storage mounts with a lost+found dir, so use a subdirectory
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
          readinessProbe:
            exec:
              command: ["sh", "-c", "pg_isready -U $POSTGRES_USER -d $POSTGRES_DB"]
            initialDelaySeconds: 5
            periodSeconds: 5
          resources:
            requests:
              cpu: 100m
              memory: 256Mi
            limits:
              memory: 512Mi
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: do-block-storage   # DOKS default
        resources:
          requests:
            storage: 1Gi
```

### How the StatefulSet names things

A Deployment gives its pods random names (`todo-api-6d9f7c5b8-x2k4q`). A StatefulSet gives its pods **stable, numbered** names: the StatefulSet is `todo-db`, so its single pod is called **`todo-db-0`**. With more replicas you would get `todo-db-1`, `todo-db-2`, and so on, and a restarted pod always comes back with the same name.

The same pattern applies to storage. The `volumeClaimTemplates` entry named `data` creates one volume claim per pod, named `<template>-<pod>`: the claim for `todo-db-0` is **`data-todo-db-0`**. The claim stays when the pod restarts, which is how the data survives.

| What | Name |
|------|------|
| StatefulSet | `todo-db` |
| Pod | `todo-db-0` |
| Volume claim (PVC) | `data-todo-db-0` |
| Headless Service | `todo-db` |
| Pod's own DNS name | `todo-db-0.todo-db` |

The API reaches the database with `DB_HOST=todo-db`. Because the Service is headless (`clusterIP: None`), that name resolves straight to the database pod. With one replica it is the same as using `todo-db-0.todo-db`.

Handy commands:

```bash
kubectl get pods -l app=todo-db                  # shows todo-db-0
kubectl logs todo-db-0                           # Postgres logs
kubectl get pvc                                  # shows data-todo-db-0
kubectl exec -it todo-db-0 -- psql -U todo -d todos -c "SELECT * FROM todos;"
```

### 10.3 `k8s/02-todo-api-deployment.yaml`

Runs 3 replicas of the API with readiness and liveness probes. Leave the `<your-registry-name>` placeholders (the `imagePullSecrets` name and the `image`) as they are. Step 11 replaces them with `sed`.

```yaml
# k8s/02-todo-api-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: todo-api
  labels:
    app: todo-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: todo-api
  template:
    metadata:
      labels:
        app: todo-api
    spec:
      imagePullSecrets:
        - name: registry-<your-registry-name>   # created by: doctl registry kubernetes-manifest
      containers:
        - name: todo-api
          image: registry.digitalocean.com/<your-registry-name>/todo-api:v1
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 3000
          env:
            - name: DB_HOST
              value: todo-db
            - name: DB_PORT
              value: "5432"
            - name: DB_NAME
              valueFrom:
                secretKeyRef:
                  name: todo-db-secret
                  key: POSTGRES_DB
            - name: DB_USER
              valueFrom:
                secretKeyRef:
                  name: todo-db-secret
                  key: POSTGRES_USER
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: todo-db-secret
                  key: POSTGRES_PASSWORD
          readinessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /
              port: 3000
            initialDelaySeconds: 15
            periodSeconds: 20
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              memory: 256Mi
```

### 10.4 `k8s/03-todo-api-service.yaml`

A `LoadBalancer` Service. DigitalOcean provisions a cloud load balancer that receives traffic on port 80 and routes it to port 3000 on the pods.

```yaml
# k8s/03-todo-api-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: todo-api
  labels:
    app: todo-api
spec:
  type: LoadBalancer      # DigitalOcean provisions a cloud load balancer
  selector:
    app: todo-api
  ports:
    - name: http
      port: 80
      targetPort: 3000
```

## Step 11: Deploy with kubectl

This is the plain way to deploy. Step 12 packages the same objects as a Helm chart.

### 11.1 Put your registry name into the manifest

Use `sed` to replace the placeholder with the value of `$REGISTRY_NAME`:

```bash
sed -i.bak "s/<your-registry-name>/$REGISTRY_NAME/g" k8s/02-todo-api-deployment.yaml
rm k8s/02-todo-api-deployment.yaml.bak
grep -n "$REGISTRY_NAME" k8s/02-todo-api-deployment.yaml
```

(`-i.bak` makes the command work on both macOS and Linux.) You should see two lines: the `imagePullSecrets` name and the `image`.

### 11.2 Apply everything

Both secrets must already exist: the registry pull secret from step 9 and `todo-db-secret` from step 10.1. Check with `kubectl get secrets`. Then:

```bash
kubectl apply -f k8s/
```

This creates:

- **StatefulSet + headless Service** `todo-db`: the Postgres database with persistent storage
- **Deployment** `todo-api`: 3 replicas of the Fiber API
- **Service** `todo-api` (type `LoadBalancer`): exposes the API to the internet

### 11.3 Watch it come up

```bash
kubectl get pods -w
kubectl get statefulset,deployment,svc,pvc
```

The API pods may restart once or twice while Postgres starts. That is normal; the app retries the database connection on startup. All pods should reach `Running` and `1/1` ready, including the database pod `todo-db-0` (see "How the StatefulSet names things" in step 10). Press Ctrl+C to stop watching.

### 11.4 Get the load balancer IP and test

```bash
kubectl get svc todo-api -w
```

Wait until `EXTERNAL-IP` shows an address (it shows `<pending>` for a minute or two). You can also check with:

```bash
doctl compute load-balancer list --format Name,Created,IP,Status
```

Then use the IP:

```bash
export API=http://<EXTERNAL-IP>

curl $API/
curl -X POST $API/todos -H "Content-Type: application/json" -d '{"title":"Deploy to DOKS"}'
curl $API/todos
curl $API/todos/1
curl -X PUT $API/todos/1 -H "Content-Type: application/json" -d '{"completed":true}'
curl -X PUT $API/todos/1 -H "Content-Type: application/json" -d '{"title":"Deployed!","completed":true}'
curl -X DELETE $API/todos/1
```

Call `curl $API/` several times. The `hostname` field cycles between pod names, showing requests are load balanced, while `/todos` always returns the same data because all pods share one database.

## Step 12: Package the app with Helm

You now have four YAML files that are almost identical for every environment. **Helm** is the package manager for Kubernetes: a *chart* is a folder of YAML *templates* with blanks in them, and a `values.yaml` file that fills in the blanks. One chart can be installed many times with different values, versioned, and rolled back as a unit.

| Helm word | Meaning |
|-----------|---------|
| Chart | The package: templates + default values |
| Values | The settings you can change (`values.yaml`, or `--set`) |
| Release | One installed copy of a chart in a cluster |
| Revision | A numbered version of a release; each upgrade adds one |

### 12.1 Create the chart folder

```bash
mkdir -p helm/todo-api/templates
```

The chart reuses exactly the objects from step 10 (except the database secret, which you already created with `kubectl` in step 10.1; the chart only refers to it by name through `db.existingSecret`). Only the changing parts become `{{ .Values.something }}` blanks: the replica count, image, port, database settings and so on.

### 12.2 The chart files

#### `helm/todo-api/Chart.yaml`

Describes the chart.

```yaml
# helm/todo-api/Chart.yaml
apiVersion: v2
name: todo-api
description: A todo CRUD API with a PostgreSQL database
type: application
version: 0.1.0        # version of the chart itself; bump it when the chart changes
appVersion: "1.0.0"   # version of the app inside (informational)
```

#### `helm/todo-api/values.yaml`

All the settings in one place. Everything the templates need is here.

```yaml
# helm/todo-api/values.yaml
# Every value here can be overridden: helm install --set replicaCount=5
# or by editing this file and running helm upgrade.

replicaCount: 3

image:
  # <your-registry-name> is replaced with sed (see step 12.3)
  repository: registry.digitalocean.com/<your-registry-name>/todo-api
  # CI rewrites this line with the commit SHA on every build
  tag: "v1"
  pullPolicy: IfNotPresent

# The registry pull secret from step 9
imagePullSecret: registry-<your-registry-name>

# The port your app listens on inside the container
containerPort: 3000

service:
  type: LoadBalancer
  port: 80

db:
  # Name of the Secret you create with kubectl in step 10.1.
  # It holds POSTGRES_DB, POSTGRES_USER and POSTGRES_PASSWORD.
  # The chart only refers to it; no password is stored in this file or in Git.
  existingSecret: todo-db-secret
  image: postgres:16-alpine
  storage: 1Gi
  storageClass: do-block-storage

resources:
  cpuRequest: 100m
  memoryRequest: 128Mi
  memoryLimit: 256Mi
```

#### `helm/todo-api/templates/postgres.yaml`

```yaml
# helm/todo-api/templates/postgres.yaml
apiVersion: v1
kind: Service
metadata:
  name: todo-db
  labels:
    app: todo-db
spec:
  clusterIP: None          # headless service for the StatefulSet
  selector:
    app: todo-db
  ports:
    - name: postgres
      port: 5432
      targetPort: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: todo-db
spec:
  serviceName: todo-db
  replicas: 1
  selector:
    matchLabels:
      app: todo-db
  template:
    metadata:
      labels:
        app: todo-db
    spec:
      containers:
        - name: postgres
          image: {{ .Values.db.image | quote }}
          ports:
            - containerPort: 5432
              name: postgres
          envFrom:
            - secretRef:
                name: {{ .Values.db.existingSecret }}
          env:
            # DO block storage mounts with a lost+found dir, so use a subdirectory
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
          readinessProbe:
            exec:
              command: ["sh", "-c", "pg_isready -U $POSTGRES_USER -d $POSTGRES_DB"]
            initialDelaySeconds: 5
            periodSeconds: 5
          resources:
            requests:
              cpu: 100m
              memory: 256Mi
            limits:
              memory: 512Mi
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: {{ .Values.db.storageClass }}
        resources:
          requests:
            storage: {{ .Values.db.storage }}
```

#### `helm/todo-api/templates/deployment.yaml`

```yaml
# helm/todo-api/templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: todo-api
  labels:
    app: todo-api
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: todo-api
  template:
    metadata:
      labels:
        app: todo-api
    spec:
      imagePullSecrets:
        - name: {{ .Values.imagePullSecret }}
      containers:
        - name: todo-api
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - containerPort: {{ .Values.containerPort }}
          env:
            - name: DB_HOST
              value: todo-db
            - name: DB_PORT
              value: "5432"
            - name: DB_NAME
              valueFrom:
                secretKeyRef:
                  name: {{ .Values.db.existingSecret }}
                  key: POSTGRES_DB
            - name: DB_USER
              valueFrom:
                secretKeyRef:
                  name: {{ .Values.db.existingSecret }}
                  key: POSTGRES_USER
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: {{ .Values.db.existingSecret }}
                  key: POSTGRES_PASSWORD
          readinessProbe:
            httpGet:
              path: /health
              port: {{ .Values.containerPort }}
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /
              port: {{ .Values.containerPort }}
            initialDelaySeconds: 15
            periodSeconds: 20
          resources:
            requests:
              cpu: {{ .Values.resources.cpuRequest }}
              memory: {{ .Values.resources.memoryRequest }}
            limits:
              memory: {{ .Values.resources.memoryLimit }}
```

#### `helm/todo-api/templates/service.yaml`

```yaml
# helm/todo-api/templates/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: todo-api
  labels:
    app: todo-api
spec:
  type: {{ .Values.service.type }}
  selector:
    app: todo-api
  ports:
    - name: http
      port: {{ .Values.service.port }}
      targetPort: {{ .Values.containerPort }}
```

#### `helm/todo-api/templates/NOTES.txt`

Text Helm prints after an install. Optional, but friendly.

```text
{{- /* helm/todo-api/templates/NOTES.txt : printed after helm install */ -}}
todo-api is installed.

Get the load balancer IP (it shows <pending> for a minute or two):
  kubectl get svc todo-api -w

Then try:  curl http://<EXTERNAL-IP>/todos
```

How to read a template: `{{ .Values.replicaCount }}` means "the value of `replicaCount` from `values.yaml`", and `{{ .Values.db.image | quote }}` means the same but wrapped in quotes so YAML treats it as text. Everything outside `{{ }}` is ordinary Kubernetes YAML. Labels, selectors and Service names are deliberately **not** blanks, because they must match each other (see the Deployment's `selector.matchLabels` and the Service's `selector`).

### 12.3 Put your registry name into the chart

```bash
sed -i.bak "s/<your-registry-name>/$REGISTRY_NAME/g" helm/todo-api/values.yaml
rm helm/todo-api/values.yaml.bak
grep -n "$REGISTRY_NAME" helm/todo-api/values.yaml
```

You should see two lines: `image.repository` and `imagePullSecret`.

### 12.4 Check the chart before installing

```bash
helm lint helm/todo-api
helm template todo-api helm/todo-api
```

- `helm lint` looks for mistakes in the chart.
- `helm template` prints the final YAML that would be sent to the cluster, without installing anything. Read it: it should look just like your files from step 10.

You can also ask Kubernetes to validate it without creating anything:

```bash
helm template todo-api helm/todo-api | kubectl apply --dry-run=server -f -
```

### 12.5 Switch from kubectl to Helm

A resource can only be owned by one tool. Helm refuses to install objects that `kubectl apply` created earlier, so remove them first. The database **volume is kept** (a StatefulSet's PVC survives its deletion), so the new Postgres reconnects to the same data. The secrets are kept too, because `kubectl delete -f k8s/` only deletes what is in those files:

```bash
kubectl delete -f k8s/
kubectl get pvc          # data-todo-db-0 is still there
kubectl get secrets      # todo-db-secret and the registry secret are still there
```

Now install the chart:

```bash
helm install todo-api helm/todo-api
```

`todo-api` is the release name. Helm creates all objects and prints `NOTES.txt`. Look at the release:

```bash
helm list
helm status todo-api
kubectl get pods
kubectl get svc todo-api -w
```

The load balancer is new, so it has a new IP. Repeat the `curl` tests from step 11.4 with the new address.

### 12.6 Change something with helm upgrade

Change a value on the command line:

```bash
helm upgrade todo-api helm/todo-api --set replicaCount=5
kubectl get pods
```

Or edit `values.yaml` and run `helm upgrade todo-api helm/todo-api`. To keep earlier `--set` values, add `--reuse-values`.

Each upgrade creates a new revision, and you can go back:

```bash
helm history todo-api
helm rollback todo-api 1
```

### 12.7 Package the chart (optional)

```bash
helm package helm/todo-api
```

This produces `todo-api-0.1.0.tgz`, a single versioned file you can share, attach to a release, or host in a chart repository. Argo CD does not need it: in step 13 it reads the chart folder straight from Git.

### 12.8 Commit the chart

```bash
git add helm k8s
git commit -m "Add Helm chart"
git push
```

## Step 13: GitOps with Argo CD and Helm

So far you ran `kubectl` and `helm` yourself. With GitOps, Git becomes the source of truth and the cluster follows it:

```
git push (code changed)
   -> GitHub Actions builds the linux/amd64 image, pushes it to DOCR,
      and commits the new tag into helm/todo-api/values.yaml
   -> Argo CD sees the new commit, renders the Helm chart and syncs the cluster
   -> Kubernetes does a rolling update of the todo-api pods
```

Argo CD only watches Git. It does not build images. That is why the GitHub Actions workflow is needed: it turns "code changed" into "chart values changed".

### 13.1 Install Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd -w
```

Wait until all pods are `Running`. The install adds the Argo CD custom resource definitions (CRDs), including `Application`.

### 13.2 Hand the release over to Argo CD

Argo CD will deploy the chart itself (it runs `helm template` internally and applies the result), so remove the copy you installed by hand. The database volume is kept again:

```bash
helm uninstall todo-api
```

If the repository is private, give Argo CD access first, in its UI under **Settings > Repositories** (step 13.5), using a GitHub personal access token.

### 13.3 Create the Argo CD Application

`Application` is the Argo CD custom resource that says "keep this cluster in sync with this Git path". Here the path is a Helm chart.

#### `argocd/application.yaml`

Replace `<your-github-username>` and `<your-repo-name>` with your own values.

```yaml
# argocd/application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: todo-api
  namespace: argocd          # Argo CD Applications live in the argocd namespace
spec:
  project: default

  # Where the chart lives: the helm/todo-api folder of your Git repo
  source:
    repoURL: https://github.com/<your-github-username>/<your-repo-name>.git
    targetRevision: main
    path: helm/todo-api
    helm:
      releaseName: todo-api  # the name Helm gives this release
      valueFiles:
        - values.yaml        # relative to the chart folder

  # Where to deploy it: the cluster Argo CD itself runs in
  destination:
    server: https://kubernetes.default.svc
    namespace: default

  syncPolicy:
    automated:
      prune: true            # delete cluster resources that were removed from the chart
      selfHeal: true         # undo manual changes made with kubectl
```

- `source.path: helm/todo-api` tells Argo CD the folder is a Helm chart, and it deploys what the chart renders.
- `helm.valueFiles` lists the values files to use. You could add `values-prod.yaml` here for a second environment.
- `automated` turns on automatic sync, so every new commit is deployed without anyone clicking Sync.
- `prune: true` deletes cluster resources you remove from the chart; `selfHeal: true` reverts manual changes made with `kubectl`, so Git always wins.

This file lives in `argocd/`, outside the chart, on purpose: Argo CD must not manage its own Application.

Apply it once:

```bash
kubectl apply -f argocd/application.yaml
kubectl get application -n argocd
```

### 13.4 Create the GitHub Actions workflow

#### `.github/workflows/deploy.yaml`

```yaml
# .github/workflows/deploy.yaml
name: build-and-update-manifest

# Runs only when application code changes. The commit this workflow makes
# touches helm/ only, so it does not trigger itself again.
on:
  push:
    branches: [main]
    paths:
      - main.go
      - go.mod
      - go.sum
      - Dockerfile

permissions:
  contents: write            # lets the workflow commit the new image tag

concurrency:
  group: deploy
  cancel-in-progress: false

env:
  REGISTRY: registry.digitalocean.com/<your-registry-name>
  IMAGE: todo-api

jobs:
  build-and-update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install doctl
        uses: digitalocean/action-doctl@v2
        with:
          token: ${{ secrets.DIGITALOCEAN_ACCESS_TOKEN }}

      - name: Log in to DigitalOcean Container Registry
        run: doctl registry login --expiry-seconds 1200

      - name: Build and push image (tagged with the commit SHA)
        run: |
          docker build --platform linux/amd64 -t "$REGISTRY/$IMAGE:$GITHUB_SHA" .
          docker push "$REGISTRY/$IMAGE:$GITHUB_SHA"

      - name: Point the Helm chart at the new image
        run: |
          sed -i "s|^  tag: .*|  tag: \"$GITHUB_SHA\"|" helm/todo-api/values.yaml

      - name: Commit and push the manifest change
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add helm/todo-api/values.yaml
          git commit -m "deploy: $IMAGE ${GITHUB_SHA::7}" || exit 0
          git pull --rebase origin main
          git push origin main
```

What it does, step by step:

1. Checks out the code and logs in to DigitalOcean with a token stored as a secret.
2. Builds the image for `linux/amd64` (GitHub's runners are already amd64; the flag makes it explicit) and pushes it tagged with the commit SHA.
3. Rewrites the `tag:` line in `helm/todo-api/values.yaml` with that SHA.
4. Commits and pushes that change. Argo CD then sees a new commit and deploys it.

The workflow runs only when code files change (`paths:`). Its own commit changes only `helm/`, so it does not trigger itself in a loop.

Add your DigitalOcean API token to the repository so the workflow can push to the registry. Create a **new** token (do not reuse your laptop one) with read and write access, then in GitHub go to **Settings > Secrets and variables > Actions > New repository secret**, name it `DIGITALOCEAN_ACCESS_TOKEN` and paste it. Or with the CLI:

```bash
gh secret set DIGITALOCEAN_ACCESS_TOKEN
```

Put your registry name into the workflow with `sed`:

```bash
sed -i.bak "s/<your-registry-name>/$REGISTRY_NAME/g" .github/workflows/deploy.yaml
rm .github/workflows/deploy.yaml.bak
grep -n "REGISTRY:" .github/workflows/deploy.yaml
```

Edit `argocd/application.yaml` so the `repoURL` is correct, then commit and push everything (including the chart with your registry name):

```bash
git add argocd .github helm .dockerignore
git commit -m "Add Argo CD application and CI workflow"
git push
```

### 13.5 Open the Argo CD UI

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open https://localhost:8080 (accept the self-signed certificate warning). The username is `admin`. Get the initial password with:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

You should see the `todo-api` application as **Synced** and **Healthy**, with the Deployment, StatefulSet and Services drawn as a tree. The two secrets you created with `kubectl` are not part of it, because they are not in Git. For a private repository, add it under **Settings > Repositories > Connect Repo** with HTTPS and a GitHub personal access token.

Get the new load balancer IP with `kubectl get svc todo-api` and set `API` again.

### 13.6 Try it: change the code and push

Edit `main.go`, for example change the `/` route to return an extra field:

```go
return c.JSON(fiber.Map{"service": "todo-api", "version": 2, "hostname": getenv("HOSTNAME", "unknown")})
```

Then push:

```bash
git add main.go
git commit -m "Add version to index response"
git push
```

Now watch it deploy itself:

1. **GitHub > Actions**: the workflow builds the image and changes the `image.tag` line in `helm/todo-api/values.yaml`.
2. **Argo CD UI** (or `kubectl get pods -w`): within about three minutes Argo CD notices the commit, shows **OutOfSync**, syncs, and the pods roll over to the new image.
3. `curl $API/` shows the new `version` field.

Argo CD checks Git every three minutes by default. For instant syncs, add a GitHub webhook pointing at `https://<argocd-host>/api/webhook`.

## Step 14: Scale, update and roll back with Git

With `selfHeal` on, Argo CD reverts changes made directly with `kubectl scale`, `kubectl set image` or `helm upgrade`. Make every change in Git instead.

**Scale:** edit `replicaCount` in `helm/todo-api/values.yaml`, then push.

```bash
sed -i.bak 's/^replicaCount: .*/replicaCount: 6/' helm/todo-api/values.yaml
rm helm/todo-api/values.yaml.bak
git commit -am "Scale todo-api to 6 replicas"
git push
```

**Deploy new code:** change `main.go` and push, as in step 13.6.

**Roll back:** revert the commit that broke things. Argo CD deploys the previous state.

```bash
git revert HEAD
git push
```

Argo CD's UI also has a **History and Rollback** view. Remember that with automated sync a UI rollback is undone by the next sync unless you also revert in Git.

## Step 15: Clean up

Remove everything (this also deletes the load balancer):

```bash
kubectl delete -f argocd/application.yaml   # Argo CD deletes the app's resources
kubectl delete pvc data-todo-db-0           # the database volume claim (StatefulSet todo-db, pod todo-db-0)
kubectl delete secret registry-$REGISTRY_NAME todo-db-secret
kubectl delete namespace argocd             # removes Argo CD itself
```

If you only used `helm install` (no Argo CD), use `helm uninstall todo-api` instead of the first line. If you only used `kubectl`, use `kubectl delete -f k8s/`.

Delete the cluster and registry when finished so you stop paying for them:

```bash
doctl kubernetes cluster delete <your-cluster-name>
doctl registry delete $REGISTRY_NAME
```

In the control panel, also check **Networking > Load Balancers** and **Volumes** to make sure nothing is left over, and delete the API tokens you created if you no longer need them.

## Troubleshooting

- **`exec format error` in pod logs** (`kubectl logs <pod>`): the image was built for the wrong CPU architecture, almost always an Apple Silicon build without `--platform linux/amd64`. Rebuild and push with step 8.2, use a new tag, and redeploy.
- **`ImagePullBackOff` / `ErrImagePull`**: run `kubectl describe pod <pod>` and read the event. `unauthorized` means the pull secret is missing or stale (step 9). `not found` means the image name or tag is wrong or was never pushed (`doctl registry repository list-v2`).
- **`no match for platform in manifest`**: same cause as `exec format error`: the pushed image has no amd64 version.
- **Secret not found**: pull secrets are per namespace. Create it in the namespace the pods run in.
- **API pods `CrashLoopBackOff`**: check `kubectl logs deploy/todo-api`. Usually the database isn't ready yet, the secret `todo-db-secret` is missing (the pod shows `CreateContainerConfigError`), or the password differs from the one Postgres was first started with.
- **`EXTERNAL-IP` stuck on `<pending>`**: load balancer provisioning can take a few minutes.
- **Postgres pod pending**: check `kubectl get pvc`; the volume must be `Bound`.
- **`secret "todo-db-secret" not found` / `CreateContainerConfigError`**: create the database secret first (step 10.1), in the same namespace as the pods.
- **Postgres password authentication fails**: the database volume was created with an earlier password, and changing the secret does not change it. Recreate the secret with the original password, or delete the PVC (`kubectl delete pvc data-todo-db-0`) to start with an empty database.
- **`helm install` says a resource already exists and cannot be imported**: `kubectl` created it earlier. Run `kubectl delete -f k8s/` first (step 12.5).
- **`helm lint` or `helm template` reports a YAML error**: look at the line number it gives. A missing space after `{{` or a wrong indent is the usual cause.
- **Argo CD shows `Unknown`, `ComparisonError` or a repository error**: the repo URL in `argocd/application.yaml` is wrong, the path is not `helm/todo-api`, or the repo is private and needs credentials in Argo CD.
- **Argo CD says `OutOfSync` forever for the Deployment or StatefulSet**: another tool owns it. Delete the leftover `kubectl`/`helm` copy (step 13.2).
- **Workflow fails at the push step**: in GitHub, check **Settings > Actions > General > Workflow permissions** allows read and write.
- **Workflow fails at registry login**: the `DIGITALOCEAN_ACCESS_TOKEN` secret is missing or the token is read-only.
- **A `kubectl` or `helm upgrade` change keeps disappearing**: that is `selfHeal` working. Make the change in Git.

## Production notes

This API intentionally has no authentication. Before exposing it publicly for real use, add auth, put it behind HTTPS (an ingress controller such as Traefik with cert-manager; the `ingress-nginx` controller has been retired, so choose a maintained one), and consider a managed DigitalOcean database instead of an in-cluster Postgres.

The database password and registry credential are created with `kubectl` and kept out of Git. For a team, manage them with Sealed Secrets or External Secrets so they are still reproducible. Deploy with `helm`/Argo CD from a private repository, pin the Argo CD install to a specific version instead of `stable`, and use a separate token per use (laptop, CI) so you can revoke each one on its own.