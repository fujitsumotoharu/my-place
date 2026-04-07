flowchart TB
U1[一般ユーザー]
U2[管理者]

    DNS[Route 53]
    CDN[CloudFront]
    ALB[ALB / Ingress]
    EKS[EKS Cluster]

    WEB[Next Web]
    ADMIN[Angular Admin]
    API[Go API]

    DB[RDS PostgreSQL]
    S3[S3 Assets]
    ECR[ECR]
    SEC[Secrets Manager]
    SENTRY[Sentry]
    ARGO[Argo CD]

    U1 --> DNS
    U2 --> DNS
    DNS --> CDN
    CDN --> ALB
    ALB --> EKS

    EKS --> WEB
    EKS --> ADMIN
    EKS --> API

    API --> DB
    API --> S3
    API --> SEC

    WEB --> API
    ADMIN --> API

    ECR --> EKS
    ARGO --> EKS

    WEB --> SENTRY
    ADMIN --> SENTRY
    API --> SENTRY
