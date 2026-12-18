# Flask App on AWS ECS with Terraform

A containerized Flask web application deployed to AWS ECS, with the full cloud infrastructure defined in Terraform and an automated build pipeline with container image security scanning.

## Architecture
- **Application:** Python Flask app (`app.py`) serving on port 80, packaged with Docker (`python:3.9-slim`)
- **Infrastructure (Terraform, `main.tf`):** AWS VPC in ca-central-1 with public/private subnets, internet gateway, NAT gateway, route tables, and security groups for the Application Load Balancer and ECS tasks
- **Compute:** Amazon ECS behind an Application Load Balancer
- **CI/CD (`buildspec.yml`):** AWS CodeBuild builds the Docker image, scans it with Trivy (build fails on HIGH/CRITICAL findings), pushes to Amazon ECR, and generates `imagedefinitions.json` for ECS deployment

## Tech Stack
Python · Flask · Docker · Terraform · AWS VPC / ALB / ECS / ECR · AWS CodeBuild · Trivy

## Key Files
| File | Purpose |
|---|---|
| `app.py` | Flask application |
| `Dockerfile` | Container image definition |
| `main.tf` | Terraform infrastructure (VPC, ALB, ECS) |
| `buildspec.yml` | CodeBuild pipeline with Trivy scan |

## Deploy
```bash
# Build and run locally
docker build -t flask-app .
docker run -p 80:80 flask-app

# Provision AWS infrastructure
terraform init
terraform plan
terraform apply
```
The CodeBuild pipeline handles image build, security scanning, ECR push, and ECS deployment on each build.

## Author
Julekha Khatoon — Cloud & IT Support, Oshawa, Canada
