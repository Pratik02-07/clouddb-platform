# Changelog

All notable changes to CloudDB will be documented in this file.

## — Local GitOps Foundation (2026-12-04)

### Added

- Local Kubernetes development environment using `kind` (`v0.33.0`, Kubernetes `v1.34.0`).
- Argo CD installation (`v2.13.2`, Helm chart `argo-cd-7.7.11`) in the `argocd` namespace.
- Secure GitOps repository authentication using a dedicated read-only SSH deploy key.
- Declarative demonstration workload (`nginx-demo`) using Kubernetes and Kustomize (`v5.8.1`).
- Automated GitOps synchronization and self-healing (`clouddb-local-demo`).
- Git-based configuration updates and rollback procedures.
- Local GitOps validation runbook (`docs/runbooks/local-gitops-validation.md`).

### Validated

- Initial GitOps application synchronization (`GT-001`).
- HTTP endpoint availability (`GT-002`).
- Git-based replica scaling (`GT-003`).
- Configuration drift detection (`GT-004`).
- Automated drift correction (`GT-005`).
- Kubernetes Pod failure recovery (`GT-006`).
- Git-based rollback (`GT-007`).

### Security

- Separated platform (`clouddb-platform`) and GitOps (`clouddb-gitops`) repository responsibilities.
- Restricted Argo CD repository access to read-only permissions.
- Disabled automatic pruning for the demonstration application.

### Known Limitations

- AWS infrastructure has not yet been provisioned.
- ACK controllers and database provisioning are not yet implemented.
- GitOps validation currently uses a local demonstration workload.

## — Project Foundation

### Added

- Project requirements and architecture documentation.
- Architecture Decision Records.
- Two-repository development strategy.
- Engineering standards and development guidelines.
