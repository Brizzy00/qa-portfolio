# Selected Bug Reports

Eight defects picked from the 43 logged during testing. Each was reproduced at least twice before being reported. Names, URLs and test data are anonymised, and screen recordings were not included.

Security findings are not described here. See the [summary](summary.md#security-findings).

| ID | Title | Severity | Area |
|----|-------|----------|------|
| [BR-01](#br-01--delivery-accepted-when-it-would-overflow-the-tank) | Delivery accepted when it would overflow the tank | 🟠 High | Operations |
| [BR-02](#br-02--one-branchs-price-edit-overwrites-every-other-branchs-price) | One branch's price edit overwrites every other branch's price | 🟠 High | Pricing / data isolation |
| [BR-03](#br-03--scheduled-price-change-never-takes-effect) | Scheduled price change never takes effect | 🟠 High | Pricing / scheduled jobs |
| [BR-04](#br-04--pump-reading-page-crashes-for-every-entry-point) | Pump reading page crashes from every entry point | 🔴 Critical | Operations |
| [BR-05](#br-05--phone-number-rule-enforced-at-login-but-not-at-user-creation) | Phone number rule enforced at login but not at user creation | 🟠 High | User management |
| [BR-06](#br-06--pdf-and-excel-exports-produce-corrupted-files) | PDF and Excel exports produce corrupted files | 🟠 High | Reporting |
| [BR-07](#br-07--ui-says-the-password-is-valid-server-rejects-it) | UI says the password is valid, the server rejects it | 🟡 Medium | Authentication |
| [BR-08](#br-08--margin-reverts-to-the-first-saved-value-on-re-edit) | Margin reverts to the first saved value on re-edit | 🟡 Medium | Pricing |

---

## BR-01 — Delivery accepted when it would overflow the tank

| Field | Details |
|-------|---------|
| **Severity** | 🟠 High |
| **Module** | Operations / Deliveries |
| **Related test case** | TC-079 |
| **Environment** | Test environment, Chrome (latest), desktop |

**Summary:** The overflow check compares the delivery volume with the tank's total capacity and ignores fuel already in the tank. A delivery that would overflow a part-filled tank is accepted without warning.

**Preconditions:** A 20,000 L tank holding 15,000 L of stock.

**Steps to reproduce:**
1. Log in as Branch Manager.
2. Go to Deliveries > New.
3. Select the tank and enter a delivery volume of 10,000 L.
4. Submit.

**Actual result:** The delivery is accepted with no warning. Recorded stock becomes 25,000 L, which is 5,000 L over the tank's physical capacity.

**Expected result:** The delivery is rejected or flagged when the volume exceeds the remaining capacity (capacity − current stock). Here that is 5,000 L.

**Notes:** A warning is shown when the delivery alone exceeds total capacity, for example 34,500 L into an empty 20,000 L tank. That narrowed the cause to the formula rather than a missing check.

---

## BR-02 — One branch's price edit overwrites every other branch's price

| Field | Details |
|-------|---------|
| **Severity** | 🟠 High |
| **Module** | Pricing / Data isolation |
| **Related test cases** | TC-029, TC-074 |

**Summary:** When one branch edits a product price, the new price is applied to every branch in the organisation, overwriting branch-specific prices that were set on purpose.

**Preconditions:** An organisation with at least two branches. Branch B has a branch-specific price that differs from the organisation default.

**Steps to reproduce:**
1. As Org Admin, confirm Branch B's branch-specific price.
2. Log in as Branch Manager for Branch A.
3. Edit the product price for Branch A and save.
4. Log back in as Org Admin and check Branch B's price.

**Actual result:** Branch B's price now equals Branch A's new value. Branch B's override is lost and no message is shown.

**Expected result:** The edit affects Branch A only. Other branches keep their prices, whether those are defaults or overrides.

**Impact:** Branches could sell at the wrong price without knowing it, which affects revenue and reconciliation.

---

## BR-03 — Scheduled price change never takes effect

| Field | Details |
|-------|---------|
| **Severity** | 🟠 High |
| **Module** | Pricing / Scheduled operations |
| **Related test case** | TC-029 |

**Summary:** A scheduled price change can be created and confirmed, and the Branch Manager is notified. When the effective date passes, the price is never applied.

**Steps to reproduce:**
1. Log in as Org Admin.
2. Go to Products, select a product and scroll to Product Pricing.
3. Create a scheduled price change with an effective time a few minutes ahead.
4. Confirm. The Branch Manager notification arrives as expected.
5. Wait until the effective time has passed and reload the product pricing section.

**Actual result:** Status stays "Scheduled" and the old price stays active.

**Expected result:** At the effective time, status changes to "Active" and the new price applies to all linked branches.

**Notes:** The create and notify steps work, so the fault is most likely in the background job that should activate the price. I asked the team to confirm how activation is triggered.

---

## BR-04 — Pump reading page crashes from every entry point

| Field | Details |
|-------|---------|
| **Severity** | 🔴 Critical |
| **Module** | Operations / Asset management |
| **Related test cases** | TC-028, TC-030, TC-033, TC-083 |

**Summary:** Opening pump readings crashes the page, whether from the dashboard, the Readings page or an individual pump. Recording readings is a core daily task for attendants and managers, so this blocks daily operations and several dependent test cases.

**Steps to reproduce (scenario A, dashboard):**
1. Log in as any role with access to pump readings.
2. Click "Pump Reading" on the dashboard.

**Steps to reproduce (scenario B, attendant):**
1. Log in as Fuel Attendant.
2. Click "Record Reading".

**Actual result:** The page crashes and navigation stops responding in both scenarios.

**Expected result:** The readings page loads. If a pump is not linked or configured, a clear message explains why instead of a crash.

**Notes:** A bulk-readings route still worked but was not linked anywhere in the UI. I logged that as a separate defect so the workaround would not hide the main bug.

---

## BR-05 — Phone number rule enforced at login but not at user creation

| Field | Details |
|-------|---------|
| **Severity** | 🟠 High |
| **Module** | User management / Input validation |
| **Related test cases** | TC-006, TC-013 |

**Summary:** Login requires a phone number of at least 10 digits, but user creation accepts shorter numbers. The result is accounts that can never log in.

**Steps to reproduce:**
1. Log in as Admin.
2. Go to User Management > Create User.
3. Enter a 7-digit phone number, fill in the other required fields and submit.

**Actual result:** The user is created with no validation error. Because login requires at least 10 digits, this user cannot log in.

**Expected result:** User creation applies the same minimum-length rule as login, ideally through one shared validator.

---

## BR-06 — PDF and Excel exports produce corrupted files

| Field | Details |
|-------|---------|
| **Severity** | 🟠 High |
| **Module** | Reporting / Export |
| **Related test case** | TC-095 |

**Summary:** Report exports in PDF or Excel format download but cannot be opened. JSON exports work.

**Steps to reproduce:**
1. Open any Analytics page.
2. Click Export Data, select any data type, choose PDF and export.
3. Open the downloaded file.
4. Repeat with Excel.

**Actual result:** Neither file opens. Both are corrupted.

**Expected result:** Valid PDF and Excel files whose data matches the report on screen.

**Impact:** JSON is not a practical format for business users, so reports cannot be shared.

---

## BR-07 — UI says the password is valid, the server rejects it

| Field | Details |
|-------|---------|
| **Severity** | 🟡 Medium |
| **Module** | Authentication / Password setup |
| **Related test case** | TC-044 |

**Summary:** The server rejects passwords that contain the last 4 digits of the user's phone number. The UI checklist does not list this rule, so it shows "all requirements met" and the server then rejects the password with a generic error.

**Preconditions:** A new user whose phone number ends in `5678`.

**Steps to reproduce:**
1. Open the password setup page as the new user.
2. Enter `Admin5678!` in both fields.
3. Check the requirements indicator.
4. Click "Set Password".

**Actual result:** The indicator says "Great! Your password meets all requirements." On submit, the server returns "Password does not meet security requirements."

**Expected result:**
- The phone-digits rule is listed in the UI requirements.
- The client-side check enforces it.
- Server errors name the rule that failed.

---

## BR-08 — Margin reverts to the first saved value on re-edit

| Field | Details |
|-------|---------|
| **Severity** | 🟡 Medium |
| **Module** | Pricing |
| **Related test case** | TC-029 |

**Summary:** After the margin on a price list is changed and saved, the edit form shows the original margin the next time it opens.

**Steps to reproduce:**
1. Create a price list with margin `10`.
2. Edit it, change the margin to `15` and save.
3. Open the price list for editing again.

**Actual result:** The margin field shows `10`.

**Expected result:** The margin field shows `15`, the last saved value.

**Related observation:** The form asks for a margin, but it only affects the sell price if the user clicks "Auto-calculate". I raised this as a UX question for the product team: either require the step or explain what the margin is used for.
