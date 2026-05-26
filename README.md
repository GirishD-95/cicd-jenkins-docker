# CI/CD Pipeline Automation — Jenkins + Docker + GitHub Actions

> End-to-end CI/CD pipelines that automate build, test, and deployment workflows — eliminating manual steps and enabling consistent, repeatable releases.

---

## Overview

This project demonstrates production-style CI/CD pipeline design using Jenkins and GitHub Actions, with Docker for containerisation. It covers automated trigger-based builds, multi-stage pipelines, environment-specific deployments, and rollback strategies.

**Built by:** Girish Dinni — DevOps & Cloud Engineer  
**Stack:** Jenkins · Docker · GitHub Actions · Git · Bash  
**Goal:** Demonstrate end-to-end CI/CD automation for DevOps/Cloud Engineer roles

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     CI/CD Pipeline Flow                          │
│                                                                  │
│   Developer                                                      │
│      │                                                           │
│      ▼                                                           │
│   git push ──► GitHub ──► Webhook trigger                        │
│                               │                                  │
│                    ┌──────────▼──────────┐                      │
│                    │   Jenkins / GitHub   │                      │
│                    │       Actions        │                      │
│                    └──────────┬──────────┘                      │
│                               │                                  │
│              ┌────────────────┼─────────────────┐               │
│              ▼                ▼                  ▼               │
│           Build            Test              Security            │
│        (docker build)   (unit tests)         (scan)             │
│              │                                  │               │
│              └────────────────┬─────────────────┘               │
│                               ▼                                  │
│                        Docker Image                              │
│                        (push to ECR)                             │
│                               │                                  │
│              ┌────────────────┼─────────────────┐               │
│              ▼                ▼                  ▼               │
│             Dev            Staging            Prod               │
│           (auto)           (auto)         (approval gate)        │
└─────────────────────────────────────────────────────────────────┘
```

---

## What's Included

| Component | Details |
|---|---|
| **Jenkinsfile** | Declarative pipeline — build, test, push, deploy stages |
| **GitHub Actions workflow** | Trigger-based CI on push/PR to main |
| **Dockerfile** | Multi-stage build — lean production image |
| **docker-compose.yml** | Local dev environment setup |
| **deploy scripts** | Environment-specific deployment (dev/staging/prod) |

---

## Project Structure

```
cicd-jenkins-docker/
├── Jenkinsfile                   # Declarative Jenkins pipeline
│
├── .github/
│   └── workflows/
│       ├── ci.yml                # GitHub Actions CI — build + test on PR
│       └── cd.yml                # GitHub Actions CD — deploy on merge to main
│
├── Dockerfile                    # Multi-stage production Docker build
├── docker-compose.yml            # Local development environment
│
├── scripts/
│   ├── deploy-dev.sh             # Deploy to dev environment
│   ├── deploy-staging.sh         # Deploy to staging
│   └── deploy-prod.sh            # Deploy to prod (requires approval)
│
├── src/                          # Application source code
└── README.md
```

---

## Jenkins Pipeline

**Jenkinsfile — declarative pipeline with 5 stages:**

```groovy
pipeline {
  agent any

  environment {
    IMAGE_NAME = "kgdinni/app"
    IMAGE_TAG  = "${BUILD_NUMBER}"
    ECR_REPO   = "aws_account_id.dkr.ecr.ap-south-1.amazonaws.com"
  }

  stages {

    stage('Checkout') {
      steps {
        git branch: 'main', url: 'https://github.com/kgdinni/cicd-jenkins-docker.git'
      }
    }

    stage('Build') {
      steps {
        sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
        sh 'docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${IMAGE_NAME}:latest'
      }
    }

    stage('Test') {
      steps {
        sh 'docker run --rm ${IMAGE_NAME}:${IMAGE_TAG} npm test'
      }
    }

    stage('Push to ECR') {
      steps {
        sh 'aws ecr get-login-password | docker login --username AWS --password-stdin ${ECR_REPO}'
        sh 'docker push ${ECR_REPO}/${IMAGE_NAME}:${IMAGE_TAG}'
      }
    }

    stage('Deploy') {
      steps {
        sh './scripts/deploy-staging.sh ${IMAGE_TAG}'
      }
    }
  }

  post {
    failure { echo 'Pipeline failed — notify team' }
    success { echo 'Deployed successfully' }
  }
}
```

---

## GitHub Actions Workflow

**CI on every pull request:**

```yaml
name: CI Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Build Docker image
        run: docker build -t app:${{ github.sha }} .

      - name: Run tests
        run: docker run --rm app:${{ github.sha }} npm test

      - name: Push to Docker Hub
        if: github.ref == 'refs/heads/main'
        run: |
          echo "${{ secrets.DOCKER_PASSWORD }}" | docker login -u "${{ secrets.DOCKER_USERNAME }}" --password-stdin
          docker tag app:${{ github.sha }} kgdinni/app:${{ github.sha }}
          docker push kgdinni/app:${{ github.sha }}
```

---

## Dockerfile — Multi-stage Build

```dockerfile
# Stage 1 — build
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

# Stage 2 — production image (lean)
FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 3000
USER node
CMD ["node", "dist/index.js"]
```

Multi-stage builds keep the final image small — only production artifacts, no build tools.

---

## Quick Start

**1. Clone the repository**
```bash
git clone https://github.com/kgdinni/cicd-jenkins-docker.git
cd cicd-jenkins-docker
```

**2. Run locally with Docker Compose**
```bash
docker-compose up --build
```

**3. Set up Jenkins (if running locally)**
```bash
# Run Jenkins in Docker
docker run -d -p 8080:8080 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts

# Create a pipeline job pointing to this repo's Jenkinsfile
```

**4. Configure GitHub webhook**
- Go to repo Settings → Webhooks → Add webhook
- Payload URL: `http://<jenkins-url>/github-webhook/`
- Content type: `application/json`
- Trigger: Push events

---

## Pipeline Design Decisions

**Declarative over scripted Jenkinsfile** — easier to read, validate, and maintain. Better for teams.

**Multi-stage Docker builds** — separates build-time from runtime dependencies, keeps images lean and secure.

**Environment-specific deploy scripts** — dev and staging deploy automatically; prod requires a manual approval gate. This mirrors real production workflows.

**Build number as image tag** — every build produces a uniquely tagged image, making rollbacks trivial.

**Post-build notifications** — failure notifications keep the team informed without manual monitoring.

---

## Related Projects

| Project | Stack | Link |
|---|---|---|
| AWS Infrastructure with Terraform | Terraform · EC2 · VPC · IAM | [View repo](https://github.com/kgdinni/terraform-aws-infra) |
| Kubernetes on AWS EKS | EKS · kubectl · HPA | [View repo](https://github.com/kgdinni/k8s-eks-deployment) |

---

## Author

**Girish Dinni**  
DevOps & Cloud Engineer · Bengaluru, India  
[LinkedIn](https://www.linkedin.com/in/girish-dinni) · [GitHub](https://github.com/kgdinni)  
kgdinni@gmail.com
