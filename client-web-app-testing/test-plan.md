# Test Plan: Fuel Station Management Web App

| Field | Details |
|-------|---------|
| **Product** | Multi-branch fuel station management web app (private client, anonymised) |
| **Version under test** | v1.3 |
| **Test type** | Manual functional, negative, boundary, exploratory, security and access control |
| **Period** | March 2026, three test cycles |
| **Tester** | Samuel Ebisemiju |

---

## 1. Objective

Check that the app is ready for user acceptance testing (UAT). That means confirming that core business workflows work end to end, every role can reach exactly what it should and nothing more, and input is validated safely. Every defect is reported with enough detail for developers to reproduce and fix it.

## 2. About the product

The app lets fuel retail companies manage organisations, branches, users, storage tanks, pumps, product pricing, deliveries, daily readings and reconciliation. It has five roles:

| Role | Scope |
|------|-------|
| Site Admin | Whole platform, creates organisations |
| Org Admin | One organisation and all its branches |
| Branch Manager | One branch |
| Supervisor | Branch operations, such as deliveries |
| Fuel Attendant | Shift work: pump and tank readings |

## 3. Scope

### In scope

| # | Area | What is covered |
|---|------|-----------------|
| 1 | Authentication | Phone + password login, first-time password setup, password rules |
| 2 | User management | Create, deactivate and reactivate users, role assignment rules |
| 3 | Organisation management | Creation, uniqueness, onboarding status |
| 4 | Branch management | Creation, branch code format, duplicate handling |
| 5 | End-to-end workflows | Onboarding, daily operations, scheduled pricing, return-to-tank, reconciliation |
| 6 | Edge and boundary cases | Capacity and price limits, concurrent sessions, session expiry, network loss, double submit |
| 7 | Navigation and views | Dashboard, lists and catalogue pages |
| 8 | Security | XSS and SQL injection handling, unauthenticated access, CSRF |
| 9 | Permissions (RBAC) | Each role against the permission model, by UI and by direct URL |
| 10 | Input validation | Required fields, length limits, special and Unicode characters, decimal precision |
| 11 | Operational edge cases | Meter regression, tank overflow, past-dated schedules, calibration |
| 12 | Data integrity | Concurrent writes, ledger consistency, timezone boundaries, invalid IDs |
| 13 | Reporting and export | Date ranges, CSV/PDF/Excel export, empty datasets, pagination, mobile layout |

### Out of scope

- Load and performance testing. Page load times were noted when they were obviously slow, but no load was generated.
- Test automation.
- Browsers other than Chrome.
- Penetration testing. Security checks were limited to common input and access-control cases.

## 4. Approach

- **Requirements-based test cases.** 100 cases were written from the client's QA requirements, each with ID, module, priority, type (positive / negative / boundary / edge), preconditions, steps and expected results.
- **Role-based testing.** Permission cases were run as each role, through the UI and by typing URLs directly, because hidden links do not prove that access is blocked.
- **Exploratory testing** around each failure, to find the boundary of a bug before reporting it. For example, the tank overflow check worked on empty tanks but failed on part-filled ones.
- **Regression.** Bugs from earlier cycles were retested in each new cycle and marked as carried forward if still open.

## 5. Environment

| Item | Details |
|------|---------|
| Application | Client-hosted test environment |
| Browser | Google Chrome (latest) |
| Devices | Desktop, plus responsive check at 375 px width |
| Test data | Test organisation, branches, tanks, pumps and users created for the purpose |
| Tools | Chrome DevTools (network, page source), screen recording for evidence, GitHub Issues for reports |

## 6. Entry and exit criteria

**Entry:** the build is deployed to the test environment, test accounts exist for each role, and requirements are available.

**Exit / go-no-go for UAT:**
- All planned cases actioned, or blocked with a stated reason
- No open Critical defects
- High defects fixed or accepted by the client

## 7. Severity scale

| Severity | Meaning |
|----------|---------|
| 🔴 Critical | Security breach, data exposure, or a core workflow fully blocked |
| 🟠 High | Major feature broken or wrong data, with no reasonable workaround |
| 🟡 Medium | Feature works but with wrong behaviour, poor error handling or UX problems |
| 🔵 Low | Cosmetic or minor inconvenience |
| ❓ Clarification | Behaviour unclear. A question is raised for the product team |

## 8. Risks and constraints

| Risk | Effect | Mitigation |
|------|--------|------------|
| No Site Admin credentials | Organisation-level cases could not run | Marked as skipped and listed for the next cycle |
| One organisation in the test environment | Cross-organisation isolation could not be tested | Marked as skipped. Cross-branch isolation was tested instead |
| Limited operational data | Reconciliation and ledger cases blocked | Asked developers to seed data |
| One blocking crash (pump readings) | Several dependent cases blocked | Reported as Critical and dependent cases linked to it |

## 9. Deliverables

- [Test cases](test-cases.md) (100)
- Test reports per cycle, with bug list, pass/fail table and recommendations. See the [summary](summary.md).
- [Bug reports](bug-reports.md), with steps, actual and expected results, and video or screenshot evidence. Evidence is omitted here for confidentiality.
