---
name: phase-design
description: Design phase skill. Delegates to design-agent (Sonnet) and architecture-agent (Opus) for complex tradeoffs. Iterates until user approves.
---

# Phase: Design

**Announce:** "Starting Design phase. I'll propose UI/UX, system shape, and data models for your approval."

## Inputs Required

- Approved `docs/discovery-report.md`

## Pre-Check

Run `gate-check` routine. Confirm Discovery status is APPROVED. If not, stop.

## Your Task

1. Read summary of `docs/discovery-report.md`
2. Delegate to `design-agent` with: topic, key constraints, discovery recommendation
3. design-agent writes `docs/design-proposal.md`
4. For any complex tradeoff (>2 valid options with long-term consequences): delegate to `architecture-agent` to produce an ADR
5. Present proposal to user
6. Ask: "Any changes to the design before I lock it in?"

## Iteration Rule

Each user message = one refinement iteration. Pass only the user's feedback (not full doc) to design-agent.
Repeat until user gives explicit approval.

## On Approval

1. Mark `docs/design-proposal.md` status as APPROVED
2. Update `docs/00-project-state/current-phase.md`:
   ```
   Phase: Design
   Status: APPROVED
   Approved: [date]
   Next: Requirements
   ```
3. Update `docs/00-project-state/next-actions.md`:
   ```
   Run /requirements to extract the requirements spec.
   ```
4. Announce: "Design approved. Run /requirements to begin Requirements."

## Do NOT

- Auto-advance to Requirements
- Write any product code
- Generate SQL, API code, or implementation — only models and shapes
