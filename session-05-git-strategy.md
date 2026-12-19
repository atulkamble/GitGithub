# Session 5 — Git Strategy & Git Internals

**Duration:** 2 hours | **Goal:** Understand Git objects, branching, reviews, protection and releases.

> **Lab setup:** Git installed; work in a fresh training directory. Commands in individual sections demonstrate alternatives; do not blindly run every branch workflow together.

## 1. Git Internals
**Definition:** Git tracks snapshots of files using objects and commits.

```mermaid
flowchart LR
 A[Working directory] -->|git add| B[Staging area]
 B -->|git commit| C[Local repository]
 C -->|git push| D[GitHub remote]
 D -->|git fetch / pull| C
```

| Term | Remember |
|---|---|
| Blob | File content |
| Tree | Files and directory structure |
| Commit | Snapshot, parent and metadata |
| HEAD | Current checkout |
| Branch | Movable commit reference |
| Tag | Named version |
| .git | Git database and metadata |

```bash
mkdir git-lab && cd git-lab
git init -b main
echo "Hello Git" > app.txt
git add app.txt && git commit -m "Initial commit"
git status
git log --oneline --graph --all
git show HEAD
git cat-file -p HEAD
git ls-tree HEAD
cat .git/HEAD
```

**Remember:** Git works locally; GitHub hosts and coordinates repositories. Configure `user.name` and `user.email` before committing if needed.

## 2. Trunk-Based Development
**Definition:** Integrate small, reviewed changes frequently into `main`.

```mermaid
gitGraph
 commit id: "Initial"
 branch feature
 checkout feature
 commit id: "Small change"
 checkout main
 merge feature
 commit id: "Next change"
```

```bash
git switch -c feature
echo "Feature" > feature.txt
git add . && git commit -m "Add feature"
git switch main
git merge feature
git branch -d feature
```

**Remember:** Short-lived branches + frequent testing = fewer merge conflicts.

## 3. GitFlow vs Trunk

```mermaid
flowchart TD
 A[main: production] --> B[develop: integration]
 B --> C[feature branch]
 C --> B
 B --> D[release branch]
 D --> A
 D --> B
 A --> E[hotfix branch]
 E --> A
 E --> B
```

| GitFlow | Trunk-based |
|---|---|
| main, develop, feature, release, hotfix | main and short feature branches |
| Suits scheduled releases | Suits frequent delivery |
| More branches to manage | Simpler CI/CD |

```bash
git switch main
git switch -c develop
git switch -c feature-login
echo "Login" > login.txt
git add . && git commit -m "Add login"
git switch develop && git merge feature-login
# Normally also create/test a release branch before merging to main.
```

## 4. Pull Requests & Reviews
**Definition:** A PR proposes changes and requests review before merging.

```mermaid
flowchart LR
 A[Feature branch] --> B[Push]
 B --> C[Pull request]
 C --> D[Review + CI]
 D --> E[Merge main]
```

```bash
# First set an origin remote and push main to GitHub.
git switch -c feature-app
echo "App" > app.txt
git add . && git commit -m "Update app"
git push -u origin feature-app
gh pr create --base main --fill
gh pr list
gh pr checks
# Merge after required checks and approval:
gh pr merge --merge --delete-branch
```

**Remember:** Review → automated tests → approval → merge.

## 5. Branch Protection
**Definition:** Repository rules that restrict changes to important branches.

**GitHub:** Settings → Rules → Rulesets (or Branches). Target `main`.

| Rule | Why |
|---|---|
| Require PR | Block direct push |
| Require review | Improve code quality |
| Required CI check | Prevent failing builds |
| Block force push/deletion | Protect history |

**Remember:** A required CI check must exist and run before it can be selected.

## 6. Merge vs Rebase
**Merge:** Joins histories. **Rebase:** Replays commits onto a new base.

```mermaid
flowchart LR
 A[main A-B-C] --> M[merge commit]
 F[feature D-E] --> M
```

| Merge | Rebase |
|---|---|
| Preserves original commits | Rewrites rebased commit IDs |
| Can create merge commit | Produces linear history |
| Preferred for shared history | Prefer private feature branches |

```bash
# Choose one strategy, not both:
git switch main && git merge feature
# OR
git switch feature && git rebase main
git log --oneline --graph --all
# Rebase conflict: resolve files, git add ., git rebase --continue
# Abort rebase: git rebase --abort
```

**Remember:** Do not rebase published/shared commits without coordination.

## 7. Tags & Releases
**Tag:** Names a commit. **Release:** Publishes a version with notes/artifacts.

```text
v1.2.3 = MAJOR.MINOR.PATCH
1 = breaking change | 2 = feature | 3 = bug fix
```

```bash
git tag -a v1.0.0 -m "First release"
git push origin v1.0.0
git tag
gh release create v1.0.0 --generate-notes
gh release list
```

## 8. Git Security
**Goal:** Keep credentials and production history protected.

| Control | Remember |
|---|---|
| SSH or token | Authenticate safely |
| MFA | Protect account |
| .gitignore | Prevent *untracked* sensitive files being added |
| Secret scanning | Find exposed keys |
| Signed commits | Verify author identity |
| Least privilege | Limit access |

```bash
ssh-keygen -t ed25519 -C "you@example.com"
cat ~/.ssh/id_ed25519.pub  # Add PUBLIC key to GitHub only
printf '.env\n*.pem\n*.key\n' >> .gitignore
git add .gitignore && git commit -m "Ignore secrets"
git status --ignored
```

**Remember:** `.gitignore` cannot erase previously committed secrets. Revoke/rotate exposed keys.

## Quick Recap

```mermaid
flowchart LR
 A[Plan] --> B[Branch]
 B --> C[Code + commit]
 C --> D[PR + review]
 D --> E[CI checks]
 E --> F[Merge]
 F --> G[Tag + release]
```
