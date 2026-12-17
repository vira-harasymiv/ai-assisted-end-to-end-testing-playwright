# Test Plan 13: Favourites

**Application:** https://practicesoftwaretesting.com
**Seed file:** `tests/seed.spec.ts`
**Starting state:** Logged in as the customer account, with no favourites (remove any left from earlier runs before starting).

**Test data:** Customer account `customer@practicesoftwaretesting.com` / `welcome01`. Reference products: "Pliers" (`/product/01M9XMN940KP8H6PMHTX5892K7`) and "Slip Joint Pliers".

---

## Scenario 13.1: Add a product to favourites

**Priority:** High

**Steps**
1. Open the "Pliers" product page.
2. Click "Add to favourites".
3. Navigate to `/account/favorites`.

**Expected outcomes**
- The Favorites page lists "Pliers" with its image and short description.

**Success criteria:** The product appears on the Favorites page.
**Failure conditions:** The product is missing from Favorites.

---

## Scenario 13.2: Favourites page shows a list of several products

**Priority:** Medium

**Steps**
1. Add "Pliers" and "Slip Joint Pliers" to favourites.
2. Navigate to `/account/favorites`.

**Expected outcomes**
- Both products are listed.

**Success criteria:** Both are shown.
**Failure conditions:** One is missing.

---

## Scenario 13.3: Remove a product from favourites

**Priority:** High

**Steps**
1. On `/account/favorites`, click the remove control for "Pliers".

**Expected outcomes**
- "Pliers" is no longer listed.

**Success criteria:** The product is removed from the list.
**Failure conditions:** The product remains after removal.

---

## Scenario 13.4: Favourites persist after logout and login

**Priority:** Medium

**Steps**
1. Add "Pliers" to favourites.
2. Sign out.
3. Sign in again.
4. Navigate to `/account/favorites`.

**Expected outcomes**
- "Pliers" is still listed.

**Success criteria:** Favourites are stored against the account.
**Failure conditions:** The favourite is lost after re-login.

---

## Scenario 13.5: Favourites are not shown to a logged-out user

**Priority:** High

**Steps**
1. Sign out.
2. Navigate to `/account/favorites`.

**Expected outcomes**
- The favourites list is not shown. The user is redirected or shown a login prompt.

**Success criteria:** No favourites are shown without a session.
**Failure conditions:** The list is visible to a logged-out user.
**Note:** Confirm the exact redirect on the first run.

---

## Scenario 13.6: Guest cannot add a product to favourites

**Priority:** Medium

**Steps**
1. Logged out, open the "Pliers" page.
2. Click "Add to favourites".

**Expected outcomes**
- The item is not saved. The user is asked to log in, or the button has no lasting effect.

**Success criteria:** No favourite is stored for a guest.
**Failure conditions:** The guest favourite is saved without a login.
**Note:** Verify the guest behaviour on the first run.
