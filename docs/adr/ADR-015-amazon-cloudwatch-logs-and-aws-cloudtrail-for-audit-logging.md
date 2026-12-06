# ADR-015: Amazon CloudWatch Logs and AWS CloudTrail for audit logging

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | NFR-04, DP-04 |

## Context

NFR-04 requires JSON security events; Watchfloor reads them.

## Decision

Send application security events to CloudWatch Logs and record API activity with CloudTrail. Production copies both to the log archive account.

## Alternatives considered

- A self-hosted log store: more to run and secure.

## Security

Logging is on in every profile; only retention differs (DP-04). Watchfloor reads with a read-only role.

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Estimated in Session 3. | Small volumes, drawn from Free plan credits; one CloudTrail management-events trail. | Not used. | Local JSON log files. |

## Consequences

Watchfloor works the same way against demo and local.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
