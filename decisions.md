# Decisions log

Every important decision, newest first. Colleagues read this before they work. Draft rows need sign-off from Marwan Badawy (AI Security Engineer).

| Date | Decision | Decided by | Why | Status |
| --- | --- | --- | --- | --- |
| 2026-12-06 | Core feature is **Submit and track a claim** (epic KAN, see docs/01-product.md) | Product owner skill, for Marwan to approve | It's the job the company exists for, it touches the most sensitive data (medical evidence), and it exercises the file upload, the roles and the organisation separation | Draft |
| 2026-12-06 | User stories go in Jira as Tasks labelled `user-story`, as project KAN has no Story issue type | AI agent | Adding an issue type is a project setting change; Marwan can add Story later and convert | Draft |
| 2026-12-06 | Repo stays **public** (educational use) | Marwan Badawy | Learning project; fake data only, no secrets, gitleaks pre-commit | Agreed |
| 2026-12-06 | Security framework: OWASP ASVS 5.0, plus OWASP Top 10 for LLM Applications (2025) for the chatbot | AI Security Engineer skill, for Marwan to approve | Required by Session 2; ASVS gives testable requirements per chapter | Draft |
| 2026-12-06 | Chatbot on AWS Bedrock (not Azure AI Foundry) | Product owner skill, for Marwan to approve | Matches the AWS-in-your-own-account path in the Build Room; spending limit to be set | Draft |
