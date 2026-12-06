# 01 Product: what Lumen Mutual's app does

> Fictional company for training purposes. All data is simulated.
> Version 3 · Owner: Product owner skill, for Marwan Badawy (AI Security Engineer) · Status: **Draft, not signed off** · 2026-12-06

## 1. What the app does

Lumen Mutual's claims platform lets an insured employee (a member) claim income-protection pay when they're signed off sick, without paper forms. The member logs in to the public website, submits a claim with their fit note and evidence, tracks it to a decision, and can ask a chatbot what their policy covers. Their employer's HR admin manages who is covered and sees where claims stand, but never sees medical evidence. Lumen Mutual's claims handlers decide claims on a separate admin portal, and partners (brokers and benefits platforms) read policy and claim status through a public API. Each customer organisation's data is kept strictly apart from the other's.

## 2. Roles and permissions

| Role | Where | Can see | Can do | Can never do |
| --- | --- | --- | --- | --- |
| **Member** (employee of a customer organisation) | Public website | Their own policy summary, their own claims, their own uploaded documents, chatbot answers from their own organisation's policy documents | Submit a claim, upload evidence, add information when asked, withdraw a draft claim, ask the chatbot | See any other member's claim or document; see another organisation's data; change a claim after it's decided; change their own cover |
| **Customer HR admin** (staff of a customer organisation) | Public website | The list of their own organisation's members; each claim's status, dates and reference only | Add, update and deactivate members of their own organisation; confirm employment and salary when a claims handler asks | Open medical evidence, fit notes or claim notes; see another organisation's members or claims; submit a claim on a member's behalf; decide a claim |
| **Claims handler** (Lumen Mutual staff) | Admin portal | Claims and evidence for the organisations they're assigned to | Request more information, add internal notes, approve or reject a claim with a reason | Decide a claim they submitted or that belongs to someone they're linked to; see organisations they aren't assigned to; change a decision without a new audited decision; delete evidence |
| **Staff admin** (Lumen Mutual staff) | Admin portal | Organisations, staff accounts, assignments, audit log | Create customer organisations and their first HR admin; create staff accounts; assign handlers to organisations | Open medical evidence; decide claims; turn off audit logging; act without MFA |
| **Partner** (broker or benefits platform, API client) | Public API | Policy status and claim status (reference, state, dates) for the organisations they're authorised for | Read policy and claim status | Read evidence, notes or member contact details; write anything; read organisations they're not authorised for |
| **Chatbot** (AI actor on AWS Bedrock) | Behind the website, in its own trust zone TB-AI (docs/05) | The member's own organisation's policy documents only | Answer policy questions, point the member to the right page, call read-only policy look-up tools for the member's own policy | Read claims, evidence or any other member's data; take actions on a claim; answer from another organisation's documents |

## 3. Features

| ID | Feature | Who uses it | Scope | Jira epic |
| --- | --- | --- | --- | --- |
| F1 | Public website with login (email, password and MFA) | Members, HR admins | MVP | KAN-4 |
| F2 | **Submit and track a claim**, with evidence upload (**core feature**) | Members; claims handlers act on it in F3 | MVP | KAN-5 |
| F3 | Admin portal: claims queue, review and decision | Claims handlers | MVP | KAN-6 |
| F4 | Organisation and member management | Staff admins, HR admins | MVP | KAN-7 |
| F5 | AI assistant (policy chatbot) on Amazon Bedrock, in trust zone TB-AI; see docs/05, ADR-013, ADR-014 and ADR-025 | Members | MVP design; built after F2 | KAN-8 |
| F6 | Partner API (read-only policy and claim status) | Partners | MVP | KAN-9 |
| F7 | Security event logging (JSON): login succeeded, login failed, access denied, plus claim and evidence events | Lumen Mutual security (Marwan) | MVP | KAN-10 |
| F8 | Email and SMS notifications on claim status | Members | Later | – |
| F9 | Claim payments and bank detail changes | Members, finance staff | Later (no real payments in the Build Room) | – |
| F10 | Return-to-work plans and phased return | Members, HR admins, handlers | Later | – |
| F11 | Member self-registration without an HR invite | Members | Out of scope | – |
| F12 | Real medical records integration (GP or NHS systems) | – | Out of scope | – |

**Core feature:** F2, Submit and track a claim. It's what the company exists for, it carries the most sensitive data (medical evidence), and it exercises the upload, the roles and the organisation separation.

### Build Room spec check

| Spec item | Covered by |
| --- | --- |
| Public website with login | F1 |
| Separate admin portal for staff | F3, F4 |
| At least three roles | Member, HR admin, claims handler, staff admin, partner |
| Two customer organisations whose data never mix | Calder Valley Haulage, Northgate Bakeries; SR-01 in docs/03-requirements.md |
| Structured and unstructured data | Claims, members, policies (structured); fit notes, evidence, notes, policy PDFs, chat transcripts (unstructured) |
| File upload | F2 evidence upload |
| AI chatbot on Azure AI Foundry or AWS Bedrock | F5 on AWS Bedrock, with a spending limit |
| Public API for partners | F6 |
| Security events logged as JSON | F7 |

## 4. Assumptions and constraints

| ID | Assumption or constraint | Status |
| --- | --- | --- |
| AS-01 | Fake data only: fictional organisations, members and medical evidence; no real personal or medical data, ever | Agreed (Build Room rule) |
| AS-02 | Built and run from Marwan's own accounts only (GitHub, Atlassian, AWS) | Agreed (Build Room rule) |
| AS-03 | AWS budget alarm at £20 a month and a Bedrock spending limit before the chatbot goes live | Draft |
| AS-04 | Members are invited by their HR admin; there's no open sign-up | Draft |
| AS-05 | A claim can be submitted from 4 weeks into sickness absence (the "deferred period") | Draft |
| AS-06 | Accepted evidence files: PDF, JPEG, PNG, up to 10 MB each, up to 5 per claim | Draft |
| AS-07 | UK-only service; data stays in an AWS UK region (eu-west-2) | Draft |
| AS-08 | Repo is public for learning; no secrets and no real data in it | Agreed |
| AS-09 | Designed for production, deployed on demand: production is designed and documented but not run; demo, showcase and local profiles must cost nothing out of pocket (docs/06-deployment-profiles.md) | Agreed |
| AS-10 | The demo profile runs in Marwan's existing AWS account, on the AWS Free plan or within Free Tier credits; it is not created until the pre-flight check confirms this | Agreed |

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 1 | 2026-12-06 | First draft |
| 2 | 2026-12-06 | Added AS-09 and AS-10 for deployment profiles (KAN-31). No existing rows changed |
| 3 | 2026-12-06 | Chatbot role and F5 describe the AI assistant in its own trust zone TB-AI (docs/05), designed now and built after F2; heading style (KAN-5). No IDs changed |
