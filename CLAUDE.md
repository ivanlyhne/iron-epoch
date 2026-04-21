# Iron Epoch — Delivery OS

GitHub is the single source of truth. Push after every significant commit.

## Phase Gates

No product code until all four gates are approved, in order:

| # | Phase | Command | Model |
|---|-------|---------|-------|
| 1 | Intake | `/intake` | Haiku |
| 2 | Discovery | `/discover` | Sonnet |
| 3 | Design | `/design` | Sonnet / Opus |
| 4 | Requirements | `/requirements` | Opus |
| 5 | Planning | `/plan` | Sonnet / Opus |
| 6 | Build | `/build` | Sonnet |
| 7 | Test | `/test` | Sonnet / Opus |
| 8 | Deploy | `/deploy` | Haiku / Sonnet |
| 9 | Operate | `/status` | Haiku |

## Rules

1. **No auto-advance.** Iterate within the current phase until the user types explicit approval.
2. **No product code in `src/`** until phases 1–5 are all approved.
3. **Approval gate** before every phase transition — no exceptions.
4. Run tests after every code change. All must pass.
5. Browser-verify UI changes. Provide screenshot proof before marking done.
6. Get design approval before implementing visual changes.
7. Update docs when schema, structure, or features change.
8. Never skip hooks (`--no-verify`, `--no-gpg-sign`, etc.).

## Token Economy

- Orchestrators pass file paths and summaries only — never full document contents.
- Subagents receive only their required files (via `preload` in agent definition).
- Phase outputs: compact markdown summaries, max 30 lines.
- Use `/clear` between phases. Prefer fresh sessions for new phases.

## State

Current state is always in `docs/00-project-state/`. Read it before starting any phase.

## Model Assignment

| Model | Use for |
|-------|---------|
| Haiku | State updates, routing, boilerplate, deploy scripts |
| Sonnet | Discovery, planning, implementation, test writing |
| Opus | Architecture decisions, requirement synthesis, security reviews |

## Skills & Commands

Skills live in `.claude/skills/`. Commands live in `.claude/commands/`.
Agent definitions live in `.claude/agents/`. Templates in `docs/templates/`.
