# Docker-POC

React (frontend) → Flask (API) → MySQL (DB), each running in its own container.

| Part | Folder | Image | Pushed to ECR? |
|---|---|---|---|
| Frontend | `frontend/` | `frontend:v1` (React built, served by nginx) | Yes |
| API | `api/` | `api:v1` (Flask + gunicorn) | Yes |
| DB | — | Official `mysql:8.0` | No (RDS in AWS) |

---

## Running the API locally

```
docker run -d                           → container in the background
  --name api                            → container name
  --network poc-net                     → same network as db
  -p 5000:5000                          → PC 5000 → container 5000
  -e DB_HOST=db                         → MySQL container name (the building)
  -e DB_USER=appuser                    → MySQL user
  -e DB_PASSWORD=apppass                → MySQL password
  -e DB_NAME=appdb                      → database inside MySQL (the room)
  -e CORS_ORIGINS=http://localhost:3000 → allow the frontend page
  api:v1                                → image to run
```

---

## How the API connects to the DB in AWS (RDS created by Terraform)

The API connects to RDS **the same way it connects to the local MySQL container: through the `DB_*` environment variables.**
Only the values change. The `api:v1` image and the code stay the same. This is why `app.py` uses `os.getenv(...)` instead of hardcoded values.

### Local vs AWS

| Env var | Local (Docker) | AWS (RDS via Terraform) |
|---|---|---|
| `DB_HOST` | `db` (container name) | RDS endpoint, e.g. `poc-db.abc123.ap-south-1.rds.amazonaws.com` |
| `DB_PORT` | `3306` | `3306` |
| `DB_NAME` | `appdb` | `appdb` |
| `DB_USER` | `appuser` | `appuser` |
| `DB_PASSWORD` | `apppass` (typed in the command) | Stored in **AWS Secrets Manager**, never typed by hand |

### 1. Terraform creates RDS and outputs its address

```hcl
resource "aws_db_instance" "mysql" {
  identifier                  = "poc-db"
  engine                      = "mysql"
  engine_version              = "8.0"
  instance_class              = "db.t3.micro"
  allocated_storage           = 20
  db_name                     = "appdb"      # like MYSQL_DATABASE
  username                    = "appuser"    # like MYSQL_USER
  manage_master_user_password = true         # AWS generates the password and stores it in Secrets Manager
  vpc_security_group_ids      = [aws_security_group.rds.id]
  db_subnet_group_name        = aws_db_subnet_group.private.name
  publicly_accessible         = false        # not reachable from the internet
}

output "db_endpoint" {
  value = aws_db_instance.mysql.address      # this becomes DB_HOST
}
```

### 2. Networking: security group (replaces `--network poc-net`)

RDS sits in a **private subnet**. Its security group allows port 3306 **only from the API**:

```hcl
resource "aws_security_group_rule" "api_to_rds" {
  type                     = "ingress"
  from_port                = 3306
  to_port                  = 3306
  protocol                 = "tcp"
  security_group_id        = aws_security_group.rds.id
  source_security_group_id = aws_security_group.api.id   # only the API can connect
}
```

### 3. Password in Secrets Manager

Nobody writes the DB password in code, Git or commands. AWS/Terraform stores it in **Secrets Manager**.

### 4. Values passed into the API container (replaces `-e`)

- **ECS:** the task definition sets `DB_HOST` = RDS endpoint and reads `DB_PASSWORD` from Secrets Manager.
- **EKS (Kubernetes):** a `ConfigMap` holds `DB_HOST`, a `Secret` holds `DB_PASSWORD` (often synced from Secrets Manager with External Secrets Operator), and the Deployment passes them to the pod as env vars.

### The full picture

```
Terraform creates:  RDS MySQL  +  security group  +  secret
                        │               │                │
                   endpoint        allows API       password
                        ▼               ▼                ▼
API container  ◀── DB_HOST       (network access)   DB_PASSWORD
(same api:v1 image built locally)
```

Browser
  ├── localhost:3000 → Service frontend (LoadBalancer) → 2frontend pods
  └── localhost:5000 → Service api      (LoadBalancer) → 2 api pods
                                                            │  db:3306
                                                            ▼
                                       Service db (ClusterIP, internal)
                                                            │
                                                         1 MySQL pod
                                                            │
                                                     mysql-pvc (1Gi disk)
                                                     password from db-secret

### Local → AWS mapping

| Local | AWS |
|---|---|
| Container name `db` | RDS endpoint |
| `-e DB_PASSWORD=...` | Secrets Manager |
| `-e ...` in `docker run` | ECS task definition / Kubernetes ConfigMap + Secret |
| `--network poc-net` | VPC + security group |
| Workbench → `localhost:3307` | Workbench → bastion host (SSH tunnel) → RDS |

---

## Note: creating tables

In this POC, the API creates the `items` table at startup (`init_db()` in `app.py`). This is a shortcut.
In industry, tables are created and changed with **database migrations**: versioned SQL files kept in Git (e.g. **Alembic** for Flask), run as a CI/CD step before deploying a new API version. Changes are not made by hand in Workbench.

