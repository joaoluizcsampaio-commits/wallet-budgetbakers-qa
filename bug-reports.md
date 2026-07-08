# Bugs Found — Wallet by BudgetBakers

---

## BUG-01 — No forcing function on base currency selection during onboarding

**Related test case:** TC-01
**Severity:** High
**Priority:** High

**Environment:** Google Chrome, Desktop, Web app (https://web.budgetbakers.com)

**Steps to reproduce:**
1. Go to https://web.budgetbakers.com/sign-in
2. Register with a Google account
3. On "Select base currency," do not open the dropdown
4. Click "Confirm currency" directly

**Expected behavior:** A field this consequential — base currency drives every balance calculation, chart, and conversion going forward — should not allow silent, unintentional confirmation of a default value. The "Confirm" action should require the user to actively interact with the dropdown.

**Observed behavior:** The dropdown defaults to "CZK - Czech Republic Koruna" and "Confirm currency" is enabled by default, allowing the step to be completed without the field ever being touched.

**Impact:** A user can unknowingly set their entire account to the wrong currency — a defect that is difficult to reverse after the fact.

**Evidence:** See `/images/` — screenshot of the currency selection screen.

---

## BUG-02 — No upper limit enforced on initial cash balance field

**Related test case:** TC-06
**Severity:** Medium
**Priority:** Medium

**Environment:** Google Chrome, Desktop, Web app

**Steps to reproduce:**
1. On "Define your cash balance," enter 999999999999
2. Click "Confirm cash balance"

**Expected behavior:** The system should enforce a sane upper limit with a clear message, or correctly handle/format large values without risk to downstream UI (dashboard, gauges, charts).

**Observed behavior:** No limit is enforced — the value is accepted without any validation.

**Impact:** Potential risk of overflow, chart/gauge rendering issues, or calculation errors in reports further downstream (not directly tested, but flagged as a risk area).

---

## BUG-03 — Cash balance field does not accept comma as decimal separator

**Related test case:** TC-07
**Severity:** Medium
**Priority:** Medium

**Environment:** Google Chrome, Desktop, Web app

**Steps to reproduce:**
1. On "Define your cash balance," enter "100,50"
2. Compare with "100.50"

**Expected behavior:** Since the app is being accessed from Portugal — where the European standard uses a comma as the decimal separator — the field should accept at least the local format, ideally both.

**Observed behavior:** Only a period is accepted as the decimal separator; comma input is not recognized.

**Impact:** UX friction for European users who naturally type decimal values using their locale's standard format; increases risk of input errors.
