# Test Plan 19: Invoices

**Application:** https://practicesoftwaretesting.com
**Seed file:** `tests/seed.spec.ts`
**Starting state:** Logged in as the customer account. The account already has invoices from earlier activity.

**Test data:** Customer account `customer@practicesoftwaretesting.com` / `welcome01`.

**Table columns:** "Invoice Number", "Billing Address", "Invoice Date", "Total", and a "Details" link per row. Invoice numbers look like `INV-2026000000N`, and each "Details" link goes to `/account/invoices/<id>`.

---

## Scenario 19.1: Invoices page lists the account's invoices

**Priority:** High

**Steps**
1. Navigate to `/account/invoices`.

**Expected outcomes**
- The heading "Invoices" is shown.
- The table has the five columns listed above.
- At least one invoice row is shown, with a number, billing address, date, total and "Details" link.

**Success criteria:** Rows are shown with all values.
**Failure conditions:** The table is missing, empty when invoices exist, or has missing values.

---

## Scenario 19.2: Invoices are sorted newest first

**Priority:** Medium

**Steps**
1. Read the "Invoice Date" column for all rows.

**Expected outcomes**
- The dates are in descending order (newest first).

**Success criteria:** The order is newest first.
**Failure conditions:** The order is not by date, or the dates are inconsistent.

---

## Scenario 19.3: Totals are formatted as currency

**Priority:** Medium

**Steps**
1. Read the "Total" column.

**Expected outcomes**
- Each total is shown with a dollar sign and two decimal places (for example "$855.58").

**Success criteria:** All totals have the same format.
**Failure conditions:** A total is missing its currency or decimal places.

---

## Scenario 19.4: Open an invoice's details

**Priority:** High

**Steps**
1. On `/account/invoices`, click "Details" on the first row.

**Expected outcomes**
- The URL becomes `/account/invoices/<id>` for that invoice.
- The invoice details are shown and match the invoice number and total in the row.

**Success criteria:** The details match the row clicked.
**Failure conditions:** The wrong invoice opens or the details do not match.

---

## Scenario 19.5: Invoice detail page shows the line items

**Priority:** Medium

**Steps**
1. Open any invoice's details.
2. Read the items.

**Expected outcomes**
- The items on the invoice are listed with their prices, and the sum matches the invoice total.

**Success criteria:** Line items add up to the total.
**Failure conditions:** The items do not match the total.
**Note:** Verify the exact detail layout on the first run.

---

## Scenario 19.6: Invoices are not visible to a logged-out user

**Priority:** High

**Steps**
1. Sign out.
2. Navigate to `/account/invoices`.

**Expected outcomes**
- No invoice rows are shown. The user is redirected to login or shown a login prompt.

**Success criteria:** No invoice data without a session.
**Failure conditions:** Invoice data is visible to a logged-out user.

---

## Scenario 19.7: A new order appears in the invoice list

**Priority:** Medium

**Steps**
1. Note the top invoice number.
2. Complete an order (see Plan 16, Scenario 16.6).
3. Navigate to `/account/invoices`.

**Expected outcomes**
- A new invoice appears at the top of the list, with the order total.

**Success criteria:** The new order is listed.
**Failure conditions:** No new invoice appears after an order.
