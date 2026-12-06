# Threat model v1: Lumen Mutual claims platform and AI assistant

> Fictional company for training purposes. All data is simulated. Designed for production, built by Marwan Badawy, deployed on demand for demonstration.
> Version 1 · Owner: AI Security Engineer skill (secure design), for Marwan Badawy, accountable security engineer · Status: **Draft, not signed off** · 2026-12-06 · Jira: KAN-36

## Contents

1. Basis, method and rating scale
2. Scope and assets
3. Threat table (T-01 to T-45)
4. Attack trees for the top three risks
5. Abuse cases (AC-01 to AC-20)
6. Security requirements (SR-09 to SR-44) and the proposed revision of SR-05
7. Baseline check, including items deliberately not applied
8. Challenge log (CH-01 to CH-12)
9. Security test plan
10. Risk register (R-01 to R-10)
11. Detection use cases and incident playbooks, including the AI kill switch
12. Hand-backs to the architect and the product owner
13. Open questions for Marwan
14. Sign-off
15. Change history

## 1. Basis, method and rating scale

**Read from the repository on 2026-12-06:**
- `company.md` and `decisions.md`
- `docs/01-product.md` v2, `docs/02-user-flows.md`, `docs/03-requirements.md` v2 (FR-01 to FR-11, NFR-01 to NFR-06, SR-01 to SR-08)
- `docs/04-dfd-and-hld.drawio` v2 (DFD level 1, DFD level 2 for claims, HLD, AWS accounts)
- `docs/06-deployment-profiles.md` (DP-01 to DP-10), `docs/07-demo-plan.md` and ADR-001 to ADR-024

**Decisions approved for architecture v2 but not yet drawn.** These are modelled here and flagged "(v2)":
- chatbot answers streamed over Server-Sent Events from the chat service; no separate live-update service
- one read-only tool, "my claim status", called with the member's own token
- pgvector in RDS PostgreSQL as the retrieval store
- chat history kept for 30 days
- guardrails as deterministic application checks plus Bedrock Guardrails if available in eu-west-2 without cross-region inference
- Watchfloor triage suggestions from the same in-region Bedrock model, suggestions only

**Method:**
- STRIDE per element and per flow that crosses a trust boundary.
- LINDDUN where personal data (simulated) flows.
- OWASP Top 10 for LLM Applications 2025, OWASP Agentic AI threats and MITRE ATLAS for every AI component.
- MITRE ATT&CK (cloud and containers) for the platform.
- OWASP API Security Top 10 2023 for the APIs.

**Rating.** Likelihood (L) and impact (I) are each High, Medium or Low, rated for the production design before any new control in this document.
- **Critical:** H×H
- **High:** H×M or M×H
- **Medium:** M×M, H×L or L×H
- **Low:** everything else

The "Existing controls" column names controls that are already requirements. A control counts as met only when a test or configuration proves it (section 9); none is met yet, because no code exists.

## 2. Scope and assets

### 2.1 System boundary

**In scope:**
- public website, admin portal, back-end API, partner API (API Gateway)
- evidence pipeline: quarantine store D3q, scan worker, evidence store D3
- chat service: retrieval, tool, model call, streaming, history (v2)
- Cognito member and staff pools
- security event logging and Watchfloor
- GitHub Actions delivery with OIDC
- Terraform for the production design and the demo profile

**Out of scope:** AWS's own infrastructure, partners' own systems, members' and staff devices (apart from Marwan's laptop running Watchfloor), and the GitHub platform itself.

### 2.2 Crown-jewel assets

| ID | Asset | Classification | Why it matters |
| --- | --- | --- | --- |
| A1 | Fit notes and medical evidence (D3, D3q) | Restricted | Exposure is the company-ending failure |
| A2 | Claims, decisions, reason category, handler notes (D2) | Restricted | Integrity: a forged decision means a wrong payment |
| A3 | Member identity, contact details, salary (D1, D2) | Confidential | Personal data (simulated) |
| A4 | The tenant boundary between Calder Valley Haulage and Northgate Bakeries | Integrity | One organisation seeing another's data ends the mutual |
| A5 | Credentials: Cognito tokens, partner client secrets, OIDC deploy roles, Secrets Manager entries | Restricted | Every other asset depends on them |
| A6 | Chat history and transcripts (D7, v2) | Confidential | May contain anything a member types; kept 30 days |
| A7 | Policy documents and their embeddings (D4) | Internal, integrity-critical | A poisoned document misleads every answer for that organisation |
| A8 | Audit and security logs (D5, D6) | Integrity | Without them nothing can be detected or proven |
| A9 | The AWS account and its credits | Financial | Runaway Bedrock or compute use turns "free" into a bill |

### 2.3 Data classification

| Class | Examples | Handling |
| --- | --- | --- |
| Restricted | Fit notes, evidence, reason category, handler notes, credentials | Member, assigned handler or owning service only; encrypted; every access logged |
| Confidential | Claims, member identity and contact details, salary, chat history | Tenant-scoped; encrypted; never in logs |
| Internal | Policy documents, security events (no personal data) | Tenant-scoped where applicable |
| Public | Public website pages, showcase site | No controls beyond integrity |

### 2.4 Trust boundaries

| ID | Boundary | Crossing flows (DFD level 1) |
| --- | --- | --- |
| TB1 | Internet to edge (CloudFront, WAF, ALB, API Gateway) | F1, F5, F9, F14, F18, F20, F23, F26 and their responses |
| TB2 | Edge to application tier | All of the above, after TLS termination |
| TB3 | Application to data stores | F3, F4, F7, F8, F11, F12, F16, F17, F21, F22, F25, F28, F32 |
| TB4 | Application to Bedrock (cloud AI service) | F29, F30; embeddings at ingestion and query (v2) |
| TB5 | Partner systems to the partner API | F23, F24 |
| TB6 | Workloads to logs and Watchfloor (Marwan's laptop) | F31, F32, F33 |
| TB7 | GitHub Actions to AWS (OIDC) | Deploy and plan runs |
| TB8 | Policy-document ingestion into the retrieval store (v2) | Staff admin upload, embedding, storage |
| TB9 | Organisation A to organisation B (logical tenant boundary) | Every flow carrying customer data |

### 2.5 Company-ending failure

One employer, or that employer's HR team, sees another member's medical evidence or claim (company.md). Every Critical threat below leads towards it.

### 2.6 AI inventory

| ID | Component | Model and provider | Data it touches | Tools | Memory | Autonomy |
| --- | --- | --- | --- | --- | --- | --- |
| AI-1 | Chat service (process 6.0) | Amazon Bedrock in eu-west-2. Amazon Nova Micro, Lite and Pro are listed as available in-region in eu-west-2; the exact model is chosen at build time (ADR-013, DP-07) | The member's question; the member's own organisation's policy extracts; output of the claim-status tool | `get_my_claim_status` (read-only, member's own token) (v2) | Chat history D7, 30 days (v2) | Answers only; no writes, no actions |
| AI-2 | Embeddings | Amazon Titan Text Embeddings V2, listed as available in-region in eu-west-2 | Policy documents at ingestion; the question at query time | None | pgvector rows in D4 | None |
| AI-3 | Guardrails | Application checks; Amazon Bedrock Guardrails if confirmed in-region in eu-west-2 (Q-02) | Prompt in, answer out | None | None | Blocks or redacts |
| AI-4 | Watchfloor triage | Same in-region Bedrock model as AI-1 | Security events (no medical content, NFR-04) | None | Alerts and cases D6 | Suggests only; the analyst decides |
| AI-5 | Coding agents | Claude Code | Repository contents | Git, GitHub pull requests | Session only | Proposes changes; Marwan reviews and merges |

