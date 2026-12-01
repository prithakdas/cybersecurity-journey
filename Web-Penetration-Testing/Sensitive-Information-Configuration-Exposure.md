# Sensitive Information & Configuration Exposure

> **Status:** Educational/reference note based on generalized themes in the sanitized assessment portfolio and OWASP guidance. It is not a new finding, disclosure, or claim of a completed lab. The assessment portfolio remains separate; no client-specific details are reproduced here.

Use this review only in an owned environment, an intentionally vulnerable lab, or a scope covered by explicit written authorization. Avoid downloading bulk artifacts, accessing unrelated data, or testing the validity of any discovered credential.

## 1. What this weakness means

Information exposure occurs when an application, deployment, or supporting service makes information available to a party that should not receive it. Some information is intentionally public; the security question is whether the exposed data, its context, and the recipient match the intended design.

Common themes include:

| Exposure category | Examples of what to review | Why it matters |
|---|---|---|
| Secrets and configuration | Credentials, private keys, connection strings, environment-specific settings | May enable access to services or reveal deployment details |
| Backup and leftover artifacts | Old copies, archives, editor temporary files, database exports | May contain source, obsolete vulnerabilities, or data not intended for public access |
| Debug and error output | Stack traces, framework details, internal paths, verbose errors | Reveals implementation details and may disclose data |
| Front-end artifacts | Source maps, comments, debug bundles, client configuration | Can reveal source context, routes, or values mistakenly embedded in client code |
| Logs and diagnostics | Tokens, session identifiers, personal data, internal messages | Logs become a sensitive data store if exposed or over-collected |
| Metadata | Document properties, hidden comments, build or environment information | May reveal unnecessary context about systems or users |

A value appearing in front-end code is not automatically a secret. Public configuration (for example, a browser-facing key designed for public use) must be evaluated against its intended restrictions, allowed origins, quotas, and permissions. A private credential, signing key, or privileged token must never be shipped to an untrusted client.

## 2. Safe review workflow

### A — Confirm authorization and boundaries
- Record the exact application, environment, and assets in scope.
- Confirm permitted methods, request limits, accounts, and data-handling rules.
- Do not follow references to third-party systems or cloud storage unless separately in scope.
- Stop if sensitive personal data or an actual secret is encountered; do not use it.

### B — Establish a normal baseline
Use the browser to understand what the application intentionally serves. Record a minimal asset/response inventory and distinguish normal public content from diagnostic or deployment artifacts.

### C — Review client-visible material
Within the authorized scope, review:
- HTML source and comments for unnecessary debug or internal information.
- JavaScript and client configuration for values that should remain server-side.
- Source maps or debug files only when their availability is within scope and relevant to the review.
- Error responses for stack traces, internal paths, queries, or sensitive values.
- Publicly served documentation, archives, and deployment artifacts when they are part of an approved review.

Do not enumerate large file lists, download broad archives, or retrieve data simply because a location may be exposed. Prefer a small, non-sensitive indicator that proves the access-control or deployment issue.

### D — Inspect with Burp Suite or browser DevTools
A study workflow (not a completed exercise):
1. Configure Burp's proxy scope for the authorized host and environment.
2. Browse ordinary application functions and review the captured request/response history.
3. In a response, review headers, content type, cache behavior, and body for unintended disclosure.
4. Use browser DevTools **Network**, **Sources**, and **View Source** to understand assets loaded by the page.
5. Compare expected public content with the deployment/build policy; note observations without copying secrets.
6. Keep only redacted, minimal evidence. Do not replay a discovered credential or token to test whether it works.

### E — Validate without expanding access
A scanner or unusual response is only a lead. Validate the context with the least intrusive observation possible:
- Confirm the response is not a custom “not found” page or generic application fallback.
- Confirm the content is actually sensitive or unnecessary—not merely a public identifier or harmless version string.
- Check whether the information is current, but do not attempt to authenticate with it or use it against another service.
- Avoid accessing records, files, or services beyond the authorized proof.

If an actual credential, private key, token, or personal record appears, stop collection. Redact it, record only the exposure location and secret type, and notify the authorized owner through the agreed channel so it can be revoked or rotated.

