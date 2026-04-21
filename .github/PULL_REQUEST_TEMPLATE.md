## Phase & Task

**Phase:** Build | Test | Deploy | Hotfix
**Task:** [Task N from implementation-plan.md or "N/A"]
**Requirement(s):** [FR-NNN or "N/A"]

## What changed

- [one line per file or logical change]

## Test evidence

- [ ] Unit tests pass: `[test command and output]`
- [ ] Coverage: [N%] (must be ≥80%)
- [ ] No new linter errors

## Security checklist

- [ ] No secrets or credentials in diff
- [ ] No new SQL constructed from user input
- [ ] No new unvalidated user data passed to HTML/shell

## Gate check

- [ ] This PR does NOT modify `src/` before Planning is approved
- [ ] No features added beyond the task scope
- [ ] Commit messages follow: `type: description` (feat / fix / test / chore / docs)

## Notes

[Anything the reviewer should know — tradeoffs made, things deferred, edge cases not covered]
