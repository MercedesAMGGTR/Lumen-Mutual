# ADR-005: Application Load Balancer for the admin entry

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | HLD admin entry |

## Context

Staff reach the admin portal through a separate entry with SSO and an IP allow-list.

## Decision

Use a separate Application Load Balancer listener for the admin portal, with authentication and an IP allow-list.

## Alternatives considered

- Same entry as the public website: mixes staff and member traffic.

## Security

Admin entry is separate from the public entry and restricted by source IP and MFA.

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Estimated in Session 3. | Charged hourly, drawn from Free plan credits. | Not used. | Not used. |

## Consequences

One more hourly resource during the demo.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
