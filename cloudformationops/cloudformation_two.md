# Deploy the code-runner API on AWS with CloudFormation

**EC2 Auto Scaling group behind an Application Load Balancer, in a VPC with 2 public + 2 private subnets, and SSH from the AWS web console through an EC2 Instance Connect Endpoint.**

You will describe the whole environment in a handful of YAML files (CloudFormation *templates*, one per layer) and AWS builds it, tears it down, and updates it from those files. That is Infrastructure as Code: the files are the source of truth, and you can read them, review them, and re-create the same setup any time.

The API is your Flask app (JWT signup/signin/me, `/execute` with a sandbox, two Postgres shards). It needs two databases, so the templates also create **two small RDS PostgreSQL instances** (one per shard) in the private subnets.

---

## 1. What you will build

```mermaid
flowchart TB
    user(["Users / browser"])
    admin(["You in the AWS console"])
    user -->|"HTTP :80"| alb
    subgraph VPC["VPC 10.0.0.0/16"]
        igw{{"Internet gateway"}}
        subgraph PUB["Public subnets (route to the internet gateway)"]
            alb["Application Load Balancer<br/>spans public A + B"]
            nat["NAT gateway<br/>(in public A)"]
        end
        subgraph PRIV["Private subnets (no public IPs, route to the NAT)"]
            subgraph ASG["Auto Scaling group: 2 to 4 instances"]
                ec2a["EC2 API instance<br/>private A"]
                ec2b["EC2 API instance<br/>private B"]
            end
            db1[("RDS shard 1")]
            db2[("RDS shard 2")]
            eice["EC2 Instance Connect<br/>Endpoint"]
        end
    end
    user -.-> igw
    igw --> alb
    alb -->|":8000"| ec2a
    alb -->|":8000"| ec2b
    ec2a -->|":5432"| db1
    ec2a -->|":5432"| db2
    ec2b -->|":5432"| db1
    ec2b -->|":5432"| db2
    ec2a -.->|"outbound only: pip, dnf, AWS APIs"| nat
    nat -.-> igw
    admin -->|"SSH over HTTPS"| eice
    eice -->|":22"| ec2a
    eice -->|":22"| ec2b
```

| Piece | What it is | Why it is there |
|---|---|---|
| **VPC** `10.0.0.0/16` | your own private network in AWS | everything lives inside it |
| **2 public subnets** (`10.0.0.0/24`, `10.0.1.0/24`) | one per Availability Zone | hold the load balancer and the NAT gateway |
| **2 private subnets** (`10.0.10.0/24`, `10.0.11.0/24`) | one per Availability Zone | hold every EC2 instance, the databases and the Instance Connect Endpoint |
| **Internet gateway** | the VPC's door to the internet | makes the public subnets public |
| **Public route table** | `0.0.0.0/0` goes to the internet gateway | what *makes* a subnet public |
| **NAT gateway** | lets private machines start outbound connections | instances must download Python packages and read secrets at boot |
| **Private route table** | `0.0.0.0/0` goes to the NAT gateway | private subnets can reach out but nothing can reach in |
| **Application Load Balancer** | the only public entry point | spreads requests, health-checks instances, drops bad ones |
| **Auto Scaling group** | keeps 2 to 4 instances running | replaces failed instances, adds more under load |
| **2 x RDS PostgreSQL** | shard 1 and shard 2 | your app picks the shard by hashing the user name |
| **EC2 Instance Connect Endpoint** | a managed door into private subnets | SSH from the console with no public IP, no bastion, no open port 22 |
| **Secrets Manager** | generated DB password and JWT key | nothing secret appears in the template or in your shell history |

### Why a NAT gateway if you only listed an internet gateway?

A machine in a private subnet has no public IP, so it cannot talk to the internet even if there is an internet gateway. But at boot each instance must run `dnf install`, `pip install`, fetch your code from S3 and read secrets. The NAT gateway is the one-way door that allows exactly that. (The alternative is baking a ready-made image, which is a good next step but harder to learn from.)

### Traffic rules in one picture

Each layer only accepts traffic from the layer in front of it, using **security groups that reference each other** (not IP ranges):

| Security group | Allows inbound | From |
|---|---|---|
| ALB | TCP 80 | the whole internet |
| Instances | TCP 8000 | the ALB security group only |
| Instances | TCP 22 | the Instance Connect Endpoint security group only |
| Databases | TCP 5432 | the instance security group only |

---

## 2. Concepts you will meet

**Networking**

- A subnet is **public** only because its route table sends `0.0.0.0/0` to an internet gateway (and its instances have public IPs). A **private** subnet is simply one whose route table does not.
- Every route table has an implicit `10.0.0.0/16 -> local` route, which is why all subnets in the VPC can talk to each other.

**Load balancing and scaling**

- The load balancer sends requests to a **target group**. The target group runs **health checks** (`GET /healthz` every 15 s) and only routes to healthy instances.
- The Auto Scaling group (ASG) builds instances from a **launch template** (image, size, security group, startup script). With `HealthCheckType: ELB`, an instance that fails the load balancer's check is **terminated and replaced**.
- A **target-tracking policy** says "keep average CPU near 50%" and the ASG adds or removes instances to match.

**CloudFormation vocabulary**

