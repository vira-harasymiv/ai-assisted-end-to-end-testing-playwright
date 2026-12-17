# Test Plan 18: Password Change

**Application:** https://practicesoftwaretesting.com
**Seed file:** `tests/seed.spec.ts`
**Starting state:** Logged in as the customer account, on `/account/profile`.

**Important:** Changing the password of the shared demo account can break other tests and runs. Use a dedicated test account for every scenario that saves a new password, and never change `customer@practicesoftwaretesting.com`.

**Password rules shown on the page:**
- At least 8 characters.
- Contains both uppercase and lowercase letters.
- Includes at least one number.
- Includes at least one special symbol (for example @, #, $).
- A strength meter shows "Weak", "Moderate", "Strong", "Very Strong" or "Excellent".

**Fields:** "Current Password", "New Password", "Confirm New Password", button "Change Password".

---

## Scenario 18.1: Change password with valid input

**Priority:** High

**Preconditions:** A dedicated test account (created in Plan 02).

**Steps**
1. Navigate to `/account/profile`.
2. Enter the current password in "Current Password".
3. Enter a new password that meets all rules, for example `Qa-Test-2026!`, in "New Password".
4. Enter the same value in "Confirm New Password".
5. Click "Change Password".
6. Sign out, then sign in with the new password.

**Expected outcomes**
- A success message is shown after step 5.
- The login with the new password succeeds.

**Success criteria:** The new password works and the old one does not.
**Failure conditions:** The password is not changed, or the old password still works.

---

## Scenario 18.2: New password strength meter reflects the input

**Priority:** Medium

**Steps**
1. On `/account/profile`, type `abc` in "New Password".
2. Type `Abcdefgh1!` in the same field.

**Expected outcomes**
- The meter shows a weak level for `abc` and a stronger level for `Abcdefgh1!`.

**Success criteria:** The strength level increases with the password's strength.
**Failure conditions:** The meter does not change or shows the wrong level.

---

## Scenario 18.3: Confirm password must match

**Priority:** High

**Steps**
1. Enter a valid new password in "New Password".
2. Enter a different value in "Confirm New Password".
3. Click "Change Password".

**Expected outcomes**
- The password is not changed and a mismatch message is shown.

**Success criteria:** Mismatched passwords are refused.
**Failure conditions:** The password is changed with a mismatch.

---

## Scenario 18.4: Each password rule is enforced

**Priority:** High

**Steps**
1. Try each invalid password below in "New Password" and "Confirm New Password", and click "Change Password":
   - `short1!` (under 8 characters and no uppercase)
   - `alllowercase1!` (no uppercase letters)
   - `ALLUPPERCASE1!` (no lowercase letters)
   - `NoNumbersHere!` (no number)
   - `NoSymbols123` (no special symbol)

**Expected outcomes**
- Each attempt is refused and the matching rule is shown as not met.

**Success criteria:** Every invalid password is refused.
**Failure conditions:** Any invalid password is accepted.

---

## Scenario 18.5: Current password must be correct

**Priority:** High

**Steps**
1. Enter a wrong value in "Current Password".
2. Enter a valid new password in both new password fields.
3. Click "Change Password".

**Expected outcomes**
- The change is refused with an error about the current password.

**Success criteria:** The password is not changed.
**Failure conditions:** The password is changed without the correct current password.

---

## Scenario 18.6: Empty fields are rejected

**Priority:** Medium

**Steps**
1. Leave all three password fields empty.
2. Click "Change Password".

**Expected outcomes**
- The change is blocked, and the user stays on the page.

**Success criteria:** Nothing is saved.
**Failure conditions:** The form submits with empty fields.
