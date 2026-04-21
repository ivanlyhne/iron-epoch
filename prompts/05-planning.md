# Example Prompt — Phase 5: Planning

## When to use

After Requirements are approved. This is the last gate before any code is written.

## Example

```
/plan
```

## What happens

1. Claude runs `gate-check` (Requirements must be APPROVED)
2. Delegates to `planning-agent` (Sonnet) — passes requirements path + summary
3. Agent breaks every requirement into TDD tasks: failing test → implement → pass → commit
4. Claude presents the implementation plan
5. You review — add, remove, or reorder tasks
6. On approval: `docs/implementation-plan.md` is finalized and `src/` is unlocked

## Tips

- Each task should take 15–30 minutes max — if a task feels too big, ask to split it
- Check that every FR has at least one task
- Ask for a specific tech stack if planning-agent doesn't know it: "use Vitest for tests, not Jest"

## Example output

```
### Task 1: Worklog create endpoint

Files:
- Create: src/api/worklogs.ts
- Test: tests/api/worklogs.test.ts

Step 1: Write failing test
  test('POST /worklogs creates entry', async () => { ... })

Step 2: Run — expect FAIL
  npx vitest run tests/api/worklogs.test.ts

Step 3: Implement minimal handler
  ...

Step 4: Run — expect PASS
Step 5: git commit -m "feat: worklog create endpoint"
```

## You'll know it worked when

`docs/implementation-plan.md` shows `Status: APPROVED` and `current-phase.md` says `src/ is now unlocked`
