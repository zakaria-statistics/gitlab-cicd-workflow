# GitLab Project Configuration Guide

This guide explains how to configure GitLab project settings to enforce the workflow.

## 1. Branch Protection Rules

Navigate to: **Settings > Repository > Protected Branches**

### Main Branch Configuration

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     MAIN BRANCH PROTECTION                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Branch: main                                                               │
│                                                                             │
│  ┌─────────────────────────────────────┬───────────────────────────────┐   │
│  │ Setting                             │ Value                         │   │
│  ├─────────────────────────────────────┼───────────────────────────────┤   │
│  │ Allowed to merge                    │ Maintainers                   │   │
│  │ Allowed to push and merge           │ No one                        │   │
│  │ Allowed to force push               │ OFF                           │   │
│  │ Require approval from code owners   │ ON                            │   │
│  │ Required approvals                  │ 3                             │   │
│  │ All status checks must pass         │ ON                            │   │
│  └─────────────────────────────────────┴───────────────────────────────┘   │
│                                                                             │
│  WHY: Production branch needs maximum protection and review                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Stage Branch Configuration

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     STAGE BRANCH PROTECTION                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Branch: stage                                                              │
│                                                                             │
│  ┌─────────────────────────────────────┬───────────────────────────────┐   │
│  │ Setting                             │ Value                         │   │
│  ├─────────────────────────────────────┼───────────────────────────────┤   │
│  │ Allowed to merge                    │ Developers + Maintainers      │   │
│  │ Allowed to push and merge           │ No one                        │   │
│  │ Allowed to force push               │ OFF                           │   │
│  │ Required approvals                  │ 0                             │   │
│  │ All status checks must pass         │ ON                            │   │
│  └─────────────────────────────────────┴───────────────────────────────┘   │
│                                                                             │
│  WHY: Auto-merge after pipeline passes; staging is for QA testing          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 2. Merge Request Settings

Navigate to: **Settings > Merge Requests**

### General Settings

```yaml
Merge method: Merge commit with semi-linear history
# WHY: Maintains clear history while allowing feature branches

Squash commits when merging: Encourage
# WHY: Clean history, one commit per feature

Merge checks:
  - Pipelines must succeed: ON
  - All discussions must be resolved: ON
  - Skipped pipelines are considered successful: OFF

Merge suggestions:
  - Enable "Delete source branch" option by default: ON
  # WHY: Automatic cleanup of merged branches
```

### Approval Rules

Navigate to: **Settings > Merge Requests > Approval Rules**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         APPROVAL RULES                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Rule 1: Production Release (for main branch MRs)                           │
│  ─────────────────────────────────────────────────                          │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │ Name: Production Approval                                            │  │
│  │ Target branch: main                                                  │  │
│  │ Approvals required: 3                                                │  │
│  │ Eligible approvers:                                                  │  │
│  │   - @tech-lead                                                       │  │
│  │   - @senior-dev-1                                                    │  │
│  │   - @senior-dev-2                                                    │  │
│  │   - @qa-lead                                                         │  │
│  │ Settings:                                                            │  │
│  │   - Prevent author approval: ON                                      │  │
│  │   - Prevent committers approval: ON                                  │  │
│  │   - Remove approvals when new commits added: ON                      │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│  Rule 2: Code Review (for stage branch MRs) - Optional                      │
│  ─────────────────────────────────────────────────────────                  │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │ Name: Code Review                                                    │  │
│  │ Target branch: stage                                                 │  │
│  │ Approvals required: 0                                                │  │
│  │ Note: Pipeline pass is sufficient for stage                          │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 3. Code Owners

Create file: `.gitlab/CODEOWNERS`

```
# Global owners - required for all main branch merges
* @tech-lead

# Backend services
/services/spring-api/           @backend-team @tech-lead
/services/fastapi/              @backend-team @data-team

# Frontend
/frontend/nextjs/               @frontend-team

# Infrastructure - requires DevOps approval
/.gitlab-ci.yml                 @devops-team
/docker/                        @devops-team
/k8s/                           @devops-team
/terraform/                     @devops-team

# Security sensitive
/security/                      @security-team
**/auth/**                      @security-team @tech-lead
```

Navigate to: **Settings > Repository > Protected Branches**
- Enable "Require approval from code owners"

## 4. CI/CD Variables

Navigate to: **Settings > CI/CD > Variables**

### Required Variables

```
┌────────────────────────────────────────────────────────────────────────┐
│                         CI/CD VARIABLES                                │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  Variable                │ Type      │ Protected │ Masked │ Scope     │
│  ────────────────────────┼───────────┼───────────┼────────┼───────────│
│  RELEASE_TOKEN           │ Variable  │ Yes       │ Yes    │ main      │
│  KUBE_CONTEXT_STAGE      │ Variable  │ Yes       │ No     │ stage     │
│  KUBE_CONTEXT_PROD       │ Variable  │ Yes       │ No     │ main      │
│  STAGE_URL               │ Variable  │ No        │ No     │ All       │
│  PROD_URL                │ Variable  │ Yes       │ No     │ main      │
│  DOCKER_AUTH_CONFIG      │ File      │ Yes       │ No     │ All       │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
```

