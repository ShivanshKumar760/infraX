# Deploy the code-runner API on one EC2 instance + RDS (default VPC) with CloudFormation

**One EC2 server, one RDS PostgreSQL database server, the AWS default VPC, one template. The smallest realistic AWS deployment of your Flask API.**

You describe the setup in a single YAML file (a CloudFormation *template*). AWS builds it, updates it and deletes it from that file. This is the simple sibling of the load-balancer + Auto Scaling guide: no private subnets, no NAT gateway, no load balancer. Good for learning, demos and small projects, and a clean first step before the bigger setup.

---

## 1. What you will build

```mermaid
flowchart TB
    user(["Users / browser"])
    admin(["You in the AWS console<br/>(Session Manager)"])
    ssm["AWS Systems Manager"]
    user -->|"HTTP :80"| eip
    subgraph VPC["Default VPC (already exists in your account)"]
        igw{{"Internet gateway<br/>(already there)"}}
        subgraph SUB["Default public subnets"]
            eip["Elastic IP<br/>fixed public address"]
            ec2["EC2 instance<br/>Flask API on port 80<br/>sandbox user for /execute"]
            rds[("RDS PostgreSQL<br/>one server, two databases:<br/>shard1 and shard2<br/>no public access")]
        end
    end
    eip --- igw
    eip --> ec2
    ec2 -->|":5432, TLS"| rds
    ec2 -.->|"outbound HTTPS: pip, S3, Secrets Manager, SSM"| igw
    admin --> ssm
    ssm -.->|"agent on the instance connects OUT to SSM"| ec2
```

| Piece | What it is | Why it is there |
|---|---|---|
| **Default VPC** | a network AWS creates in every region of every account | already has public subnets and an internet gateway, so we create no networking |
| **EC2 instance** (`t3.micro`) | the server running your API | `runner` user runs the app, `sandbox` user runs submitted code |
| **Elastic IP** | a fixed public address | the address survives stop and start |
| **RDS PostgreSQL** (`db.t4g.micro`) | a managed database server | your app needs two databases, so one server hosts both |
| **`shard1` and `shard2`** | two databases on that one server | your code still routes each user to a shard by hashing the name, exactly as before |
| **Security groups** | firewalls | the instance accepts only port 80; the database accepts only the instance |
| **Secrets Manager** | the generated DB password and JWT key | nothing secret is in the template or typed by you |
| **IAM role** | the server's permissions | read two secrets, read one S3 object, report boot status, allow Session Manager |
| **Session Manager** | a shell in the AWS console | no SSH key, no port 22 open |

### Why one RDS server for two shards?

Your code takes two connection URLs, `SHARD1_URL` and `SHARD2_URL`. Pointing them at **two databases on the same server** keeps the real two-shard routing logic (you can see users spread across both) while paying for one database server instead of two. Splitting onto separate servers later is a change of two URLs, not of code.

### How this differs from the load-balancer + Auto Scaling setup

| | This guide | ALB + Auto Scaling guide |
|---|---|---|
| Servers | 1, in a public subnet | 2 to 4, in private subnets |
| Entry point | the instance itself, on port 80 | Application Load Balancer |
| Survives instance failure | no, the site is down until you act | yes, replaced automatically |
| Networking you create | none (default VPC) | VPC, 4 subnets, route tables, NAT, internet gateway |
| Console access | Session Manager | Instance Connect Endpoint |
| Databases | 1 RDS server, 2 databases | 2 RDS servers |
| Rough cost | about 1 USD per day | about 3 USD per day |

---

## 2. Concepts you will meet

- **Default VPC.** Every AWS account gets one network per region at creation. Its subnets are *public*: they route to an internet gateway and give new instances a public IP automatically. That is why this template needs no network resources, only a reference to it.
- **Security group references.** The database rule says "allow 5432 from the *instance's security group*", not from an IP range. Whatever machine wears that group may connect, and nothing else can.
- **Session Manager (SSM).** A small agent preinstalled on Amazon Linux connects *out* to AWS. The console then relays a shell through that connection, so you never open an inbound port. Access is controlled by IAM, and sessions can be logged.
- **User data.** A script AWS passes to the instance. It runs **once, at first boot**. It is how this template installs and starts your app.
- **Creation policy / `cfn-signal`.** CloudFormation does not call the instance "created" when it boots; it waits until the startup script sends a success signal at the very end. A broken script therefore fails the stack instead of leaving a half-working server.
- **Dynamic reference.** `{{resolve:secretsmanager:...}}` lets CloudFormation read a secret while creating the database, so the password never appears in the template.

