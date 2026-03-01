# Wakwetu Self-Healing Fabric (WAK-OPS-009)

## Strategic Objective
To engineer an autonomous, production-ready compute ecosystem that eliminates operational debt through serverless orchestration and self-remediating infrastructure.

## Architectural Architecture
The fabric is built on a **High-Availability (HA) VPC** backbone, utilizing **AWS ECS Fargate** to run containerized workloads without the burden of server management.

### Key Features
- **Self-Healing:** The ECS Service automatically replaces degraded nodes to maintain a desired state of 2 healthy tasks.
- **Traffic Orchestration:** An Application Load Balancer (ALB) handles global entry, managing health checks and traffic distribution across Availability Zones.
- **Immutable Supply Chain:** Proprietary Docker images are managed via a private Amazon ECR vault, ensuring zero configuration drift.
- **Security Group Isolation:** The compute tier is hardened; it accepts traffic exclusively from the ALB via calibrated security protocols.

## Tech Stack
- **Infrastructure as Code:** Terraform
- **Cloud:** Amazon Web Services (AWS)
- **Containerization:** Docker & ECS Fargate
- **Observability:** CloudWatch Logs

## Deployment
```hcl
terraform init
terraform apply -auto-approve
```

## Technical Documentation
Full project details, including the Strategic Charter and Closure Report, are available in the root directory.
