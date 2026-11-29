# Assessment-Derived Learning Notes

> **Status:** Generalized study notes based on vulnerability themes recorded in the sanitized assessment portfolio. This is educational content—not a new disclosure, reproduction guide, or claim that every vulnerability was independently practiced in a lab. Keep engagement-specific details private and publish only approved material.

## Topics represented in the assessment portfolio

### 1. IDOR and object-level authorization

**Concept:** Insecure Direct Object Reference (IDOR) is a common way object-level authorization can fail. An application may accept an object identifier from a request but fail to verify that the authenticated user is permitted to access that specific object.

**Security lesson:** An identifier is a reference—not proof of permission. Authorization must be checked server-side for every requested object and action.

**Defensive review questions:**
- Does the server bind the requested object to the current user or an explicitly authorized role?
- Are read, update, delete, export, and download operations all checked?
- Do APIs enforce the same access rules as the UI?
- Are permissions re-evaluated on every request?

**Safe practice:** Use two lab accounts and objects you created yourself. Compare the expected access rules with server behavior. Never use real users' records to demonstrate a weakness.

**Remediation:** Centralize authorization checks, enforce ownership or policy checks server-side, deny by default, and add regression tests for cross-user access.

### 2. Broken Access Control

**Concept:** Broken access control occurs when an application fails to enforce the intended permissions for a user, role, object, or operation. It includes horizontal access issues (one user accessing another user's resources) and vertical issues (a lower-privileged role performing a privileged action).

**Why it matters:** Authentication can be functioning correctly while authorization is broken.

**Defensive review questions:**
- Are privileged actions protected server-side?
- Are direct API calls checked even when a UI button is hidden?
- Are bulk operations subject to the same authorization as individual actions?
- Are role changes and ownership changes validated?

**Remediation:** Apply least privilege, deny by default, enforce authorization on every server-side request, and test permission boundaries systematically.

### 3. SQL Injection

**Concept:** SQL injection can occur when untrusted input is incorporated into database queries in a way that changes the intended query structure.

**Potential impact:** Depending on the database, application privileges, and query context, it may affect data confidentiality, integrity, or application availability.

**Defensive review questions:**
- Are database operations parameterized?
- Is dynamic query structure restricted to validated allowlisted values?
- Does the application account use least-privilege database permissions?
- Are errors handled without exposing sensitive internals?

**Remediation:** Use parameterized queries or prepared statements, avoid unsafe string concatenation, apply least privilege, and review error handling. Validate input for business rules, but do not rely on input filtering as the primary SQL injection defense.

**Practice:** Study SQL injection in an intentionally vulnerable lab and record the lab name, learning objective, observation, and remediation separately when completed.

### 4. Cross-Site Scripting (XSS)

**Concept:** XSS occurs when untrusted data is interpreted as executable script or markup in a browser context. Common categories include reflected, stored, and DOM-based XSS.

**Potential impact:** Depending on context and browser protections, XSS may enable actions in a victim's browser, expose page data, or undermine application trust.

**Defensive review questions:**
- Is output encoded for the specific HTML, attribute, JavaScript, CSS, or URL context?
- Are rich-text inputs sanitized with a maintained sanitizer?
- Are unsafe DOM APIs and sinks avoided?
- Is CSP used as defense in depth?

**Remediation:** Context-aware output encoding, safe DOM APIs, maintained sanitization where HTML is intentionally allowed, and a restrictive Content Security Policy.

**Practice:** Use a dedicated XSS lab and document the output context, why the browser interpreted data unsafely, and how the defense changes behavior.

### 5. Server-Side Template Injection (SSTI)

**Concept:** SSTI can arise when untrusted input is evaluated as part of a server-side template rather than treated as ordinary data.

**Potential impact:** Impact varies widely by template engine and configuration, ranging from unintended expression evaluation to more serious server-side consequences.

**Defensive review questions:**
- Is user input ever inserted into template source?
- Are templates fixed and selected server-side?
- Is untrusted content passed as data to a safe rendering API?
- Does the template engine run with minimal privileges?

**Remediation:** Never build template source from untrusted input; use fixed templates, safe data binding, restricted template capabilities, and least-privilege runtime permissions.

**Practice:** Learn the concept in a controlled lab. Do not test template expressions against systems without explicit authorization.

### 6. Session security

**Concept:** Sessions allow applications to maintain identity and state across HTTP requests. A session identifier should be unpredictable and protected, and the server should manage its lifecycle.

**Assessment themes in the sanitized portfolio:** Session-related weaknesses and session identifier lifecycle issues are represented in the source summary.

**Defensive review questions:**
- Is a session identifier regenerated after login and privilege changes?
- Are logout and invalidation effective?
- Are cookies configured with appropriate `Secure`, `HttpOnly`, and `SameSite` attributes?
- Are session expiry and concurrent session policies appropriate?

**Remediation:** Use secure server-managed sessions, rotate identifiers at security boundaries, invalidate sessions when required, protect cookies, and monitor unusual reuse.

### 7. Sensitive information and configuration exposure

**Concept:** Backup files, diagnostics, configuration artifacts, source archives, and verbose error output may reveal secrets or internal details.

**Potential impact:** Exposure may enable unauthorized access or make later attacks easier.

**Defensive review questions:**
- Are backup and development files excluded from public deployments?
- Are secrets stored outside source code and served files?
- Are exposed secrets rotated promptly?
- Is production debug mode disabled?
- Are diagnostic endpoints restricted?

**Remediation:** Remove exposed artifacts, rotate affected secrets, use managed secret storage, restrict diagnostics, and add deployment checks.

### 8. Weak authentication and verification controls

**Concept:** Authentication and account-recovery workflows can fail through weak credential controls, missing verification, inadequate rate limits, or insufficient checks on sensitive changes.

**Defensive review questions:**
- Are verification challenges checked server-side?
- Are OTPs short-lived and single-use?
- Are password-reset tokens bound to the intended account and invalidated after use?
- Are sensitive account changes protected by reauthentication or step-up verification?
- Are rate limits applied appropriately?

**Remediation:** Strong credential storage, server-side verification, short-lived one-time tokens, per-account/source controls, step-up authentication for sensitive actions, and notification of important account changes.

### 9. File upload and active content

**Concept:** Upload features may mishandle content type, extension, storage, access controls, or execution behavior.

**Defensive review questions:**
- Is validation performed server-side?
- Is content type checked beyond user-supplied metadata?
- Are active formats restricted where unnecessary?
- Are uploads stored outside the application web root or isolated?
- Are downloads protected by authorization and safe content headers?

**Remediation:** Strict allowlists, content validation, safe storage, access controls, isolation, scanning where appropriate, and safe response headers.

### 10. Bulk operations and resource abuse

**Concept:** Features that create, delete, update, or manage many records can be abused when limits, authorization, or business rules are insufficient.

**Defensive review questions:**
- Are operation counts and request volumes bounded?
- Are bulk operations permission-checked?
- Are quotas and uniqueness rules enforced server-side?
- Are high-impact actions subject to confirmation, approval, or monitoring?
- Is there an audit trail?

**Remediation:** Enforce server-side quotas and limits, validate business rules, apply least privilege, add monitoring, and consider approval for high-impact operations.

---

## Learning status

These topics are drawn from generalized assessment themes, but reading this file does not mean the user has completed a lab on each vulnerability. Track practical exercises in dated lab notes only after they are performed.

## Further reading

- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)

---
