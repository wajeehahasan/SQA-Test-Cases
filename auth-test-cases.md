## Auth Pages Test Cases

Below are **20 test cases** for common authentication pages (`Sign Up`, `Login`, `Forgot Password`, `Reset Password`, and `Logout`).

### Legend
- **P** = Positive case (expected to succeed)
- **N** = Negative case (expected to fail with proper validation / error)

---

1. **P – Valid user registration**
   - **Page**: Sign Up
   - **Precondition**: Email not registered yet.
   - **Steps**:
     1. Open Sign Up page.
     2. Enter valid name, unique email, strong password, and confirm password.
     3. Click `Sign Up`.
   - **Expected Result**: User account is created, user is redirected to dashboard (or login), and success message is shown.

2. **N – Registration with already registered email**
   - **Page**: Sign Up
   - **Precondition**: Email is already associated with an existing account.
   - **Steps**:
     1. Open Sign Up page.
     2. Enter valid details but use an already-registered email.
     3. Click `Sign Up`.
   - **Expected Result**: Registration is blocked and an error like "Email already in use" is displayed; no new account is created.

3. **N – Registration with invalid email format**
   - **Page**: Sign Up
   - **Steps**:
     1. Open Sign Up page.
     2. Enter invalid email (e.g., `user@`, `user.com`) and other required fields valid.
     3. Click `Sign Up`.
   - **Expected Result**: Client-side and/or server-side validation shows an error message "Enter a valid email address"; user not registered.

4. **N – Registration with weak password**
   - **Page**: Sign Up
   - **Steps**:
     1. Open Sign Up page.
     2. Enter password not meeting complexity rules (e.g., too short, no numbers/special characters).
     3. Click `Sign Up`.
   - **Expected Result**: Error message explaining password requirements is shown; user not registered.

5. **N – Registration with mismatched confirm password**
   - **Page**: Sign Up
   - **Steps**:
     1. Open Sign Up page.
     2. Enter valid password and a different confirm password.
     3. Click `Sign Up`.
   - **Expected Result**: Validation error "Passwords do not match"; user not registered.

6. **N – Registration with mandatory fields left blank**
   - **Page**: Sign Up
   - **Steps**:
     1. Open Sign Up page.
     2. Leave one or more required fields (e.g., email, password) empty.
     3. Click `Sign Up`.
   - **Expected Result**: Required field errors appear; no submission to server (if client-side validation exists); user not registered.

7. **P – Valid login with existing account**
   - **Page**: Login
   - **Precondition**: User account exists and is active.
   - **Steps**:
     1. Open Login page.
     2. Enter correct email and password.
     3. Click `Login`.
   - **Expected Result**: User is authenticated, redirected to dashboard/home page, and login state is reflected in UI (e.g., user avatar, logout button).

8. **N – Login with incorrect password**
   - **Page**: Login
   - **Precondition**: User account exists.
   - **Steps**:
     1. Open Login page.
     2. Enter correct email and wrong password.
     3. Click `Login`.
   - **Expected Result**: Authentication fails, user remains on login page, and generic error like "Invalid credentials" is shown without revealing which field is incorrect.

9. **N – Login with unregistered email**
   - **Page**: Login
   - **Steps**:
     1. Open Login page.
     2. Enter an email address that is not registered and any password.
     3. Click `Login`.
   - **Expected Result**: Authentication fails with "Invalid credentials" or "Account not found"; no new account is auto-created.

10. **N – Login with empty fields**
    - **Page**: Login
    - **Steps**:
      1. Open Login page.
      2. Leave email and/or password fields blank.
      3. Click `Login`.
    - **Expected Result**: Validation errors indicate required fields; no login attempt is sent to server.

11. **P – Remember me functionality**
    - **Page**: Login
    - **Precondition**: Feature available.
    - **Steps**:
      1. Open Login page.
      2. Enter valid credentials and check `Remember me`.
      3. Click `Login`.
      4. Close and reopen browser (or open new tab).
    - **Expected Result**: User remains logged in (or email field stays pre-filled), according to product requirements; session persistence works as designed.

12. **P – Logout from application**
    - **Page**: Any authenticated page
    - **Precondition**: User is logged in.
    - **Steps**:
      1. Click `Logout` link/button from navbar or profile menu.
    - **Expected Result**: User session is terminated, tokens/cookies are cleared as per design, and user is redirected to Login (or public) page.

13. **N – Access protected page without authentication**
    - **Page**: Any protected route (e.g., `/dashboard`)
    - **Precondition**: User not logged in.
    - **Steps**:
      1. Directly navigate to a protected URL via address bar or bookmarked link.
    - **Expected Result**: Access is denied; user is redirected to Login page (optionally with message "Please login to continue").

14. **P – Forgot password with registered email**
    - **Page**: Forgot Password
    - **Precondition**: Email is registered.
    - **Steps**:
      1. Open Forgot Password page.
      2. Enter registered email.
      3. Click `Submit` / `Send reset link`.
    - **Expected Result**: Success message shown ("If an account exists, a reset link has been sent"), and a reset email is generated and delivered (can be verified via logs or test inbox).

15. **N – Forgot password with unregistered email**
    - **Page**: Forgot Password
    - **Steps**:
      1. Open Forgot Password page.
      2. Enter an email not associated with any account.
      3. Click `Submit`.
    - **Expected Result**: Generic message is shown (to avoid user enumeration), such as "If an account exists, a reset link has been sent"; no error that reveals account status.

16. **P – Valid password reset using reset link**
    - **Page**: Reset Password
    - **Precondition**: User has a valid (non-expired, unused) password reset token.
    - **Steps**:
      1. Open Reset Password page using valid link from email.
      2. Enter a new valid password and confirm password.
      3. Click `Reset Password`.
    - **Expected Result**: Password is successfully updated, token is invalidated, and user is redirected to Login (or auto-logged in) with a success message.

17. **N – Password reset with expired or invalid token**
    - **Page**: Reset Password
    - **Precondition**: Use an expired or tampered reset link.
    - **Steps**:
      1. Open Reset Password page with invalid/expired token.
      2. Enter new password and submit.
    - **Expected Result**: Operation is rejected with a clear but secure message (e.g., "Reset link is invalid or expired"); user is prompted to request a new link.

18. **N – Password reset with weak or mismatched password**
    - **Page**: Reset Password
    - **Precondition**: Valid token.
    - **Steps**:
      1. Open Reset Password page using valid token.
      2. Enter weak password or enter mismatched confirm password.
      3. Click `Reset Password`.
    - **Expected Result**: Validation errors for password strength or mismatch; password is not updated.

19. **P – Session timeout / auto-logout**
    - **Page**: Any authenticated page
    - **Precondition**: User is logged in; session timeout configured (e.g., 15–30 minutes of inactivity).
    - **Steps**:
      1. Login successfully.
      2. Stay idle until session timeout should occur.
      3. Attempt to perform an action or navigate.
    - **Expected Result**: User is logged out automatically, redirected to Login, and possibly shown a "Session expired" message; further API calls using old token fail.

20. **N – Multiple failed login attempts (rate limiting / lockout)**
    - **Page**: Login
    - **Precondition**: Rate limiting or lockout policy configured.
    - **Steps**:
      1. Attempt login with wrong password for the same account several times (per policy).
      2. Optionally, attempt from same IP with different accounts.
    - **Expected Result**: After threshold is reached, further attempts are throttled or account/IP is temporarily locked; appropriate error message is shown; system logs the suspicious activity.

