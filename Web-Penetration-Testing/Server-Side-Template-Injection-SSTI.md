# Server-Side Template Injection (SSTI) — Concepts, Testing, and Prevention

> **Status:** Educational reference based on the generalized SSTI theme in the sanitized assessment-learning notes. This is not a reproduction of an engagement, a claim of a completed lab, or evidence that any system is currently vulnerable.

Use these concepts only in an intentionally vulnerable lab or a system covered by explicit written authorization. Do not attempt to reach files, environment variables, internal services, or operating-system functionality during validation.

## 1. What SSTI means

Server-side template engines combine a template with data to render output. SSTI occurs when untrusted input is interpreted as part of the **template source**, rather than being passed only as data to a trusted, fixed template.

This distinction matters:

- **Expected design:** a fixed template renders user-supplied text as a value.
- **Unsafe design:** user-controlled text is concatenated into template source and then evaluated.

The exact behavior and impact depend on the engine, version, configuration, exposed objects, and application privileges. Expression evaluation does not automatically prove server compromise.

## 2. Where to reason about input flow

During an authorized code review or lab exercise, map:

1. The user-controlled input source (for example, a profile field or message).
2. Any transformation or storage applied to that value.
3. The server-side rendering function and template selection.
4. Whether the value is passed as a data variable or incorporated into template source.
5. The rendered output and the context in which it is displayed.

A value appearing in a rendered page is not, by itself, evidence of SSTI. The key question is whether the template engine evaluates the value as template syntax.

## 3. Safe validation methodology

Prefer source review and a dedicated training lab. If a lab explicitly permits dynamic testing:

1. Establish a harmless baseline using ordinary text.
2. Identify the rendering context and the documented template engine, if known.
3. Use only the lab's approved, non-destructive expression checks.
4. Confirm that behavior is caused by server-side template evaluation—not client-side JavaScript, normal formatting, or reflected text.
5. Stop after the minimum evidence needed to establish evaluation.
6. Do not probe for file access, secrets, process execution, network access, or sandbox escape unless a separate exercise explicitly authorizes that specific behavior.

Do not copy payloads from an unrelated engine: syntax and behavior differ, and broad payload lists can create noise or unsafe side effects.

## 4. Burp Suite and browser workflow

For an authorized web lab:

- **Proxy / HTTP history:** identify the request that supplies the value and record a baseline.
- **Repeater:** replay a single request while changing only the approved test value.
- **Response comparison:** compare response body, content type, status, and relevant rendering differences.
- **Browser DevTools:** determine whether the observed behavior is client-side or already present in the server response.
- **Evidence:** retain only the minimal sanitized request/response needed to explain the server-side evaluation.

A scanner alert is a lead, not proof. Manually validate in scope and avoid high-volume automated checks.

## 5. Common validation mistakes

- Treating reflected input or HTML formatting as proof of SSTI.
- Confusing DOM-based/client-side behavior with server-side template evaluation.
- Assuming an engine from a generic error message without corroboration.
- Applying syntax from one template engine to another.
- Equating harmless expression evaluation with arbitrary code execution.
- Continuing to explore impact after sufficient proof has been obtained.
- Testing a production system without explicit authorization for the technique.

## 6. Root causes and remediation

**Primary design rule:** keep template source trusted and separate from untrusted data.

- Use fixed, precompiled templates selected by application logic.
- Pass user-controlled values through the engine's data-binding/context API.
- Never concatenate untrusted input into template source or dynamically compile it.
- Disable unnecessary template features and dangerous helpers.
- If user-authored templates are a product requirement, use a purpose-built sandbox with a strict capability allowlist; do not rely on a blacklist of expressions.
- Run the rendering service with least privilege and isolate it from sensitive files, credentials, and internal network resources.
- Keep template engines and dependencies patched.
- Add regression tests proving that user data is rendered as data, not evaluated as template instructions.

Output encoding remains important for browser safety, but it does not repair unsafe server-side template compilation.

## 7. Reporting a verified finding

A concise report should distinguish confirmed template evaluation from speculative impact:

- **Title:** SSTI in the affected rendering feature.
- **Prerequisites:** account role and workflow needed to submit the value.
- **Expected behavior:** user input is treated as inert data.
- **Observed behavior:** minimal harmless evidence of server-side evaluation.
- **Impact:** explain only consequences supported by the verified engine configuration and privileges.
- **Root cause:** untrusted input entered template source or an unsafe compilation path.
- **Remediation:** fixed templates, safe data binding, restricted capabilities, and least privilege.
- **Evidence handling:** redact tokens, personal data, internal identifiers, and all engagement-specific details.

Do not claim remote code execution, file disclosure, or server compromise unless separately and explicitly proven within authorization.

## 8. Learning status

This page is a study/reference note derived from a generalized vulnerability theme in the sanitized assessment portfolio. It does not record a personally completed SSTI lab. Add a dated lab entry only after completing an authorized exercise, including the lab name, scope, observed behavior, and remediation learned.

## 9. Further reading

- [OWASP Web Security Testing Guide — Testing for Server-Side Template Injection](https://owasp.org/www-project-web-security-testing-guide/)
- [PortSwigger Web Security Academy — Server-side template injection](https://portswigger.net/web-security/server-side-template-injection)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

---

`root@lordkraken:~/cybersecurity-journey/Web-Penetration-Testing$`
