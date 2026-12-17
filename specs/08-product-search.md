# Test Plan 08: Product Search

**Application:** https://practicesoftwaretesting.com
**Seed file:** `tests/seed.spec.ts`
**Starting state:** Logged out, fresh browser session on `/`.

---

## Scenario 8.1: Search with a term that matches products

**Priority:** High

**Steps**
1. Navigate to `/`.
2. Enter `pliers` in the "Search" textbox.
3. Click the "Search" button.

**Expected outcomes**
- The results show products whose names contain "pliers" (for example "Pliers", "Combination Pliers", "Long Nose Pliers", "Slip Joint Pliers").
- Four results were observed on the first exploration.

**Success criteria:** Every result name contains the search term.
**Failure conditions:** No results for a matching term, or results that do not match.

---

## Scenario 8.2: Search is case-insensitive

**Priority:** Medium

**Steps**
1. Search for `PLIERS`.
2. Search for `pliers`.

**Expected outcomes**
- Both searches return the same products.

**Success criteria:** Results are the same for both casings.
**Failure conditions:** The results differ by case.

---

## Scenario 8.3: Search with no matching products shows an empty result

**Priority:** High

**Steps**
1. Search for `zzqqxxnothing`.

**Expected outcomes**
- No product cards are shown.
- The page does not error.

**Success criteria:** An empty result without an error.
**Failure conditions:** An error is shown, or products that do not match are listed.

---

## Scenario 8.4: Empty search does not filter the catalogue

**Priority:** Medium

**Steps**
1. Click the "Search" button with the search box empty.

**Expected outcomes**
- The full product list is shown, or the state is unchanged.
- No error is shown.

**Success criteria:** No filtering and no error.
**Failure conditions:** The result list is emptied with an empty term, or an error appears.

---

## Scenario 8.5: Clear search with the "X" button

**Priority:** Medium

**Steps**
1. Search for `pliers`.
2. Click the "X" button next to the search box.

**Expected outcomes**
- The search box is cleared.
- The product list returns to the unfiltered state (or the search is reset).

**Success criteria:** The filter is removed.
**Failure conditions:** The filter remains after clearing.

---

## Scenario 8.6: Search works together with a sort order

**Priority:** Low

**Steps**
1. Search for `pliers`.
2. Select "Price (Low - High)" in the sort combobox.

**Expected outcomes**
- The results stay limited to "pliers" products and are ordered by price, low to high.

**Success criteria:** Both the search filter and the sort apply.
**Failure conditions:** The sort resets the search, or the results are not ordered.

---

## Scenario 8.7: Search results open the product page

**Priority:** Medium

**Steps**
1. Search for `pliers`.
2. Click the "Pliers" card.

**Expected outcomes**
- The product detail page for "Pliers" opens at `/product/01M9XMN940KP8H6PMHTX5892K7`.

**Success criteria:** The product page opens with the right product.
**Failure conditions:** The wrong product opens or the link fails.
