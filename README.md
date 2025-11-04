# Enrich Minion QA Assignment

## Overview
This project contains manual and API test cases for the Enrich Minion web app (https://enrichminion.vercel.app).

Modules tested:
- Registration
- Login

Modules not tested:
- Enrichment
- Verification (blocked by backend rate limiting)

---

## Deliverables
- **ui_test_cases.xlsx** → UI test cases for Registration and Login
- **api_test_cases.xlsx** → API test cases for Signup and Login
- **bug_report.md** → Detailed bug logs with root cause (frontend/backend)
- **evidence/** → Screenshots for key bugs

---

## Test Environment
- Browser: Google Chrome (Latest)
- Tools: DevTools Network Console
- Platform: Web (Vercel hosted)

---

## Summary
Due to backend configuration issues (rate limit and OAuth provider disabled), only Signup and Login flows could be tested.  
All findings and limitations are documented in the bug_report.md file.