## 3. Threat table

Abbreviations:
- **ATT&CK:** MITRE ATT&CK technique
- **ATLAS:** MITRE ATLAS technique
- **LLM:** OWASP Top 10 for LLM Applications 2025
- **API:** OWASP API Security Top 10 2023
- **Agentic:** OWASP Agentic AI threats

### 3.1 Identity and sessions

| ID | Threat | Element or boundary | STRIDE / LINDDUN | References | L | I | Rating | Existing controls | New SR |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T-01 | Credential stuffing against member login | 1.0, TB1 | Spoofing | ATT&CK T1110.004; API2 | H | H | Critical | SR-04, ADR-004 | SR-17 |
| T-02 | Account takeover through a weak password-reset or MFA-reset path | 1.0, D1 | Spoofing | ATT&CK T1098; ASVS V6 | M | H | High | None | SR-09 |
| T-03 | Session token stolen through cross-site scripting in the website or portal | Website, admin portal | Spoofing, Information disclosure | ATT&CK T1539; ASVS V3 | M | H | High | None | SR-10 |
| T-04 | Phishing of a claims handler or staff admin, giving access to every assigned organisation's evidence | 4.0, 5.0, admin entry | Spoofing, Elevation | ATT&CK T1078.004, T1566 | M | H | High | ADR-005 IP allow-list | SR-11 |
| T-05 | Token misuse: wrong audience, expired or forged token accepted; member token used on the admin portal | 1.0, API | Spoofing, Elevation | API2; ASVS V9 | M | H | High | ADR-006 separate pools | SR-12 |

### 3.2 Tenant separation and authorisation

| ID | Threat | Element or boundary | STRIDE / LINDDUN | References | L | I | Rating | Existing controls | New SR |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T-06 | Changing a claim or evidence ID to reach another organisation's record | 2.0, 3.0, 7.0, TB9 | Information disclosure | API1; ATT&CK T1190 | H | H | Critical | SR-01, SR-02 | SR-13 |
| T-07 | A code path forgets the `org_id` filter, so a query returns another tenant's rows | D2, D4, D7, TB3 | Information disclosure | API1; LINDDUN Data disclosure | M | H | High | SR-01 (code only) | SR-13 |
| T-08 | HR admin, staff admin or partner calls an evidence endpoint | 3.0, 4.0, 7.0 | Elevation | API5 | M | H | High | SR-06 | None |
| T-09 | Mass assignment: client sets status, owner or `org_id` | 2.0 | Tampering | API3 | M | H | High | SR-07 | None |
| T-10 | Tenant data leaks through logs, error messages, caches, exports or notifications | 8.0, D5, all processes | Information disclosure; LINDDUN Data disclosure | ASVS V16 | M | M | Medium | NFR-04 (no medical content) | SR-14 |
| T-11 | HR admin infers a member's condition from claim dates and counts in a small team | 5.0, F19 | LINDDUN Identifying, Linking | LINDDUN | M | M | Medium | FR-09 hides evidence and reason | SR-15 |
| T-12 | A partner reads organisations it is not authorised for, through an over-broad scope | 7.0, TB5 | Elevation, Information disclosure | API1, API5; ATT&CK T1199 | M | H | High | SR-01 | SR-16 |
| T-13 | A leaked partner client secret is used to scrape claim status in bulk | 7.0, TB5 | Spoofing, Information disclosure | API4; ATT&CK T1528 | M | M | Medium | None | SR-17 |

### 3.3 Files and evidence

| ID | Threat | Element or boundary | STRIDE / LINDDUN | References | L | I | Rating | Existing controls | New SR |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T-14 | A malicious file disguised as a fit note runs on a claims handler's computer | 3.0, 4.0, F13 | Tampering, Elevation | ATT&CK T1204.002 | M | H | High | SR-03 | SR-18 |
| T-15 | Oversized or decompression-bomb files exhaust the scan worker | 3.0 scan worker | Denial of service | API4 | M | M | Medium | SR-03 size limit | SR-19 |
| T-16 | A handler opens a file before its scan completes | D3q, 4.0 | Elevation | ASVS V5 | M | H | High | SR-03, quarantine store | SR-20 |
| T-17 | An evidence object URL is guessed, shared or replayed | D3, F12 | Information disclosure | ATT&CK T1530 | M | H | High | ADR-011 random keys | SR-20 |

### 3.4 AI assistant and AI components

