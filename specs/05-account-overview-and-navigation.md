# Test Plan 05: Account Overview and Account Navigation

**Application:** https://practicesoftwaretesting.com
**Seed file:** `tests/seed.spec.ts`
**Starting state:** Logged out, fresh browser session.

**Test data:** Customer account `customer@practicesoftwaretesting.com` / `welcome01`.

---

## Scenario 5.1: Account overview shows the account sections

**Priority:** High

**Preconditions:** Logged in (Scenario 1.1).

**Steps**
1. Navigate to `/account`.

**Expected outcomes**
- The heading "My account" is visible.
- The text "Here you can manage your profile, favorites and orders." is shown.
- Links to "Favorites" (`/account/favorites`), "Profile" (`/account/profile`), "Invoices" (`/account/invoices`) and "Messages" (`/account/messages`) are visible.

**Success criteria:** All four section links are present and lead to their pages.
**Failure conditions:** A section is missing or a link leads to the wrong page.

---

## Scenario 5.2: User menu lists the account pages

**Priority:** High

**Preconditions:** Logged in.

**Steps**
1. Click the user button in the header.
2. Read the menu.

**Expected outcomes**
- The menu contains, in order: "My account", "My favorites", "My profile", "My invoices", "My messages" and "Sign out".
- Each item leads to its page (`/account`, `/account/favorites`, `/account/profile`, `/account/invoices`, `/account/messages`).

**Success criteria:** All items are present and navigate correctly.
**Failure conditions:** An item is missing or navigates to the wrong page.

---

## Scenario 5.3: Messages page loads

**Priority:** Low

**Preconditions:** Logged in.

**Steps**
1. Navigate to `/account/messages` (or use "My messages" in the user menu).

**Expected outcomes**
- The messages page loads without an error and its heading is visible.

**Success criteria:** The page loads.
**Failure conditions:** The page errors or redirects unexpectedly.
**Note:** The Messages page was not inspected in detail during exploration. Verify its content on the first run.

---

## Scenario 5.4: Unknown account sub-route does not show account content

**Priority:** Low

**Preconditions:** Logged in.

**Steps**
1. Navigate to `/account/orders`.

**Expected outcomes**
- The "My account" overview content is not shown in place of the requested page.
- The app shows a home or not-found state.

**Success criteria:** No crash, and the user is shown a sensible state.
**Failure conditions:** A blank or broken page with an unhandled error.
**Note:** During exploration `/account/orders` redirected to the homepage. Record that behaviour as the expected result.
