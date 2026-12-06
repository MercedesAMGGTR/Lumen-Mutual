# ADR-017: AWS Budgets zero-spend alarm

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | AS-09, docs/06 section 6 |

## Context

Running profiles must cost nothing out of pocket (AS-09).

## Decision

Create an AWS Budgets zero-spend budget that emails Marwan on the first cent of actual cost, plus the 4-hour `ExpiresAt` tag on demo resources.

## Alternatives considered

- Rely on memory to tear down: easy to forget.

## Security

Not a security control; protects against cost surprises.

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Budgets per account in the production design. | Created once in the demo account. | Not used. | Not used. |

## Consequences

Any unexpected charge is visible the same day.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
