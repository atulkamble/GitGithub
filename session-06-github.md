# Session 6 — GitHub Overview & Integrations

**Duration:** 2 hours | **Goal:** Use GitHub for code collaboration, CI/CD, security, projects and Azure DevOps.

> **Prerequisites:** Git, GitHub CLI (`gh`), GitHub login, and a sample repository. Replace `USERNAME`, work-item IDs and endpoint placeholders.

## 1. GitHub Overview
**Definition:** Cloud platform for hosting Git, collaborating and automating workflows.

```mermaid
flowchart TD
 G[GitHub] --> R[Repositories + PRs]
 G --> A[Actions]
 G --> S[Security]
 G --> C[Codespaces]
 G --> P[Projects + Issues]
 G --> W[Webhooks + Releases]
```

```bash
brew install gh
gh auth login
gh auth status
gh repo list
gh repo create github-lab --private --clone
cd github-lab
echo 'print("Hello GitHub")' > app.py
git add . && git commit -m "Initial app"
git push -u origin HEAD
```

**Remember:** Git = version control; GitHub = repository collaboration platform.

## 2. GitHub Actions
**Definition:** YAML-defined CI/CD automation triggered by repository events.

```mermaid
flowchart LR
 A[Push / PR] --> B[Workflow]
 B --> C[Runner]
 C --> D[Checkout]
 D --> E[Build + Test]
 E --> F[Result]
```

| Term | Meaning |
|---|---|
| Event | Push, PR or manual trigger |
| Workflow | YAML automation |
| Job | Group of steps |
| Runner | Execution machine |
| Action | Reusable step |
| Artifact | Build output |

Create **`.github/workflows/ci.yml`**:

```yaml
name: Python CI
on: [push, pull_request]
permissions:
  contents: read
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - run: python -m py_compile app.py
      - run: python app.py
```

```bash
mkdir -p .github/workflows
# Save the YAML above as .github/workflows/ci.yml
git add . && git commit -m "Add Python CI"
git push
gh workflow list
gh run list
gh run watch
```

**Remember:** Workflows live in `.github/workflows/`. Pin actions to full commit SHAs in production.

## 3. Branch Protection
**Definition:** GitHub rules that protect `main`.

```mermaid
flowchart LR
 A[Feature] --> B[PR]
 B --> C[CI pass]
 C --> D[Review]
 D --> E[Merge main]
```

**Set:** Repository → Settings → Rules → Rulesets; require PR, review, CI check and disable force-push/deletion.

```bash
gh pr list
gh pr checks
gh pr view
```

**Remember:** Required checks must first exist and run.

## 4. GitHub Security

| Feature | Function |
|---|---|
| Dependabot | Dependency alerts/updates |
| Secret scanning | Detect credentials |
| Push protection | Block supported secrets |
| Code scanning | Find code weaknesses |
| Actions secrets | Store sensitive workflow values |

Create **`.github/dependabot.yml`**:

```yaml
version: 2
updates:
  - package-ecosystem: pip
    directory: "/"
    schedule:
      interval: weekly
```

```bash
echo "requests" > requirements.txt
gh secret set APP_PASSWORD
gh secret list
```

**Remember:** Never log secrets. Features vary by plan/repository.

## 5. Codespaces
**Definition:** Cloud development environment with VS Code, terminal and dev container.

```mermaid
flowchart LR
 A[Browser / VS Code] --> B[Codespace VM]
 B --> C[Dev container]
 C --> D[GitHub repository]
```

```bash
gh codespace create --repo USERNAME/github-lab
gh codespace list
gh codespace ssh
gh codespace stop
gh codespace delete
```

**Remember:** Stop/delete unused Codespaces to control costs.

## 6. Webhooks
**Definition:** HTTPS notifications sent to an application when a GitHub event happens.

```mermaid
flowchart LR
 A[Git push] --> B[GitHub event]
 B -->|HTTP POST JSON| C[Webhook endpoint]
 C --> D[Jenkins / API]
 D --> E[Build / task]
```

**Configure:** Repository → Settings → Webhooks → Add webhook.

| Field | Example |
|---|---|
| Payload URL | `https://JENKINS_HOST/github-webhook/` |
| Content type | `application/json` |
| Event | Push |
| Secret | Shared signing secret |

```bash
gh api repos/USERNAME/github-lab/hooks
```

**Remember:** Use HTTPS and verify signatures; endpoint must be reachable.

## 7. GitHub Projects
**Definition:** Kanban/table/roadmap tool for issues and planning.

```mermaid
flowchart LR
 A[Todo] --> B[In Progress]
 B --> C[Review]
 C --> D[Done]
```

```bash
gh issue create --title "Create API" --body "Develop API"
gh issue list
gh auth refresh -s project
gh project create --owner @me --title "DevOps"
gh project list --owner @me
# Use the actual issue number:
gh issue close 1
```

**Remember:** Issue = task; Project = task tracking; PR = proposed code.

## 8. GitHub ↔ Azure DevOps
**Definition:** Use GitHub for source code with Azure Boards and Azure Pipelines.

```mermaid
flowchart TD
 A[Developer] --> B[GitHub repository]
 B --> C[Azure Boards - plan and trace]
 B --> D[Azure Pipelines - build and test]
 D --> E[Azure deployment]
```

| GitHub | Azure DevOps |
|---|---|
| Repositories | Azure Repos |
| Actions | Azure Pipelines |
| Projects / Issues | Boards / Work Items |

```bash
az login
az extension add --name azure-devops
az devops configure --defaults \
  organization=https://dev.azure.com/cloudnautic \
  project=project
az devops project list
az pipelines list
```

**Connect:** Azure DevOps → Project Settings → GitHub Connections.

```bash
# Replace 123 with an existing Azure Boards work item ID
git add .
git commit -m "Implement feature AB#123"
git push
```

Sample **`azure-pipelines.yml`**:

```yaml
trigger:
  - main
pool:
  vmImage: ubuntu-latest
steps:
  - task: UsePythonVersion@0
    inputs:
      versionSpec: '3.12'
  - script: |
      python -m py_compile app.py
      python app.py
    displayName: Test Python
```

**Remember:** GitHub stores code; Boards tracks work; Pipelines builds/deploys. Azure Pipelines must be connected to the GitHub repository.

## Overall Flow

```mermaid
flowchart LR
 A[Plan] --> B[Code]
 B --> C[PR + review]
 C --> D[CI + security]
 D --> E[Release]
 E --> F[Deploy]
 F --> G[Monitor]
```

**Key takeaway:** Plan → Code → Review → Build/Test → Secure → Release → Deploy.
