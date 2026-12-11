# BUG-DEMO-002 — No actionable message is displayed after Google sign-in is denied

- **Environment:** DemoPortal fictional demo; provider denial simulated
- **Category:** Integration / usability
- **Sample severity:** Medium
- **Sample priority:** Medium
- **Status:** Sample Open (simulated; not a real defect)

## Scenario — Given / When / Then

**Given** Google sign-in is supported and configured for the application,  
**When** the user selects **Continue with Google** and the identity provider denies the sign-in request,  
**Then (expected)** the application should display a clear, safe message explaining that sign-in could not be completed and provide an appropriate retry or alternative sign-in path.

**Then (observed sample)** the provider denies access, but no actionable message is displayed in this fictional example.

## Reproduction steps

1. Open the fictional login page.
2. Select **Continue with Google**.
3. Simulate an access-denied response from the identity provider.
4. Observe the application response.

## Notes

This report assumes Google sign-in is an approved feature. Confirm feature scope and expected error-handling requirements before treating this as a defect in a real application.