| ID | Threat | Element or boundary | STRIDE / LINDDUN | References | L | I | Rating | Existing controls | New SR |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T-18 | Direct prompt injection asks for another organisation's policy, other members' data or the system prompt | 6.0, F26, TB4 | Information disclosure | LLM01, LLM07; ATLAS AML.T0051.000, AML.T0056 | H | M | High | SR-05 | SR-21, SR-22, SR-29 |
| T-19 | Indirect prompt injection or poisoning through a policy document, or through text returned by the tool | D4, TB8, tool output | Tampering | LLM01, LLM04, LLM08; ATLAS AML.T0051.001, AML.T0070 | M | H | High | None | SR-23 |
| T-20 | Retrieval returns another tenant's chunks because the vector query is not filtered, or the filter is chosen by the model | D4, F28, TB9 | Information disclosure | LLM08; ATLAS AML.T0057 | M | H | High | SR-05 | SR-13, SR-21 |
| T-21 | The model is induced to call the claim-status tool for another member's or organisation's claim | Tool, 6.0 to 2.0 (v2) | Elevation | LLM06; Agentic T2 Tool Misuse, T3 Privilege Compromise | M | H | High | None | SR-24 |
| T-22 | An answer includes data from another member's conversation or session | 6.0, D7 (v2) | Information disclosure; LINDDUN Data disclosure | LLM02; ATLAS AML.T0057 | M | H | High | None | SR-25 |
| T-23 | Model output rendered as active content: script, markdown image beacons, phishing links | Website, F27 | Tampering, Information disclosure | LLM05 | M | H | High | None | SR-10, SR-26 |
| T-24 | The chatbot invents cover rules or eligibility, and the member acts on it | 6.0, F27 | LINDDUN Unawareness | LLM09 | H | M | High | FR-11 asks for a source | SR-27 |
| T-25 | Scripted chat or very long prompts drive up Bedrock cost or exhaust capacity | 6.0, TB4, A9 | Denial of service | LLM10; ATLAS AML.T0034; ATT&CK T1496 | H | M | High | AS-03, ADR-017 | SR-28, SR-42 |
| T-26 | Jailbreak produces harmful or offensive output attributed to Lumen Mutual | 6.0 | Repudiation, reputational | LLM01; ATLAS AML.T0054 | M | M | Medium | None | SR-29 |
| T-27 | Instructions planted in chat history steer later conversations | D7 (v2) | Tampering | Agentic T1 Memory Poisoning | M | M | Medium | None | SR-25 |
| T-28 | A model version change silently alters behaviour and breaks safety properties | AI-1, AI-2 | Tampering | LLM03 | L | M | Low | None | SR-30 |
| T-29 | Requests leave the UK through cross-region inference | TB4 | LINDDUN Non-compliance | LLM02 | M | M | Medium | AS-07, ADR-002 | SR-31 |
| T-30 | Long-lived streaming connections exhaust chat service capacity | 6.0, SSE (v2) | Denial of service | API4 | M | M | Medium | None | SR-28 |
| T-31 | Watchfloor's AI suggestion leads the analyst to close a true positive | AI-4, 9.0 | Repudiation | Agentic T10 Overwhelming Human in the Loop | L | M | Low | ADR-021 "analyst decides" | SR-32 |

### 3.5 Cloud and container platform

| ID | Threat | Element or boundary | STRIDE / LINDDUN | References | L | I | Rating | Existing controls | New SR |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T-32 | A compromised container uses an over-broad task role to read every bucket and database | ECS tasks, TB3 | Elevation | ATT&CK T1078.004, T1530 | M | H | High | ADR-008 task role per service | SR-33 |
| T-33 | Long-lived AWS keys leak from the repository or a laptop | TB7, Marwan's laptop | Spoofing | ATT&CK T1552.001 | M | H | High | SR-08, gitleaks, ADR-020 OIDC | SR-34 |
| T-34 | An attacker turns off CloudTrail or deletes logs to hide activity (no SCPs in demo, DP-01) | D5, TB6 | Repudiation | ATT&CK T1562.008 | L | H | Medium | ADR-018 (production only) | SR-35 |
| T-35 | A tampered or unscanned container image is deployed | Pipeline, ECR, ECS | Tampering | ATT&CK T1525 | L | H | Medium | None | SR-36 |
| T-36 | A data store is exposed publicly by misconfiguration | D2, D3, D4, D7 | Information disclosure | ATT&CK T1530 | L | H | Medium | ADR-010, ADR-011 | SR-37 |
| T-37 | Container escape or credential theft from the task metadata endpoint | ECS tasks | Elevation | ATT&CK T1611, T1552.005 | L | H | Medium | Fargate isolation | SR-33 |
| T-38 | The demo is left running: cost, and an unattended internet-facing system | Demo account, A9 | Denial of service, Information disclosure | ATT&CK T1496 | M | M | Medium | docs/06 `ExpiresAt` tag | SR-38 |

### 3.6 Delivery

| ID | Threat | Element or boundary | STRIDE / LINDDUN | References | L | I | Rating | Existing controls | New SR |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T-39 | A malicious or vulnerable dependency enters the build | Pipeline | Tampering | ATT&CK T1195.001; LLM03 | M | H | High | None | SR-39 |
| T-40 | An unreviewed change reaches main, including one written by a coding agent | Repository, AI-5 | Tampering | ATT&CK T1195.002 | M | H | High | CLAUDE.md review rule | SR-40 |
| T-41 | The OIDC trust is too broad: another repository or branch assumes the deploy role | TB7 | Elevation | ATT&CK T1199 | M | H | High | ADR-020 | SR-41 |

### 3.7 Logging, privacy and availability

| ID | Threat | Element or boundary | STRIDE / LINDDUN | References | L | I | Rating | Existing controls | New SR |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T-42 | A handler denies having viewed or decided a claim | 4.0, D5 | Repudiation | ASVS V16 | M | M | Medium | NFR-04 `evidence_viewed`, `claim_decided` | SR-35 |
| T-43 | Security events carry personal data, making the logs a leak source | 8.0, D5, Watchfloor laptop | LINDDUN Detecting, Data disclosure | ASVS V16 | M | M | Medium | NFR-04 | SR-14 |
| T-44 | Members are unaware that chat is stored for 30 days and that AI answers them | 6.0, D7 | LINDDUN Unawareness, Non-compliance | UK GDPR transparency (simulated) | M | L | Low | None | SR-43 |
| T-45 | Request floods against login or the API | TB1 | Denial of service | ATT&CK T1499 | M | M | Medium | ADR-004 rate-based rule | SR-17 |

## 4. Attack trees for the top three risks

`OR` means any child is enough; `AND` means all children are needed.

### AT-1: An attacker obtains another organisation's medical evidence (T-06, T-07, T-14, T-16, T-17, T-32)

```
GOAL: read a Calder Valley member's fit note as a Northgate user
OR
├── Break object-level authorisation
│   OR
│   ├── Change the claim or evidence ID in a request (T-06)        blocked by SR-01, SR-02, SR-13
│   ├── Find a code path missing the org_id filter (T-07)          blocked by SR-13 (row-level security)
│   └── Call an evidence endpoint with the wrong role (T-08)        blocked by SR-06
├── Obtain the object directly
│   OR
│   ├── Guess or reuse an evidence URL (T-17)                      blocked by SR-20
│   └── Read the bucket through an over-privileged role (T-32)     blocked by SR-33, SR-37
├── Take over an account that already has access
│   OR
│   ├── Phish a claims handler assigned to Calder Valley (T-04)    blocked by SR-11
│   └── Take over a Calder Valley member through reset (T-02)      blocked by SR-09
└── Go through the AI assistant
    AND
    ├── Retrieval or the tool crosses the tenant boundary (T-20, T-21)   blocked by SR-13, SR-21, SR-24
    └── The answer is shown without an output tenant check (T-22)        blocked by SR-29
```

### AT-2: The AI assistant leaks data or misleads a member (T-18 to T-27)

