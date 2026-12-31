# Notes API on AWS Elastic Beanstalk with CloudFormation and Terraform (private subnets, NAT, RDS PostgreSQL, Secrets Manager)

This deploys the **same Django backend** from the notes-app guide (the `backend/` folder, unchanged except for a few small additions in section 2) to **AWS Elastic Beanstalk**. One CloudFormation template builds everything: the network, the **RDS PostgreSQL database**, the secrets, the roles and the Beanstalk environment. Section 10 builds exactly the same stack with **Terraform** instead. Pick one of the two.

```
                     Internet
                        |
        Vercel site --> HTTPS
                        |
      +-----------------v------------------ VPC 10.0.0.0/16 ----------------------+
      |   PUBLIC subnets (route: 0.0.0.0/0 -> Internet Gateway)                    |
      |   +--------------------------------+   +-------------------------------+   |
      |   | public-a  10.0.0.0/24          |   | public-b  10.0.1.0/24         |   |
      |   |  Load balancer  +  NAT gateway |   |  Load balancer                |   |
      |   +---------------+----------------+   +---------------+---------------+   |
      |                   |                                    |                   |
      |   PRIVATE subnets (route: 0.0.0.0/0 -> NAT gateway)    |                   |
      |   +---------------v----------------+   +---------------v---------------+   |
      |   | private-a  10.0.10.0/24        |   | private-b  10.0.11.0/24       |   |
      |   |  EC2 instance (Django)         |   |  EC2 instance (Django)        |   |
      |   |  RDS PostgreSQL (port 5432)    |   |  (RDS standby is optional)    |   |
      |   +---------------+----------------+   +-------------------------------+   |
      +-------------------|--------------------------------------------------------+
                          | outbound only, through the NAT gateway
                          v
                   internet (apt, pip, AWS APIs)      Secrets Manager (SECRET_KEY, JWT_SECRET, DB_PASSWORD)
```

| Piece | What it does |
|---|---|
| **Internet gateway (IGW)** | The VPC's door to the internet. Only the public subnets use it. |
| **2 public subnets** | Hold the load balancer (the only thing the internet can talk to) and the NAT gateway. |
| **2 private subnets** | Hold your EC2 instances **and the database**. Nothing here has a public IP: nobody on the internet can reach them directly. |
| **NAT gateway** | Lets the private instances make **outgoing** calls (to PyPI when installing, to AWS). Nothing can start a connection **in** through it. |
| **Public route table** | "Anything outside the VPC: go to the internet gateway." |
| **Private route table** | "Anything outside the VPC: go to the NAT gateway." |
| **RDS PostgreSQL** | The database. A managed PostgreSQL server (AWS patches it and takes daily backups). It sits in the private subnets, so only your instances can connect, on port 5432. |
| **Secrets Manager** | Stores `SECRET_KEY`, `JWT_SECRET` and the database password. Beanstalk copies them into the app's environment when an instance starts. They are not in git, not in the zip and not in the template. |
| **Elastic Beanstalk** | Creates the load balancer, the Auto Scaling group and the instances, installs `requirements.txt` and starts gunicorn. |

> **Cost warning.** The NAT gateway, the load balancer, the EC2 instances **and the RDS database** are billed **every hour**, even when nobody uses the app. This is a "tens of dollars a month" setup, not a free-tier one. Check current pricing for your region, and **delete the stack when you are done experimenting** (section 9, or `terraform destroy` in section 10).

> **What was tested while writing this guide.**
> - **Backend:** the 20 tests pass on SQLite **and on a real PostgreSQL server** using the new `DB_*` settings. With the database settings and no `DEBUG`, I ran `migrate`, then gunicorn with the exact `Procfile` command: register, login and create-note worked and the note was stored in PostgreSQL; `/health/` answered a private-IP host. (The local test server was PostgreSQL 18 without SSL, so `sslmode=require` itself was not exercised.)
> - **CloudFormation:** the template passes `cfn-lint`; the deploy script was run against a stubbed `aws` command (it builds the right command and the zip contains the migration hook).
> - **Terraform:** the files are formatted with `tofu fmt`, parse correctly, every reference resolves, and the Beanstalk settings match the CloudFormation template one for one. I could **not** run `terraform validate` or `plan`, because the AWS provider could not be downloaded in my environment.
> - **Not tested:** anything on AWS itself (no account was available), including the `.ebextensions` migration hook on a real Beanstalk instance. These parts follow AWS's documentation as I know it. Console wording and Beanstalk platform names change, so verify against current docs if something does not match.

**Contents:** 1 Before you start · 2 Backend changes · 3 The CloudFormation template · 4 The deploy script · 5 Deploy · 6 Test · 7 HTTPS for your Vercel site · 8 Day-to-day · 9 Delete everything · 10 The same stack with Terraform · 11 Troubleshooting

---

## 1. Before you start

You need:

| Need | Notes |
|---|---|
| The notes-app project | The `backend/` folder from the notes-app guide, with its `api/migrations/` folder committed. |
| AWS account + **AWS CLI v2** | Run `aws configure` (or `aws sso login`). Your AWS user must be allowed to create VPCs, IAM roles, RDS databases, Secrets Manager secrets and Beanstalk environments. An administrator user is simplest for learning. |
| `zip` command | Preinstalled on macOS and most Linux. On Windows use WSL or Git Bash. |
| Your Vercel URL | For CORS, for example `https://notes-app-xyz.vercel.app`. A placeholder is fine for now. |
| Terraform (only for section 10) | Version 1.5 or newer. OpenTofu works too. |

You do **not** need a database account or a connection string: the stack creates the database for you.

Pick two values and export them. Use any AWS region; Mumbai is shown here:

```bash
export AWS_REGION=ap-south-1
export CNAME_PREFIX=notes-api-yourname        # becomes notes-api-yourname.ap-south-1.elasticbeanstalk.com
export CORS_ALLOWED_ORIGINS=https://notes-app-xyz.vercel.app
```

`CNAME_PREFIX` must be unique in the region (lowercase letters, digits and hyphens). Add your name to it.

---

## 2. Backend changes (a few small additions)

The rest of `backend/` stays exactly as it is.

### 2.1 `backend/Procfile` (new)

Tells Beanstalk how to start the app. Beanstalk's web server (nginx) forwards to port **8000**, which is the default.

```text
web: gunicorn --bind :8000 --workers 2 --threads 4 --timeout 30 config.wsgi:application
```

### 2.2 `backend/api/middleware.py` (new)

The load balancer checks each instance by calling it **by its private IP** (for example `10.0.10.57`). Django refuses any `Host` it does not know (`ALLOWED_HOSTS`), so without this the health check gets `400` and Beanstalk marks every instance unhealthy. This tiny middleware answers `/health/` before the host check. **Every other URL still goes through the normal host check.**

```python
from django.http import JsonResponse


class HealthCheckMiddleware:
    """Answer /health/ before Django checks the Host header.

    The load balancer's health check calls each instance by its private IP
    (for example 10.0.10.57), which is not in ALLOWED_HOSTS. Without this,
    Django answers 400 and Beanstalk marks every instance unhealthy.
    Every other URL still goes through the normal Host check.
    """

    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        if request.path == "/health/":
            return JsonResponse({"status": "ok"})
        return self.get_response(request)
```

### 2.3 `backend/config/settings.py` (two edits)

**Edit 1.** Add the middleware at the **top** of the `MIDDLEWARE` list:

```python
MIDDLEWARE = [
    "api.middleware.HealthCheckMiddleware",  # answers /health/ for the load balancer
    "corsheaders.middleware.CorsMiddleware",
    "django.middleware.security.SecurityMiddleware",
    "django.middleware.common.CommonMiddleware",
]
```

**Edit 2.** Replace the `DATABASES = ...` block. The old one only understood a single `DATABASE_URL`. RDS gives us the address (`DB_HOST`) and Secrets Manager gives us the password (`DB_PASSWORD`) separately, so the new block reads them as separate settings. Locally nothing changes: with no `DB_HOST` it still uses SQLite (or `DATABASE_URL` if you set it).

