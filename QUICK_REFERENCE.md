# Developer Quick Reference

## Daily Workflow Cheat Sheet

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    DAILY DEVELOPER WORKFLOW                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  START NEW WORK                                                             │
│  ──────────────                                                             │
│  git checkout stage && git pull                                             │
│  git checkout -b feature/PROJ-123-description                               │
│                                                                             │
│  COMMIT CHANGES                                                             │
│  ──────────────                                                             │
│  git add .                                                                  │
│  git commit -m "feat(scope): description"                                   │
│                                                                             │
│  PUSH & CREATE MR                                                           │
│  ────────────────                                                           │
│  git push -u origin feature/PROJ-123-description                            │
│  glab mr create --target-branch stage                                       │
│                                                                             │
│  AFTER MR MERGED TO STAGE                                                   │
│  ────────────────────────                                                   │
│  → Auto deployed to staging                                                 │
│  → Test at: https://stage.yourcompany.com                                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Commit Types Quick Reference

| Type | When to Use | Version Bump |
|------|-------------|--------------|
| `feat` | New feature | Minor (1.X.0) |
| `fix` | Bug fix | Patch (1.0.X) |
| `docs` | Documentation only | None |
| `refactor` | Code restructure, no behavior change | None |
| `perf` | Performance improvement | Patch |
| `test` | Adding/fixing tests | None |
| `chore` | Maintenance, deps update | None |
| `ci` | CI/CD changes | None |

## Commit Message Examples

```bash
# Feature
git commit -m "feat(auth): add Google OAuth login"

# Bug fix
git commit -m "fix(api): resolve null pointer in user endpoint"

# With ticket reference
git commit -m "feat(ui): add dark mode toggle

Implements user preference for dark theme.

Closes: PROJ-456"

# Breaking change
git commit -m "feat(api)!: change response format to camelCase

BREAKING CHANGE: all API responses now use camelCase"
```

## Branch Naming

```
feature/PROJ-123-short-description   ← New features
bugfix/PROJ-456-fix-description      ← Non-critical fixes
hotfix/PROJ-789-critical-fix         ← Production emergencies
refactor/PROJ-012-refactor-desc      ← Code improvements
docs/PROJ-345-update-docs            ← Documentation
```

## Pipeline Status Meanings

| Stage | Status | Meaning |
|-------|--------|---------|
| validate | ✅ | Commits follow convention |
| build | ✅ | Code compiles successfully |
| test | ✅ | Unit + integration tests pass |
| scan | ✅ | No security vulnerabilities |
| deploy-stage | ✅ | Live on staging |

## When Pipeline Fails

```
┌─────────────────────────────────────────────────────────────────┐
│ PIPELINE FAILURE RESOLUTION                                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│ validate failed                                                 │
│ ────────────────                                                │
│ → Fix commit message format                                     │
│ → git commit --amend -m "proper format"                         │
│ → git push --force-with-lease                                   │
│                                                                 │
│ build failed                                                    │
│ ────────────                                                    │
│ → Check compilation errors                                      │
│ → Fix and push new commit                                       │
│                                                                 │
│ test failed                                                     │
│ ───────────                                                     │
│ → Check test output in CI logs                                  │
│ → Run locally: npm test / mvn test / pytest                     │
│ → Fix and push new commit                                       │
│                                                                 │
│ scan failed (security)                                          │
│ ──────────────────────                                          │
│ → Review Security Dashboard                                     │
│ → Fix vulnerabilities or mark as acceptable                     │
│ → Consult DevOps for false positives                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Useful Git Commands

```bash
# Update your branch with latest stage
git fetch origin
git rebase origin/stage

# Squash commits before MR
git rebase -i origin/stage
# Change 'pick' to 'squash' for commits to combine

# Undo last commit (keep changes)
git reset --soft HEAD~1

# See what will be merged
git log origin/stage..HEAD

# Check conventional commit format
npx commitlint --from origin/stage --to HEAD
```

## Useful GitLab CLI Commands

```bash
# Create MR
glab mr create --target-branch stage --title "feat(scope): description"

# View MR status
glab mr view

# Check CI status
glab ci status

# View CI logs
glab ci view

# List open MRs
glab mr list
```

## Environment URLs

| Environment | URL | Auto Deploy |
|-------------|-----|-------------|
| Staging | https://stage.yourcompany.com | Yes (after QA) |
| Production | https://yourcompany.com | No (manual) |

## Who to Contact

| Issue | Contact |
|-------|---------|
| Pipeline failures | DevOps Team |
| Security scan questions | Security Team |
| MR approval needed | Tech Lead + 2 Senior Devs |
| Production deployment | Tech Lead |

## Release Calendar

```
┌──────────────────────────────────────────────┐
│          SPRINT RELEASE TIMELINE             │
├──────────────────────────────────────────────┤
│                                              │
│  Day 1-10:  Feature development              │
│  Day 11:    Feature freeze                   │
│  Day 12:    QA on staging                    │
│  Day 13:    Release MR created               │
│  Day 14:    Production release               │
│                                              │
└──────────────────────────────────────────────┘
```
