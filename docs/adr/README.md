# Architecture decision records

> Fictional company for training purposes. Designed for production, built by Marwan Badawy, deployed on demand for demonstration.
> Version 2 · Jira: KAN-34, KAN-5 · 2026-12-06

One record per service or major choice on the production design. Status "Proposed" means the record waits for Marwan's decision; once agreed, the status changes to "Accepted" and a line is added to the record's change history. IDs are never reused.

| ADR | Decision | Status |
| --- | --- | --- |
| [ADR-001](ADR-001-terraform-modules-with-per-profile-settings.md) | Terraform modules with per-profile settings | Proposed |
| [ADR-002](ADR-002-aws-region-eu-west-2-london.md) | AWS Region eu-west-2 (London) | Proposed |
| [ADR-003](ADR-003-amazon-cloudfront-for-the-public-website-entry.md) | Amazon CloudFront for the public website entry | Proposed |
| [ADR-004](ADR-004-aws-waf-on-the-public-entry.md) | AWS WAF on the public entry | Proposed |
| [ADR-005](ADR-005-application-load-balancer-for-the-admin-entry.md) | Application Load Balancer for the admin entry | Proposed |
| [ADR-006](ADR-006-amazon-cognito-for-member-and-staff-identity.md) | Amazon Cognito for member and staff identity | Proposed |
| [ADR-007](ADR-007-amazon-api-gateway-for-the-partner-api.md) | Amazon API Gateway for the partner API | Proposed |
| [ADR-008](ADR-008-amazon-ecs-on-aws-fargate-for-the-application-tier.md) | Amazon ECS on AWS Fargate for the application tier | Proposed |
| [ADR-009](ADR-009-python-with-fastapi-for-the-back-end-api.md) | Python with FastAPI for the back-end API | Proposed |
| [ADR-010](ADR-010-amazon-rds-for-postgresql-for-the-claims-database.md) | Amazon RDS for PostgreSQL for the claims database | Proposed |
| [ADR-011](ADR-011-amazon-s3-with-aws-kms-for-evidence-and-quarantine-stores.md) | Amazon S3 with AWS KMS for evidence and quarantine stores | Proposed |
| [ADR-012](ADR-012-malware-scanning-with-clamav-in-the-scan-worker.md) | Malware scanning with ClamAV in the scan worker | Proposed, needs Marwan's decision |
| [ADR-013](ADR-013-amazon-bedrock-for-the-chatbot-model.md) | Amazon Bedrock for the chatbot model | Proposed |
| [ADR-014](ADR-014-retrieval-store-for-policy-documents.md) | Retrieval store for policy documents | Proposed, needs Marwan's decision |
| [ADR-015](ADR-015-amazon-cloudwatch-logs-and-aws-cloudtrail-for-audit-logging.md) | Amazon CloudWatch Logs and AWS CloudTrail for audit logging | Proposed |
| [ADR-016](ADR-016-aws-secrets-manager-for-application-secrets.md) | AWS Secrets Manager for application secrets | Proposed |
| [ADR-017](ADR-017-aws-budgets-zero-spend-alarm.md) | AWS Budgets zero-spend alarm | Proposed |
| [ADR-018](ADR-018-aws-organizations-iam-identity-center-and-scps-production-design-only.md) | AWS Organizations, IAM Identity Center and SCPs (production design only) | Proposed |
| [ADR-019](ADR-019-guardduty-security-hub-and-aws-config-production-design-only.md) | GuardDuty, Security Hub and AWS Config (production design only) | Proposed |
| [ADR-020](ADR-020-github-actions-with-oidc-for-delivery.md) | GitHub Actions with OIDC for delivery | Proposed |
| [ADR-021](ADR-021-watchfloor-as-the-security-operations-console.md) | Watchfloor as the security operations console | Proposed |
| [ADR-022](ADR-022-github-pages-for-the-showcase-profile.md) | GitHub Pages for the showcase profile | Proposed |
| [ADR-023](ADR-023-docker-compose-for-the-local-profile.md) | Docker Compose for the local profile | Proposed |
| [ADR-024](ADR-024-uptime-monitoring-for-nfr-02.md) | Uptime monitoring for NFR-02 | Proposed |
| [ADR-025](ADR-025-amazon-bedrock-guardrails-for-the-ai-assistant.md) | Amazon Bedrock Guardrails for the AI assistant | Proposed |

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | ADR-001 to ADR-024 created (KAN-34) |
| 2 | 2026-12-06 | ADR-025 added for the AI assistant guardrails (KAN-5) |