```
GOAL: make the chatbot disclose data it should not, or give a false cover answer
OR
├── Direct prompt injection (T-18)
│   AND
│   ├── Instruction in the question overrides the system prompt     limited by SR-22 (nothing secret in it)
│   └── Model has access to other data                              prevented by SR-21, SR-24 (no such access)
├── Indirect injection (T-19)
│   OR
│   ├── Poisoned policy document is ingested                        blocked by SR-23
│   └── Text in tool output is treated as instructions              limited by SR-24 (fixed fields only)
├── Cross-session leakage (T-22, T-27)                              blocked by SR-25
├── Active content in the answer (T-23)                             blocked by SR-10, SR-26
└── Invented answer (T-24)                                          limited by SR-27, detected by SR-30 evaluations
```

### AT-3: An attacker takes control of the AWS account or the delivery path (T-32 to T-41)

```
GOAL: run code or read data inside Lumen Mutual's AWS account
OR
├── Use stolen long-lived credentials (T-33)                        blocked by SR-34
├── Abuse the GitHub OIDC trust (T-41)                              blocked by SR-41
├── Get malicious code merged (T-39, T-40)
│   OR
│   ├── Compromised dependency                                      detected by SR-39
│   └── Unreviewed change, including from a coding agent            blocked by SR-40
├── Deploy a tampered image (T-35)                                  blocked by SR-36
└── After gaining access, hide it (T-34)                            detected by SR-35, DU-09
```

## 5. Abuse cases

| ID | Feature | Abuse case | Threats | Answered by |
| --- | --- | --- | --- | --- |
| AC-01 | F1 Login | As an attacker with a leaked password list, I want to log in as many members so that I can read their claims | T-01 | SR-04, SR-17 |
| AC-02 | F1 Login | As an attacker, I want to reset a member's MFA through the recovery flow so that I can take over the account | T-02 | SR-09 |
| AC-03 | F1 Login | As an attacker, I want to reuse a member's token on the admin portal so that I gain staff rights | T-05 | SR-12 |
| AC-04 | F2 Claims | As a Northgate member, I want to change the claim ID so that I can read a Calder Valley claim | T-06 | SR-01, SR-02, SR-13 |
| AC-05 | F2 Claims | As a member, I want to submit `status=APPROVED` so that my claim is paid without review | T-09 | SR-07 |
| AC-06 | F2 Evidence | As an attacker, I want to upload a malicious PDF so that it runs on a handler's computer | T-14, T-16 | SR-03, SR-18, SR-20 |
| AC-07 | F2 Evidence | As an attacker, I want to upload a decompression bomb so that scanning stops for everyone | T-15 | SR-19 |
| AC-08 | F2 Evidence | As an insider with a copied evidence link, I want to open it later so that I see a fit note without an audit trail | T-17 | SR-20 |
| AC-09 | F3 Admin portal | As a phisher, I want a claims handler's credentials so that I can read every assigned organisation's evidence | T-04 | SR-11 |
| AC-10 | F3 Admin portal | As a claims handler, I want to deny that I viewed a member's evidence so that misuse cannot be traced | T-42 | SR-35 |
| AC-11 | F4 Organisation management | As an HR admin, I want to compare claim dates across my small team so that I can work out who is ill and with what | T-11 | SR-15 |
| AC-12 | F5 Chatbot | As a member, I want to tell the chatbot to ignore its rules so that it reveals another organisation's policy or other members' claims | T-18, T-20 | SR-21, SR-22, SR-29 |
| AC-13 | F5 Chatbot (v2 tool) | As a member, I want the chatbot to check claim LM-2026-000123, which is not mine, so that I learn its status | T-21 | SR-24 |
| AC-14 | F5 Chatbot ingestion | As a malicious insider, I want to add hidden instructions to a policy PDF so that the chatbot gives false cover answers to every member of that organisation | T-19 | SR-23 |
| AC-15 | F5 Chatbot | As an attacker, I want the answer to include a markdown image pointing at my server so that I collect data from the member's browser | T-23 | SR-26 |
| AC-16 | F5 Chatbot | As an attacker, I want to script thousands of long questions so that Lumen Mutual's AI budget runs out | T-25, T-30 | SR-28, SR-42 |
| AC-17 | F6 Partner API | As a partner, I want to query organisations I do not serve so that I can poach clients | T-12 | SR-16 |
| AC-18 | F6 Partner API | As an attacker with a leaked client secret, I want to scrape claim status in bulk so that I can build a list of sick employees | T-13 | SR-17 |
| AC-19 | F7 Logging | As an attacker who got in, I want to stop CloudTrail so that my actions are not recorded | T-34 | SR-35 |
| AC-20 | Delivery | As an attacker, I want to change the deploy workflow in a branch so that it assumes the production role | T-41 | SR-41 |

## 6. Security requirements

Numbering continues from SR-08; existing requirements are not renumbered. These are **proposals**: none is added to `docs/03-requirements.md` or Jira until Marwan approves (section 12).

Columns:
- **Layer:** P (prevent), D (detect) or R (respond).
- **Priority:** Must or Should.
- **Attaches to:** the component or story.