### Creating RELEASE_TOKEN

1. Go to: **User Settings > Access Tokens**
2. Create token with:
   - Name: `release-bot`
   - Scopes: `api`, `write_repository`
   - Expiration: Set appropriate date
3. Add to CI/CD Variables as `RELEASE_TOKEN`

## 5. Merge Request Templates

Create file: `.gitlab/merge_request_templates/Default.md`

```markdown
## Description
<!-- Brief description of changes -->

## Type of Change
- [ ] Feature (feat)
- [ ] Bug Fix (fix)
- [ ] Refactoring (refactor)
- [ ] Documentation (docs)
- [ ] Other: ___

## Related Issues
<!-- Link to Jira/GitLab issues: Closes #123 -->

## Checklist
- [ ] Code follows project conventions
- [ ] Tests added/updated
- [ ] Documentation updated (if needed)
- [ ] No secrets/credentials in code
- [ ] Commit messages follow conventional format

## Screenshots (if applicable)
<!-- Add screenshots for UI changes -->

## Testing Instructions
<!-- How to test these changes -->
```

Create file: `.gitlab/merge_request_templates/Release.md`

```markdown
## Release: v{{ version }}

### Sprint Summary
<!-- High-level overview of what's included -->

### Features
-

### Bug Fixes
-

### Breaking Changes
- [ ] None
- [ ] Yes (describe below)

### QA Status
- [ ] All features tested on staging
- [ ] No critical bugs
- [ ] Performance acceptable

### Deployment Notes
- [ ] No special steps required
- [ ] Migration required (see below)
- [ ] Configuration changes needed

### Rollback Plan
In case of issues, deploy previous version: `vX.X.X`

### Approvers Checklist
- [ ] Code reviewed
- [ ] QA sign-off
- [ ] Tech lead approval
```

## 6. Push Rules

Navigate to: **Settings > Repository > Push Rules**

```yaml
# Commit message rules
Commit message regex: ^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)(\([a-z0-9-]+\))?!?:\s.+$
# WHY: Enforces conventional commit format

# Author rules
Reject unverified users: ON
# WHY: Ensures commits are from known team members

# File rules
Prevent secrets: ON
# WHY: Blocks commits containing potential secrets
```

## 7. Integration: GitLab CLI Setup

Install GitLab CLI for developers:

```bash
# macOS
brew install glab

# Linux
curl -s https://gitlab.com/gitlab-org/cli/-/releases/permalink/latest/downloads/glab-linux-amd64 -o glab
chmod +x glab && sudo mv glab /usr/local/bin/

# Windows (with scoop)
scoop install glab

# Authenticate
glab auth login
```

## 8. Repository Settings

Navigate to: **Settings > Repository > Default Branch**

```yaml
Default branch: stage
# WHY: New branches should be created from stage, not main
```

## 9. Scheduled Pipelines (Optional)

Navigate to: **CI/CD > Schedules**

### Stale Branch Cleanup
```yaml
Description: Clean stale branches
Interval: 0 0 * * 1  # Every Monday at midnight
Target branch: stage
Variables:
  CLEANUP_BRANCHES: "true"
```

### Security Scan
```yaml
Description: Weekly full security scan
Interval: 0 2 * * 0  # Every Sunday at 2 AM
Target branch: main
Variables:
  FULL_SECURITY_SCAN: "true"
```

## 10. Quick Setup Checklist

```
┌─────────────────────────────────────────────────────────────────┐
│              GITLAB CONFIGURATION CHECKLIST                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Branch Protection                                              │
│  [ ] main: 3 approvals, no direct push                          │
│  [ ] stage: pipeline must pass, no direct push                  │
│                                                                 │
│  Merge Request Settings                                         │
│  [ ] Pipelines must succeed enabled                             │
│  [ ] Delete source branch by default                            │
│  [ ] Squash commits encouraged                                  │
│                                                                 │
│  Approval Rules                                                 │
│  [ ] Production approval rule (3 reviewers)                     │
│  [ ] Code owners file created                                   │
│                                                                 │
│  CI/CD                                                          │
│  [ ] RELEASE_TOKEN variable set                                 │
│  [ ] KUBE_CONTEXT variables set                                 │
│  [ ] Docker registry configured                                 │
│                                                                 │
│  Repository                                                     │
│  [ ] Default branch set to stage                                │
│  [ ] Push rules configured                                      │
│  [ ] MR templates added                                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
