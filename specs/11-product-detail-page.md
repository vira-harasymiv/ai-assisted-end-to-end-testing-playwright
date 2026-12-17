# Test Plan 11: Product Detail Page

**Application:** https://practicesoftwaretesting.com
**Seed file:** `tests/seed.spec.ts`
**Starting state:** Logged out, fresh browser session.

**Reference product:** "Pliers" at `/product/01M9XMN940KP8H6PMHTX5892K7`, price $12.01, brand "ForgeFlex Tools", CO2 rating A-E.

---

## Scenario 11.1: Product details are shown

**Priority:** High

**Steps**
1. Navigate to `/product/01M9XMN940KP8H6PMHTX5892K7`.

**Expected outcomes**
- The heading "Pliers" is shown.
- The subtitle shows "Pliers ForgeFlex Tools".
- The price "$12.01" and the CO2 rating are shown.
- A description paragraph is shown.
- An image of the product is shown with the alt text "Pliers".

**Success criteria:** Name, brand, price, description and image are all present.
**Failure conditions:** Any of these is missing or shows another product's data.

---

## Scenario 11.2: Specifications table

**Priority:** Medium

**Steps**
1. On the "Pliers" page, scroll to "Specifications".

**Expected outcomes**
- The table lists "Handle Material: Rubber", "Length: 180mm", "Material: Carbon Steel", "Warranty: 1years" and "Weight: 280g".

**Success criteria:** All five rows are present with the right values.
**Failure conditions:** A row is missing or has the wrong value.

---

## Scenario 11.3: Quantity starts at 1 and can be changed

**Priority:** High

**Steps**
1. On the "Pliers" page, read the "Quantity" field.
2. Click "Increase quantity" twice.
3. Click "Decrease quantity" once.

**Expected outcomes**
- The quantity starts at 1.
- After step 2 it is 3. After step 3 it is 2.

**Success criteria:** The quantity follows the buttons.
**Failure conditions:** The value does not change or goes below 1.

---

## Scenario 11.4: Quantity cannot go below 1

**Priority:** High

**Steps**
1. On the "Pliers" page, with quantity 1, click "Decrease quantity".

**Expected outcomes**
- The quantity stays at 1.

**Success criteria:** Minimum quantity is 1.
**Failure conditions:** The quantity becomes 0 or negative.

---

## Scenario 11.5: Add to cart from the detail page

**Priority:** High

**Steps**
1. Open the "Pliers" page with quantity 1.
2. Click "Add to cart".

**Expected outcomes**
- The header cart badge increases by 1.
- The cart link points to `/checkout`.

**Success criteria:** The cart count goes up by the added quantity.
**Failure conditions:** The badge does not change or the item is not added.

**Cleanup:** Remove the item in the cart (see Plan 14) so the next run starts fresh.

---

## Scenario 11.6: Add to cart with a quantity above 1

**Priority:** Medium

**Steps**
1. Open the "Pliers" page.
2. Click "Increase quantity" twice (quantity 3).
3. Click "Add to cart".
4. Open the cart.

**Expected outcomes**
- The cart shows "Pliers" with quantity 3 and a total of $36.03.

**Success criteria:** The cart line matches the chosen quantity and the total is correct.
**Failure conditions:** The quantity or total is wrong.

---

## Scenario 11.7: Out-of-stock product cannot be added

**Priority:** High

**Steps**
1. Open the "Long Nose Pliers" product (listed as "Out of stock" in the catalogue). Find its product link on `/category/hand-tools`.
2. Try to click "Add to cart".

**Expected outcomes**
- The item is not added, or the button is disabled, or a clear out-of-stock message is shown.

**Success criteria:** An out-of-stock item cannot be added to the cart.
**Failure conditions:** The item is added to the cart as available.
**Note:** Verify the exact out-of-stock behaviour on the first run.

---

## Scenario 11.8: Related products link to other product pages

**Priority:** Low

**Steps**
1. On the "Pliers" page, scroll to "Related products".
2. Click "Bolt Cutters".

**Expected outcomes**
- The product page for "Bolt Cutters" opens.

**Success criteria:** The related product link goes to the correct product.
**Failure conditions:** The link is broken or goes to the wrong product.

---

## Scenario 11.9: Favourite button is available

**Priority:** Medium

**Steps**
1. On the "Pliers" page, check the buttons "Add to favourites" and "Compare".

**Expected outcomes**
- Both buttons are visible.

**Success criteria:** The buttons are present (behaviour is covered in Plans 12 and 13).
**Failure conditions:** A button is missing.

---

## Scenario 11.10: Unknown product ID

**Priority:** Low

**Steps**
1. Navigate to `/product/00000000000000000000000000`.

**Expected outcomes**
- The app shows a not-found state or redirects. It must not show a blank page or a crash.

**Success criteria:** A sensible state for an unknown product.
**Failure conditions:** A blank or broken page.
