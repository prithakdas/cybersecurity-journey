# Session Management Security Testing

> **Status:** Educational/reference note inspired by generalized session and authentication themes in the sanitized assessment portfolio. This is not a reproduction of an engagement and does not claim a new lab was completed. Practice only in an intentionally vulnerable lab or a system covered by explicit written authorization.

## 1. Why session management matters

HTTP is stateless: each request is independent unless an application associates requests with a session or another authentication mechanism. A session identifier (often carried in a cookie) can act as a bearer credential. Anyone who obtains a valid, active session token may be able to act with the permissions attached to that session.

The sanitized assessment portfolio records generalized themes involving session hijacking risk, client-controlled session identifiers, and session fixation conditions. This guide turns those themes into a safe review methodology. It does not identify an application, reproduce evidence, or claim that every issue was personally tested.

## 2. Keep the concepts distinct

| Concept | Meaning | Security question |
|---|---|---|
| Session management | Creating, maintaining, rotating, expiring, and terminating authenticated state | Is the session lifecycle controlled by the server? |
| Session fixation | An authenticated session continues using an identifier that was already known or set before login | Does the identifier change at the authentication boundary? |
| Session hijacking | An attacker uses a valid session identifier or token belonging to another session | Could a token be disclosed, replayed, or accepted after it should be invalid? |
| Session replay | A previously valid token is presented again | Does logout, expiry, or revocation make the old token unusable? |
| Reauthentication / step-up | The application asks the user to prove identity again before a sensitive action | Are high-impact actions protected by fresh authentication? |

A cookie being present is not itself a vulnerability. The important questions are how the token is generated, protected, bound to the session, rotated, and invalidated.

## 3. What to review

### Session identifier lifecycle

- A session identifier should be generated using a cryptographically secure random source and should not be predictable.
- The server should issue a fresh authenticated session after successful login rather than promoting a pre-authentication identifier.
- Rotate or re-establish the session at important security boundaries, such as login and privilege changes.
- Invalidate sessions after logout, account recovery, password changes, or administrative revocation according to the application's security policy.
- Define idle and absolute session lifetimes appropriate to the sensitivity of the application.
- Enforce expiry and revocation server-side. Removing a cookie from the browser is not sufficient if the server still accepts the old token.

Do not attempt to estimate token entropy from a few observed values. A small sample cannot establish unpredictability.

### Cookie attributes

For cookie-based sessions, inspect the attributes on the Set-Cookie response header:

| Attribute | Purpose | Review point |
|---|---|---|
| Secure | Sends the cookie only over HTTPS | Is it present on a session cookie? |
| HttpOnly | Prevents ordinary client-side scripts from reading the cookie | Is it present where script access is not required? It does not stop the browser attaching the cookie to requests. |
| SameSite | Restricts when browsers attach cookies to cross-site requests | Is Strict or Lax appropriate? Is None paired with Secure? |
| Domain | Controls which hosts receive the cookie | Can the scope be host-only rather than shared broadly? |
| Path | Limits the request paths to which the browser sends the cookie | Is the path scope unnecessarily broad? |
| Expires / Max-Age | Controls persistence in the browser | Does browser persistence match the session policy? |

Cookie attributes are defense in depth. They do not replace server-side authorization, session invalidation, or CSRF protections. SameSite behavior must be assessed against the application's cross-site workflows.

### Authentication and sensitive account actions

The assessment portfolio also records generalized weaknesses involving verification controls and sensitive account changes. When these flows are in scope, review:

- Whether MFA/OTP verification is performed server-side and bound to the intended account and transaction.
- Whether one-time codes expire and cannot be reused.
- Whether verification attempts are bounded with appropriate per-account and per-source controls.
- Whether password reset or recovery tokens are short-lived, single-use, and invalidated after completion.
- Whether sensitive changes (for example, password, email, recovery method, or privilege changes) require appropriate reauthentication or step-up verification.
- Whether users receive notifications for important account and recovery events.

Do not run brute-force tests or high-volume attempts unless the written scope explicitly defines a safe test method and limit.

## 4. Controlled review workflow with Burp Suite

This is a reference workflow for a local lab, intentionally vulnerable training application, or explicitly authorized assessment. Use only accounts and sessions you control.

