# Release Process

## Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         RELEASE WORKFLOW                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Sprint End                    MR Merged                   Deployed        │
│       │                             │                           │           │
│       ▼                             ▼                           ▼           │
│  ┌─────────┐   3 Approvals    ┌──────────┐   Auto Tag     ┌─────────┐      │
│  │ stage → │ ───────────────► │   main   │ ────────────► │ v1.2.0  │      │
│  │  main   │                  │  merged  │                │  tag    │      │
│  │   MR    │                  └──────────┘                └────┬────┘      │
│  └─────────┘                                                   │           │
│                                                                ▼           │
│                                                         ┌───────────┐      │
│                                                         │  Release  │      │
│                                                         │   Notes   │      │
│                                                         │ Generated │      │
│                                                         └─────┬─────┘      │
│                                                               │            │
│                                                               ▼            │
│                                                         ┌───────────┐      │
│                                                         │  Manual   │      │
│                                                         │  Deploy   │      │
│                                                         │  to Prod  │      │
│                                                         └───────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Versioning Strategy

We use **Semantic Versioning (SemVer)**: `MAJOR.MINOR.PATCH`

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         VERSION COMPONENTS                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                           v 2 . 5 . 3                                       │
│                             │   │   │                                       │
│                             │   │   └── PATCH: Bug fixes, security patches  │
│                             │   │                                           │
│                             │   └────── MINOR: New features (backward       │
│                             │                  compatible)                  │
│                             │                                               │
│                             └────────── MAJOR: Breaking changes             │
│                                                                             │
│  ───────────────────────────────────────────────────────────────────────    │
│                                                                             │
│  Pre-release tags (optional):                                               │
│                                                                             │
│  v2.0.0-alpha.1    → Early development                                      │
│  v2.0.0-beta.1     → Feature complete, testing                              │
│  v2.0.0-rc.1       → Release candidate                                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Automatic Tagging

Tags are created automatically when MR is merged to `main`.

### How It Works

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         AUTOMATIC TAG CREATION                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   1. MR merged to main                                                      │
│           │                                                                 │
│           ▼                                                                 │
│   2. Release job runs                                                       │
│           │                                                                 │
│           ▼                                                                 │
│   3. Analyze commits since last tag                                         │
│           │                                                                 │
│           ├─── feat commits? ────► MINOR bump                               │
│           ├─── fix commits? ─────► PATCH bump                               │
│           └─── BREAKING CHANGE? ─► MAJOR bump                               │
│                   │                                                         │
│                   ▼                                                         │
│   4. Create new tag (v1.2.3)                                                │
│           │                                                                 │
│           ▼                                                                 │
│   5. Generate release notes                                                 │
│           │                                                                 │
│           ▼                                                                 │
│   6. Create GitLab Release                                                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Release Notes Generation

Release notes are automatically generated from conventional commits.

### Example Output

```markdown
# Release v1.5.0 (2024-01-15)

## 🚀 Features

- **auth**: add OAuth2 Google login integration (#123)
- **api**: implement rate limiting middleware (#145)
- **ui**: add dark mode toggle (#156)

## 🐛 Bug Fixes

- **api**: resolve null pointer in user service (#134)
- **db**: fix migration rollback issue (#142)

## ⚡ Performance

- **db**: add index on users.email column (#151)

## 📚 Documentation

- **api**: update OpenAPI specification (#148)

## 🔧 Build

- **deps**: upgrade Spring Boot to 3.2.0 (#155)

---

**Full Changelog**: v1.4.2...v1.5.0
**Contributors**: @dev1, @dev2, @dev3
```

## GitLab Release Configuration

### Using semantic-release

Create `.releaserc.json`:

```json
{
  "branches": ["main"],
  "plugins": [
    ["@semantic-release/commit-analyzer", {
      "preset": "conventionalcommits",
      "releaseRules": [
        {"type": "feat", "release": "minor"},
        {"type": "fix", "release": "patch"},
        {"type": "perf", "release": "patch"},
        {"type": "revert", "release": "patch"},
        {"breaking": true, "release": "major"}
      ]
    }],
    ["@semantic-release/release-notes-generator", {
      "preset": "conventionalcommits",
      "presetConfig": {
        "types": [
          {"type": "feat", "section": "🚀 Features"},
          {"type": "fix", "section": "🐛 Bug Fixes"},
          {"type": "perf", "section": "⚡ Performance"},
          {"type": "revert", "section": "⏪ Reverts"},
          {"type": "docs", "section": "📚 Documentation"},
          {"type": "style", "section": "💄 Styles", "hidden": true},
          {"type": "refactor", "section": "♻️ Code Refactoring"},
          {"type": "test", "section": "✅ Tests", "hidden": true},
          {"type": "build", "section": "🔧 Build"},
          {"type": "ci", "section": "👷 CI", "hidden": true}
        ]
      }
    }],
    ["@semantic-release/changelog", {
      "changelogFile": "CHANGELOG.md"
    }],
    ["@semantic-release/git", {
      "assets": ["CHANGELOG.md"],
      "message": "chore(release): ${nextRelease.version} [skip ci]\n\n${nextRelease.notes}"
    }],
    ["@semantic-release/gitlab", {
      "gitlabUrl": "https://gitlab.com"
    }]
  ]
}
```

