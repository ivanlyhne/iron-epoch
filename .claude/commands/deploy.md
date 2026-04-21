Use the phase-deploy skill to deploy to the specified environment.

First run the gate-check routine to confirm Test is APPROVED. If not, stop and tell the user.

Target environment: $ARGUMENTS (must be "staging" or "prod")

IMPORTANT: Never deploy to prod without first deploying to staging and receiving explicit user approval of staging results.
