# Commit Convention

## Why Conventional Commits?

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    WHY CONVENTIONAL COMMITS?                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. AUTOMATIC RELEASE NOTES                                                 │
│     ─────────────────────────                                               │
│     Commits are parsed and grouped automatically                            │
│     into Features, Bug Fixes, Breaking Changes                              │
│                                                                             │
│  2. SEMANTIC VERSIONING                                                     │
│     ────────────────────────                                                │
│     Version bumps are determined by commit types:                           │
│     feat → MINOR (1.x.0), fix → PATCH (1.0.x), BREAKING → MAJOR (x.0.0)    │
│                                                                             │
│  3. CLEAR HISTORY                                                           │
│     ──────────────                                                          │
│     Anyone can understand what changed and why                              │
│                                                                             │
│  4. CI/CD TRIGGERS                                                          │
│     ────────────────                                                        │
│     Pipelines can react based on commit type                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Commit Message Format

```
<type>(<scope>): <subject>

[optional body]

[optional footer(s)]
```

### Structure Breakdown

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         COMMIT MESSAGE STRUCTURE                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  feat(auth): add JWT token refresh endpoint                                 │
│  ────┬────  ────┬───────────────────────────                                │
│      │          │                                                           │
│    Type       Scope: Subject (imperative mood)                              │
│                                                                             │
│  ───────────────────────────────────────────────────────────────────────    │
│                                                                             │
│  Implement automatic token refresh to improve UX.                           │
│  Tokens are refreshed 5 minutes before expiration.                          │
│  ──────────────────────────────────────────────────                         │
│                         │                                                   │
│                       Body (optional, explains WHY)                         │
│                                                                             │
│  ───────────────────────────────────────────────────────────────────────    │
│                                                                             │
│  BREAKING CHANGE: removes deprecated /api/v1/refresh endpoint               │
│  Closes: PROJ-123                                                           │
│  ─────────────────────────────────────────────────────────────              │
│                         │                                                   │
│                      Footer (optional, references)                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Commit Types

| Type | Description | Version Bump | Release Section |
|------|-------------|--------------|-----------------|
| `feat` | New feature | MINOR | Features |
| `fix` | Bug fix | PATCH | Bug Fixes |
| `docs` | Documentation only | - | Documentation |
| `style` | Formatting, no code change | - | - |
| `refactor` | Code change, no new feature/fix | - | Code Refactoring |
| `perf` | Performance improvement | PATCH | Performance |
| `test` | Adding/updating tests | - | - |
| `build` | Build system/dependencies | - | Build |
| `ci` | CI configuration | - | CI |
| `chore` | Maintenance tasks | - | - |
| `revert` | Revert previous commit | PATCH | Reverts |

## Scopes (Project-Specific)

Define scopes based on your services:

```
┌─────────────────────────────────────────────────────────────────┐
│                    RECOMMENDED SCOPES                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Backend Services:                                              │
│  ─────────────────                                              │
│  api        → Spring Boot REST API                              │
│  auth       → Authentication/Authorization                      │
│  db         → Database migrations/queries                       │
│  fastapi    → FastAPI service                                   │
│                                                                 │
│  Frontend:                                                      │
│  ─────────                                                      │
│  ui         → UI components                                     │
│  pages      → Next.js pages                                     │
│  hooks      → React hooks                                       │
│  store      → State management                                  │
│                                                                 │
│  Infrastructure:                                                │
│  ──────────────                                                 │
│  ci         → CI/CD pipelines                                   │
│  docker     → Dockerfiles/compose                               │
│  k8s        → Kubernetes manifests                              │
│  deps       → Dependencies                                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Examples

### Good Commits

```bash
# Feature with scope
feat(auth): add OAuth2 Google login integration

# Bug fix with ticket reference
fix(api): resolve null pointer in user service

Handles edge case when user profile is incomplete.

Closes: PROJ-456

# Breaking change
feat(api)!: migrate to v2 response format

