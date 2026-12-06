# Architecture overview

Proposed production topology (public documentation only):

Enterprise UI → authenticated API → shipment and dispatch services → PostgreSQL

Authenticated API → approved NVIDIA Nemotron inference endpoint → advisory responses for human review.

| Layer | AWS option | Azure option |
|---|---|---|
| Containers | ECS Fargate | Container Apps |
| Registry | ECR | ACR |
| Database | RDS PostgreSQL | PostgreSQL Flexible Server |
| Secrets | Secrets Manager | Key Vault |

Private deployments are scoped per organization. Customer-specific identity, networking, data integrations, security and load testing are required before production release. No implementation code is present here.
