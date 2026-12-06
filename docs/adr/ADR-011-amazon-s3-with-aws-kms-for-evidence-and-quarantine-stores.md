# ADR-011: Amazon S3 with AWS KMS for evidence and quarantine stores

| Field | Value |
| --- | --- |
| Status | Proposed |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | SR-03, SR-06 |

## Context

Fit notes and evidence are restricted data; uploads must be quarantined until scanned (SR-03).

## Decision

Use two private S3 buckets, quarantine and evidence, encrypted with a KMS key, with public access blocked and random object keys.

## Alternatives considered

- Database blobs: poor fit for files up to 10 MB.

## Security

Same encryption and bucket policies in every AWS profile; only the scanner can move files from quarantine to evidence.

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Estimated in Session 3. | A few megabytes of fake files plus the KMS key, prorated, drawn from Free plan credits. | Not used. | S3-compatible container through the same S3 API (DP-10). |

## Consequences

Evidence is never readable before a clean scan.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
