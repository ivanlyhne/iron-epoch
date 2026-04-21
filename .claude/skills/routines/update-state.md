---
name: update-state
description: Routine for writing compact state updates to docs/00-project-state/. Called after any phase action or approval. Enforces the 10-line limit.
---

# Routine: Update State

**Model:** Haiku

## Purpose

Write or update one or more files in `docs/00-project-state/`. Keep each file ≤10 lines.

## Files

| File | Purpose | Max lines |
|------|---------|-----------|
| `current-phase.md` | Active phase, model, status, dates | 10 |
| `status.md` | Last action, blockers, approval status | 10 |
| `open-questions.md` | Numbered unresolved questions | 10 |
| `risks.md` | Numbered risks with severity | 10 |
| `next-actions.md` | What to do next (command to run) | 10 |

## Rules

1. Read the existing file before writing
2. Preserve accurate entries — remove stale or resolved items
3. Never exceed 10 lines per file
4. Use plain text — no headers, no markdown decoration
5. Date format: YYYY-MM-DD

## Example: current-phase.md

```
Phase: Design
Model: Sonnet / Opus
Status: IN PROGRESS
Started: 2026-04-22
Last action: design-agent produced v1 proposal
Next: User approval → Requirements
```

## Example: next-actions.md

```
Run /requirements to start the Requirements phase.
Intake, Discovery, Design all APPROVED.
```