1. **Confirm scope.** Identify the permitted application, test accounts, allowed authentication tests, request limits, data rules, and stop conditions.
2. **Use an isolated browser profile.** Keep the lab account separate from personal browsing. Avoid importing real browser cookies or saved credentials.
3. **Capture the unauthenticated baseline.** With Burp Proxy enabled, visit the login flow and observe session-related Set-Cookie headers. Record cookie names and attributes, not token values.
4. **Authenticate with the test account.** Compare the session metadata before and after login. Check whether the application establishes a new authenticated session identifier. Do not copy raw tokens into notes or screenshots.
5. **Review cookie protections.** Inspect Secure, HttpOnly, SameSite, Domain, Path, and persistence attributes. Consider the full HTTPS/HSTS deployment rather than interpreting one header in isolation.
6. **Check logout invalidation.** Capture one harmless request to a page that requires the test account. Log out, then use Burp Repeater to resend that request with the same test session in the lab. The old session should be rejected. Do not replay another person's token.
7. **Review timeout behavior.** If the lab documents an idle or absolute timeout, wait for the stated interval and make one controlled request. Confirm that the server rejects the expired session. Do not flood requests or manipulate another user's state.
8. **Review security-boundary rotation.** Where the lab supports it, compare session metadata before and after a privilege change or password-reset event. Confirm that the old session is rotated or invalidated according to policy.
9. **Stop at minimum proof.** If a control fails, preserve only the minimum sanitized evidence needed to explain it. Do not transfer tokens between people, access unrelated accounts, or continue exploring authenticated data.

### Evidence notes

| Record | What to capture |
|---|---|
| Test context | Lab name or approved scope reference; test account label only |
| Lifecycle event | Before login, after login, privilege change, logout, or timeout |
| Cookie metadata | Cookie name and security attributes; never the value |
| Expected behavior | The documented session policy |
| Observed behavior | Status and a short sanitized description |
| Validation | Whether the old test session was accepted or rejected |
| Limitations | SSO, stateless tokens, browser caching, or other factors affecting interpretation |

## 5. Common interpretation mistakes

- **Cookie value unchanged:** This can indicate a rotation problem, but first confirm which cookie actually carries authenticated state. Some applications use multiple cookies or separate identity and pre-authentication tokens.
- **Cookie removed after logout:** Client-side deletion does not prove server-side invalidation. Test whether the old lab session is still accepted.
- **A page appears after logout:** Browser back/forward cache may show previously rendered content. Reload and check the server response before concluding that the session remains active.
- **A 401 or 403 response:** This is useful evidence of denial, but confirm that the request reached the intended authenticated feature and that the response was not caused by an unrelated error.
- **Short timeout:** A short timeout is not automatically better; the appropriate duration depends on application sensitivity, risk, and usability requirements.
- **HttpOnly present:** This reduces direct script access to the cookie but does not make XSS harmless or prevent the browser from sending authenticated requests.
- **SameSite present:** This can reduce some CSRF exposure, but it is not a universal replacement for CSRF tokens and other request-origin protections.
- **JWT or stateless token:** Logout and revocation behavior may differ from server-side session stores. Understand the design before deciding what invalidation should look like.

## 6. Remediation checklist

- Generate session identifiers with a cryptographically secure random generator and sufficient entropy.
- Regenerate the authenticated session at login and relevant privilege changes.
- Invalidate server-side session state on logout, expiry, password reset, and required revocation events.
- Set Secure and HttpOnly on session cookies; choose SameSite deliberately and scope Domain/Path narrowly.
- Enforce HTTPS throughout the authenticated session and deploy HSTS where appropriate.
- Enforce idle and absolute timeouts on the server.
- Protect sensitive account actions with reauthentication or step-up verification.
- Make OTP and recovery tokens short-lived, single-use, account-bound, and rate-limited.
- Avoid placing session tokens in URLs, logs, analytics, or error messages.
- Add regression tests for login rotation, logout invalidation, expiry, privilege changes, and recovery flows.
- Monitor unusual session reuse and authentication patterns while avoiding sensitive token logging.

## 7. Reporting template

Use this only for a verified lab result or an authorized assessment finding.

```markdown
# [Severity] Session management weakness — [sanitized feature]

## Summary
Describe the session lifecycle control that failed.

## Preconditions
Test role, lab state, and relevant policy.

## Expected behavior
Describe the required rotation, expiry, invalidation, or verification control.

## Observed behavior
Provide the minimum sanitized evidence and response behavior.

## Security impact
Explain what an attacker could do under the demonstrated conditions.

## Root cause
Identify the missing or ineffective server-side control.

## Remediation
Specify rotation, invalidation, cookie, timeout, or step-up changes.

## Retest
Repeat the same controlled test and record whether the old session is rejected.
```

Never include raw session identifiers, cookies, passwords, OTPs, reset tokens, personal data, real targets, or client-specific evidence in public notes.

## 8. Further reading

- [OWASP Web Security Testing Guide — Session Management Testing](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/06-Session_Management_Testing/)
- [OWASP WSTG — Testing for Session Fixation](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/06-Session_Management_Testing/03-Testing_for_Session_Fixation/)
- [OWASP WSTG — Testing for Logout Functionality](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/06-Session_Management_Testing/06-Testing_for_Logout_Functionality/)
- [OWASP WSTG — Testing Session Timeout](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/06-Session_Management_Testing/07-Testing_Session_Timeout/)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html)
- [Burp Suite Repeater documentation](https://portswigger.net/burp/documentation/desktop/tools/repeater)

---

[Back to Web Penetration Testing](./README.md)
