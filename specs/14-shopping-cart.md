# Test Plan 14: Shopping Cart

**Application:** https://practicesoftwaretesting.com
**Seed file:** `tests/seed.spec.ts`
**Starting state:** Logged out, fresh browser session, empty cart.

**Cart location:** The header cart link (shows a count badge) goes to `/checkout`, which is the cart page (step "Cart 1" of the checkout steps).

**Reference product:** "Pliers" (`/product/01M9XMN940KP8H6PMHTX5892K7`), $12.01.

---

## Scenario 14.1: Cart badge updates when a product is added

**Priority:** High

**Steps**
1. Open the "Pliers" page.
2. Click "Add to cart".
3. Read the cart badge in the header.

**Expected outcomes**
- The badge shows "1".

**Success criteria:** The badge reflects the item count.
**Failure conditions:** The badge is missing or the count is wrong.

---

## Scenario 14.2: Cart page shows the item, quantity, price and total

**Priority:** High

**Steps**
1. Add "Pliers" to the cart.
2. Click the cart link in the header.

**Expected outcomes**
- The table headers are "Item", "Quantity", "Price" and "Total".
- The row shows "Pliers", quantity 1, price $12.01 and total $12.01.
- The "Total" row shows $12.01.

**Success criteria:** Every value is correct.
**Failure conditions:** Any value is missing or wrong.

---

## Scenario 14.3: Change the quantity in the cart

**Priority:** High

**Steps**
1. Add "Pliers" to the cart.
2. On `/checkout`, change the quantity spinbutton "Quantity for Pliers" to 3.
3. Move focus away from the field, or wait for the update.

**Expected outcomes**
- The line total becomes $36.03 and the cart total becomes $36.03.
- The cart badge reflects 3.

**Success criteria:** Totals and badge update together.
**Failure conditions:** Totals are not updated, or the badge differs from the cart.

---

## Scenario 14.4: Quantity cannot be set to zero or a negative value

**Priority:** Medium

**Steps**
1. On `/checkout`, set "Quantity for Pliers" to 0.
2. Set it to -1.

**Expected outcomes**
- Zero and negative values are not accepted. The item is removed or the value is reset to a valid quantity.

**Success criteria:** No zero or negative line is kept.
**Failure conditions:** A negative total or a zero line remains.

---

## Scenario 14.5: Continue Shopping returns to the catalogue

**Priority:** Medium

**Steps**
1. Add "Pliers" to the cart and open `/checkout`.
2. Click "Continue Shopping".

**Expected outcomes**
- The user returns to the catalogue, and the cart still contains "Pliers".

**Success criteria:** Navigation works and the cart is kept.
**Failure conditions:** The cart is emptied or the button does nothing.

---

## Scenario 14.6: Cart keeps items across a page reload

**Priority:** Medium

**Steps**
1. Add "Pliers" to the cart.
2. Reload the page.

**Expected outcomes**
- The cart still has "Pliers" and the badge still shows 1.

**Success criteria:** The cart is persisted.
**Failure conditions:** The cart is empty after reload.

---

## Scenario 14.7: Add two different products

**Priority:** Medium

**Steps**
1. Add "Pliers" to the cart.
2. Add "Hammer" (`/product/01M9XMN94TE37PA0Q2V7XW87XA`) to the cart.
3. Open `/checkout`.

**Expected outcomes**
- Two rows are shown, one per product.
- The cart total is the sum of both line totals ($12.01 + $12.58 = $24.59).

**Success criteria:** Both rows and the sum are correct.
**Failure conditions:** A row is missing or the total is wrong.

---

## Scenario 14.8: Empty cart

**Priority:** Medium

**Steps**
1. With an empty cart, navigate to `/checkout`.

**Expected outcomes**
- No product rows are shown and the total is zero or empty.
- "Proceed to checkout" is not offered, or it is blocked.

**Success criteria:** The empty state is clear and checkout is not possible.
**Failure conditions:** Checkout proceeds with an empty cart.
**Note:** Verify the exact empty-cart message on the first run.

---

## Scenario 14.9: Remove an item from the cart

**Priority:** High

**Steps**
1. Add "Pliers" to the cart.
2. On `/checkout`, use the row's remove control.

**Expected outcomes**
- The row is removed and the total updates to $0 or the empty state is shown.

**Success criteria:** The item is removed and the badge updates.
**Failure conditions:** The item remains after removal.
