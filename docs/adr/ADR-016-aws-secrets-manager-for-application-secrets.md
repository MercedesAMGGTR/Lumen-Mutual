# ADR-016: AWS Secrets Manager for application secrets

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | ASVS V13 |

## Context

Database credentials and integration secrets must never be in code or Terraform variable files.

## Decision

Store secrets in Secrets Manager and read them at start-up through the task role.

## Alternatives considered

- SSM Parameter Store SecureString: also valid; one store is simpler.

## Security

Secrets never appear in code, tickets or logs; gitleaks blocks commits that contain them.

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Estimated in Session 3. | A handful of secrets, prorated, drawn from Free plan credits. | Not used. | `.env`, git-ignored. |

## Consequences

Rotation can be added later without code changes.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
