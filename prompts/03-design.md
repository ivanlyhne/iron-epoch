# Example Prompt — Phase 3: Design

## When to use

After Discovery is approved. This phase iterates — expect 2–4 rounds of feedback.

## Example (first run)

```
/design "Propose the UI layout, data model, and API shape for the shift logging tool"
```

## Example (iteration)

```
The log list needs a date range filter. Also the notification email should show the log summary, not just a link.
```

## What happens

1. Claude runs `gate-check` (Discovery must be APPROVED)
2. Delegates to `design-agent` (Sonnet); Opus called for architecture tradeoffs
3. Agent produces a design proposal: system shape, data models, UI sketches, API surface
4. Claude presents proposal — status: DRAFT
5. You give feedback — Claude iterates the design in place
6. When you say "approved" (or similar), `docs/design-proposal.md` is finalized

## Tips

- Be specific in feedback: "move the date filter to the top bar" beats "make it easier to filter"
- If you want to explore a tradeoff (e.g., REST vs. GraphQL), say so — architecture-agent (Opus) will produce an ADR
- Design is markdown/ASCII only — no code is written here

## You'll know it worked when

`docs/design-proposal.md` shows `Status: APPROVED`
