# ADR-021: Watchfloor as the security operations console

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | NFR-04, DP-03 |

## Context

Lumen Mutual needs detection and triage of its security events (company.md).

## Decision

Run Watchfloor locally on Marwan's laptop; it reads security events through a read-only role and keeps alerts and cases locally.

## Alternatives considered

- A hosted SIEM: running cost.

## Security

Read-only access with MFA; the AI suggests and the analyst decides.

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Reads the log archive in the production design. | Reads the demo account directly. | A recorded triage can appear in the walkthrough. | Reads local log files. |

## Consequences

Detection works the same way against demo and local.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
