# ADR-024: Uptime monitoring for NFR-02

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | NFR-02, DP-02 |

## Context

NFR-02 sets 99.5% monthly availability for production.

## Decision

Production uses a synthetic check every 5 minutes against the claim journey, with an alarm. Demo does not measure availability (DP-02).

## Alternatives considered

- No synthetic check: NFR-02 cannot be proven.

## Security

The check logs in as a fake test member with MFA, like any user.

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Estimated in Session 3. | Not used (DP-02). | Not used. | Not used. |

## Consequences

Availability is a production promise, not a demo one.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