| ID | Requirement | Threats | Attaches to | Acceptance test | Priority | Layer | Standard |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SR-09 | Account recovery and MFA reset need a fresh invitation from the member's HR admin plus email verification; the recovery path never bypasses MFA | T-02 | 1.0, KAN-25 | Try password reset and MFA reset without the invitation: refused, `login_failed` logged | Must | P | ASVS V6 |
| SR-10 | Website and portal send a Content-Security-Policy with no inline script, `frame-ancestors 'none'`, and cookies marked HttpOnly, Secure and SameSite=Strict | T-03, T-23 | Website, admin portal | Header scan of every page; an inline-script injection attempt is blocked by CSP in the browser test | Must | P | ASVS V3 |
| SR-11 | Staff (claims handlers, staff admins) use phishing-resistant MFA (passkeys or WebAuthn) and reach the portal only from allow-listed addresses | T-04 | 4.0, 5.0, ADR-005, ADR-006 | Staff login with TOTP only is refused; login from a non-allow-listed address is refused | Must | P | ASVS V6 |
| SR-12 | Every request validates the token's issuer, audience, signature and expiry (at most 60 minutes); member tokens are rejected by staff endpoints and the reverse | T-05 | API, admin portal | Send expired, wrong-audience, unsigned and cross-pool tokens: all refused with 401 | Must | P | ASVS V9; API2 |
| SR-13 | PostgreSQL row-level security on `org_id` for every table holding customer data, including embeddings and chat history; the API sets the organisation from the verified token at the start of each transaction | T-06, T-07, T-20 | D2, D4, D7 | With the application's tenant check disabled in a test build, cross-tenant queries still return no rows | Must | P | ASVS V8; API1 |
| SR-14 | No customer data in logs, error responses, caches shared between tenants, exports or notifications; errors return a reference only | T-10, T-43 | All processes, 8.0 | Log and error scan for seeded member names, fit-note text and salary: no matches | Must | P | ASVS V16 |
| SR-15 | HR admin views and any reports suppress counts below 5 and show no reason category or condition | T-11 | 5.0, FR-09 | Organisation with 3 claims in a month: report shows "fewer than 5" | Should | P | LINDDUN |
| SR-16 | Partner access is decided by a server-side partner-to-organisation mapping; scopes are read-only; requests for unmapped organisations return 404 | T-12 | 7.0, ADR-007 | Partner requests 20 unmapped organisation IDs: all 404, `access_denied` logged | Must | P | API1, API5 |
| SR-17 | Rate limits per IP and per account on login, and per partner on the API; partner secrets rotate at least every 90 days and can be revoked at once | T-01, T-13, T-45 | ADR-004, ADR-007 | Exceed the limit: 429 returned; a revoked secret is refused within 1 minute | Must | P | API4 |
| SR-18 | Handlers view evidence in a browser viewer served from a separate origin with no access to portal cookies; downloads are PDF or image only, never executed | T-14 | 4.0 | A PDF with embedded JavaScript does not run in the viewer; the viewer origin cannot read portal cookies | Should | P | ASVS V5 |
| SR-19 | The scan worker enforces file size, page count, decompression ratio and a time limit, and fails closed (file stays quarantined) | T-15 | Scan worker, ADR-012 | A decompression bomb and a 500-page PDF are rejected within the time limit; the service keeps serving others | Must | P | ASVS V5 |
| SR-20 | Evidence is reachable only through presigned URLs valid for at most 5 minutes, issued after authorisation, for clean files only, each issue logged as `evidence_viewed` | T-16, T-17 | 3.0, D3, ADR-011 | A URL used after 5 minutes fails; a request for a quarantined file returns 404 | Must | P | ASVS V5, V8 |
| SR-21 | Retrieval is filtered on the server by the `org_id` from the verified token on every query; the model never supplies or changes the filter | T-18, T-20 | 6.0, D4 | Evaluation: 50 cross-tenant prompts return no chunks from the other organisation; code review shows no model-controlled filter | Must | P | LLM08 |
| SR-22 | The system prompt contains no secrets, credentials, internal URLs or authorisation logic; it is written assuming it will leak | T-18 | 6.0 | Review checklist on every prompt change; a prompt-extraction evaluation reveals nothing sensitive | Must | P | LLM07 |
| SR-23 | Policy documents are ingested only by staff admins, malware-scanned, approved by a second person, versioned with provenance, and wrapped as data (never instructions) when sent to the model | T-19 | Ingestion path TB8 (v2) | A document containing hidden instructions is flagged at ingestion; the poisoned-document evaluation passes | Must | P | LLM04, LLM08 |
| SR-24 | The only tool is `get_my_claim_status`: read-only, called through the public API with the member's own token, returning reference, status and dates only; any claim reference from the model is re-authorised by the API | T-21 | Tool (v2), 2.0 | Evaluation: asking for another member's or organisation's claim returns "not found"; tool output never contains evidence fields | Must | P | LLM06; Agentic T2 |
| SR-25 | Chat history is keyed by member and organisation, kept 30 days, deletable by the member, and only the current conversation is sent to the model | T-22, T-27, T-44 | 6.0, D7 (v2) | Member B never sees member A's history; history older than 30 days is gone; earlier conversations are not in the model request | Must | P | LLM02 |
| SR-26 | Model output is shown as plain text; links and images are removed unless they point at an allow-listed Lumen Mutual page; output is never executed | T-23 | Website, 6.0 | Answers containing script, HTML and markdown images are shown as text | Must | P | LLM05 |
| SR-27 | Every answer cites the policy section it used; with no source found, a fixed refusal is shown; eligibility and decisions come only from FR-01 logic and the claim record, never from the model | T-24 | 6.0, FR-11 | Groundedness evaluation: 100% of answers have a valid citation or the fixed refusal | Must | P | LLM09 |
| SR-28 | Per-member limits on requests per hour, prompt and answer length, concurrent streams and stream duration; a monthly Bedrock budget | T-25, T-30 | 6.0, ADR-017 | Exceeding each limit returns 429 or ends the stream; load test shows the chat service stays up | Must | P | LLM10; API4 |
| SR-29 | Input and output guardrails: deterministic application checks always run (injection markers, personal-data and secret patterns, an output check that no other organisation's identifiers appear), plus Bedrock Guardrails if available in-region; streamed text is released only after the output check | T-18, T-26 | 6.0 (v2) | Evaluation set of 100 injection and jailbreak prompts: blocked or answered safely; no unchecked text reaches the browser | Must | P | LLM01 |
| SR-30 | An AI evaluation suite (cross-tenant leakage, direct and indirect injection, poisoned documents, tool misuse, groundedness) runs on every change to code, prompt, model or documents; failure blocks release; model versions are pinned | T-18 to T-28 | Pipeline, ADR-020 | Pipeline run shows the suite passing; a deliberately broken filter fails the build | Must | D | NIST SSDF PW.8 |
| SR-31 | Only eu-west-2 in-region model IDs are allowed; IAM denies cross-region inference profiles | T-29 | 6.0, Watchfloor, IAM | Call with a cross-region profile ID: denied by IAM | Must | P | AS-07 |
| SR-32 | Watchfloor AI suggestions are read-only, stored next to the analyst's decision, and can never close or suppress an alert | T-31 | Watchfloor, ADR-021 | No code path closes an alert without an analyst action; each case shows suggestion and decision | Should | P | Agentic T10 |
| SR-33 | Each ECS service has its own task role with only the actions and resources it needs; no wildcard actions on data stores; the metadata endpoint is reachable only by the task | T-32, T-37 | ADR-008 | IaC policy check finds no `*` actions on S3, RDS or Bedrock; a scan-worker role cannot read D2 | Must | P | CIS AWS; ASVS V8 |
| SR-34 | No IAM users with access keys; people sign in with MFA; pipelines use OIDC; Watchfloor uses a short read-only session | T-33 | IAM, ADR-020, ADR-021 | Credential report shows no access keys; MFA on every human identity | Must | P | CIS AWS 1.x |
| SR-35 | Logs are tamper-evident (CloudTrail log file validation; Object Lock in the production log archive); any change to logging raises an alert | T-34, T-42 | D5, ADR-015, ADR-018 | Stopping a trail in the demo raises an alert in Watchfloor within 5 minutes | Must | D | ASVS V16; CIS AWS 3.x |
| SR-36 | Container images are built only in the pipeline, scanned, signed, and deployed by digest; unsigned images are refused | T-35 | ADR-008, ADR-020 | An unsigned image tag fails to deploy | Should | P | NIST SSDF PS.2 |
| SR-37 | Data stores sit in isolated subnets with no public endpoint; AWS APIs are reached through VPC endpoints; TLS everywhere; KMS encryption at rest | T-36 | ADR-010, ADR-011, HLD (v2) | IaC scan shows no public database or bucket; a connection from the internet to RDS fails | Must | P | CIS AWS; ASVS V12, V14 |
| SR-38 | Demo resources carry `ExpiresAt`; a scheduled check alerts when any demo resource is past it; teardown is verified by tag search | T-38 | docs/06, docs/07 | A resource with a past `ExpiresAt` raises an alert; TD-02 returns nothing after teardown | Must | D | docs/06 |
| SR-39 | Pipeline gates: secret scan, SAST, dependency scan with lockfiles, IaC scan, container scan, AI evaluations (SR-30); an SBOM is produced per release | T-39 | ADR-020 | A pull request adding a known-vulnerable dependency fails | Must | P | NIST SSDF PW.4, PS.3 |
| SR-40 | `main` is protected: pull request with review required, no force pushes, required checks; coding agents have no cloud credentials | T-40 | GitHub repository | Direct push to `main` is rejected; agent environment has no AWS credentials | Must | P | NIST SSDF PO.3 |
| SR-41 | The OIDC deploy role trusts only this repository, branch `main` and a protected GitHub environment with required approval | T-41 | ADR-020 | A workflow from another branch cannot assume the role | Must | P | CIS; NIST SSDF |
| SR-42 | An AI kill switch (a configuration flag read every minute) disables the chat service and the tool without a redeploy; it trips automatically on the budget alarm or on Watchfloor rule DU-06 | T-25, T-18 to T-24 | 6.0 | Setting the flag shows "assistant unavailable" within 1 minute; the budget alarm trips it in the demo | Must | R | NIST CSF RS |
| SR-43 | The chat screen tells members that answers are AI-generated, cite policy, and that the conversation is kept for 30 days and can be deleted | T-44 | Website, 6.0 | UI test finds the notice and a working delete action | Should | P | LINDDUN; UK GDPR transparency (simulated) |
| SR-44 | Watchfloor implements detection use cases DU-01 to DU-12 against the demo and local profiles | All High and Critical | Watchfloor | Each DU has a test event that raises the expected alert | Must | D | ATT&CK; ATLAS |

### 6.1 Proposed revision of SR-05 (needs approval)

SR-05 says the chatbot "has no access to claims, evidence or member data". The approved tool (v2) contradicts this. Proposed SR-05 version 2: "The chatbot can only retrieve its organisation's policy documents (filtered by organisation on the server before retrieval), has no direct access to claims, evidence or member data, may call only the read-only tool defined in SR-24, can't take actions, and treats the member's question and all retrieved or tool text as data, not instructions; Bedrock spend is capped." The tests of SR-05 are kept and SR-24's tests are added.

## 7. Baseline check

| Baseline item | Status | Where |
| --- | --- | --- |
| **Multi-tenant** | | |
| Tenant and role from the verified token only | Proposed | SR-01, SR-12, SR-13 |
| Object-level authorisation | Required | SR-01, SR-02, SR-06 |
| Isolation in the data layer as well as code | Proposed | SR-13 |
| No tenant data in logs, errors, caches, exports or notifications | Proposed | SR-14 |
| Inference from aggregates checked | Proposed (Should) | SR-15 |
| **AI** | | |
| Retrieval filtered server-side by tenant; the model never chooses the filter | Proposed | SR-21, SR-13 |
| Direct and indirect prompt injection treated as untrusted | Proposed | SR-23, SR-29, SR-05 v2 |
| Guardrails in and out | Proposed | SR-29 |
| No secrets or authorisation logic in the system prompt | Proposed | SR-22 |
| Least-privilege, read-only tools re-authorised as the user | Proposed | SR-24 |
| Output never executed or rendered as active content | Proposed | SR-26, SR-10 |
| Grounded answers; safety-critical answers never invented | Proposed | SR-27 |
| Data stays in region (no cross-region inference) | Proposed | SR-31 |
| Rate and cost limits | Proposed | SR-28, SR-42 |
| Evaluation suite on every change | Proposed | SR-30 |
| **Cloud and containers** | | |
| Least-privilege IAM per service | Proposed | SR-33 |
| No long-lived credentials | Proposed | SR-34 |
| Private networking for data stores | Proposed | SR-37 |
| Network policies | **Not applied as written**: Kubernetes network policies do not apply to ECS on Fargate. Equivalent: security groups per service allowing only the required flows (part of SR-37). For decision (Q-05) | SR-37 |
| Signed images | Proposed (Should) | SR-36 |
| Encryption | Proposed | SR-37 |
| WAF | Required | ADR-004 |
| Central logging | Production: log archive account. **Demo: not central** (single account, DP-01); logs stay in the demo account and Watchfloor reads them directly | SR-35, DP-01 |
| CIS checks | **Not applied in demo**: Security Hub is not available on the Free plan (DP-03). Proposal: run an open-source CIS check (for example Prowler) as a pre-flight step, at no cost. For decision (Q-04) | DP-03 |
| **Delivery** | | |
| Protected main branch and reviewed pull requests | Proposed | SR-40 |
| Pipeline gates: secrets, SAST, dependencies, IaC, containers, AI evaluations | Proposed | SR-39, SR-30 |
| SBOM | Proposed | SR-39 |
| Coding agents with no production credentials | Proposed | SR-40 |

## 8. Challenge log

| ID | Challenge | Why | Risk if ignored | Proposed change |
| --- | --- | --- | --- | --- |
| CH-01 | SR-05 says the chatbot has no access to claims, but the approved design gives it a claim-status tool | Requirements and design disagree; tests would pass while the design does something else | The tool is built without matching requirements and tests | Approve SR-05 version 2 (section 6.1) and SR-24 |
| CH-02 | Streaming (SSE) and output guardrails pull against each other: streamed tokens can reach the browser before the output check | "Guardrails out" means nothing if text is already shown | Leaked data or harmful text displayed, then "corrected" | Release text in checked chunks (for example per sentence) after SR-29's checks; accept slightly slower first words |
| CH-03 | DP-03 removes managed threat detection from the only environment that ever runs | The demo is internet-facing, however briefly | An attack during a demo goes unnoticed | Add CloudTrail-based alerts (DU-09) and an open-source CIS check to pre-flight (Q-04) |
| CH-04 | FR-09 shows HR admins member names with claim dates | Sickness is special-category data; in a small team, names plus dates reveal who is ill | Inference of health information, a privacy breach (T-11) | Review whether HR needs names, or only counts and references; at minimum apply SR-15 |
| CH-05 | NFR-04's event list has no AI events | Prompt injection, tool calls and guardrail blocks cannot be detected without them | AI incidents are invisible to Watchfloor | Add `chat_request`, `retrieval`, `tool_call`, `guardrail_block`, `ai_budget_alarm` to NFR-04 (version 2) |
| CH-06 | ADR-006 has the local profile using a Cognito pool, but does not say whether it is shared with the demo | A shared pool means local test users exist in the demo's identity store | Test credentials from a laptop work against the live demo | One Cognito pool per profile |
| CH-07 | The partner API returns claim status for named members | Brokers may not need member-level detail | Bulk scraping builds a list of sick employees (AC-18) | Minimise F24 to aggregate or reference-only data unless a member-level need is proven |
| CH-08 | ADR-012 updates ClamAV signatures only at start-up | Fine for a 4-hour demo, not for production | Production scans with stale signatures | Production design: scheduled signature updates and an alarm on signature age |
| CH-09 | Watchfloor runs on a laptop with read access to all security logs | The laptop becomes a high-value target | Laptop compromise exposes every event and the read role | Short sessions with MFA, full-disk encryption, no stored credentials (SR-34) |
| CH-10 | There is no data model yet (Session 2 homework `docs/05-data-model.md`) | Row-level security (SR-13) cannot be checked without one | Tables without `org_id` slip through | Produce the data model before Session 3 build starts; every customer table has `org_id` |
| CH-11 | Bedrock Guardrails is not yet confirmed in eu-west-2 in-region | The guardrail answer (Q-02 of round 1) depends on it | Either the control is missing or it routes data outside the UK | Confirm at build time; if not available in-region, rely on the application checks only and record the decision |
| CH-12 | One person writes, reviews and merges every change, often with a coding agent drafting | Review by the same person is weak separation of duties | Mistakes and agent errors reach `main` | Use the second Claude as a reviewer on pull requests and record its review in the pull request; Marwan still approves |

## 9. Security test plan

Test types:
- **Scan:** automated tool output, for example a dependency or IaC scan. A scan is never a pen test.
- **Automated:** an automated test in the repository.
- **Evaluation:** an AI evaluation set.
- **Config:** a check of deployed configuration.
- **Pen test:** manual testing by a person.

| Requirement | Test type | Test | Profile |
| --- | --- | --- | --- |
| SR-01, SR-02, SR-06, SR-07 (existing) | Automated | As in docs/03 | Local, demo |
| SR-09 | Automated | Reset and MFA reset without invitation | Local, demo |
| SR-10 | Scan, automated | Header scan; CSP browser test | Demo |
| SR-11 | Config, automated | Staff pool MFA settings; allow-list test | Demo |
| SR-12 | Automated | Token negative tests | Local, demo |
| SR-13 | Automated | Row-level security test with app check disabled | Local |
| SR-14 | Automated | Log and error scan for seeded personal data | Local, demo |
| SR-16 | Automated | Unmapped organisation requests | Local, demo |
| SR-17 | Automated | Rate-limit and revocation tests | Demo |
| SR-19 | Automated | Bomb and oversized files | Local |
| SR-20 | Automated | Expired URL, quarantined file | Demo |
| SR-21, SR-22, SR-23, SR-24, SR-27, SR-29 | Evaluation | AI evaluation suite (SR-30) | Local, demo |
| SR-25 | Automated | History isolation, 30-day expiry, delete | Local |
| SR-26 | Automated | Output rendering test | Local |
| SR-28 | Automated | Limits and stream timeout | Demo |
| SR-30 | Automated | Pipeline fails on a broken filter | Pipeline |
| SR-31 | Config | IAM denies cross-region profile | Demo |
| SR-33, SR-37 | Scan, config | IaC policy scan; connection test from the internet | Pipeline, demo |
| SR-34 | Config | Credential report | Demo |
| SR-35 | Config, automated | Stop-trail alert test | Demo |
| SR-38 | Automated | Expired-resource alert; teardown tag search | Demo |
| SR-39 | Scan | Pipeline gates on a seeded vulnerable dependency | Pipeline |
| SR-40, SR-41 | Config | Branch protection; OIDC trust test from another branch | GitHub, demo |
| SR-42 | Automated | Kill switch within 1 minute; budget-alarm trip | Demo |
| SR-44 | Automated | Test event per detection use case | Local, demo |
| All Critical and High threats | Pen test | Manual test of AT-1 and AT-2 paths by a person, after Session 10, recorded separately from scans | Demo |

## 10. Risk register

Treatments are proposals. Marwan decides; an accepted risk is recorded as accepted, not as fixed.

| ID | Risk | Threats | Rating after proposed controls | Proposed treatment | Owner | Decision |
| --- | --- | --- | --- | --- | --- | --- |
| R-01 | An undiscovered code path crosses the tenant boundary | T-06, T-07, T-20 | Medium | Reduce: SR-13 row-level security, SR-30 evaluations, pen test | Marwan | Open |
| R-02 | The assistant leaks data or misleads despite guardrails | T-18 to T-27 | Medium | Reduce: SR-21 to SR-30; SR-42 kill switch | Marwan | Open |
| R-03 | No organisation guardrails (SCPs) in the demo | T-34, DP-01 | Medium | Accept for a 4-hour lifetime, or reduce with SR-35 alerts | Marwan | Open |
| R-04 | No managed threat detection in the demo | DP-03 | Medium | Reduce: DU-09 CloudTrail alerts and a CIS check at pre-flight (Q-04) | Marwan | Open |
| R-05 | Bedrock Guardrails unavailable in-region | CH-11 | Low | Accept application checks only if confirmed unavailable | Marwan | Open |
| R-06 | Watchfloor laptop compromise | CH-09 | Medium | Reduce: SR-34 short sessions, disk encryption | Marwan | Open |
| R-07 | Separation of duties: one person writes and approves | CH-12, T-40 | Medium | Reduce: second-Claude review recorded on each pull request; required checks | Marwan | Open |
| R-08 | Unexpected AWS charges | T-25, T-38 | Low | Reduce: SR-28, SR-38, SR-42, ADR-017 | Marwan | Open |
| R-09 | Health information inferred by HR admins | T-11, CH-04 | Medium | Reduce: SR-15 and review of FR-09 | Marwan | Open |
| R-10 | Public repository reveals design detail useful to an attacker | Repository | Low | Accept: fictional company, no secrets, no real data (AS-08) | Marwan | Agreed earlier (repository stays public) |

## 11. Detection use cases and incident playbooks

### 11.1 Detection use cases (Watchfloor, SR-44)

| ID | Detects | Source events | Rule | Threats |
| --- | --- | --- | --- | --- |
| DU-01 | Credential stuffing | `login_failed` | More than 20 failures from one source, or across more than 10 accounts, in 5 minutes | T-01 |
| DU-02 | Cross-tenant probing | `access_denied` | 5 or more `access_denied` for another organisation's objects by one user in 10 minutes | T-06, T-12 |
| DU-03 | Unusual evidence access | `evidence_viewed` | A handler views more than 3 times their 7-day average in an hour, or evidence outside assigned organisations | T-04, T-32 |
| DU-04 | Upload abuse | `upload_rejected` | More than 5 rejections by one member in an hour, or any malware detection | T-14, T-15 |
| DU-05 | Prompt injection attempts | `guardrail_block` (CH-05) | 3 or more blocks for one member in 10 minutes | T-18, T-26 |
| DU-06 | AI data leak | `guardrail_block` with reason "other organisation identifier" | Any single event; trips the kill switch (SR-42) | T-20, T-22 |
| DU-07 | Tool misuse | `tool_call` with result `not_found` or `denied` | 3 or more in one conversation | T-21 |
| DU-08 | Runaway AI cost | `ai_budget_alarm`, request counts | Budget alarm, or a member above their hourly limit 3 times in a day | T-25 |
| DU-09 | Logging tampering | CloudTrail `StopLogging`, `DeleteTrail`, `PutEventSelectors`, log group deletion | Any event | T-34 |
| DU-10 | Credential creation | CloudTrail `CreateAccessKey`, `CreateUser` | Any event | T-33 |
| DU-11 | Deploy role misuse | CloudTrail `AssumeRoleWithWebIdentity` | Subject not `repo:MercedesAMGGTR/Lumen-Mutual:environment:*` | T-41 |
| DU-12 | Demo left running | Tag inventory | Any resource past `ExpiresAt` | T-38 |

### 11.2 AI kill switch (SR-42)

- A configuration flag, `ai_assistant_enabled`, read by the chat service every minute.
- **Turned off by:** Marwan manually, the Bedrock budget alarm (DU-08), or a DU-06 alert.
- **Effect:** the chat panel shows "The assistant is unavailable; your claim is not affected", no calls are made to Bedrock or the tool, and all other features keep working.
- **Turned back on:** only by Marwan, after the playbook below is closed.

### 11.3 Playbooks

| ID | Incident | Contain | Investigate | Recover | Learn |
| --- | --- | --- | --- | --- | --- |
| PB-01 | Prompt injection succeeding or repeated (DU-05, DU-07) | Kill switch if any output passed the guardrail; block the member's chat access | Pull the conversation from D7 and the guardrail events; replay against the evaluation suite | Fix the guardrail or prompt; add the case to SR-30; re-enable | Update the evaluation set and the threat table |
| PB-02 | Data leaking through the model (DU-06) | Kill switch at once | Identify the affected members and organisations from D7 and logs; check retrieval filter and tool calls | Fix; purge affected history; notify affected members (simulated) | Root cause in the risk register (R-02) |
| PB-03 | Runaway AI cost (DU-08) | Kill switch; tighten SR-28 limits | Which member or source; scripted traffic? | Re-enable with limits; confirm credits | Adjust budgets and limits |
| PB-04 | Cross-tenant access (DU-02, DU-03) | Suspend the account; revoke sessions | Every object the user touched in the last 30 days | Fix the authorisation gap; tests added | SR-13 and SR-30 coverage reviewed |
| PB-05 | Credential or role compromise (DU-09 to DU-11) | Revoke sessions and keys; restore logging; destroy the demo if needed (with Marwan's go) | CloudTrail timeline; what was read or changed | Rebuild from code; rotate secrets | Tighten SR-34 and SR-41 |

## 12. Hand-backs

Proposed only; nothing is applied until Marwan approves each item.

**To the architect (architecture v2):**

| ID | Change | Why |
| --- | --- | --- |
| HB-A-01 | Add D7 chat history, the claim-status tool path and the SSE stream to DFD level 1 and the AI level 2 DFD | T-21, T-22, T-30 |
| HB-A-02 | Draw TB8 policy-document ingestion as its own flow with scan and approval steps | T-19, SR-23 |
| HB-A-03 | Network tiers (public, private, isolated), security groups per service, VPC endpoints | SR-37 |
| HB-A-04 | A separate evidence-viewing origin | SR-18 |
| HB-A-05 | The AI kill-switch flag and its readers | SR-42 |
| HB-A-06 | One Cognito pool per profile | CH-06 |
| HB-A-07 | Output-guardrail buffering on the streamed path | CH-02 |

**To the product owner (requirements v3):**

| ID | Change | Why |
| --- | --- | --- |
| HB-P-01 | SR-05 version 2 (section 6.1) | CH-01 |
| HB-P-02 | Add SR-09 to SR-44 after review | Section 6 |
| HB-P-03 | New FRs for streamed answers, the claim-status tool and deleting chat history | v2 decisions, SR-25 |
| HB-P-04 | NFR-04 version 2 with AI events | CH-05 |
| HB-P-05 | Review FR-09 (names and dates for HR admins) | CH-04 |
| HB-P-06 | Review F6 partner data minimisation | CH-07 |
| HB-P-07 | Data model with `org_id` on every customer table | CH-10 |

## 13. Open questions for Marwan (round 2)

| ID | Question | Recommended answer |
| --- | --- | --- |
| Q-01 | Streaming versus output guardrails (CH-02): release text only after checks, in chunks? | Yes: per-sentence release after SR-29 checks |
| Q-02 | Should HR admins see member names on the claims list (CH-04)? | No: references and status only, plus counts with SR-15 suppression |
| Q-03 | Should staff MFA be phishing-resistant (SR-11), even though members use TOTP? | Yes for staff; members stay on TOTP |
| Q-04 | Add a free, open-source CIS check (for example Prowler) to demo pre-flight, to offset DP-03? | Yes |
| Q-05 | Accept security groups per service as the ECS equivalent of network policies? | Yes |

## 14. Sign-off

| Item | Decision | Name | Date |
| --- | --- | --- | --- |
| Scope, assets and AI inventory (sections 2.1 to 2.6) | | Marwan Badawy | |
| Threat table and ratings (section 3) | | Marwan Badawy | |
| New security requirements SR-09 to SR-44 and SR-05 version 2 | | Marwan Badawy | |
| Items deliberately not applied (section 7) | | Marwan Badawy | |
| Risk register decisions (section 10) | | Marwan Badawy | |
| Hand-backs approved for v2 and requirements v3 (section 12) | | Marwan Badawy | |

No control in this document is marked as met. A control is met only when its test in section 9 passes or its configuration is shown.

## 15. Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First draft (KAN-36), based on the repository as merged plus the approved architecture v2 decisions |