---

## 3. Before you start

You need:

- An **AWS account**, and an IAM user or role allowed to create EC2, RDS, IAM roles, Secrets Manager and CloudFormation resources (an administrator is simplest for learning).
- **AWS CLI v2**, configured with `aws configure` (check with `aws sts get-caller-identity`).
- `zip`, `curl` and `python3` on your computer.

Set these variables once. Pick any region (this guide uses Mumbai as the example):

```bash
export AWS_REGION=ap-south-1
export AWS_DEFAULT_REGION=$AWS_REGION
export STACK=code-runner-single
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export BUCKET=code-runner-single-$ACCOUNT_ID-$AWS_REGION
echo $BUCKET
```

### Find your default VPC and its subnets

The template takes the VPC and subnet IDs as inputs, so it works in any account and region. Look them up:

```bash
export VPC_ID=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true \
  --query 'Vpcs[0].VpcId' --output text)
export SUBNET_IDS=$(aws ec2 describe-subnets \
  --filters Name=vpc-id,Values=$VPC_ID Name=default-for-az,Values=true \
  --query 'Subnets[].SubnetId' --output text | tr '\t' ',')
echo "VPC:     $VPC_ID"
echo "Subnets: $SUBNET_IDS"
```

You should see one `vpc-...` and a comma-separated list of at least two `subnet-...` IDs (one per Availability Zone). If `VPC_ID` prints `None`, your account has no default VPC in this region (it was deleted). Recreate it with `aws ec2 create-default-vpc` and run the two commands again.

> **Cost note.** Not free-tier: the database and the public IPv4 address bill by the hour, roughly 1 USD per day in total (varies by region). Section 12 deletes everything. Do not leave it running.

---

## 4. Project layout

```text
code-runner-single/
├── template.yaml          # the whole CloudFormation template (section 6)
├── app.zip                # created in 5.6: the app/ folder zipped, uploaded to S3
└── app/
    ├── app.py             # your Flask API (one-line timeout fix)
    ├── apply_schema.py    # creates the shard2 database and the users table in both
    ├── requirements.txt   # Python dependencies
    ├── schema.sql         # the users table definition
    └── static/
        └── index.html     # small web page served at /
```

```bash
mkdir -p code-runner-single/app/static
cd code-runner-single
```

---

## 5. The application files

These are the same files as in the load-balancer guide, with **two differences**: `apply_schema.py` now also creates the second database, and the server listens on port 80 (set in the template, not in your code).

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

Your code calls `load_table("users")` on purpose, so it fails fast when the table is missing. This file defines the table and is written to be re-runnable.

```sql
-- Applied to BOTH shard databases at instance boot. Safe to run many times.
CREATE TABLE IF NOT EXISTS users (
    id         BIGSERIAL PRIMARY KEY,
    name       TEXT        NOT NULL UNIQUE,
    password   TEXT        NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### 5.4 `app/apply_schema.py`

Runs on the instance at boot. RDS creates the first database (`shard1`) itself because the template names it. This script creates `shard2`, then creates the `users` table in both. It retries while the database is still starting, and it is safe to run again.

`CREATE DATABASE` cannot run inside a transaction, which is why the first connection uses `autocommit`.

```python
"""Prepare the databases. Runs on the instance at boot, so it must be safe to run again.

One RDS server hosts BOTH shards as two separate databases:
  shard1  - created by RDS itself (the DBName in the template)
  shard2  - created here
Then the users table is created in each.
"""
import os
import sys
import time

import psycopg2
from psycopg2 import sql

HERE = os.path.dirname(os.path.abspath(__file__))
SCHEMA = open(os.path.join(HERE, "schema.sql"), encoding="utf-8").read()


def connect(url):
    for attempt in range(1, 31):          # the database may still be starting: retry for ~2.5 minutes
        try:
            return psycopg2.connect(url, connect_timeout=5)
        except psycopg2.OperationalError as exc:
            print(f"connect attempt {attempt} failed: {exc}".strip(), flush=True)
            time.sleep(5)
    sys.exit("database unreachable")


