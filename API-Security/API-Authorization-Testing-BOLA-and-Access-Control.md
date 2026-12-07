# API Authorization Testing — BOLA, Function Access & Property Controls

> **Status:** Study/reference notes. This guide is not evidence of a completed lab or assessment. Record hands-on practice separately and only after testing an authorized environment.

Use only APIs you own, intentionally vulnerable training environments, CTFs, or systems covered by explicit written authorization. Use test accounts and synthetic data. Prefer read-only checks; do not alter another user's records or invoke destructive actions.

## 1. Why API authorization deserves separate testing

An API may authenticate a caller correctly and still expose data or actions the caller is not permitted to access. Authorization must be enforced by the server for each requested resource, property, and function—not inferred from a visible UI, a client-supplied identifier, or a role value sent by the browser.

Keep three questions separate:

- **Authentication:** Which identity is making this request?
- **Object-level authorization:** May this identity access this specific record?
- **Function-level authorization:** May this identity perform this operation?

Property-level controls add a fourth question: which fields may the identity read or change?

## 2. Build a small, safe test matrix

In a lab, create two ordinary accounts (A and B) and, if provided, one privileged account. Create one harmless test object owned by each ordinary account.

| Check | Test idea | Expected secure behavior |
|---|---|---|
| Own object | A requests A's test object | Allowed when the feature is intended for A |
| Other user's object | A requests B's test object | Denied or consistently concealed |
| Function boundary | A invokes an admin-only operation | Denied server-side |
| Property boundary | A submits a server-controlled field such as `role` or `ownerId` | Field is rejected or ignored; protected value remains unchanged |
| Unauthenticated request | Request a private resource without a valid session/token | Authentication required |
| Alternate method/route | Repeat the same permission check through related API methods or versions | Equivalent authorization policy |

Do not use real customer identifiers or attempt access to unrelated users' data. If the lab does not provide separate accounts or objects, do not improvise against a live service.

## 3. A repeatable review workflow

1. **Read the contract:** Review the API documentation or OpenAPI schema, intended roles, object ownership rules, and allowed operations.
2. **Capture a baseline:** Send a normal request as account A for an object A owns. Save the method, route, relevant headers, redacted body, status, and response shape.
3. **Compare identities:** In the lab, repeat the same request as account B using only the test object identifiers supplied for the exercise. Compare server decisions, not just HTTP status codes.
4. **Check each operation:** Review read, update, delete, export, download, and nested-resource operations separately. A protected detail page does not prove that every related endpoint is protected.
5. **Review writable properties:** Compare accepted request fields with the documented allowlist. Confirm that ownership, roles, account state, prices, balances, and permissions are derived or validated server-side.
6. **Check function permissions:** Verify that privileged functions reject ordinary users even when called directly rather than through the UI.
7. **Stop safely:** Do not persist changes, delete data, trigger financial actions, or access records that are not yours. Stop if unexpected sensitive data appears.
8. **Document and retest:** Record expected versus observed behavior, minimal redacted evidence, impact, and remediation. Retest the same controlled case after a fix.

## 4. What to inspect in requests

Look for places where the client supplies an object or authority hint:

- Path and query identifiers, such as `/records/{id}`
- JSON fields such as `recordId`, `ownerId`, `userId`, or `role`
- Nested resources and parent-child relationships
- Export, attachment, report, search, and batch endpoints
- Alternate API versions or methods for the same business operation

These values are not automatically vulnerabilities. The issue exists when the server trusts them without enforcing the authenticated identity's permissions and the application's intended policy.

## 5. Common false positives and interpretation

- **Different status codes are not conclusive:** An API may return 404 to conceal a resource or 403 to explicitly deny it. Inspect the response and confirm the intended policy.
- **A changed identifier is not proof:** The test must use controlled lab objects and demonstrate a policy failure without accessing another person's real data.
- **A hidden field is not proof of server trust:** Confirm behavior safely in the lab; client-side display alone says little about server enforcement.
- **Admin access may be intentionally broad:** Compare behavior against documented roles and business requirements before classifying it.
- **A scanner alert is a lead:** Manually validate authorization with controlled identities and minimal evidence.

## 6. Defensive design and remediation

- Derive the caller identity from a validated server-side session or token; never trust a client-supplied user identity.
- Enforce object ownership and sharing policy on every request, including nested resources, exports, and background operations.
- Apply function-level permission checks at the server-side handler or service layer.
- Use explicit allowlists for writable properties; prevent mass assignment of privileged or server-managed fields.
- Deny by default and keep authorization rules consistent across API versions and alternate routes.
- Add automated tests for owner, non-owner, anonymous, and lower-privileged roles.
- Log authorization failures with appropriate context while avoiding tokens, secrets, and unnecessary personal data.

## 7. Reporting notes

A useful report states:

- The affected API function and the authorization rule expected by design.
- The test roles and synthetic objects used (for example, account A and account B).
- The minimum redacted request/response pair that demonstrates the behavior.
- The security impact and realistic boundary crossed.
- A specific server-side remediation and a retest case.

Never include live tokens, session cookies, secrets, or unrelated personal data in evidence.

## References

- [OWASP API Security Top 10 (2023)](https://owasp.org/API-Security/editions/2023/en/0x00-header/)
- [OWASP API1:2023 — Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)
- [OWASP API5:2023 — Broken Function Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa5-broken-function-level-authorization/)
- [OWASP API3:2023 — Broken Object Property Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/)
