# Test Plan 17: Profile Management

**Application:** https://practicesoftwaretesting.com
**Seed file:** `tests/seed.spec.ts`
**Starting state:** Logged in as the customer account, on `/account/profile`.

**Test data:** Customer account `customer@practicesoftwaretesting.com` / `welcome01`. Use fake values for any profile changes, and restore the original values at the end of each scenario so runs stay independent.

**Fields seen on the profile page:** First name, Last name, Email address, Phone, Street, Postal code, City, State, Country. Button "Update Profile".

---

## Scenario 17.1: Profile shows the saved account details

**Priority:** High

**Steps**
1. Navigate to `/account/profile`.

**Expected outcomes**
- The fields are pre-filled with the saved values (First name, Last name, Email address, Street, City, Country).
- The heading "Profile" is visible.

**Success criteria:** Saved data is shown correctly.
**Failure conditions:** Fields are empty or show another user's data.

---

## Scenario 17.2: Update the phone number

**Priority:** High

**Steps**
1. Navigate to `/account/profile`.
2. Enter `+43 660 1234567` in "Phone".
3. Click "Update Profile".
4. Reload the page.

**Expected outcomes**
- A success message is shown after the update.
- After reload, the phone number is still `+43 660 1234567`.

**Success criteria:** The change is saved.
**Failure conditions:** The change is lost after reload, or no feedback is shown.

**Cleanup:** Clear the phone field and save again.

---

## Scenario 17.3: Update the street and city

**Priority:** Medium

**Steps**
1. Change "Street" to `Test street 99` and "City" to `Graz`.
2. Click "Update Profile" and reload.

**Expected outcomes**
- The new street and city are shown after reload.

**Success criteria:** Both values persist.
**Failure conditions:** One or both values revert.

**Cleanup:** Restore the original street and city.

---

## Scenario 17.4: Required profile fields are enforced

**Priority:** Medium

**Steps**
1. Clear "First name".
2. Click "Update Profile".

**Expected outcomes**
- The profile is not saved, and a validation message is shown.

**Success criteria:** A required field cannot be empty.
**Failure conditions:** The profile saves with an empty first name.

**Cleanup:** Restore the first name.

---

## Scenario 17.5: Invalid email in the profile is rejected

**Priority:** Medium

**Steps**
1. Change "Email address" to `not-an-email`.
2. Click "Update Profile".

**Expected outcomes**
- The change is rejected and a validation message is shown.

**Success criteria:** The malformed email is not saved.
**Failure conditions:** The malformed email is saved.

**Cleanup:** Restore the original email.

---

## Scenario 17.6: Set up Two-Factor Authentication is not available for this account

**Priority:** Low

**Steps**
1. Navigate to `/account/profile`.
2. Scroll to "Set up Two-Factor Authentication".

**Expected outcomes**
- The section shows the error: "Access denied: If you want to configure TOTP, please create your own account."

**Success criteria:** The restriction message is shown and no TOTP setup is offered.
**Failure conditions:** The TOTP setup is offered for the shared demo account.
