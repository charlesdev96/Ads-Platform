# Ads Platform

A minimal Python (FastAPI) application used as a hands-on project while learning AWS, Terraform, Platform Engineering and SRE.

📚 **Course:** [sbcode.net/iac](https://sbcode.net/iac/)

[![AWS Platform Engineering, Terraform, CI/CD & Observability](docs/course-thumb.jpg)](https://youtu.be/PQyGzo3RRHk)

---

## Table of Contents

- [What You'll Learn](#what-youll-learn)
- [Prerequisites](#prerequisites)
- [1. Set Up WSL](#1-set-up-wsl)
- [2. Install Python](#2-install-python)
- [3. Set Up PostgreSQL](#3-set-up-postgresql)
- [4. Run the App Locally](#4-run-the-app-locally)
- [5. AWS Foundations](#5-aws-foundations)
- [6. Install Terraform](#6-install-terraform)
- [7. Push the Image to Amazon ECR](#7-push-the-image-to-amazon-ecr)
- [8. RDS PostgreSQL & Persistent Cloud Data](#8-rds-postgresql--persistent-cloud-data)
- [9. CI/CD with GitHub Actions](#9-cicd-with-github-actions)
- [10. Observability & Monitoring](#10-observability--monitoring)
- [11. Cloudflare, TLS, CDN & Production Hardening](#11-cloudflare-tls-cdn--production-hardening)
- [Course Material](#course-material)

---

## What You'll Learn

| Area                       | Topics                                                                                                       |
| -------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Cloud (AWS)**            | IAM, VPC, Subnets, Route Tables, Internet Gateways, Security Groups, ECS, Fargate, ECR, ALB, RDS, CloudWatch |
| **Infrastructure as Code** | Terraform, Cloud Architecture, Infrastructure Security                                                       |
| **Containers**             | Docker, Docker Compose, Container Networking                                                                 |
| **CI/CD**                  | GitHub, GitHub Actions, Continuous Deployment, Rolling Deployments, Deployment Automation                    |
| **Networking & Edge**      | DNS, HTTPS, TLS/SSL, Cloudflare, CDN                                                                         |
| **Observability & SRE**    | Grafana, Monitoring & Alerting, Production Debugging, Production Hardening, Secure HTTP Headers              |
| **Application**            | Python, FastAPI, PostgreSQL, SQLite, Environment Variables                                                   |
| **Developer Workflow**     | Linux & WSL, VS Code Remote Development, Git Branching & Pull Requests                                       |

---

## Prerequisites

- Windows 10/11 with WSL 2 (or a Linux/macOS machine)
- An [AWS account](https://aws.amazon.com/)
- [VS Code](https://code.visualstudio.com/) (recommended)

---

## 1. Set Up WSL

Install WSL and the Ubuntu distribution (from PowerShell or Command Prompt):

```powershell
wsl --install
wsl --install -d Ubuntu
```

Close the terminal, open a new one, and confirm WSL is working:

```powershell
wsl --list --verbose
```

---

## 2. Install Python

Ubuntu usually includes Python, but make sure it's up to date:

```bash
sudo apt update && sudo apt install -y python3 python3-pip python3-venv
```

---

## 3. Set Up PostgreSQL

Install PostgreSQL (if not already installed) and check that it's running:

```bash
sudo apt install -y postgresql
sudo service postgresql start
sudo service postgresql status
```

Open the PostgreSQL shell:

```bash
sudo -u postgres psql
```

Create the database user and application database:

```sql
CREATE USER ads_user WITH PASSWORD 'ads_password';
CREATE DATABASE ads_platform OWNER ads_user;
GRANT ALL PRIVILEGES ON DATABASE ads_platform TO ads_user;
```

Verify the database exists, then exit:

```sql
\l
\q
```

> [!NOTE]
> `ads_password` is for local development only. Use a strong password in any shared or deployed environment.

---

## 4. Run the App Locally

Create a virtual environment and install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create your environment file and adjust the values if needed:

```bash
cp .env.example .env
```

Start the app:

```bash
python run.py
```

Open [http://localhost:8000](http://localhost:8000) in your browser.

### Or run with Docker Compose

```bash
docker compose up --build
```

---

## 5. AWS Foundations

### Create an IAM User

In the AWS Console, go to **IAM → Users → Create user**:

- **Username:** `terraform-user`
- **Policy:** `AdministratorAccess`

> [!WARNING]
> `AdministratorAccess` is acceptable temporarily for learning. Replace it with a least-privilege IAM policy later.

### Generate Access Keys

In the IAM user, choose **Create access key** and save:

- Access Key ID
- Secret Access Key

> [!CAUTION]
> Never commit access keys to Git or share them.

### Install the AWS CLI

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
sudo apt install -y unzip
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

Clean up the installer files:

```bash
rm -rf awscliv2.zip aws/
```

### Configure the AWS CLI

```bash
aws configure
```

Enter your Access Key ID, Secret Access Key, default region (e.g. `eu-north-1`) and output format (`json`).

Verify authentication:

```bash
aws sts get-caller-identity
```

---

## 6. Install Terraform

Add the HashiCorp GPG key:

```bash
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor --yes -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
```

Add the HashiCorp repository:

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
```

Install and verify:

```bash
sudo apt update && sudo apt install -y terraform
terraform version
```

---

## 7. Push the Image to Amazon ECR

Set your AWS account details as variables (so the commands below work for any account):

```bash
export AWS_REGION=eu-north-1
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export ECR_REGISTRY=$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com
```

Log Docker in to ECR:

```bash
aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $ECR_REGISTRY
```

Tag the image built by Docker Compose and push it:

```bash
docker tag ads-platform-web:latest $ECR_REGISTRY/ads-platform:latest
docker push $ECR_REGISTRY/ads-platform:latest
```

> [!TIP]
> Run `docker compose build` first if the `ads-platform-web` image doesn't exist yet. Check with `docker images`.

---

## 8. RDS PostgreSQL & Persistent Cloud Data

### Final Architecture

By the end of this lesson, the app runs on ECS Fargate and stores its data in a managed PostgreSQL database on Amazon RDS:

```mermaid
flowchart TD
    A[🌐 Internet] --> B[Application Load Balancer]
    B --> C[ECS / Fargate Tasks]
    C --> D[(Amazon RDS PostgreSQL)]

    subgraph Private Subnets
        D
    end
```

### Important Security Concept

> [!IMPORTANT]
> **PostgreSQL has no public internet access.**
>
> - The RDS instance is created with `publicly_accessible = false`.
> - It lives in **private subnets** (`10.0.11.0/24`, `10.0.12.0/24`) with no route to the internet.
> - Its security group only allows port `5432` from the **ECS tasks' security group**, so nothing else can connect to it.

---

## 9. CI/CD with GitHub Actions

📖 **Lesson:** [sbcode.net/iac/github-actions](https://sbcode.net/iac/github-actions/)

Every push to `main` runs the [Deploy to ECS](.github/workflows/deploy.yaml) workflow:

```mermaid
flowchart LR
    A[Push to main] --> B[Build Docker image]
    B --> C[Push to Amazon ECR]
    C --> D[Register new task definition]
    D --> E[Update ECS service]
```

### Required GitHub Secrets

Add these in **Settings → Secrets and variables → Actions**:

| Secret                  | Description                                                       |
| ----------------------- | ----------------------------------------------------------------- |
| `AWS_ACCESS_KEY_ID`     | Access key for the IAM user used by the pipeline                  |
| `AWS_SECRET_ACCESS_KEY` | Secret key for that IAM user                                      |
| `ECR_REGISTRY`          | Your registry, e.g. `<account-id>.dkr.ecr.<region>.amazonaws.com` |

### Keep Terraform in Sync with the Deployed Image

The pipeline deploys a new image tag (the commit SHA) on every push, but the image in [ecs.tf](terraform/aws/ecs.tf) is hardcoded. Before running `terraform apply`, look up the image ECS is currently running:

```bash
aws ecs describe-task-definition \
  --task-definition ads-platform-task \
  --query 'taskDefinition.containerDefinitions[0].image' \
  --output text
```

Then update the `image` value in `ecs.tf` to match.

> [!WARNING]
> If you apply with an old image tag, Terraform registers a task definition that points back to an older version of the app.

---

## 10. Observability & Monitoring

📖 **Lesson:** [sbcode.net/iac/observability](https://sbcode.net/iac/observability/)

Create a free [Grafana Cloud account](https://grafana.com/auth/sign-up/create-user?refCode=gr83y6yqNccjKnX) and connect it to Amazon CloudWatch to build dashboards and alerts for the app running on ECS.

---

## 11. Cloudflare, TLS, CDN & Production Hardening

📖 **Lesson:** [sbcode.net/iac/cloudflare](https://sbcode.net/iac/cloudflare/)

### Final Production Architecture

With Cloudflare in front, the full production stack looks like this:

```mermaid
flowchart TD
    U[👥 Users] --> CF[Cloudflare CDN + Security]
    CF --> ALB[AWS Application Load Balancer<br/>HTTPS]
    ALB --> ECS[ECS / Fargate]
    ECS --> RDS[(RDS PostgreSQL)]

    ECS -.metrics & logs.-> CW[CloudWatch + Grafana]
    RDS -.metrics.-> CW
```

| Layer               | Responsibility                                          |
| ------------------- | ------------------------------------------------------- |
| **Cloudflare**      | DNS, CDN caching, TLS at the edge, DDoS & bot protection |
| **ALB**             | HTTPS termination and routing traffic to healthy tasks  |
| **ECS / Fargate**   | Runs the FastAPI containers                             |
| **RDS PostgreSQL**  | Persistent data in private subnets                      |
| **CloudWatch + Grafana** | Metrics, logs, dashboards and alerting             |

---

## Course Material

| Topic                                       | Link                                                                    |
| ------------------------------------------- | ----------------------------------------------------------------------- |
| Docker Compose                              | [sbcode.net/iac/docker-compose](https://sbcode.net/iac/docker-compose/) |
| AWS Foundations & Terraform                 | [sbcode.net/iac/aws-terraform](https://sbcode.net/iac/aws-terraform/)   |
| ECS/Fargate Deployment                      | [sbcode.net/iac/ecs-fargate](https://sbcode.net/iac/ecs-fargate/)       |
| RDS PostgreSQL & Persistent Cloud Data      | [sbcode.net/iac/rds-postgresql](https://sbcode.net/iac/rds-postgresql/) |
| CI/CD with GitHub Actions                   | [sbcode.net/iac/github-actions](https://sbcode.net/iac/github-actions/) |
| Observability & Monitoring                  | [sbcode.net/iac/observability](https://sbcode.net/iac/observability/)   |
| Cloudflare, TLS, CDN & Production Hardening | [sbcode.net/iac/cloudflare](https://sbcode.net/iac/cloudflare/)         |
