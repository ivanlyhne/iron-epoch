The user has explicitly approved the current phase output.

1. Run the gate-check routine to confirm the current phase is in progress
2. Read docs/00-project-state/current-phase.md to identify the current phase
3. Use the update-state routine to mark the current phase as APPROVED
4. Update docs/00-project-state/next-actions.md with the next command to run
5. Announce: "[Phase] approved. Run /[next-command] to continue."

Note: $ARGUMENTS (optional) — if the user specifies a phase name, approve that phase explicitly.
