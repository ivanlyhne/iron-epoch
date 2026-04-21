# Branch Naming Guide

## Pattern

```
<type>/<phase>-<short-description>
```

## Types

| Type | Use for |
|------|---------|
| `feat` | New feature from Build phase |
| `fix` | Bug fix (hotfix or scheduled) |
| `docs` | Documentation only |
| `chore` | Tooling, config, scaffolding |
| `test` | Test additions or fixes |
| `security` | Security fix |

## Phase tokens

| Phase | Token |
|-------|-------|
| Build | `build` |
| Test | `test` |
| Deploy | `deploy` |
| Hotfix | `hotfix` |
| Planning | `plan` |

## Examples

```
feat/build-worklog-crud
fix/hotfix-email-500-error
docs/requirements-v2
chore/deploy-staging-runbook
security/fix-idor-worklog-rls
```

## Rules

- Use lowercase and hyphens only — no spaces, no underscores, no slashes except the type separator
- Max 50 characters
- `main` is the protected branch — never commit directly
- Delete branches after merging
