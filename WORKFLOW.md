# GitLab CI/CD Workflow Documentation

## Overview

This document describes the Git branching strategy and CI/CD workflow for our development team.

## Branch Strategy

```
                                    PRODUCTION
                                        │
                                   ┌────▼────┐
                          TAG ────►│  main   │◄──── Protected (3 approvers)
                                   └────▲────┘
                                        │
                              Manual MR │ (Release)
                                        │
                                   ┌────┴────┐
        Auto Deploy ──────────────►│  stage  │◄──── Protected (auto-merge after QA)
                                   └────▲────┘
                                        │
                    Auto MR (QA Pass)   │
                          ┌─────────────┼─────────────┐
                          │             │             │
                     ┌────┴────┐   ┌────┴────┐   ┌────┴────┐
                     │feature/ │   │feature/ │   │feature/ │
                     │ user-1  │   │ user-2  │   │ user-3  │
                     └─────────┘   └─────────┘   └─────────┘
                          │             │             │
                       DEVELOPERS (Local Development)
```

## Environment Mapping

| Branch | Environment | Deployment | Purpose |
|--------|-------------|------------|---------|
| `main` | Production | Manual trigger | Live production |
| `stage` | Staging | Auto (after QA gates) | QA/UAT testing |
| `feature/*` | Development | On-demand/local | Feature development |

## Workflow Lifecycle

### 1. Feature Development

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           FEATURE DEVELOPMENT                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Developer                    GitLab                      Pipeline        │
│       │                           │                            │           │
│       │  1. Create branch         │                            │           │
│       │  feature/TICKET-123-desc  │                            │           │
│       ├──────────────────────────►│                            │           │
│       │                           │                            │           │
│       │  2. Push commits          │                            │           │
│       │  (conventional format)    │                            │           │
│       ├──────────────────────────►│  3. Trigger pipeline       │           │
│       │                           ├───────────────────────────►│           │
│       │                           │                            │           │
│       │                           │  4. Run tests & scans      │           │
│       │                           │◄───────────────────────────┤           │
│       │                           │                            │           │
│       │  5. Create MR to stage    │                            │           │
│       ├──────────────────────────►│                            │           │
│       │                           │                            │           │
│       │                           │  6. Full QA pipeline       │           │
│       │                           ├───────────────────────────►│           │
│       │                           │                            │           │
│       │                           │  7. All gates pass         │           │
│       │                           │◄───────────────────────────┤           │
│       │                           │                            │           │
│       │  8. Auto-merge to stage   │                            │           │
│       │◄──────────────────────────┤                            │           │
│       │                           │                            │           │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2. Release to Production

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           RELEASE TO PRODUCTION                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Tech Lead              Approvers (3)              GitLab                  │
│       │                       │                        │                    │
│       │  1. Create MR         │                        │                    │
│       │  stage → main         │                        │                    │
│       ├───────────────────────┼───────────────────────►│                    │
│       │                       │                        │                    │
│       │                       │  2. Review & Approve   │                    │
│       │                       ├───────────────────────►│                    │
│       │                       │  (3 approvals needed)  │                    │
│       │                       │                        │                    │
│       │                       │                        │  3. Pipeline runs  │
│       │                       │                        │  (final validation)│
│       │                       │                        │                    │
│       │  4. Manual merge      │                        │                    │
│       ├────────────────────────────────────────────────►                    │
│       │                       │                        │                    │
│       │                       │                        │  5. Auto-tag       │
│       │                       │                        │  v1.2.0            │
│       │                       │                        │                    │
│       │                       │                        │  6. Generate       │
│       │                       │                        │  Release Notes     │
│       │                       │                        │                    │
│       │  7. Manual deploy     │                        │                    │
│       │  trigger to PROD      │                        │                    │
│       ├────────────────────────────────────────────────►                    │
│       │                       │                        │                    │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Pipeline Stages

```
┌────────────────────────────────────────────────────────────────────────────────────┐
│                              CI/CD PIPELINE STAGES                                 │
├────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                    │
│  ┌─────────┐   ┌─────────┐   ┌─────────────┐   ┌─────────┐   ┌─────────────────┐  │
│  │  BUILD  │──►│  TEST   │──►│    SCAN     │──►│ DEPLOY  │──►│    RELEASE      │  │
│  └─────────┘   └─────────┘   └─────────────┘   └─────────┘   └─────────────────┘  │
│       │             │              │                │               │              │
│       ▼             ▼              ▼                ▼               ▼              │
│  ┌─────────┐   ┌─────────┐   ┌───────────┐   ┌──────────┐   ┌───────────────┐     │
│  │ Compile │   │  Unit   │   │   SAST    │   │  Stage   │   │  Create Tag   │     │
│  │  Deps   │   │  Tests  │   │   DAST    │   │  (auto)  │   │  Release Notes│     │
│  │ Lint    │   │  Integ  │   │   Deps    │   │──────────│   │  (main only)  │     │
│  └─────────┘   │  Tests  │   │  Secrets  │   │   Prod   │   └───────────────┘     │
│                └─────────┘   └───────────┘   │ (manual) │                          │
│                                              └──────────┘                          │
│                                                                                    │
└────────────────────────────────────────────────────────────────────────────────────┘
```

## Quality Gates

All of the following must pass before code can proceed:

| Gate | Tool | Blocking | Stage |
|------|------|----------|-------|
| Unit Tests | JUnit/pytest/Jest | Yes | test |
| Integration Tests | TestContainers/Playwright | Yes | test |
| SAST | GitLab SAST | Yes | scan |
| DAST | GitLab DAST | Yes (stage+) | scan |
| Dependency Scan | GitLab Dependency Scanning | Yes | scan |
| Secret Detection | GitLab Secret Detection | Yes | scan |
| Code Coverage | JaCoCo/coverage.py/Istanbul | Warning | test |

## Branch Protection Rules

### `main` (Production)
- No direct pushes
- Require 3 approvals
- All pipelines must pass
- No force push
- Maintain linear history (squash merge)

### `stage` (Staging)
- No direct pushes
- Auto-merge when pipeline passes
- All pipelines must pass
- No force push

### `feature/*` (Development)
- Developers can push freely
- Pipeline runs on each push
- Must pass before MR approval

## Next Steps

1. See [BRANCHING_STRATEGY.md](./BRANCHING_STRATEGY.md) for branch naming conventions
2. See [COMMIT_CONVENTION.md](./COMMIT_CONVENTION.md) for commit message format
3. See [RELEASE_PROCESS.md](./RELEASE_PROCESS.md) for release and tagging process
4. See [.gitlab-ci.yml](./.gitlab-ci.yml) for pipeline configuration
