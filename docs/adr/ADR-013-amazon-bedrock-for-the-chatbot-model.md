# ADR-013: Amazon Bedrock for the chatbot model

| Field | Value |
| --- | --- |
| Status | Proposed (version 2) |
| Date | 2026-12-06 |
| Jira | KAN-34 |
| Related | F5, SR-05, DP-07 |

## Context

F5 needs an AI chatbot on Bedrock or Azure AI Foundry; decisions.md chose Bedrock.

## Decision

Call a Bedrock foundation model from the chatbot orchestrator. Production model chosen at build time; demo and local use the smallest suitable model (DP-07).

Research on 2026-12-06: AWS lists Amazon Nova Micro, Nova Lite and Nova Pro, and Titan Text Embeddings V2, as available in-region in eu-west-2 (London) without cross-region inference. Nova 2 Lite and the Anthropic Claude models checked were not available in-region there. Only in-region model IDs may be used (data residency, AS-07). Whether Amazon Bedrock Guardrails runs in-region in eu-west-2 is still to be confirmed at build time.

## Alternatives considered

- Azure AI Foundry: a second cloud account.
- A local model: behaves differently from production.

## Security

The orchestrator sends only the question and the member's own organisation's policy extracts, never claim data (SR-05). The model is called with an IAM role, never a stored key.

## Cost by profile

| Production | Demo | Showcase | Local |
| --- | --- | --- | --- |
| Estimated in Session 3. | Per-token charges, drawn from Free plan credits; supported on the Free plan. | Not used. | Real Bedrock, drawing on the demo account's credits. |

## Consequences

The chatbot behaves the same way in demo and local as in production.

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version |
| 2 | 2026-12-06 | In-region model research added; in-region model IDs only |
