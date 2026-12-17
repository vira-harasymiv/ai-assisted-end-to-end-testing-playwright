# Test Plan 02: Customer Registration

**Application:** https://practicesoftwaretesting.com
**Entry point:** `/auth/register` (link "Register your account" on the login page)
**Seed file:** `tests/seed.spec.ts`
**Starting state:** Logged out, fresh browser session. Each run must use a unique email address.

**Test data**
- Unique email per run, for example `qa+<timestamp>@example.com`.
- Valid date of birth in `YYYY-MM-DD` format, for example `1990-05-15`.
- Country: "Austria".

**Note:** The registration form has more required fields than those listed below (for example email and password). Fill every required field shown on the page. Exact field labels were not all captured during exploration, so confirm them on the first run.

---

## Scenario 2.1: Register a new customer with valid data

**Priority:** High

**Steps**
1. Navigate to `/auth/register`.
2. Confirm the heading "Customer registration" is visible.
3. Enter a first name in "First name".
4. Enter a last name in "Last name".
5. Enter `1990-05-15` in "Date of Birth *".
6. Select "Austria" in "Country".
7. Fill the remaining required fields with valid values (unique email, password meeting the password rules).
8. Submit the form.

**Expected outcomes**
- The account is created and the user is signed in, or the user is redirected to a confirmation or login state.
- The header shows the new account name.

**Success criteria:** A new account can be used to log in afterwards (see Scenario 1.1 with the new credentials).
**Failure conditions:** Required fields are ignored, the form errors, or the account cannot be used to log in.

---

## Scenario 2.2: Registering with an email that already exists is rejected

**Priority:** High

**Steps**
1. Navigate to `/auth/register`.
2. Fill all required fields, using `customer@practicesoftwaretesting.com` as the email.
3. Submit the form.

**Expected outcomes**
- The account is not created again.
- An error message is shown.

**Success criteria:** The duplicate is refused with a visible error.
**Failure conditions:** A duplicate account is created, or the form fails silently.

---

## Scenario 2.3: Required fields are enforced

**Priority:** High

**Steps**
1. Navigate to `/auth/register`.
2. Leave "First name" empty and fill the other fields with valid data.
3. Submit the form.
4. Repeat, leaving "Last name" empty.
5. Repeat, leaving "Date of Birth *" empty.

**Expected outcomes**
- Each submission is blocked.
- The user stays on `/auth/register`.

**Success criteria:** No account is created when a required field is empty.
**Failure conditions:** The form submits with an empty required field.

---

## Scenario 2.4: Date of Birth format is validated

**Priority:** Medium

**Steps**
1. Navigate to `/auth/register`.
2. Enter `15/05/1990` in "Date of Birth *".
3. Fill the other fields with valid data and submit.

**Expected outcomes**
- The form does not accept a date that is not in `YYYY-MM-DD` format.

**Success criteria:** The non-ISO date is rejected or not accepted into the field.
**Failure conditions:** The application creates an account with a malformed date.

---

## Scenario 2.5: Country selection is optional and has a long list

**Priority:** Low

**Steps**
1. Navigate to `/auth/register`.
2. Open the "Country" dropdown.
3. Confirm the list starts with "Albania" and contains "Austria".

**Expected outcomes**
- The country list is complete and in alphabetical order.

**Success criteria:** Options are present and sorted.
**Failure conditions:** The list is missing options or is out of order.

---

## Scenario 2.6: Link back to login

**Priority:** Low

**Steps**
1. Navigate to `/auth/register`.
2. Click "Sign in" in the main menu.

**Expected outcomes**
- The user lands on `/auth/login`.

**Success criteria:** The navigation works.
**Failure conditions:** The link is broken.
