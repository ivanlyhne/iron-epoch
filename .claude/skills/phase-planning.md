---
name: phase-planning
description: Planning phase skill. Delegates to planning-agent to break requirements into TDD tasks. Iterates until approved. No code written until this gate passes.
---

# Phase: Planning

**Announce:** "Starting Planning phase. I'll break requirements into TDD implementation tasks. No code is written until this plan is approved."

## Inputs Required

- Approved `docs/requirements-spec.md`

## Pre-Check

Run `gate-check` routine. Confirm Requirements status is APPROVED. If not, stop.

## Your Task

1. Pass `docs/requirements-spec.md` path + summary to `planning-agent`
2. planning-agent writes `docs/implementation-plan.md`
3. For architecture decisions needed during planning: delegate to `architecture-agent`
4. Present plan to user
5. Ask: "Any tasks missing, unclear, or wrongly scoped?"

## Iteration Rule

Each user message = one planning revision. Pass only the delta (what to change) to planning-agent.
Repeat until explicit approval.

## On Approval

1. Update `docs/00-project-state/current-phase.md`:
   ```
   Phase: Planning
   Status: APPROVED
   Approved: [date]
   Next: Build
   ALL GATES PASSED — src/ is now unlocked
   ```
2. Update `docs/00-project-state/next-actions.md`:
   ```
   Run /build "<task number or milestone>" to begin implementation.
   ```
3. Announce: "Planning approved. All gates cleared — src/ is now unlocked. Run /build to begin."

## Do NOT

- Write any product code
- Create any files in src/
- Auto-advance to Build
