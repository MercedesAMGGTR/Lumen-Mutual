# Lumen Mutual: agent context

Read this every session, before doing anything.

- **Company:** read `company.md` first. Lumen Mutual is a fictional mutual insurer in London. Customers: Calder Valley Haulage and Northgate Bakeries (fictional), whose data must never mix.
- **Jira:** project key `KAN` on lumenmutuals.atlassian.net. The project has no Story type: user stories are Tasks labelled `user-story`; security requirements are Tasks labelled `security`.
- **Confluence:** not set up yet. When it is, the space will be called "Lumen Mutual".
- **Security framework:** OWASP ASVS 5.0, plus the OWASP Top 10 for LLM Applications (2025) for anything the chatbot does.
- **Requirements** live in `docs/03-requirements.md`. Product scope is in `docs/01-product.md`, flows in `docs/02-user-flows.md`.
- **Decisions** go in `decisions.md`, newest first. Architecture decision records are in `docs/adr/`.
- **Security:** the threat model is in `docs/security/`. Its proposed requirements (SR-09 onwards) apply only once Marwan has approved them and they are in `docs/03-requirements.md`.
- **Demos:** follow `docs/07-demo-plan.md`.
- **AI team:** role skills are in `.claude/skills/`. The AI Security Engineer skill is always on.

## Rules

- **Design for production, deploy on demand.** Diagrams, decisions and code describe the full production system. Profiles (production, demo, showcase, local) differ only by configuration such as `infra/envs/<profile>/profile.tfvars`, using the same modules. See `docs/06-deployment-profiles.md`.
- **Security never differs between profiles** (SR-08): authentication and MFA, authorisation, customer separation, encryption, audit logging, least privilege and secrets handling are identical everywhere. Never write code or infrastructure that changes a security control based on `DEPLOY_PROFILE`.
- **Never deploy or delete cloud resources without Marwan's go for that specific run.** Plans and dry runs are fine; `apply` and `destroy` need an explicit yes each time.
- **Running profiles must cost nothing out of pocket.** Check the cost section of `docs/06-deployment-profiles.md` before adding any service.
- **No code without a linked Jira story.** A story is ready to build only when it has the `ready-to-build` label, and that label goes on only once its security requirements are linked.
- Every commit message starts with a Jira key, e.g. `KAN-4 docs: ...`, followed by `feat:`, `fix:`, `sec:`, `docs:` or `chore:`.
- Show the user the diff before every commit. Never commit or push without their review.
- Fake data only. Never real people, customers, employers or medical details.
- Never put secrets, keys or passwords in any file, ticket, diagram or commit. Use `.env` (git-ignored) and keep `.env.example` free of real values. gitleaks runs as a pre-commit hook: never bypass it with `--no-verify`.
- British English throughout.
