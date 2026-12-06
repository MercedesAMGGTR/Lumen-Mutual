# ADR-018: AWS Organizations, IAM Identity Center and SCPs (production design only)

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | DP-01, AWS accounts page |

## Context

Production separates workloads, logs and security tooling into accounts.

## Decision

Use an AWS Organization with management, log archive, security tooling and production accounts, IAM Identity Center for logins with MFA, and service control policies.

## Alternatives considered

- One account for everything: no blast-radius separation.

## Security

Guardrails stop anyone turning off logging or leaving approved regions. The demo does not use them (DP-01).

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Organizations itself has no charge; planned only. | Not used: joining ends the Free plan (DP-01). | Not used. | Not used. |

## Consequences

Demo relies on IAM least privilege and MFA instead of organisation guardrails.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