BREAKING CHANGE: All API responses now use camelCase keys.
Migration guide available in docs/migration-v2.md

# Performance improvement
perf(db): add index on users.email column

Query time reduced from 200ms to 15ms.

# Multiple scopes (rare, use sparingly)
feat(api,auth): implement role-based access control
```

### Bad Commits (Don't Do This)

```bash
# ❌ No type
"fixed the bug"

# ❌ Past tense
"feat(auth): added login"

# ❌ Too vague
"fix: updates"

# ❌ No scope when it's obvious
"feat: add user authentication to Spring API"
# Should be: feat(auth): add user authentication

# ❌ Mixing concerns
"feat(api): add endpoint and fix tests and update docs"
# Should be: 3 separate commits
```

## Enforcing Convention

### Git Hooks (commitlint)

Create `.husky/commit-msg`:

```bash
#!/bin/sh
npx --no -- commitlint --edit $1
```

Create `commitlint.config.js`:

```javascript
module.exports = {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'type-enum': [
      2,
      'always',
      [
        'feat',
        'fix',
        'docs',
        'style',
        'refactor',
        'perf',
        'test',
        'build',
        'ci',
        'chore',
        'revert',
      ],
    ],
    'scope-enum': [
      2,
      'always',
      [
        'api',
        'auth',
        'db',
        'fastapi',
        'ui',
        'pages',
        'hooks',
        'store',
        'ci',
        'docker',
        'k8s',
        'deps',
      ],
    ],
    'subject-case': [2, 'always', 'lower-case'],
    'subject-empty': [2, 'never'],
    'type-empty': [2, 'never'],
  },
};
```

### GitLab CI Validation

Add to `.gitlab-ci.yml`:

```yaml
validate-commits:
  stage: .pre
  image: node:20-alpine
  script:
    - npm install -g @commitlint/cli @commitlint/config-conventional
    - |
      if [ "$CI_MERGE_REQUEST_IID" ]; then
        git fetch origin $CI_MERGE_REQUEST_TARGET_BRANCH_NAME
        npx commitlint --from origin/$CI_MERGE_REQUEST_TARGET_BRANCH_NAME --to HEAD
      fi
  rules:
    - if: $CI_MERGE_REQUEST_IID
```

## Version Bumping Logic

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      SEMANTIC VERSION BUMPING                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Current Version: 1.2.3                                                     │
│                   │ │ │                                                     │
│                   │ │ └─── PATCH (bug fixes)                                │
│                   │ └───── MINOR (new features)                             │
│                   └─────── MAJOR (breaking changes)                         │
│                                                                             │
│  ───────────────────────────────────────────────────────────────────────    │
│                                                                             │
│  Commits since last tag:                  Next Version:                     │
│  ──────────────────────                   ─────────────                     │
│                                                                             │
│  fix(api): resolve timeout      ────────► 1.2.4 (PATCH)                     │
│                                                                             │
│  feat(auth): add SSO            ────────► 1.3.0 (MINOR)                     │
│                                                                             │
│  feat(api)!: new response       ────────► 2.0.0 (MAJOR)                     │
│  BREAKING CHANGE: ...                                                       │
│                                                                             │
│  ───────────────────────────────────────────────────────────────────────    │
│                                                                             │
│  Priority: MAJOR > MINOR > PATCH                                            │
│  If any commit has BREAKING CHANGE → MAJOR bump                             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────────┐
│                    COMMIT CHEAT SHEET                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  FORMAT:  <type>(<scope>): <subject>                            │
│                                                                 │
│  TYPES:   feat fix docs style refactor perf test build ci chore│
│                                                                 │
│  RULES:   ✓ Imperative mood ("add" not "added")                 │
│           ✓ Lowercase subject                                   │
│           ✓ No period at end                                    │
│           ✓ Max 72 chars for subject                            │
│           ✓ Blank line before body                              │
│           ✓ Reference tickets in footer                         │
│                                                                 │
│  BREAKING: Add ! after type or BREAKING CHANGE: in footer       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
