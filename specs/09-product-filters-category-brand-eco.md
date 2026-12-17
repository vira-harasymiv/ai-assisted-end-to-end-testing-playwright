# Test Plan 09: Product Filters (Category, Brand, Eco-Friendly)

**Application:** https://practicesoftwaretesting.com
**Seed file:** `tests/seed.spec.ts`
**Starting state:** Logged out, fresh browser session on `/`, no filters checked.

**Note on data:** Brand and category lists include unrelated "qa-..." entries from other test runs. Use only the named entries below.

---

## Scenario 9.1: Filter by a top-level category

**Priority:** High

**Steps**
1. Navigate to `/`.
2. In "By category:", tick "Hand Tools".

**Expected outcomes**
- Only Hand Tools products are shown.
- The sub-categories "Hammer", "Hand Saw", "Wrench", "Screwdriver", "Pliers", "Chisels" and "Measures" appear under "Hand Tools".

**Success criteria:** The list shows only Hand Tools products.
**Failure conditions:** Products from other categories still appear.

---

## Scenario 9.2: Filter by a sub-category

**Priority:** High

**Steps**
1. Navigate to `/`.
2. Tick "Pliers" under "Hand Tools".

**Expected outcomes**
- Only products in the Pliers sub-category are shown (for example "Pliers", "Combination Pliers", "Long Nose Pliers", "Slip Joint Pliers").

**Success criteria:** Every result is a Pliers-type product.
**Failure conditions:** Unrelated products are shown.

---

## Scenario 9.3: Combine two categories

**Priority:** Medium

**Steps**
1. Tick "Hammer" and "Drill".

**Expected outcomes**
- The results include products from both sub-categories and no others.

**Success criteria:** The union of the two categories is shown.
**Failure conditions:** Only one category is applied, or unrelated products appear.

---

## Scenario 9.4: Filter by brand

**Priority:** High

**Steps**
1. Navigate to `/`.
2. In "By brand:", tick "ForgeFlex Tools".

**Expected outcomes**
- Only products from ForgeFlex Tools are shown.
- The product "Pliers" is in the results (it is listed under "ForgeFlex Tools" on its detail page).

**Success criteria:** Every result is from the selected brand.
**Failure conditions:** Products from other brands appear.

---

## Scenario 9.5: Filter by eco-friendly products

**Priority:** Medium

**Steps**
1. Navigate to `/`.
2. Tick "Show only eco-friendly products" under "Sustainability:".

**Expected outcomes**
- Only eco-friendly products are shown.

**Success criteria:** The list is narrowed to eco-friendly items.
**Failure conditions:** Non-eco-friendly products are shown.

---

## Scenario 9.6: Clearing a filter restores the full list

**Priority:** High

**Steps**
1. Tick "Hand Tools" and note the result count.
2. Untick "Hand Tools".

**Expected outcomes**
- The results return to the full list.

**Success criteria:** The full catalogue is restored.
**Failure conditions:** Results remain filtered after unticking.

---

## Scenario 9.7: A filter with no matches shows an empty state

**Priority:** Medium

**Steps**
1. Tick "Show only eco-friendly products".
2. Tick a category or brand that has no eco-friendly products (try several until one returns no results).

**Expected outcomes**
- No product cards are shown, and the page does not error.

**Success criteria:** Empty state with no error.
**Failure conditions:** The page errors or shows products that do not match.

---

## Scenario 9.8: Filters combine with search

**Priority:** Medium

**Steps**
1. Tick "Hand Tools".
2. Search for `pliers`.

**Expected outcomes**
- Results are limited to Hand Tools products whose names contain "pliers".

**Success criteria:** Both filters apply together.
**Failure conditions:** One filter is ignored.

---

## Scenario 9.9: Category page filters are limited to the category

**Priority:** Low

**Steps**
1. Navigate to `/category/hand-tools`.
2. Read the "By category:" list.

**Expected outcomes**
- The category filter lists only Hand Tools sub-categories.

**Success criteria:** The filter matches the category.
**Failure conditions:** Unrelated categories are shown in the list.
