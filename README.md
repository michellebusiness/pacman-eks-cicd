# Pac-Man on Amazon EKS with CI/CD

[![Build and Deploy Pac-Man to EKS](https://github.com/michellebusiness/pacman-eks-cicd/actions/workflows/deploy.yaml/badge.svg)](https://github.com/michellebusiness/pacman-eks-cicd/actions/workflows/deploy.yaml)

A DevOps final project that containerizes the Pac-Man Node.js application and deploys it to Amazon EKS Auto Mode using Terraform, Kubernetes, Amazon ECR, GitHub Actions, an AWS Network Load Balancer, and persistent Amazon EBS storage.

## Project Overview

The project implements the Pac-Man application as two Kubernetes workloads:

- Pac-Man Node.js application deployed with a Kubernetes Deployment.
- MongoDB deployed with a Kubernetes StatefulSet and persistent storage.

Infrastructure is provisioned with Terraform. Every push to the `main` branch triggers a GitHub Actions pipeline that builds a new Docker image, pushes it to Amazon ECR, and deploys it automatically to Amazon EKS.

Original application source: [font/pacman](https://github.com/font/pacman)

## Architecture

![Pac-Man Architecture](docs/pacman-architecture.png)

The editable draw.io file is available at [`docs/pacman-architecture.drawio`](docs/pacman-architecture.drawio).

### Application Traffic

```text
Internet
   |
AWS Network Load Balancer
   |
Pac-Man Kubernetes Service
   |
Pac-Man Deployment (2 Pods)
   |
MongoDB Service
   |
MongoDB StatefulSet
   |
PVC / PV
   |
Amazon EBS
```

### CI/CD Flow

```text
Developer Push
   |
GitHub Repository
   |
GitHub Actions
   |
Docker Build
   |
Amazon ECR
   |
Amazon EKS Deployment
   |
Kubernetes Rollout Verification
```

## Technologies

- AWS EKS Auto Mode
- Amazon ECR
- Amazon EBS
- AWS Network Load Balancer
- AWS IAM and GitHub OIDC
- Terraform
- Docker
- Kubernetes
- MongoDB
- GitHub Actions
- Node.js

## Repository Structure

```text
.
├── .github/
│   └── workflows/
│       └── deploy.yaml
├── docs/
│   ├── pacman-architecture.drawio
│   └── pacman-architecture.png
├── k8s/
│   ├── namespace.yaml
│   ├── storage-class.yaml
│   ├── mongo-service.yaml
│   ├── mongo-statefulset.yaml
│   ├── pacman-deployment.yaml
│   └── pacman-service.yaml
├── screenshots/
├── terraform/
│   ├── versions.tf
│   ├── vpc.tf
│   ├── eks.tf
│   ├── ecr.tf
│   ├── github-oidc.tf
│   ├── outputs.tf
│   └── .terraform.lock.hcl
├── Dockerfile
├── package.json
└── README.md
```

## Infrastructure

Terraform provisions:

- A dedicated VPC.
- Two public subnets for the internet-facing NLB.
- Two private subnets for EKS workloads.
- A single NAT Gateway.
- An Amazon EKS Auto Mode cluster.
- An Amazon ECR repository with image scanning.
- A GitHub OIDC provider and IAM role.
- An EKS access entry for GitHub Actions.

EKS Auto Mode manages compute capacity, node scaling, load balancing integration, and EBS storage integration.

## Kubernetes Resources

### Pac-Man

The Pac-Man application uses:

- A Deployment with two replicas.
- CPU and memory requests and limits.
- Readiness and liveness probes.
- A non-root security context.
- Environment variables for MongoDB connectivity.
- A LoadBalancer Service that provisions an AWS NLB.

### MongoDB

MongoDB uses:

- A StatefulSet for stable workload identity.
- A Kubernetes Service named `mongo`.
- A volume claim template.
- A dynamically provisioned Amazon EBS volume.
- An encrypted `gp3` StorageClass.
- Readiness and liveness probes.

## Environment Variables

```text
MONGO_SERVICE_HOST=mongo
MONGO_DATABASE=pacman
MY_MONGO_PORT=27017
MONGO_USE_SSL=false
MONGO_VALIDATE_SSL=false
MONGO_URL=mongodb://mongo:27017/pacman
```

## CI/CD Pipeline

The workflow runs automatically on every push to `main`.

Pipeline stages:

1. Check out the repository.
2. Authenticate to AWS using GitHub OIDC.
3. Log in to Amazon ECR.
4. Build the Docker image.
5. Tag the image with the Git commit SHA.
6. Push the image to ECR.
7. Configure access to the EKS cluster.
8. Apply the Kubernetes manifests.
9. Update the Pac-Man Deployment image.
10. Wait for the Kubernetes rollout to complete.
11. Display the deployed resources.

OIDC provides temporary AWS credentials, so long-lived AWS access keys are not stored in GitHub Secrets.

## Prerequisites

Install and configure:

- Git
- Docker Desktop
- AWS CLI
- Terraform
- kubectl
- An AWS account with the required permissions

Authenticate locally:

```bash
aws login
aws sts get-caller-identity
```

## Deployment

### 1. Clone the Repository

```bash
git clone https://github.com/michellebusiness/pacman-eks-cicd.git
cd pacman-eks-cicd
```

### 2. Provision AWS Infrastructure

```bash
cd terraform
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

### 3. Configure kubectl

```bash
aws eks update-kubeconfig --name pacman-eks-auto --region eu-central-1
kubectl get nodes
```

### 4. Deploy Kubernetes Resources Manually

The GitHub Actions workflow performs these steps automatically. They can also be executed manually:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/storage-class.yaml
kubectl apply -f k8s/mongo-service.yaml
kubectl apply -f k8s/mongo-statefulset.yaml
kubectl apply -f k8s/pacman-deployment.yaml
kubectl apply -f k8s/pacman-service.yaml
```

## Verification

```bash
kubectl get nodes
kubectl get pods -n pacman
kubectl get services -n pacman
kubectl get statefulset -n pacman
kubectl get pvc -n pacman
kubectl get pv
```

Get the application URL:

```bash
kubectl get service pacman -n pacman
```

Open the external NLB hostname using HTTP.

## Security

- GitHub Actions uses OIDC and temporary AWS credentials.
- IAM permissions are limited to the required ECR and EKS operations.
- EKS workloads run in private subnets.
- Pac-Man containers run as a non-root user.
- Linux capabilities are dropped from the application container.
- ECR image scanning is enabled.
- EBS volumes are encrypted.
- Kubernetes health probes monitor the workloads.

## Screenshots

### Running Application

![Pac-Man Application](screenshots/01-pacman-application.png)

### Successful GitHub Actions Pipeline

![GitHub Actions](screenshots/02-github-actions-success.png)

### Kubernetes Workloads

![Kubernetes Workloads](screenshots/04-kubernetes-workloads.png)

### Persistent Storage

![Persistent Storage](screenshots/05-persistent-storage.png)

Additional deployment evidence is available in the [`screenshots`](screenshots/) folder.

## Cleanup

AWS resources generate costs. Remove Kubernetes-managed AWS resources before destroying the Terraform infrastructure:

```bash
kubectl delete service pacman -n pacman
kubectl delete namespace pacman
```

Wait until the NLB and EBS volume are deleted, then run:

```bash
cd terraform
terraform destroy
```

## Result

The final solution provides:

- Infrastructure as Code with Terraform.
- Containerized Pac-Man application.
- Highly available application replicas.
- Automated CI/CD with GitHub Actions.
- Secure AWS authentication using OIDC.
- Public access using an AWS NLB.
- Stateful MongoDB storage using EBS.
- Automatic EKS Auto Mode compute scaling.