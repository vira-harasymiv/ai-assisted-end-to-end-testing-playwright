# Test Plan 20: Contact Form

**Application:** https://practicesoftwaretesting.com
**Entry point:** `/contact` (link "Contact" in the main menu)
**Seed file:** `tests/seed.spec.ts`
**Starting state:** Logged out, fresh browser session.

**Form fields:**
- "First name" (required, placeholder "Your first name *")
- "Last name" (required, placeholder "Your last name *")
- "Email address" (required, placeholder "Your email *")
- "Subject" (dropdown): "Customer service", "Webmaster", "Return", "Payments", "Warranty", "Status of my order"
- "Message" (required)
- "Attachment" (optional): only `.txt` files are allowed, and files must be 0 KB (as stated on the page)
- "Send" button

**Note:** The "Send" button stays enabled while fields are empty or invalid. Validation is applied on submit. Confirm the exact validation messages on the first run.

**Test data:** Fake names and `test@example.com`. Do not submit real customer details.

---

## Scenario 20.1: Submit a valid contact message

**Priority:** High

**Steps**
1. Navigate to `/contact`.
2. Enter `Test` in "First name" and `User` in "Last name".
3. Enter `test@example.com` in "Email address".
4. Select "Customer service" in "Subject".
5. Enter `Automated test message` in "Message".
6. Click "Send".

**Expected outcomes**
- A success confirmation is shown, and the form is cleared or the user is shown a thank-you state.

**Success criteria:** The message is accepted with a confirmation.
**Failure conditions:** The form errors on valid data, or no confirmation is shown.

---

## Scenario 20.2: Required fields are enforced

**Priority:** High

**Steps**
1. Navigate to `/contact`.
2. Leave "First name" empty and fill the other required fields.
3. Click "Send".
4. Repeat with "Last name", "Email address" and "Message" each left empty in turn.

**Expected outcomes**
- Each attempt is blocked with a validation message for the empty field.

**Success criteria:** No message is sent with a required field empty.
**Failure conditions:** The form sends with a required field empty.

---

## Scenario 20.3: Email format is validated

**Priority:** High

**Steps**
1. Fill the required fields, with `not-an-email` in "Email address".
2. Click "Send".

**Expected outcomes**
- The message is not sent and an email validation message is shown.

**Success criteria:** The malformed email is refused.
**Failure conditions:** The message is sent with a malformed email.

---

## Scenario 20.4: Subject options are all selectable

**Priority:** Medium

**Steps**
1. Navigate to `/contact`.
2. Open "Subject" and read the options.
3. Select each option in turn.

**Expected outcomes**
- The options are exactly "Customer service", "Webmaster", "Return", "Payments", "Warranty" and "Status of my order", and each can be selected.

**Success criteria:** All six options are present and selectable.
**Failure conditions:** An option is missing or cannot be selected.

---

## Scenario 20.5: Attachment accepts only .txt files

**Priority:** High

**Steps**
1. On `/contact`, use the "Attachment" control to upload a `.txt` file of 0 KB.
2. Try to upload a `.pdf` file.

**Expected outcomes**
- The `.txt` file is accepted, or a valid-type message is shown.
- The `.pdf` file is rejected with a message.

**Success criteria:** Only allowed file types are accepted.
**Failure conditions:** A `.pdf` file is accepted.
**Note:** Use small fake files only. Do not upload real documents.

---

## Scenario 20.6: Attachment size is enforced

**Priority:** Medium

**Steps**
1. Upload a non-empty `.txt` file (for example 1 KB).

**Expected outcomes**
- The file is rejected, because files must be 0 KB according to the page.

**Success criteria:** Non-zero files are refused with a message.
**Failure conditions:** A non-zero file is accepted without a message.
**Note:** Confirm this rule on the first run, since the page wording is unusual.

---

## Scenario 20.7: Message length is limited or validated

**Priority:** Low

**Steps**
1. Enter a very long message (for example 5,000 characters).
2. Click "Send".

**Expected outcomes**
- The message is either accepted or rejected with a clear limit message. The page does not crash.

**Success criteria:** A clear result with no crash.
**Failure conditions:** A blank page or an unhandled error.

---

## Scenario 20.8: Contact details are not pre-filled for a guest

**Priority:** Low

**Steps**
1. Logged out, navigate to `/contact`.
2. Read "First name", "Last name" and "Email address".

**Expected outcomes**
- The fields are empty.

**Success criteria:** No data is pre-filled for a guest.
**Failure conditions:** Another user's data is shown.
