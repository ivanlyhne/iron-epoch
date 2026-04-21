---
name: phase-operate
description: Operate phase skill. Reads current state, answers status questions, handles incidents, and updates state docs. Ongoing — no exit.
---

# Phase: Operate

**Model:** Haiku (routine), Sonnet (incidents)

**Announce:** "Operate phase active. Reading current project state."

## On /status

1. Read all 5 files in `docs/00-project-state/`
2. Report as compact summary:
   ```
   Phase: [current]
   Status: [last action]
   Open questions: [count] — [top 1 if any]
   Risks: [count] — [top 1 if any]
   Next: [next action]
   ```

## On /operate "<incident or question>"

1. Classify: routine state update | question | incident
2. **Routine (Haiku):** update state docs, report change
3. **Question (Sonnet):** answer from state docs + codebase context
4. **Incident (Sonnet):**
   - Read relevant state docs
   - Investigate `src/` and logs
   - Propose fix
   - Wait for approval before applying

## State Update Protocol

After any state change:
1. Update the relevant file in `docs/00-project-state/`
2. Keep each file ≤10 lines
3. Compress — remove stale entries
4. Run `gate-check` if a phase boundary is involved

## Rules

- Never modify `src/` without going back through Planning → Build → Test
- Never deploy without going back through Test → Deploy
- Keep all state files ≤10 lines — compress ruthlessly
