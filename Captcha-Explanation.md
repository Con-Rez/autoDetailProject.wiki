**Purpose**
CAPTCHAs are used to ensure that the person accessing the Contact Us form is a real human user and not an automated script or bot. By introducing a challenge that is easy for humans but difficult for automated programs to solve, the CAPTCHA helps protect the form from spam submissions. In our Contact Us page implementation, the CAPTCHA serves as a gatekeeper, preventing bots from directly submitting the form.

**What the User Sees**

![A picture of the Captcha system when first displayed, as well as after being denied due to an improper input.](https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/captchaExample.png?raw=true)

When a user navigates to the Contact Us page or the Appointments section of the Appointments page, they are first presented with a CAPTCHA challenge instead of the form itself. This challenge appears as a random 4-letter code displayed on the page. The code consists only of letters, all in uppercase (for example, ABCD). The user is provided with a text input field where they must enter these characters as shown. The inputted letters are not case sensitive (for example, entering abcd when prompted with ABCD would be valid).

After inputting the correct captcha, the user will be able to view the intended content. 
![Captcha verified, user may continue to content.](https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/captchaSucess.png?raw=true)
