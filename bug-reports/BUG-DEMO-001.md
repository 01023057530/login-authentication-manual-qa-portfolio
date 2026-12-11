# BUG-DEMO-001 — Previously viewed protected content remains visible after logout

- **Environment:** DemoPortal fictional demo; desktop browser (illustrative)
- **Category:** Security / session handling
- **Sample severity:** High
- **Sample priority:** High
- **Status:** Sample Open (simulated; not a real defect)

## Scenario — Given / When / Then

**Given** a user has successfully signed in and opened a protected dashboard,  
**When** the user logs out and then uses the browser Back button to return to the dashboard,  
**Then (expected)** protected content should not be exposed after logout; access to protected resources must remain denied.

**Then (observed sample)** previously viewed protected content remains visible after using Back in this fictional example.

## Reproduction steps

1. Sign in using a fictional active account.
2. Open the protected dashboard.
3. Select Logout.
4. Press the browser Back button.

## Notes

This is a simulated example. In a real investigation, verify whether the content is merely displayed from browser cache or whether protected data can still be retrieved from the server. Confirm the application's security requirements and capture evidence before filing a real defect.
