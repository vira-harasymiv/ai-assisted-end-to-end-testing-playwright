# Test Plan 01: Login

**Application:** https://practicesoftwaretesting.com
**Entry point:** Main menu > "Sign in" (`/auth/login`)
**Seed file:** `tests/seed.spec.ts`
**Starting state:** Logged out, fresh browser session, no cart items.

**Test data**
- Valid customer account: email `customer@practicesoftwaretesting.com`, password `welcome01` (public practice account published for this demo site).
- Unknown account: email `nobody@example.com`, password `wrongpass`.

---

## Scenario 1.1: Successful login with valid credentials

**Priority:** High

**Steps**
1. Navigate to `/`.
2. Click "Sign in" in the main menu.
3. Enter `customer@practicesoftwaretesting.com` in "Email address".
4. Enter `welcome01` in "Password".
5. Click "Login".

**Expected outcomes**
- The page leaves `/auth/login`.
- The header shows a user button labelled with the account name ("Jane Doe") instead of "Sign in".
- The header shows a cart link.

**Success criteria:** Login completes and the user button is visible.
**Failure conditions:** Still on `/auth/login`, an error message is shown for valid credentials, or "Sign in" remains in the header.

---

## Scenario 1.2: Login with a non-existent account shows an error

**Priority:** High

**Steps**
1. Navigate to `/auth/login`.
2. Enter `nobody@example.com` in "Email address".
3. Enter `wrongpass` in "Password".
4. Click "Login".

**Expected outcomes**
- The user stays on `/auth/login`.
- The text "Invalid email or password" is displayed.
- The header still shows "Sign in" and no user button.

**Success criteria:** The generic error message is shown and no session is created.
**Failure conditions:** The user is logged in, the error is missing, or the message reveals whether the email exists.

---

## Scenario 1.3: Login with a valid email and wrong password

**Priority:** High

**Steps**
1. Navigate to `/auth/login`.
2. Enter `customer@practicesoftwaretesting.com` in "Email address".
3. Enter `wrongpass` in "Password".
4. Click "Login".

**Expected outcomes**
- The user stays on `/auth/login`.
- The text "Invalid email or password" is displayed.

**Success criteria:** Login is refused and the same generic message as Scenario 1.2 is shown.
**Failure conditions:** Login succeeds with a wrong password.

---

## Scenario 1.4: Password field is masked

**Priority:** Medium

**Steps**
1. Navigate to `/auth/login`.
2. Enter `welcome01` in "Password".

**Expected outcomes**
- The characters are masked (the field's type is `password`).

**Success criteria:** The input has `type="password"`.
**Failure conditions:** The typed password is shown in plain text.

---

## Scenario 1.5: Submitting an empty form does not log the user in

**Priority:** Medium

**Steps**
1. Navigate to `/auth/login`.
2. Leave "Email address" and "Password" empty.
3. Click "Login".

**Expected outcomes**
- The user stays on `/auth/login`.
- No session is created.

**Success criteria:** Form submission is blocked or rejected, with no login.
**Failure conditions:** The user is logged in, or the page errors. Note: the "Login" button is enabled while the fields are empty, so the rejection happens on submit. Confirm the exact validation message on the first run.

---

## Scenario 1.6: Email field requires a valid email format

**Priority:** Low

**Steps**
1. Navigate to `/auth/login`.
2. Enter `not-an-email` in "Email address" and `welcome01` in "Password".
3. Click "Login".

**Expected outcomes**
- The user stays on `/auth/login` and is not logged in.

**Success criteria:** The malformed email is rejected.
**Failure conditions:** The application accepts the malformed email and logs in.

---

## Scenario 1.7: Navigation links on the login page

**Priority:** Low

**Steps**
1. Navigate to `/auth/login`.
2. Click "Register your account".
3. Navigate back to `/auth/login`.
4. Click "Forgot your Password?".

**Expected outcomes**
- Step 2 opens `/auth/register`.
- Step 4 opens `/auth/forgot-password`.

**Success criteria:** Both links go to the correct pages.
**Failure conditions:** A link is broken or goes to the wrong page.

---

## Scenario 1.8: "Sign in with Google" is offered (out of scope for automation)

**Priority:** Low

**Steps**
1. Navigate to `/auth/login`.
2. Confirm the button "Sign in with Google" is visible.

**Expected outcomes**
- The button is visible and enabled.

**Note:** Do not complete the Google OAuth flow in automated tests. Only check that the button exists.