# 1. make sure the second database exists (CREATE DATABASE cannot run inside a transaction)
admin = connect(os.environ["SHARD1_URL"])
admin.autocommit = True
with admin.cursor() as cur:
    cur.execute("SELECT 1 FROM pg_database WHERE datname = %s", ("shard2",))
    if cur.fetchone() is None:
        cur.execute(sql.SQL("CREATE DATABASE {}").format(sql.Identifier("shard2")))
        print("created database shard2", flush=True)
admin.close()

# 2. the users table in both databases
for var in ("SHARD1_URL", "SHARD2_URL"):
    conn = connect(os.environ[var])
    with conn, conn.cursor() as cur:       # `with conn` = one transaction, committed at the end
        cur.execute(SCHEMA)
    conn.close()
    print(f"{var}: schema ready", flush=True)
```

### 5.5 `app/static/index.html`

Your `/` route serves this file: a small page to sign up, sign in and run code.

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

The instance fetches the code from a private S3 bucket at boot. The bucket must exist **before** the stack.

```bash
cd app
zip -r ../app.zip . -x '*.pyc' -x '__pycache__/*'
cd ..

aws s3 mb s3://$BUCKET --region $AWS_REGION
aws s3 cp app.zip s3://$BUCKET/app.zip
```

The zip must contain `app.py` at its top level (not inside an `app/` folder). Check with `unzip -l app.zip`.

---

## 6. The template

Save this as `template.yaml`. It is one file with about 290 lines; the walk-through after it explains each resource.

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: >-
  Flask code-runner API on ONE EC2 instance with ONE RDS PostgreSQL server (two shard databases),
  all inside the account's default VPC. Console access through Session Manager (no SSH port).

Parameters:
  ArtifactBucket:
    Type: String
    Description: S3 bucket, in the SAME region as this stack, that holds the application zip
  ArtifactKey:
    Type: String
    Default: app.zip
    Description: Object key of the application zip inside the bucket
  VpcId:
    Type: AWS::EC2::VPC::Id
    Description: The default VPC (the guide shows the command that finds its ID)
  SubnetIds:
    Type: List<AWS::EC2::Subnet::Id>
    Description: The default subnets of that VPC, comma separated (one per Availability Zone)
  InstanceType:
    Type: String
    Default: t3.micro
    AllowedValues: [t3.micro, t3.small, t3.medium]
  PostgresVersion:
    Type: String
    Default: "16"
    Description: RDS PostgreSQL major version
  LatestAmiId:
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64
    Description: Always resolves to the newest Amazon Linux 2023 AMI (x86_64)

Resources:
  # =====================================================================
  # 1. SECURITY GROUPS
  # =====================================================================
  InstanceSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: API instance - HTTP from the internet, nothing else inbound
      VpcId: !Ref VpcId
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0

  DbSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Database - PostgreSQL only from the API instance
      VpcId: !Ref VpcId
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 5432
          ToPort: 5432
          SourceSecurityGroupId: !Ref InstanceSecurityGroup

  # =====================================================================
  # 2. SECRETS: generated by CloudFormation, read by the instance at boot
  # =====================================================================
  DbSecret:
    Type: AWS::SecretsManager::Secret
    Properties:
      Description: Master password of the database server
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
  # 3. DATABASE: one RDS server. "shard1" is created by RDS, "shard2" by apply_schema.py
  # =====================================================================
  DbSubnetGroup:
    Type: AWS::RDS::DBSubnetGroup
    Properties:
      DBSubnetGroupDescription: Default-VPC subnets for the database
      SubnetIds: !Ref SubnetIds

  Database:
    Type: AWS::RDS::DBInstance
    DeletionPolicy: Delete
    Properties:
      Engine: postgres
      EngineVersion: !Ref PostgresVersion
      DBInstanceClass: db.t4g.micro
      AllocatedStorage: "20"
      StorageType: gp3
      StorageEncrypted: true
      DBName: shard1
      MasterUsername: app
      MasterUserPassword: !Sub "{{resolve:secretsmanager:${DbSecret}:SecretString:password}}"
      DBSubnetGroupName: !Ref DbSubnetGroup
      VPCSecurityGroups:
        - !Ref DbSecurityGroup
      PubliclyAccessible: false
      MultiAZ: false
      BackupRetentionPeriod: 0
      DeleteAutomatedBackups: true
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-db"

  # =====================================================================
  # 4. INSTANCE ROLE: what the server may do in AWS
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
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
      Policies:
        - PolicyName: code-runner-instance
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action: secretsmanager:GetSecretValue
                Resource:
                  - !Ref DbSecret
                  - !Ref JwtSecret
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
  # 5. THE SERVER, plus a fixed public address for it
  # =====================================================================
  AppInstance:
    Type: AWS::EC2::Instance
    CreationPolicy:
      ResourceSignal:
        Count: 1
        Timeout: PT15M
    Properties:
      ImageId: !Ref LatestAmiId
      InstanceType: !Ref InstanceType
      SubnetId: !Select [0, !Ref SubnetIds]
      SecurityGroupIds:
        - !Ref InstanceSecurityGroup
      IamInstanceProfile: !Ref InstanceProfile
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-api"
      UserData:
        Fn::Base64: !Sub |
          #!/bin/bash
          exec > >(tee -a /var/log/runner-bootstrap.log) 2>&1
          set -euxo pipefail

          # ---- 1. tooling ----
          dnf install -y aws-cfn-bootstrap python3-pip unzip iptables-nft

          # tell CloudFormation whether this server came up healthy
          signal() { /opt/aws/bin/cfn-signal -e "$1" --stack ${AWS::StackName} --resource AppInstance --region ${AWS::Region} || true; }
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
          DB_PASSWORD=$(aws secretsmanager get-secret-value --secret-id ${DbSecret} --region ${AWS::Region} --query SecretString --output text | python3 -c 'import sys, json; print(json.load(sys.stdin)["password"])')
          JWT_SECRET=$(aws secretsmanager get-secret-value --secret-id ${JwtSecret} --region ${AWS::Region} --query SecretString --output text)
          umask 077
          cat > /etc/runner.env <<ENV
          HOST=0.0.0.0
          PORT=80
          REGION=${AWS::Region}
          SANDBOX_MODE=on
          RUNNER_TMP=/var/lib/runner-jobs
          JWT_SECRET_KEY=$JWT_SECRET
          SHARD1_URL=postgresql://app:$DB_PASSWORD@${Database.Endpoint.Address}:5432/shard1?sslmode=require
          SHARD2_URL=postgresql://app:$DB_PASSWORD@${Database.Endpoint.Address}:5432/shard2?sslmode=require
          ENV
          chown runner:runner /etc/runner.env
          chmod 600 /etc/runner.env
          umask 022

          # ---- 5. sandbox rules ----
          # (a) the API user may run commands as "sandbox" and nothing else
          echo 'runner ALL=(sandbox) NOPASSWD: /usr/bin/prlimit' > /etc/sudoers.d/runner-sandbox
          chmod 440 /etc/sudoers.d/runner-sandbox
          visudo -cf /etc/sudoers.d/runner-sandbox
          # (b) submitted code gets NO network: otherwise it could read this server's AWS credentials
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

          # ---- 6. the API as a systemd service (listens on port 80) ----
          # AmbientCapabilities lets the non-root "runner" user use port 80.
          # No NoNewPrivileges: sudo must be allowed to switch to the sandbox user.
          cat > /etc/systemd/system/runner-api.service <<'UNIT'
          [Unit]
          Description=Code runner API
          After=network-online.target sandbox-firewall.service
          Wants=sandbox-firewall.service
          [Service]
          User=runner
          WorkingDirectory=/opt/runner
          EnvironmentFile=/etc/runner.env
          AmbientCapabilities=CAP_NET_BIND_SERVICE
          ExecStart=/usr/bin/python3 /opt/runner/app.py
          Restart=always
          RestartSec=2
          [Install]
          WantedBy=multi-user.target
          UNIT

          systemctl daemon-reload
          systemctl enable --now sandbox-firewall

          # ---- 7. create shard2 + the tables, then start the API ----
          set -a; . /etc/runner.env; set +a
          python3 /opt/runner/apply_schema.py
          set -x
          systemctl enable --now runner-api

          # ---- 8. wait until the API answers, then report success ----
          for i in $(seq 1 30); do
            curl -fsS http://127.0.0.1/healthz && break
            sleep 2
          done
          curl -fsS http://127.0.0.1/healthz
          signal 0

  ElasticIp:
    Type: AWS::EC2::EIP
    Properties:
      Domain: vpc
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-ip"

  ElasticIpAssociation:
    Type: AWS::EC2::EIPAssociation
    Properties:
      AllocationId: !GetAtt ElasticIp.AllocationId
      InstanceId: !Ref AppInstance

Outputs:
  AppUrl:
    Description: Open this in a browser
    Value: !Sub "http://${ElasticIp}"
  InstanceId:
    Value: !Ref AppInstance
  DatabaseAddress:
    Value: !GetAtt Database.Endpoint.Address
```

