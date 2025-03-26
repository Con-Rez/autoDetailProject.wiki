**Purpose**
CAPTCHAs are used to ensure that the person accessing the Contact Us form is a real human user and not an automated script or bot. By introducing a challenge that is easy for humans but difficult for automated programs to solve, the CAPTCHA helps protect the form from spam submissions. In our Contact Us page implementation, the CAPTCHA serves as a gatekeeper, preventing bots from directly submitting the form.

**What the User Sees**
When a user navigates to the Contact Us page, they are first presented with a CAPTCHA challenge instead of the form itself. This challenge appears as a random 4-letter code displayed on the page. The code consists only of letters, all in uppercase (for example, ABCD). The user is provided with a text input field where they must enter these characters exactly as shown.

**Verification Process**
The Contact Us page requires the user to complete the CAPTCHA before the actual form is revealed. The typical user flow is:
**Initial Challenge**: On page load, the CAPTCHA code is displayed and the form is initially hidden.
**User Input:** The user types the 4-letter code into the provided input field and submits the CAPTCHA form.
**Validation:** The system checks the entered code against the generated code. If the code is correct, validation succeeds.
****Form Reveal:** After successful validation, the form becomes visible on the page. The user can then fill out the contact form as normal.
**Incorrect Attempts:** If the code was entered incorrectly, the page will typically prompt the user to try again with a new code. The form remains hidden until the correct code is entered.
**After Successful CAPTCHA**
Once the correct CAPTCHA code is submitted and verified, the Contact Us form is displayed. At this point, the user can proceed to enter their message, email, and other details into the form and submit it.
