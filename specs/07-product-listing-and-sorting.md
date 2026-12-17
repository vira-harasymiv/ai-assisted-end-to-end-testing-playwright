# Test Plan 07: Product Listing, Sorting and Pagination

**Application:** https://practicesoftwaretesting.com
**Seed file:** `tests/seed.spec.ts`
**Starting state:** Logged out, fresh browser session. No filters applied.

**Note on data:** The demo catalogue is shared. Some brand and category names include unrelated "qa-..." entries added by other test runs. Do not assert on those names. Assert on structure (a product card exists, prices are numbers) and on the named products listed below only when needed.

---

## Scenario 7.1: Homepage lists products with name, price and CO2 rating

**Priority:** High

**Steps**
1. Navigate to `/`.
2. Wait for the product cards to load.
3. Read the first card.

**Expected outcomes**
- Multiple product cards are shown.
- Each card has a product name, a price in dollars (for example "$12.01") and a CO2 rating from "A" to "E".

**Success criteria:** Cards show all three fields.
**Failure conditions:** Cards are empty, a field is missing, or a price is not a valid amount.

---

## Scenario 7.2: Sort by Name (A - Z)

**Priority:** High

**Steps**
1. Navigate to `/`.
2. Select "Name (A - Z)" in the "sort" combobox.
3. Read the product names in order.

**Expected outcomes**
- The names are in ascending alphabetical order.

**Success criteria:** Each name is alphabetically at or after the previous one.
**Failure conditions:** The order is not alphabetical.

---

## Scenario 7.3: Sort by Name (Z - A)

**Priority:** Medium

**Steps**
1. Navigate to `/`.
2. Select "Name (Z - A)".

**Expected outcomes**
- The first product is alphabetically last (for example "Wood Saw" was the first item observed).

**Success criteria:** Names are in descending order.
**Failure conditions:** The order is not descending.

---

## Scenario 7.4: Sort by Price (High - Low) and (Low - High)

**Priority:** High

**Steps**
1. Navigate to `/`.
2. Select "Price (High - Low)".
3. Read the prices in order.
4. Select "Price (Low - High)".
5. Read the prices in order.

**Expected outcomes**
- Step 3: prices are non-increasing.
- Step 5: prices are non-decreasing.

**Success criteria:** Both orders are correct.
**Failure conditions:** Prices are out of order in either direction.

---

## Scenario 7.5: Sort by CO2 Rating

**Priority:** Medium

**Steps**
1. Select "CO₂ Rating (A - E)" and read the ratings in order.
2. Select "CO₂ Rating (E - A)" and read the ratings in order.

**Expected outcomes**
- "A - E" orders ratings from A to E. "E - A" orders them from E to A.

**Success criteria:** Ratings follow the selected order.
**Failure conditions:** Ratings are out of order.

---

## Scenario 7.6: Pagination moves between pages

**Priority:** High

**Steps**
1. Navigate to `/category/hand-tools`.
2. Note the product names on page 1.
3. Click "Page-2".
4. Note the product names on page 2.

**Expected outcomes**
- Pagination shows "Previous", "Page-1", "Page-2", "Page-3" and "Next".
- Page 2 shows products that are not on page 1.
- The URL or the page state reflects page 2.

**Success criteria:** Page 2 shows a different set of products.
**Failure conditions:** Page 2 repeats page 1 or no products are shown.

---

## Scenario 7.7: Previous and Next move through pages

**Priority:** Medium

**Steps**
1. Navigate to `/category/hand-tools` (page 1).
2. Click "Next". Confirm page 2 is shown.
3. Click "Previous". Confirm page 1 is shown again.

**Expected outcomes**
- The page numbers and the product set change as expected.

**Success criteria:** Navigation is correct in both directions.
**Failure conditions:** "Previous" or "Next" does nothing or shows the wrong page.

---

## Scenario 7.8: Out-of-stock product is marked on the card

**Priority:** Medium

**Steps**
1. Navigate to `/category/hand-tools`.
2. Find the card for "Long Nose Pliers".

**Expected outcomes**
- The card shows "Out of stock" next to the CO2 rating.

**Success criteria:** The out-of-stock state is visible on the card.
**Failure conditions:** The product shows as available, or the label is missing.
