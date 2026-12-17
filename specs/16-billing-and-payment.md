# Test Plan 16: Billing Address and Payment

**Application:** https://practicesoftwaretesting.com
**Seed file:** `tests/seed.spec.ts`
**Starting state:** Logged in as the customer account, cart containing "Pliers" (quantity 1).

**Scope note:** The billing and payment steps were not fully inspected during exploration. The steps below describe the expected behaviour in general terms. Capture the exact field labels, payment options and confirmation text on the first run, then refine these scenarios before automating them.

**Test data:** Use a fake address (for example "Test street 1", "Vienna", "1010"). Never use a real card. Use only the test payment values that the demo site publishes for its payment step.

---

## Scenario 16.1: Billing step shows the address form

**Priority:** High

**Steps**
1. From `/checkout`, click "Proceed to checkout".
2. Advance to the "Billing Address" step.

**Expected outcomes**
- The billing address form is shown with its required fields.
- The stepper marks "Billing Address" as the active step.

**Success criteria:** The billing form is available.
**Failure conditions:** The step is skipped or the form is missing.

---

## Scenario 16.2: Required billing fields are enforced

**Priority:** High

**Steps**
1. On the billing step, leave a required field empty.
2. Try to continue.

**Expected outcomes**
- The user cannot continue until the required fields are filled.

**Success criteria:** Validation stops the step.
**Failure conditions:** The user continues with missing required data.

---

## Scenario 16.3: Valid billing address moves to payment

**Priority:** High

**Steps**
1. Fill the billing form with the test address.
2. Continue.

**Expected outcomes**
- The stepper moves to "Payment".

**Success criteria:** The payment step is reached.
**Failure conditions:** The step does not advance with valid data.

---

## Scenario 16.4: Payment step shows the order summary

**Priority:** High

**Steps**
1. Reach the payment step.
2. Read the order summary.

**Expected outcomes**
- The summary shows "Pliers" and the total $12.01.

**Success criteria:** The summary matches the cart.
**Failure conditions:** The summary is missing or differs from the cart.

---

## Scenario 16.5: Payment with invalid payment details is rejected

**Priority:** High

**Steps**
1. On the payment step, enter invalid payment details (for example an empty or malformed card number).
2. Submit the payment.

**Expected outcomes**
- The payment is not accepted and a clear error is shown.
- No order is created.

**Success criteria:** The invalid payment is refused.
**Failure conditions:** The order is placed with invalid payment data.

---

## Scenario 16.6: Successful payment creates an order and invoice

**Priority:** High

**Steps**
1. Complete the payment step with valid test payment values from the demo site.
2. Submit the payment.

**Expected outcomes**
- A confirmation is shown with an order or invoice reference.
- The new invoice appears on `/account/invoices` (see Plan 19).

**Success criteria:** The order is confirmed and an invoice is recorded.
**Failure conditions:** No confirmation, or no invoice is created.

**Cleanup:** Note that this creates shared demo data. Run it only when needed.

---

## Scenario 16.7: Cart is emptied after a successful order

**Priority:** Medium

**Steps**
1. Complete Scenario 16.6.
2. Check the cart badge.

**Expected outcomes**
- The cart is empty after the order is placed.

**Success criteria:** No items remain after the order.
**Failure conditions:** The purchased items remain in the cart.
