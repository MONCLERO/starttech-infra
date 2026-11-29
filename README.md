# StartTech Application

Full-stack web application repository containing the React frontend, Golang REST API backend, Kubernetes manifests and automated CI/CD workflows.

## Application Architecture

The application consists of:

- **Frontend:** React, Vite, TypeScript and Tailwind CSS.
- **Backend:** Golang REST API built with Gin.
- **Database:** MongoDB Atlas for persistent application data.
- **Caching:** Amazon ElastiCache Redis for session and application caching.
- **Containerization:** Docker.
- **Orchestration:** Amazon EKS.

The frontend and backend communicate through a unified Amazon CloudFront distribution using relative API paths (`/api/*`), eliminating browser mixed-content issues.

## Technology Stack

- React
- Vite
- TypeScript
- Tailwind CSS
- Golang
- Gin
- MongoDB Atlas
- Redis
- Docker
- Kubernetes
- Amazon ECR
- Amazon EKS
- GitHub Actions

## Repository Structure

```text
starttech-application/
├── .github/
│   └── workflows/
│       ├── frontend-ci-cd.yml
│       └── backend-ci-cd.yml
├── frontend/
│   ├── package.json
│   └── src/
├── backend/
│   ├── main.go
│   └── Dockerfile
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── configmap.yaml
│   └── namespace.yaml
├── scripts/
│   ├── deploy-frontend.sh
│   ├── deploy-backend.sh
│   ├── health-check.sh
│   └── rollback.sh
└── README.md
```

## CI/CD Automation

GitHub Actions automates frontend and backend delivery independently.

### Frontend Pipeline

1. Checks out the application repository.
2. Sets up Node.js.
3. Installs dependencies using `npm ci`.
4. Runs the frontend build.
5. Uploads compiled assets to the private S3 bucket.
6. Invalidates the CloudFront distribution cache.

### Backend Pipeline

1. Checks out the application repository.
2. Sets up the Go environment.
3. Runs Go tests.
4. Builds and scans the Docker image.
5. Pushes the image to Amazon ECR.
6. Updates the Kubernetes deployment image.
7. Applies Kubernetes manifests to Amazon EKS.
8. Verifies deployment rollout status.

## Deployment Configuration

The application uses environment variables and Kubernetes ConfigMaps and Secrets for runtime configuration.

Key configuration includes:

- `MONGO_URI`: MongoDB Atlas connection string.
- `REDIS_ADDR`: ElastiCache Redis endpoint.
- `ALLOWED_ORIGINS`: Permitted frontend origin.
- `SECURE_COOKIE`: Enables secure authentication cookies.
- `VITE_API_BASE_URL`: Frontend API base path (`/api`).

Sensitive values are stored in GitHub Actions Secrets and Kubernetes Secrets. They must never be committed to source control.

## Health Monitoring

The backend exposes a health endpoint at:

```text
/health
```

The endpoint reports the health of the backend and its database/cache dependencies.

Kubernetes deployment health is verified through rollout status checks.

## Live Application

Frontend:

https://xxxxxxxxxx.cloudfront.net

## Deployment Outcome

This repository provides automated build, testing, containerization and deployment of the StartTech frontend and backend to AWS infrastructure provisioned through the separate `starttech-infra` repository.