```python
# SQLite locally. In production set DATABASE_URL (a PostgreSQL URL), or DB_HOST plus
# DB_NAME, DB_USER and DB_PASSWORD (used with AWS RDS, see the Elastic Beanstalk guide).
if os.environ.get("DB_HOST"):
    DATABASES = {
        "default": {
            "ENGINE": "django.db.backends.postgresql",
            "HOST": os.environ["DB_HOST"],
            "PORT": os.environ.get("DB_PORT", "5432"),
            "NAME": os.environ.get("DB_NAME", "notes"),
            "USER": os.environ.get("DB_USER", "notes"),
            "PASSWORD": os.environ["DB_PASSWORD"],
            "CONN_MAX_AGE": 0,
            "OPTIONS": {"sslmode": os.environ.get("DB_SSLMODE", "require")},
        }
    }
else:
    DATABASES = {
        "default": dj_database_url.config(
            default=f"sqlite:///{BASE_DIR / 'db.sqlite3'}",
            conn_max_age=0,
        )
    }
```

`sslmode: require` makes Django talk to RDS over an encrypted connection.

### 2.4 `backend/.ebextensions/01_migrate.config` (new)

The database is in a private subnet, so **you cannot run `migrate` from your laptop**. Instead Beanstalk runs it for you on every deployment. `leader_only: true` means one instance runs it (not all of them at once).

```yaml
container_commands:
  01_migrate:
    command: "source /var/app/venv/*/bin/activate && python manage.py migrate --noinput"
    leader_only: true
```

The folder name starts with a dot, so it is easy to miss when you copy files: check `ls -a backend`. If the migration fails, the deployment fails (and rolls back) instead of starting an app with no tables.

### 2.5 Two tests (add to the end of `backend/api/tests.py`)

```python
class HealthCheckHostTests(APITestCase):
    """The load balancer calls instances by private IP, which is not in ALLOWED_HOSTS."""

    def test_health_works_with_any_host(self):
        self.assertEqual(self.client.get("/health/", HTTP_HOST="10.0.10.57").status_code, 200)

    def test_other_urls_still_reject_unknown_hosts(self):
        self.assertEqual(self.client.get("/api/notes/", HTTP_HOST="10.0.10.57").status_code, 400)
```

Run `cd backend && DEBUG=1 python manage.py test`. Expect `Ran 20 tests ... OK`.

---

## 3. The CloudFormation template

Save this as **`deploy/beanstalk/template.yaml`**. Read the table under it first if you want the short version.

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: Notes API on Elastic Beanstalk in private subnets (VPC, NAT, load balancer, Secrets Manager, RDS PostgreSQL)

Parameters:
  SolutionStackName:
    Type: String
    Description: Exact Beanstalk platform name (Python 3.12 on Amazon Linux 2023). See step 2 of the guide.
  SourceBucket:
    Type: String
    Description: S3 bucket that holds the application zip
  SourceKey:
    Type: String
    Description: S3 key of the application zip
  CnamePrefix:
    Type: String
    Description: Your URL will be PREFIX.REGION.elasticbeanstalk.com (lowercase letters, digits, hyphens; unique in the region)
    AllowedPattern: "[a-z0-9][a-z0-9-]{2,60}[a-z0-9]"
  DbInstanceClass:
    Type: String
    Default: db.t4g.micro
    Description: Size of the RDS database (db.t4g.micro is the smallest common choice)
  CorsAllowedOrigins:
    Type: String
    Description: Your Vercel site, with https:// and no trailing slash
  InstanceType:
    Type: String
    Default: t3.micro
  CertificateArn:
    Type: String
    Default: ""
    Description: Optional. ACM certificate ARN to turn on HTTPS (needed for a Vercel frontend, see step 7)
  ApiDomain:
    Type: String
    Default: ""
    Description: Optional. Your own API domain, for example api.example.com (must match the certificate)

Conditions:
  HasCertificate: !Not [!Equals [!Ref CertificateArn, ""]]
  HasApiDomain: !Not [!Equals [!Ref ApiDomain, ""]]

