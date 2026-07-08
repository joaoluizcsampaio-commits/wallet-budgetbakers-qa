# Test Cases — Wallet by BudgetBakers (Onboarding & First Use)

**Application:** Wallet by BudgetBakers — Web
**URL:** https://web.budgetbakers.com/sign-in
**Environment:** Google Chrome, Desktop
**Tester:** João Sampaio
**Scope:** Registration/onboarding, dashboard initial state, first transaction entry

---

## TC-01 — Base currency field is pre-filled with a default value the user can bypass without interacting

**Priority:** High
**Type:** Functional / Negative

**Preconditions:** New user, no existing account, starting sign-up via Google account.

**Steps:**
1. Navigate to https://web.budgetbakers.com/sign-in
2. Register using a Google account
3. On the "Select base currency" step, do **not** open or interact with the currency dropdown
4. Click "Confirm currency" directly

**Expected result:** The system should require an explicit, deliberate selection from the user for a field this consequential (base currency drives every balance, conversion, and report in the app going forward), per basic error-prevention UX principles — either by disabling "Confirm" until the field is touched, or by not pre-populating it with an arbitrary value.

**Actual result:** The field comes pre-filled with "CZK - Czech Republic Koruna" and the "Confirm currency" button is active by default, allowing the user to advance without ever opening the dropdown.

**Status:** Fail

**Notes:** This is not about the app failing to auto-detect locale (no evidence the field is meant to use geolocation, and no such requirement is documented). The defect is the *absence of a forcing function* on a financially critical, hard-to-reverse field.

---

## TC-02 — Base currency dropdown supports text search

**Priority:** Medium
**Type:** Functional / Exploratory

**Preconditions:** User has reached the "Select base currency" step.

**Steps:**
1. Open the currency dropdown
2. Type "EUR" to filter

**Expected result:** The EUR option is displayed when "EUR" is typed.

**Actual result:** The EUR option is displayed when "EUR" is typed.

**Status:** Pass

---

## TC-03 — Initial cash balance field accepts 0 as a valid value

**Priority:** Low
**Type:** Functional / Positive

**Preconditions:** User is on the "Define your cash balance" step.

**Steps:**
1. Leave the "Cash balance" field at its default value (0)
2. Click "Confirm cash balance"

**Expected result:** User advances to the next step; 0 is treated as a legitimate starting balance.

**Actual result:** User advances to the success screen ("Success! Your first account was created").

**Status:** Pass

---

## TC-04 — Initial cash balance field: negative value boundary

**Priority:** Medium
**Type:** Boundary Value / Negative

**Preconditions:** User is on the "Define your cash balance" step.

**Steps:**
1. Enter a negative value (e.g. -100) into the "Cash balance" field
2. Click "Confirm cash balance"

**Expected result:** Field should reject negative input or show a validation message — a cash balance (physical wallet money) cannot logically be negative.

**Actual result:** The field does not accept a negative sign at all.

**Status:** Pass

---

## TC-05 — Initial cash balance field: non-numeric input

**Priority:** Medium
**Type:** Negative

**Preconditions:** User is on the "Define your cash balance" step.

**Steps:**
1. Attempt to type letters or special characters (e.g. "abc", "!!") into the "Cash balance" field

**Expected result:** Field should block non-numeric characters entirely (input-level validation) or show an error before allowing submission.

**Actual result:** Non-numeric characters are blocked at input level.

**Status:** Pass

---

## TC-06 — Initial cash balance field: extreme upper boundary

**Priority:** Low
**Type:** Boundary Value

**Preconditions:** User is on the "Define your cash balance" step.

**Steps:**
1. Enter an extremely large value (e.g. 999999999999) into the "Cash balance" field
2. Click "Confirm cash balance"

**Expected result:** Either the app enforces a sane upper limit with a clear message, or it accepts and correctly displays/formats large values without breaking the UI (dashboard, gauges, charts).

**Actual result:** No upper limit is enforced at all — the value is accepted without any validation.

**Status:** Fail

---

## TC-07 — Initial cash balance field: decimal separator (comma vs. period)

**Priority:** Low
**Type:** Boundary Value

**Preconditions:** User is on the "Define your cash balance" step.

**Steps:**
1. Enter "100,50" (comma separator)
2. Compare with "100.50" (period separator)

**Expected result:** Given the app is being accessed from Portugal (where the European standard uses a comma as the decimal separator), the field should support at least the local format, or both.

