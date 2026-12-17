# Test Plan 03: Forgot Password

**Application:** https://practicesoftwaretesting.com
**Entry point:** `/auth/forgot-password` (link "Forgot your Password?" on the login page)
**Seed file:** `tests/seed.spec.ts`
**Starting state:** Logged out, fresh browser session.

**Note:** The request does not send real email in automated tests. Only the page behaviour is checked. Do not test with real customer addresses.

---

## Scenario 3.1: Forgot password page is reachable from login

**Priority:** High

**Steps**
1. Navigate to `/auth/login`.
2. Click "Forgot your Password?".

**Expected outcomes**
- The user lands on `/auth/forgot-password`.
- The heading "Forgot Password" is visible.
- The field "Email address *" and the button "Set New Password" are visible.

**Success criteria:** Page and controls are present.
**Failure conditions:** The link is broken or a control is missing.

---

## Scenario 3.2: Submit a known address for a password reset

**Priority:** High

**Steps**
1. Navigate to `/auth/forgot-password`.
2. Enter `customer@practicesoftwaretesting.com` in "Email address *".
3. Click "Set New Password".

**Expected outcomes**
- The form accepts the submission.
- The user sees a confirmation message or a next step. Confirm the exact text on the first run.

**Success criteria:** A request is accepted and a response is shown.
**Failure conditions:** The form errors or nothing happens.

---

## Scenario 3.3: Unknown address gets the same response as a known one

**Priority:** Medium

**Steps**
1. Navigate to `/auth/forgot-password`.
2. Enter `nobody-qa@example.com` and submit.
3. Record the message shown.
4. Repeat Scenario 3.2 and record the message.

**Expected outcomes**
- Both messages are the same, so the page does not reveal which accounts exist.

**Success criteria:** Identical responses for known and unknown addresses.
**Failure conditions:** The message reveals whether the account exists.

---

## Scenario 3.4: Email field is required

**Priority:** Medium

**Steps**
1. Navigate to `/auth/forgot-password`.
2. Leave "Email address *" empty.
3. Click "Set New Password".

**Expected outcomes**
- The submission is blocked and the user stays on the page.

**Success criteria:** No request is sent without an email.
**Failure conditions:** The form submits with an empty email.

---

## Scenario 3.5: Malformed email is rejected

**Priority:** Low

**Steps**
1. Navigate to `/auth/forgot-password`.
2. Enter `not-an-email` in "Email address *".
3. Click "Set New Password".

**Expected outcomes**
- The request is rejected and a validation message is shown.

**Success criteria:** The malformed address is not accepted.
**Failure conditions:** The form accepts the malformed address.
