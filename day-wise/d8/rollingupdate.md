# Rolling Updates and Blue/Green Deployments: a Tiny Flask API on AWS Auto Scaling and DigitalOcean Kubernetes

One very small API, released twice ("version one", then "version two"), and deployed four ways so you can *see* the difference between a **rolling update** and a **blue/green deployment**:

| Part | Platform | Strategy |
|------|----------|----------|
| 4 to 6 | AWS: custom VPC, ALB, Launch Template, Auto Scaling Group | **Rolling update** (Instance Refresh) |
| 7 | AWS: same VPC and ALB | **Blue/green** (two ASGs, weighted target groups) |
| 8 to 9 | DigitalOcean Kubernetes (DOKS), image from your public Docker Hub repo | **Rolling update** (Deployment) |
| 10 | DOKS | **Blue/green** (two Deployments, Service selector switch) |

Code lives on **GitHub**. **GitHub Actions** runs the tests and publishes the Docker image. AWS and DigitalOcean are driven from their **web consoles**. The one unavoidable exception is `kubectl`, because the DigitalOcean console cannot apply YAML (see section 8).

**Conventions**

- `UPPER_CASE` words (like `YOUR_GITHUB_USER`, `ALB_DNS_NAME`) are placeholders you replace.
- AWS region used throughout: **ap-south-1 (Mumbai)**. Any region works; keep Availability Zone letters consistent.
- Commands are for macOS/Linux/Git Bash. On Windows PowerShell, use the Python `watch.py` script from section 2 instead of shell loops.
- Everything here costs money while it exists. Section 11 lists what to delete.

---

## Table of contents

