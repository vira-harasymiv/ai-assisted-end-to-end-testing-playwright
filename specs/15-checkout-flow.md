# Test Plan 15: Checkout Flow and Step Navigation

**Application:** https://practicesoftwaretesting.com
**Seed file:** `tests/seed.spec.ts`
**Starting state:** Fresh session, cart containing "Pliers" (see Plan 14 for how to add it).

**Checkout steps:** The stepper shows "Cart 1", "Sign in 2", "Billing Address 3" and "Payment 4". For a logged-in user the "Sign in" step is not shown and "Billing Address" and "Payment" continue from the cart.

---

## Scenario 15.1: Guest sees the Sign in step

**Priority:** High

**Steps**
1. Logged out, with "Pliers" in the cart, navigate to `/checkout`.
2. Read the stepper.

**Expected outcomes**
- The stepper shows "Cart", "Sign in", "Billing Address" and "Payment".
- The "Continue Shopping" and "Proceed to checkout" buttons are visible.

**Success criteria:** Guest steps are shown correctly.
**Failure conditions:** The Sign in step is missing for a guest.

---

## Scenario 15.2: Logged-in user goes straight to billing

**Priority:** High

**Preconditions:** Logged in as the customer account.

**Steps**
1. With "Pliers" in the cart, navigate to `/checkout`.
2. Click "Proceed to checkout".

**Expected outcomes**
- The message "Hello Jane Doe, you are already logged in. You can proceed to checkout." is shown.
- The stepper shows "Cart 1", "Billing Address 3" and "Payment 4" (no Sign in step).
- The "Proceed to checkout" button is available for the next step.

**Success criteria:** The user moves on without signing in again.
**Failure conditions:** The user is asked to sign in again, or the step does not advance.

---

## Scenario 15.3: Guest is directed to sign in at step 2

**Priority:** High

**Preconditions:** Logged out, with "Pliers" in the cart.

**Steps**
1. Navigate to `/checkout`.
2. Click "Proceed to checkout".

**Expected outcomes**
- The user is shown the sign-in or register option for step 2.

**Success criteria:** The guest is asked to sign in or register before billing.
**Failure conditions:** A guest reaches billing or payment without signing in.
**Note:** Confirm the exact step 2 layout on the first run.

---

## Scenario 15.4: Returning from later steps keeps the cart

**Priority:** Medium

**Steps**
1. Proceed to step 2 (logged in).
2. Click the "Cart 1" step.

**Expected outcomes**
- The cart still shows "Pliers" with the same quantity and total.

**Success criteria:** The cart is unchanged.
**Failure conditions:** The cart is reset when moving between steps.

---

## Scenario 15.5: Checkout with an empty cart is blocked

**Priority:** High

**Steps**
1. With an empty cart, navigate to `/checkout`.

**Expected outcomes**
- Checkout cannot continue. The user sees an empty state.

**Success criteria:** No payment step is reachable with an empty cart.
**Failure conditions:** The user reaches payment with no items.

---

## Scenario 15.6: Cart total matches the order total

**Priority:** High

**Steps**
1. Add "Pliers" with quantity 2 to the cart.
2. Proceed through the checkout steps to the payment step.

**Expected outcomes**
- The total shown at every step is $24.02 (2 x $12.01).

**Success criteria:** The total is the same at every step.
**Failure conditions:** The total changes between steps.
