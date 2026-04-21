# Example Prompt — Phase 2: Discovery

## When to use

After Intake is approved. Claude will verify the gate before proceeding.

## Example

```
/discover "Research auth patterns, notification delivery options, and GDPR data retention requirements for a volunteer club shift logger"
```

## What happens

1. Claude runs `gate-check` (Intake must be APPROVED)
2. Delegates research to `discovery-agent` (Sonnet)
3. Agent evaluates ≥3 alternatives, documents constraints, lists risks
4. Claude presents the discovery report (max 30 lines)
5. You review, request changes, or approve
6. On approval, `docs/discovery-report.md` is finalized and state updated

## Tips

- You can also run `/discover` with no arguments — Claude will infer scope from the intake brief
- Ask for specific research: "also look into offline-first options"
- If the report is too long, Claude will compress it — ask for detail on specific sections if needed

## You'll know it worked when

`docs/discovery-report.md` exists and `docs/00-project-state/current-phase.md` shows `Status: APPROVED`
