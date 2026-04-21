# Example Prompt — Phase 9: Operate

## When to use

After a successful production deploy. This phase is ongoing — no exit.

## Check current status

```
/status
```

Output example:
```
Phase: Operate
Status: LIVE since 2026-04-22
Open questions: 1 — "Should we add CSV export?"
Risks: 1 — Medium: "SMTP provider rate limit on high volume"
Next action: No action required — system is stable
```

## Handle an incident

```
/operate "Users are reporting 500 errors on the /logs endpoint since 14:00"
```

Claude will: read state docs → investigate src/ and logs → propose fix → wait for your approval.

## Answer a question

```
/operate "What GDPR retention policy is currently active?"
```

Claude will: read state docs → answer from current implementation context.

## Request a state update

```
/operate "Mark risk #1 as resolved — we upgraded the SMTP plan"
```

Claude will: update `docs/00-project-state/risks.md`, compress to ≤10 lines, confirm.

## Tips

- Run `/status` at the start of any new session to reorient
- Any new feature request → start a new Intake: `/intake "Add CSV export to the log list"`
- Never modify src/ directly in Operate — always go through Planning → Build → Test
- Use `/clear` before starting a new phase to reset context
