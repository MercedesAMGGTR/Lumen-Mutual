# Decisions log

Every important decision, newest first. Colleagues read this before they work. Draft rows need sign-off from Marwan Badawy (AI Security Engineer).

| Date | Decision | Decided by | Why | Status |
| --- | --- | --- | --- | --- |
| 2026-12-06 | AWS accounts for deployment profiles: the AWS Organization (management, log archive, security tooling, production) is the production design and is planned only; the demo profile runs in Marwan's existing single account, outside the organisation (DP-01, DP-08) | Marwan Badawy | Joining an organisation ends the AWS Free plan; running profiles must cost nothing out of pocket | Agreed |
| 2026-12-06 | Design for production, deploy on demand: one architecture and one codebase; profiles production (designed, not run), demo, showcase and local differ only by configuration; security never differs (SR-08); demo is Session 3's staging, production is shown with terraform plan only; local uses the real Bedrock chatbot | Marwan Badawy | Professional, production-grade design at no running cost | Agreed |
| 2026-12-06 | AWS accounts: start with one account (Session 3 core), grow into an AWS Organization with Management, Log Archive, Security Tooling, Non-production and Production accounts (see "AWS accounts (proposed)" in docs/04-dfd-and-hld.drawio) | AI Security Engineer skill, for Marwan to decide | Separates blast radius between production and everything else, keeps logs where workloads can't delete them, and gives Watchfloor one read-only place to pull from | Superseded by the deployment-profiles AWS accounts row above |
| 2026-12-06 | Core feature is **Submit and track a claim** (epic KAN, see docs/01-product.md) | Product owner skill, for Marwan to approve | It's the job the company exists for, it touches the most sensitive data (medical evidence), and it exercises the file upload, the roles and the organisation separation | Draft |
| 2026-12-06 | User stories go in Jira as Tasks labelled `user-story`, as project KAN has no Story issue type | AI agent | Adding an issue type is a project setting change; Marwan can add Story later and convert | Draft |
| 2026-12-06 | Repo stays **public** (educational use) | Marwan Badawy | Learning project; fake data only, no secrets, gitleaks pre-commit | Agreed |
| 2026-12-06 | Security framework: OWASP ASVS 5.0, plus OWASP Top 10 for LLM Applications (2025) for the chatbot | AI Security Engineer skill, for Marwan to approve | Required by Session 2; ASVS gives testable requirements per chapter | Draft |
| 2026-12-06 | Chatbot on AWS Bedrock (not Azure AI Foundry) | Product owner skill, for Marwan to approve | Matches the AWS-in-your-own-account path in the Build Room; spending limit to be set | Draft |