---

## Reducing Docker image size: multi-stage build (frontend)

The frontend Dockerfile has **2 `FROM` lines = 2 stages**.

### Stage 1: build (the "kitchen")
```dockerfile
FROM node:20-alpine AS build      ← image with Node.js + npm
WORKDIR /app
COPY package*.json ./
RUN npm install                   ← downloads node_modules (hundreds of MB)
COPY . .
ARG VITE_API_URL=http://localhost:5000
ENV VITE_API_URL=$VITE_API_URL
RUN npm run build                 ← creates /app/dist (small HTML, JS, CSS files)
```
Node, npm, node_modules and the source code are needed **only to build** the app.

### Stage 2: final image (the "cake box")
```dockerfile
FROM nginx:1.27-alpine                              ← fresh, small image
COPY --from=build /app/dist /usr/share/nginx/html   ← take ONLY the dist folder
EXPOSE 80
```
Only the built files (`dist`) are copied. Everything else from stage 1 is **thrown away**.

```
Stage 1 = kitchen   → flour, oven, pans, mess (needed to bake the cake)
Stage 2 = cake box  → only the cake goes in the box
The customer gets the box, not the whole kitchen.
```

### Why it matters
| | Without multi-stage | With multi-stage |
|---|---|---|
| Contains | Node + npm + node_modules + source + dist | nginx + dist only |
| Size | Several hundred MB | Small (tens of MB) |

1. **Smaller image** → faster push to ECR, faster pull in Kubernetes, lower storage cost.
2. **More secure** → no Node, npm or source code in production, so there's less to attack.
3. **Clean** → only what's needed to run.

Check with `docker images`: compare `docker-poc-frontend` with `node:20-alpine`.

### Other size reducers used in this project
- **Alpine / slim base images**: `node:20-alpine`, `nginx:1.27-alpine`, `python:3.12-slim`
- **`.dockerignore`**: stops `node_modules`, `.git` etc. from being copied into the image
- **`pip install --no-cache-dir`** (API Dockerfile): doesn't keep the pip download cache






### Interview answer
> "I used a multi-stage build for the React frontend. Stage 1 uses node:20-alpine to install dependencies and run the build. Stage 2 uses nginx:alpine and copies only the dist folder. The final image doesn't have Node, npm or node_modules, so it's much smaller and more secure."

---


Issues FIXED:


What actually happened
Your laptop's AWS CLI was logged in with temporary credentials (access key + secret + session token). Temporary credentials expire after a few hours.
When we set up Jenkins to run Terraform and push to ECR, those credentials were the wrong choice. The pipeline failed with ExpiredToken.
They also belonged to a different AWS account, not the one meant for this project.
Fix:
Created a dedicated IAM user jenkins-poc in your personal AWS account.
Gave it only ECR permissions (least privilege), not admin.
Stored its keys only in Jenkins Credentials (aws-creds), never in GitHub or the Jenkinsfile.
Used withCredentials in the Jenkinsfile so the keys are injected only at run time.
Added allowed_account_ids in Terraform so it can never run against the wrong account by mistake.
Result: the pipeline ran successfully, created the ECR repos and pushed both images.
How to tell it in an interview (STAR)
Situation: "In my Docker project, Jenkins had to run Terraform and push images to AWS ECR."

Task: "The pipeline kept failing with an ExpiredToken error, and I had to fix the authentication properly."

Action: "I found that the AWS credentials were temporary STS credentials, which expire, and they also belonged to the wrong account. I created a dedicated IAM user with only ECR permissions, stored the keys securely in Jenkins Credentials, used withCredentials in the pipeline, and added allowed_account_ids in Terraform as a safety check so it can't deploy to the wrong account."

Result: "The pipeline became stable. Terraform created the ECR repos and the images were pushed successfully, with no secrets in code and least-privilege access."

Add this at the end (it impresses interviewers)
"In production, I would avoid long-term access keys and use an IAM role: an instance role if Jenkins runs on EC2, or OIDC for GitHub Actions. That gives temporary credentials that rotate automatically."

This shows you know the best practice, not just the quick fix.

Situation: "In my Docker project, Jenkins had to run Terraform and push images to AWS ECR."
Task: "The pipeline kept failing with an ExpiredToken error, and I had to fix the authentication properly."
Action: "I found that the AWS credentials were temporary STS credentials, which expire, and they also belonged to the wrong account. I created a dedicated IAM user with only ECR permissions, stored the keys securely in Jenkins Credentials, used withCredentials in the pipeline, and added allowed_account_ids in Terraform as a safety check so it can't deploy to the wrong account."
Result: "The pipeline became stable. Terraform created the ECR repos and the images were pushed successfully, with no secrets in code and least-privilege access."


"In production, I would avoid long-term access keys and use an IAM role: an instance role if Jenkins runs on EC2, or OIDC for GitHub Actions. That gives temporary credentials that rotate automatically.
