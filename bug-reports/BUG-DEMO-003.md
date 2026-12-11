# BUG-DEMO-003 — OTP form accepts an incomplete six-digit code

- **Environment:** DemoPortal fictional demo; OTP flow simulated
- **Category:** Functional / input validation
- **Sample severity:** High
- **Sample priority:** High
- **Status:** Sample Open (simulated; not a real defect)

## Scenario — Given / When / Then

**Given** the user has reached an OTP verification screen that requires a six-digit code,  
**When** the user enters a five-digit code and submits it,  
**Then (expected)** the application should reject the incomplete code, keep authentication incomplete, and display clear validation feedback.

**Then (observed sample)** the fictional example proceeds without a complete six-digit OTP.

## Reproduction steps

1. Enter fictional primary credentials and proceed to the OTP screen.
2. Enter `12345` in the OTP field.
3. Select Submit / Verify.
4. Observe whether verification is accepted or rejected.

## Notes

The six-digit requirement is an assumption for this fictional project. In a real application, confirm the OTP format and validation rules against approved requirements before reporting a defect.