## Manual Release (Sprint End)

### Checklist

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      SPRINT RELEASE CHECKLIST                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  PRE-RELEASE (Tech Lead)                                                    │
│  ───────────────────────                                                    │
│  [ ] All sprint features merged to stage                                    │
│  [ ] QA sign-off on stage environment                                       │
│  [ ] No critical bugs in stage                                              │
│  [ ] Performance benchmarks acceptable                                      │
│  [ ] Security scan results reviewed                                         │
│                                                                             │
│  CREATE RELEASE MR                                                          │
│  ─────────────────                                                          │
│  [ ] Create MR: stage → main                                                │
│  [ ] Title: "Release v1.X.0 - Sprint XX"                                    │
│  [ ] Description includes sprint summary                                    │
│  [ ] Assign 3 reviewers                                                     │
│                                                                             │
│  APPROVAL (3 Required)                                                      │
│  ─────────────────────                                                      │
│  [ ] Approver 1: __________ (Code review)                                   │
│  [ ] Approver 2: __________ (QA verification)                               │
│  [ ] Approver 3: __________ (Tech lead sign-off)                            │
│                                                                             │
│  POST-MERGE                                                                 │
│  ──────────                                                                 │
│  [ ] Verify tag created automatically                                       │
│  [ ] Review generated release notes                                         │
│  [ ] Trigger production deployment (manual)                                 │
│  [ ] Verify production health                                               │
│  [ ] Notify stakeholders                                                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Commands

```bash
# Create release MR
glab mr create \
  --source-branch stage \
  --target-branch main \
  --title "Release v1.5.0 - Sprint 23" \
  --description "## Sprint 23 Release

### Features
- User authentication improvements
- Payment integration
- Dashboard redesign

### QA Status
All tests passing on stage.

### Deployment Notes
No migration required."
```

## Hotfix Release

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         HOTFIX RELEASE FLOW                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Production Issue                                                          │
│         │                                                                   │
│         ▼                                                                   │
│   ┌───────────────┐                                                         │
│   │ Create hotfix │ ◄─── Branch from main                                   │
│   │    branch     │                                                         │
│   └───────┬───────┘                                                         │
│           │                                                                 │
│           ▼                                                                 │
│   ┌───────────────┐                                                         │
│   │  Fix & test   │ ◄─── Minimal change only                                │
│   │   locally     │                                                         │
│   └───────┬───────┘                                                         │
│           │                                                                 │
│           ▼                                                                 │
│   ┌───────────────┐                                                         │
│   │   MR to main  │ ◄─── Still needs 3 approvers                            │
│   │ (expedited)   │      but with priority review                           │
│   └───────┬───────┘                                                         │
│           │                                                                 │
│           ▼                                                                 │
│   ┌───────────────┐                                                         │
│   │  Auto tag:    │ ◄─── v1.5.1 (PATCH bump)                                │
│   │   v1.5.1      │                                                         │
│   └───────┬───────┘                                                         │
│           │                                                                 │
│           ├────────────────────────────────────────┐                        │
│           ▼                                        ▼                        │
│   ┌───────────────┐                        ┌───────────────┐                │
│   │ Deploy to Prod│                        │ Merge back to │                │
│   │   (manual)    │                        │     stage     │                │
│   └───────────────┘                        └───────────────┘                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Rollback Procedure

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         ROLLBACK PROCEDURE                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  OPTION 1: Deploy Previous Tag (Preferred)                                  │
│  ─────────────────────────────────────────                                  │
│                                                                             │
│  1. Identify last known good version:                                       │
│     git tag -l --sort=-v:refname | head -5                                  │
│                                                                             │
│  2. Trigger deployment of that tag:                                         │
│     - Go to CI/CD > Pipelines                                               │
│     - Find pipeline for desired tag                                         │
│     - Click "Deploy to Production"                                          │
│                                                                             │
│  OPTION 2: Revert Commit                                                    │
│  ────────────────────────                                                   │
│                                                                             │
│  git checkout main                                                          │
│  git revert <commit-sha> --no-edit                                          │
│  git push origin main                                                       │
│                                                                             │
│  This creates new commit and new tag (e.g., v1.5.2)                         │
│                                                                             │
│  ───────────────────────────────────────────────────────────────────────    │
│                                                                             │
│  IMPORTANT: Document the rollback in incident report                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Release Calendar (Sprint-Based)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SPRINT RELEASE SCHEDULE                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Week 1           Week 2           Release Day                              │
│  ──────           ──────           ───────────                              │
│                                                                             │
│  ┌─────────┐     ┌─────────┐      ┌─────────────────────────┐              │
│  │ Feature │     │ Feature │      │ Code Freeze (stage)     │              │
│  │  Dev    │────►│  Dev    │─────►│                         │              │
│  └─────────┘     └─────────┘      │ QA Final Validation     │              │
│                                   │                         │              │
│                                   │ Release MR Created      │              │
│                                   │                         │              │
│                                   │ 3 Approvals             │              │
│                                   │                         │              │
│                                   │ Merge to Main           │              │
│                                   │                         │              │
│                                   │ Production Deploy       │              │
│                                   └─────────────────────────┘              │
│                                                                             │
│  Timeline: Every 2 weeks (adjust based on your sprint length)               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```
