# Test Plan 04: Logout and Session Behaviour

**Application:** https://practicesoftwaretesting.com
**Seed file:** `tests/seed.spec.ts`
**Starting state:** Logged out, fresh browser session.

**Test data:** Customer account `customer@practicesoftwaretesting.com` / `welcome01`.

---

## Scenario 4.1: Sign out from the user menu

**Priority:** High

**Preconditions:** Logged in as the customer account (Scenario 1.1).

**Steps**
1. Click the user button in the header (labelled with the account name).
2. In the open menu, click "Sign out".

**Expected outcomes**
- The header shows "Sign in" again and the user button disappears.
- Navigating to `/account` no longer shows the account overview.

**Success criteria:** The session is ended and the logged-out header is shown.
**Failure conditions:** The header still shows the user button, or the account pages remain accessible.

---

## Scenario 4.2: Session persists across page reloads

**Priority:** High

**Preconditions:** Logged in.

**Steps**
1. Navigate to `/account`.
2. Reload the page.
3. Navigate to `/account/profile`.

**Expected outcomes**
- The user stays logged in after the reload.
- The profile page loads with the account's data.

**Success criteria:** Login survives reloads and navigation.
**Failure conditions:** The user is logged out after a reload.

---

## Scenario 4.3: Logged-out user is redirected from account pages

**Priority:** High

**Steps**
1. Ensure the user is logged out.
2. Navigate directly to `/account/invoices`.

**Expected outcomes**
- The user is redirected to the login page, or the account content is not shown.

**Success criteria:** Account data is not shown without a session.
**Failure conditions:** Invoices or profile data are shown to a logged-out user.
**Note:** Confirm the exact redirect target on the first run. Redirects to the homepage were observed for some unknown routes, so verify behaviour per route.

---

## Scenario 4.4: Guest cart survives login

**Priority:** Medium

**Steps**
1. Logged out, open `/product/01M9XMN940KP8H6PMHTX5892K7` (Pliers).
2. Click "Add to cart".
3. Sign in as the customer account.
4. Check the header cart badge and navigate to `/checkout`.

**Expected outcomes**
- The cart badge shows at least 1 after login.
- The cart page lists "Pliers".

**Success criteria:** The guest item is present after login.
**Failure conditions:** The item disappears after login.

**Note:** The cart is shared server-side for the account. Clear it (remove the item) at the end of the scenario so the next run starts fresh.