**Actual result:** The field only accepts a period as the decimal separator; comma is not recognized.

**Status:** Fail

**Notes:** UX friction for European users who type numbers using their locale's standard format.

---

## TC-08 — Dashboard renders correctly immediately after onboarding with zero data

**Priority:** Medium
**Type:** Functional / Positive

**Preconditions:** User has just completed onboarding (Steps 1–3), no transactions logged yet.

**Steps:**
1. Click "Continue to dashboard" on the success screen
2. Observe the dashboard state

**Expected result:** Dashboard loads without errors; widgets reflect a genuine "no data yet" state.

**Actual result:** Dashboard loads. "Panel" widget shows three gauges (Balance, Cash Flow, Expenses) all at 0, needle centered in the orange zone. "Balance Trend" chart shows a flat line at €0.00 across the month. "Expense Structure" widget is present below the fold.

**Status:** Pass (with observation below)

---

## TC-09 — Gauge widgets do not visually distinguish "zero because no data exists" from "zero as a real value"

**Priority:** Low
**Type:** UX / Usability

**Preconditions:** Same as TC-08.

**Steps:**
1. Observe the three gauge widgets (Balance, Cash Flow, Expenses) on a fresh account

**Expected result:** N/A — this is a usability observation, not a functional failure. Flagged because a new user with 0 transactions and a user with genuinely balanced income/expenses would see an identical gauge state, which could be confusing.

**Actual result:** All three gauges show identical needle position (center, orange zone) regardless of whether this reflects "no data" or "value is literally zero."

**Status:** Observation only — not a Pass/Fail defect, logged for completeness

---

## TC-10 — First income transaction entry

**Priority:** High
**Type:** Functional / Positive

**Preconditions:** Onboarding complete, dashboard loaded.

**Steps:**
1. Click "+ Add Record"
2. Select transaction type: Income
3. Enter "€1000"
4. Select category "Income"
5. Click "Save record"

**Expected result:** Transaction is saved and reflected in the dashboard balance/trend widgets.

**Actual result:** Transaction saved and reflected in the dashboard widgets.

**Status:** Pass

---

## TC-11 — First expense transaction entry

**Priority:** High
**Type:** Functional / Positive

**Preconditions:** Onboarding complete, dashboard loaded.

**Steps:**
1. Click "+ Add Record"
2. Select transaction type: Expense
3. Enter "€500"
4. Set category "Food"
5. Click "Save record"

**Expected result:** Transaction is saved and reflected in the dashboard balance/trend/expense-structure widgets.

**Actual result:** Transaction saved and reflected in the dashboard widgets.

**Status:** Pass

---

## TC-12 — State persistence when navigating back / refreshing during onboarding

**Priority:** Medium
**Type:** Functional / State

**Preconditions:** User is at any onboarding step.

**Steps:**
1. Select a currency → advance → click "Back" → check if the selected currency is retained
2. Mid-onboarding, refresh the page (F5) → check if progress resets

**Expected result:** State should persist correctly across navigation and page reloads.

**Actual result:** State remains correct when navigating back or reloading the web app.

**Status:** Pass

---

## TC-13 — Second account/card: does balance merge or stay separate?

**Priority:** Medium
**Type:** Functional

**Preconditions:** Onboarding complete, "Cash" account already exists.

**Steps:**
1. On the dashboard, click "+ Add Account" or "+ Add Card"
2. Create a second account
3. Check whether the balance consolidates or stays separate

**Expected result:** Multi-account balance behavior should be clear and consistent.

**Actual result:** Balances remain separate and clearly distinguished between accounts.

**Status:** Pass

---

## Summary

| ID | Title | Status |
|----|-------|--------|
| TC-01 | Currency pre-fill bypassable without interaction | Fail |
| TC-02 | Currency dropdown text search | Pass |
| TC-03 | Cash balance accepts 0 | Pass |
| TC-04 | Cash balance negative boundary | Pass |
| TC-05 | Cash balance non-numeric input | Pass |
| TC-06 | Cash balance upper boundary | Fail |
| TC-07 | Cash balance decimal separator | Fail |
| TC-08 | Dashboard zero-data state | Pass |
| TC-09 | Gauge zero-state ambiguity | Observation |
| TC-10 | First income entry | Pass |
| TC-11 | First expense entry | Pass |
| TC-12 | State persistence (back/refresh) | Pass |
| TC-13 | Second account balance separation | Pass |

**Result: 10 Pass / 3 Fail / 1 Observation — 13 test cases total**
