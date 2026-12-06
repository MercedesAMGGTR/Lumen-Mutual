# ADR-010: Amazon RDS for PostgreSQL for the claims database

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | SR-01, DP-05 |

## Context

Claims, members, policies and decisions are relational and every row carries `org_id`.

## Decision

Use RDS for PostgreSQL with encryption at rest and TLS, and row-level checks on `org_id`.

## Alternatives considered

- DynamoDB: harder to enforce relational integrity and reporting.

## Security

Encrypted at rest and in transit in every profile; the app role has no DDL rights. Demo turns off deletion protection only (DP-05).

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Multi-AZ; estimated in Session 3. | Smallest class, single-AZ, drawn from Free plan credits; supported on the Free plan. | Not used. | PostgreSQL container (DP-10). |

## Consequences

Teardown removes the demo database; data is fake and re-seeded.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