Resources:
  # ------------------------------------------------------------------ network
  Vpc:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
      EnableDnsSupport: true
      EnableDnsHostnames: true
      Tags: [{ Key: Name, Value: notes-vpc }]

  InternetGateway:
    Type: AWS::EC2::InternetGateway
    Properties:
      Tags: [{ Key: Name, Value: notes-igw }]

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
      Tags: [{ Key: Name, Value: notes-public-a }]

  PublicSubnetB:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      CidrBlock: 10.0.1.0/24
      AvailabilityZone: !Select [1, !GetAZs ""]
      MapPublicIpOnLaunch: true
      Tags: [{ Key: Name, Value: notes-public-b }]

  # Two private subnets: the EC2 instances live here (no public IP)
  PrivateSubnetA:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      CidrBlock: 10.0.10.0/24
      AvailabilityZone: !Select [0, !GetAZs ""]
      Tags: [{ Key: Name, Value: notes-private-a }]

  PrivateSubnetB:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      CidrBlock: 10.0.11.0/24
      AvailabilityZone: !Select [1, !GetAZs ""]
      Tags: [{ Key: Name, Value: notes-private-b }]

  # Public route table: everything that is not inside the VPC goes to the internet gateway
  PublicRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref Vpc
      Tags: [{ Key: Name, Value: notes-public-rt }]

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

  # NAT gateway: sits in a public subnet, has a fixed public IP
  NatEip:
    Type: AWS::EC2::EIP
    DependsOn: InternetGatewayAttachment
    Properties:
      Domain: vpc
      Tags: [{ Key: Name, Value: notes-nat-ip }]

  NatGateway:
    Type: AWS::EC2::NatGateway
    Properties:
      AllocationId: !GetAtt NatEip.AllocationId
      SubnetId: !Ref PublicSubnetA
      Tags: [{ Key: Name, Value: notes-nat }]

  # Private route table: everything that is not inside the VPC goes to the NAT gateway
  PrivateRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref Vpc
      Tags: [{ Key: Name, Value: notes-private-rt }]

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

  # ------------------------------------------------------------------ secrets
  DjangoSecretKey:
    Type: AWS::SecretsManager::Secret
    Properties:
      Description: Django SECRET_KEY (generated, nobody ever sees it)
      GenerateSecretString:
        PasswordLength: 64
        ExcludePunctuation: true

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
  # The database lives in the two PRIVATE subnets. It has no public address.
  DbSubnetGroup:
    Type: AWS::RDS::DBSubnetGroup
    Properties:
      DBSubnetGroupDescription: Private subnets for the notes database
      SubnetIds: [!Ref PrivateSubnetA, !Ref PrivateSubnetB]

  # Only machines inside the two private subnets (your EC2 instances) may connect, on port 5432
  DbSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: PostgreSQL from the private subnets only
      VpcId: !Ref Vpc
      SecurityGroupIngress:
        - { IpProtocol: tcp, FromPort: 5432, ToPort: 5432, CidrIp: 10.0.10.0/24 }
        - { IpProtocol: tcp, FromPort: 5432, ToPort: 5432, CidrIp: 10.0.11.0/24 }
      Tags: [{ Key: Name, Value: notes-db-sg }]

  Database:
    Type: AWS::RDS::DBInstance
    # Deleting the stack keeps a final snapshot of the data (delete it by hand later, section 9)
    DeletionPolicy: Snapshot
    UpdateReplacePolicy: Snapshot
    Properties:
      Engine: postgres
      EngineVersion: "16"
      DBInstanceClass: !Ref DbInstanceClass
      AllocatedStorage: "20"
      StorageType: gp3
      StorageEncrypted: true
      DBName: notes
      MasterUsername: notes
      MasterUserPassword: !Sub "{{resolve:secretsmanager:${DbPassword}:SecretString}}"
      DBSubnetGroupName: !Ref DbSubnetGroup
      VPCSecurityGroups: [!Ref DbSecurityGroup]
      PubliclyAccessible: false
      MultiAZ: false
      BackupRetentionPeriod: 1
      Tags: [{ Key: Name, Value: notes-db }]

  # -------------------------------------------------------------------- roles
  # Used by Beanstalk itself (health reporting, managed updates)
  ServiceRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal: { Service: elasticbeanstalk.amazonaws.com }
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AWSElasticBeanstalkEnhancedHealth
        - arn:aws:iam::aws:policy/AWSElasticBeanstalkManagedUpdatesCustomerRolePolicy

  # Used by the EC2 instances: can read ONLY these three secrets
  InstanceRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal: { Service: ec2.amazonaws.com }
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/AWSElasticBeanstalkWebTier
        - arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore # lets you open a shell with Session Manager
      Policies:
        - PolicyName: read-app-secrets
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action: secretsmanager:GetSecretValue
                Resource:
                  - !Ref DjangoSecretKey
                  - !Ref JwtSecret
                  - !Ref DbPassword

  InstanceProfile:
    Type: AWS::IAM::InstanceProfile
    Properties:
      Roles: [!Ref InstanceRole]

  # --------------------------------------------------------------- beanstalk
  Application:
    Type: AWS::ElasticBeanstalk::Application
    Properties:
      Description: Notes API

  # No label is given, so CloudFormation names it. A new zip creates a new version.
  ApplicationVersion:
    Type: AWS::ElasticBeanstalk::ApplicationVersion
    Properties:
      ApplicationName: !Ref Application
      SourceBundle:
        S3Bucket: !Ref SourceBucket
        S3Key: !Ref SourceKey

  Environment:
    Type: AWS::ElasticBeanstalk::Environment
    # Instances need the NAT route to install packages and reach Beanstalk, so wait for it.
    # (The environment also waits for the database, because DB_HOST below uses Database.Endpoint.)
    DependsOn:
      - PrivateDefaultRoute
      - PrivateSubnetARouteTableAssociation
      - PrivateSubnetBRouteTableAssociation
      - PublicDefaultRoute
    Properties:
      ApplicationName: !Ref Application
      EnvironmentName: notes-api-prod
      CNAMEPrefix: !Ref CnamePrefix
      SolutionStackName: !Ref SolutionStackName
      VersionLabel: !Ref ApplicationVersion
      OptionSettings:
        # --- where things live
        - { Namespace: "aws:ec2:vpc", OptionName: VPCId, Value: !Ref Vpc }
        - { Namespace: "aws:ec2:vpc", OptionName: Subnets, Value: !Join [",", [!Ref PrivateSubnetA, !Ref PrivateSubnetB]] }
        - { Namespace: "aws:ec2:vpc", OptionName: ELBSubnets, Value: !Join [",", [!Ref PublicSubnetA, !Ref PublicSubnetB]] }
        - { Namespace: "aws:ec2:vpc", OptionName: AssociatePublicIpAddress, Value: "false" }
        - { Namespace: "aws:ec2:vpc", OptionName: ELBScheme, Value: public }
        # --- size and roles
        - { Namespace: "aws:elasticbeanstalk:environment", OptionName: EnvironmentType, Value: LoadBalanced }
        - { Namespace: "aws:elasticbeanstalk:environment", OptionName: LoadBalancerType, Value: application }
        - { Namespace: "aws:elasticbeanstalk:environment", OptionName: ServiceRole, Value: !Ref ServiceRole }
        - { Namespace: "aws:autoscaling:launchconfiguration", OptionName: IamInstanceProfile, Value: !Ref InstanceProfile }
        - { Namespace: "aws:ec2:instances", OptionName: InstanceTypes, Value: !Ref InstanceType }
        - { Namespace: "aws:autoscaling:asg", OptionName: MinSize, Value: "2" }
        - { Namespace: "aws:autoscaling:asg", OptionName: MaxSize, Value: "4" }
        # deploy a new version to half of the instances at a time, so the app stays up
        - { Namespace: "aws:elasticbeanstalk:command", OptionName: DeploymentPolicy, Value: Rolling }
        - { Namespace: "aws:elasticbeanstalk:command", OptionName: BatchSizeType, Value: Percentage }
        - { Namespace: "aws:elasticbeanstalk:command", OptionName: BatchSize, Value: "50" }
        # --- health and logs
        - { Namespace: "aws:elasticbeanstalk:healthreporting:system", OptionName: SystemType, Value: enhanced }
        - { Namespace: "aws:elasticbeanstalk:environment:process:default", OptionName: HealthCheckPath, Value: /health/ }
        - { Namespace: "aws:elasticbeanstalk:cloudwatch:logs", OptionName: StreamLogs, Value: "true" }
        - { Namespace: "aws:elasticbeanstalk:cloudwatch:logs", OptionName: RetentionInDays, Value: "7" }
        # --- plain settings (not secret)
        - { Namespace: "aws:elasticbeanstalk:application:environment", OptionName: JWT_ACCESS_MINUTES, Value: "60" }
        - { Namespace: "aws:elasticbeanstalk:application:environment", OptionName: CORS_ALLOWED_ORIGINS, Value: !Ref CorsAllowedOrigins }
        - { Namespace: "aws:elasticbeanstalk:application:environment", OptionName: DB_HOST, Value: !GetAtt Database.Endpoint.Address }
        - { Namespace: "aws:elasticbeanstalk:application:environment", OptionName: DB_NAME, Value: notes }
        - { Namespace: "aws:elasticbeanstalk:application:environment", OptionName: DB_USER, Value: notes }
        - Namespace: "aws:elasticbeanstalk:application:environment"
          OptionName: ALLOWED_HOSTS
          Value: !If
            - HasApiDomain
            - !Sub "${CnamePrefix}.${AWS::Region}.elasticbeanstalk.com,${ApiDomain}"
            - !Sub "${CnamePrefix}.${AWS::Region}.elasticbeanstalk.com"
        # --- secrets: Beanstalk reads them from Secrets Manager when an instance starts
        - { Namespace: "aws:elasticbeanstalk:application:environmentsecrets", OptionName: SECRET_KEY, Value: !Ref DjangoSecretKey }
        - { Namespace: "aws:elasticbeanstalk:application:environmentsecrets", OptionName: JWT_SECRET, Value: !Ref JwtSecret }
        - { Namespace: "aws:elasticbeanstalk:application:environmentsecrets", OptionName: DB_PASSWORD, Value: !Ref DbPassword }
        # --- HTTPS (only when CertificateArn is given)
        - !If
          - HasCertificate
          - { Namespace: "aws:elbv2:listener:443", OptionName: Protocol, Value: HTTPS }
          - !Ref AWS::NoValue
        - !If
          - HasCertificate
          - { Namespace: "aws:elbv2:listener:443", OptionName: SSLCertificateArns, Value: !Ref CertificateArn }
          - !Ref AWS::NoValue