### 6.1 Walk-through

| Resource | What it does |
|---|---|
| `InstanceSecurityGroup` | the server's firewall: **only** TCP 80 from anywhere. There is no port 22, because access is through Session Manager. |
| `DbSecurityGroup` | the database's firewall: TCP 5432 **only from `InstanceSecurityGroup`**. |
| `DbSecret`, `JwtSecret` | CloudFormation generates a 24-character database password and a 48-character JWT key (punctuation excluded so they are safe in a connection URL). |
| `DbSubnetGroup` | tells RDS which subnets (at least two Availability Zones) it may use. We give it the default subnets. |
| `Database` | the PostgreSQL server. `DBName: shard1` makes RDS create the first database. `PubliclyAccessible: false` matters: in a default VPC, RDS would otherwise give it a public address. The password comes from `DbSecret` through a dynamic reference. |
| `InstanceRole` + `InstanceProfile` | the server's permissions: Session Manager (`AmazonSSMManagedInstanceCore`), read the two secrets, read the one S3 object, and send the boot signal. An *instance profile* is the wrapper that lets an EC2 instance wear a role. |
| `AppInstance` | the server. `SubnetId: !Select [0, !Ref SubnetIds]` picks the first default subnet. `CreationPolicy` makes the stack wait for the success signal. |
| `ElasticIp` + `ElasticIpAssociation` | a fixed public address and its attachment to the instance. |
| `Outputs` | `AppUrl` is the address to open; `InstanceId` is what you connect to. |