## 3. Burp workflow notes

- **Proxy / HTTP history:** identify which browser requests return assets or diagnostic content; retain only the minimum redacted request/response.
- **Response view:** inspect content type, cache headers, and whether the server returns source or debug output unexpectedly.
- **Scope:** exclude unrelated hosts, third-party resources, and out-of-scope paths; do not use broad crawling or automated discovery without permission.
- **Evidence:** redact cookies, authorization headers, tokens, personal information, and any sensitive response content before saving or reporting.

These are workflow references, not claims that a new test was performed.

## 4. Common false positives and context

- A public API key may be intended for client use but still require restrictions. Confirm its purpose and controls; do not call it a leaked secret solely because it is visible.
- A source map may be intentionally published. Review the policy and contents for unnecessary disclosure without reconstructing or copying sensitive source.
- A version string alone is not proof of a vulnerable component. Correlate reliable version evidence with a vendor advisory and assess applicability.
- A `200` response may be a soft error or generic page. Inspect the content and behavior; status alone is insufficient.
- Internal paths or comments may be low impact by themselves. Explain the realistic consequence rather than overstating severity.

## 5. Remediation and prevention

**Application and deployment**
- Keep credentials, private keys, and privileged tokens out of client-side code and public repositories.
- Store secrets in a managed secrets system; apply least privilege, access auditing, expiry, and rotation.
- Remove unintended backup, temporary, diagnostic, and debug artifacts from public deployment locations.
- Restrict diagnostics and return generic production errors; keep detailed error context in access-controlled server logs.
- Ensure logs do not retain session tokens, passwords, or unnecessary personal data; redact at source.
- Build production artifacts from controlled pipelines and exclude source maps/debug artifacts unless there is a deliberate, reviewed publication decision.
- Review cache behavior and purge exposed artifacts where appropriate.

**Development and release process**
- Add secret-detection checks to commits/CI and review alerts rather than relying on scans alone.
- Prevent production builds from packaging local configuration, backup files, or test data.
- Treat a discovered secret as compromised: revoke or rotate it, investigate its use, and remove the exposed artifact. Removing a file from the current deployment does not erase prior Git history or cached copies.

## 6. Finding/report template

```markdown
### [Sensitive information or configuration exposure]

**Affected component:** [Sanitized component/asset]
**Severity:** [Risk-based rating and rationale]
**Access required:** [Anonymous / authenticated role]
**Exposure type:** [Secret / backup / debug / source / log / metadata]

**Expected:** [What the deployment should make available]
**Observed:** [Minimal redacted observation; do not include the secret]
**Impact:** [Specific, plausible consequence]
**Evidence:** [Redacted response or screenshot with sensitive data removed]
**Remediation:** [Remove or restrict artifact, rotate/revoke secret if applicable,
fix deployment pipeline, and prevent recurrence]
**Retest:** [Date and result after authorized verification]
```

## 7. Lab exercises to complete later

These are proposed learning tasks; none is marked completed.

- [ ] In a local or intentionally vulnerable lab, create a harmless debug page and observe why verbose errors should not reach users.
- [ ] Build a sample front-end with a clearly fake public configuration value and a server-side-only placeholder secret; compare their intended exposure.
- [ ] Review a lab build's asset list and document how production settings affect debug/source-map output.
- [ ] Add a secret-detection check to a disposable test repository using synthetic test values; inspect and resolve only the lab alerts.
- [ ] Write a short finding using the template above and include remediation/retest notes.

## 8. References

- [OWASP WSTG — Review Old Backup and Unreferenced Files](https://owasp.org/www-project-web-security-testing-guide/latest/06-Configuration_and_Deployment/03-Review_Old_Backup_and_Unreferenced_Files_for_Sensitive_Information/)
- [OWASP WSTG — Review Web Page Content for Information Leakage](https://owasp.org/www-project-web-security-testing-guide/latest/05-Information_Gathering/05-Review_Web_Page_Content_for_Information_Leakage/)
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [OWASP Key Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Key_Management_Cheat_Sheet.html)

---

`root@lordkraken:~/cybersecurity-journey/Web-Penetration-Testing$`
