---
name: phase-discovery
description: Discovery phase skill. Delegates research to discovery-agent. Iterates report until user approves before advancing to Design.
---

# Phase: Discovery

**Announce:** "Starting Discovery phase. I'll research the problem space and produce a discovery report."

## Inputs Required

- Approved `docs/intake-brief.md`

## Pre-Check

Run `gate-check` routine. Confirm Intake status is APPROVED. If not, stop and tell the user to complete Intake first.

## Your Task

1. Read `docs/intake-brief.md`
2. Delegate to `discovery-agent` with a summary of the brief (not the full document)
3. discovery-agent writes `docs/discovery-report.md`
4. Present the report to the user
5. Ask: "Ready to approve this discovery report and move to Design?"

## Iteration Rule

If the user requests changes: give feedback to discovery-agent (summary only), get updated report, re-present.
Repeat until explicit approval.

## On Approval

1. Run `gate-check` routine
2. Update `docs/00-project-state/current-phase.md`:
   ```
   Phase: Discovery
   Status: APPROVED
   Approved: [date]
   Next: Design
   ```
3. Update `docs/00-project-state/open-questions.md` and `risks.md` from report
4. Update `docs/00-project-state/next-actions.md`:
   ```
   Run /design to start the Design phase.
   ```
5. Announce: "Discovery approved. Run /design to begin Design."

## Do NOT

- Auto-advance to Design
- Write any product code
- Pass full documents to discovery-agent — summaries only
