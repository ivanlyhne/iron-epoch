---
name: phase-requirements
description: Requirements phase skill. Uses Opus to translate approved design into numbered, testable requirements. Iterates until approved.
---

# Phase: Requirements

**Announce:** "Starting Requirements phase. I'll translate the approved design into numbered, testable requirements."

## Inputs Required

- Approved `docs/design-proposal.md`

## Pre-Check

Run `gate-check` routine. Confirm Design status is APPROVED. If not, stop.

## Model

Use **Opus** for this phase — requirement synthesis and edge case detection require deep reasoning.

## Your Task

Translate every element of the approved design into requirements using this format:

```markdown
# Requirements Spec

## Functional Requirements
- FR-001: [Subject] SHALL [action] [condition]
- FR-002: ...

## Non-Functional Requirements
- NFR-001: [Quality attribute] — [measurable criterion]

## Edge Cases
- EC-001: [scenario] — [expected behavior]

## Acceptance Criteria
- AC-001 (FR-001): [testable statement]
```

Rules for requirements:
- Each requirement is testable (can write a failing test for it)
- Each requirement traces to a design element
- No implementation details — WHAT, not HOW

## Iteration Rule

Present draft. Ask: "Any requirements missing, wrong, or unclear?"
Revise until explicit approval.

## On Approval

1. Save to `docs/requirements-spec.md`
2. Update `docs/00-project-state/current-phase.md`:
   ```
   Phase: Requirements
   Status: APPROVED
   Approved: [date]
   Next: Planning
   ```
3. Update `docs/00-project-state/next-actions.md`:
   ```
   Run /plan to create the implementation plan.
   ```
4. Announce: "Requirements approved. Run /plan to begin Planning."
