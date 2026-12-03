# CloudDB

### GitOps-Driven Self-Service Database Provisioning Platform on AWS

CloudDB is a Kubernetes-native Internal Developer Platform (IDP) designed to automate database provisioning and lifecycle management on AWS using declarative infrastructure and GitOps principles.

## Problem Statement

Traditional database provisioning requires developers to submit infrastructure requests to operations teams, resulting in manual effort, inconsistent configurations, operational dependencies and increased delivery time.

CloudDB aims to eliminate these bottlenecks by providing a standardized, secure and automated self-service database provisioning platform.

## Proposed Solution

CloudDB enables developers to request databases through REST APIs. The platform translates requests into declarative Kubernetes resource definitions, submits configuration changes through GitHub pull requests and provisions AWS database infrastructure through GitOps reconciliation.

## Architecture

Developer → FastAPI → GitHub Pull Request → Argo CD → Kubernetes → ACK → Amazon RDS/Amazon DynamoDB/...

Terraform manages foundational AWS infrastructure, while AWS Controllers for Kubernetes (ACK) manages supported database resources and their lifecycle.

## Technology Stack

- Cloud: Amazon Web Services
- Infrastructure as Code: Terraform
- Containerization: Docker
- Container Orchestration: Kubernetes, Amazon EKS, kind
- GitOps: Argo CD
- Infrastructure Controller: AWS Controllers for Kubernetes (ACK)
- Backend: Python, FastAPI
- CI/CD: GitHub Actions
- Security: IAM, EKS Pod Identity, AWS Secrets Manager, Kyverno
- Monitoring: Prometheus, Grafana, Amazon CloudWatch
- Database: Amazon RDS PostgreSQL and MySQL

## Planned Features

- Self-service database provisioning APIs
- Declarative infrastructure management
- Automated GitHub pull requests
- Continuous infrastructure reconciliation
- Database lifecycle management
- Infrastructure drift detection
- Policy-based provisioning
- Secure credential management
- Automated resource cleanup
- Monitoring and operational alerting

## Repository Architecture

CloudDB follows a two-repository architecture:

- `clouddb-platform`: Application source code, Terraform, tests and documentation.
- `clouddb-gitops`: Declarative deployment configuration and desired infrastructure state.

## Development Status

Current milestone: v0.1.0 — Project Foundation.

This project is under active development. Listed capabilities describe the planned architecture unless explicitly identified as implemented.

## Roadmap

- [ ] Project foundation and documentation
- [ ] Local Kubernetes environment
- [ ] Argo CD integration
- [ ] AWS infrastructure provisioning
- [ ] ACK integration
- [ ] PostgreSQL and MySQL provisioning
- [ ] Self-service REST API
- [ ] Security and governance
- [ ] Monitoring and lifecycle automation
- [ ] CI/CD and release engineering
- [ ] End-to-end testing

## License

Apache License 2.0
