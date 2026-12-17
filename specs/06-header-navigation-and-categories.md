# Test Plan 06: Header Navigation, Categories, Language and Footer

**Application:** https://practicesoftwaretesting.com
**Seed file:** `tests/seed.spec.ts`
**Starting state:** Logged out, fresh browser session.

---

## Scenario 6.1: Logo and "Home" return to the homepage

**Priority:** High

**Steps**
1. Navigate to `/category/hand-tools`.
2. Click the logo "Practice Software Testing - Toolshop".
3. Navigate to `/contact`.
4. Click "Home" in the main menu.

**Expected outcomes**
- Step 2 and step 4 both lead to `/`.
- The product catalogue is shown on the homepage.

**Success criteria:** Both controls return to `/`.
**Failure conditions:** Either control leads elsewhere or does not load the homepage.

---

## Scenario 6.2: Categories menu lists the top-level categories

**Priority:** High

**Steps**
1. Click "Categories" in the main menu.

**Expected outcomes**
- The menu lists "Hand Tools", "Power Tools", "Other", "Special Tools" and "Rentals".

**Success criteria:** All five entries are listed.
**Failure conditions:** An entry is missing.

---

## Scenario 6.3: Each category page loads with the matching heading

**Priority:** High

**Steps**
1. Open `/category/hand-tools`, then `/category/power-tools`, then `/category/other`.
2. On each page, read the page heading.

**Expected outcomes**
- The headings read "Category: Hand Tools", "Category: Power Tools" and "Category: Other".
- Each page lists products.

**Success criteria:** Each category page shows its own heading and products.
**Failure conditions:** A heading is wrong or the page is empty when products exist.

---

## Scenario 6.4: Rentals page is reachable from the Categories menu

**Priority:** Low

**Steps**
1. Click "Categories" in the main menu.
2. Click "Rentals".

**Expected outcomes**
- The user lands on `/rentals`, and the page loads without an error.

**Success criteria:** The page loads.
**Failure conditions:** The page errors or the link is broken.
**Note:** The Rentals page was not inspected in detail. Verify its content on the first run.

---

## Scenario 6.5: Contact link in the header

**Priority:** Medium

**Steps**
1. Click "Contact" in the main menu.

**Expected outcomes**
- The user lands on `/contact` and the "Contact" heading is visible.

**Success criteria:** The contact page loads.
**Failure conditions:** The link is broken.

---

## Scenario 6.6: Language selector lists the available languages

**Priority:** Medium

**Steps**
1. Navigate to `/`.
2. Click the language button (labelled "EN").
3. Read the list.

**Expected outcomes**
- The list contains "DE", "EL", "EN", "ES", "FR", "NL" and "TR".
- "EN" is the currently selected language.

**Success criteria:** All seven options are listed.
**Failure conditions:** An option is missing.
**Note:** Do not switch language in the default test run unless the test specifically covers it. Switching language may affect the text used by other tests.

---

## Scenario 6.7: Footer links

**Priority:** Low

**Steps**
1. Scroll to the footer on `/`.
2. Confirm the links "Learn Test Automation", "API Spector", "GitHub" and "Privacy Policy".
3. Click "Privacy Policy".

**Expected outcomes**
- The footer shows "This is a DEMO application, used for software testing training purpose."
- "Privacy Policy" opens `/privacy`.
- External links point to their own sites and do not replace the app.

**Success criteria:** Footer links are present and correct.
**Failure conditions:** A link is broken or the privacy page does not load.

---

## Scenario 6.8: Unknown URL shows a sensible result

**Priority:** Low

**Steps**
1. Navigate to `/this-page-does-not-exist`.

**Expected outcomes**
- The app shows a not-found state or redirects to the homepage. It must not show a blank page or a raw error.

**Success criteria:** The user is shown a usable page.
**Failure conditions:** A blank or broken page.