### 6.2 What the startup script does

It runs once, as root, at first boot (inside `UserData`):

| Stage | What it does | Why |
|---|---|---|
| 1 | installs `pip`, `unzip`, `iptables`, the CloudFormation helper | |
| 2 | creates two Linux users: `runner` (runs the API) and `sandbox` (runs submitted code) | privilege separation |
| 3 | downloads `app.zip` from S3, installs requirements | your code |
| 4 | reads both secrets and writes `/etc/runner.env` (mode 600, owned by `runner`) | secrets stay readable by the API user only; `set +x` keeps them out of the log |
| 5 | sudo rule + firewall rule for the sandbox | see below |
| 6 | creates the systemd service for the API on port 80 | starts on boot, restarts if it crashes |
| 7 | runs `apply_schema.py` (creates `shard2`, then the tables), then starts the API | tables exist before traffic |
| 8 | waits for `/healthz`, then sends the success signal | tells CloudFormation the server is good |

**The sandbox.** Your app runs submitted code as the `sandbox` user through `sudo -n -u sandbox prlimit ...` (the `SANDBOX_MODE=on` path you already wrote). Two Linux rules support that:

- `runner ALL=(sandbox) NOPASSWD: /usr/bin/prlimit` lets the API user run **only** `prlimit`, and only as `sandbox`.
- `iptables ... --uid-owner sandbox -j REJECT` blocks **all network access for the sandbox user**. Without it, submitted code could call the instance metadata service (`169.254.169.254`) and steal the server's IAM credentials, which here can read your secrets. I tested both rules on a real Linux machine: the sandbox user is refused, and the normal user is not.

**Port 80 without root.** The service sets `AmbientCapabilities=CAP_NET_BIND_SERVICE`, which lets the unprivileged `runner` user listen on port 80. The unit deliberately omits systemd's `NoNewPrivileges`, because `sudo` must be allowed to switch to the sandbox user.

