# Git & GitHub — Classroom Labs

Concise theory, diagrams, quick commands and step-by-step workflows for Git and GitHub training.

| Session | Focus | Notes |
|---|---|---|
| **5 — Git Strategy & Git Internals** | Git objects, trunk-based development, GitFlow, PRs, branch protection, merge/rebase, tags, Git security | [Open Session 5](session-05-git-strategy.md) |
| **6 — GitHub** | GitHub overview, Actions, protection rules, security, Codespaces, webhooks, Projects, GitHub ↔ Azure DevOps | [Open Session 6](session-06-github.md) |

## Development Flow

```mermaid
flowchart LR
 A[Plan] --> B[Branch + Code]
 B --> C[Commit + Push]
 C --> D[Pull Request + Review]
 D --> E[CI + Security]
 E --> F[Merge + Release]
 F --> G[Deploy]
```

## Quick Start

```bash
git --version
gh --version
git clone https://github.com/atulkamble/GitGithub.git
cd GitGithub
```

**Teaching sequence:** Read Session 5 first, then Session 6. Each guide includes definitions, flow diagrams, basic commands and points to remember.

**Safety:** Run hands-on commands in a separate practice repository. Never commit real credentials or delete production resources.

## References

- [Git Book](https://git-scm.com/book/en/v2)
- [GitHub Docs](https://docs.github.com/)
- [GitHub CLI](https://cli.github.com/manual/)
- [Azure DevOps Docs](https://learn.microsoft.com/en-us/azure/devops/)
