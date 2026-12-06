# ADR-014: Retrieval store for policy documents

| Field | Value |
| --- | --- |
| Status | Accepted (version 2) |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | SR-05 |

## Context

SR-05 needs retrieval partitioned by organisation. The HLD proposes Bedrock Knowledge Bases, which need a vector store, and some vector stores carry an always-on minimum charge.

## Decision

Option B, chosen by Marwan on 2026-12-06: store policy-document embeddings in pgvector in the existing RDS PostgreSQL database, with row-level security on `org_id`, and do retrieval in the chat service. Embeddings come from Titan Text Embeddings V2 in eu-west-2. No extra service and no always-on charge. The HLD was updated to match.

## Alternatives considered

- Option A: Knowledge Base on a vector store with no minimum charge.
- Option B: pgvector in the existing PostgreSQL database, with retrieval in the orchestrator (no extra service).

## Security

Whichever option is chosen, the organisation filter is applied on the server before retrieval (SR-01, SR-05).

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Estimated in Session 3. | Must be zero minimum charge. | Not used. | Same option as demo. |

## Consequences

A technology change to the HLD only if Marwan chooses option B.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
| 2 | 2026-12-06 | Accepted option B, pgvector in RDS PostgreSQL |
