# Test Plan 10: Price Range Filter

**Application:** https://practicesoftwaretesting.com
**Seed file:** `tests/seed.spec.ts`
**Starting state:** Logged out, fresh browser session on `/`.

**Control:** The "Price Range" slider (ngx-slider) has a minimum handle ("ngx-slider") and a maximum handle ("ngx-slider-max"). The scale is 0 to 200 in steps of 1, and the default range is 1 to 100 (the labels show "0", "200", "1" and "100").

**Tip:** Prefer keyboard control on the slider handles (arrow keys) to make the tests stable.

---

## Scenario 10.1: Slider shows the default range

**Priority:** High

**Steps**
1. Navigate to `/`.
2. Read the slider labels.

**Expected outcomes**
- The minimum handle is at 1 and the maximum handle is at 100.
- The scale ends are shown as 0 and 200.

**Success criteria:** The default range is 1 to 100.
**Failure conditions:** The default range differs or the labels are missing.

---

## Scenario 10.2: Narrowing the range reduces the results

**Priority:** High

**Steps**
1. Navigate to `/`.
2. Note the number of product cards.
3. Move the maximum handle down so the range becomes 1 to 20.

**Expected outcomes**
- Only products priced between the two values are shown.
- The count is less than or equal to the count in step 2.

**Success criteria:** Every visible price is within the selected range.
**Failure conditions:** A product outside the range is still shown.

---

## Scenario 10.3: Price boundaries are inclusive

**Priority:** Medium

**Steps**
1. Set the range so that a known product's price is the maximum (for example "Pliers" at $12.01: set max to 12).
2. Check whether "Pliers" is shown.
3. Set the max to 11 and check again.

**Expected outcomes**
- With max 12, "Pliers" is listed. With max 11, it is not.

**Success criteria:** The boundary matches the displayed price.
**Failure conditions:** The product at the boundary is wrongly included or excluded.

---

## Scenario 10.4: Price range combines with a category filter

**Priority:** Medium

**Steps**
1. Tick "Hand Tools".
2. Set the range to 1 to 15.

**Expected outcomes**
- Results are Hand Tools products priced between 1 and 15.

**Success criteria:** Both filters apply.
**Failure conditions:** One filter is ignored.

---

## Scenario 10.5: Range with no products shows an empty state

**Priority:** Low

**Steps**
1. Set the range to the smallest possible width that contains no products (for example 1 to 1).

**Expected outcomes**
- No products are shown and the page does not error.

**Success criteria:** Empty state with no error.
**Failure conditions:** An error is shown or unmatched products appear.

---

## Scenario 10.6: Minimum cannot be set above maximum

**Priority:** Medium

**Steps**
1. Try to move the minimum handle above the maximum handle.

**Expected outcomes**
- The handles do not cross. The minimum stops at the maximum.

**Success criteria:** The slider keeps min less than or equal to max.
**Failure conditions:** The range becomes inverted.
