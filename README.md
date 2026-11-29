# StartTech Infrastructure

Infrastructure as Code repository for deploying the StartTech application platform on AWS using Terraform.

## Architecture

The infrastructure provisions a production-oriented environment consisting of:

- **Amazon VPC:** Custom network with public and private subnets across multiple Availability Zones.
- **Amazon EKS:** Managed Kubernetes cluster hosting the backend application.
- **Managed Node Group:** EC2 worker nodes running application workloads.
- **Amazon ECR:** Container image registry for the Go backend.
- **Amazon S3:** Private storage for the React frontend build.
- **Amazon CloudFront:** Unified HTTPS distribution serving frontend assets and routing API requests to the backend ALB.
- **AWS Load Balancer Controller:** Manages Kubernetes ingress resources and provisions the Application Load Balancer.
- **Amazon ElastiCache:** Redis caching service deployed within private subnets.

## Technology Stack

- AWS
- Terraform
- Amazon EKS
- Amazon S3
- Amazon CloudFront
- Amazon ECR
- Amazon ElastiCache (Redis)
- Helm
- Kubernetes

## Repository Structure

```text
starttech-infra/
├── .github/
│   └── workflows/
│       └── infrastructure-deploy.yml
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── modules/
│       ├── networking/
│       ├── eks/
│       ├── storage/
│       ├── cdn/
│       └── database/
├── scripts/
│   └── deploy-infrastructure.sh
└── README.md
```

## Infrastructure Deployment

Infrastructure provisioning is automated through GitHub Actions.

The deployment workflow:
1. Checks out the infrastructure repository.
2. Installs the required Terraform, AWS CLI, kubectl and Helm tools.
3. Configures AWS credentials.
4. Validates and applies Terraform infrastructure changes.
5. Installs and configures the AWS Load Balancer Controller.

### Prerequisites

- AWS account with appropriate deployment permissions.
- Terraform.
- AWS CLI.
- kubectl.
- Helm.
- GitHub Actions secrets and repository variables configured.

### Configuration

Sensitive credentials are maintained in GitHub Actions Secrets. Deployment-specific configuration is supplied through Terraform variables and GitHub repository variables.

**Important:** Never commit AWS credentials, Terraform state files or other sensitive configuration to the repository.

## Infrastructure Outputs

Terraform provides important infrastructure information, including:

- VPC and subnet IDs.
- EKS cluster name and endpoint.
- EKS node group name.
- S3 frontend bucket name.
- ECR repository URL.
- Redis endpoint and port.
- CloudFront distribution information.

## Deployment Outcome

This repository provides the AWS infrastructure required to host and expose the StartTech full-stack application through a secure, unified CloudFront distribution.