# Test Summary: Fuel Station Management Web App

**Client:** Private client (anonymised) · **Version:** v1.3 · **Period:** March 2026 · **Role:** QA tester

## What I did

I tested a multi-branch fuel station management web app before it went to user acceptance testing. I wrote 100 test cases from the client's requirements and ran them over three cycles. Each cycle produced a report with a go/no-go verdict, a prioritised fix list and a retest of open bugs.

## Results (final cycle)

| Status | Count |
|--------|-------|
| ✅ Pass | 47 |
| ❌ Fail | 14 |
| ⚠️ Blocked | 9 |
| ⏭️ Skipped (missing credentials or test data) | 17 |
| ⚠️ Partial | 2 |
| 🔄 In progress | 1 |
| 🚫 N/A (role not in system) | 3 |
| 🔲 Not run | 7 |
| **Total** | **100** (93 actioned) |

## Defects

**43 defects logged:**

| Severity | Count |
|----------|-------|
| 🔴 Critical | 6 |
| 🟠 High | 18 |
| 🟡 Medium | 16 |
| 🔵 Low | 2 |
| ❓ Needs clarification | 1 |

Over the three cycles the count went from 25 defects after the first 50 cases to 43 once all 100 had been actioned. Each cycle retested earlier bugs and carried open ones forward.

**Where the defects clustered:**
- **Access control.** Most Critical issues came from one root cause: some role permissions were enforced in the UI but not on the server.
- **Pricing.** Scheduled prices never activated, one branch's edit overwrote other branches' prices, and margin values were not saved.
- **Operations.** The pump reading page crashed, and the tank overflow check ignored current stock.
- **Validation and error handling.** Rules differed between screens, there was no maximum input length, generic "failed" messages gave no reason, and internal error codes were shown to users.

The eight best-documented defects are in [bug-reports.md](bug-reports.md).

## Security findings

Security results are given as a summary only. No payloads, affected pages or reproduction steps are included.

- **Stored XSS in text input fields.** In an early cycle, script entered in a form field ran when other users viewed the page. I reported it as Critical. Retesting in a later cycle confirmed that scripts no longer ran. A lower-severity follow-up was raised because the stored markup still appeared as visible text.
- **SQL injection.** Checked across all forms. The app uses parameterised queries and no injection succeeded.
- **Access control.** Several role-permission gaps were reported as Critical, with a recommendation to audit server-side permission checks on every route.

## Outcome

- Final verdict: **not ready for production** until the Critical issues are fixed. I recommended an RBAC audit and a fix-then-retest cycle focused on security and permission cases.
- Blocked and skipped cases were listed with their causes (missing Site Admin credentials, one organisation in the test environment, test data still to be seeded), so the next cycle could start straight away.

## Skills shown

Test design from requirements · role-based access testing · boundary and negative testing · exploratory testing · security testing basics (XSS, SQLi, CSRF, URL tampering) · defect reporting and triage · test reporting and go/no-go recommendations
