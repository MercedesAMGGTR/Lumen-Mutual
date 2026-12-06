# ADR-001: Terraform modules with per-profile settings

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | docs/06, SR-08, DP-08 |

## Context

Production, demo and the production plan must come from one design. The Build Room uses Terraform from Session 3.

## Decision

Define all AWS infrastructure in Terraform modules under `infra/modules/`. Each profile supplies only `infra/envs/<profile>/profile.tfvars`. Provider default tags apply the tags in docs/06 section 7.

## Alternatives considered

- AWS CloudFormation or CDK: AWS-only and not the course tool.
- Separate copies per environment: drift between profiles, against the rule.

## Security

Security settings live in modules, not in profile files, so a profile cannot switch them off (SR-08). State is stored in an encrypted S3 bucket with locking.

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Not run; plan only. | Terraform is free; resources are drawn from Free plan credits. | Not used. | Not used. |

## Consequences

Every change is reviewable as a diff and the demo can be created and destroyed with one command.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
