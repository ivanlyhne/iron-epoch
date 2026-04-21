---
name: phase-build
description: Build phase skill. Delegates task execution to implementation-agent (TDD). Reports after each milestone. src/ is only written here.
---

# Phase: Build

**Announce:** "Starting Build phase. I'll implement task-by-task using TDD and report after each milestone."

## Inputs Required

- Approved `docs/implementation-plan.md`
- Task number or milestone name

## Pre-Check

Run `gate-check` routine. Confirm Planning status is APPROVED and `src/` is unlocked. If not, stop.

## Per-Task Process

1. Pass task number + file paths to `implementation-agent`
2. implementation-agent: writes failing test → runs it → implements → runs it again → commits
3. Receive task result (5-line summary: task, files changed, test output, commit hash)
4. Report result to user
5. Ask: "Continue to next task?" (do NOT auto-proceed)

## Milestone Review

After completing each milestone (group of related tasks):
1. Run `git log --oneline -10` to show recent commits
2. Run tests and report pass/fail count
3. Ask: "Milestone complete. Review the output above — ready to continue to the next milestone?"

## Rules

- ONE task at a time — never batch multiple tasks into one agent call
- Never write code outside the task scope
- Never skip tests
- Always commit after each task
- Never push without telling the user
- If a task fails 2 times: stop and report — do not guess

## On Milestone Approval

User says: "continue" or "next"
→ proceed to next task

## On All Tasks Complete

1. Update `docs/00-project-state/current-phase.md`:
   ```
   Phase: Build
   Status: APPROVED
   Next: Test
   ```
2. Announce: "Build complete. Run /test to start the Test phase."
