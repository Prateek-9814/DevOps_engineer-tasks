# DevOps Engineer Tasks

This repository (`prateek-9814/devops_engineer-tasks`) contains a collection of DevOps engineering tasks demonstrating Infrastructure as Code (IaC), containerization, CI/CD automation, and Kubernetes orchestration.

## Repository Structure

```text
.
├── .github/
│   └── workflows/
│       └── main.yml          # GitHub Actions CI/CD workflow
├── task-1/                   # Infrastructure as Code (Terraform)
│   ├── .gitignore
│   ├── README.md             # Task 1 specific documentation
│   ├── backend.tf            # Remote state backend configuration
│   ├── main.tf               # Primary infrastructure resources
│   ├── user_data.sh          # Instance bootstrap script
│   └── var.tf                # Input variables
├── task-3/                   # Kubernetes Orchestration & Scaling
│   ├── deploy.yaml           # Kubernetes Deployment manifest
│   ├── hpa.yaml              # Horizontal Pod Autoscaler configuration
│   └── ingress.yaml          # Ingress routing rules
├── Dockerfile                # Container image definition
├── README.md                 # Project documentation
├── app.py                    # Python application source
├── deployment.yaml           # Root Kubernetes deployment manifest
├── index.js                  # Node.js application source
├── package.json              # Node.js dependencies and scripts
├── package-lock.json         # Node.js dependency lockfile
└── requirements.txt          # Python dependencies
```

## Overview of Components

### 1. Application & Containerization (Root)

* **Application Code:** Includes both Python (`app.py`, `requirements.txt`) and Node.js (`index.js`, `package.json`) service files.
* **Docker:** The `Dockerfile` packages the application into a portable container image.
* **CI/CD:** `.github/workflows/main.yml` automates building, testing, and/or deploying the application via GitHub Actions.
* **Deployment:** `deployment.yaml` provides a base Kubernetes deployment manifest.

### 2. Task 1: Infrastructure as Code (Terraform)

Located in the `task-1/` directory, this task provisions cloud infrastructure using Terraform:

* `main.tf`: Defines the core cloud resources.
* `var.tf`: Declares configurable input variables.
* `backend.tf`: Configures the Terraform state backend.
* `user_data.sh`: Shell script executed upon instance initialization.

### 3. Task 3: Kubernetes Deployment & Autoscaling

Located in the `task-3/` directory, this task configures production-ready Kubernetes workloads:

* `deploy.yaml`: Defines the application Deployment and pod specifications.
* `hpa.yaml`: Configures a Horizontal Pod Autoscaler (HPA) to scale pods dynamically based on resource utilization.
* `ingress.yaml`: Manages external HTTP/HTTPS access to the services in the cluster.

---

## Prerequisites

Before running or deploying the components in this repository, ensure you have the following installed:

* [Git](https://git-scm.com/)
* [Docker](https://www.docker.com/)
* [Terraform](https://www.terraform.io/) (for Task 1)
* [kubectl](https://kubernetes.io/docs/tasks/tools/) and access to a Kubernetes cluster (for Task 3 & root deployment)
* [Python 3.x](https://www.python.org/) and/or [Node.js](https://nodejs.org/) (for local development)

---

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/prateek-9814/devops_engineer-tasks.git
cd devops_engineer-tasks
```

### Build and Run with Docker

```bash
# Build the Docker image
docker build -t devops-tasks-app:latest .

# Run the container
docker run -p 8000:8000 devops-tasks-app:latest
```

*(Note: Adjust the port mapping `-p` to match the port exposed in your `Dockerfile`.)*

### Provision Infrastructure (Task 1)

```bash
cd task-1

# Initialize Terraform working directory
terraform init

# Preview the execution plan
terraform plan

# Apply the infrastructure changes
terraform apply
```

### Deploy to Kubernetes (Task 3)

```bash
cd task-3

# Apply the Deployment, HPA, and Ingress manifests
kubectl apply -f deploy.yaml
kubectl apply -f hpa.yaml
kubectl apply -f ingress.yaml

# Verify the resources
kubectl get deployments,hpa,ingress
```

---

## CI/CD Pipeline

The repository uses GitHub Actions defined in `.github/workflows/main.yml`. Workflows are triggered automatically on repository events (such as pushes or pull requests) as configured in the YAML file. Check the **Actions** tab in GitHub to monitor pipeline runs and logs.