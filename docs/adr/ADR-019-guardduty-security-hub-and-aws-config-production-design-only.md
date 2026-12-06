# ADR-019: GuardDuty, Security Hub and AWS Config (production design only)

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | DP-03 |

## Context

Production needs managed threat detection and configuration history.

## Decision

Enable GuardDuty, Security Hub and Config in every production account, administered from the security tooling account.

## Alternatives considered

- Rely on Watchfloor alone: no managed threat intelligence.

## Security

Not available on the AWS Free plan, so the demo has none (DP-03); CloudTrail and app events still reach Watchfloor.

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Estimated in Session 3. | Not used (DP-03). | Not used. | Not used. |

## Consequences

Accepted monitoring gap in demo, recorded in DP-03.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
