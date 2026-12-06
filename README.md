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

Login to docker: aws ecr get-login-password --region eu-north-1 | docker login --username AWS --password-stdin 865526620336.dkr.ecr.eu-north-1.amazonaws.com

Docker tag: docker tag ads-platform-web:latest 865526620336.dkr.ecr.eu-north-1.amazonaws.com/ads-platform:latest

push image: docker push 865526620336.dkr.ecr.eu-north-1.amazonaws.com/ads-platform:latest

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

RDS PostgreSQL & Persistent Cloud Data
Final Architecture
By the end of this lesson:

Internet
↓
Application Load Balancer
↓
ECS/Fargate Tasks
↓
AWS RDS PostgreSQL

Important Security Concept
Notice:
No public internet access to PostgreSQL
