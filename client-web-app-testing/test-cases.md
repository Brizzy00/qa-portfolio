# Formal Test Cases: Fuel Station Management Web App

**Document Version:** 2.0
**Application:** Multi-branch fuel station management web app (private client, anonymised)
**Environment:** Client test environment (details withheld)
**Date:** March 2026
**Last Updated:** March 2026. Added security, navigation and permission tests, extra validations and edge cases. Statuses updated from the first test session.
**Source:** Derived from the client's QA requirements and the first test session report

---

## Legend

| Field | Description |
|-------|-------------|
| **ID** | Unique test case identifier |
| **Priority** | High / Medium / Low |
| **Type** | Positive / Negative / Boundary / Edge Case |
| **Status** | Not Run / Pass / Fail / Blocked |

---

## Table of Contents

1. [Authentication](#1-authentication)
2. [User Management](#2-user-management)
3. [Organization Management](#3-organization-management)
4. [Branch Management](#4-branch-management)
5. [Workflows (End-to-End)](#5-workflows-end-to-end)
6. [Edge Cases & Boundary Conditions](#6-edge-cases--boundary-conditions)
7. [Navigation & View Tests](#7-navigation--view-tests)
8. [Security Tests](#8-security-tests)
9. [Permissions & Access Control](#9-permissions--access-control)
10. [Input Validation & Data Quality](#10-input-validation--data-quality)
11. [Operations Edge Cases](#11-operations-edge-cases)
12. [Data Integrity & Concurrency](#12-data-integrity--concurrency)
13. [Reporting & Export](#13-reporting--export)

---

## 1. Authentication

### TC-001: Successful Login with Valid Credentials

| Field | Details |
|-------|---------|
| **ID** | TC-001 |
| **Module** | Authentication |
| **Feature** | FR-001 – User Login |
| **Priority** | High |
| **Type** | Positive |
| **Status** | ✅ Pass |

**Preconditions:**
- User account exists and is active (`isActive = true`)
- User has a password set

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Open the login page | Login page displays with phone number field |
| 2 | Enter valid phone number (e.g. `0XXXXXXXXXX` (valid 11-digit test number)) | System accepts input and advances to password field |
| 3 | Enter correct password | Password field accepts input |
| 4 | Click "Login" | User is redirected to `/dashboard` |
| 5 | Verify dashboard is visible | Dashboard loads with correct role-specific content |

**Expected Result:** User successfully logs in and is redirected to the dashboard.

---

### TC-002: Login Fails with Incorrect Password

| Field | Details |
|-------|---------|
| **ID** | TC-002 |
| **Module** | Authentication |
| **Feature** | FR-001 – User Login |
| **Priority** | High |
| **Type** | Negative |
| **Status** | ✅ Pass – error message displayed correctly |

**Preconditions:**
- User account exists and is active

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Open the login page | Login page displays |
| 2 | Enter valid phone number | System accepts and advances |
| 3 | Enter an **incorrect** password | Password field accepts input |
| 4 | Click "Login" | Login attempt fails |
| 5 | Check error message | Error message reads: "Invalid password" or "Invalid phone number or password" |

**Expected Result:** Login is rejected; error message is displayed inline. User remains on login page.

---

### TC-003: Login Fails – Phone Number Not Found

| Field | Details |
|-------|---------|
| **ID** | TC-003 |
| **Module** | Authentication |
| **Feature** | FR-001 – User Login |
| **Priority** | High |
| **Type** | Negative |
| **Status** | ✅ Pass |

**Preconditions:** None

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Open the login page | Login page displays |
| 2 | Enter a phone number that does not exist in the system | Field accepts input |
| 3 | Click "Next" or submit the phone step | System returns error |
| 4 | Check error message | Error reads: "No account found with this phone number" |

**Expected Result:** Login is rejected at the phone step with appropriate error message.

---

### TC-004: Login Fails – Account Inactive

| Field | Details |
|-------|---------|
| **ID** | TC-004 |
| **Module** | Authentication |
| **Feature** | FR-001 – User Login |
| **Priority** | High |
| **Type** | Negative |
| **Status** | ✅ Pass |

**Preconditions:**
- User account exists with `isActive = false`

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Open the login page | Login page displays |
| 2 | Enter phone number of the inactive account | Field accepts input |
| 3 | Enter the correct password | Field accepts input |
| 4 | Click "Login" | Login is rejected |
| 5 | Check error message | Error reads: "Account is inactive. Please contact an administrator." |

**Expected Result:** Login is blocked; account inactive error message displayed.

---

### TC-005: Login with Phone Number at Min Length (10 digits)

| Field | Details |
|-------|---------|
| **ID** | TC-005 |
| **Module** | Authentication |
| **Feature** | FR-001 – User Login |
| **Priority** | Medium |
| **Type** | Boundary |
| **Status** | ✅ Pass |

**Preconditions:**
- A user account exists with a 10-digit phone number

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Enter 10-digit phone number | Field accepts input (minimum valid length) |
| 2 | Enter correct password | Field accepts input |
| 3 | Click "Login" | User logs in successfully |

**Expected Result:** 10-digit phone is accepted as valid; login succeeds.

---

### TC-006: Login Fails – Phone Number Too Short (9 digits)

| Field | Details |
|-------|---------|
| **ID** | TC-006 |
| **Module** | Authentication |
| **Feature** | FR-001 – User Login |
| **Priority** | Medium |
| **Type** | Boundary |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Enter a 9-digit phone number | Field accepts input |
| 2 | Click "Next" / submit | Validation error appears |
| 3 | Check error | Error indicates phone number is too short / invalid format |

**Expected Result:** 9-digit phone is rejected with a validation error.

---

### TC-007: New User Redirected to Password Setup

| Field | Details |
|-------|---------|
| **ID** | TC-007 |
| **Module** | Authentication |
| **Feature** | FR-002 – Password Setup |
| **Priority** | High |
| **Type** | Positive |
| **Status** | ✅ Pass |

**Preconditions:**
- User account exists with `requiresPasswordSetup = true`

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Log in with the new user's phone (no password set) | System detects setup required |
| 2 | Check redirect URL | User is sent to `/setup-password` |
| 3 | Enter a valid new password (e.g. `newpass1`) | Field accepts input |
| 4 | Confirm password | Confirm field matches |
| 5 | Click "Set Password" | Password is saved |
| 6 | Check redirect | User is redirected to `/dashboard` |

**Expected Result:** New user sets password successfully and accesses the dashboard.

---

### TC-008: Password Setup Fails – Password Too Short

| Field | Details |
|-------|---------|
| **ID** | TC-008 |
| **Module** | Authentication |
| **Feature** | FR-002 – Password Setup |
| **Priority** | Medium |
| **Type** | Negative |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to `/setup-password` | Password setup page displays |
| 2 | Enter a 5-character password (e.g. `abc1x`) | Field accepts input |
| 3 | Click "Set Password" | Validation error appears |
| 4 | Check error message | Error reads: password must be at least 6 characters |

**Expected Result:** Short password is rejected with validation error.

---

### TC-009: Password Setup Fails – No Lowercase Letter

| Field | Details |
|-------|---------|
| **ID** | TC-009 |
| **Module** | Authentication |
| **Feature** | FR-002 – Password Setup |
| **Priority** | Medium |
| **Type** | Negative |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to `/setup-password` | Page loads |
| 2 | Enter a password with no lowercase letters (e.g. `UPPER123`) | Field accepts input |
| 3 | Click "Set Password" | Validation fails |
| 4 | Check error | Error reads: "Password must contain at least one lowercase letter" |

**Expected Result:** Password without lowercase is rejected.

---

### TC-010: Password Setup Fails – No Number in Password

| Field | Details |
|-------|---------|
| **ID** | TC-010 |
| **Module** | Authentication |
| **Feature** | FR-002 – Password Setup |
| **Priority** | Medium |
| **Type** | Negative |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to `/setup-password` | Page loads |
| 2 | Enter a password with no numbers (e.g. `abcdefg`) | Field accepts input |
| 3 | Click "Set Password" | Validation fails |
| 4 | Check error | Error reads: "Must include at least one number" |

**Expected Result:** Password without a number is rejected.

---

### TC-011: Password Setup Fails – Passwords Do Not Match

| Field | Details |
|-------|---------|
| **ID** | TC-011 |
| **Module** | Authentication |
| **Feature** | FR-002 – Password Setup |
| **Priority** | Medium |
| **Type** | Negative |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to `/setup-password` | Page loads |
| 2 | Enter a valid password in the password field | Accepted |
| 3 | Enter a **different** value in the confirm field | Mismatch |
| 4 | Click "Set Password" | Validation fails |
| 5 | Check error | Error reads: "Passwords do not match" |

**Expected Result:** Mismatched passwords are rejected.

---

### TC-012: Password Setup Fails – Common Password

| Field | Details |
|-------|---------|
| **ID** | TC-012 |
| **Module** | Authentication |
| **Feature** | FR-002 – Password Setup |
| **Priority** | Medium |
| **Type** | Negative |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to `/setup-password` | Page loads |
| 2 | Enter `password123` in both fields | Fields accept input |
| 3 | Click "Set Password" | Validation fails |
| 4 | Check error | Error reads: "Password is too common and easily guessed" |

**Expected Result:** Common passwords are rejected.

---

## 2. User Management

### TC-013: Admin Creates New User Successfully

| Field | Details |
|-------|---------|
| **ID** | TC-013 |
| **Module** | User Management |
| **Feature** | FR-003 – User Creation |
| **Priority** | High |
| **Type** | Positive |
| **Status** | ✅ Pass |

**Preconditions:**
- Logged in as Administrator or higher
- User to be created does not yet exist

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to User Management | User list displays |
| 2 | Click "Create User" | User creation form opens |
| 3 | Enter a unique phone number | Field accepts input |
| 4 | Enter full name | Field accepts input |
| 5 | Select a role equal to or below your own level | Role is selectable |
| 6 | Select invitation method (SMS / EMAIL / BOTH) | Method selected |
| 7 | Click "Create" | User account is created |
| 8 | Verify user appears in user list | New user listed with correct role |

**Expected Result:** New user created; invitation sent via selected method; `requiresPasswordSetup = true`.

---

### TC-014: Create User Fails – Duplicate Phone Number

| Field | Details |
|-------|---------|
| **ID** | TC-014 |
| **Module** | User Management |
| **Feature** | FR-003 – User Creation |
| **Priority** | High |
| **Type** | Negative |
| **Status** | ✅ Pass |

**Preconditions:**
- Logged in as Administrator
- A user with the target phone number already exists

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Open user creation form | Form displays |
| 2 | Enter a phone number that already exists | Field accepts input |
| 3 | Fill remaining required fields | Fields accept input |
| 4 | Click "Create" | Submission fails |
| 5 | Check error message | Error reads: "Phone number already in use" (HTTP 409) |

**Expected Result:** User creation is blocked; duplicate phone error shown.

---

### TC-015: Create User Fails – Assigning Higher Role Than Own

| Field | Details |
|-------|---------|
| **ID** | TC-015 |
| **Module** | User Management |
| **Feature** | FR-003 – User Creation |
| **Priority** | High |
| **Type** | Negative |
| **Status** | ✅ Pass – Higher roles not shown in dropdown (UI enforces role hierarchy) |

**Preconditions:**
- Logged in as Branch Manager

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Open user creation form | Form displays |
| 2 | Attempt to select "Administrator" role | Role is not available in the dropdown, or submission is rejected |
| 3 | If able to select it, click "Create" | Request fails with HTTP 403 |
| 4 | Check error | Error reads: "Cannot assign this role" |

**Expected Result:** Branch Manager cannot assign roles above their privilege level.

---

### TC-016: Branch Manager Role Requires Branch Selection

| Field | Details |
|-------|---------|
| **ID** | TC-016 |
| **Module** | User Management |
| **Feature** | FR-003 – User Creation |
| **Priority** | Medium |
| **Type** | Positive |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Open user creation form as Administrator | Form displays |
| 2 | Select "Branch Manager" role | Branch selection field appears |
| 3 | Select a valid branch | Branch selected |
| 4 | Complete other required fields and click "Create" | User created with Branch Manager role scoped to selected branch |

**Expected Result:** Branch Manager user is created and scoped to the specified branch.

---

### TC-017: Admin Deactivates a User

| Field | Details |
|-------|---------|
| **ID** | TC-017 |
| **Module** | User Management |
| **Feature** | FR-004 – User Deactivation |
| **Priority** | High |
| **Type** | Positive |
| **Status** | ✅ Pass |

**Preconditions:**
- Logged in as Administrator
- Target user is active

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to User Management | User list displays |
| 2 | Find target user and click "Deactivate" | Confirmation prompt appears |
| 3 | Confirm deactivation | User's `isActive` is set to `false` |
| 4 | Attempt to log in as deactivated user | Login fails |
| 5 | Check login error | Error reads: "Account is inactive" |

**Expected Result:** User is deactivated and cannot log in; account preserved for audit.

---

### TC-018: Admin Cannot Deactivate Their Own Account

| Field | Details |
|-------|---------|
| **ID** | TC-018 |
| **Module** | User Management |
| **Feature** | FR-004 – User Deactivation |
| **Priority** | High |
| **Type** | Negative |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Log in as Administrator | Dashboard displays |
| 2 | Navigate to own user profile or user list | Find own account |
| 3 | Attempt to click "Deactivate" on own account | Action is rejected |
| 4 | Check error | Error reads: "Cannot deactivate your own account" |

**Expected Result:** Self-deactivation is blocked.

---

## 3. Organization Management

### TC-019: Site Admin Creates Organization

| Field | Details |
|-------|---------|
| **ID** | TC-019 |
| **Module** | Organization Management |
| **Feature** | FR-005 – Create Organization |
| **Priority** | High |
| **Type** | Positive |
| **Status** | ⏭️ Skipped – No Site Admin credentials available |

**Preconditions:**
- Logged in as Site Administrator

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to Organizations | Organization list displays |
| 2 | Click "Create Organization" | Creation form opens |
| 3 | Enter organization name (≥ 2 chars) | Field accepts input |
| 4 | Select country | Country selected |
| 5 | Enter admin name, phone (11 digits), and valid password | All fields accept input |
| 6 | Click "Create" | Organization and admin user created atomically |
| 7 | Verify organization appears in list | Organization listed with `onboardingStatus = pending` |
| 8 | Verify admin can log in | Admin logs in successfully, sees onboarding checklist |

**Expected Result:** Organization and admin user created; admin can log in immediately.

---

### TC-020: Create Organization Fails – Duplicate Admin Phone

| Field | Details |
|-------|---------|
| **ID** | TC-020 |
| **Module** | Organization Management |
| **Feature** | FR-005 – Create Organization |
| **Priority** | High |
| **Type** | Negative |
| **Status** | ⏭️ Skipped – No Site Admin credentials available |

**Preconditions:**
- Logged in as Site Administrator
- A user with the target phone already exists

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Open organization creation form | Form displays |
| 2 | Enter a valid org name | Accepted |
| 3 | Enter admin phone that already exists in the system | Field accepts input |
| 4 | Complete remaining fields and click "Create" | Submission fails |
| 5 | Check error | Error reads: "Phone number already in use" (HTTP 409) |

**Expected Result:** Organization creation is blocked; duplicate phone error shown. No partial data is saved (transaction rollback).

---

### TC-021: Non-Site-Admin Cannot Create Organization

| Field | Details |
|-------|---------|
| **ID** | TC-021 |
| **Module** | Organization Management |
| **Feature** | FR-005 – Create Organization |
| **Priority** | High |
| **Type** | Negative |
| **Status** | ✅ Pass – Create Organization option not visible as Org Admin (UI enforces restriction); API test pending |

**Preconditions:**
- Logged in as Organization Admin (not Site Admin)

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Attempt to access the "Create Organization" page or API | Access is denied |
| 2 | Check response | HTTP 403 returned; error indicates insufficient permissions |

**Expected Result:** Only Site Admins can create organizations; all others are denied.

---

### TC-022: Site Admin Marks Onboarding Complete

| Field | Details |
|-------|---------|
| **ID** | TC-022 |
| **Module** | Organization Management |
| **Feature** | FR-006 – Onboarding Status |
| **Priority** | Medium |
| **Type** | Positive |
| **Status** | ⏭️ Skipped – No Site Admin credentials available |

**Preconditions:**
- Logged in as Site Administrator
- Organization exists with `onboardingStatus = pending`

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to the organization's settings | Settings page opens |
| 2 | Click "Mark Onboarding Complete" | Status updates to `complete` |
| 3 | Log in as the org's admin | Dashboard displayed without onboarding checklist |

**Expected Result:** Onboarding status changes to complete; full dashboard displayed.

---

### TC-023: Org Admin Cannot Change Onboarding Status

| Field | Details |
|-------|---------|
| **ID** | TC-023 |
| **Module** | Organization Management |
| **Feature** | FR-006 – Onboarding Status |
| **Priority** | Medium |
| **Type** | Negative |
| **Status** | ✅ Pass – No onboarding status option visible as Org Admin |

**Preconditions:**
- Logged in as Organization Admin

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Attempt to change onboarding status via UI or API | Action is denied |
| 2 | Check response | HTTP 403: "Only site administrators can change onboarding status" |

**Expected Result:** Org Admin cannot change onboarding status.

---

## 4. Branch Management

### TC-024: Org Admin Creates Branch

| Field | Details |
|-------|---------|
| **ID** | TC-024 |
| **Module** | Branch Management |
| **Feature** | FR-007 – Create Branch |
| **Priority** | High |
| **Type** | Positive |
| **Status** | ✅ Pass |

**Preconditions:**
- Logged in as Organization Admin
- Organization is active

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to Branches | Branch list displays |
| 2 | Click "Create Branch" | Branch creation form opens |
| 3 | Enter branch name (unique, ≥ 2 chars) | Field accepts input |
| 4 | Enter branch code (uppercase alphanumeric, e.g. `MAIN-01`) | Field accepts input |
| 5 | Fill optional address fields | Fields accept input |
| 6 | Click "Create" | Branch created under the organization |
| 7 | Verify branch in list | Branch is listed and active |

**Expected Result:** Branch created successfully; branch code stored in uppercase; branch is active by default.

---

### TC-025: Create Branch Fails – Duplicate Name in Org

| Field | Details |
|-------|---------|
| **ID** | TC-025 |
| **Module** | Branch Management |
| **Feature** | FR-007 – Create Branch |
| **Priority** | High |
| **Type** | Negative |
| **Status** | ❌ Fail – Generic "Failed to create branch" error shown with no reason; branch not created |

**Preconditions:**
- Logged in as Org Admin
- A branch with the target name already exists in the organization

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Open branch creation form | Form displays |
| 2 | Enter the name of an existing branch | Field accepts input |
| 3 | Click "Create" | Submission fails |
| 4 | Check error | Error reads: "Branch name already exists" |

**Expected Result:** Duplicate branch name within the same org is rejected.

---

### TC-026: Create Branch Fails – Invalid Branch Code Format

| Field | Details |
|-------|---------|
| **ID** | TC-026 |
| **Module** | Branch Management |
| **Feature** | FR-007 – Create Branch |
| **Priority** | Medium |
| **Type** | Negative |
| **Status** | ✅ Pass – Lowercase input automatically converted to uppercase |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Open branch creation form | Form displays |
| 2 | Enter branch name | Accepted |
| 3 | Enter a branch code with lowercase letters (e.g. `main-01`) | Field accepts input |
| 4 | Click "Create" | Validation error appears |
| 5 | Check error | Error indicates branch code must be uppercase alphanumeric |

**Expected Result:** Lowercase branch code is rejected; only `[A-Z0-9_-]` allowed.

---

## 5. Workflows (End-to-End)

### TC-027: E2E – Complete Organization Onboarding

| Field | Details |
|-------|---------|
| **ID** | TC-027 |
| **Module** | End-to-End / Onboarding |
| **Feature** | Section 6.1 |
| **Priority** | High |
| **Type** | Positive |
| **Status** | ⏭️ Skipped – No Site Admin credentials available |

**Test Data:**
- Org name: "Test Fuel Company" | Country: [client country]
- Admin phone: `0XXXXXXXXXX` (valid 11-digit test number) | Admin name: "John Admin" | Password: `TestPass123`
- Branch: "Main Station" | Tank: "Tank 1" | Pump: "Pump 1" | Product: Petrol

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Login as Site Admin | Dashboard with org list |
| 2 | Create organization with above data | Org and admin user created |
| 3 | Logout | Returned to login page |
| 4 | Login as new admin (`0XXXXXXXXXX` (valid 11-digit test number) / `TestPass123`) | Onboarding checklist displayed |
| 5 | Create branch "Main Station" | Branch created and listed |
| 6 | Create tank "Tank 1" | Tank created |
| 7 | Configure tank calibration | Calibration points saved |
| 8 | Create pump "Pump 1" | Pump created |
| 9 | Assign pump to tank | Assignment created |
| 10 | Enable product Petrol | Product enabled at org and branch |
| 11 | Create price list with Petrol price | Price list created |
| 12 | Mark onboarding complete (as Site Admin) | Checklist hidden; full dashboard shown |

**Expected Result:** Full onboarding completed; admin can access full dashboard.

---

### TC-028: E2E – Daily Operations (Readings & Delivery)

| Field | Details |
|-------|---------|
| **ID** | TC-028 |
| **Module** | End-to-End / Daily Ops |
| **Feature** | Section 6.2 |
| **Priority** | High |
| **Type** | Positive |
| **Status** | ❌ Fail – Page breaks when navigating to Pump Readings |

**Test Data:**
- Branch: "Main Station" | Tank: "Tank 1" (calibrated) | Pump: "Pump 1" (assigned)
- Previous meter reading: 10000

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Login as Branch Manager | Branch dashboard displays |
| 2 | Navigate to Pump Readings > New | Reading form opens |
| 3 | Select Pump 1, enter meter value 10500 | Form accepts input |
| 4 | Submit reading | Reading saved; 500L volume calculated |
| 5 | Navigate to Tank Readings | Tank reading form opens |
| 6 | Enter height 100cm | Volume auto-calculated from calibration |
| 7 | Submit tank reading | Tank reading saved |
| 8 | Navigate to Deliveries > New | Delivery form opens |
| 9 | Add Petrol 5000L to Tank 1 | Line item added |
| 10 | Submit delivery | Delivery created |
| 11 | Mark delivery as received | Stock ledger updated with +5000L |
| 12 | View Stock Ledger | `DELIVERY +5000L` entry visible |

**Expected Result:** Readings and delivery recorded; stock ledger reflects accurate inventory.

---

### TC-029: E2E – Scheduled Price Change

| Field | Details |
|-------|---------|
| **ID** | TC-029 |
| **Module** | End-to-End / Pricing |
| **Feature** | Section 6.3 |
| **Priority** | High |
| **Type** | Positive |
| **Status** | ❌ Fail – Steps 1–8 worked; schedule created and notification delivered to Branch Manager. However price never activates — status remains "Scheduled" and price does not update at the effective time |

**Test Data:**
- Org with 2+ branches | Product: Petrol | Current price: 600.00 | New price: 620.00
- Effective time: Tomorrow 6:00 AM local time

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Login as Org Admin | Dashboard displays |
| 2 | Navigate to Products > View Product | Product info is shown shown |
| 3 | Scroll down to view form | Form is shown |
| 4 | Select Organization or branch, enter buy price and sell price, set effective time to tomorrow 6 AM | Inputs accepted |
| 5 | Select Require Snapshots mode and submit | Price change created; branches notified |
| 6 | Login as Branch Manager (Branch 1) | Notification shown: "Submit readings" |
| 7 | Submit current meter readings for all pumps as snapshot | Status changes to SUBMITTED |
| 8 | Repeat for Branch 2 | Both branches show SUBMITTED |
| 9 | Trigger or wait for cron job execution | Price change status: COMPLETED |
| 10 | Check effective Petrol price | Returns 620.00 |

**Expected Result:** Price change executes at scheduled time after all branch snapshots are submitted.

---

### TC-030: E2E – RTT (Return to Tank) Operation

| Field | Details |
|-------|---------|
| **ID** | TC-030 |
| **Module** | End-to-End / RTT |
| **Feature** | Section 6.4 |
| **Priority** | Medium |
| **Type** | Positive |
| **Status** | ❌ Fail – "Record Pump Reading" button breaks page when accessed as Fuel Attendant |

**Test Data:**
- Pump with previous reading: 15000 | Product: Petrol | RTT volume: 30L

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Login as Attendant | Dashboard displays |
| 2 | Navigate to Pump Readings > New | Reading form opens |
| 3 | Select pump, enter meter 15030 | Form accepts input |
| 4 | Check "Is RTT Operation" | RTT-specific fields appear |
| 5 | Select reason: MAINTENANCE | Reason selected |
| 6 | Enter notes: "Filter change maintenance" | Notes accepted |
| 7 | Submit | RTT record created |
| 8 | Check stock ledger | `RTT_IN +30L` entry visible |
| 9 | Check RTT list | New RTT record displayed |
| 10 | Verify no sales record created | `PumpReadingSales` record NOT created |

**Expected Result:** RTT recorded; stock adjusted; no sales record generated.

---

### TC-031: E2E – End of Day Reconciliation

| Field | Details |
|-------|---------|
| **ID** | TC-031 |
| **Module** | End-to-End / Reconciliation |
| **Feature** | Section 6.5 |
| **Priority** | High |
| **Type** | Positive |
| **Status** | ⚠️ Blocked |

**Preconditions:**
- Branch with completed day's readings (opening + closing tank reading, pump readings, any deliveries)

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Login as Branch Manager | Dashboard displays |
| 2 | Navigate to Inventory > Reconciliation | Reconciliation page opens |
| 3 | Select today's date range | Filter applied |
| 4 | Click "Calculate" | Reconciliation runs |
| 5 | View product breakdown | Each product shows variance amount and % |
| 6 | Check variance percentage display | Displayed with severity color coding |
| 7 | If variance > 2%, open investigation view | Chronological readings list shown |
| 8 | If adjustment needed, create adjustment | Adjustment form opens; reason entered; saved |
| 9 | Verify stock ledger | `ADJUSTMENT` entry appears |
| 10 | Re-run reconciliation | Variance percentage improved |

**Expected Result:** Reconciliation correctly calculates variance; adjustments update the stock ledger.

---

## 6. Edge Cases & Boundary Conditions

### TC-032: Empty State – No Organizations for Site Admin

| Field | Details |
|-------|---------|
| **ID** | TC-032 |
| **Module** | UI / Empty States |
| **Feature** | Section 7.1 |
| **Priority** | Low |
| **Type** | Edge Case |
| **Status** | ⏭️ Skipped – No Site Admin credentials available |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Login as Site Admin on a clean system with no organizations | Dashboard loads |
| 2 | Navigate to Organizations | Empty state shown |
| 3 | Check empty state message | Displays: "Create your first organization" prompt/button |

**Expected Result:** Empty state displayed correctly; prompt guides user to create an organization.

---

### TC-033: Empty State – No Readings Today

| Field | Details |
|-------|---------|
| **ID** | TC-033 |
| **Module** | UI / Empty States |
| **Feature** | Section 7.1 |
| **Priority** | Low |
| **Type** | Edge Case |
| **Status** | ❌ Fail – Linked to TC-030; page breaks before readings state can be verified |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Login as Branch Manager on a day with no readings submitted | Dashboard/Readings page loads |
| 2 | Navigate to today's readings | Empty state shown |
| 3 | Check message | Displays: "No readings yet today" |

**Expected Result:** Correct empty state message shown when no readings exist for today.

---

### TC-034: Boundary – Tank Capacity at Minimum (1L)

| Field | Details |
|-------|---------|
| **ID** | TC-034 |
| **Module** | Asset Management |
| **Feature** | Section 7.2 |
| **Priority** | Medium |
| **Type** | Boundary |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Open tank creation form | Form displays |
| 2 | Enter capacity as `1` | Field accepts input |
| 3 | Submit | Tank created successfully |
| 4 | Enter capacity as `0` | Validation error shown |

**Expected Result:** Capacity of 1L is accepted; 0L is rejected.

---

### TC-035: Boundary – Tank Capacity at Maximum (1,000,000 L)

| Field | Details |
|-------|---------|
| **ID** | TC-035 |
| **Module** | Asset Management |
| **Feature** | Section 7.2 |
| **Priority** | Medium |
| **Type** | Boundary |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Open tank creation form | Form displays |
| 2 | Enter capacity as `1000000` | Field accepts input |
| 3 | Submit | Tank created successfully |
| 4 | Enter capacity as `1000001` | Validation error shown |

**Expected Result:** 1,000,000L accepted; 1,000,001L rejected.

---

### TC-036: Boundary – Price at Maximum (999,999.99)

| Field | Details |
|-------|---------|
| **ID** | TC-036 |
| **Module** | Pricing |
| **Feature** | Section 7.2 |
| **Priority** | Medium |
| **Type** | Boundary |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Open price creation/edit form | Form displays |
| 2 | Enter price `999999.99` | Accepted |
| 3 | Submit | Price saved successfully |
| 4 | Enter price `1000000` | Validation error |
| 5 | Enter price `-1` | Validation error |

**Expected Result:** Max valid price (999,999.99) accepted; 1,000,000 and negative prices rejected.

---

### TC-037: Boundary – RTT Volume at Maximum (50L)

| Field | Details |
|-------|---------|
| **ID** | TC-037 |
| **Module** | RTT |
| **Feature** | Section 7.2 |
| **Priority** | Medium |
| **Type** | Boundary |
| **Status** | ⚠️ Blocked – Cannot access pump reading form (linked to TC-030 page break) |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Open RTT operation form | Form displays |
| 2 | Enter RTT volume as `50` | Accepted |
| 3 | Submit | RTT record created |
| 4 | Enter RTT volume as `51` | Validation error shown |
| 5 | Enter RTT volume as `0.05` (below minimum 0.1) | Validation error shown |

**Expected Result:** 50L accepted; 51L and 0.05L rejected.

---

### TC-038: Concurrent – Admin Deactivates User While User is Logged In

| Field | Details |
|-------|---------|
| **ID** | TC-038 |
| **Module** | Session / Security |
| **Feature** | Section 7.3 |
| **Priority** | High |
| **Type** | Edge Case |
| **Status** | ❌ Fail – Deactivated user can still perform tasks; session not invalidated on deactivation |

**Preconditions:**
- User A is actively logged in with a valid session
- Admin has permission to deactivate User A

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | User A is logged in and on the dashboard | Active session |
| 2 | Admin logs in from another session and deactivates User A | User A's `isActive = false` |
| 3 | User A makes any subsequent request (page navigation or API call) | Request is rejected |
| 4 | Check response | HTTP 401 returned; User A redirected to login with "Account is inactive" |

**Expected Result:** Deactivation takes effect on User A's very next request.

---

### TC-039: Session – Form Submission After Session Expires

| Field | Details |
|-------|---------|
| **ID** | TC-039 |
| **Module** | Session |
| **Feature** | Section 7.4 |
| **Priority** | Medium |
| **Type** | Edge Case |
| **Status** | ❌ Fail |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Login and navigate to any form | Form loads normally |
| 2 | Let session expire (wait 24h or invalidate session manually) | Session becomes invalid |
| 3 | Fill in form fields | Fields accept input |
| 4 | Click "Submit" | Submission fails gracefully |
| 5 | Check error | Message reads: "Session expired, please login" |
| 6 | Check form data | Form data is retained (not lost) |

**Expected Result:** Expired session is detected on submit; user notified; form data preserved.

---

### TC-040: Network – Connection Fails During Form Submission

| Field | Details |
|-------|---------|
| **ID** | TC-040 |
| **Module** | Network Resilience |
| **Feature** | Section 7.5 |
| **Priority** | Medium |
| **Type** | Edge Case |
| **Status** | ⚠️ Partial – Page does not break on network loss; generic "Failed to fetch" error shown. No user-friendly message or form data preservation confirmed |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Login and navigate to any form (e.g., new reading) | Form loads normally |
| 2 | Fill in all required fields | Fields accept input |
| 3 | Disable network connection | Network unavailable |
| 4 | Click "Submit" | Submission fails |
| 5 | Check error message | "Connection failed" or "Connection failed. Please try again." |
| 6 | Check form data | Form data is retained; not cleared |

**Expected Result:** Network failure shows a user-friendly error; form data is preserved for retry.

---

### TC-041: Duplicate Prevention – Double Submit

| Field | Details |
|-------|---------|
| **ID** | TC-041 |
| **Module** | UI / Data Integrity |
| **Feature** | Section 7.7 |
| **Priority** | Medium |
| **Type** | Edge Case |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Open any form (e.g., new reading) | Form displays |
| 2 | Fill in valid data | Fields accept input |
| 3 | Click "Submit" rapidly multiple times (double-click) | Submit button is disabled after first click |
| 4 | Check records created | Only one record is created in the system |

**Expected Result:** Double-click is handled; only one submission processed; no duplicate records.

---

### TC-042: Duplicate Prevention – Create Tank with Existing Name

| Field | Details |
|-------|---------|
| **ID** | TC-042 |
| **Module** | Asset Management |
| **Feature** | Section 7.7 |
| **Priority** | Medium |
| **Type** | Negative |
| **Status** | ✅ Pass |

**Preconditions:**
- A tank named "Tank 1" already exists in the branch

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Open tank creation form | Form displays |
| 2 | Enter name "Tank 1" | Field accepts input |
| 3 | Complete remaining fields and submit | Submission fails |
| 4 | Check error | Error reads: "Tank name exists in this branch" (HTTP 409) |

**Expected Result:** Duplicate tank name within the same branch is rejected.

---

### TC-043: Browser Navigation – Back Button After Form Submit

| Field | Details |
|-------|---------|
| **ID** | TC-043 |
| **Module** | UI / Navigation |
| **Feature** | Section 7.6 |
| **Priority** | Low |
| **Type** | Edge Case |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Submit a form successfully | Submission succeeds; user navigated to result page |
| 2 | Click the browser Back button | Browser navigates back |
| 3 | Observe behavior | Form is shown in pre-submit state (no re-submission occurs) |
| 4 | Check records | No duplicate record created |

**Expected Result:** Back navigation does not trigger a duplicate form submission.

---

### TC-044: Password – Cannot Contain Last 4 Digits of Phone

| Field | Details |
|-------|---------|
| **ID** | TC-044 |
| **Module** | Authentication |
| **Feature** | FR-002 – Password Setup |
| **Priority** | Medium |
| **Type** | Negative |
| **Status** | ❌ Fail – UI shows "Great! Your password meets all requirements" but submission returns "Password does not meet security requirements". Phone digit rule not mentioned in UI requirements text — misleading UX |

**Preconditions:**
- User phone number ends in e.g. `5678`

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to `/setup-password` | Page loads |
| 2 | Enter a password containing `5678` (last 4 digits of phone), e.g. `abc5678` | Field accepts input |
| 3 | Click "Set Password" | Validation fails |
| 4 | Check error | Error indicates password cannot contain phone number digits |

**Expected Result:** Password containing last 4 digits of the phone number is rejected.

---

---

## 7. Navigation & View Tests

### TC-045: Dashboard Navigation

| Field | Details |
|-------|---------|
| **ID** | TC-045 |
| **Module** | Navigation |
| **Priority** | High |
| **Type** | Positive |
| **Status** | ✅ Pass – Note: "Record Reading" for pumps breaks the page (linked to TC-030) |

**Preconditions:**
- Logged in as any active user

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Login successfully | Redirected to `/dashboard` |
| 2 | Verify dashboard widgets load | Stats, charts, and summaries render without errors |
| 3 | Click each item in the main navigation menu | Each link navigates to the correct page |
| 4 | Use browser back/forward buttons | Navigation history works correctly |
| 5 | Check that role-specific menu items appear | Menus match the logged-in user's role permissions |

**Expected Result:** All navigation links work; dashboard content is role-appropriate; no broken links.

---

### TC-046: View Branch List

| Field | Details |
|-------|---------|
| **ID** | TC-046 |
| **Module** | Branch Management |
| **Priority** | Medium |
| **Type** | Positive |
| **Status** | ✅ Pass |

**Preconditions:**
- Logged in as Org Admin or higher
- At least one branch exists

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to Branches | Branch list page loads |
| 2 | Verify branch names, codes, and statuses display | All columns render correctly |
| 3 | Click a branch row | Branch detail page opens |
| 4 | Navigate back to list | List still displays correctly |

**Expected Result:** Branch list renders all branches with correct data; navigation to detail and back works.

---

### TC-047: View Product Catalog

| Field | Details |
|-------|---------|
| **ID** | TC-047 |
| **Module** | Product Management |
| **Priority** | Medium |
| **Type** | Positive |
| **Status** | ✅ Pass |

**Preconditions:**
- Logged in as any admin role

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to Products / Product Catalog | Product list loads |
| 2 | Verify product names, codes, and categories display | All product data renders correctly |
| 3 | Click a product to view its details | Product detail page opens with correct information |

**Expected Result:** Product catalog displays correctly with all product details accessible.

---

### TC-048: View Assets Page

| Field | Details |
|-------|---------|
| **ID** | TC-048 |
| **Module** | Asset Management |
| **Priority** | Medium |
| **Type** | Positive |
| **Status** | ✅ Pass |

**Preconditions:**
- Logged in as Org Admin or Branch Manager

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to Assets | Assets page loads |
| 2 | Verify tanks and pumps are listed | All assets render with name, capacity, and status |
| 3 | Click a tank or pump | Detail view opens |

**Expected Result:** Assets page loads correctly and displays all tanks and pumps.

---

### TC-049: Create Product (Happy Path)

| Field | Details |
|-------|---------|
| **ID** | TC-049 |
| **Module** | Product Management |
| **Priority** | Medium |
| **Type** | Positive |
| **Status** | ✅ Pass |

**Preconditions:**
- Logged in as Org Admin or Site Admin

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to Products | Product list displays |
| 2 | Click "Add Product" | Product creation form opens |
| 3 | Enter product name, code, and category | Fields accept input |
| 4 | Click "Create" | Product created and appears in list |

**Expected Result:** Product created successfully and visible in the product catalog.

---

### TC-050: View Price Lists

| Field | Details |
|-------|---------|
| **ID** | TC-050 |
| **Module** | Pricing |
| **Priority** | Medium |
| **Type** | Positive |
| **Status** | ⚠️ Blocked – Unclear distinction between "Pricing" and "Scheduled Pricing" sections; unable to confirm correct page under test |

**Preconditions:**
- Logged in as Org Admin
- At least one price list exists

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to Pricing | Price lists page loads |
| 2 | Verify price lists display with product, price, and date range | All columns render correctly |
| 3 | Click a price list | Detail view opens with full price breakdown |

**Expected Result:** Price lists render correctly; detail view accessible.

---

## 8. Security Tests

> Security test cases are listed as objectives and results only. Payloads, affected pages and reproduction steps are left out on purpose.

| ID | Objective | Priority | Result |
|----|-----------|----------|--------|
| TC-051 | Script tags in a key text field are neutralised | High | ❌ Fail: script did not execute, but markup was shown back as visible text |
| TC-052 | Script tags neutralised across all other text fields | High | ❌ Fail: same as TC-051 |
| TC-053 | HTML event-handler injection is neutralised | High | ❌ Fail: same as TC-051 |
| TC-054 | Classic SQL injection string is stored as plain text | High | ✅ Pass: parameterised queries in use |
| TC-055 | UNION-based SQL injection string has no effect | High | ✅ Pass |
| TC-056 | SQL injection strings across all form fields | High | ✅ Pass |
| TC-057 | SQL injection string in the login field | High | ✅ Pass |
| TC-058 | URL tampering cannot reach another organisation's data | High | ⏭️ Skipped: one organisation in test environment |
| TC-059 | Protected routes redirect unauthenticated users | High | ✅ Pass |
| TC-060 | Replayed state-changing request without a valid session is rejected | High | ✅ Pass |
| TC-061 | Script in free-text notes fields is neutralised | High | ✅ Pass |

---

## 9. Permissions & Access Control

> Role-based access control (RBAC) was tested for each role against the agreed permission model. Results only.

| ID | Objective | Priority | Result |
|----|-----------|----------|--------|
| TC-062 | Org Admin can create tanks for their branches | High | ⏭️ Skipped: blocked by a known defect, retest deferred |
| TC-063 | Lowest-privilege role cannot reach admin functions | High | ❌ Fail: role was over-permissioned |
| TC-064 | Branch Manager limited to their own branch | High | ❌ Fail: data from other branches was reachable |
| TC-065 | Supervisor can create and submit deliveries | Medium | ✅ Pass |
| TC-066 | Accountant role limited to financial reports | Medium | 🚫 N/A: role does not exist in the system |
| TC-067 | Operations Manager cannot manage users | Medium | 🚫 N/A: role does not exist in the system |
| TC-068 | Cross-branch data access by Branch Manager | High | 🚫 N/A: covered by TC-064 |

---


## 10. Input Validation & Data Quality

### TC-069: Required Field Validation – Branch Form

| Field | Details |
|-------|---------|
| **ID** | TC-069 |
| **Module** | Input Validation |
| **Priority** | Medium |
| **Type** | Negative |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to Branches > New Branch | Form opens |
| 2 | Leave all fields empty and click "Create" | Validation errors appear on all required fields |
| 3 | Fill only the branch name and submit | Remaining required fields show errors |
| 4 | Verify error messages are specific per field | Each field shows its own inline error |

**Expected Result:** Required fields are enforced; each missing field shows a specific inline error; form does not submit.

---

### TC-070: Minimum Length Validation – Branch Name

| Field | Details |
|-------|---------|
| **ID** | TC-070 |
| **Module** | Input Validation |
| **Priority** | Medium |
| **Type** | Boundary |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to Branches > New Branch | Form opens |
| 2 | Enter a single character (e.g. `A`) in the branch name | Field accepts input |
| 3 | Click "Create" | Validation error shown |
| 4 | Check error | "Name must be at least 2 characters" |
| 5 | Enter two characters (e.g. `AB`) | Accepted; form submits successfully |

**Expected Result:** 1-character name rejected; 2-character name accepted.

---

### TC-071: Special Characters in City Field

| Field | Details |
|-------|---------|
| **ID** | TC-071 |
| **Module** | Input Validation |
| **Priority** | Medium |
| **Type** | Negative |
| **Status** | ❌ Fail – Special characters accepted in city field (confirmed, unresolved from March 3 report) |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to Branches > New Branch | Form opens |
| 2 | Enter `Springfield@#$%^&*()` in the City field | Field accepts input |
| 3 | Click "Create" | **CURRENTLY FAILS** — system accepts and saves the value |
| 4 | Expected correct behaviour | Validation error: "City name can only contain letters, spaces, and hyphens" |

**Expected Result (after bug fix):** City field rejects special characters; only letters, spaces, and hyphens allowed.

---

### TC-072: Special Characters in Street Address

| Field | Details |
|-------|---------|
| **ID** | TC-072 |
| **Module** | Input Validation |
| **Priority** | Medium |
| **Type** | Negative |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to Branches > New Branch | Form opens |
| 2 | Enter a value containing HTML markup and SQL-like characters in the Street Address field | Field accepts input |
| 3 | Submit | Input should be sanitised or rejected |
| 4 | If stored, verify value is displayed as escaped plain text | No HTML rendered; no SQL executed |

**Expected Result:** Address fields sanitise dangerous characters; legitimate address punctuation (commas, dots, slashes) allowed.

---

### TC-073: Special Characters in Organisation Name

| Field | Details |
|-------|---------|
| **ID** | TC-073 |
| **Module** | Input Validation |
| **Priority** | Medium |
| **Type** | Negative |
| **Status** | ⏭️ Skipped – No Site Admin credentials available |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | In the Organisation creation form (as Site Admin), enter `Namco<Oil>&Co` as name | Field accepts input |
| 2 | Submit | Input sanitised before storage |
| 3 | View organisation name in dashboard | Displayed as safe escaped text |

**Expected Result:** HTML-sensitive characters in organisation name are encoded on display.

---

### TC-074: Price List Overlap Prevention

| Field | Details |
|-------|---------|
| **ID** | TC-074 |
| **Module** | Pricing / Business Logic |
| **Priority** | High |
| **Type** | Negative |
| **Status** | ✅ Pass |

**Preconditions:**
- A price list exists for Petrol: Jan 1 – Mar 31, 2026

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to Pricing > New Price List | Form opens |
| 2 | Add price list name and set date range Mar 15 – Mar 20, 2026 (overlaps existing) | Dates entered |
| 3 | Click "Create" | Rejected with overlap error |
| 4 | Check error message | Clear message explaining the conflict and existing range |
| 5 | Set non-overlapping range (Apr 1 – Jun 30) | Accepted |

**Expected Result:** Overlapping price lists are rejected with a clear error; non-overlapping ranges are accepted.

---

### TC-075: Decimal Precision in Price Field

| Field | Details |
|-------|---------|
| **ID** | TC-075 |
| **Module** | Pricing / Input Validation |
| **Priority** | Medium |
| **Type** | Boundary |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Open price creation form | Form opens |
| 2 | Enter price `620.999` (3 decimal places) | Entered |
| 3 | Submit | Either rejected with "max 2 decimal places" or rounded to `621.00` |
| 4 | Enter `620.99` (2 decimal places) | Accepted |
| 5 | Enter `620.9` (1 decimal place) | Accepted |

**Expected Result:** Price is stored with at most 2 decimal places; values with more decimals are rejected or rounded consistently.

---

### TC-076: Max Length Input – All Fields at Boundary

| Field | Details |
|-------|---------|
| **ID** | TC-076 |
| **Module** | Input Validation |
| **Priority** | Medium |
| **Type** | Boundary |
| **Status** | ❌ Fail – Fields accept excessively long input; no maximum length enforced |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | In the branch name field, enter exactly 100 characters | Accepted |
| 2 | Enter 101 characters | Rejected with max-length error |
| 3 | In the organisation name field, enter exactly 100 characters | Accepted |
| 4 | Enter 101 characters | Rejected |
| 5 | In the password field, enter exactly 128 characters | Accepted |
| 6 | Enter 129 characters | Rejected |
| 7 | In the product code field, enter exactly 20 characters | Accepted |
| 8 | Enter 21 characters | Rejected |

**Expected Result:** All fields enforce their maximum lengths; inputs at exact max are accepted; one over is rejected.

---

### TC-077: Unicode and International Characters in Name Fields

| Field | Details |
|-------|---------|
| **ID** | TC-077 |
| **Module** | Input Validation |
| **Priority** | Low |
| **Type** | Edge Case |
| **Status** | ✅ Pass – Unicode/international characters accepted gracefully |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Create a branch with name containing accented characters (e.g. `Café Société`) | Accepted or rejected with clear message |
| 2 | Create a user with a name containing Arabic or Chinese characters | Accepted or rejected with clear message |
| 3 | Check how names render in list views and reports | No garbled text or encoding issues |
| 4 | Search for the record using its unicode name | Search finds the record correctly |

**Expected Result:** System either accepts unicode gracefully or rejects it with a clear message; no garbled output or broken layouts.

---

## 11. Operations Edge Cases

### TC-078: Meter Reading Lower Than Previous (Regression)

| Field | Details |
|-------|---------|
| **ID** | TC-078 |
| **Module** | Operations / Pump Readings |
| **Priority** | High |
| **Type** | Edge Case |
| **Status** | ⏭️ Skipped |

**Preconditions:**
- Pump has a previous meter reading of 10,000

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to Pump Readings > New | Form opens |
| 2 | Select the pump with previous reading 10,000 | Previous reading displayed |
| 3 | Enter meter value of `9,500` (lower than previous) | Field accepts input |
| 4 | Click "Submit" | System rejects or flags the reading |
| 5 | Check response | Error: "New meter reading cannot be less than previous reading" or anomaly flag triggered |

**Expected Result:** Backward meter reading is rejected or flagged as an anomaly; reading not saved silently.

---

### TC-079: Delivery to a Full Tank (Overflow)

| Field | Details |
|-------|---------|
| **ID** | TC-079 |
| **Module** | Operations / Deliveries |
| **Priority** | High |
| **Type** | Edge Case |
| **Status** | ❌ Fail – System accepts deliveries that exceed tank capacity (e.g., 34,500L delivered to a 20,000L tank). No overflow warning or rejection shown |

**Preconditions:**
- Tank "Tank 1" has capacity 10,000L and current stock 9,800L

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to Deliveries > New | Form opens |
| 2 | Select Tank 1 and enter delivery volume 5,000L | Entered |
| 3 | Submit | System warns or rejects: delivery would exceed tank capacity |
| 4 | Check behaviour | Either blocked with "Delivery exceeds tank capacity" or warning shown |
| 5 | Enter delivery volume of 200L (exactly fills tank) | Accepted |

**Expected Result:** System prevents or warns when a delivery would exceed tank capacity.

---

### TC-080: Scheduled Price Change in the Past

| Field | Details |
|-------|---------|
| **ID** | TC-080 |
| **Module** | Pricing |
| **Priority** | High |
| **Type** | Edge Case |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to Pricing > Scheduled Price Change | Form opens |
| 2 | Set effective date/time to yesterday (a past time) | Entered |
| 3 | Submit | Rejected: "Effective time must be in the future" |
| 4 | Set effective time to 1 minute in the future | Accepted (but may execute almost immediately) |

**Expected Result:** Price changes cannot be scheduled in the past; future-only times are enforced.

---

### TC-081: Reading Submitted for an Inactive/Disabled Pump

| Field | Details |
|-------|---------|
| **ID** | TC-081 |
| **Module** | Operations / Pump Readings |
| **Priority** | Medium |
| **Type** | Edge Case |
| **Status** | ⏭️ Skipped |

**Preconditions:**
- A pump exists with status = inactive or disabled

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to Pump Readings > New | Form opens |
| 2 | Attempt to select the inactive pump | Pump is either not listed or visually marked as inactive |
| 3 | If selectable, submit a reading for it | Rejected: "Cannot record readings for an inactive pump" |

**Expected Result:** Inactive pumps are excluded from reading submission or blocked with a clear error.

---

### TC-082: Tank Calibration with No Points Entered

| Field | Details |
|-------|---------|
| **ID** | TC-082 |
| **Module** | Asset Management |
| **Priority** | Medium |
| **Type** | Edge Case |
| **Status** | ✅ Pass – Uncalibrated tanks require manual volume entry; system shows message: "Tank not calibrated - manual volume entry required". Tank reading completes successfully |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Create a tank without entering any calibration points | Tank created (calibration optional) |
| 2 | Attempt to submit a tank reading for this uncalibrated tank | System prompts to add calibration or shows volume as 0/unknown |
| 3 | Check the tank reading form | Warning: "Tank has no calibration data; volume cannot be calculated" |

**Expected Result:** System gracefully handles uncalibrated tanks; volume shown as unknown rather than silently incorrect.

---

### TC-083: RTT Exceeds Daily Limit (100L)

| Field | Details |
|-------|---------|
| **ID** | TC-083 |
| **Module** | Operations / RTT |
| **Priority** | Medium |
| **Type** | Edge Case |
| **Status** | ⚠️ Blocked – Cannot access pump reading form due to BUG-004 (page crash) |

**Preconditions:**
- RTT default daily limit: 100L
- Already recorded 80L of RTT today for the same pump

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to Pump Readings > New, check RTT operation | Form opens with RTT checkbox |
| 2 | Enter RTT volume of 30L (would bring daily total to 110L) | Entered |
| 3 | Submit | System warns or rejects: "Daily RTT limit of 100L would be exceeded" |

**Expected Result:** RTT daily limit enforced; single-transaction limit (50L) and daily limit (100L) both checked.

---

### TC-084: Reconciliation with No Readings

| Field | Details |
|-------|---------|
| **ID** | TC-084 |
| **Module** | Inventory / Reconciliation |
| **Priority** | Medium |
| **Type** | Edge Case |
| **Status** | ⚠️ Blocked – Not enough test data available to execute |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to Inventory > Reconciliation | Page opens |
| 2 | Select a date range with no readings or deliveries | Date filter applied |
| 3 | Click "Calculate" | No crash; empty result or message displayed |
| 4 | Check output | Message: "No data available for selected period" or all variances shown as 0 |

**Expected Result:** Reconciliation handles empty periods gracefully; no errors or blank pages.

---

### TC-085: Price Change Executes When No Branch Submitted Snapshot

| Field | Details |
|-------|---------|
| **ID** | TC-085 |
| **Module** | Pricing / Workflows |
| **Priority** | Medium |
| **Type** | Edge Case |
| **Status** | ❌ Fail – Effective time passed with no snapshots submitted; branches were NOT re-notified or escalated. Price change silently stalled with no alerts raised |

**Preconditions:**
- A price change is scheduled with `Require Snapshots` mode
- Effective time has passed but no branch submitted a snapshot

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Create a price change with Require Snapshots, effective in 5 minutes | Price change created |
| 2 | Do NOT submit snapshots from any branch | No snapshots submitted |
| 3 | Wait for effective time to pass / trigger cron | Cron runs |
| 4 | Check price change status | Status reflects pending snapshots; price not applied |
| 5 | Check notifications | Branches re-notified or escalation triggered |

**Expected Result:** Price change does not execute silently if required snapshots are missing; appropriate status and alerts raised.

---

### TC-086: Tank Reading Compliance – Missed Reading Schedule

| Field | Details |
|-------|---------|
| **ID** | TC-086 |
| **Module** | Compliance / Tank Readings |
| **Priority** | Medium |
| **Type** | Edge Case |
| **Status** | ⚠️ Blocked – Reading schedule configuration not found in the UI |

**Preconditions:**
- Branch has a tank reading schedule configured (e.g. twice daily)
- A scheduled reading window has passed without submission

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Let a scheduled reading window pass without submitting | Time passes |
| 2 | Navigate to Tank Reading Compliance dashboard | Compliance data loads |
| 3 | Check missed reading indicator | Missed reading flagged in red or with compliance score drop |
| 4 | Verify alert is generated | Alert appears in Alerts & Monitoring section |

**Expected Result:** Missed reading windows are tracked; compliance score updates; alert generated.

---

## 12. Data Integrity & Concurrency

### TC-087: Concurrent Deliveries to the Same Tank

| Field | Details |
|-------|---------|
| **ID** | TC-087 |
| **Module** | Data Integrity |
| **Priority** | High |
| **Type** | Edge Case |
| **Status** | ✅ Pass |

**Preconditions:**
- Two separate sessions logged in as Branch Managers for the same branch

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Both users open Deliveries > New simultaneously | Both forms open |
| 2 | User 1 submits a delivery of 2,000L to Tank 1 | Delivery 1 created |
| 3 | User 2 submits a delivery of 3,000L to Tank 1 at the same time | Delivery 2 created |
| 4 | View stock ledger | Both entries present: `DELIVERY +2000L` and `DELIVERY +3000L` |
| 5 | Check tank stock total | Correct total (previous + 5,000L) |

**Expected Result:** Both deliveries are saved independently; stock ledger contains both entries; no data lost.

---

### TC-088: Concurrent Pump Reading Submissions

| Field | Details |
|-------|---------|
| **ID** | TC-088 |
| **Module** | Data Integrity |
| **Priority** | High |
| **Type** | Edge Case |
| **Status** | ⏭️ Skipped |

**Preconditions:**
- Two users submit readings for the same pump within seconds of each other

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | User A and User B both open the pump reading form for Pump 1 | Both forms open |
| 2 | User A submits meter reading 10500 | Reading saved with User A's timestamp |
| 3 | User B submits meter reading 10600 | Reading saved with User B's timestamp |
| 4 | Check readings list | Both readings visible with different timestamps |
| 5 | Check for anomaly flag | System may flag two readings close together as anomaly |

**Expected Result:** Both readings saved independently; no silent data loss; potential anomaly flagged.

---

### TC-089: Two Admins Edit the Same User Record Simultaneously

| Field | Details |
|-------|---------|
| **ID** | TC-089 |
| **Module** | Data Integrity |
| **Priority** | Medium |
| **Type** | Edge Case |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Admin A opens User X's profile | Profile loads for Admin A |
| 2 | Admin B opens User X's profile at the same time | Profile loads for Admin B |
| 3 | Admin A changes user name to "Alice" and saves | Save succeeds |
| 4 | Admin B changes user name to "Bob" and saves | Save succeeds (last write wins) |
| 5 | View user profile | Name shows "Bob" (Admin B's save) |

**Expected Result:** Last write wins with no error; no data corruption or crash. Both saves complete cleanly.

---

### TC-090: Stock Ledger Integrity After Multiple Operations

| Field | Details |
|-------|---------|
| **ID** | TC-090 |
| **Module** | Data Integrity / Inventory |
| **Priority** | High |
| **Type** | Edge Case |
| **Status** | ⏭️ Skipped |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Record opening tank reading: 5,000L | Ledger entry created |
| 2 | Record pump sale of 200L | Ledger: `SALE -200L` → balance 4,800L |
| 3 | Record RTT of 30L | Ledger: `RTT_IN +30L` → balance 4,830L |
| 4 | Receive delivery of 3,000L | Ledger: `DELIVERY +3000L` → balance 7,830L |
| 5 | Record manual adjustment of -50L | Ledger: `ADJUSTMENT -50L` → balance 7,780L |
| 6 | Run reconciliation | Calculated stock matches ledger balance |

**Expected Result:** Stock ledger accurately tracks every operation in sequence; running balance is always consistent.

---

### TC-091: Timezone Boundary – Reading Submitted at Midnight (Local Time)

| Field | Details |
|-------|---------|
| **ID** | TC-091 |
| **Module** | Data Integrity / Timezone |
| **Priority** | Medium |
| **Type** | Edge Case |
| **Status** | ⏭️ Skipped |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Submit a pump reading at exactly 23:59 local time | Reading saved with correct date (today) |
| 2 | Submit another reading at 00:01 local time the next day | Reading saved with correct date (tomorrow) |
| 3 | View daily readings report for both days | Each reading appears under the correct calendar date |
| 4 | Check reconciliation for both days | Readings correctly attributed to their respective days |

**Expected Result:** Midnight boundary handled correctly; no readings misattributed to the wrong day.

---

### TC-092: Invalid UUID in URL Parameter

| Field | Details |
|-------|---------|
| **ID** | TC-092 |
| **Module** | Data Integrity / API |
| **Priority** | Medium |
| **Type** | Edge Case |
| **Status** | ❌ Fail – Branches: shows "ERROR Loading branch" followed by a raw internal framework error code in the UI. Tanks: shows a 404 error. No clean user-facing message in either case |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to a branch URL like `/branches/not-a-valid-uuid` | Request sent |
| 2 | Check response | HTTP 400 "Invalid ID format" or HTTP 404 "Not found" |
| 3 | Navigate to a tank API URL with a numeric (non-UUID) ID | HTTP 400 returned |
| 4 | Verify no 500 server error is thrown | Server handles invalid input gracefully |

**Expected Result:** Invalid UUIDs return 400 or 404; no 500 errors or stack traces exposed.

---

### TC-093: Session Valid Across Multiple Browser Tabs

| Field | Details |
|-------|---------|
| **ID** | TC-093 |
| **Module** | Session |
| **Priority** | Low |
| **Type** | Edge Case |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Login in Tab 1 | Logged in |
| 2 | Open Tab 2 and navigate to dashboard | Dashboard loads (session shared) |
| 3 | Open Tab 3 and perform an action (e.g. create a branch) | Action succeeds |
| 4 | Logout in Tab 1 | Logged out |
| 5 | Try to navigate in Tab 2 | Redirected to login (session invalidated) |

**Expected Result:** Session is shared across tabs; logout in one tab invalidates all other tabs on next request.

---

## 13. Reporting & Export

### TC-094: Report Date Range – End Date Before Start Date

| Field | Details |
|-------|---------|
| **ID** | TC-094 |
| **Module** | Reporting |
| **Priority** | Medium |
| **Type** | Negative |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to any report page with a date range filter | Report page loads |
| 2 | Set start date to March 10, 2026 | Entered |
| 3 | Set end date to March 1, 2026 (before start) | Entered |
| 4 | Click "Generate" or "Apply" | Rejected: "End date must be after start date" |

**Expected Result:** Invalid date ranges are rejected with a clear error message; no empty or corrupted report generated.

---

### TC-095: CSV Export – Column Integrity

| Field | Details |
|-------|---------|
| **ID** | TC-095 |
| **Module** | Reporting / Export |
| **Priority** | Medium |
| **Type** | Positive |
| **Status** | ⚠️ Partial – JSON export works correctly. PDF and Excel exports fail. CSV behaviour varies by report |

**Preconditions:**
- At least one complete day of readings and deliveries exists

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to any report (e.g., pump readings, stock ledger) | Report loads with data |
| 2 | Click "Export" / "Export CSV" | CSV file downloaded |
| 3 | Open the CSV in Excel or a text editor | File opens without errors |
| 4 | Verify column headers match the on-screen report | Headers consistent |
| 5 | Verify row count matches records visible in the UI | Counts match |
| 6 | Check for values containing commas (e.g., "Station A, Central") | Values properly quoted; CSV not broken |

**Expected Result:** Exported CSV is valid; column headers correct; all rows present; values with commas properly quoted.

---

### TC-096: CSV Export – Empty Dataset

| Field | Details |
|-------|---------|
| **ID** | TC-096 |
| **Module** | Reporting / Export |
| **Priority** | Low |
| **Type** | Edge Case |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Apply a filter that returns no results (e.g., far future date range) | Report shows empty state |
| 2 | Click "Export" / "Export CSV" | CSV downloaded |
| 3 | Open the CSV | Contains header row only; no data rows |
| 4 | Verify no error or crash occurs | Export completes gracefully |

**Expected Result:** Exporting an empty dataset produces a valid CSV with headers; no crash or corrupt file.

---

### TC-097: VAT Report Accuracy

| Field | Details |
|-------|---------|
| **ID** | TC-097 |
| **Module** | Reporting / Financial |
| **Priority** | High |
| **Type** | Positive |
| **Status** | ⏭️ Skipped |

**Preconditions:**
- Logged in as Accountant
- Sales data exists for the current period with known totals

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to Reports > VAT Report | Report page loads |
| 2 | Select the current month and generate report | Report renders |
| 3 | Verify total sales figures match the sum of pump reading sales | Numbers consistent |
| 4 | Verify VAT calculation is correct (price × volume × VAT rate) | Calculated correctly |
| 5 | Export the report as CSV | CSV downloaded with matching figures |

**Expected Result:** VAT report accurately reflects sales data; calculations are correct; export matches on-screen figures.

---

### TC-098: Pagination – Large Dataset

| Field | Details |
|-------|---------|
| **ID** | TC-098 |
| **Module** | UI / Reporting |
| **Priority** | Low |
| **Type** | Edge Case |
| **Status** | ⏭️ Skipped |

**Preconditions:**
- More than 50 records exist in a list (e.g., stock ledger entries or pump readings)

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to a list with many records | First page loads with a subset of records |
| 2 | Verify pagination controls are visible | Page numbers or Next/Previous buttons shown |
| 3 | Click "Next" | Next page of records loads |
| 4 | Click "Previous" | Previous page restores |
| 5 | Check total record count displayed | Total matches actual record count in system |
| 6 | Jump to last page | Last records shown; no duplication or missing entries |

**Expected Result:** Pagination works correctly for large datasets; no records are duplicated or skipped.

---

### TC-099: Search Returns No Results

| Field | Details |
|-------|---------|
| **ID** | TC-099 |
| **Module** | UI / Search |
| **Priority** | Low |
| **Type** | Edge Case |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Navigate to any list view with a search bar | List loads |
| 2 | Enter a search term that matches nothing (e.g. `zzzznonexistent`) | Search executed |
| 3 | Check the result | Empty state shown: "No results found" or similar |
| 4 | Verify no error or crash | Page remains functional |
| 5 | Clear the search | Full list restores |

**Expected Result:** No-results search shows a graceful empty state; clearing the search restores the full list.

---

### TC-100: Mobile Responsive Layout

| Field | Details |
|-------|---------|
| **ID** | TC-100 |
| **Module** | UI / Responsive |
| **Priority** | Medium |
| **Type** | Positive |
| **Status** | ✅ Pass |

**Test Steps:**

| # | Step | Expected Result |
|---|------|-----------------|
| 1 | Open the app on a mobile device or resize browser to 375px width | App loads on small screen |
| 2 | Verify navigation is accessible (hamburger menu or bottom nav) | Navigation reachable without scrolling |
| 3 | Open the branch creation form | Form fits the screen without horizontal scrolling |
| 4 | Submit a pump reading on mobile | Form submits successfully |
| 5 | View a report table on mobile | Table is scrollable or stacked appropriately |

**Expected Result:** Application is usable on screens ≥ 320px; forms, navigation, and tables are accessible on mobile.

---

*End of Test Cases — 100 test cases covering Authentication, User Management, Organization Management, Branch Management, End-to-End Workflows, Edge Cases, Navigation, Security, Permissions, Input Validation, Operations Edge Cases, Data Integrity, and Reporting.*