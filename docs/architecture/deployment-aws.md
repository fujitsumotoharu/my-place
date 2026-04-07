flowchart TB
internet[Internet]

    route53[Route 53]
    cf[CloudFront]
    alb[ALB / Ingress]
    eks[EKS Cluster]

    webPod[Web Deployment<br/>Next.js]
    adminPod[Admin Deployment<br/>Angular]
    apiPod[API Deployment<br/>Go]

    rds[(RDS PostgreSQL)]
    s3[(S3)]
    ecr[ECR)]
    secrets[Secrets Manager]
    argo[Argo CD]

    internet --> route53
    route53 --> cf
    cf --> alb
    alb --> eks

    eks --> webPod
    eks --> adminPod
    eks --> apiPod

    apiPod --> rds
    apiPod --> s3
    apiPod --> secrets

    ecr --> eks
    argo --> eks