1. [Rolling update vs blue/green in plain words](#1-rolling-update-vs-bluegreen-in-plain-words)
2. [The app: a two-route Flask API](#2-the-app-a-two-route-flask-api)
3. [GitHub, tags, GitHub Actions and Docker Hub](#3-github-tags-github-actions-and-docker-hub)
4. [AWS: build the network from scratch](#4-aws-build-the-network-from-scratch)
5. [AWS: launch template, target group, load balancer, ASG (version one goes live)](#5-aws-launch-template-target-group-load-balancer-asg-version-one-goes-live)
6. [AWS: rolling update with Instance Refresh (manual, then automated)](#6-aws-rolling-update-with-instance-refresh-manual-then-automated)
7. [AWS: blue/green deployment](#7-aws-bluegreen-deployment)
8. [DigitalOcean Kubernetes: create the cluster](#8-digitalocean-kubernetes-create-the-cluster)
9. [Kubernetes: rolling update](#9-kubernetes-rolling-update)
10. [Kubernetes: blue/green deployment](#10-kubernetes-bluegreen-deployment)
11. [Comparison, cleanup and troubleshooting](#11-comparison-cleanup-and-troubleshooting)

---

## 1. Rolling update vs blue/green in plain words

You have version one running and want to release version two **without downtime**.

### Rolling update: replace servers a few at a time

```
Start:     [v1] [v1] [v1]
Step 1:    [v2] [v1] [v1]      <- one new server is added, checked healthy,
Step 2:    [v2] [v2] [v1]         then one old server is removed
Done:      [v2] [v2] [v2]
```

- No extra full set of servers is needed.
- For a while **both versions answer requests** (you will see "one" and "two" mixed). Your app must tolerate that.
- Rolling back means rolling forward again with the old version, which takes as long as the update.

### Blue/green: build a whole second environment, then switch

```
Blue  (live)  : [v1] [v1] [v1]  <- 100% of traffic
Green (idle)  : [v2] [v2] [v2]  <- you test it privately first

switch the load balancer:   Blue 0%   Green 100%

Rollback = switch back (seconds), Blue is still running.
```

- You pay for **two full environments** while both exist.
- Users see only one version at a time, and you can test green before anyone uses it.
- Rollback is a single switch, not a new rollout.
- Putting a small share of traffic on green first (say 10%) is called a **canary**.

| | Rolling update | Blue/green |
|---|----------------|------------|
| Extra capacity during release | Little (maybe +1 server) | A full second copy |
| Two versions live at once | Yes, mixed | No (except during a canary) |
| Test new version before users see it | Not really | Yes |
| Rollback speed | Slow (another rollout) | Fast (switch back) |
| Complexity | Low | Medium |

---

## 2. The app: a two-route Flask API

```
version-api/
├── app.py
├── requirements.txt
├── watch.py
├── Dockerfile
├── .dockerignore
├── .gitignore
├── tests/
│   └── test_app.py
└── .github/
    └── workflows/
        ├── ci.yml
        ├── deploy-aws-rolling.yml     (added in section 6.9)
        └── docker-publish.yml
```

**app.py**

```python
import socket

from flask import Flask, jsonify

app = Flask(__name__)

VERSION = "one"          # <- the ONLY line we change to release version two


@app.get("/health")
def health():
    return jsonify(status="ok")


@app.get("/version")
def version():
    return jsonify(
        message=f"Hey, I am API version {VERSION}",
        version=VERSION,
        host=socket.gethostname(),      # which server / pod answered
    )
```

- **`/health`** is for load balancers and Kubernetes. It must be fast and must not depend on anything else.
- **`/version`** tells you *which version* and *which machine* answered. During a rollout, this is how you watch the change happen.

**requirements.txt**

```
Flask==3.0.3
gunicorn==23.0.0
```

**.gitignore**

```
venv/
__pycache__/
.pytest_cache/
```

**tests/test_app.py**

```python
from app import app


def test_health():
    r = app.test_client().get("/health")
    assert r.status_code == 200
    assert r.get_json()["status"] == "ok"


def test_version():
    r = app.test_client().get("/version")
    assert r.status_code == 200
    assert r.get_json()["message"].startswith("Hey, I am API version")
```

**watch.py** (works on every OS; prints one line per second, and an `ERROR` line if a request fails, which is how you spot downtime)

```python
import json
import sys
import time
import urllib.request

base = sys.argv[1].rstrip("/")
if not base.startswith("http"):
    base = "http://" + base
url = base + "/version"

while True:
    stamp = time.strftime("%H:%M:%S")
    try:
        with urllib.request.urlopen(url, timeout=3) as resp:
            data = json.load(resp)
        print(stamp, data["version"].ljust(4), data["host"])
    except Exception as exc:
        print(stamp, "ERROR", exc)
    time.sleep(1)
```

### Run it locally

```bash
python3 -m venv venv
source venv/bin/activate              # Windows: venv\Scripts\activate
pip install -r requirements.txt pytest
pytest -q                              # 2 passed
gunicorn --bind 127.0.0.1:5000 app:app
```

In another terminal:

```bash
curl http://127.0.0.1:5000/health
curl http://127.0.0.1:5000/version
# {"host":"your-laptop","message":"Hey, I am API version one","version":"one"}
```

---

## 3. GitHub, tags, GitHub Actions and Docker Hub

### 3.1 Why tags?

Both platforms need to ask "which version?" in a way that never changes under you:

- **AWS** instances will `git clone --branch v1` or `--branch v2` (a **Git tag** is a permanent name for one commit).
- **Kubernetes** pulls `YOUR_DOCKERHUB_USER/version-api:v1` or `:v2` (a **Docker image tag**).

So one Git tag, `v1`, produces both: the code at that tag for AWS, and (through GitHub Actions) the image `version-api:v1` for Kubernetes. Using fixed tags rather than `latest` is what makes rollouts and rollbacks predictable.

### 3.2 Docker Hub (do this in the browser)

1. Sign in at <https://hub.docker.com>.
2. **Repositories -> Create repository**: name `version-api`, visibility **Public**. (Kubernetes will pull it with no credentials, which is why it must be public.)
3. **Account settings -> Personal access tokens -> Generate new token**: description `github-actions`, permissions **Read & Write**. **Copy the token now**; it is shown once.

### 3.3 GitHub repository and secrets

1. Create a **public** repository `version-api` on GitHub. (Public so that EC2 instances can clone it without credentials.)
2. **Settings -> Secrets and variables -> Actions -> New repository secret**, twice:

| Name | Value |
|------|-------|
| `DOCKERHUB_USERNAME` | your Docker Hub username |
| `DOCKERHUB_TOKEN` | the token you just created |

### 3.4 The Dockerfile

**Dockerfile**

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

# Run as a normal user, not root
RUN useradd -m -u 10001 appuser
USER 10001

EXPOSE 5000
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "app:app"]
```

**.dockerignore**

```
venv/
__pycache__/
tests/
.git/
.github/
```

### 3.5 The two workflows

GitHub Actions reads YAML files in `.github/workflows/`.

**.github/workflows/ci.yml** (runs the tests on every push to `main` and every pull request)

```yaml
name: ci

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt pytest
      - run: pytest -q
```

**.github/workflows/docker-publish.yml** (runs only when you push a tag that starts with `v`)

```yaml
name: docker-publish

on:
  push:
    tags: ["v*"]

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: docker/setup-buildx-action@v3

      - uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ secrets.DOCKERHUB_USERNAME }}/version-api:${{ github.ref_name }}
```

`github.ref_name` is the tag name, so pushing Git tag `v1` publishes image `version-api:v1`. (GitHub hides your username in log output as `***`; that is normal.)

### 3.6 Release version one

```bash
git init
git branch -M main
git add .
git commit -m "version one"
git remote add origin https://github.com/YOUR_GITHUB_USER/version-api.git
git push -u origin main

git tag v1
git push origin v1
```

Open the repository's **Actions** tab: `ci` ran for the push, and `docker-publish` ran for the tag. When it is green, Docker Hub shows `version-api:v1`.

### 3.7 Release version two (do this later, when a section tells you to)

You will come back to this at the start of sections 6, 7, 9 and 10. Doing it once up front is fine too, as long as `v1` is already tagged:

```bash
# in app.py change:   VERSION = "one"   ->   VERSION = "two"
git add app.py
git commit -m "version two"
git push

git tag v2
git push origin v2
```

After this, `git clone --branch v1` still gives version one and `--branch v2` gives version two, and Docker Hub has both `v1` and `v2` images. Check both tags exist before moving on.

> **Tip:** to check any tag locally without deploying: `git checkout v1 && python -c "import app; print(app.VERSION)"`, then `git checkout main`.

---

## 4. AWS: build the network from scratch

### 4.1 Do we need a NAT gateway? (the decision)

The load balancer must be reachable from the internet, so it lives in **public** subnets and needs an **Internet Gateway (IGW)**. The real question is where the **servers** go.

When a new server boots, our user data script has to reach the internet to run `apt`, `git clone` from GitHub, and `pip install`. A server in a **private** subnet has no route to the internet unless you add a **NAT gateway** (billed per hour plus per GB) or a set of VPC endpoints. For a short lesson that is wasted money.

So this guide uses the cheapest design that is still safe:

| Piece | Where | Why |
|-------|-------|-----|
| Application Load Balancer | Public subnets | Must face the internet |
| EC2 instances (the ASG) | **Public subnets, with public IPs, but a security group that only accepts the load balancer** | They can reach GitHub and PyPI through the IGW with **no NAT**. Nobody can reach them directly, because the security group allows port 5000 only from the load balancer |
| Private subnets | Created, kept **empty** | Ready for later. To move the servers into them you would add a NAT gateway (or bake an AMI and use VPC endpoints) |
| NAT gateway | **Not created** | Not needed |

You still get the full routing picture, and the "public IP" on the instances does not make them exposed: a public IP with a closed security group is closed.

### 4.2 The addressing plan

| Subnet | AZ | CIDR | Use |
|--------|----|------|-----|
| `public-a` | ap-south-1a | `10.0.0.0/24` | ALB + instances |
| `public-b` | ap-south-1b | `10.0.1.0/24` | ALB + instances |
| `private-a` | ap-south-1a | `10.0.2.0/24` | empty (for later) |
| `private-b` | ap-south-1b | `10.0.3.0/24` | empty (for later) |

VPC: `10.0.0.0/16`. Each `/24` has 256 addresses (AWS keeps 5 of them, so 251 are usable). Two AZs mean one data-center failure does not take everything down. The ALB requires subnets in at least two AZs.

```
                    Internet
                       |
               [ Internet Gateway ]
                       |
   VPC 10.0.0.0/16     |
   +-------------------+------------------------+
   | public-a 10.0.0.0/24    public-b 10.0.1.0/24
   |  [ALB node] [EC2]        [ALB node] [EC2]   |
   |                                              |
   | private-a 10.0.2.0/24   private-b 10.0.3.0/24
   |  (empty)                 (empty)             |
   +----------------------------------------------+
```

### 4.3 Create it in the console

Open the **VPC** service with the region set to **Asia Pacific (Mumbai) ap-south-1**.

**Step 1. VPC.** *Your VPCs -> Create VPC -> VPC only.* Name `version-vpc`, IPv4 CIDR manual `10.0.0.0/16`, no IPv6, tenancy Default. Create.

Then select it -> *Actions -> Edit VPC settings -> Enable DNS hostnames* -> Save.

**Step 2. Subnets.** *Subnets -> Create subnet*, choose `version-vpc`, then use *Add new subnet* to add all four:

| Name | AZ | CIDR |
|------|----|------|
| `public-a` | ap-south-1a | `10.0.0.0/24` |
| `public-b` | ap-south-1b | `10.0.1.0/24` |
| `private-a` | ap-south-1a | `10.0.2.0/24` |
| `private-b` | ap-south-1b | `10.0.3.0/24` |

**Step 3. Public IPs on the public subnets.** Select `public-a` -> *Actions -> Edit subnet settings* -> tick **Enable auto-assign public IPv4 address** -> Save. Repeat for `public-b`. (Instances launched by the ASG into these subnets will then get a public IP.)

**Step 4. Internet Gateway.** *Internet gateways -> Create internet gateway*, name `version-igw` -> Create -> *Actions -> Attach to VPC* -> `version-vpc`.

**Step 5. Public route table.** *Route tables -> Create route table*: name `public-rt`, VPC `version-vpc`. Open it:
- *Routes -> Edit routes -> Add route*: destination `0.0.0.0/0`, target **Internet Gateway** -> `version-igw` -> Save.
- *Subnet associations -> Edit subnet associations*: tick `public-a` and `public-b` -> Save.

**Step 6. Private route table.** Create `private-rt` in `version-vpc`. Do **not** add any route. Associate `private-a` and `private-b`. (The only route it has is the automatic `10.0.0.0/16 -> local`.) This is what makes a subnet private: no route to the IGW.

> What makes a subnet "public"? Only its route table: a route `0.0.0.0/0 -> Internet Gateway`. Nothing else.

> **Note: the shortcut (secondary way for steps 1 to 6).** The console also has a one-click wizard, **VPC -> Create VPC -> VPC and more**, that creates the VPC, subnets, internet gateway and route tables together. The manual steps above stay the primary way here because they show you each piece being created. If you already understand them and want to save time, use the wizard instead of steps 1 to 6:
>
> | Wizard setting | Value |
> |----------------|-------|
> | Name tag auto-generation | `version` |
> | IPv4 CIDR | `10.0.0.0/16` |
> | Number of AZs | **2** |
> | Public subnets | **2** |
> | Private subnets | **2** |
> | NAT gateways | **None** (a NAT gateway bills per hour and we don't need one) |
> | VPC endpoints | None (the free S3 gateway endpoint is harmless if offered) |
> | DNS options | Enable DNS hostnames and DNS resolution |
>
> Open **Customize subnets CIDR blocks** and enter `10.0.0.0/24`, `10.0.1.0/24`, `10.0.2.0/24` and `10.0.3.0/24`. If you skip this, the wizard picks its own, larger ranges.
>
> After the wizard finishes, check these before moving on:
>
> - **Public IPs:** open each public subnet -> *Actions -> Edit subnet settings* and make sure **Enable auto-assign public IPv4 address** is ticked (step 3 above). It's not certain the wizard sets this for you, and without it the instances can't reach GitHub and never become healthy.
> - **Names:** the wizard names things itself (for example `version-subnet-public1-ap-south-1a`), so they will differ from `public-a` and similar names used in this guide. Substitute your names wherever the guide says `public-a`, `public-b`, `public-rt` and so on.
> - **Route tables:** it creates one public route table and one private route table per AZ. That still matches our design, and the private ones have no internet route.
> - **Security groups:** the wizard creates none, so step 7 below is still manual.

**Step 7. Security groups.** *Security groups -> Create security group* in `version-vpc`:

| Name | Inbound rule | Why |
|------|--------------|-----|
| `alb-sg` | HTTP, TCP 80, source `0.0.0.0/0` | The internet may reach the load balancer |
| `app-sg` | Custom TCP, port **5000**, source = the security group **`alb-sg`** (pick the group, not an IP) | Only the load balancer may reach the app |

Leave outbound as default (all traffic): the instances must reach GitHub and PyPI. Add **no** SSH rule; we will not log into these servers.

### 4.4 Optional: Session Manager access to instances

If you want a shell on an instance for debugging without opening SSH: **IAM -> Roles -> Create role** -> trusted entity *AWS service*, use case **EC2** -> attach **`AmazonSSMManagedInstanceCore`** -> name `version-ec2-role`. (When you create a role for EC2 in the console, AWS also creates an *instance profile* with the same name, and that is what the launch template asks for.) You will select it in the launch template. Later: *EC2 -> Instances -> select -> Connect -> Session Manager*.

---

## 5. AWS: launch template, target group, load balancer, ASG (version one goes live)

### 5.1 The vocabulary

| Term | Meaning |
|------|---------|
| **Launch template** | A saved recipe for an instance: image, size, security group, user data. It has **numbered versions** |
| **User data** | A script that runs once as root on the instance's first boot |
| **Target group** | A list of backends the load balancer sends traffic to, plus the **health check** that decides if a backend is alive |
| **ALB** (Application Load Balancer) | The public entry point. A **listener** (port 80) decides which target group gets each request |
| **Auto Scaling Group (ASG)** | Keeps N instances running from a launch template, replaces unhealthy ones, registers them in a target group |
| **Instance Refresh** | An ASG feature that replaces all instances with ones from the newest template, in batches (a rolling update) |

### 5.2 Launch template, version 1 (tag `v1`)

**EC2 -> Launch Templates -> Create launch template:**

| Setting | Value |
|---------|-------|
| Name | `version-api-lt` |
| Template version description | `tag v1` |
| Auto Scaling guidance | tick **Provide guidance to help me set up a template that I can use with EC2 Auto Scaling** |
| AMI | **Ubuntu Server 24.04 LTS** (Quick Start) |
| Instance type | `t3.micro` (or the free-tier one offered) |
| Key pair | **Don't include in launch template** |
| Subnet | **Don't include in launch template** (the ASG chooses) |
| Security groups | `app-sg` |
| Advanced details -> IAM instance profile | `version-ec2-role` (only if you did 4.4) |
| Advanced details -> User data | the script below |

**User data for version 1:**

```bash
#!/bin/bash
set -euxo pipefail

APP_TAG="v1"                 # <- the ONLY line that differs between versions
REPO="https://github.com/YOUR_GITHUB_USER/version-api.git"

apt-get update -y
apt-get install -y python3-venv git

git clone --branch "$APP_TAG" --depth 1 "$REPO" /opt/app
cd /opt/app
python3 -m venv venv
./venv/bin/pip install -r requirements.txt

cat > /etc/systemd/system/version-api.service <<'EOF'
[Unit]
Description=Version API
After=network-online.target
Wants=network-online.target

[Service]
User=nobody
WorkingDirectory=/opt/app
ExecStart=/opt/app/venv/bin/gunicorn --bind 0.0.0.0:5000 --workers 2 app:app
Restart=always

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now version-api
```

What it does, in order: installs Python tooling and git, downloads the code **at the tag**, installs dependencies in a virtual environment, and registers a **systemd** service so the API starts now and restarts if it crashes or the machine reboots. The service runs as the unprivileged user `nobody`.

Create the template. You now have **version 1** of the launch template.

### 5.3 Target group

**EC2 -> Target Groups -> Create target group:**

| Setting | Value |
|---------|-------|
| Target type | **Instances** |
| Name | `version-api-tg` |
| Protocol : Port | HTTP : **5000** |
| VPC | `version-vpc` |
| Health check path | `/health` |
| Advanced health check settings | Healthy threshold **2**, Unhealthy threshold **2**, Timeout **5**, Interval **10** seconds |

(The defaults of 5 healthy checks at 30 seconds would make every rollout take minutes longer.) On the next page, register **no** targets and click Create. The ASG will register them for us.

### 5.4 Application Load Balancer

**EC2 -> Load Balancers -> Create load balancer -> Application Load Balancer:**

| Setting | Value |
|---------|-------|
| Name | `version-alb` |
| Scheme | **Internet-facing**, IPv4 |
| VPC | `version-vpc` |
| Mappings | tick both AZs, choose the **public** subnets `public-a` and `public-b` |
| Security groups | `alb-sg` (remove the default one) |
| Listener | HTTP : 80 -> Forward to `version-api-tg` |

Create it. Wait until the state is **Active**, then copy the **DNS name** (something like `version-alb-123456789.ap-south-1.elb.amazonaws.com`). We call it `ALB_DNS_NAME`.

### 5.5 Auto Scaling Group

**EC2 -> Auto Scaling Groups -> Create Auto Scaling group.** Walk through the steps:

**Step 1, name and template:** name `version-api-asg`, launch template `version-api-lt`, Version **Latest**.

> We select **Latest** so that when we add a new template version in section 6, the ASG picks it up automatically.

**Step 2, network:** VPC `version-vpc`; Availability Zones and subnets: **`public-a` and `public-b` only** (not the private ones). Distribution: Balanced best effort.

**Step 3, load balancing:** *Attach to an existing load balancer* -> *Choose from your load balancer target groups* -> `version-api-tg`. Under **Health checks**, tick **Turn on Elastic Load Balancing health checks**. Set **Health check grace period** to **120** seconds. (New servers need about a minute to install and start; during the grace period the ASG won't kill an instance for not being healthy yet.)

**Step 4, size:** Desired capacity **3**, Minimum **3**, Maximum **6**. Scaling policies: **None**. (We want a fixed number of servers so the rollout is easy to read.)

**Step 5 and 6:** skip notifications. Add tag `Name` = `version-api` (tick *Tag new instances*). Create.

### 5.6 Check that version one is live

Wait about two minutes. In **EC2 -> Target Groups -> `version-api-tg` -> Targets**, three instances go from *initial* to **healthy**. Then:

```bash
ALB=ALB_DNS_NAME
curl http://$ALB/health
curl http://$ALB/version
python watch.py $ALB
```

Expected: `Hey, I am API version one`, and `watch.py` shows `one` with different host names such as `ip-10-0-0-37` and `ip-10-0-1-52` as the load balancer spreads requests across instances. Leave `watch.py` running in a terminal for the next section.

| Not working? | Check |
|--------------|-------|
| Targets stay *unhealthy* | `app-sg` must allow 5000 from `alb-sg`; target group health path `/health`, port 5000; wait the full 2 to 3 minutes |
| `curl` to ALB times out | `alb-sg` allows port 80 from anywhere; ALB is in the public subnets; the public route table has the IGW route |
| Instance launched but app never starts | EC2 -> instance -> **Actions -> Monitor and troubleshoot -> Get system log** and look for `git clone` or `pip` errors (public IP missing? repo not public? tag typed wrong?) |
| No public IP on instances | You skipped Step 3 in 4.3, so the instances can't reach GitHub. Fix the subnet setting, then terminate the instances; the ASG will replace them |

---

## 6. AWS: rolling update with Instance Refresh (manual, then automated)

Sections 6.1 to 6.5 do the rolling update **by hand in the console**, so you see every moving part. Sections 6.6 to 6.12 then **automate it**: pushing a new Git tag makes GitHub Actions run the same steps for you.

### 6.1 Release version two in code

Make sure tag `v2` exists (section 3.7). Check in the browser: GitHub -> repository -> **Tags** shows `v1` and `v2`.

### 6.2 Create launch template version 2

**EC2 -> Launch Templates -> select `version-api-lt` -> Actions -> Modify template (Create new version).**

| Setting | Value |
|---------|-------|
| Template version description | `tag v2` |
| Source template version | `1` |
| Advanced details -> User data | change **only** the first variable: `APP_TAG="v2"` |

Create the template version. The template now has two versions, and nothing has changed in the running environment yet. (The ASG is on `Latest`, but an ASG only applies a new template to **new** instances.)

### 6.3 Start the refresh

Keep `python watch.py ALB_DNS_NAME` running in one terminal.

**EC2 -> Auto Scaling Groups -> `version-api-asg` -> Instance refresh tab -> Start instance refresh:**

| Setting | Value |
|---------|-------|
| Minimum healthy percentage | **66** (with 3 instances that means at least 2 stay healthy, so **one is replaced at a time**) |
| Maximum healthy percentage | leave empty |
| Instance warmup | **90** seconds |
| Checkpoints / Skip matching | leave default |

Click **Start**.

### 6.4 Watch it happen

You will see roughly this in `watch.py`:

```
14:02:01 one  ip-10-0-0-37
14:02:02 one  ip-10-0-1-52
14:02:41 one  ip-10-0-0-37
14:03:55 two  ip-10-0-0-88     <- first new instance is healthy and receives traffic
14:03:56 one  ip-10-0-1-52
14:03:57 two  ip-10-0-0-88
...
14:07:30 two  ip-10-0-1-91
14:07:31 two  ip-10-0-0-88
```

That mixed `one` / `two` stretch is the defining feature of a rolling update. Also look at:

- **Instance refresh tab:** a progress bar and status *InProgress* then *Successful*.
- **Activity tab:** "Terminating EC2 instance" and "Launching a new EC2 instance" pairs.
- **Target group -> Targets:** old targets go *draining*, new ones *initial* then *healthy*.

Why no downtime: an old instance is only terminated after its replacement is healthy enough that at least 66% of the group is still serving, and the ALB stops sending new requests to a target (it *drains*) before it disappears.

Expected duration: 5 to 8 minutes for three instances, because each replacement takes about 2 minutes to boot and pass health checks. Compare that with the Kubernetes rollout later.

### 6.5 Roll back (optional exercise)

An ASG has no "undo" button for a refresh. A rollback is **another rolling update**:

1. Create **launch template version 3** from version 2 with `APP_TAG="v1"` (description `tag v1 (rollback)`).
2. Start another instance refresh. You will see `two` change back to `one`.

That the rollback takes as long as the original update is the reason blue/green exists. Because section 7 pins template versions explicitly (version **1** = tag v1, version **2** = tag v2), version 3 does not interfere. If you skip the rollback exercise, nothing changes.

### 6.6 Automation: what we are building

Everything you did in 6.2 and 6.3 was two console actions: *create a launch template version with a new `APP_TAG`*, then *start an instance refresh*. Both can be done by the AWS CLI, so GitHub Actions can do them whenever you push a tag:

```
git tag v3 && git push origin v3
        |
        v
GitHub Actions: deploy-aws-rolling
  1. run the tests
  2. log in to AWS with a short-lived token (no passwords or access keys stored)
  3. create launch template version N+1 with  APP_TAG="v3"
  4. start the instance refresh on version-api-asg and wait until it finishes
        |
        v
Instances are replaced one at a time, exactly as in 6.4
```

The same tag push also starts `docker-publish` (section 3.5), so a single `git push origin v3` releases the AWS **and** the Kubernetes artifact.

> Use this automation on the rolling ASG `version-api-asg` from section 5. It relies on the ASG using launch template version **Latest** (step 1 of 5.5), so a new template version is picked up with no ASG change.

### 6.7 Let GitHub log in to AWS without storing keys (console)

The safe way is **OIDC**: for each run, GitHub hands the job a short-lived signed token, and AWS exchanges it for temporary credentials, but only for the repository and tags you allow. You store no AWS access key anywhere.

**Step 1. Add GitHub as an identity provider.** *IAM -> Identity providers -> Add provider*:

| Setting | Value |
|---------|-------|
| Provider type | **OpenID Connect** |
| Provider URL | `https://token.actions.githubusercontent.com` |
| Audience | `sts.amazonaws.com` |

Click *Get thumbprint* if it offers it, then *Add provider*. (You only do this once per AWS account; if it already exists, skip it.)

**Step 2. Create the role the workflow will assume.** *IAM -> Roles -> Create role*:

- Trusted entity type: **Web identity**.
- Identity provider: `token.actions.githubusercontent.com`; Audience: `sts.amazonaws.com`.
- GitHub organization: your GitHub username. Repository: `version-api`. Leave branch empty.
- Skip adding permissions for now (we add them in step 3). Name the role `github-deploy-role` and create it.

**Step 3. Tighten the trust policy to tags only.** Open the role -> *Trust relationships -> Edit trust policy*, and replace it with this (use your account id and GitHub username):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:YOUR_GITHUB_USER/version-api:ref:refs/tags/v*"
        }
      }
    }
  ]
}
```

The `sub` condition is the lock: only workflow runs of **this repository**, triggered by a **tag starting with `v`**, can assume the role. A pull request or a push to `main` cannot.

**Step 4. Give the role only the permissions it needs.** Open the role -> *Add permissions -> Create inline policy -> JSON*:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadOnlyLookups",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeLaunchTemplates",
        "ec2:DescribeLaunchTemplateVersions",
        "autoscaling:DescribeAutoScalingGroups",
        "autoscaling:DescribeInstanceRefreshes"
      ],
      "Resource": "*"
    },
    {
      "Sid": "NewTemplateVersion",
      "Effect": "Allow",
      "Action": "ec2:CreateLaunchTemplateVersion",
      "Resource": "arn:aws:ec2:ap-south-1:ACCOUNT_ID:launch-template/*"
    },
    {
      "Sid": "StartRefreshOnOurAsgOnly",
      "Effect": "Allow",
      "Action": "autoscaling:StartInstanceRefresh",
      "Resource": "arn:aws:autoscaling:ap-south-1:*:autoScalingGroup:*:autoScalingGroupName/version-api-asg"
    },
    {
      "Sid": "PassInstanceRoleIfTemplateUsesOne",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::ACCOUNT_ID:role/version-ec2-role",
      "Condition": {
        "StringEquals": { "iam:PassedToService": "ec2.amazonaws.com" }
      }
    }
  ]
}
```

Name it `deploy-rolling`. The last statement matters only if your launch template uses the `version-ec2-role` instance profile from 4.4; it is harmless otherwise. Note what the role **cannot** do: it can't terminate instances, touch other ASGs, open ports or read your data. That is least privilege: only the actions the workflow needs, on only the resources it touches.

**Step 5. Copy the role ARN** from the role's summary page (`arn:aws:iam::ACCOUNT_ID:role/github-deploy-role`).

### 6.8 Store the role ARN in GitHub

**Repository -> Settings -> Secrets and variables -> Actions -> New repository secret:**

| Name | Value |
|------|-------|
| `AWS_ROLE_ARN` | the ARN from step 5 |

(The ARN is an identifier, not a password. Anyone who has it still can't use it without the matching repo and tag. A secret is just convenient.)

### 6.9 The workflow

**.github/workflows/deploy-aws-rolling.yml**

```yaml
name: deploy-aws-rolling

on:
  push:
    tags: ["v*"]

permissions:
  id-token: write        # lets the job request the OIDC token AWS will verify
  contents: read

concurrency:
  group: deploy-aws-rolling
  cancel-in-progress: false      # never cancel a rollout halfway; queue the next one

env:
  AWS_REGION: ap-south-1
  LT_NAME: version-api-lt
  ASG_NAME: version-api-asg

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Run tests
        run: |
          pip install -r requirements.txt pytest
          pytest -q

      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: New launch template version for this tag
        run: |
          set -euo pipefail
          TAG="$GITHUB_REF_NAME"

          # 1. read the user data of the newest template version (it comes back base64-encoded)
          OLD_B64=$(aws ec2 describe-launch-template-versions \
            --launch-template-name "$LT_NAME" --versions '$Latest' \
            --query 'LaunchTemplateVersions[0].LaunchTemplateData.UserData' \
            --output text)

          # 2. change ONLY the APP_TAG="..." line, then encode again
          NEW_B64=$(echo "$OLD_B64" | base64 -d \
            | sed -E "s/^APP_TAG=\"[^\"]*\"/APP_TAG=\"${TAG}\"/" \
            | base64 -w0)

          # 3. stop right here if the edit did not work
          echo "$NEW_B64" | base64 -d | grep -q "^APP_TAG=\"${TAG}\""

          # 4. save it as a new launch template version (copy of the latest, new user data)
          aws ec2 create-launch-template-version \
            --launch-template-name "$LT_NAME" \
            --source-version '$Latest' \
            --version-description "tag ${TAG}" \
            --launch-template-data "{\"UserData\":\"${NEW_B64}\"}"

      - name: Start the instance refresh and wait for it
        run: |
          set -euo pipefail

          REFRESH_ID=$(aws autoscaling start-instance-refresh \
            --auto-scaling-group-name "$ASG_NAME" \
            --preferences '{"MinHealthyPercentage":66,"InstanceWarmup":90}' \
            --query InstanceRefreshId --output text)
          echo "Started instance refresh $REFRESH_ID"

          for i in $(seq 1 60); do
            STATUS=$(aws autoscaling describe-instance-refreshes \
              --auto-scaling-group-name "$ASG_NAME" \
              --instance-refresh-ids "$REFRESH_ID" \
              --query 'InstanceRefreshes[0].Status' --output text)
            PCT=$(aws autoscaling describe-instance-refreshes \
              --auto-scaling-group-name "$ASG_NAME" \
              --instance-refresh-ids "$REFRESH_ID" \
              --query 'InstanceRefreshes[0].PercentageComplete' --output text)
            echo "[$i] status=$STATUS complete=${PCT}%"

            case "$STATUS" in
              Successful) echo "Rolling update finished"; exit 0 ;;
              Failed|Cancelled|RollbackSuccessful|RollbackFailed)
                echo "Instance refresh did not succeed: $STATUS"; exit 1 ;;
            esac
            sleep 30
          done

          echo "Timed out waiting for the refresh"; exit 1
```

How it fits together:

| Piece | Why |
|-------|-----|
| `permissions: id-token: write` | Without it GitHub will not issue the OIDC token and the AWS login fails |
| `concurrency` | Two tags pushed close together can't start overlapping refreshes (AWS refuses a second one while one is running anyway) |
| `'$Latest'` in single quotes | Stops the shell from treating `$Latest` as a variable. It is an AWS keyword for "newest version" |
| The `sed` line | Rewrites only `APP_TAG="vX"`, leaving the rest of the user data untouched |
| The `grep -q` check | Fails the job before touching AWS if the edit didn't produce the right tag |
| The polling loop | Makes the GitHub job go green only when the rollout really succeeded, so the Actions tab tells the truth (about 30 minutes maximum) |
| `MinHealthyPercentage: 66`, `InstanceWarmup: 90` | The same two values you typed in 6.3 |

Commit and push this file to `main` (the `ci` workflow runs). It does nothing until you push a tag.

### 6.10 Do an automated release

If your environment is still on version two from the manual exercise, release a third version (`three`) the automated way:

```bash
# in app.py change:   VERSION = "two"   ->   VERSION = "three"
git add app.py
git commit -m "version three"
git push

git tag v3
git push origin v3
```

Keep `python watch.py ALB_DNS_NAME` running, and open three places:

1. **GitHub -> Actions:** two workflows start for the tag. `deploy-aws-rolling` shows lines like `status=InProgress complete=33%`. `docker-publish` pushes `version-api:v3` for Kubernetes.
2. **`watch.py`:** `two` and `three` mix for 5 to 8 minutes, then only `three`. It is the same rolling behavior as 6.4, now started by a `git push`.
3. **EC2 -> Launch Templates -> `version-api-lt` -> Versions:** a new version with description `tag v3`. **Auto Scaling groups -> `version-api-asg` -> Instance refresh:** the new refresh.

Nobody opened the AWS console to release version three.

### 6.11 Roll back with the same automation

You can redeploy any old tag by re-running its workflow run:

1. **GitHub -> Actions -> `deploy-aws-rolling`** -> open the run whose title is the older tag (for example the run for `v2`).
2. Click **Re-run all jobs**.

`GITHUB_REF_NAME` is still `v2`, so the workflow creates another template version with `APP_TAG="v2"` and rolls it out. The trust policy accepts it, because the run belongs to a `v*` tag. It is still a rolling update in reverse, so it takes as long as a release; the instant rollback is the blue/green one in section 7.

### 6.12 Troubleshooting and security notes

| Symptom | Likely cause and fix |
|---------|----------------------|
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | The trust policy `sub` doesn't match: check your GitHub username and repository name (case matters), that the run was triggered by a tag starting with `v`, and that `permissions: id-token: write` is present |
| `Credentials could not be loaded` or no role to assume | The `AWS_ROLE_ARN` secret is missing or misspelled |
| `AccessDenied ... ec2:CreateLaunchTemplateVersion` or `... iam:PassRole` | Account id or region in the inline policy is wrong, or the instance profile's role name in the `iam:PassRole` statement doesn't match yours |
| `InstanceRefreshInProgress` | A refresh from the console, or an earlier tag, is still running. Wait for it, then re-run the job |
| `grep` step fails (job stops before AWS changes) | The launch template's user data has no line starting with `APP_TAG="`. Re-check 5.2 |
| Job is green but nothing changed | The ASG isn't on `Latest`. Edit the ASG and set the launch template version to **Latest** |
| Refresh `Failed` | New instances never became healthy: see the target group and the instance system log, as in 5.6. The old instances that were not yet replaced keep serving |

**Security notes**

- Anyone who can push a `v*` tag to the repository can deploy to your account. Limit who has write access, and consider **Settings -> Rules -> Rulesets** to restrict tag creation.
- If you used `v*` loosely, a tag like `v2-test` would also deploy. Use a stricter pattern such as `v[0-9]*` in both the workflow and the trust policy if that matters to you.
- A GitHub **Environment** with required reviewers adds a manual approval before production deploys (if you use one, the OIDC `sub` claim changes to `repo:USER/version-api:environment:NAME`, so you must change the trust policy to match).
- If you have an instance profile in the launch template, the refresh needs the `iam:PassRole` statement shown above.

---

## 7. AWS: blue/green deployment

### 7.1 The plan

```
                        +--> [blue-tg]  --> blue-asg  (LT version 1, tag v1) x2
Internet --> ALB :80 ---+
   (weights 100 / 0)    +--> [green-tg] --> green-asg (LT version 2, tag v2) x2

Header "X-Env: green" always goes to green, so you can test it before the switch.
```

- **Blue** = the current live version (`v1`).
- **Green** = the new version (`v2`), started beside blue and tested privately.
- The **switch** is a change of the ALB listener's target-group weights. No instance is touched.

We start from a clean slate: the rolling-update ASG is deleted and replaced by two ASGs.

> **If you set up the automation in 6.6 to 6.12:** the `deploy-aws-rolling` workflow targets `version-api-asg`, which 7.3 deletes. Disable it first (**GitHub -> Actions -> deploy-aws-rolling -> ... menu -> Disable workflow**), otherwise the next tag push fails with an "AutoScalingGroup not found" error. Also, the template versions are pinned by number in this section: version **1** is tag v1 and version **2** is tag v2. Any versions the automation added after that (3, 4, ...) are ignored here. Check the **description** column of the launch template's versions before choosing.

### 7.2 Create the two target groups

Same settings as 5.3, twice:

| Name | Protocol : Port | Health check | Thresholds |
|------|-----------------|--------------|------------|
| `blue-tg` | HTTP : 5000 | `/health` | healthy 2, unhealthy 2, timeout 5, interval 10 |
| `green-tg` | HTTP : 5000 | `/health` | healthy 2, unhealthy 2, timeout 5, interval 10 |

Target type **Instances**, VPC `version-vpc`, register no targets.

### 7.3 Point the live traffic at blue, then clean up the old group

The listener currently forwards to `version-api-tg`, which we want to delete. Move the traffic first, so we never delete something that is in use:

1. **EC2 -> Load Balancers -> `version-alb` -> Listeners -> HTTP:80 -> Edit listener**, set the default action to forward to **`blue-tg`** (weight 100) and save. The site returns `503` until blue has healthy instances; that is expected.
2. **Auto Scaling Groups -> `version-api-asg` -> Delete.** Its instances are terminated.
3. **Target Groups -> `version-api-tg` -> Delete.**

### 7.4 Create the blue ASG (version one)

**Create Auto Scaling group:**

| Setting | Value |
|---------|-------|
| Name | `blue-asg` |
| Launch template | `version-api-lt`, Version **1** (pinned, not Latest) |
| Network | `version-vpc`, subnets `public-a` and `public-b` |
| Load balancing | Existing target group **`blue-tg`**; turn on **ELB health checks**; grace period **120** |
| Group size | Desired **2**, Min **2**, Max **4**, no scaling policy |
| Tag | `Name` = `version-api-blue` |

### 7.5 Create the green ASG (version two)

Same, with these differences:

| Setting | Value |
|---------|-------|
| Name | `green-asg` |
| Launch template | `version-api-lt`, Version **2** (pinned) |
| Load balancing | Existing target group **`green-tg`** |
| Tag | `Name` = `version-api-green` |

Wait until both target groups show their 2 targets **healthy**. Right now the listener sends 100% to blue, and green is running but receives no public traffic. (This is the "double capacity" cost of blue/green: 4 instances instead of 2.)

### 7.6 Make green testable before the switch

Add a listener rule that sends requests carrying a special header to green:

**Load Balancers -> `version-alb` -> Listeners -> HTTP:80 -> View/edit rules -> Add rule** (or *Manage rules*):

| Setting | Value |
|---------|-------|
| Name | `test-green` |
| Condition | **HTTP header**, header name `X-Env`, value `green` |
| Action | Forward to `green-tg` |
| Priority | `1` |

Now compare:

```bash
curl http://$ALB/version                       # normal users: blue, version one
curl -H "X-Env: green" http://$ALB/version     # you only: green, version two
```

Run `python watch.py $ALB` in a terminal as before. It reports only what normal users see: `one`.

This is the main advantage over a rolling update: **version two is running and verifiable in production infrastructure while nobody is using it.**

### 7.7 Canary, then switch

**Canary (optional).** *Listeners -> HTTP:80 -> Edit default action.* Set weights **blue-tg 90, green-tg 10**. Leave **stickiness off**. In `watch.py`, about 1 in 10 lines now say `two`. If errors appear, set it back to 100 / 0.

**The switch.** Edit the default action again: **blue-tg 0, green-tg 100**. Save.

`watch.py` flips from `one` to `two` within a second or two, with no mixed phase and no `ERROR` lines. Compare that to the 5 to 8 minutes of mixed versions in section 6.

(Why not literally instantaneous? Connections already open may keep going to blue until they close. New connections, such as each `watch.py` request, move at once.)

### 7.8 Roll back, instantly

Set the weights back to **blue-tg 100, green-tg 0**. `watch.py` shows `one` again. Because blue is still running, rollback needed no deployment at all. Do this once to feel the difference, then switch to green again.

### 7.9 Retire the old color

When you are confident in green:

1. **Auto Scaling Groups -> `blue-asg` -> Edit -> Desired capacity 0, Minimum 0.** Instances stop, the bill stops, but the ASG remains.
2. Keep `blue-asg` at 0 as your quick-rollback path (scale back to 2 and switch weights), or delete it.

**Next release (v3), same pattern:** blue is now the idle color, so you would update blue's template to `v3`, scale it up, test it with the header, and switch weights back to blue. The colors take turns.

> **Honest limits of this setup:** it has no automatic rollback on errors, no database (a real blue/green needs a plan for schema changes that both versions can live with), and the instances have public IPs. Production setups usually add CodeDeploy, private subnets and a NAT or endpoints.

---

## 8. DigitalOcean Kubernetes: create the cluster

### 8.1 Concepts in one table

| Object | What it is | Our use |
|--------|------------|---------|
| **Pod** | One running copy of the container | One copy of the API |
| **Deployment** | "Keep N identical pods running, and replace them gradually when the pod template changes" | Does the rolling update for us |
| **ReplicaSet** | What a Deployment creates for each pod template version | One per version (you will see `v1` and `v2` ones) |
| **Service** | A stable address that load-balances across the pods whose **labels** match its **selector** | `type: LoadBalancer` makes DigitalOcean create a real load balancer |
| **Label / selector** | Key-value tags on pods, and the query a Service uses to find them | The switch in blue/green |
| **Readiness probe** | A check; a pod only receives traffic while it passes | Uses `/health` |

You describe the desired state in YAML; Kubernetes keeps making reality match it.

### 8.2 Create the cluster (console)

**DigitalOcean -> Kubernetes -> Create Kubernetes cluster:**

| Setting | Value |
|---------|-------|
| Region | Bangalore (BLR1) |
| Version | the recommended one |
| Node pool | Basic nodes, the smallest size that works, **2 nodes**, autoscaling off |
| Name | `version-demo` |

Create it and wait a few minutes until it shows as running.

### 8.3 Connect `kubectl`

The console can create the cluster and show its load balancer, but it cannot apply YAML or list pods, so we use the standard `kubectl` tool. This is the one command-line step in the guide, and it needs **no `doctl`**:

1. Install `kubectl`: <https://kubernetes.io/docs/tasks/tools/>.
2. On the cluster's **Overview** page click **Download Config File**. It saves a file like `version-demo-kubeconfig.yaml`.
3. Tell `kubectl` to use it:

```bash
# macOS / Linux / Git Bash
export KUBECONFIG=~/Downloads/version-demo-kubeconfig.yaml

# Windows PowerShell
$env:KUBECONFIG = "$HOME\Downloads\version-demo-kubeconfig.yaml"

kubectl get nodes          # 2 nodes, STATUS Ready
```

The kubeconfig file contains credentials for your cluster. Keep it private and never commit it.

### 8.4 Project folder for the manifests

```
k8s/
├── rolling/
│   ├── deployment.yaml
│   └── service.yaml
└── bluegreen/
    ├── blue.yaml
    ├── green.yaml
    ├── service.yaml
    └── preview-service.yaml
```

Confirm that Docker Hub has both images, `YOUR_DOCKERHUB_USER/version-api:v1` and `:v2` (section 3). Replace `YOUR_DOCKERHUB_USER` in every manifest below.

---

## 9. Kubernetes: rolling update

### 9.1 The manifests

**k8s/rolling/deployment.yaml**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: version-api
spec:
  replicas: 4
  minReadySeconds: 10          # a new pod must stay ready 10s before counting (slows the demo to a watchable pace)
  revisionHistoryLimit: 5      # keep old ReplicaSets so rollback works
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1              # at most 1 extra pod above 4 during the update
      maxUnavailable: 0        # never go below 4 ready pods
  selector:
    matchLabels:
      app: version-api
  template:
    metadata:
      labels:
        app: version-api
    spec:
      containers:
        - name: api
          image: YOUR_DOCKERHUB_USER/version-api:v1
          ports:
            - containerPort: 5000
          readinessProbe:
            httpGet:
              path: /health
              port: 5000
            initialDelaySeconds: 2
            periodSeconds: 3
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 250m
              memory: 128Mi
```

**k8s/rolling/service.yaml**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: version-api
spec:
  type: LoadBalancer
  selector:
    app: version-api
  ports:
    - port: 80
      targetPort: 5000
```

The two numbers that define the strategy:

| Setting | Value | Effect |
|---------|-------|--------|
| `maxSurge: 1` | One pod above the desired count is allowed | A new pod starts **before** an old one is removed |
| `maxUnavailable: 0` | Zero pods may be missing | Capacity never drops, so no downtime |

### 9.2 Deploy version one

```bash
kubectl apply -f k8s/rolling/
kubectl get pods -l app=version-api        # 4 pods Running, READY 1/1
kubectl get svc version-api -w             # wait for EXTERNAL-IP, then Ctrl+C
```

Creating the Service makes DigitalOcean build a Load Balancer, visible in the console under **Networking -> Load Balancers**. It takes 1 to 3 minutes for `EXTERNAL-IP` to change from `<pending>` to an IP.

```bash
LB=EXTERNAL_IP
curl http://$LB/version
python watch.py $LB            # leave this running
```

You should see `one` with four different pod names (such as `version-api-6d8c7b9f5d-abcde`).

### 9.3 Roll out version two

Open a second terminal and run `kubectl get pods -l app=version-api -w`, so you can watch pods change. Then edit the image tag in the manifest from `:v1` to `:v2` and apply it:

```bash
# in k8s/rolling/deployment.yaml:   image: YOUR_DOCKERHUB_USER/version-api:v2
kubectl apply -f k8s/rolling/deployment.yaml
kubectl rollout status deployment/version-api
```

What you will see:

- **Pod terminal:** a new pod appears `0/1 ContainerCreating`, becomes `1/1 Running`, and only then one old pod goes `Terminating`. This repeats four times.
- **`watch.py`:** a mix of `one` and `two` for about a minute, then only `two`. There are no `ERROR` lines, because of `maxUnavailable: 0` and the readiness probe.

```bash
kubectl get rs -l app=version-api
# NAME                     DESIRED   CURRENT   READY
# version-api-6d8c7b9f5d   0         0         0      <- version one, kept for rollback
# version-api-7f5b9c8d4    4         4         4      <- version two
```

A Deployment keeps one **ReplicaSet** per version. The old one is scaled to 0 but kept, and that is what makes rollback easy.

### 9.4 Roll back

```bash
kubectl rollout history deployment/version-api
kubectl rollout undo deployment/version-api
kubectl rollout status deployment/version-api
```

`watch.py` mixes `two` and `one` again, ending on `one`. It is another rolling update, only in the other direction. (If you want the YAML in Git to match, set the image tag back to `v1` and commit: `kubectl rollout undo` changes the cluster, not your files.)

### 9.5 A broken release (see the readiness probe protect you)

Try deploying an image tag that does not exist:

```bash
kubectl set image deployment/version-api api=YOUR_DOCKERHUB_USER/version-api:v99
kubectl get pods -l app=version-api
```

One new pod shows `ImagePullBackOff`, but the **four old pods keep serving**, because `maxUnavailable: 0` forbids removing a working pod until its replacement is ready. `watch.py` keeps showing the current version with no errors. Undo it:

```bash
kubectl rollout undo deployment/version-api
```

This safety net is the strength of rolling updates in Kubernetes. The ASG equivalent is the ELB health check during Instance Refresh.

---

## 10. Kubernetes: blue/green deployment

### 10.1 The plan

```
                        selector: app=version-api, track=blue
Internet --> LB --> Service "version-api" ----> [blue pods  v1] x3   (live)

                        (not selected right now)
 you (kubectl port-forward) --> Service "version-api-preview" --> [green pods v2] x3
```

Both Deployments carry the label `app: version-api`, but one has `track: blue` and the other `track: green`. The Service's **selector** decides which color is live. Changing the selector is the switch.

### 10.2 Clean up the rolling demo

```bash
kubectl delete -f k8s/rolling/
```

(This removes the Service, so DigitalOcean deletes its load balancer. The next one will get a **new IP**.)

### 10.3 The manifests

**k8s/bluegreen/blue.yaml** (version one)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: version-api-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: version-api
      track: blue
  template:
    metadata:
      labels:
        app: version-api
        track: blue
    spec:
      containers:
        - name: api
          image: YOUR_DOCKERHUB_USER/version-api:v1
          ports:
            - containerPort: 5000
          readinessProbe:
            httpGet:
              path: /health
              port: 5000
            initialDelaySeconds: 2
            periodSeconds: 3
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 250m
              memory: 128Mi
```

**k8s/bluegreen/green.yaml** (version two). It is identical, with four differences marked:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: version-api-green              # <- changed
spec:
  replicas: 3
  selector:
    matchLabels:
      app: version-api
      track: green                     # <- changed
  template:
    metadata:
      labels:
        app: version-api
        track: green                   # <- changed
    spec:
      containers:
        - name: api
          image: YOUR_DOCKERHUB_USER/version-api:v2     # <- changed (v2)
          ports:
            - containerPort: 5000
          readinessProbe:
            httpGet:
              path: /health
              port: 5000
            initialDelaySeconds: 2
            periodSeconds: 3
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 250m
              memory: 128Mi
```


**k8s/bluegreen/service.yaml** (the public one, pointing at **blue**)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: version-api
spec:
  type: LoadBalancer
  selector:
    app: version-api
    track: blue                  # <- THE SWITCH
  ports:
    - port: 80
      targetPort: 5000
```

**k8s/bluegreen/preview-service.yaml** (private, always points at **green**, no cloud load balancer so it costs nothing)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: version-api-preview
spec:
  type: ClusterIP
  selector:
    app: version-api
    track: green
  ports:
    - port: 80
      targetPort: 5000
```

### 10.4 Deploy both colors, live on blue

```bash
kubectl apply -f k8s/bluegreen/
kubectl get pods -l app=version-api -L track     # 3 blue + 3 green, all Running
kubectl get svc version-api -w                   # wait for the new EXTERNAL-IP
```

```bash
LB=EXTERNAL_IP
python watch.py $LB        # shows only "one"
```

Green (version two) is running with six pods in total, but the public Service ignores it.

### 10.5 Test green privately

```bash
kubectl port-forward svc/version-api-preview 8080:80
```

In another terminal:

```bash
curl http://127.0.0.1:8080/version
# {"host":"version-api-green-...","message":"Hey, I am API version two","version":"two"}
```

Normal users (the `watch.py` terminal) still see only `one`. Here you can run whatever checks you like against the real image, in the real cluster, before any user touches it. Stop the port-forward with Ctrl+C.

### 10.6 The switch

```bash
kubectl patch service version-api -p '{"spec":{"selector":{"app":"version-api","track":"green"}}}'
```

(On Windows PowerShell, quoting is awkward; the safe alternative is to edit `track: blue` to `track: green` in `service.yaml` and run `kubectl apply -f k8s/bluegreen/service.yaml`.)

`watch.py` flips from `one` to `two` within a second or two. Same load balancer, same IP: only the Service's pod list changed. There is no mixed phase and no errors.

Verify what the Service now targets:

```bash
kubectl get endpoints version-api            # the pod IPs behind the Service
kubectl describe svc version-api | grep -i selector
```

### 10.7 Roll back, instantly

```bash
kubectl patch service version-api -p '{"spec":{"selector":{"app":"version-api","track":"blue"}}}'
```

`watch.py` shows `one` again. Blue was never stopped, so nothing had to start. Switch to green again afterwards.

### 10.8 Retire the old color

When green has proven itself:

```bash
kubectl scale deployment version-api-blue --replicas=0     # keep it defined, free the resources
```

To roll back later you would scale blue to 3, wait for ready pods, and patch the selector. To release v3, you apply the new image to the idle color (blue), test it through a preview Service pointing at it, then switch the selector.

> **Gap to know about:** a plain Kubernetes Service switches *all* traffic at once. A canary percentage (like the 90/10 step on AWS) needs an Ingress controller or service mesh, or you can approximate it by running different pod counts behind one selector. Tools such as Argo Rollouts automate this for you.

---

## 11. Comparison, cleanup and troubleshooting

### 11.1 Side by side

| | AWS rolling (Instance Refresh) | AWS blue/green | K8s rolling (Deployment) | K8s blue/green |
|---|------|------|------|------|
| Unit replaced | Whole VM | Whole VM group | Pod | Pod group |
| Time to roll out | 5 to 8 min | 2 to 3 min to prepare, then seconds to switch | About 1 min | About 1 min to prepare, then seconds to switch |
| Mixed versions for users | Yes | No (unless you canary) | Yes | No |
| Test before users see it | No | Yes (`X-Env` header rule) | No | Yes (preview Service + port-forward) |
| Rollback | New refresh (slow) | Weights back (seconds) | `rollout undo` (about 1 min) | Patch selector (seconds) |
| Extra cost while releasing | Small | Double instances | Small (+1 pod) | Double pods |
| The "switch" is | Template version | Listener weights | Image tag | Service selector |

When to pick which: use a **rolling update** for routine releases where mixed versions are harmless; use **blue/green** when you need a rehearsal in production, an instant rollback, or when two versions must not serve at once.

### 11.2 Cleanup (to stop billing)

**DigitalOcean**

1. `kubectl delete -f k8s/bluegreen/` (removes the Services, and DigitalOcean removes the load balancer).
2. Console -> Kubernetes -> `version-demo` -> Destroy (also delete associated resources).
3. Console -> Networking -> Load Balancers: confirm none remain.

**AWS** (in this order, so nothing is "in use"):

1. **Auto Scaling Groups:** delete `blue-asg` and `green-asg` (this terminates the instances). If you still have `version-api-asg`, delete it too.
2. **Load Balancers:** delete `version-alb`.
3. **Target Groups:** delete `blue-tg`, `green-tg` (and `version-api-tg` if it exists).
4. **Launch Templates:** delete `version-api-lt`.
5. **VPC:** delete the subnets and route tables you created, detach and delete `version-igw`, delete `app-sg` and `alb-sg`, then delete `version-vpc`. (Or select the VPC and use *Delete VPC*, which offers to remove the related resources.)
6. **IAM:** delete `version-ec2-role` if you made it.

There is no NAT gateway or Elastic IP in this guide, so those two common surprise charges do not apply. The ALB is the main hourly cost, and each running instance bills per hour until terminated.

**GitHub and Docker Hub:** nothing costs money here; delete the access token when you are done.

### 11.3 Troubleshooting

| Symptom | Likely cause and fix |
|---------|----------------------|
| `watch.py` shows `ERROR ... 503` on AWS | No healthy targets. Check the target group's *Targets* tab, `app-sg` (5000 from `alb-sg`), and wait for the grace period |
| AWS instance refresh seems stuck | New instances not passing health checks; read the instance's system log (EC2 -> Actions -> Monitor and troubleshoot) for `git clone` or `pip` errors |
| New AWS instances all show `one` after your update | The ASG is not on `Latest`, or the user data still says `APP_TAG="v1"`. Check the launch template version's user data |
| `git clone` fails on the instance | Repository is private, tag name is wrong (`git ls-remote --tags REPO`), or the instance has no public IP |
| Blue/green weights have no effect | Stickiness is enabled on the target-group action, or a rule with a higher priority (the `X-Env` rule) is catching your requests |
| `docker-publish` does not run | You pushed the commit but not the tag: `git push origin v1`. Also confirm the workflow file existed at the tagged commit |
| Action fails at login | Secrets `DOCKERHUB_USERNAME` / `DOCKERHUB_TOKEN` missing or the token is read-only |
| K8s `ImagePullBackOff` | Wrong repository name or tag, or the Docker Hub repo is private (it must be public) |
| K8s `EXTERNAL-IP` pending for long | Look under Networking -> Load Balancers; `kubectl describe svc version-api` shows the error |
| K8s blue/green: Service has no endpoints | Selector labels don't match any pod labels. Compare `kubectl get pods --show-labels` with the Service selector |
| `kubectl` talks to the wrong cluster | `KUBECONFIG` not set in this terminal. Re-run the export or `$env:KUBECONFIG` line |

### 11.4 What to learn next

| Next topic | What it adds |
|------------|--------------|
| **Auto-deploy to Kubernetes from Actions** | Section 6.6 automated the AWS rolling update. The same idea for Kubernetes: a workflow that runs `kubectl set image` after the image is published |
| **AWS CodeDeploy / ECS blue/green** | Managed traffic shifting with automatic rollback on alarms |
| **Argo Rollouts / Flagger** | Canary and blue/green in Kubernetes with metrics-driven promotion |
| **Private subnets + NAT or VPC endpoints** | Moving the instances into the empty private subnets we created |
| **HTTPS** | An ACM certificate on the ALB; cert-manager on Kubernetes |
| **Database changes** | Making schema updates safe when two app versions run together (expand and contract) |