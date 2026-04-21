---
name: phase-intake
description: Intake phase skill. Captures and clarifies the user's request into a structured brief. Iterates until user approves before advancing.
---

# Phase: Intake

**Announce:** "Starting Intake phase. I'll capture and clarify the request into a structured brief."

## Inputs Required

- User's request (free text, notes, voice transcript, or message)

## Your Task

Fill in the intake brief template below from the user's request. Ask clarifying questions for any field you cannot confidently fill.

```markdown
# Intake Brief

**Problem statement:** [One sentence — what pain does this solve?]
**Who is affected:** [Stakeholders / user types]
**Why now:** [What triggered this request?]
**Success looks like:** [Measurable outcome when done]
**Out of scope:** [Explicit exclusions]
**Constraints:** [Tech, time, budget, compliance, team size]
**Open questions:** [What you still need answered]
```

## Iteration Rule

After presenting the draft brief, ask: "Anything to change before I lock this in?"
Revise and re-present until the user gives explicit approval ("looks good", "approved", "yes").

## On Approval

1. Save the brief to `docs/intake-brief.md`
2. Run the `gate-check` routine to confirm gate is clear
3. Update `docs/00-project-state/current-phase.md`:
   ```
   Phase: Intake
   Status: APPROVED
   Approved: [date]
   Next: Discovery
   ```
4. Update `docs/00-project-state/next-actions.md`:
   ```
   Run /discover to start the Discovery phase.
   ```
5. Announce: "Intake approved. Run /discover to begin Discovery."

## Do NOT

- Auto-advance to Discovery
- Write any product code
- Make assumptions about missing constraint fields — ask instead
