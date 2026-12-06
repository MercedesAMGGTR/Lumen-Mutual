# ADR-020: GitHub Actions with OIDC for delivery

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | SR-08, DP-08 |

## Context

Session 4 builds pipelines; no long-lived AWS keys may be stored.

## Decision

Use GitHub Actions with OpenID Connect roles: demo deploys with Marwan's approval for each run; production runs `terraform plan` only.

## Alternatives considered

- Static access keys in GitHub secrets: long-lived credentials.

## Security

Short-lived credentials only; the pipeline runs gitleaks, tests and the SR-08 profile check.

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Plan only. | Free minutes for a public repository. | Publishes the showcase site. | Not used. |

## Consequences

No AWS keys exist outside AWS.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
