# Example Prompt — Phase 7: Test

## When to use

After Build is complete (all tasks done, tests passing locally). Run before any deploy.

## Example

```
/test
```

## Example (scoped)

```
/test "integration and E2E only — skip unit rerun"
```

## What happens

1. Claude runs `gate-check` (Build must be APPROVED)
2. Delegates to `testing-agent` (Sonnet): runs full suite, measures coverage
3. Delegates to `security-agent` (Opus): OWASP Top 10, secrets scan, dependency audit
4. Combines summaries into `docs/test-report.md`
5. Reports findings with gate decision

## Gate Rules

- Critical or High security findings → gate BLOCKED
- Coverage <80% → gate BLOCKED
- Medium/Low issues → documented, may be deferred with your approval

## Tips

- If coverage is below 80%: ask which areas are uncovered, then `/build "add tests for [area]"`
- If a Critical security finding appears: it must be fixed before Deploy — no exceptions
- You can approve deferring Medium/Low issues: "accept finding #2 as known risk, document it"

## You'll know it worked when

`docs/test-report.md` shows `Gate Decision: PASS` and `current-phase.md` shows `Status: APPROVED`
