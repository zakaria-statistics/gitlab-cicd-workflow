# Branching Strategy

## Branch Naming Convention

```
┌─────────────────────────────────────────────────────────────────┐
│                    BRANCH NAMING PATTERNS                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  feature/TICKET-123-short-description                           │
│  ────────┬───────────┬─────────────────                         │
│          │           │         │                                │
│       Type      Ticket ID   Description                         │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  EXAMPLES:                                                      │
│                                                                 │
│  feature/PROJ-142-user-authentication                           │
│  feature/PROJ-256-payment-integration                           │
│  bugfix/PROJ-301-login-timeout-fix                              │
│  hotfix/PROJ-999-critical-security-patch                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Branch Types

| Prefix | Purpose | Base Branch | Merges To | Example |
|--------|---------|-------------|-----------|---------|
| `feature/` | New functionality | `stage` | `stage` | `feature/PROJ-123-user-auth` |
| `bugfix/` | Non-critical fixes | `stage` | `stage` | `bugfix/PROJ-456-form-validation` |
| `hotfix/` | Critical prod fixes | `main` | `main` + `stage` | `hotfix/PROJ-789-security-fix` |
| `refactor/` | Code improvements | `stage` | `stage` | `refactor/PROJ-012-api-cleanup` |
| `docs/` | Documentation only | `stage` | `stage` | `docs/PROJ-345-api-docs` |

## Branch Lifecycle

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         BRANCH LIFECYCLE                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. CREATE          2. DEVELOP         3. REVIEW          4. MERGE         │
│  ─────────          ──────────         ─────────          ─────────        │
│                                                                             │
│  ┌─────────┐       ┌─────────────┐    ┌───────────┐     ┌───────────┐      │
│  │  stage  │──────►│ feature/... │───►│  MR Open  │────►│  stage    │      │
│  └─────────┘       └─────────────┘    └───────────┘     └───────────┘      │
│       │                  │                  │                 │            │
│    checkout          commits            pipeline           delete          │
│                      (conv.)             + QA             branch           │
│                                                                             │
│  Naming:           Max 2 weeks        Auto-merge         Auto cleanup      │
│  ticket-desc       before rebase      if gates pass      after merge       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Workflow Commands

### Starting a New Feature

```bash
# 1. Ensure you're on latest stage
git checkout stage
git pull origin stage

# 2. Create feature branch
git checkout -b feature/PROJ-123-user-authentication

# 3. Work on your feature with conventional commits
git add .
git commit -m "feat(auth): add login endpoint"

# 4. Push to remote
git push -u origin feature/PROJ-123-user-authentication

# 5. Create MR via GitLab UI or CLI
glab mr create --target-branch stage --title "feat(auth): user authentication"
```

### Hotfix Process (Critical Production Issues)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           HOTFIX WORKFLOW                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                              ┌──────────┐                                   │
│                              │   main   │                                   │
│                              └────┬─────┘                                   │
│                                   │                                         │
│                        ┌──────────┴──────────┐                              │
│                        │                     │                              │
│                        ▼                     │                              │
│               ┌─────────────────┐            │                              │
│               │ hotfix/PROJ-999 │            │                              │
│               │ critical-fix    │            │                              │
│               └────────┬────────┘            │                              │
│                        │                     │                              │
│              ┌─────────┴─────────┐           │                              │
│              │                   │           │                              │
│              ▼                   ▼           │                              │
│         ┌─────────┐         ┌─────────┐      │                              │
│         │  main   │         │  stage  │◄─────┘                              │
│         │ (merge) │         │ (merge) │   cherry-pick or merge              │
│         └─────────┘         └─────────┘                                     │
│                                                                             │
│  REASON: Hotfixes bypass stage for speed but must be synced back           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

```bash
# Hotfix commands
git checkout main
git pull origin main
git checkout -b hotfix/PROJ-999-critical-security-fix

# Fix and commit
git commit -m "fix(security): patch XSS vulnerability"

# Create MR directly to main (still needs 3 approvers)
glab mr create --target-branch main --title "fix(security): critical XSS patch"

# After merge to main, sync to stage
git checkout stage
git pull origin stage
git merge main
git push origin stage
```

## Branch Protection Configuration

### GitLab Settings Path
`Settings > Repository > Protected Branches`

### main Branch Rules
```yaml
# .gitlab/branch-protection.yml (documentation only)
main:
  allowed_to_push: []           # No one can push directly
  allowed_to_merge:
    - role: maintainer
  required_approvals: 3
  require_code_owner_approval: true
  require_pipeline_success: true
  allow_force_push: false
```

### stage Branch Rules
```yaml
stage:
  allowed_to_push: []           # No one can push directly
  allowed_to_merge:
    - role: developer
    - role: maintainer
  required_approvals: 0         # Auto-merge after pipeline
  require_pipeline_success: true
  allow_force_push: false
```

## CODEOWNERS File

Create `.gitlab/CODEOWNERS`:

```
# Global owners (required for main branch)
* @tech-lead @senior-dev-1 @senior-dev-2

# Service-specific owners
/services/spring-api/    @backend-team
/services/fastapi/       @backend-team @data-team
/frontend/nextjs/        @frontend-team

# Infrastructure
/.gitlab-ci.yml          @devops-team
/terraform/              @devops-team
/docker/                 @devops-team
```

## Merge Request Rules

| Rule | stage MRs | main MRs | Reason |
|------|-----------|----------|--------|
| Pipeline must pass | Yes | Yes | Quality gate enforcement |
| Approvals required | 0 (auto) | 3 | Stage is for QA, main is prod |
| Squash commits | Recommended | Required | Clean history in main |
| Delete source branch | Yes | Yes | Cleanup |
| Fast-forward merge | No | Yes | Linear history in main |

## Stale Branch Policy

```
┌─────────────────────────────────────────────────────────────────┐
│                    STALE BRANCH POLICY                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Age            Action                                          │
│  ───            ──────                                          │
│  > 7 days       Warning notification to author                  │
│  > 14 days      Requires rebase from stage                      │
│  > 30 days      Auto-close MR with notification                 │
│                                                                 │
│  REASON: Prevents merge conflicts and outdated code             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

Configured via scheduled pipeline or GitLab Triage Bot.
