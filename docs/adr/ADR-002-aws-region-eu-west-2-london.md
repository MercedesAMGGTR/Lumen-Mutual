# ADR-002: AWS Region eu-west-2 (London)

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | AS-07 |

## Context

Lumen Mutual is a UK insurer and AS-07 keeps data in a UK region.

## Decision

Deploy all regional resources in eu-west-2. Global services (CloudFront, IAM) are configured from there.

## Alternatives considered

- eu-west-1 (Ireland): wider service list, but data leaves the UK.

## Security

Service control policies deny other regions in the production design.

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Regional prices apply in the estimate. | Same region. | Not applicable. | Not applicable. |

## Consequences

Any service not offered in eu-west-2 needs a new ADR before use.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
