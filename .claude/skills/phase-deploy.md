---
name: phase-deploy
description: Deploy phase skill. Delegates to deployment-agent (Haiku). Staging must be approved before prod. Writes runbook and deploy log.
---

# Phase: Deploy

**Announce:** "Starting Deploy phase. Staging must be approved before any production deploy."

## Inputs Required

- Approved `docs/test-report.md`
- Target: `staging` or `prod`

## Pre-Check

Run `gate-check` routine. Confirm Test status is APPROVED. If not, stop.

## Staging Deploy

1. Confirm `docs/deployment-runbook.md` exists and is filled in
2. Delegate to `deployment-agent` with: target=staging, runbook path
3. Receive deploy log summary (5 lines)
4. Present smoke test results to user
5. Ask: "Staging looks good? Approve to proceed to production."

## Production Deploy

Only after user explicitly approves staging:
1. Delegate to `deployment-agent` with: target=prod, runbook path
2. Receive deploy log and health check summary
3. Report result

## On Success

1. Update `docs/00-project-state/current-phase.md`:
   ```
   Phase: Deploy
   Status: COMPLETE
   Deployed: [date]
   Next: Operate
   ```
2. Announce: "Deployed to production. Use /status or /operate to manage the live system."

## If Deploy Fails

1. deployment-agent executes rollback automatically
2. Report failure and rollback status to user
3. Do NOT retry without instruction
