# ADR-0001: Kubernetes-Native Infrastructure Control Plane

## Status

Accepted

## Context

CloudDB requires an automated database provisioning mechanism that supports declarative configuration, infrastructure reconciliation, security policies and independent database lifecycle management.

Two primary architectural approaches were considered.

## Alternatives

### Option 1: AWS-Native Serverless Architecture

Use API Gateway, Lambda, Step Functions and Boto3 to provision and manage AWS database infrastructure.

Advantages:

- Lower infrastructure overhead.
- Simpler operational architecture.
- Native AWS service integration.

Disadvantages:

- Requires custom infrastructure reconciliation.
- Requires custom drift detection.
- Does not provide native Kubernetes GitOps reconciliation.

### Option 2: Kubernetes-Native GitOps Architecture

Use Amazon EKS, Argo CD and AWS Controllers for Kubernetes to manage database infrastructure declaratively.

Advantages:

- Declarative infrastructure management.
- Continuous reconciliation.
- Git-based desired state.
- Kubernetes-native policy enforcement.
- Extensible platform engineering architecture.

Disadvantages:

- Higher infrastructure cost.
- Increased operational complexity.
- Additional controller and Kubernetes lifecycle management.

## Decision

Adopt the Kubernetes-native GitOps architecture.

Terraform will manage foundational AWS infrastructure. Argo CD will synchronize desired configurations from Git, while ACK will reconcile supported AWS database resources.

## Consequences

- Git becomes the desired-state source of truth.
- Kubernetes becomes an infrastructure control plane.
- Local Kubernetes testing is required before AWS integration.
- Resource ownership boundaries must be enforced.
- AWS integration environments must be cost-controlled.
- Database deletion requires explicit safety mechanisms.
