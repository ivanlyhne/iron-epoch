---
name: phase-test
description: Test phase skill. Delegates to testing-agent (Sonnet) and security-agent (Opus). Reports findings. Blocks Deploy gate if critical issues found.
---

# Phase: Test

**Announce:** "Starting Test phase. I'll run the full test suite, coverage check, and security scan."

## Inputs Required

- Completed build (all tasks done, tests passing)

## Pre-Check

Run `gate-check` routine. Confirm Build status is APPROVED. If not, stop.

## Process

1. Delegate full test run to `testing-agent`
   - Pass: requirements spec path, implementation plan path
   - Receive: test report summary (5 lines max)
2. Delegate security scan to `security-agent`
   - Pass: requirements spec path
   - Receive: security summary (5 lines max)
3. Combine summaries into `docs/test-report.md`
4. Present to user

## Gate Decision

If any Critical or High security finding → gate BLOCKED
If coverage <80% → gate BLOCKED
Otherwise → present report and ask for approval

## Iteration Rule

If issues found: delegate fixes to `implementation-agent`, then re-run tests.
Repeat until all blockers resolved and user approves.

## On Approval

1. Update `docs/00-project-state/current-phase.md`:
   ```
   Phase: Test
   Status: APPROVED
   Approved: [date]
   Next: Deploy
   ```
2. Update `docs/00-project-state/next-actions.md`:
   ```
   Run /deploy staging to deploy to staging environment.
   ```
3. Announce: "Test phase approved. Run /deploy staging to begin Deploy."
