---
name: write-artifact
description: Routine for writing and compressing phase output artifacts to docs/. Enforces the 30-line limit for phase outputs.
---

# Routine: Write Artifact

**Model:** Haiku

## Purpose

Receive a subagent's output, compress it if needed, and write it to `docs/` as the canonical phase artifact.

## Rules

1. Phase output artifacts are capped at **30 lines**
2. If the subagent output exceeds 30 lines: summarize — preserve decisions and conclusions, drop elaboration
3. Write to the correct template file (see mapping below)
4. Always include a `Date` and `Status` field at the top

## File Mapping

| Phase | Output file |
|-------|-------------|
| Intake | `docs/intake-brief.md` |
| Discovery | `docs/discovery-report.md` |
| Design | `docs/design-proposal.md` |
| Requirements | `docs/requirements-spec.md` |
| Planning | `docs/implementation-plan.md` |
| Test | `docs/test-report.md` |
| Security | `docs/security-review.md` |
| Deploy | `docs/deploy-log.md` |

## Compression Rules

When compressing to 30 lines:
- Keep all numbered items (requirements, tasks, risks)
- Keep all decision/verdict lines
- Keep all acceptance criteria
- Remove: preamble, explanatory prose, repeated context
- If a section exceeds budget: summarize as "[N items — see full list in [source]"

## After Writing

Return the file path and line count to the caller.
