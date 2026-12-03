# CloudDB — Engineering and Agent Instructions

## Project Objective

Build a secure, reliable, GitOps-driven self-service AWS database provisioning platform.

## Architecture

- Terraform manages foundational AWS infrastructure.
- Argo CD manages Git-to-Kubernetes synchronization.
- ACK manages supported AWS database resources.
- FastAPI generates and manages developer infrastructure requests.
- GitOps configuration is maintained in a separate repository.

## Mandatory Rules

1. Do not modify files, repositories or cloud resources without explicit user authorization.
2. Explain proposed changes before implementation.
3. Do not execute destructive commands without explicit approval.
4. Do not introduce new technologies without architectural justification.
5. Verify version compatibility using official documentation.
6. Never commit credentials, tokens, private keys or sensitive state files.
7. Preserve existing project conventions and resource ownership boundaries.
8. Do not provision paid AWS resources without explicit approval.

## Engineering Standards

- Use modular and maintainable code.
- Follow Python type-hinting and testing practices.
- Use Terraform formatting and validation.
- Pin dependencies and infrastructure tool versions.
- Use conventional commits and semantic versioning.
- Maintain Architecture Decision Records.
- Document operational procedures and known limitations.

## GitOps Standards

- Git is the desired-state source of truth.
- Infrastructure changes require reviewed configuration changes.
- Avoid manual changes to managed resources.
- Database deletion requires controlled approval.
- Never enable unrestricted automatic database pruning.

## Testing

- Local testing before AWS integration.
- Unit tests for application logic.
- Manifest validation before deployment.
- Integration tests for controller behavior.
- Document failed tests and unresolved limitations.

## Definition of Done

A task is complete when its implementation is reviewed, validated, documented and meets its acceptance criteria.
