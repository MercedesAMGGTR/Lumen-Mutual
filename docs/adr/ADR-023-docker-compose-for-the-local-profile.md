# ADR-023: Docker Compose for the local profile

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | DP-10 |

## Context

The Build Room recommends Docker Compose for local work.

## Decision

Run the same container images locally with Docker Compose, a PostgreSQL container, an S3-compatible container and a local TLS proxy.

## Alternatives considered

- Running against the demo account all the time: cost and slower feedback.

## Security

Same application code and security settings; MFA and TLS stay on locally (SR-08).

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Not used. | Not used. | Not used. | Free. |

## Consequences

Infrastructure controls such as WAF are not exercised locally (DP-10).

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