| Term | Meaning |
|---|---|
| **Template** | a YAML file describing resources |
| **Nested stack** | a stack created by another stack: a root template lists child templates, so a big setup is split into small files |
| **`package`** | AWS CLI command that uploads child templates to S3 and rewrites their addresses |
| **Stack** | one deployed instance of a template; deleting the stack deletes its resources |
| **Parameters** | inputs you can change per deployment (a child's inputs are filled in by the root) |
| **`!Ref`** | "the ID of that resource" (or the value of that parameter) |
| **`!GetAtt`** | "an attribute of that resource", e.g. the database address |
| **`!Sub`** | text with `${Name}` placeholders filled in |
| **`!Select` / `!GetAZs`** | pick an Availability Zone by position |
| **`DependsOn`** | "create this only after that" (CloudFormation also infers order from `!Ref`) |
| **`CreationPolicy`** | the stack waits until instances report success with `cfn-signal` |
| **`UpdatePolicy`** | how the ASG replaces instances when the template changes |
| **Outputs** | values a stack hands back: printed for you (the website URL) or passed to other stacks |
| **Dynamic reference** | `{{resolve:secretsmanager:...}}` reads a secret while CloudFormation runs |

---

## 3. Before you start

You need:

- An **AWS account** and an IAM user or role allowed to create VPC, EC2, ELB, RDS, IAM roles, Secrets Manager and CloudFormation resources (an administrator is simplest for learning).
- **AWS CLI v2**, configured with `aws configure` (check with `aws sts get-caller-identity`).
- `zip`, `curl` and `python3` on your computer.

Set these variables once in your terminal. Pick any region that has at least two Availability Zones (this guide uses Mumbai as the example):

```bash
export AWS_REGION=ap-south-1
export AWS_DEFAULT_REGION=$AWS_REGION
export STACK=code-runner
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export BUCKET=code-runner-artifacts-$ACCOUNT_ID-$AWS_REGION
echo $BUCKET
```

> **Cost warning.** This is not a free-tier setup. The NAT gateway, the load balancer and the two databases bill by the hour, roughly 0.10 to 0.15 USD per hour combined (about 3 USD per day) depending on region. Section 12 shows how to delete everything. Do not leave it running.

---

## 4. Project layout

```text
code-runner-aws/
├── root.yaml                  # the root stack: your parameters + the six child stacks below
├── packaged.yaml              # created in 7.2 by `aws cloudformation package`; this is what you deploy
├── templates/
│   ├── network.yaml           # VPC, 2 public + 2 private subnets, internet gateway, NAT, route tables
│   ├── security.yaml          # security groups: ALB, instances, database, Instance Connect Endpoint
│   ├── database.yaml          # generated secrets + the two RDS PostgreSQL shards
│   ├── loadbalancer.yaml      # Application Load Balancer, target group, listener
│   ├── compute.yaml           # instance role, launch template + startup script, Auto Scaling group
│   └── connect.yaml           # EC2 Instance Connect Endpoint (console SSH)
├── app.zip                    # created in 5.6: the app/ folder zipped, uploaded to S3
└── app/
    ├── app.py                 # your Flask API (one-line timeout fix)
    ├── apply_schema.py        # creates the users table on both shards at instance boot
    ├── requirements.txt       # Python dependencies
    ├── schema.sql             # the users table definition
    └── static/
        └── index.html         # small web page served at /
```

```bash
mkdir -p code-runner-aws/app/static code-runner-aws/templates
cd code-runner-aws
```

---

## 5. The application files

### 5.1 `app/app.py`

Save your Flask file here. It is **unchanged except for one line**, the timeout check near the bottom of `execute()`:

```python
# before:  if SANDBOX and result.returncode in (124, 137):
if SANDBOX and result.returncode in (124, 137, 152, -9, -24):
```

Why: when the sandboxed process is killed, `sudo` relays the kill signal, so Python sees return code `-9` rather than `137`. I ran your exact `sudo -n -u sandbox prlimit ... timeout -s KILL 5 python3` command on a Linux machine and an infinite loop returned `-9`, so the original check never matched and a runaway script came back as "Success". The extra values cover the other ways the limit can fire.

```python
import hashlib
import os
import shutil
import socket
import subprocess
import tempfile
from datetime import timedelta

import dataset
from dotenv import load_dotenv
from flask import Flask, jsonify, request, send_from_directory
from flask_jwt_extended import (
    JWTManager,
    create_access_token,
    create_refresh_token,
    get_jwt_identity,
    jwt_required,
)
from sqlalchemy.exc import IntegrityError
from werkzeug.security import check_password_hash, generate_password_hash

load_dotenv()

app = Flask(__name__, static_folder="static", static_url_path="/static")
app.config["JWT_SECRET_KEY"] = os.environ["JWT_SECRET_KEY"]
app.config["JWT_ACCESS_TOKEN_EXPIRES"] = timedelta(minutes=30)
app.config["JWT_REFRESH_TOKEN_EXPIRES"] = timedelta(days=7)
jwt = JWTManager(app)

REGION = os.environ.get("REGION", "local")
SANDBOX = os.environ.get("SANDBOX_MODE", "off") == "on"
RUNNER_TMP = os.environ.get("RUNNER_TMP")  # where job dirs live (None = system tmp)

# ---------------------------------------------------------------- shards ----
SHARD_URLS = [os.environ["SHARD1_URL"], os.environ["SHARD2_URL"]]

# dataset keeps one DB connection per worker thread, so pool_size >= threads.
shards = [
    dataset.connect(
        url,
        engine_kwargs={"pool_pre_ping": True, "pool_size": 8, "max_overflow": 0},
    )
    for url in SHARD_URLS
]
# load_table fails fast if schema.sql was not applied (instead of silently
# creating a table without the UNIQUE constraint).
user_tables = [s.load_table("users") for s in shards]


def shard_index(name: str) -> int:
    """Stable, process-independent hash (Python's hash() is randomised)."""
    digest = hashlib.sha256(name.encode("utf-8")).digest()
    return int.from_bytes(digest[:8], "big") % len(shards)


def parse_identity():
    shard, _, uid = get_jwt_identity().partition(":")
    shard, uid = int(shard), int(uid)
    if not 0 <= shard < len(shards):
        raise ValueError("bad shard")
    return shard, uid


# ---------------------------------------------------------- health & info ----
@app.route("/healthz")
def healthz():
    """Shallow check used by the load balancer: is the process alive?"""
    return jsonify(status="ok")


@app.route("/readyz")
def readyz():
    """Deep check for humans: can we reach both shards?"""
    try:
        for s in shards:
            s.query("SELECT 1")
        return jsonify(status="ready", shards=len(shards))
    except Exception as e:  # noqa: BLE001
        return jsonify(status="not ready", error=str(e)), 503


@app.route("/info")
def info():
    return jsonify(region=REGION, host=socket.gethostname(), shards=len(shards))


@app.route("/")
def index():
    return send_from_directory(app.static_folder, "index.html")


# ------------------------------------------------------------------- auth ----
@app.route("/signup", methods=["POST"])
def signup():
    data = request.get_json(silent=True) or {}
    name = (data.get("name") or "").strip().lower()
    password = data.get("password") or ""
    if not name or not password:
        return jsonify(error="name and password are required"), 400

    idx = shard_index(name)
    users = user_tables[idx]
    if users.find_one(name=name):
        return jsonify(error="user already exists"), 409
    try:
        user_id = users.insert(
            {"name": name, "password": generate_password_hash(password)}
        )
    except IntegrityError:
        return jsonify(error="user already exists"), 409
    return jsonify(message="signup success", id=user_id, shard=idx, region=REGION), 201


@app.route("/signin", methods=["POST"])
def signin():
    data = request.get_json(silent=True) or {}
    name = (data.get("name") or "").strip().lower()
    password = data.get("password") or ""
    if not name or not password:
        return jsonify(error="name and password are required"), 400

    idx = shard_index(name)
    user = user_tables[idx].find_one(name=name)
    if not user or not check_password_hash(user["password"], password):
        return jsonify(error="invalid credentials"), 401

    identity = f"{idx}:{user['id']}"
    return jsonify(
        access_token=create_access_token(identity=identity),
        refresh_token=create_refresh_token(identity=identity),
        region=REGION,
    )


@app.route("/refresh", methods=["POST"])
@jwt_required(refresh=True)
def refresh():
    return jsonify(access_token=create_access_token(identity=get_jwt_identity()))


@app.route("/me", methods=["GET"])
@jwt_required()
def me():
    try:
        shard, uid = parse_identity()
    except ValueError:
        return jsonify(error="invalid token"), 401
    user = user_tables[shard].find_one(id=uid)
    if not user:
        return jsonify(error="user not found"), 404
    return jsonify(id=user["id"], name=user["name"], shard=shard, region=REGION)


# ---------------------------------------------------------------- execute ----
def run_python(code: str):
    tmp_dir = tempfile.mkdtemp(dir=RUNNER_TMP)
    try:
        script = os.path.join(tmp_dir, "script.py")
        with open(script, "w") as f:
            f.write(code)

        if SANDBOX:
            # Job dir is owned by the API user; the sandbox user may only
            # traverse the dir and read the script.
            os.chmod(tmp_dir, 0o711)
            os.chmod(script, 0o644)
            cmd = [
                "sudo", "-n", "-u", "sandbox",
                "/usr/bin/prlimit",
                "--cpu=5",             # seconds of CPU
                "--as=268435456",      # 256 MB address space
                "--nproc=64",          # fork-bomb brake
                "--nofile=64",
                "--fsize=1048576",     # 1 MB max file written
                "/usr/bin/timeout", "-s", "KILL", "5",   # wall-clock limit
                "/usr/bin/python3", "-I", "script.py",
            ]
        else:
            cmd = ["python3", "-I", "script.py"]

        return subprocess.run(
            cmd,
            cwd=tmp_dir,
            capture_output=True,
            text=True,
            errors="replace",
            timeout=8,                       # outer safety net
            env={"PATH": "/usr/bin:/bin"},
        )
    finally:
        shutil.rmtree(tmp_dir, ignore_errors=True)


@app.route("/execute", methods=["POST"])
@jwt_required()
def execute():
    data = request.get_json(silent=True) or {}
    code = data.get("code")
    if not code:
        return jsonify(error="Please provide code to run"), 400
    if len(code) > 20_000:
        return jsonify(error="code too large"), 413
    try:
        result = run_python(code)
    except subprocess.TimeoutExpired:
        return jsonify(error="execution timed out"), 408
    # 124/137 = `timeout` fired; -9 = sudo relayed the SIGKILL; -24/152 = CPU limit (SIGXCPU)
    if SANDBOX and result.returncode in (124, 137, 152, -9, -24):
        return jsonify(error="execution timed out (5s)"), 408
    return jsonify(
        message="Success",
        stdout=result.stdout[:10_000],
        stderr=result.stderr[:10_000],
        returncode=result.returncode,
        region=REGION,
    )


if __name__ == "__main__":
    from waitress import serve

    serve(
        app,
        host=os.environ.get("HOST", "127.0.0.1"),
        port=int(os.environ.get("PORT", "8000")),
        threads=8,
    )
```

### 5.2 `app/requirements.txt`

```text
Flask==3.0.3
Flask-JWT-Extended==4.6.0
dataset>=1.6.2
psycopg2-binary>=2.9
python-dotenv>=1.0
waitress>=3.0
SQLAlchemy>=2.0
```

### 5.3 `app/schema.sql`

Your code calls `load_table("users")` on purpose, so it fails fast when the table is missing. Something must create the table on both shards. This file is that definition, and it is written to be re-runnable.

```sql
-- Applied to BOTH shards at instance boot. Safe to run many times.
CREATE TABLE IF NOT EXISTS users (
    id         BIGSERIAL PRIMARY KEY,
    name       TEXT        NOT NULL UNIQUE,
    password   TEXT        NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### 5.4 `app/apply_schema.py`

Each instance runs this at boot. It retries while the databases finish starting, and takes a Postgres advisory lock so two instances booting at the same moment cannot collide.

```python
"""Create the users table on both shards. Runs on every instance at boot, so it must be idempotent
and safe when two instances start at the same moment."""
import os
import sys
import time

import psycopg2

HERE = os.path.dirname(os.path.abspath(__file__))
SQL = open(os.path.join(HERE, "schema.sql"), encoding="utf-8").read()

for var in ("SHARD1_URL", "SHARD2_URL"):
    url = os.environ[var]
    conn = None
    for attempt in range(1, 31):          # the database may still be starting: retry for ~2.5 minutes
        try:
            conn = psycopg2.connect(url, connect_timeout=5)
            break
        except psycopg2.OperationalError as exc:
            print(f"{var}: attempt {attempt} failed: {exc}".strip(), flush=True)
            time.sleep(5)
    if conn is None:
        sys.exit(f"{var}: database unreachable")
    with conn, conn.cursor() as cur:       # `with conn` = one transaction, committed at the end
        cur.execute("SELECT pg_advisory_xact_lock(727274)")   # instances take turns, no CREATE TABLE race
        cur.execute(SQL)
    conn.close()
    print(f"{var}: schema ready", flush=True)
```

### 5.5 `app/static/index.html`

Your `/` route serves this file. It is a small page to sign up, sign in and run code, and it shows which instance answered (refresh a few times to watch the load balancer rotate).

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Code Runner</title>
<style>
  body { font: 16px/1.5 system-ui, sans-serif; max-width: 42rem; margin: 2rem auto; padding: 0 1rem; }
  input, textarea, button { font: inherit; padding: .4rem .6rem; margin: .2rem 0; }
  textarea { width: 100%; height: 9rem; font-family: ui-monospace, monospace; }
  pre { background: #f2f2f2; padding: .6rem; overflow: auto; }
  .row { display: flex; gap: .5rem; flex-wrap: wrap; }
  #badge { color: #555; font-size: .9rem; }
</style>
</head>
<body>
<h1>Code Runner</h1>
<p id="badge">loading...</p>
<div class="row">
  <input id="name" placeholder="name">
  <input id="pw" type="password" placeholder="password">
  <button onclick="auth('signup')">Sign up</button>
  <button onclick="auth('signin')">Sign in</button>
</div>
<textarea id="code">print("hello from EC2")</textarea>
<div><button onclick="run()">Run</button></div>
<pre id="out"></pre>
<script>
let token = null;
const out = (x) => document.getElementById("out").textContent = typeof x === "string" ? x : JSON.stringify(x, null, 2);
async function call(path, opts = {}) {
  const r = await fetch(path, { ...opts, headers: { "Content-Type": "application/json", ...(token ? { Authorization: "Bearer " + token } : {}) } });
  return { status: r.status, body: await r.json().catch(() => ({})) };
}
async function info() {
  const { body } = await call("/info");
  document.getElementById("badge").textContent = `served by ${body.host} | region ${body.region}`;
}
async function auth(kind) {
  const body = JSON.stringify({ name: name.value, password: pw.value });
  const res = await call("/" + kind, { method: "POST", body });
  if (res.body.access_token) token = res.body.access_token;
  out(res); info();
}
async function run() { out(await call("/execute", { method: "POST", body: JSON.stringify({ code: code.value }) })); info(); }
info();
</script>
</body>
</html>
```

### 5.6 Package and upload the code

Instances fetch the code from a private S3 bucket at boot. The bucket must exist **before** the stack, because the stack's instances read from it while starting. The same bucket will also hold the template files in section 7.

```bash
cd app
zip -r ../app.zip . -x '*.pyc' -x '__pycache__/*'
cd ..

aws s3 mb s3://$BUCKET --region $AWS_REGION
aws s3 cp app.zip s3://$BUCKET/app.zip
```

The zip must contain `app.py` at its top level (not inside an `app/` folder). Check with `unzip -l app.zip`.

---

## 6. The templates, one file per layer

### 6.1 Single file or several? Both work

CloudFormation does not care how many files you use. You can keep everything in one `template.yaml` (about 580 lines for this project) or split it. Splitting is better once a template grows, because each file is short, has one job, and can be read, reviewed and changed on its own.

CloudFormation has no "include this file" keyword inside a template. The standard way to use several files is **nested stacks**: one small **root** template that creates several `AWS::CloudFormation::Stack` resources, each pointing at a **child** template. The AWS CLI command `aws cloudformation package` uploads the child files to S3 and fills in their addresses, so you still deploy with **one command** and delete with **one command**.

The split used here, one file per layer:

| File | What is inside | Needs from other files | Hands out |
|---|---|---|---|
| `root.yaml` | parameters you set, and the six stacks below | (nothing) | the website URL and other results |
| `templates/network.yaml` | VPC, 4 subnets, internet gateway, NAT gateway, 2 route tables | nothing | VPC and subnet IDs |
| `templates/security.yaml` | the 4 security groups and their rules | VPC ID | security group IDs |
| `templates/database.yaml` | generated secrets, the 2 RDS shards | private subnets, DB security group | secret ARNs, database addresses |
| `templates/loadbalancer.yaml` | load balancer, target group, listener | VPC, public subnets, ALB security group | target group ARN, DNS name |
| `templates/compute.yaml` | instance role, launch template + startup script, Auto Scaling group, scaling policy | subnets, instance security group, target group, secrets, database addresses | Auto Scaling group name |
| `templates/connect.yaml` | EC2 Instance Connect Endpoint | one private subnet, its security group | endpoint ID |

How the pieces hand values to each other (an arrow means "uses an output of"):

```mermaid
flowchart LR
    net["network.yaml"] --> sec["security.yaml"]
    net --> db["database.yaml"]
    sec --> db
    net --> lb["loadbalancer.yaml"]
    sec --> lb
    net --> con["connect.yaml"]
    sec --> con
    net --> comp["compute.yaml"]
    sec --> comp
    db --> comp
    lb --> comp
```

Each child declares **Parameters** (its inputs) and **Outputs** (what it hands back). `root.yaml` connects them: `!GetAtt NetworkStack.Outputs.VpcId` means "the output named `VpcId` of the network stack", and passing it to another child as a parameter is what creates the dependency. CloudFormation works out the build order from those arrows, so nothing needs an explicit `DependsOn` across files.

Create the folders and the seven files (the order below is the order to read them in):

```bash
mkdir -p templates
```

### 6.2 `root.yaml`

The root has the parameters you may change (only `ArtifactBucket` is required) and one `AWS::CloudFormation::Stack` per child. `TemplateURL: ./templates/network.yaml` is a local path now; `package` (section 7) replaces it with an S3 address.

Notice `NamePrefix: !Ref AWS::StackName`. Inside a child stack, `AWS::StackName` is the *child's* generated name (something like `code-runner-ComputeStack-1AB2CD3`), which would make ugly tags and break the `describe-instances` filters later in this guide. So the root passes its own name down, and children use it for `Name` tags.

`LatestAmiId` is a special parameter type that asks AWS Systems Manager for the newest Amazon Linux 2023 image on every deployment, so you never hard-code an AMI ID (they differ per region).

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: >-
  Root stack for the Flask code-runner API: wires together the network, security, database,
  load balancer, compute and console-access templates in ./templates.

Parameters:
  ArtifactBucket:
    Type: String
    Description: S3 bucket, in the SAME region as this stack, that holds the application zip
  ArtifactKey:
    Type: String
    Default: app.zip
    Description: Object key of the application zip inside the bucket
  InstanceType:
    Type: String
    Default: t3.micro
    AllowedValues: [t3.micro, t3.small, t3.medium]
  DesiredCapacity:
    Type: Number
    Default: 2
    MinValue: 2
    MaxValue: 4
    Description: How many API instances to run (the group can still scale up to 4 on CPU)
  PostgresVersion:
    Type: String
    Default: "16"
    Description: RDS PostgreSQL major version
  LatestAmiId:
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64
    Description: Always resolves to the newest Amazon Linux 2023 AMI (x86_64)

Resources:
  NetworkStack:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: ./templates/network.yaml
      Parameters:
        NamePrefix: !Ref AWS::StackName

  SecurityStack:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: ./templates/security.yaml
      Parameters:
        VpcId: !GetAtt NetworkStack.Outputs.VpcId

  DatabaseStack:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: ./templates/database.yaml
      Parameters:
        NamePrefix: !Ref AWS::StackName
        PrivateSubnetAId: !GetAtt NetworkStack.Outputs.PrivateSubnetAId
        PrivateSubnetBId: !GetAtt NetworkStack.Outputs.PrivateSubnetBId
        DbSecurityGroupId: !GetAtt SecurityStack.Outputs.DbSecurityGroupId
        PostgresVersion: !Ref PostgresVersion

  LoadBalancerStack:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: ./templates/loadbalancer.yaml
      Parameters:
        VpcId: !GetAtt NetworkStack.Outputs.VpcId
        PublicSubnetAId: !GetAtt NetworkStack.Outputs.PublicSubnetAId
        PublicSubnetBId: !GetAtt NetworkStack.Outputs.PublicSubnetBId
        AlbSecurityGroupId: !GetAtt SecurityStack.Outputs.AlbSecurityGroupId

  ComputeStack:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: ./templates/compute.yaml
      Parameters:
        NamePrefix: !Ref AWS::StackName
        ArtifactBucket: !Ref ArtifactBucket
        ArtifactKey: !Ref ArtifactKey
        InstanceType: !Ref InstanceType
        DesiredCapacity: !Ref DesiredCapacity
        LatestAmiId: !Ref LatestAmiId
        PrivateSubnetAId: !GetAtt NetworkStack.Outputs.PrivateSubnetAId
        PrivateSubnetBId: !GetAtt NetworkStack.Outputs.PrivateSubnetBId
        InstanceSecurityGroupId: !GetAtt SecurityStack.Outputs.InstanceSecurityGroupId
        TargetGroupArn: !GetAtt LoadBalancerStack.Outputs.TargetGroupArn
        DbSecretArn: !GetAtt DatabaseStack.Outputs.DbSecretArn
        JwtSecretArn: !GetAtt DatabaseStack.Outputs.JwtSecretArn
        Shard1Address: !GetAtt DatabaseStack.Outputs.Shard1Address
        Shard2Address: !GetAtt DatabaseStack.Outputs.Shard2Address

  ConnectStack:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: ./templates/connect.yaml
      Parameters:
        SubnetId: !GetAtt NetworkStack.Outputs.PrivateSubnetAId
        SecurityGroupId: !GetAtt SecurityStack.Outputs.EiceSecurityGroupId

Outputs:
  AppUrl:
    Description: Open this in a browser
    Value: !Sub "http://${LoadBalancerStack.Outputs.DnsName}"
  AutoScalingGroupName:
    Value: !GetAtt ComputeStack.Outputs.AutoScalingGroupName
  TargetGroupArn:
    Value: !GetAtt LoadBalancerStack.Outputs.TargetGroupArn
  Shard1Endpoint:
    Value: !GetAtt DatabaseStack.Outputs.Shard1Address
  Shard2Endpoint:
    Value: !GetAtt DatabaseStack.Outputs.Shard2Address
  InstanceConnectEndpointId:
    Value: !GetAtt ConnectStack.Outputs.InstanceConnectEndpointId
```

### 6.3 `templates/network.yaml`

The VPC, the four subnets, the internet gateway, the NAT gateway and both route tables.

| Route table | Destination | Target | Associated with |
|---|---|---|---|
| `PublicRouteTable` | `10.0.0.0/16` | local (implicit) | public A, public B |
| | `0.0.0.0/0` | **internet gateway** | |
| `PrivateRouteTable` | `10.0.0.0/16` | local (implicit) | private A, private B |
| | `0.0.0.0/0` | **NAT gateway** | |

Things worth noticing:

- `!Select [0, !GetAZs ""]` means "the first Availability Zone of whatever region you deploy into", so the same file works in any region.
- `DependsOn: GatewayAttachment` on the public route and the Elastic IP matters: an internet gateway must be attached to the VPC before anything can route to it. (Inside one file, `DependsOn` is still the right tool.)
- The NAT gateway lives in a **public** subnet (it needs the internet gateway) and the private route table points at it.
- Only the public subnets have `MapPublicIpOnLaunch: true`.
- The `Outputs` at the bottom are the file's public interface: the IDs other files need.

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Network layer: VPC, 2 public + 2 private subnets, internet gateway, NAT gateway, route tables."

Parameters:
  NamePrefix:
    Type: String
    Description: Name prefix for tags (the root stack name)

Resources:
  # =====================================================================
  # 1. NETWORK: VPC, 2 public + 2 private subnets, internet gateway, NAT, route tables
  # =====================================================================
  Vpc:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
      EnableDnsSupport: true
      EnableDnsHostnames: true
      Tags:
        - Key: Name
          Value: !Sub "${NamePrefix}-vpc"

  InternetGateway:
    Type: AWS::EC2::InternetGateway
    Properties:
      Tags:
        - Key: Name
          Value: !Sub "${NamePrefix}-igw"

  GatewayAttachment:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref Vpc
      InternetGatewayId: !Ref InternetGateway

  PublicSubnetA:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      AvailabilityZone: !Select [0, !GetAZs ""]
      CidrBlock: 10.0.0.0/24
      MapPublicIpOnLaunch: true
      Tags:
        - Key: Name
          Value: !Sub "${NamePrefix}-public-a"

  PublicSubnetB:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      AvailabilityZone: !Select [1, !GetAZs ""]
      CidrBlock: 10.0.1.0/24
      MapPublicIpOnLaunch: true
      Tags:
        - Key: Name
          Value: !Sub "${NamePrefix}-public-b"

  PrivateSubnetA:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      AvailabilityZone: !Select [0, !GetAZs ""]
      CidrBlock: 10.0.10.0/24
      Tags:
        - Key: Name
          Value: !Sub "${NamePrefix}-private-a"

  PrivateSubnetB:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      AvailabilityZone: !Select [1, !GetAZs ""]
      CidrBlock: 10.0.11.0/24
      Tags:
        - Key: Name
          Value: !Sub "${NamePrefix}-private-b"

  # --- public route table: default route to the internet gateway ---
  PublicRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref Vpc
      Tags:
        - Key: Name
          Value: !Sub "${NamePrefix}-public-rt"

  PublicDefaultRoute:
    Type: AWS::EC2::Route
    DependsOn: GatewayAttachment
    Properties:
      RouteTableId: !Ref PublicRouteTable
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId: !Ref InternetGateway

  PublicSubnetARouteAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PublicSubnetA
      RouteTableId: !Ref PublicRouteTable

  PublicSubnetBRouteAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PublicSubnetB
      RouteTableId: !Ref PublicRouteTable

  # --- NAT gateway: lets PRIVATE instances reach out (pip, dnf, AWS APIs) but nobody reach in ---
  NatEip:
    Type: AWS::EC2::EIP
    DependsOn: GatewayAttachment
    Properties:
      Domain: vpc

  NatGateway:
    Type: AWS::EC2::NatGateway
    Properties:
      AllocationId: !GetAtt NatEip.AllocationId
      SubnetId: !Ref PublicSubnetA
      Tags:
        - Key: Name
          Value: !Sub "${NamePrefix}-nat"

  # --- private route table: default route to the NAT gateway (NOT to the internet gateway) ---
  PrivateRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref Vpc
      Tags:
        - Key: Name
          Value: !Sub "${NamePrefix}-private-rt"

  PrivateDefaultRoute:
    Type: AWS::EC2::Route
    Properties:
      RouteTableId: !Ref PrivateRouteTable
      DestinationCidrBlock: 0.0.0.0/0
      NatGatewayId: !Ref NatGateway

  PrivateSubnetARouteAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PrivateSubnetA
      RouteTableId: !Ref PrivateRouteTable

  PrivateSubnetBRouteAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PrivateSubnetB
      RouteTableId: !Ref PrivateRouteTable

Outputs:
  VpcId:
    Value: !Ref Vpc
  PublicSubnetAId:
    Value: !Ref PublicSubnetA
  PublicSubnetBId:
    Value: !Ref PublicSubnetB
  PrivateSubnetAId:
    Value: !Ref PrivateSubnetA
  PrivateSubnetBId:
    Value: !Ref PrivateSubnetB
```

### 6.4 `templates/security.yaml`

One security group per tier. Each tier only accepts traffic from the tier in front of it, by naming that group.

Why are the two instance rules separate resources instead of being written inside `InstanceSecurityGroup`? Because the Instance Connect Endpoint group refers to the instance group (egress) and the instance group refers to the endpoint group (ingress). Two groups pointing at each other is a circular dependency, which CloudFormation refuses. Making the ingress rules their own resources breaks the circle.

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Security layer: one security group per tier, each allowing traffic only from the tier in front."

Parameters:
  VpcId:
    Type: AWS::EC2::VPC::Id
    Description: VPC the groups belong to

Resources:
  # =====================================================================
  # 2. SECURITY GROUPS: each layer only accepts traffic from the layer in front of it
  # =====================================================================
  AlbSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Load balancer - HTTP from the internet
      VpcId: !Ref VpcId
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0

  InstanceSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: API instances - no inbound rules here; see the two rules below
      VpcId: !Ref VpcId

  InstanceIngressFromAlb:
    Type: AWS::EC2::SecurityGroupIngress
    Properties:
      GroupId: !Ref InstanceSecurityGroup
      Description: API port, only from the load balancer
      IpProtocol: tcp
      FromPort: 8000
      ToPort: 8000
      SourceSecurityGroupId: !Ref AlbSecurityGroup

  InstanceIngressFromEice:
    Type: AWS::EC2::SecurityGroupIngress
    Properties:
      GroupId: !Ref InstanceSecurityGroup
      Description: SSH, only from the EC2 Instance Connect Endpoint
      IpProtocol: tcp
      FromPort: 22
      ToPort: 22
      SourceSecurityGroupId: !Ref EiceSecurityGroup

  EiceSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: EC2 Instance Connect Endpoint - may only open SSH to the API instances
      VpcId: !Ref VpcId
      SecurityGroupEgress:
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          DestinationSecurityGroupId: !Ref InstanceSecurityGroup

  DbSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Databases - PostgreSQL only from the API instances
      VpcId: !Ref VpcId
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 5432
          ToPort: 5432
          SourceSecurityGroupId: !Ref InstanceSecurityGroup

Outputs:
  AlbSecurityGroupId:
    Value: !Ref AlbSecurityGroup
  InstanceSecurityGroupId:
    Value: !Ref InstanceSecurityGroup
  EiceSecurityGroupId:
    Value: !Ref EiceSecurityGroup
  DbSecurityGroupId:
    Value: !Ref DbSecurityGroup
```

### 6.5 `templates/database.yaml`

CloudFormation generates a 24-character database password and a 48-character JWT signing key (punctuation excluded so they are safe inside a connection URL). Nobody types or sees them. Then two identical PostgreSQL instances sit in the private subnets, `PubliclyAccessible: false`, reachable only from the instance security group. The password reaches RDS through a dynamic reference (`{{resolve:secretsmanager:...}}`), so it never appears in any template.

For learning, the databases are deliberately cheap and disposable: single-AZ, no automated backups, `DeletionPolicy: Delete` (RDS would otherwise take a final snapshot you then have to clean up). **Do not copy those settings to production.**

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Data layer: generated secrets and two RDS PostgreSQL instances (the two shards) in the private subnets."

Parameters:
  NamePrefix:
    Type: String
    Description: Name prefix for tags (the root stack name)
  PrivateSubnetAId:
    Type: AWS::EC2::Subnet::Id
  PrivateSubnetBId:
    Type: AWS::EC2::Subnet::Id
  DbSecurityGroupId:
    Type: AWS::EC2::SecurityGroup::Id
  PostgresVersion:
    Type: String
    Default: "16"
    Description: RDS PostgreSQL major version

Resources:
  # =====================================================================
  # 1. SECRETS: CloudFormation generates the passwords; instances read them at boot
  # =====================================================================
  DbSecret:
    Type: AWS::SecretsManager::Secret
    Properties:
      Description: Master password shared by both database shards
      GenerateSecretString:
        SecretStringTemplate: '{"username": "app"}'
        GenerateStringKey: password
        PasswordLength: 24
        ExcludePunctuation: true

  JwtSecret:
    Type: AWS::SecretsManager::Secret
    Properties:
      Description: Signing key for the API's JWT tokens
      GenerateSecretString:
        PasswordLength: 48
        ExcludePunctuation: true

  # =====================================================================
  # 2. DATABASES: two PostgreSQL instances = the two shards, in the private subnets
  # =====================================================================
  DbSubnetGroup:
    Type: AWS::RDS::DBSubnetGroup
    Properties:
      DBSubnetGroupDescription: Private subnets for the shards
      SubnetIds:
        - !Ref PrivateSubnetAId
        - !Ref PrivateSubnetBId

  Shard1:
    Type: AWS::RDS::DBInstance
    DeletionPolicy: Delete
    Properties:
      Engine: postgres
      EngineVersion: !Ref PostgresVersion
      DBInstanceClass: db.t4g.micro
      AllocatedStorage: "20"
      StorageType: gp3
      StorageEncrypted: true
      DBName: runner
      MasterUsername: app
      MasterUserPassword: !Sub "{{resolve:secretsmanager:${DbSecret}:SecretString:password}}"
      DBSubnetGroupName: !Ref DbSubnetGroup
      VPCSecurityGroups:
        - !Ref DbSecurityGroupId
      PubliclyAccessible: false
      MultiAZ: false
      BackupRetentionPeriod: 0
      DeleteAutomatedBackups: true
      Tags:
        - Key: Name
          Value: !Sub "${NamePrefix}-shard1"

  Shard2:
    Type: AWS::RDS::DBInstance
    DeletionPolicy: Delete
    Properties:
      Engine: postgres
      EngineVersion: !Ref PostgresVersion
      DBInstanceClass: db.t4g.micro
      AllocatedStorage: "20"
      StorageType: gp3
      StorageEncrypted: true
      DBName: runner
      MasterUsername: app
      MasterUserPassword: !Sub "{{resolve:secretsmanager:${DbSecret}:SecretString:password}}"
      DBSubnetGroupName: !Ref DbSubnetGroup
      VPCSecurityGroups:
        - !Ref DbSecurityGroupId
      PubliclyAccessible: false
      MultiAZ: false
      BackupRetentionPeriod: 0
      DeleteAutomatedBackups: true
      Tags:
        - Key: Name
          Value: !Sub "${NamePrefix}-shard2"

Outputs:
  DbSecretArn:
    Value: !Ref DbSecret
  JwtSecretArn:
    Value: !Ref JwtSecret
  Shard1Address:
    Value: !GetAtt Shard1.Endpoint.Address
  Shard2Address:
    Value: !GetAtt Shard2.Endpoint.Address
```

### 6.6 `templates/loadbalancer.yaml`

The ALB sits in both public subnets. The target group health-checks `/healthz`, which is your app's **shallow** check (is the process alive?). That choice is deliberate: your `/readyz` also queries both databases. If a database hiccuped, a deep health check would mark **every** instance unhealthy at once, the ASG would start replacing all of them, and a small blip would become an outage.

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Entry point: internet-facing Application Load Balancer, target group and HTTP listener."

Parameters:
  VpcId:
    Type: AWS::EC2::VPC::Id
  PublicSubnetAId:
    Type: AWS::EC2::Subnet::Id
  PublicSubnetBId:
    Type: AWS::EC2::Subnet::Id
  AlbSecurityGroupId:
    Type: AWS::EC2::SecurityGroup::Id

Resources:
  # =====================================================================
  # 1. LOAD BALANCER: in the public subnets, forwards to instances in the private ones
  # =====================================================================
  LoadBalancer:
    Type: AWS::ElasticLoadBalancingV2::LoadBalancer
    Properties:
      Type: application
      Scheme: internet-facing
      Subnets:
        - !Ref PublicSubnetAId
        - !Ref PublicSubnetBId
      SecurityGroups:
        - !Ref AlbSecurityGroupId

  TargetGroup:
    Type: AWS::ElasticLoadBalancingV2::TargetGroup
    Properties:
      VpcId: !Ref VpcId
      Protocol: HTTP
      Port: 8000
      TargetType: instance
      HealthCheckPath: /healthz
      HealthCheckIntervalSeconds: 15
      HealthCheckTimeoutSeconds: 5
      HealthyThresholdCount: 2
      UnhealthyThresholdCount: 3
      Matcher:
        HttpCode: "200"
      TargetGroupAttributes:
        - Key: deregistration_delay.timeout_seconds
          Value: "30"

  Listener:
    Type: AWS::ElasticLoadBalancingV2::Listener
    Properties:
      LoadBalancerArn: !Ref LoadBalancer
      Port: 80
      Protocol: HTTP
      DefaultActions:
        - Type: forward
          TargetGroupArn: !Ref TargetGroup

Outputs:
  DnsName:
    Value: !GetAtt LoadBalancer.DNSName
  TargetGroupArn:
    Value: !Ref TargetGroup
```

### 6.7 `templates/compute.yaml`

The longest file, because it contains the startup script (`UserData`). It starts with the instance's IAM role (the least it needs: read two secrets, read one S3 object, report its boot status to CloudFormation), then the launch template and the Auto Scaling group.

The script runs once, as root, when an instance first boots:

| Stage | What it does | Why |
|---|---|---|
| 1 | installs `pip`, `unzip`, `iptables`, the CloudFormation helper | needs the NAT |
| 2 | creates two Linux users: `runner` (runs the API) and `sandbox` (runs submitted code) | privilege separation |
| 3 | downloads `app.zip` from S3, installs requirements | your code |
| 4 | reads both secrets and writes `/etc/runner.env` (mode 600, owned by `runner`) | secrets stay off disk for everyone else; `set +x` keeps them out of the log |
| 5 | sudo rule + firewall rule for the sandbox | see below |
| 6 | creates the systemd service for the API | starts on boot, restarts if it crashes |
| 7 | runs `apply_schema.py`, then starts the API | tables exist before traffic |
| 8 | waits for `/healthz`, then `cfn-signal` success | tells CloudFormation this instance is good |

**The sandbox, and why stage 5 matters on AWS.** Your app runs submitted code as the `sandbox` user through `sudo -n -u sandbox prlimit ...` (the `SANDBOX_MODE=on` path you already wrote). Two Linux rules support that:

- `runner ALL=(sandbox) NOPASSWD: /usr/bin/prlimit` lets the API user run **only** `prlimit`, and only as `sandbox`.
- `iptables ... --uid-owner sandbox -j REJECT` blocks **all network access for the sandbox user**. Without it, a user could submit code that calls the instance metadata service (`169.254.169.254`) and steals the instance's IAM credentials, which here can read your secrets. I tested both rules on a real Linux machine: the sandbox user is refused, and the normal user is not.

The service deliberately omits systemd's `NoNewPrivileges`, because `sudo` has to be allowed to switch users.

Other settings worth understanding:

- **`MetadataOptions: HttpTokens: required`** forces IMDSv2 (session tokens), which blocks the simplest metadata-stealing tricks.
- **`CreationPolicy` with `Count: !Ref DesiredCapacity`**: the stack stays `CREATE_IN_PROGRESS` until that many instances have sent a success signal. If the script fails, the instance sends a failure signal and the stack rolls back, instead of reporting success on a broken app.
- **`cfn-signal --stack ${AWS::StackName}`**: this is one of the few places where the *child's* stack name is exactly what you want, because the Auto Scaling group lives in this child stack and the signal must reach the stack that owns it. The IAM policy's `SignalResource` permission uses the same name for the same reason.
- **`UpdatePolicy: AutoScalingRollingUpdate`**: if you change the template later (a new instance type, a changed script), instances are replaced one at a time, waiting for each to be healthy.
- **`HealthCheckGracePeriod: 300`** gives a new instance five minutes to boot before the load balancer's verdict counts.
- **No `DependsOn` list here.** Because this file receives the target group ARN, database addresses and secret ARNs as parameters, `root.yaml` only starts this stack after the load balancer, database, network and security stacks have finished. The listener, the NAT route and both databases are therefore guaranteed to exist.

> **Gotcha for anyone editing this script.** Inside `!Sub`, every `${Something}` is a CloudFormation placeholder. A normal shell variable written `${VAR}` would be misread. This script uses `$VAR` without braces for shell variables for exactly that reason (or write `${!VAR}` to produce a literal `${VAR}`).

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Compute layer: instance IAM role, launch template (with the startup script), Auto Scaling group and CPU scaling policy."

Parameters:
  NamePrefix:
    Type: String
    Description: Name prefix for tags (the root stack name)
  ArtifactBucket:
    Type: String
  ArtifactKey:
    Type: String
  InstanceType:
    Type: String
  DesiredCapacity:
    Type: Number
  LatestAmiId:
    Type: AWS::EC2::Image::Id
  PrivateSubnetAId:
    Type: AWS::EC2::Subnet::Id
  PrivateSubnetBId:
    Type: AWS::EC2::Subnet::Id
  InstanceSecurityGroupId:
    Type: AWS::EC2::SecurityGroup::Id
  TargetGroupArn:
    Type: String
  DbSecretArn:
    Type: String
  JwtSecretArn:
    Type: String
  Shard1Address:
    Type: String
  Shard2Address:
    Type: String

Resources:
  # =====================================================================
  # 1. IAM: what an instance is allowed to do
  # =====================================================================
  InstanceRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service: ec2.amazonaws.com
            Action: sts:AssumeRole
      Policies:
        - PolicyName: code-runner-instance
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action: secretsmanager:GetSecretValue
                Resource:
                  - !Ref DbSecretArn
                  - !Ref JwtSecretArn
              - Effect: Allow
                Action: s3:GetObject
                Resource: !Sub "arn:aws:s3:::${ArtifactBucket}/${ArtifactKey}"
              - Effect: Allow
                Action: cloudformation:SignalResource
                Resource: !Sub "arn:aws:cloudformation:${AWS::Region}:${AWS::AccountId}:stack/${AWS::StackName}/*"

  InstanceProfile:
    Type: AWS::IAM::InstanceProfile
    Properties:
      Roles:
        - !Ref InstanceRole

  # =====================================================================
  # 2. COMPUTE: launch template (what an instance looks like) + Auto Scaling group (how many)
  # =====================================================================
  LaunchTemplate:
    Type: AWS::EC2::LaunchTemplate
    Properties:
      LaunchTemplateData:
        ImageId: !Ref LatestAmiId
        InstanceType: !Ref InstanceType
        IamInstanceProfile:
          Arn: !GetAtt InstanceProfile.Arn
        SecurityGroupIds:
          - !Ref InstanceSecurityGroupId
        MetadataOptions:
          HttpTokens: required
          HttpEndpoint: enabled
          HttpPutResponseHopLimit: 1
        TagSpecifications:
          - ResourceType: instance
            Tags:
              - Key: Name
                Value: !Sub "${NamePrefix}-api"
        UserData:
          Fn::Base64: !Sub |
            #!/bin/bash
            exec > >(tee -a /var/log/runner-bootstrap.log) 2>&1
            set -euxo pipefail

            # ---- 1. tooling (needs the NAT gateway) ----
            dnf install -y aws-cfn-bootstrap python3-pip unzip iptables-nft
            dnf install -y ec2-instance-connect || true

            # tell CloudFormation whether this instance came up healthy
            signal() { /opt/aws/bin/cfn-signal -e "$1" --stack ${AWS::StackName} --resource AutoScalingGroup --region ${AWS::Region} || true; }
            trap 'signal 1' ERR

            # ---- 2. users: "runner" runs the API, "sandbox" runs submitted code ----
            useradd --system --no-create-home --shell /sbin/nologin runner
            useradd --system --no-create-home --shell /sbin/nologin sandbox

            # ---- 3. application code from S3 ----
            mkdir -p /opt/runner /var/lib/runner-jobs
            aws s3 cp s3://${ArtifactBucket}/${ArtifactKey} /tmp/app.zip --region ${AWS::Region}
            unzip -o /tmp/app.zip -d /opt/runner
            pip3 install --no-cache-dir -r /opt/runner/requirements.txt
            chmod -R go-w /opt/runner
            chown runner:runner /var/lib/runner-jobs
            chmod 711 /var/lib/runner-jobs

            # ---- 4. secrets -> a private environment file ----
            set +x   # keep the secrets out of the bootstrap log
            DB_PASSWORD=$(aws secretsmanager get-secret-value --secret-id ${DbSecretArn} --region ${AWS::Region} --query SecretString --output text | python3 -c 'import sys, json; print(json.load(sys.stdin)["password"])')
            JWT_SECRET=$(aws secretsmanager get-secret-value --secret-id ${JwtSecretArn} --region ${AWS::Region} --query SecretString --output text)
            umask 077
            cat > /etc/runner.env <<ENV
            HOST=0.0.0.0
            PORT=8000
            REGION=${AWS::Region}
            SANDBOX_MODE=on
            RUNNER_TMP=/var/lib/runner-jobs
            JWT_SECRET_KEY=$JWT_SECRET
            SHARD1_URL=postgresql://app:$DB_PASSWORD@${Shard1Address}:5432/runner?sslmode=require
            SHARD2_URL=postgresql://app:$DB_PASSWORD@${Shard2Address}:5432/runner?sslmode=require
            ENV
            chown runner:runner /etc/runner.env
            chmod 600 /etc/runner.env
            umask 022

            # ---- 5. sandbox rules ----
            # (a) the API user may run commands as "sandbox" and nothing else
            echo 'runner ALL=(sandbox) NOPASSWD: /usr/bin/prlimit' > /etc/sudoers.d/runner-sandbox
            chmod 440 /etc/sudoers.d/runner-sandbox
            visudo -cf /etc/sudoers.d/runner-sandbox
            # (b) submitted code gets NO network: otherwise it could read this instance's AWS credentials
            cat > /etc/systemd/system/sandbox-firewall.service <<'UNIT'
            [Unit]
            Description=Block all network access for the sandbox user
            After=network.target
            [Service]
            Type=oneshot
            RemainAfterExit=yes
            ExecStart=/usr/sbin/iptables -I OUTPUT -m owner --uid-owner sandbox -j REJECT
            ExecStop=/usr/sbin/iptables -D OUTPUT -m owner --uid-owner sandbox -j REJECT
            [Install]
            WantedBy=multi-user.target
            UNIT

            # ---- 6. the API as a systemd service ----
            # note: no NoNewPrivileges here, because sudo must be allowed to switch to the sandbox user
            cat > /etc/systemd/system/runner-api.service <<'UNIT'
            [Unit]
            Description=Code runner API
            After=network-online.target sandbox-firewall.service
            Wants=sandbox-firewall.service
            [Service]
            User=runner
            WorkingDirectory=/opt/runner
            EnvironmentFile=/etc/runner.env
            ExecStart=/usr/bin/python3 /opt/runner/app.py
            Restart=always
            RestartSec=2
            [Install]
            WantedBy=multi-user.target
            UNIT

            systemctl daemon-reload
            systemctl enable --now sandbox-firewall

            # ---- 7. database tables (both shards), then start the API ----
            set -a; . /etc/runner.env; set +a
            python3 /opt/runner/apply_schema.py
            set -x
            systemctl enable --now runner-api

            # ---- 8. wait until the API answers, then report success ----
            for i in $(seq 1 30); do
              curl -fsS http://127.0.0.1:8000/healthz && break
              sleep 2
            done
            curl -fsS http://127.0.0.1:8000/healthz
            signal 0

  AutoScalingGroup:
    Type: AWS::AutoScaling::AutoScalingGroup
    CreationPolicy:
      ResourceSignal:
        Count: !Ref DesiredCapacity
        Timeout: PT20M
    UpdatePolicy:
      AutoScalingRollingUpdate:
        MinInstancesInService: 1
        MaxBatchSize: 1
        PauseTime: PT15M
        WaitOnResourceSignals: true
    Properties:
      MinSize: "2"
      MaxSize: "4"
      DesiredCapacity: !Ref DesiredCapacity
      LaunchTemplate:
        LaunchTemplateId: !Ref LaunchTemplate
        Version: !GetAtt LaunchTemplate.LatestVersionNumber
      VPCZoneIdentifier:
        - !Ref PrivateSubnetAId
        - !Ref PrivateSubnetBId
      TargetGroupARNs:
        - !Ref TargetGroupArn
      HealthCheckType: ELB
      HealthCheckGracePeriod: 300
      Tags:
        - Key: Name
          Value: !Sub "${NamePrefix}-api"
          PropagateAtLaunch: true

  CpuScalingPolicy:
    Type: AWS::AutoScaling::ScalingPolicy
    Properties:
      AutoScalingGroupName: !Ref AutoScalingGroup
      PolicyType: TargetTrackingScaling
      TargetTrackingConfiguration:
        PredefinedMetricSpecification:
          PredefinedMetricType: ASGAverageCPUUtilization
        TargetValue: 50

Outputs:
  AutoScalingGroupName:
    Value: !Ref AutoScalingGroup
```

### 6.8 `templates/connect.yaml`

The endpoint is what lets the AWS console open an SSH session to an instance that has no public IP. It is a managed network interface placed in a private subnet, protected by its own security group that may only talk to the instances on port 22. One endpoint can reach instances in any subnet of the VPC.

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Console access: EC2 Instance Connect Endpoint so you can open a shell on private instances from the AWS console."

Parameters:
  SubnetId:
    Type: AWS::EC2::Subnet::Id
  SecurityGroupId:
    Type: AWS::EC2::SecurityGroup::Id

Resources:
  InstanceConnectEndpoint:
    Type: AWS::EC2::InstanceConnectEndpoint
    Properties:
      SubnetId: !Ref SubnetId
      SecurityGroupIds:
        - !Ref SecurityGroupId
      PreserveClientIp: false

Outputs:
  InstanceConnectEndpointId:
    Value: !Ref InstanceConnectEndpoint
```

Your folder should now match the tree in section 4.

---

## 7. Deploy

### 7.1 Check each file

`validate-template` catches indentation and structure mistakes without creating anything. Run it on every child file (they validate on their own):

```bash
for f in templates/*.yaml; do
  aws cloudformation validate-template --template-body file://$f > /dev/null && echo "ok  $f"
done
```

### 7.2 Package: upload the children, rewrite the addresses

`root.yaml` points at local files, but CloudFormation can only read templates from S3. `package` uploads every child to your bucket and writes a copy of the root with real S3 addresses:

```bash
aws cloudformation package \
  --template-file root.yaml \
  --s3-bucket $BUCKET \
  --s3-prefix templates \
  --output-template-file packaged.yaml
```

Open `packaged.yaml` and look at any `TemplateURL`: `./templates/network.yaml` has become `https://s3.<region>.amazonaws.com/<bucket>/templates/<hash>`. The hash changes whenever the file's content changes, so unchanged files are not re-uploaded.

> **Rule to remember:** you always deploy `packaged.yaml`, never `root.yaml`. After editing *any* template file, run `package` again before `deploy`.

### 7.3 Deploy

```bash
aws cloudformation deploy \
  --template-file packaged.yaml \
  --stack-name $STACK \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides ArtifactBucket=$BUCKET
```

`CAPABILITY_IAM` is you confirming "yes, this creates IAM roles". It is given once, on the root, and covers the nested stacks. The whole thing takes **15 to 25 minutes**, mostly waiting for the databases. In a second terminal, watch the six nested stacks appear:

```bash
aws cloudformation describe-stack-resources --stack-name $STACK \
  --query 'StackResources[].[LogicalResourceId,ResourceStatus]' --output table
```

For the detailed event stream of the root:

```bash
aws cloudformation describe-stack-events --stack-name $STACK \
  --query 'StackEvents[0:15].[Timestamp,ResourceStatus,LogicalResourceId,ResourceStatusReason]' --output table
```

In the CloudFormation console the nested stacks are listed under **Stacks** with the label *Nested*, and the root's **Resources** tab links to each one.

Roughly what you will see, in order. Stacks with no arrow between them run at the same time:

```mermaid
flowchart LR
    a["NetworkStack<br/>VPC, subnets, NAT, routes<br/>~2-4 min"] --> b["SecurityStack<br/>~1 min"]
    b --> c["DatabaseStack<br/>2 RDS instances<br/>~8-12 min"]
    b --> d["LoadBalancerStack<br/>~2-3 min"]
    b --> g["ConnectStack<br/>~2-3 min"]
    c --> e["ComputeStack<br/>ASG + 2 instances<br/>boot script ~4-6 min"]
    d --> e
    e --> f["cfn-signal success<br/>root CREATE_COMPLETE"]
```

When the command returns, get your URL from the root's outputs:

```bash
export URL=$(aws cloudformation describe-stacks --stack-name $STACK \
  --query "Stacks[0].Outputs[?OutputKey=='AppUrl'].OutputValue" --output text)
echo $URL
```

Open it in a browser.

---

## 8. Verify everything

### 8.1 The API through the load balancer

```bash
curl -s $URL/healthz
echo
for i in 1 2 3 4 5 6; do curl -s $URL/info; echo; done
```

`/info` returns the instance's `host` name. Across six requests you should see **two different hostnames** (`ip-10-0-10-x...` and `ip-10-0-11-x...`): one per private subnet, so the load balancer is spreading traffic across both Availability Zones.

```bash
curl -s -X POST $URL/signup -H 'content-type: application/json' -d '{"name":"alice","password":"pw12345"}'
echo
TOKEN=$(curl -s -X POST $URL/signin -H 'content-type: application/json' \
  -d '{"name":"alice","password":"pw12345"}' | python3 -c 'import sys,json; print(json.load(sys.stdin)["access_token"])')
curl -s $URL/me -H "Authorization: Bearer $TOKEN"
echo
curl -s -X POST $URL/execute -H "Authorization: Bearer $TOKEN" -H 'content-type: application/json' \
  -d '{"code":"print(2 + 2)"}'
echo
```

`/signup` shows a `shard` number (0 or 1) telling you which database the user landed in. Sign up a few more names and you will see both.

### 8.2 The sandbox

An infinite loop should be stopped after about five seconds with HTTP 408:

```bash
curl -s -o /dev/null -w 'status %{http_code}\n' -X POST $URL/execute \
  -H "Authorization: Bearer $TOKEN" -H 'content-type: application/json' \
  -d '{"code":"while True: pass"}'
```

Submitted code must not reach the network (including the instance metadata service):

```bash
cat > net.json <<'JSON'
{"code": "import socket\ntry:\n    socket.create_connection(('169.254.169.254', 80), 3)\n    print('REACHED the metadata service')\nexcept Exception as e:\n    print('blocked:', e)"}
JSON
curl -s -X POST $URL/execute -H "Authorization: Bearer $TOKEN" -H 'content-type: application/json' -d @net.json
```

You want `blocked: ...` in `stdout`. If you ever see `REACHED`, stop and check the `sandbox-firewall` service (section 9).

### 8.3 The load balancer's view

```bash
export TG=$(aws cloudformation describe-stacks --stack-name $STACK \
  --query "Stacks[0].Outputs[?OutputKey=='TargetGroupArn'].OutputValue" --output text)
aws elbv2 describe-target-health --target-group-arn $TG \
  --query 'TargetHealthDescriptions[].[Target.Id,TargetHealth.State]' --output table
```

Both targets should say `healthy`.

### 8.4 The instances really are private

```bash
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=$STACK-api" "Name=instance-state-name,Values=running" \
  --query 'Reservations[].Instances[].[InstanceId,PrivateIpAddress,PublicIpAddress,SubnetId]' --output table
```

The public IP column is `None` for every instance. The only public things in the whole system are the load balancer and the NAT gateway's address.

---

## 9. SSH into a private instance from the AWS console

This is what the Instance Connect Endpoint is for. There is no key pair to manage and no port 22 open to the internet.

**In the console**

1. Open **EC2 -> Instances** and select one of the `code-runner-api` instances.
2. Click **Connect**.
3. Choose the **EC2 Instance Connect** tab.
4. Under **Connection type**, choose **Connect using EC2 Instance Connect Endpoint**.
5. Select the endpoint created by the stack (if the list is empty, wait a few minutes: a new endpoint takes a while to become *Available*). Username `ec2-user`.
6. Click **Connect**. A browser terminal opens inside the private instance.

**From your own terminal** (AWS CLI v2.12 or newer), the same path without the browser:

```bash
INSTANCE_ID=$(aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=$STACK-api" "Name=instance-state-name,Values=running" \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)
aws ec2-instance-connect ssh --instance-id $INSTANCE_ID --connection-type eice --os-user ec2-user
```

You need IAM permission for `ec2-instance-connect:OpenTunnel` and `ec2-instance-connect:SendSSHPublicKey` (an administrator already has them). Every connection attempt is logged in CloudTrail.

**Things to try once you are in**

```bash
sudo systemctl status runner-api            # is the API running?
sudo journalctl -u runner-api -n 50         # its logs
sudo cat /var/log/runner-bootstrap.log      # everything the startup script did
curl -s localhost:8000/readyz               # deep check: can this instance reach both shards?
sudo systemctl status sandbox-firewall      # the network block for submitted code
sudo -u sandbox curl -m 3 https://example.com   # should fail: the sandbox has no network
curl -s -m 3 https://example.com | head -c 80   # your own user can still reach out, via the NAT
```

---

## 10. Watch Auto Scaling work

### 10.1 Kill an instance

```bash
export ASG=$(aws cloudformation describe-stacks --stack-name $STACK \
  --query "Stacks[0].Outputs[?OutputKey=='AutoScalingGroupName'].OutputValue" --output text)

aws autoscaling terminate-instance-in-auto-scaling-group \
  --instance-id $INSTANCE_ID --no-should-decrement-desired-capacity
```

Keep calling `curl $URL/info`: the site stays up, served by the other instance. After a minute the group launches a replacement, which runs the startup script and joins the load balancer once healthy.

```bash
aws autoscaling describe-scaling-activities --auto-scaling-group-name $ASG \
  --max-items 5 --query 'Activities[].[StartTime,StatusCode,Description]' --output table
```

### 10.2 Push it with load (scale out)

The target-tracking policy wants average CPU near 50%. Burn some CPU through the API for a few minutes:

```bash
seq 1 3000 | xargs -P 40 -I{} curl -s -o /dev/null -X POST $URL/execute \
  -H "Authorization: Bearer $TOKEN" -H 'content-type: application/json' \
  -d '{"code":"print(sum(i*i for i in range(3000000)))"}'
```

CloudWatch needs a few one-minute readings above the target before it reacts, so expect to wait **3 to 6 minutes**, then run the activities command above. Instances grow from 2 toward 4. After the load stops, the group scales back in after a longer cool-down (about 15 minutes).

### 10.3 Deploy a new version of your code

Code reaches instances at boot, so a new version means new instances. Edit `app/app.py`, rebuild and upload the zip, then ask the ASG to replace its instances gradually:

```bash
cd app && zip -r ../app.zip . -x '*.pyc' -x '__pycache__/*' && cd ..
aws s3 cp app.zip s3://$BUCKET/app.zip

aws autoscaling start-instance-refresh --auto-scaling-group-name $ASG \
  --preferences '{"MinHealthyPercentage": 50, "InstanceWarmup": 120}'

aws autoscaling describe-instance-refreshes --auto-scaling-group-name $ASG \
  --query 'InstanceRefreshes[0].[Status,PercentageComplete]'
```

With `MinHealthyPercentage: 50` and two instances, one is replaced at a time and the site keeps answering.

### 10.4 Change the infrastructure and update the stack

Edit one of the template files (for example the `DesiredCapacity` default in `root.yaml`, or an instance setting in `templates/compute.yaml`), then package and deploy again:

```bash
aws cloudformation package --template-file root.yaml --s3-bucket $BUCKET \
  --s3-prefix templates --output-template-file packaged.yaml

aws cloudformation deploy --template-file packaged.yaml --stack-name $STACK \
  --capabilities CAPABILITY_IAM --parameter-overrides ArtifactBucket=$BUCKET DesiredCapacity=3 \
  --no-execute-changeset
```

CloudFormation computes a **change set** (what will be added, modified, replaced) and, with `--no-execute-changeset`, stops there so you can read it in the console (**Stacks -> code-runner -> Change sets**) and execute or delete it. Only the nested stacks whose files changed are touched: edit `compute.yaml` and the network and database stacks are left alone. Drop the flag to apply immediately.

---

## 11. Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `validate-template` fails | indentation mistake in that file; the error names a line |
| `package` fails, or `TemplateURL` not found | run it from the folder that contains `root.yaml` and `templates/` |
| Deploy ignores a change you made | you edited a file but deployed an old `packaged.yaml`: run `package` again |
| Root says `Embedded stack ... was not successfully created` | the real cause is inside that nested stack: copy the stack ARN from the root event and run `aws cloudformation describe-stack-events --stack-name <arn>`; the first `CREATE_FAILED` event has the reason |
| `ComputeStack` fails at `AutoScalingGroup` ("Failed to receive 2 resource signal(s)") | the startup script failed on the instances. See the debug recipe below |
| Failure: `Cannot find version 16 for postgres` | pick a valid version: `aws rds describe-db-engine-versions --engine postgres --query 'DBEngineVersions[].EngineVersion'` then pass `PostgresVersion=<value>` |
| `AccessDenied` / S3 `404` in the bootstrap log | zip not at `s3://$BUCKET/app.zip`, bucket in another region, or wrong `ArtifactBucket` |
| `no pg_hba.conf entry ... no encryption` | the connection string lost `?sslmode=require` (RDS PostgreSQL 15+ requires TLS) |
| Targets stay `unhealthy` | check `sudo journalctl -u runner-api` on the instance; also the instance security group must allow 8000 from the ALB group |
| Browser times out but `describe-target-health` is healthy | the ALB security group must allow port 80 and the ALB must be in the **public** subnets |
| Instance cannot download packages | no route to the NAT: check `PrivateDefaultRoute` and that the NAT gateway is `available` |
| EC2 console cannot connect: "endpoint not found" / timeout | wait until the endpoint state is `create-complete`; confirm the instance security group allows 22 from the endpoint group; if it still times out, temporarily allow 22 from `10.0.0.0/16` |
| `/execute` always "Success" with a returncode of -9 | the original `(124, 137)` check: use the one-line fix in section 5.1 |
| Sign-in works on one instance, fails on another | instances have different `JWT_SECRET_KEY`: they must all read the same secret (the template does) |

**Debugging a failed boot.** On failure CloudFormation rolls back and deletes the instances, which also deletes the logs. To keep them, create the stack with rollback disabled, then open the console connection from section 9 and read `/var/log/runner-bootstrap.log`:

```bash
aws cloudformation create-stack --stack-name $STACK --template-body file://packaged.yaml \
  --capabilities CAPABILITY_IAM --on-failure DO_NOTHING \
  --parameters ParameterKey=ArtifactBucket,ParameterValue=$BUCKET
```

(Delete the failed stack before trying again.)

---

## 12. Clean up

Delete the stack, wait for it to finish, then remove the bucket (CloudFormation did not create it, so it will not delete it):

```bash
aws cloudformation delete-stack --stack-name $STACK
aws cloudformation wait stack-delete-complete --stack-name $STACK

aws s3 rb s3://$BUCKET --force
```

Deleting the root stack deletes all six nested stacks. It takes 10 to 20 minutes. Afterwards confirm nothing is left billing: **VPC -> NAT gateways**, **EC2 -> Load balancers** and **RDS -> Databases** should be empty. The two generated secrets move to "scheduled for deletion" and disappear on their own; to remove them at once, find them with `aws secretsmanager list-secrets` and run `aws secretsmanager delete-secret --secret-id <arn> --force-delete-without-recovery`.

---

## 13. What this setup does and does not give you

**Good enough for learning, and realistic in shape:**
instances in private subnets only, one public entry point, layered security groups, secrets generated and never typed, instances replaced automatically, rolling updates, console SSH with no open port.

**Deliberately simplified. Fix these before real use:**

| Simplification | Better |
|---|---|
| **HTTP only** on port 80 | request a free certificate in ACM, add an HTTPS listener on 443, redirect 80 to 443, and point a Route 53 / Cloudflare name at the load balancer |
| **One NAT gateway**, in one Availability Zone | one NAT per AZ, each private subnet routing to its own |
| **Databases**: single-AZ, no backups, `DeletionPolicy: Delete` | Multi-AZ, backup retention, deletion protection, snapshot on delete |
| **Sharding**: lose a shard and you lose those users | read replicas or a single Multi-AZ database until you truly need shards |
| **Secrets** are read once at boot; rotation needs an instance refresh | rotation with the app re-reading secrets, or IAM database authentication |
| **Code delivered by zip at boot** (slow boots, "latest" is whatever is in S3) | build an AMI with EC2 Image Builder, or move to containers (ECS or EKS) |
| **Instance role can read the secrets**; sandbox is isolated by user + firewall | run submitted code in a separate micro-VM or container runtime (gVisor, Firecracker, Lambda) |
| **Scaling on CPU only** | add an `ALBRequestCountPerTarget` policy, alarms, a CloudWatch dashboard |
| **No WAF / rate limiting** on a public endpoint that runs user code | AWS WAF on the load balancer, per-user limits in the API |
| **One environment** | add a parameter file per environment (dev, prod) and run `package` + `deploy` from a CI pipeline |

---

## 14. What you learned

- A **public subnet** is one whose route table points at an internet gateway. A **private subnet** points at a NAT gateway (or nowhere).
- The load balancer is the only thing the internet touches. Everything else is reachable only through **security groups that name each other**.
- An **Auto Scaling group** is "keep N healthy copies of this launch template", and the load balancer's health check is what tells it which copies are healthy.
- **CloudFormation** is dependency-aware: it creates things in the right order, waits for instances to prove they work (`CreationPolicy`), updates with change sets, and deletes everything with one command.
- **Nested stacks** split one big template into small files that pass values to each other through Outputs and Parameters, while you still deploy and delete with one command.
- **EC2 Instance Connect Endpoint** gives you shell access to private machines without a bastion host or a public IP.