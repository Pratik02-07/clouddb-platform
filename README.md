# CloudDB — GitOps-Driven Database Provisioning Platform

CloudDB is a Kubernetes-native platform project for provisioning databases from version-controlled configuration. The local kind lab demonstrates Argo CD reconciliation using Nginx. Terraform defines a separate AWS environment for experimenting with the ACK RDS controller.

![argocd](docs/images/argocd.png)

## Why CloudDB

Manual database requests can leave configuration spread across tickets, scripts and cluster changes. CloudDB puts desired state in Git so teams can review configuration in pull requests, trace changes to commits and use Argo CD to reconcile approved changes.

## Implementation status

| Area                 | Status                                                                                                   |
| -------------------- | -------------------------------------------------------------------------------------------------------- |
| Local GitOps on kind | Seven documented Nginx checks passed, including sync, drift detection, self-healing and Git rollback.    |
| Local PostgreSQL     | Draft manifests exist. Stateful storage, database connectivity and data recovery still need validation.  |
| Local MySQL          | Planned after PostgreSQL validation.                                                                     |
| AWS infrastructure   | VPC, EKS, IAM, ECR and EKS Pod Identity were previously deployed. Cloud work is paused to control costs. |
| ACK RDS              | The controller previously authenticated on EKS. RDS provisioning remains blocked on KMS authorization.   |
| FastAPI              | Self-service requests and pull request creation are planned.                                             |

## Architecture

```mermaid
flowchart LR
    P["CloudDB-platform"] --> K["Local kind cluster"]
    G["CloudDB-gitops"] --> A["Argo CD"]
    A --> N["Nginx demo"]
    K --- N
    A -.-> D["Local PostgreSQL · pending validation"]
    P --> T["Terraform · AWS dev"]
    T --> E["VPC, EKS, IAM and ECR"]
    E --> R["ACK RDS controller"]
    R -.-> S["Amazon RDS · KMS authorization pending"]
    F["FastAPI · planned"] -.-> G
```

| Repository                                                      | Responsibility                                                                                                          |
| --------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **CloudDB-platform**                                            | kind configuration, Terraform, backend scaffolding, architecture decisions and validation evidence                      |
| [CloudDB-gitops](https://github.com/Pratik02-07/CloudDB-gitops) | Argo CD Applications and environment-specific Kubernetes manifests. Access is required to reproduce the connected demo. |

The local stack uses Docker, kind, Kubernetes, kubectl, Kustomize and Argo CD. The AWS stack uses Terraform, Amazon VPC, EKS, ECR, IAM, EKS Pod Identity and ACK RDS.

## Local quick start

Have Docker running and install kind and kubectl. For the connected demo, install Argo CD in the local cluster and configure its SSH access to the GitOps repository.

**PLATFORM TERMINAL — CloudDB-platform**
Working directory: the root of the platform checkout.

```bash
kind create cluster --name clouddb-lab --config kind/kind-config.yaml
kubectl --context kind-clouddb-lab get nodes
```

For an existing lab, start with the node check. Once Argo CD and the demo Application are configured, use the same terminal to verify the sync and running workload.

```bash
kubectl --context kind-clouddb-lab -n argocd get application clouddb-local-demo
kubectl --context kind-clouddb-lab -n clouddb-demo get deployment,pods,service
```

The Application should report **Synced** and **Healthy**. Before bootstrapping from a fresh GitOps checkout, verify the Application's source path against its configured Git revision. The current local checkout has the Nginx manifests under `environments/local/demo(nginx)`, while `bootstrap/local-demo.yaml` points to `environments/local/demo`. See the [local validation runbook](docs/runbooks/local-gitops-validation.md) for the tested workflow and observed output.

## Database provisioning workflow

The intended workflow starts with a reviewed change to the GitOps repository. After merge, Argo CD reconciles the database manifests into Kubernetes. The planned FastAPI layer will validate developer requests and open the pull request.

PostgreSQL is the first milestone. Validation will cover StatefulSet readiness, PVC binding, SQL connectivity and data persistence after Pod recreation. MySQL follows once PostgreSQL passes those checks.

## Validation and benchmarks

The [local validation runbook](docs/runbooks/local-gitops-validation.md) records **7 of 7 passing checks** for Nginx on December 4, 2026. It covers initial sync, an HTTP response, a Git-driven replica update, drift detection, self-healing, Pod replacement and a Git revert.

Database provisioning timings are pending. Once PostgreSQL works end to end, the benchmark will compare manual and GitOps provisioning over at least five comparable trials per method, with cold and warm starts reported separately. It will track time to database readiness, manual steps, success rate, recovery, drift remediation and Git rollback.

## AWS infrastructure and security

The AWS development design separates public, application and database subnets. Terraform defines the foundational infrastructure, including EKS networking, IAM, ECR and the Pod Identity association for ACK RDS. AWS deployment is optional for the local lab. See the [Terraform development environment](terraform/environments/dev) and [architecture decisions](docs/adr).

![AWS development architecture showing EKS, IAM, ECR, and public, private application and isolated database subnets](docs/images/aws_architecture.png)

The Terraform bootstrap defines an S3 backend with state locking and GitHub OIDC roles for AWS access. The diagram shows how locking serializes writes to shared state. See the [state backend](terraform/bootstrap/state-backend) and [GitHub OIDC setup](terraform/bootstrap/github-oidc).

![Terraform state locking sequence showing a second engineer waiting for the first to release the S3 lock](docs/images/terraform_state.png)

The local demo enables Argo CD self-healing and disables automatic pruning. The database design calls for internal services, Kubernetes Secret references and explicit approval for database deletion.

## Roadmap

1. Validate the PostgreSQL lifecycle on kind, then add and validate MySQL.
2. Record reproducible manual and GitOps provisioning benchmarks.
3. Add FastAPI request validation and GitHub pull request creation.
4. Resolve KMS authorization and validate the ACK RDS provisioning lifecycle when AWS work resumes.

## License

CloudDB-platform is licensed under the [Apache License 2.0](LICENSE).
