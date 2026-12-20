# GitLab workflow template

A documented branching, testing and release process for a team working on Spring Boot, FastAPI and Next.js, with a GitLab pipeline template.

```
 feature/* ──► merge request ──► stage ──► staging (automatic)
                build, test, scan                 │
                                              QA checks
                                                  ▼
               production (manual) ◄── main ◄── 3 approvals
                                        └── version tag and release notes
```

| Document | For |
|---|---|
| [WORKFLOW](WORKFLOW.md) | The whole process |
| [BRANCHING_STRATEGY](BRANCHING_STRATEGY.md) | Branch names, lifetime and protection |
| [COMMIT_CONVENTION](COMMIT_CONVENTION.md) | Commit messages that drive the version number |
| [RELEASE_PROCESS](RELEASE_PROCESS.md) | Tags, hotfixes and rollback |
| [GITLAB_SETTINGS](GITLAB_SETTINGS.md) | Project settings to apply |
| [QUICK_REFERENCE](QUICK_REFERENCE.md) | One page for daily use |

## Status

This is a template, not a running project. The repository has no application code, so the pipeline cannot run as it is. Before using it, change the service folders, addresses and Kubernetes contexts in `.gitlab-ci.yml`.
