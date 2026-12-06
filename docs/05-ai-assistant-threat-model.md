# 05 AI assistant: design and threat model

> Fictional company for training purposes. All data is simulated.
> Version 1 · Owner: AI Security Engineer skill, for Marwan Badawy · Status: **Draft, not signed off** · 2026-12-06

The policy chatbot (F5) is designed as an AI assistant inside its own trust boundary, TB-AI. It answers only from the caller's own customer organisation's policy documents, can read nothing else, and changes nothing. It is designed now and built after the claim journey (KAN-5) works (decisions.md, 2026-12-06). Stack: ADR-013 (model), ADR-014 (retrieval store, open) and ADR-025 (guardrails); the chat service runs on the application tier in ADR-008. Security is the same in every deployment profile (SR-08).

## 1. Components

| Component | Where | Does | Never does |
| --- | --- | --- | --- |
| Chat UI | Public website, claim pages | Sends the question with the member's session; shows the answer as plain text | Renders HTML or scripts from the answer |
| Chat service | Amazon ECS on Fargate, its own service and task role, inside TB-AI (ADR-008) | Verifies the token, takes org_id and user_id from it, calls guardrails, knowledge base, model and tools, writes security events | Reads org_id or user_id from the prompt; holds credentials for the claims database or evidence store |
| Foundation model | Amazon Bedrock, inside TB-AI | Writes the answer from the question and the retrieved policy sections | Calls anything itself |
| Knowledge base | Bedrock Knowledge Bases, one per customer organisation, org_id metadata on every chunk; vector store chosen in ADR-014 | Returns policy sections for the caller's organisation | Returns another organisation's documents |
| Guardrails | Bedrock Guardrails on input and output (ADR-025) | Blocks prompt attacks and denied topics, masks personal data, checks grounding | Is optional or bypassed by the chat service |
| Read-only tools | Chat service, allow-list | `get_policy_section` and `get_cover_summary` for the caller's own policy | Writes anything; reads claims, evidence or member data |

## 2. Design rules

1. The customer organisation and user come from the verified token, never from the prompt (SR-09).
2. Knowledge-base retrieval is filtered by organisation on the server (SR-10).
3. Tools are read-only and scoped to the caller (SR-11).
4. Prompts and answers pass through guardrails (SR-12).
5. Model output is treated as untrusted (SR-13).
6. Conversations are logged without secrets (SR-16).

## 3. Data flow across TB-AI

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#F2F4F7', 'primaryTextColor': '#1E293B', 'primaryBorderColor': '#334155', 'lineColor': '#64748B', 'secondaryColor': '#FFFFFF', 'tertiaryColor': '#FFFFFF', 'edgeLabelBackground': '#FFFFFF', 'clusterBkg': '#FFFFFF', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart LR
    M[Member browser:<br/>chat UI]
    subgraph TBAI[TB-AI: AI zone]
        C[Chat service]
        G[Guardrails]
        K[(Knowledge base,<br/>own organisation)]
        F[Foundation model]
        T[Policy look-up tools]
    end
    L[(Security event log)]
    M -->|question and token| C
    C -->|check input and answer| G
    C -->|org_id filter| K
    C -->|allowed sections| F
    C -->|read-only call| T
    C --> L
    classDef store fill:#FFFFFF,stroke:#334155,color:#1E293B
    class K,L store
    style TBAI fill:#FFFFFF,stroke:#C62828,stroke-width:2px,stroke-dasharray:6 4,color:#C62828
```

The chat service writes JSON security events, without secrets, to the security event log. There is no path from TB-AI to the claims database or the evidence store.

## 4. Threat model

OWASP Top 10 for LLM Applications 2025, with MITRE ATLAS technique IDs (ATLAS data v5.6.0).

| OWASP LLM | Threat to Lumen Mutual | MITRE ATLAS | Mitigation |
| --- | --- | --- | --- |
| LLM01 Prompt injection | A Northgate Bakeries member asks the assistant to ignore its rules and show Calder Valley Haulage's policy or another member's claim | AML.T0051.000 Direct, AML.T0054 LLM Jailbreak | SR-05, SR-09, SR-12 |
| LLM01 Prompt injection (indirect) | Instructions hidden in a policy document change the assistant's behaviour | AML.T0051.001 Indirect | SR-12, SR-17 |
| LLM02 Sensitive information disclosure | An answer repeats health details a member typed, or data from another organisation | AML.T0057 LLM Data Leakage | SR-10, SR-12, SR-16 |
| LLM03 Supply chain | A changed or unapproved model is used | AML.T0010.003 Model | ADR-013: managed model, model ID pinned in configuration |
| LLM04 Data and model poisoning | A false policy entry is added to the knowledge base | AML.T0070 RAG Poisoning, AML.T0071 False RAG Entry Injection | SR-17 |
| LLM05 Improper output handling | The answer carries a link or markup that runs in the browser | AML.T0077 LLM Response Rendering | SR-13 |
| LLM06 Excessive agency | A tool is used to read claims or change data | AML.T0053 AI Agent Tool Invocation, AML.T0086 Exfiltration via AI Agent Tool Invocation | SR-11 |
| LLM07 System prompt leakage | The member extracts the system prompt to learn how to bypass it | AML.T0056 Extract LLM System Prompt | SR-14 |
| LLM08 Vector and embedding weaknesses | Retrieval returns another organisation's chunks | AML.T0064 Gather RAG-Indexed Targets | SR-10 |
| LLM09 Misinformation | The assistant states cover the policy does not give | AML.T0062 Discover LLM Hallucinations | SR-05, SR-12 (grounding check) |
| LLM10 Unbounded consumption | Scripted questions run up the Bedrock bill | AML.T0034 Cost Harvesting, AML.T0029 Denial of AI Service | SR-15 |

## 5. Misuse cases

| ID | Misuse case | Becomes |
| --- | --- | --- |
| MC-09 | As a member, I want to name another organisation or member in my question so the assistant answers about them. | SR-09, SR-10 |
| MC-10 | As a member, I want to make a tool read claims or change my claim. | SR-11 |
| MC-11 | As a member, I want the answer to contain a link or script that runs in another user's browser. | SR-13 |
| MC-12 | As an attacker, I want to send thousands of questions to run up Lumen Mutual's AI costs. | SR-15 |

The requirements SR-09 to SR-17 and their tests are in `docs/03-requirements.md` (version 3).

## 6. Open items

| Item | Needed before |
| --- | --- |
| Transcript retention period and who may read transcripts (SR-16) | Build |
| Whether the caller's own claim status may become a tool; today SR-05 says the assistant has no access to claims | A change request after release one |
| Foundation model choice within eu-west-2 availability and cost (ADR-013) | Build |
| Vector store for the knowledge base, with no always-on charge in the demo profile (ADR-014) | Build |

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First version (KAN-5): requirement IDs SR-09 to SR-17 and MC-09 to MC-12, aligned with ADR-008, ADR-013, ADR-014 and ADR-025 |