> **Gotcha for anyone editing this script.** Inside `!Sub`, every `${Something}` is a CloudFormation placeholder. A normal shell variable written `${VAR}` would be misread. This script uses `$VAR` without braces for shell variables for exactly that reason (or write `${!VAR}` to produce a literal `${VAR}`).

---

## 7. Deploy

Check the template for syntax errors first (creates nothing):

```bash
aws cloudformation validate-template --template-body file://template.yaml
```

Deploy:

```bash
aws cloudformation deploy \
  --template-file template.yaml \
  --stack-name $STACK \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides ArtifactBucket=$BUCKET VpcId=$VPC_ID SubnetIds=$SUBNET_IDS
```

`CAPABILITY_IAM` is you confirming "yes, this template creates an IAM role". It takes **10 to 15 minutes**, mostly waiting for the database. In a second terminal, watch it work:

```bash
aws cloudformation describe-stack-events --stack-name $STACK \
  --query 'StackEvents[0:12].[Timestamp,ResourceStatus,LogicalResourceId,ResourceStatusReason]' --output table
```

Roughly what you will see, in order:

```mermaid
flowchart LR
    a["Security groups,<br/>secrets, IAM role<br/>~1 min"] --> b["Database<br/>~5-8 min"]
    b --> c["Instance launches,<br/>startup script runs<br/>~3-5 min"]
    c --> d["success signal"]
    d --> e["Elastic IP attached<br/>CREATE_COMPLETE"]
```

The Elastic IP is attached **after** the instance reports success, so the final address only works at the very end. Get it:

```bash
export URL=$(aws cloudformation describe-stacks --stack-name $STACK \
  --query "Stacks[0].Outputs[?OutputKey=='AppUrl'].OutputValue" --output text)
export INSTANCE_ID=$(aws cloudformation describe-stacks --stack-name $STACK \
  --query "Stacks[0].Outputs[?OutputKey=='InstanceId'].OutputValue" --output text)
echo $URL $INSTANCE_ID
```

Open `$URL` in a browser.

---

## 8. Verify everything

### 8.1 The API

```bash
curl -s $URL/healthz
echo
curl -s $URL/info
echo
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

Each `/signup` response includes a `shard` number (0 or 1). Sign up a few more names and you will see both, which proves both databases are in use:

```bash
for n in bob carol dave erin frank grace heidi ivan; do
  curl -s -X POST $URL/signup -H 'content-type: application/json' -d "{\"name\":\"$n\",\"password\":\"pw12345\"}"; echo
done
```

### 8.2 The sandbox

An infinite loop should be stopped after about five seconds with HTTP 408:

```bash
curl -s -o /dev/null -w 'status %{http_code}\n' -X POST $URL/execute \
  -H "Authorization: Bearer $TOKEN" -H 'content-type: application/json' \
  -d '{"code":"while True: pass"}'
```

Submitted code must not reach the network, including the instance metadata service:

```bash
cat > net.json <<'JSON'
{"code": "import socket\ntry:\n    socket.create_connection(('169.254.169.254', 80), 3)\n    print('REACHED the metadata service')\nexcept Exception as e:\n    print('blocked:', e)"}
JSON
curl -s -X POST $URL/execute -H "Authorization: Bearer $TOKEN" -H 'content-type: application/json' -d @net.json
```

You want `blocked: ...` in `stdout`. If you ever see `REACHED`, stop and check the `sandbox-firewall` service (section 9).

### 8.3 The database is private

```bash
aws rds describe-db-instances \
  --query 'DBInstances[].[DBInstanceIdentifier,PubliclyAccessible,Endpoint.Address]' --output table
