# Example Prompt — Phase 6: Build

## When to use

After Planning is approved and `src/` is unlocked. Run once per task or milestone.

## Example (single task)

```
/build "Task 1: Worklog create endpoint"
```

## Example (milestone)

```
/build "Milestone 1: Auth and worklog CRUD"
```

## What happens

1. Claude runs `gate-check` (Planning must be APPROVED, src/ unlocked)
2. Delegates one task at a time to `implementation-agent` (Sonnet)
3. Agent writes failing test → runs it → implements → runs again → commits
4. Claude reports: task done, test output, files changed, commit hash
5. Asks: "Continue to next task?"
6. At each milestone: shows git log, test count, asks for milestone approval

## Tips

- Review each milestone before saying "continue" — check the code
- If a test can't be made to pass: the agent stops and reports — don't work around it silently
- Use `/test` after each milestone if you want early feedback on coverage

## Day-to-day rhythm

```
/build "Task 3"          → agent implements, reports
(review the diff)
continue                  → agent moves to Task 4
(repeat through milestone)
/test                     → run coverage + security scan
(review test report)
continue                  → next milestone
```

## You'll know it worked when

All tasks have green tests, commits are on main, and Claude announces "Build complete."
