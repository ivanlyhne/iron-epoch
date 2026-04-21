# Deployment Runbook

Date: YYYY-MM-DD
Version: 1.0

## Environments

| Env | URL | Branch | Deploy method |
|-----|-----|--------|---------------|
| Staging | [url] | [branch] | [command] |
| Production | [url] | [branch] | [command] |

## Pre-Deploy Checklist

- [ ] Tests passing (see test-report.md)
- [ ] Security review approved (see security-review.md)
- [ ] Rollback plan written (see below)
- [ ] Stakeholders notified

## Staging Deploy

```bash
[deploy commands]
```

## Smoke Tests (Staging)

- [ ] Service responds at [url]
- [ ] Auth endpoint returns 200
- [ ] [Key user flow] completes successfully

## Production Deploy

```bash
[deploy commands]
```

## Smoke Tests (Production)

- [ ] Service responds at [url]
- [ ] Health check: GET /health → 200
- [ ] [Key user flow] completes successfully

## Rollback Plan

```bash
[rollback commands]
```

Rollback trigger: any smoke test fails OR health check returns non-200.
