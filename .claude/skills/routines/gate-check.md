---
name: gate-check
description: Routine that verifies the current phase gate is clear before any phase advance. Called by every phase skill on approval.
---

# Routine: Gate Check

**Model:** Haiku

## Steps

1. Read `docs/00-project-state/current-phase.md`
2. Extract current phase and status
3. Check the phase sequence:
   ```
   Intake → Discovery → Design → Requirements → Planning → Build → Test → Deploy → Operate
   ```
4. Confirm: previous phase status is APPROVED before allowing current phase to advance

## Output

Return one of:
- `GATE CLEAR — [previous phase] is APPROVED. Proceed.`
- `GATE BLOCKED — [previous phase] is not approved. Complete [phase] before advancing.`

## Special Cases

- Build phase additionally checks: all of Intake, Discovery, Design, Requirements, Planning must be APPROVED
- If `docs/00-project-state/current-phase.md` does not exist: return `GATE CLEAR — no prior phase (first run)`

## Usage

Call this routine at:
- The start of any phase (pre-check)
- Before writing any approval update
- Before unlocking `src/`
