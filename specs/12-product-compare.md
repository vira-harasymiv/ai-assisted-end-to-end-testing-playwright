# Test Plan 12: Product Compare

**Application:** https://practicesoftwaretesting.com
**Seed file:** `tests/seed.spec.ts`
**Starting state:** Logged out, fresh browser session.

**Note:** The compare feature was only partially inspected. Each product card and the product detail page have a "Compare" button. The result view was not captured during exploration. Confirm the exact compare UI on the first run before asserting on it.

---

## Scenario 12.1: Compare button is shown on each product card

**Priority:** Medium

**Steps**
1. Navigate to `/category/hand-tools`.
2. Read the first product card.

**Expected outcomes**
- The card has a "Compare" button.

**Success criteria:** The button is present on cards.
**Failure conditions:** The button is missing.

---

## Scenario 12.2: Compare button is shown on the product detail page

**Priority:** Medium

**Steps**
1. Open `/product/01M9XMN940KP8H6PMHTX5892K7`.
2. Check "Compare".

**Expected outcomes**
- The "Compare" button is visible and enabled.

**Success criteria:** The button is present.
**Failure conditions:** The button is missing or disabled.

---

## Scenario 12.3: Clicking Compare selects a product for comparison

**Priority:** Medium

**Steps**
1. Navigate to `/category/hand-tools`.
2. Click "Compare" on "Pliers".
3. Observe the page.

**Expected outcomes**
- The product is marked as selected for comparison, or a comparison indicator appears. Confirm the indicator on the first run.

**Success criteria:** Some visible change confirms the selection.
**Failure conditions:** Clicking Compare has no visible effect.

---

## Scenario 12.4: Compare two products

**Priority:** Medium

**Steps**
1. On `/category/hand-tools`, click "Compare" on "Pliers".
2. Click "Compare" on "Hammer".
3. Open the comparison view.

**Expected outcomes**
- The comparison view shows both products side by side with their price and specifications.

**Success criteria:** Both products appear in the comparison.
**Failure conditions:** Only one product appears, or the wrong product appears.

**Note:** Verify the comparison view layout on the first run.

---

## Scenario 12.5: Remove a product from the comparison

**Priority:** Low

**Steps**
1. Compare two products (Scenario 12.4).
2. Remove one of them from the comparison.

**Expected outcomes**
- Only the remaining product stays in the comparison.

**Success criteria:** The removed product is no longer shown.
**Failure conditions:** The removed product is still listed.
