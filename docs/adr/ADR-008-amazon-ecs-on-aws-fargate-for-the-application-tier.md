# ADR-008: Amazon ECS on AWS Fargate for the application tier

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | HLD application tier, DP-02 |

## Context

The back-end API, website, admin portal and scan worker run as containers.

## Decision

Run each component as an ECS service on Fargate in private subnets.

## Alternatives considered

- EC2 instances: patching burden.
- AWS Lambda: harder to run the scanner and long requests.

## Security

Tasks run as non-root with a task role per service (least privilege). The same container images run in local Docker Compose.

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Estimated in Session 3. | One small task per service, charged per second, drawn from Free plan credits. | Not used. | Same images in Docker Compose (ADR-023). |

## Consequences

One image per component serves every profile.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
