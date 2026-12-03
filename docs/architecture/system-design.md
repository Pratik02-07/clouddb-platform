flowchart TD
    DEV[Developer] --> API[FastAPI]
    API --> PR[GitHub Pull Request]
    PR --> CHECK[Validation and Approval]
    CHECK --> GIT[GitOps Repository]
    GIT --> ARGO[Argo CD]

    subgraph EKS[Amazon EKS]
        ARGO --> POLICY[Kyverno Admission Policies]
        POLICY --> CR[Database Custom Resources]
        CR --> ACK[ACK RDS Controller]
    end

    ACK --> PG[Amazon RDS PostgreSQL]
    ACK --> MYSQL[Amazon RDS MySQL]

    TF[Terraform Foundation] --> EKS
    TF --> NET[VPC and Private Subnets]

    PG --- NET
    MYSQL --- NET

    ACK -. Status .-> CR
    CR -. Read-only Status .-> API

    PG --- SM[Secrets Manager]
    MYSQL --- SM

    PG --> CW[CloudWatch]
    MYSQL --> CW
