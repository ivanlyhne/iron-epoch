# Example Prompt — Phase 8: Deploy

## When to use

After Test is approved. Always deploy staging first.

## Example (staging)

```
/deploy staging
```

## Example (production — only after staging approved)

```
/deploy prod
```

## What happens

1. Claude runs `gate-check` (Test must be APPROVED)
2. Reads `docs/deployment-runbook.md` for environment steps
3. Delegates to `deployment-agent` (Haiku): executes deploy commands, runs smoke tests
4. Reports: environment, timestamp, smoke test results
5. Waits for your explicit staging approval before touching prod

## Before Your First Deploy

Fill in `docs/deployment-runbook.md`:
- Staging and prod URLs
- Deploy commands (e.g., `vercel deploy`, `fly deploy`, `ssh + pm2`)
- Smoke test URLs and expected responses
- Rollback commands

## Safety Rules

- Production deploy never happens without explicit staging approval
- If any smoke test fails: rollback executes automatically
- Deployment agent does NOT retry without your instruction

## You'll know it worked when

`docs/deploy-log.md` shows all smoke tests passing and `current-phase.md` shows `Status: COMPLETE`