```

`PubliclyAccessible` must be `False`, and the address resolves only to a private IP inside the VPC. Try connecting to port 5432 of that address from your laptop: it will time out, which is exactly the point.

---

## 9. Open a shell on the server (Session Manager)

**In the console**

1. Open **EC2 -> Instances** and select the `code-runner-single-api` instance.
2. Click **Connect**.
3. Choose the **Session Manager** tab and click **Connect**.

A browser terminal opens as the user `ssm-user`. Switch to a normal shell with `sudo -i` if you like. If the **Connect** button is greyed out, wait two to five minutes after the instance starts: the agent needs a moment to register with Systems Manager.

**From your own terminal** (needs the [Session Manager plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html) installed):

```bash
aws ssm start-session --target $INSTANCE_ID
```

**Things to try once you are in**

```bash
sudo systemctl status runner-api            # is the API running?
sudo journalctl -u runner-api -n 50         # its logs
sudo cat /var/log/runner-bootstrap.log      # everything the startup script did
curl -s localhost/readyz                    # deep check: can the app reach both databases?
sudo systemctl status sandbox-firewall      # the network block for submitted code
sudo -u sandbox curl -m 3 https://example.com   # should fail: the sandbox has no network
curl -s -m 3 https://example.com | head -c 80   # your own user can reach out, via the internet gateway
```

**See both shards and how users are spread:**

```bash
sudo bash -c 'set -a; . /etc/runner.env; set +a; python3 - <<PY
import os, psycopg2
for v in ("SHARD1_URL", "SHARD2_URL"):
    c = psycopg2.connect(os.environ[v])
    cur = c.cursor()
    cur.execute("select current_database(), count(*) from users")
    print(v, cur.fetchone())
PY'
```

You should see `shard1` and `shard2` with user counts that add up to the number you signed up.

---

## 10. Everyday operations

### 10.1 Deploy a new version of your code

The startup script runs only at first boot, so a new zip does not reach the running server by itself. Upload the new zip from your laptop, then pull it on the server (in a Session Manager shell):

```bash
# on your laptop
cd app && zip -r ../app.zip . -x '*.pyc' -x '__pycache__/*' && cd ..
aws s3 cp app.zip s3://$BUCKET/app.zip
```

```bash
# on the server (replace the bucket and region with yours: echo them on your laptop)
sudo aws s3 cp s3://YOUR_BUCKET/app.zip /tmp/app.zip --region YOUR_REGION
sudo unzip -o /tmp/app.zip -d /opt/runner
sudo pip3 install -r /opt/runner/requirements.txt     # only if requirements.txt changed
sudo systemctl restart runner-api
```

There is a few seconds of downtime during the restart. That is the price of a single server.

### 10.2 Reboot, stop and start

- **Reboot or stop/start:** the API starts again by itself (systemd), the sandbox firewall rule is re-applied, and the Elastic IP keeps the same address.
- **Terminate the instance** and nothing brings it back: there is no Auto Scaling group here, which is exactly what that group is for. A stack update that replaces the instance (next section) builds a fresh one, and its startup script reconnects to the same database.

### 10.3 Change the stack

Edit `template.yaml` and run the same `deploy` command again. CloudFormation builds a **change set** and applies only the differences. Preview first:

```bash
aws cloudformation deploy --template-file template.yaml --stack-name $STACK \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides ArtifactBucket=$BUCKET VpcId=$VPC_ID SubnetIds=$SUBNET_IDS InstanceType=t3.small \
  --no-execute-changeset
```

Three behaviours to know:

- **A changed instance type** stops and starts the same instance (a short outage, same disk, same address).
- **A newer Amazon Linux image replaces the instance.** `LatestAmiId` resolves to the newest image every time you deploy, so if AWS has published one since your last deploy, the update **replaces** the instance with a fresh one: it runs the startup script again, reconnects to the same database, and the Elastic IP moves over. Expect a few minutes of downtime. To avoid surprise replacements, pin a specific AMI ID in `LatestAmiId` instead of the SSM path.
- **Editing the user-data script does not re-run it** on the existing instance. Use 10.1 for code changes.

---

## 11. Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `VPC_ID` prints `None` | no default VPC in this region: `aws ec2 create-default-vpc`, then repeat the lookup |
| Deploy fails immediately on parameters | `SubnetIds` empty or wrong: run the lookup commands again and check `echo $SUBNET_IDS` |
| Stack fails at `AppInstance` ("Failed to receive 1 resource signal(s)") | the startup script failed. See the debug recipe below |
| Instance fails to launch: "instance type not supported in this Availability Zone" | the first subnet is in a zone without that type (rare, mostly older zones). Put a different subnet first in `SubnetIds` |
| `Cannot find version 16 for postgres` | pick a valid version: `aws rds describe-db-engine-versions --engine postgres --query 'DBEngineVersions[].EngineVersion'` and pass `PostgresVersion=<value>` |
| `AccessDenied` / S3 `404` in the bootstrap log | zip not at `s3://$BUCKET/app.zip`, bucket in another region, or wrong `ArtifactBucket` |
| `no pg_hba.conf entry ... no encryption` | the connection URL lost `?sslmode=require` (RDS PostgreSQL 15+ requires TLS) |
| `database "shard2" does not exist` | `apply_schema.py` did not finish: read `/var/log/runner-bootstrap.log` |
| Browser times out | the Elastic IP is attached only at the very end of the deploy; check the stack finished; check the instance security group allows 80; use `http://`, not `https://` |
| Session Manager **Connect** is greyed out | wait a few minutes; the instance needs outbound internet (it has one) and the role needs `AmazonSSMManagedInstanceCore` (the template adds it) |
| `/execute` always "Success" with a returncode of -9 | the original `(124, 137)` check: use the one-line fix in section 5.1 |

