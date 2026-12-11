# Login & Authentication Testing — Manual QA Portfolio

A fictional manual QA demonstration project showing how I structure test coverage, document expected behavior, and report defects for a login and authentication workflow.

> **Important:** DemoPortal, its accounts, test data, sample execution results, and sample defects are fictional. No live application was tested. `Sample Pass` and `Sample Fail` are illustrative labels, not evidence of real test execution. Expected behavior is based on assumptions for this demonstration and would need to be confirmed against approved requirements in a real project.

## Project overview

**Application:** DemoPortal (fictional web application)  
**Focus:** Login, OTP verification, password reset/change, logout, and session behavior.

### Objectives

- Demonstrate structured manual test case design.
- Cover positive, negative, validation, and session-related scenarios.
- Distinguish expected behavior from illustrative actual results.
- Demonstrate clear, reproducible defect reporting using Given–When–Then (GWT).

## Scope

- Login page and required-field validation
- Valid and invalid credentials
- OTP validation, including incomplete and expired OTP examples
- Password reset and password change
- Logout and protected-page behavior
- Google sign-in denial handling (assuming the integration is in scope)

**Out of scope:** penetration testing, load/performance testing, and verification against a live or production system.

## Repository contents

| File | Description |
|---|---|
| `Login_Authentication_Manual_Testing_Portfolio.xlsx` | Workbook with project overview, test cases, illustrative bug reports, and fictional test data. |
| `bug-reports/BUG-DEMO-001.md` | GWT example: protected content visible after logout using browser Back. |
| `bug-reports/BUG-DEMO-002.md` | GWT example: missing actionable message after Google sign-in denial. |
| `bug-reports/BUG-DEMO-003.md` | GWT example: incomplete OTP accepted in the simulated scenario. |

## Testing approach

1. Review the scenario and define preconditions.
2. Design positive and negative test cases.
3. Define expected results before execution.
4. Record actual results only when a test is genuinely executed.
5. Compare actual behavior with expected behavior and the approved requirements.
6. Document confirmed defects with reproducible steps and supporting evidence.

## Tools and skills demonstrated

- Manual testing and test case design
- Functional and negative testing
- API testing concepts (Postman)
- Database validation concepts (PostgreSQL and MySQL)
- Defect documentation (Jira-style reporting)
- Given–When–Then scenario writing

The tools listed describe skills used or practiced in my QA work; this fictional DemoPortal workbook itself is a documentation sample, not a claim that the application was tested using these tools.

## Bug-report format

Each sample report uses:

- **Title** — concise description of the observable issue.
- **Environment** — where the issue is illustrated.
- **Given** — precondition/context.
- **When** — action that triggers the behavior.
- **Then (Expected)** — behavior required by the assumed requirement.
- **Then (Observed sample)** — illustrative behavior in this fictional example.
- **Severity / Priority** — sample assessment, to be confirmed against impact and team criteria.

## How to review

Start with the **Project Overview** sheet, then review **Test Cases**, **Bug Reports**, and **Test Data** in the workbook. The individual Markdown reports provide expanded GWT examples.

## Disclaimer

This repository is a learning and portfolio artifact. It does not contain proprietary company data, real user information, production credentials, or evidence of testing a real application. Do not treat the simulated defects as real product findings.
