# Example Prompt — Phase 1: Intake

## When to use

Run this at the very start of a new product or feature. Replace the example request with your real one.

## Example

```
/intake "Build a shift logging tool for volunteer club managers. Members log who worked, how long, and what they did. Managers get an email notification on each new log. GDPR-compliant — logs may contain sensitive info. Stack: React + Supabase. Team: 1 developer."
```

## What happens

1. Claude reads your request using the `phase-intake` skill (Haiku model)
2. It fills in the intake brief template and presents it to you
3. You review, request changes, or approve
4. On approval, `docs/intake-brief.md` is written and state is updated
5. Claude tells you to run `/discover` next

## Tips

- The more specific your request, the fewer clarifying questions Claude will ask
- Include: who uses it, what they do, what success looks like, any hard constraints
- You can say "out of scope: X" explicitly — Claude will lock that in

## You'll know it worked when

`docs/intake-brief.md` exists and `docs/00-project-state/current-phase.md` shows `Status: APPROVED`