Outputs:
  ApiUrl:
    Description: Your API (use https:// once you have added a certificate)
    Value: !Sub "http://${CnamePrefix}.${AWS::Region}.elasticbeanstalk.com"
  DatabaseEndpoint:
    Description: Address of the RDS database (reachable only from inside the VPC)
    Value: !GetAtt Database.Endpoint.Address
  NatPublicIp:
    Description: Every outgoing request from the instances (to the internet, not to RDS) comes from this IP
    Value: !Ref NatEip
```

**How to read it**

| Part of the template | What it creates |
|---|---|
| `Vpc`, `InternetGateway`, `InternetGatewayAttachment` | The network and its door to the internet. |
| `PublicSubnetA/B`, `PrivateSubnetA/B` | The four subnets, spread over two availability zones (`!Select [0, !GetAZs ""]` means "the first zone in this region"). |
| `PublicRouteTable` + `PublicDefaultRoute` + two associations | Public subnets send internet traffic to the internet gateway. |
| `NatEip`, `NatGateway` | The NAT gateway with a fixed public IP, placed in a public subnet. |
| `PrivateRouteTable` + `PrivateDefaultRoute` + two associations | Private subnets send internet traffic to the NAT gateway. |
| `DjangoSecretKey`, `JwtSecret`, `DbPassword` | Secrets that **CloudFormation generates** (random characters). You never see or type them. |
| `DbSubnetGroup` | Tells RDS which subnets it may use: the two private ones. |
| `DbSecurityGroup` | The database's firewall: port 5432, and **only** from the two private subnets. |
| `Database` | The RDS PostgreSQL 16 server: 20 GB, encrypted, one zone, no public address. Its password is read from the `DbPassword` secret. |
| `ServiceRole` | The role Beanstalk itself uses (health reporting, managed updates). |
| `InstanceRole` + `InstanceProfile` | The role your **EC2 instances** use. It can read **only the three secrets**. It also allows Session Manager shell access (section 8). |
| `Application`, `ApplicationVersion` | The Beanstalk application and one version of your code, taken from the zip in S3. |
| `Environment` | The running environment. `OptionSettings` is a list of switches: which subnets, how many instances, the health check path, the plain settings, the secrets and the optional HTTPS listener. |

Four things worth understanding:

1. **Where the instances go.** `Subnets` = the two **private** subnets. `ELBSubnets` = the two **public** subnets. `AssociatePublicIpAddress: false` means no instance gets a public IP.
2. **How the database is wired in.** The environment gets `DB_HOST` (the database's address, read from `Database.Endpoint.Address`), `DB_NAME` and `DB_USER` as plain settings, and `DB_PASSWORD` as a secret. This is exactly what the new `settings.py` block reads. Because `DB_HOST` uses the database's address, CloudFormation creates the database first and the environment after it.
3. **How the secrets arrive.** The `environmentsecrets` lines map an environment variable name to a secret's ARN. When an instance starts, Beanstalk reads the secret using the instance role and sets `SECRET_KEY`, `JWT_SECRET` and `DB_PASSWORD`. Beanstalk reads secrets **only at instance start**, so see section 8 for changing one.
4. **How the database password is shared without anyone seeing it.** The `DbPassword` secret is generated once. The database reads it when it is created (`{{resolve:secretsmanager:...}}` in `MasterUserPassword`), and the app reads the same secret at start. The value never appears in the template, in the console parameters or in git.

> **Simplifications to know about.** (1) There is **one** NAT gateway, in zone A. If that whole zone failed, instances in zone B would lose outgoing internet (installing packages, AWS APIs). A production setup uses one NAT gateway per zone and one private route table per zone. (2) The database lives in the **same** private subnets as the instances and is guarded by a security group that allows the two subnet ranges. A stricter setup uses two extra "database" subnets with no route to the internet at all. (3) `MultiAZ: false` means one database server in one zone: if that zone fails, the app is down until AWS recovers it. Set `MultiAZ: true` for a standby in the other zone (it roughly doubles the database cost). (4) The database password is generated once and is not rotated automatically.

> **If you delete the stack,** CloudFormation keeps a **final snapshot** of the database (`DeletionPolicy: Snapshot`) so you cannot lose data by accident. Section 9 shows how to delete that snapshot when you really want everything gone.

---

## 4. The deploy script

Save this as **`deploy/beanstalk/deploy.sh`**. It zips `backend/`, uploads the zip to S3, finds the right Beanstalk platform name and runs the stack. Run it again for every update. There is no database password to type: the stack makes its own.

```bash
#!/usr/bin/env bash
# Build the backend zip, upload it, and create or update the CloudFormation stack (with RDS).
# Run from the repository root:  bash deploy/beanstalk/deploy.sh
set -euo pipefail

: "${AWS_REGION:?set AWS_REGION, e.g. ap-south-1}"
: "${CNAME_PREFIX:?set CNAME_PREFIX, e.g. notes-api-yourname}"
: "${CORS_ALLOWED_ORIGINS:?set CORS_ALLOWED_ORIGINS, e.g. https://notes-app-xyz.vercel.app}"
STACK="${STACK:-notes-api}"
export AWS_DEFAULT_REGION="$AWS_REGION"

# Newest Python 3.12 platform on Amazon Linux 2023 (or set SOLUTION_STACK yourself)
if [ -z "${SOLUTION_STACK:-}" ]; then
  SOLUTION_STACK="$(aws elasticbeanstalk list-available-solution-stacks \
    --query "SolutionStacks[?contains(@, 'Amazon Linux 2023') && contains(@, 'Python 3.12')] | [0]" \
    --output text)"
fi
if [ -z "$SOLUTION_STACK" ] || [ "$SOLUTION_STACK" = "None" ]; then
  echo "No Python 3.12 / Amazon Linux 2023 platform found in ${AWS_REGION}. Set SOLUTION_STACK by hand." >&2
  exit 1
fi
echo "==> Platform: ${SOLUTION_STACK}"

echo "==> Zipping backend/"
ZIP="$(mktemp -d)/notes-api.zip"
(cd backend && zip -qr "$ZIP" . \
  -x "venv/*" ".venv/*" "*__pycache__/*" "*.pyc" "db.sqlite3" ".env" \
     "app.yaml" "app.example.yaml" "scripts/*" "Dockerfile" ".dockerignore" ".gcloudignore")
unzip -l "$ZIP" | grep -q ".ebextensions/01_migrate.config" || { echo "backend/.ebextensions/01_migrate.config is missing from the zip" >&2; exit 1; }

echo "==> Uploading to S3"
BUCKET="$(aws elasticbeanstalk create-storage-location --query S3Bucket --output text)"
KEY="notes-api/notes-$(date +%Y%m%d-%H%M%S).zip"
aws s3 cp "$ZIP" "s3://${BUCKET}/${KEY}"

# HTTPS options are only passed when you set them (step 7 of the guide)
EXTRA=()
[ -n "${CERTIFICATE_ARN:-}" ] && EXTRA+=("CertificateArn=${CERTIFICATE_ARN}")
[ -n "${API_DOMAIN:-}" ] && EXTRA+=("ApiDomain=${API_DOMAIN}")

echo "==> Deploying stack ${STACK} (the first run takes 20 to 30 minutes: the database alone needs 5 to 10)"
aws cloudformation deploy \
  --stack-name "$STACK" \
  --template-file deploy/beanstalk/template.yaml \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides \
    "SolutionStackName=${SOLUTION_STACK}" \
    "SourceBucket=${BUCKET}" \
    "SourceKey=${KEY}" \
    "CnamePrefix=${CNAME_PREFIX}" \
    "CorsAllowedOrigins=${CORS_ALLOWED_ORIGINS}" \
    ${EXTRA[@]+"${EXTRA[@]}"}

echo "==> Outputs"
aws cloudformation describe-stacks --stack-name "$STACK" \
  --query "Stacks[0].Outputs[].[OutputKey,OutputValue]" --output table
```

Project layout after sections 2 to 4:

```
notes-app/
├── deploy/beanstalk/
│   ├── template.yaml
│   └── deploy.sh
└── backend/
    ├── Procfile                         (new)
    ├── .ebextensions/
    │   └── 01_migrate.config            (new)
    ├── api/middleware.py                (new)
    └── config/settings.py               (edited)
```

---

## 5. Deploy

**Step 1. Run the script** from the repository root:

```bash
bash deploy/beanstalk/deploy.sh
```

There is nothing to type. **The first run takes 20 to 30 minutes** because it builds the network, the NAT gateway, the database (5 to 10 minutes on its own) and the environment. You can watch progress in the CloudFormation console (**Stacks → notes-api → Events**).

**Step 2. The tables are created for you.** When Beanstalk deploys your code it runs `python manage.py migrate` once (the `.ebextensions` file from section 2.4). If you want to see it, open **CloudWatch → Log groups → `/aws/elasticbeanstalk/notes-api-prod/...` → `eb-engine.log`** and search for `migrate`.

If the script says it cannot find a Python 3.12 platform, list what your region has and pick one:

```bash
aws elasticbeanstalk list-available-solution-stacks --query "SolutionStacks[?contains(@, 'Python')]" --output text | tr '\t' '\n'
export SOLUTION_STACK="64bit Amazon Linux 2023 vX.Y.Z running Python 3.12"   # copy a line exactly
```

**Step 3. Read the outputs.** When it finishes, the script prints a table:

| Output | Meaning |
|---|---|
| `ApiUrl` | Your API address, `http://PREFIX.REGION.elasticbeanstalk.com` |
| `DatabaseEndpoint` | The address of the RDS database. It only works from **inside** the VPC, so you cannot connect to it from your laptop. That is the point. |
| `NatPublicIp` | The fixed IP that **all outgoing internet traffic from your instances** uses. The database is not behind it: instances talk to RDS directly inside the VPC. |

---

## 6. Test it

```bash
API=$(aws cloudformation describe-stacks --stack-name notes-api \
  --query "Stacks[0].Outputs[?OutputKey=='ApiUrl'].OutputValue" --output text)

curl $API/health/                 # {"status":"ok"}
curl -i $API/api/notes/           # 401: protected, as it should be

curl -s -X POST $API/api/auth/register/ -H "Content-Type: application/json" \
  -d '{"username":"ada","password":"correct-horse-battery"}'
curl -s -X POST $API/api/auth/login/ -H "Content-Type: application/json" \
  -d '{"username":"ada","password":"correct-horse-battery"}'
```

The login reply contains `access_token`. Use it exactly as in section 3 of the notes-app guide. A successful register and login proves the whole chain: internet, load balancer, private instance, secrets, the migration and the **RDS database**.

---

## 7. HTTPS for your Vercel site

The address above is **HTTP only**. That is fine for the `curl` tests, but **not for the real app**:

- Your Vercel site is `https://`. A browser **blocks** an HTTPS page from calling an `http://` API ("mixed content").
- The JWT travels in a header, so it must be encrypted.

A load balancer can only serve HTTPS with a certificate for a **domain you own**. (You cannot get one for `*.elasticbeanstalk.com`.) So you need a domain, for example `api.yourdomain.com`. The stack already has the switch; you only fill in two values.

1. **Request a certificate in the same region as the stack** (ACM certificates for load balancers are regional):

```bash
aws acm request-certificate --domain-name api.yourdomain.com --validation-method DNS --region $AWS_REGION
```

   It prints a `CertificateArn`. In the console (**Certificate Manager → your certificate**) copy the **CNAME name and value** and create that record at your DNS provider. After a few minutes the status becomes **Issued**.

2. **Deploy again with the certificate** (same script, two extra variables):

```bash
export CERTIFICATE_ARN=arn:aws:acm:ap-south-1:123456789012:certificate/xxxxxxxx
export API_DOMAIN=api.yourdomain.com
bash deploy/beanstalk/deploy.sh
```

   This adds an HTTPS listener on port 443 and puts your domain into Django's `ALLOWED_HOSTS`.

3. **Point your domain at the environment.** At your DNS provider create a **CNAME** record: `api.yourdomain.com` → `PREFIX.REGION.elasticbeanstalk.com`.

4. **Test:** `curl https://api.yourdomain.com/health/`

5. **Update Vercel:** set `VITE_API_URL=https://api.yourdomain.com`, and make sure `CORS_ALLOWED_ORIGINS` is exactly your Vercel production origin. **Redeploy the frontend** (Vite reads the variable at build time).

> The HTTP listener on port 80 stays open. Your app only ever calls the HTTPS address, so this is harmless, but you can add an HTTP-to-HTTPS redirect later in the Beanstalk load balancer settings.

---

## 8. Day-to-day

**Update the code.** Change the code, then run `bash deploy/beanstalk/deploy.sh` again. It uploads a new zip, CloudFormation creates a new application version, and Beanstalk deploys it to half of the instances at a time so the app stays up. If you changed models, create and commit the migration: Beanstalk applies it during the deployment. Keep migrations backwards compatible (add a column, do not rename or drop one in the same release), because the old version keeps serving while the new one rolls out.

**Read the logs.** The template streams logs to CloudWatch. In the console open **CloudWatch → Log groups** and look for groups starting with `/aws/elasticbeanstalk/notes-api-prod/`. The useful files are `web.stdout.log` (gunicorn and Django output) and `eb-engine.log` (deployment steps, including the migration). Or in the Beanstalk console choose **Logs → Request logs → Last 100 lines**.

**Open a shell on a private instance.** The instances have no public IP and no SSH key, which is the point. Use Session Manager instead: in the EC2 console select an instance, choose **Connect → Session Manager → Connect**. (The CLI works too with the Session Manager plugin: `aws ssm start-session --target i-0123456789abcdef0`.)

**Run a Django command by hand** (for example `createsuperuser` or `migrate`) from that shell. Load the app's environment first. This is how I understand the platform to work; check it on your instance:

```bash
cd /var/app/current
set -a; eval "$(sudo /opt/elasticbeanstalk/bin/get-config environment | python3 -c 'import sys,json;[print(f"export {k}={v!r}") for k,v in json.load(sys.stdin).items()]')"; set +a
source /var/app/venv/*/bin/activate
python manage.py shell
```

**Change a secret.** Beanstalk reads secrets only when an instance **starts**, so after changing one the running instances still hold the old value. To change `SECRET_KEY` or `JWT_SECRET`:

```bash
# list the secrets, then put a new value into one of them
aws secretsmanager list-secrets --query "SecretList[].[Name,Description]" --output table
printf %s "NEW-VALUE" | aws secretsmanager put-secret-value --secret-id SECRET_NAME_OR_ARN --secret-string file:///dev/stdin
```

Then replace the instances so they read it: terminate them **one at a time** in the EC2 console (the Auto Scaling group starts fresh ones, and the load balancer keeps using the healthy one meanwhile). Changing `JWT_SECRET` logs every user out. **Do not change the `DbPassword` secret by hand**: the database would keep the old password and the app would be locked out. The password only changes if you change it in both places (RDS and the secret).

**Save money while idle.** The stack is cheapest at zero, which means deleting it (next section). To run a single instance, change `MinSize` to `"1"` in the template and deploy; updates then briefly have less capacity. You can also **stop the database** in the RDS console for up to seven days (AWS starts it again after that), but the NAT gateway and load balancer keep billing.

---

## 9. Delete everything

```bash
aws cloudformation delete-stack --stack-name notes-api
aws cloudformation wait stack-delete-complete --stack-name notes-api
```

This removes the environment, the NAT gateway and its IP, the load balancer, the database, the VPC and the three secrets. Deleting the database takes a few minutes.

**The final snapshot stays.** Because of `DeletionPolicy: Snapshot`, AWS keeps a snapshot of the database, which costs a few cents a month. If you do not need the data, find it and delete it:

```bash
aws rds describe-db-snapshots --snapshot-type manual --query "DBSnapshots[].[DBSnapshotIdentifier,SnapshotCreateTime]" --output table
aws rds delete-db-snapshot --db-snapshot-identifier SNAPSHOT_ID_FROM_THE_TABLE
```

It also leaves the S3 bucket and the uploaded zips (that bucket is Beanstalk's shared `elasticbeanstalk-REGION-ACCOUNT` bucket), which cost almost nothing; delete old zips under `notes-api/` if you want. Also delete the ACM certificate and your DNS record if you added them.

If a delete fails, look at **CloudFormation → Events** for the resource that is stuck. A leftover network interface from the load balancer is the usual cause, and running the delete again after a few minutes normally succeeds.

---

## 10. The same stack with Terraform

CloudFormation and Terraform do the same job: you describe the stack in text files and the tool builds it. This section builds **exactly the same stack** (same network, same RDS database, same secrets, same Beanstalk environment) with Terraform. **Use one tool or the other for a given environment, not both**: they would fight over the same names (the `CNAME_PREFIX`, for example). Sections 2 (backend changes), 6 (test) and 7 (HTTPS) apply unchanged. Do section 2 first.

**What is different from CloudFormation**

| | CloudFormation (sections 3 to 5) | Terraform (this section) |
|---|---|---|
| Where the state is | AWS keeps it | A file on your computer (`terraform.tfstate`) |
| Secrets | AWS generates them; you never see them | Terraform generates them and **stores them in the state file** too |
| The zip | `deploy.sh` uploads it | Terraform uploads it to its own S3 bucket |
| Platform name | `deploy.sh` looks it up | A `data` block looks it up |
| Preview | none (a change set is optional) | `terraform plan` shows what will change |
| Delete | `delete-stack` | `terraform destroy` |

> **The state file holds secrets.** `terraform.tfstate` contains the generated database password, `SECRET_KEY` and `JWT_SECRET` in plain text. Never commit it to git (add `*.tfstate*`, `.terraform/` and `*.zip` to `.gitignore`), and for a team store the state in an encrypted S3 bucket (a "remote backend") instead of on a laptop.

### 10.1 The files

Create the folder `deploy/terraform/` with these files. They are split only to keep each one short: Terraform reads every `.tf` file in the folder together.

**`deploy/terraform/variables.tf`** : the values you can change.

```hcl
variable "region" {
  description = "AWS region"
  type        = string
  default     = "ap-south-1"
}

variable "cname_prefix" {
  description = "Your URL will be PREFIX.REGION.elasticbeanstalk.com (lowercase letters, digits, hyphens; unique in the region)"
  type        = string
}

variable "cors_allowed_origins" {
  description = "Your Vercel site, with https:// and no trailing slash"
  type        = string
}

variable "zip_path" {
  description = "The backend zip made by build-zip.sh"
  type        = string
  default     = "notes-api.zip"
}

variable "instance_type" {
  description = "Size of the web servers"
  type        = string
  default     = "t3.micro"
}

variable "db_instance_class" {
  description = "Size of the RDS database"
  type        = string
  default     = "db.t4g.micro"
}

variable "certificate_arn" {
  description = "Optional. ACM certificate ARN to turn on HTTPS (see section 7)"
  type        = string
  default     = ""
}

variable "api_domain" {
  description = "Optional. Your own API domain, for example api.example.com (must match the certificate)"
  type        = string
  default     = ""
}
```

**`deploy/terraform/main.tf`** : everything else. Read the comments; each block matches a part of the CloudFormation template (the same names in the same order: network, secrets, database, roles, Beanstalk).

```hcl
terraform {
  required_version = ">= 1.5"
  required_providers {
    aws    = { source = "hashicorp/aws", version = "~> 5.0" }
    random = { source = "hashicorp/random", version = "~> 3.5" }
  }
}

provider "aws" {
  region = var.region
}

data "aws_availability_zones" "available" {
  state = "available"
}

# The newest Python 3.12 platform on Amazon Linux 2023
data "aws_elastic_beanstalk_solution_stack" "python" {
  most_recent = true
  name_regex  = "^64bit Amazon Linux 2023 (.*) running Python 3.12(.*)$"
}

locals {
  public_cidrs  = ["10.0.0.0/24", "10.0.1.0/24"]
  private_cidrs = ["10.0.10.0/24", "10.0.11.0/24"]
  allowed_hosts = var.api_domain == "" ? "${var.cname_prefix}.${var.region}.elasticbeanstalk.com" : "${var.cname_prefix}.${var.region}.elasticbeanstalk.com,${var.api_domain}"
}

# ------------------------------------------------------------------ network
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true
  tags                 = { Name = "notes-vpc" }
}

resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id
  tags   = { Name = "notes-igw" }
}

# Two public subnets: the load balancer and the NAT gateway live here
resource "aws_subnet" "public" {
  count                   = 2
  vpc_id                  = aws_vpc.main.id
  cidr_block              = local.public_cidrs[count.index]
  availability_zone       = data.aws_availability_zones.available.names[count.index]
  map_public_ip_on_launch = true
  tags                    = { Name = "notes-public-${count.index == 0 ? "a" : "b"}" }
}

# Two private subnets: the EC2 instances and the database live here (no public IP)
resource "aws_subnet" "private" {
  count             = 2
  vpc_id            = aws_vpc.main.id
  cidr_block        = local.private_cidrs[count.index]
  availability_zone = data.aws_availability_zones.available.names[count.index]
  tags              = { Name = "notes-private-${count.index == 0 ? "a" : "b"}" }
}

# Public route table: everything that is not inside the VPC goes to the internet gateway
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  tags   = { Name = "notes-public-rt" }
}

resource "aws_route" "public_default" {
  route_table_id         = aws_route_table.public.id
  destination_cidr_block = "0.0.0.0/0"
  gateway_id             = aws_internet_gateway.igw.id
}

resource "aws_route_table_association" "public" {
  count          = 2
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

# NAT gateway: sits in a public subnet, has a fixed public IP
resource "aws_eip" "nat" {
  domain     = "vpc"
  depends_on = [aws_internet_gateway.igw]
  tags       = { Name = "notes-nat-ip" }
}

resource "aws_nat_gateway" "nat" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public[0].id
  depends_on    = [aws_internet_gateway.igw]
  tags          = { Name = "notes-nat" }
}

# Private route table: everything that is not inside the VPC goes to the NAT gateway
resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id
  tags   = { Name = "notes-private-rt" }
}

resource "aws_route" "private_default" {
  route_table_id         = aws_route_table.private.id
  destination_cidr_block = "0.0.0.0/0"
  nat_gateway_id         = aws_nat_gateway.nat.id
}

resource "aws_route_table_association" "private" {
  count          = 2
  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private.id
}

# ------------------------------------------------------------------ secrets
# Terraform makes the random values, then stores them in Secrets Manager.
resource "random_password" "django_secret_key" {
  length  = 64
  special = false
}

resource "random_password" "jwt_secret" {
  length  = 64
  special = false
}

resource "random_password" "db_password" {
  length  = 32
  special = false
}

# recovery_window_in_days = 0 means "delete now", so you can destroy and re-create the stack
resource "aws_secretsmanager_secret" "django_secret_key" {
  name_prefix             = "notes-django-secret-key-"
  recovery_window_in_days = 0
}

resource "aws_secretsmanager_secret_version" "django_secret_key" {
  secret_id     = aws_secretsmanager_secret.django_secret_key.id
  secret_string = random_password.django_secret_key.result
}

resource "aws_secretsmanager_secret" "jwt_secret" {
  name_prefix             = "notes-jwt-secret-"
  recovery_window_in_days = 0
}

resource "aws_secretsmanager_secret_version" "jwt_secret" {
  secret_id     = aws_secretsmanager_secret.jwt_secret.id
  secret_string = random_password.jwt_secret.result
}

resource "aws_secretsmanager_secret" "db_password" {
  name_prefix             = "notes-db-password-"
  recovery_window_in_days = 0
}

resource "aws_secretsmanager_secret_version" "db_password" {
  secret_id     = aws_secretsmanager_secret.db_password.id
  secret_string = random_password.db_password.result
}

# ----------------------------------------------------------------- database
# The database lives in the two PRIVATE subnets. It has no public address.
resource "aws_db_subnet_group" "db" {
  name_prefix = "notes-db-"
  subnet_ids  = aws_subnet.private[*].id
}

# Only machines inside the two private subnets (your EC2 instances) may connect, on port 5432
resource "aws_security_group" "db" {
  name_prefix = "notes-db-"
  description = "PostgreSQL from the private subnets only"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port   = 5432
    to_port     = 5432
    protocol    = "tcp"
    cidr_blocks = local.private_cidrs
  }

  tags = { Name = "notes-db-sg" }
}

resource "aws_db_instance" "db" {
  identifier              = "notes-db"
  engine                  = "postgres"
  engine_version          = "16"
  instance_class          = var.db_instance_class
  allocated_storage       = 20
  storage_type            = "gp3"
  storage_encrypted       = true
  db_name                 = "notes"
  username                = "notes"
  password                = random_password.db_password.result
  db_subnet_group_name    = aws_db_subnet_group.db.name
  vpc_security_group_ids  = [aws_security_group.db.id]
  publicly_accessible     = false
  multi_az                = false
  backup_retention_period = 1
  # Learning setup: no final snapshot on destroy. For real data set this to false
  # and add final_snapshot_identifier = "notes-db-final".
  skip_final_snapshot = true
  tags                = { Name = "notes-db" }
}

# -------------------------------------------------------------------- roles
# Used by Beanstalk itself (health reporting, managed updates)
resource "aws_iam_role" "service" {
  name_prefix = "notes-eb-service-"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "elasticbeanstalk.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "service_health" {
  role       = aws_iam_role.service.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSElasticBeanstalkEnhancedHealth"
}

resource "aws_iam_role_policy_attachment" "service_updates" {
  role       = aws_iam_role.service.name
  policy_arn = "arn:aws:iam::aws:policy/AWSElasticBeanstalkManagedUpdatesCustomerRolePolicy"
}

# Used by the EC2 instances: can read ONLY these three secrets
resource "aws_iam_role" "instance" {
  name_prefix = "notes-eb-instance-"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "instance_web" {
  role       = aws_iam_role.instance.name
  policy_arn = "arn:aws:iam::aws:policy/AWSElasticBeanstalkWebTier"
}

resource "aws_iam_role_policy_attachment" "instance_ssm" {
  role       = aws_iam_role.instance.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore" # lets you open a shell with Session Manager
}

resource "aws_iam_role_policy" "read_secrets" {
  name = "read-app-secrets"
  role = aws_iam_role.instance.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Action = "secretsmanager:GetSecretValue"
      Resource = [
        aws_secretsmanager_secret.django_secret_key.arn,
        aws_secretsmanager_secret.jwt_secret.arn,
        aws_secretsmanager_secret.db_password.arn,
      ]
    }]
  })
}

resource "aws_iam_instance_profile" "instance" {
  name_prefix = "notes-eb-instance-"
  role        = aws_iam_role.instance.name
}

# --------------------------------------------------------------- your code
# Terraform uploads the zip to its own S3 bucket. A changed zip means a new version.
resource "aws_s3_bucket" "releases" {
  bucket_prefix = "notes-api-releases-"
  force_destroy = true
}

resource "aws_s3_object" "zip" {
  bucket = aws_s3_bucket.releases.id
  key    = "notes-api-${filemd5(var.zip_path)}.zip"
  source = var.zip_path
}

# --------------------------------------------------------------- beanstalk
resource "aws_elastic_beanstalk_application" "app" {
  name        = "notes-api"
  description = "Notes API"
}

resource "aws_elastic_beanstalk_application_version" "v" {
  name        = "v-${substr(filemd5(var.zip_path), 0, 12)}"
  application = aws_elastic_beanstalk_application.app.name
  bucket      = aws_s3_bucket.releases.id
  key         = aws_s3_object.zip.key
}

resource "aws_elastic_beanstalk_environment" "prod" {
  name                = "notes-api-prod"
  application         = aws_elastic_beanstalk_application.app.name
  cname_prefix        = var.cname_prefix
  solution_stack_name = data.aws_elastic_beanstalk_solution_stack.python.name
  version_label       = aws_elastic_beanstalk_application_version.v.name

  # Instances need the NAT route to install packages and reach Beanstalk, so wait for it.
  # (The environment also waits for the database, because DB_HOST below uses its address.)
  # The secret values and the role permissions must be in place before the first instance starts.
  depends_on = [
    aws_route.private_default,
    aws_route_table_association.private,
    aws_route.public_default,
    aws_route_table_association.public,
    aws_secretsmanager_secret_version.django_secret_key,
    aws_secretsmanager_secret_version.jwt_secret,
    aws_secretsmanager_secret_version.db_password,
    aws_iam_role_policy.read_secrets,
    aws_iam_role_policy_attachment.instance_web,
    aws_iam_role_policy_attachment.instance_ssm,
    aws_iam_role_policy_attachment.service_health,
    aws_iam_role_policy_attachment.service_updates,
  ]

  # --- where things live
  setting {
    namespace = "aws:ec2:vpc"
    name      = "VPCId"
    value     = aws_vpc.main.id
  }
  setting {
    namespace = "aws:ec2:vpc"
    name      = "Subnets"
    value     = join(",", aws_subnet.private[*].id)
  }
  setting {
    namespace = "aws:ec2:vpc"
    name      = "ELBSubnets"
    value     = join(",", aws_subnet.public[*].id)
  }
  setting {
    namespace = "aws:ec2:vpc"
    name      = "AssociatePublicIpAddress"
    value     = "false"
  }
  setting {
    namespace = "aws:ec2:vpc"
    name      = "ELBScheme"
    value     = "public"
  }

  # --- size and roles
  setting {
    namespace = "aws:elasticbeanstalk:environment"
    name      = "EnvironmentType"
    value     = "LoadBalanced"
  }
  setting {
    namespace = "aws:elasticbeanstalk:environment"
    name      = "LoadBalancerType"
    value     = "application"
  }
  setting {
    namespace = "aws:elasticbeanstalk:environment"
    name      = "ServiceRole"
    value     = aws_iam_role.service.arn
  }
  setting {
    namespace = "aws:autoscaling:launchconfiguration"
    name      = "IamInstanceProfile"
    value     = aws_iam_instance_profile.instance.name
  }
  setting {
    namespace = "aws:ec2:instances"
    name      = "InstanceTypes"
    value     = var.instance_type
  }
  setting {
    namespace = "aws:autoscaling:asg"
    name      = "MinSize"
    value     = "2"
  }
  setting {
    namespace = "aws:autoscaling:asg"
    name      = "MaxSize"
    value     = "4"
  }

  # --- deploy a new version to half of the instances at a time, so the app stays up
  setting {
    namespace = "aws:elasticbeanstalk:command"
    name      = "DeploymentPolicy"
    value     = "Rolling"
  }
  setting {
    namespace = "aws:elasticbeanstalk:command"
    name      = "BatchSizeType"
    value     = "Percentage"
  }
  setting {
    namespace = "aws:elasticbeanstalk:command"
    name      = "BatchSize"
    value     = "50"
  }

  # --- health and logs
  setting {
    namespace = "aws:elasticbeanstalk:healthreporting:system"
    name      = "SystemType"
    value     = "enhanced"
  }
  setting {
    namespace = "aws:elasticbeanstalk:environment:process:default"
    name      = "HealthCheckPath"
    value     = "/health/"
  }
  setting {
    namespace = "aws:elasticbeanstalk:cloudwatch:logs"
    name      = "StreamLogs"
    value     = "true"
  }
  setting {
    namespace = "aws:elasticbeanstalk:cloudwatch:logs"
    name      = "RetentionInDays"
    value     = "7"
  }

  # --- plain settings (not secret)
  setting {
    namespace = "aws:elasticbeanstalk:application:environment"
    name      = "JWT_ACCESS_MINUTES"
    value     = "60"
  }
  setting {
    namespace = "aws:elasticbeanstalk:application:environment"
    name      = "CORS_ALLOWED_ORIGINS"
    value     = var.cors_allowed_origins
  }
  setting {
    namespace = "aws:elasticbeanstalk:application:environment"
    name      = "ALLOWED_HOSTS"
    value     = local.allowed_hosts
  }
  setting {
    namespace = "aws:elasticbeanstalk:application:environment"
    name      = "DB_HOST"
    value     = aws_db_instance.db.address
  }
  setting {
    namespace = "aws:elasticbeanstalk:application:environment"
    name      = "DB_NAME"
    value     = "notes"
  }
  setting {
    namespace = "aws:elasticbeanstalk:application:environment"
    name      = "DB_USER"
    value     = "notes"
  }

  # --- secrets: Beanstalk reads them from Secrets Manager when an instance starts
  setting {
    namespace = "aws:elasticbeanstalk:application:environmentsecrets"
    name      = "SECRET_KEY"
    value     = aws_secretsmanager_secret.django_secret_key.arn
  }
  setting {
    namespace = "aws:elasticbeanstalk:application:environmentsecrets"
    name      = "JWT_SECRET"
    value     = aws_secretsmanager_secret.jwt_secret.arn
  }
  setting {
    namespace = "aws:elasticbeanstalk:application:environmentsecrets"
    name      = "DB_PASSWORD"
    value     = aws_secretsmanager_secret.db_password.arn
  }

  # --- HTTPS (only when certificate_arn is given)
  dynamic "setting" {
    for_each = var.certificate_arn == "" ? [] : [1]
    content {
      namespace = "aws:elbv2:listener:443"
      name      = "Protocol"
      value     = "HTTPS"
    }
  }
  dynamic "setting" {
    for_each = var.certificate_arn == "" ? [] : [1]
    content {
      namespace = "aws:elbv2:listener:443"
      name      = "SSLCertificateArns"
      value     = var.certificate_arn
    }
  }
}
```

**`deploy/terraform/outputs.tf`** : what is printed at the end.

```hcl
output "api_url" {
  description = "Your API (use https:// once you have added a certificate)"
  value       = "http://${var.cname_prefix}.${var.region}.elasticbeanstalk.com"
}

output "database_endpoint" {
  description = "Address of the RDS database (reachable only from inside the VPC)"
  value       = aws_db_instance.db.address
}

output "nat_public_ip" {
  description = "Every outgoing request from the instances to the internet comes from this IP"
  value       = aws_eip.nat.public_ip
}
```

**`deploy/terraform/build-zip.sh`** : zips `backend/` (the same zip `deploy.sh` makes), because Terraform uploads a finished file.

```bash
#!/usr/bin/env bash
# Zip backend/ into deploy/terraform/notes-api.zip. Run from the repository root:
#   bash deploy/terraform/build-zip.sh
set -euo pipefail
OUT="$(pwd)/deploy/terraform/notes-api.zip"
rm -f "$OUT"
(cd backend && zip -qr "$OUT" . \
  -x "venv/*" ".venv/*" "*__pycache__/*" "*.pyc" "db.sqlite3" ".env" \
     "app.yaml" "app.example.yaml" "scripts/*" "Dockerfile" ".dockerignore" ".gcloudignore")
unzip -l "$OUT" | grep -q ".ebextensions/01_migrate.config" || { echo "backend/.ebextensions/01_migrate.config is missing from the zip" >&2; exit 1; }
echo "Wrote $OUT"
```

**How `main.tf` reads, in short**

| Block | What it does |
|---|---|
| `aws_vpc`, `aws_internet_gateway`, `aws_subnet` (`count = 2`, twice), route tables | The network. `count = 2` creates two copies, one per zone, with the ranges from `local.public_cidrs` and `local.private_cidrs`. |
| `aws_eip`, `aws_nat_gateway`, `aws_route` | The NAT gateway and the two default routes. |
| `random_password` x3, `aws_secretsmanager_secret` x3 | Terraform invents the three random values, then stores each in Secrets Manager. |
| `aws_db_subnet_group`, `aws_security_group`, `aws_db_instance` | The private database: same settings as in CloudFormation. |
| `aws_iam_*` | The two roles and the instance profile (the instance role can read only the three secrets). |
| `aws_s3_bucket`, `aws_s3_object` | A bucket and your zip. The file name contains the zip's hash, so a changed zip is a new file. |
| `aws_elastic_beanstalk_*` | The application, one version, and the environment. Each `setting { ... }` block is one line of CloudFormation's `OptionSettings`. The two `dynamic "setting"` blocks add the HTTPS listener only when you give a `certificate_arn`. |

### 10.2 Deploy

From the repository root:

```bash
bash deploy/terraform/build-zip.sh        # makes deploy/terraform/notes-api.zip

cd deploy/terraform
terraform init                            # downloads the AWS and random providers (once)

terraform plan  -var="cname_prefix=notes-api-yourname" -var="cors_allowed_origins=https://notes-app-xyz.vercel.app"
terraform apply -var="cname_prefix=notes-api-yourname" -var="cors_allowed_origins=https://notes-app-xyz.vercel.app"
```

`plan` shows everything that will be created (about 45 resources) without changing anything. `apply` asks you to type `yes`, then takes **20 to 30 minutes** the first time (the database and the environment are the slow parts). The region comes from `-var="region=..."` (default `ap-south-1`); the AWS credentials come from the same `aws configure` or `aws sso login` as before.

To avoid typing the variables every time, save them in **`deploy/terraform/terraform.tfvars`**:

```hcl
cname_prefix         = "notes-api-yourname"
cors_allowed_origins = "https://notes-app-xyz.vercel.app"
```

At the end Terraform prints `api_url`, `database_endpoint` and `nat_public_ip`. Test it exactly as in section 6, using the `api_url` value.

### 10.3 Update, HTTPS and delete

- **Update the code:** `bash deploy/terraform/build-zip.sh`, then `terraform apply` again from `deploy/terraform`. The zip's hash changed, so Terraform uploads it, creates a new application version and Beanstalk deploys it (and runs the migration).
- **HTTPS:** do the certificate part of section 7 (steps 1 and 3), then apply with the two extra variables: `-var="certificate_arn=arn:aws:acm:..." -var="api_domain=api.yourdomain.com"` (or put them in `terraform.tfvars`).
- **Change a secret:** same advice as section 8. To get a **new** random `SECRET_KEY` or `JWT_SECRET`, run `terraform apply -replace=random_password.jwt_secret`, then replace the instances (the environment reads secrets at instance start). Do not replace `random_password.db_password` on its own: Terraform would change the database password and the secret together, which is fine, but expect a short outage while the instances restart with it.
- **Delete everything:**

```bash
cd deploy/terraform
terraform destroy -var="cname_prefix=notes-api-yourname" -var="cors_allowed_origins=https://notes-app-xyz.vercel.app"
```

  This removes everything the apply created, including the database. **No final snapshot is kept** (`skip_final_snapshot = true` in `main.tf`, to keep the learning setup tidy), so the data is gone. For real data, set `skip_final_snapshot = false` and add `final_snapshot_identifier = "notes-db-final"`. The secrets are deleted immediately (`recovery_window_in_days = 0`), so you can create the stack again straight away.

---

## 11. Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Script: `No Python 3.12 / Amazon Linux 2023 platform found` | Platform names change per region. Use the list command in section 5 and set `SOLUTION_STACK`. (Terraform: the `data` block finds none: loosen `name_regex` in `main.tf`.) |
| Stack fails on `Environment`: *CNAME prefix is already in use* | Someone has that prefix in this region. Change `CNAME_PREFIX` (`cname_prefix` in Terraform). |
| Stack fails with *AccessDenied* or *not authorized to perform iam:CreateRole* | Your AWS user cannot create roles. The template needs `CAPABILITY_IAM` (the script passes it) and a user allowed to create IAM roles. |
| Stack fails on `Database`, *not authorized* or *DB subnet group doesn't meet availability zone coverage* | Your user cannot create RDS databases, or the two private subnets are not in two different zones (the template picks two different zones by itself, so this means a custom change). |
| Stack fails on `Database`: *invalid engine version* | Version `16` is not offered in your region any more. Run `aws rds describe-db-engine-versions --engine postgres --query "DBEngineVersions[].EngineVersion"` and use a listed major version (in `template.yaml` or `main.tf`). |
| Stack stuck for 30+ minutes then fails on `Environment`, *instances failed to start* | Open the Beanstalk console, **Events** and **Logs**. Usual causes: no route to the internet from the private subnets (check the private route table points at the NAT gateway), the migration failing (next rows), or the app crashing on start. |
| Deployment fails, `eb-engine.log` shows an error in `01_migrate` | Read the lines above it. Usual causes: the app cannot reach the database (next row), or a migration that cannot run. The `.ebextensions` folder may also be missing from the zip: `unzip -l` the file from S3 and look for `.ebextensions/01_migrate.config`. |
| `could not connect to server` / `timeout expired` to the database host | The database firewall. The security group must allow port 5432 from `10.0.10.0/24` and `10.0.11.0/24`, and the instances must be in those private subnets. Also check `DB_HOST` is set (Beanstalk console, **Configuration → Updates, monitoring, and logging → Environment properties**). |
| `password authentication failed for user "notes"` | The password the app reads is not the one the database was created with. This happens if the `DbPassword` secret was changed by hand (section 8). Delete the stack and create it again, or reset the password in both places. |
| `SSL connection is required` / `no pg_hba.conf entry ... no encryption` | The app connected without SSL. Check `settings.py` still has `"OPTIONS": {"sslmode": ...}` and that `DB_SSLMODE` is not set to `disable`. |
| Environment health is **Severe** and the load balancer shows `400` | The health check is being refused by Django. Check that `HealthCheckMiddleware` is **first** in `MIDDLEWARE` and is in the zip (`unzip -l` the file from S3). |
| `502 Bad Gateway` from the load balancer | The app is not running. Read `web.stdout.log` (section 8). Typical: `ImproperlyConfigured: Set the SECRET_KEY environment variable` (the secrets did not arrive), or a database error. |
| `web.stdout.log` or `eb-engine.log` shows *AccessDenied* on `secretsmanager:GetSecretValue` | The instance role cannot read the secret. Make sure the instance uses the `InstanceProfile` from the template and that you did not rename the secrets by hand. |
| `relation "api_note" does not exist` | The migration did not run. Check `eb-engine.log` for `01_migrate`, or run `python manage.py migrate` by hand from a Session Manager shell (section 8). |
| Browser: *blocked by CORS policy* | `CORS_ALLOWED_ORIGINS` is not exactly your Vercel origin (scheme included, no trailing slash). Re-run `deploy.sh` (or `terraform apply`) with the right value. |
| Browser: *mixed content* | The frontend is calling `http://`. Do section 7 and set `VITE_API_URL` to the `https://` address. |
| `DisallowedHost` / `400` on your own domain | You did not deploy with `API_DOMAIN` (`api_domain` in Terraform), so the domain is not in `ALLOWED_HOSTS`. |
| Rerunning after a failed **first** create says the stack is in `ROLLBACK_COMPLETE` | A stack that failed on creation cannot be updated. Delete it (section 9) and run the script again. |
| The update seems to do nothing | The script makes a new zip every time, so it always creates a new version. Check **CloudFormation → Events** and the Beanstalk **Events** tab for what it is doing. |
| Terraform: `Error: Invalid function argument ... no file exists at notes-api.zip` | Run `bash deploy/terraform/build-zip.sh` from the repository root first, then run `terraform` inside `deploy/terraform`. |
| Terraform: `Error: ... EntityAlreadyExists` or *CNAME already in use* | A previous attempt, or the CloudFormation stack, still owns that name. Delete it first (one tool per environment). |
| Terraform: `apply` was interrupted | Run `terraform apply` again: it continues from where it stopped. Do not delete `terraform.tfstate`, or Terraform forgets what it built. |
| Terraform: `Error: waiting for Elastic Beanstalk Environment ... timeout` | The environment did not become healthy in time. Read the Beanstalk **Events** tab (same causes as for CloudFormation), fix, and `apply` again. |

---

## What to add next

- **One NAT gateway per zone** for resilience (section 3 note).
- **Multi-AZ database** (`MultiAZ: true` / `multi_az = true`) and **two extra database-only subnets** with no internet route.
- **Automatic password rotation** with RDS's built-in managed master password, once you are ready to read the password from a Secrets Manager JSON secret in `settings.py`.
- **VPC endpoints** for Secrets Manager and S3, so some traffic stays off the NAT gateway.
- **Terraform remote state** in an encrypted S3 bucket with locking, if more than one person will run it.
- **GitHub Actions** that runs the tests and then `deploy.sh` (or `terraform apply`), using GitHub's OIDC login to AWS instead of stored keys (same idea as the Google Cloud pipelines in the notes-app guide).
- **An HTTP-to-HTTPS redirect** on the load balancer.