**Debugging a failed boot.** On failure CloudFormation rolls back and deletes the instance, and the log goes with it. Create the stack with rollback disabled, open Session Manager (section 9) and read `/var/log/runner-bootstrap.log`:

```bash
aws cloudformation create-stack --stack-name $STACK --template-body file://template.yaml \
  --capabilities CAPABILITY_IAM --on-failure DO_NOTHING \
  --parameters ParameterKey=ArtifactBucket,ParameterValue=$BUCKET \
               ParameterKey=VpcId,ParameterValue=$VPC_ID \
               ParameterKey=SubnetIds,ParameterValue=\"$SUBNET_IDS\"
```

(Delete the failed stack before trying again.)

---

## 12. Clean up

Delete the stack and wait, then remove the bucket (CloudFormation did not create it, so it will not delete it):

```bash
aws cloudformation delete-stack --stack-name $STACK
aws cloudformation wait stack-delete-complete --stack-name $STACK

aws s3 rb s3://$BUCKET --force
```

Deletion takes 5 to 10 minutes. The default VPC is **not** touched: it was not created by this stack. The two generated secrets move to "scheduled for deletion" and disappear on their own; to remove them at once, find them with `aws secretsmanager list-secrets` and run `aws secretsmanager delete-secret --secret-id <arn> --force-delete-without-recovery`.

Afterwards check **RDS -> Databases** and **EC2 -> Instances / Elastic IPs** are empty so nothing keeps billing.

---

## 13. What this setup does and does not give you

**Good for:** learning CloudFormation, demos, internal tools, a first deployment. It already has generated secrets, a private database, a non-root app user, a sandbox with no network, and no open SSH port.

**Deliberately simple. Fix these before real use:**

| Simplification | Better |
|---|---|
| **One server**: if it fails or is being updated, the site is down | the Auto Scaling group + load balancer guide: two or more instances, automatic replacement, rolling updates |
| **Server is in a public subnet** with a public IP | private subnets behind a load balancer (same guide) |
| **HTTP only** | an HTTPS certificate: needs a load balancer with ACM, or a reverse proxy such as nginx with Let's Encrypt, plus a domain name |
| **Database**: single-AZ, no backups, `DeletionPolicy: Delete` | Multi-AZ, backup retention, deletion protection, snapshot on delete |
| **Both shards on one server**: it protects nothing if that server is lost | separate servers (or a single Multi-AZ database until you truly need shards) |
| **Code delivered by zip at first boot**, updated by hand | an AMI built by a pipeline, or containers (ECS) |
| **Sandbox**: separate user + no network | a separate micro-VM or container runtime for untrusted code |
| **No rate limiting or WAF** on a public endpoint that runs user code | AWS WAF in front, per-user limits in the API |

---

## 14. What you learned

- The **default VPC** gives you a working public network for free, so a first deployment needs no network resources at all.
- A **security group reference** ("allow from that group") is a stronger rule than an IP range, and it is how the database trusts only the app server.
- **Session Manager** is shell access without an inbound port, an SSH key or a bastion host.
- **User data** runs once, and a **creation policy** makes CloudFormation wait for proof that the server works.
- **Secrets** can be generated by CloudFormation, stored in Secrets Manager and read by the server's role, so nobody ever types or commits them.