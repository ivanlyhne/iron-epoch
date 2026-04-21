# Example Prompt — Phase 4: Requirements

## When to use

After Design is approved. Opus runs this phase — it takes a minute or two.

## Example

```
/requirements
```

## What happens

1. Claude runs `gate-check` (Design must be APPROVED)
2. Reads `docs/design-proposal.md` (path only — not full content)
3. Opus translates every design element into numbered, testable requirements (FR, NFR, edge cases, acceptance criteria)
4. Presents requirements spec
5. You review — request additions, clarifications, or removals
6. On approval, `docs/requirements-spec.md` is finalized

## Tips

- Requirements must be testable: "The system SHALL display X when Y" — not "the system should be fast"
- Ask Opus to add edge cases: "add a requirement for what happens if the email fails to send"
- Every requirement becomes a test later — keep them precise

## Example output

```
FR-001: The system SHALL allow an authenticated member to create a worklog entry with: date, duration, description, club.
FR-002: The system SHALL send an email notification to all active Klubledere within 60 seconds of a worklog being created.
NFR-001: Security — all write operations SHALL require AAL2 (MFA verified) authentication.
EC-001: If SMTP delivery fails, the system SHALL log the error and retry once after 30 seconds.
```

## You'll know it worked when

`docs/requirements-spec.md` shows `Status: APPROVED`
