# IDOR & BOLA: Object-Level Authorization

> **Status:** Educational reference inspired by generalized vulnerability themes in the sanitized assessment portfolio. This is not a reproduction of any engagement, and it does not claim a new lab was completed. Practice only in intentionally vulnerable labs or systems covered by explicit authorization.

## 1. What the weakness means

**Insecure Direct Object Reference (IDOR)** describes an access-control failure in which a user-controlled reference points to an object (such as a document, profile, invoice, or file) and the server fails to verify whether the current user may perform the requested action on that object.

**Broken Object Level Authorization (BOLA)** is the API-focused term used by OWASP API Security Top 10 (API1:2023). It emphasizes that every operation involving an object identifier needs a permission check for that specific object.

An identifier—whether sequential, random, a UUID, or a filename—is not an authorization decision. Authentication answers *who is making the request?* Object-level authorization answers *may that identity access this object, for this action, in this context?*

## 2. Where to look (in an authorized lab)

Object references may appear in:

- URL path segments or query parameters
- JSON, form, or XML request bodies
- Headers or cookies that represent object/tenant context
- Download, export, preview, or attachment requests
- GraphQL variables, nested objects, or mutation arguments
- Client-side routes and API calls triggered by a page

Review reads and writes separately. Viewing, editing, deleting, exporting, sharing, or downloading the same object may have different permission rules. A UI that hides a button is not a server-side control.

## 3. Why it matters

Depending on the affected object and action, missing authorization can cause:

- **Confidentiality loss:** another user's private records become visible.
- **Integrity loss:** an unauthorized user changes data or workflow state.
- **Availability impact:** an unauthorized user deletes or disrupts an object.
- **Business impact:** cross-tenant access, privacy exposure, fraud, or loss of trust.

Severity depends on the data, action, scope, required role, and demonstrated impact—not on an identifier being easy to guess.

## 4. Safe test setup

Use an intentionally vulnerable training application, or an application you own and have explicit permission to test. Create two test accounts (A and B) and objects that belong only to those accounts. Do not use real users' records.

| Account | Test object | Expected permission |
|---|---|---|
| A | Object A | A may access its own object |
| B | Object B | B may access its own object |
| A | Object B | Denied unless the lab explicitly models sharing |
| B | Object A | Denied unless the lab explicitly models sharing |

Record the application's intended ownership/sharing rules first. If objects are deliberately shared, account for that policy rather than treating access as a flaw.

## 5. Controlled workflow with Burp Suite

This workflow is for a controlled lab or explicitly scoped assessment and uses only objects you created.

1. **Confirm scope and rules.** Identify the lab host, permitted accounts, test methods, rate limits, and stop conditions.
2. **Create known test data.** Sign in as A and B. Create one harmless object per account; record only the test object labels/IDs.
3. **Capture a baseline.** Use the browser and Burp Proxy to capture A's normal request for Object A and B's normal request for Object B. Note the method, route, reference location, response status, and expected content.
4. **Use Repeater for a single controlled comparison.** Send a copy of a baseline request from the lab. In the lab only, use B's own session and the reference to Object A to check the ownership boundary. Do not enumerate or guess other identifiers.
5. **Check the result.** Compare the response with the expected policy. A denial (such as 403 or an indistinguishable 404) is usually expected. A successful response is not automatically proof: confirm that it contains or changes only the test object and that the access policy truly forbids it.
6. **Test actions separately.** If the lab permits it, evaluate read and a harmless update independently. Do not test destructive actions unless the lab explicitly provides safe disposable objects and authorizes them.
7. **Stop at minimum proof.** If the boundary fails, stop after the smallest demonstration. Do not browse additional records, extract data, or continue to other users. Redact cookies, tokens, and private values from notes.

### What to record

| Evidence | Notes |
|---|---|
| Identity and role | Test account used (label only; never include passwords or tokens) |
| Object ownership | Which test account created the object |
| Action | Read, update, download, or other approved operation |
| Expected behavior | The documented access rule |
| Observed behavior | Status, sanitized response summary, and any controlled state change |
| Reproducibility | Minimal steps that can be repeated with the same lab objects |

## 6. False positives and validation pitfalls

- A **200 status** alone is not proof; the response may be empty, generic, cached, or contain only public data.
- A **403/404** may be the intended denial, but verify the test object and policy. Some systems intentionally conceal resource existence.
- Shared, team, delegated, or tenant roles may legitimately access an object; confirm the expected policy.
- An opaque UUID or hard-to-guess identifier does not fix missing authorization.
- A UI restriction is not enough; validate the server-side control using a controlled request.
- Avoid changing ownership, roles, or object state outside the lab's intended exercise.

## 7. Root cause and remediation

Strong controls include:

- **Authorize every request and action:** check the authenticated principal against the object and action on the server, not just in the client.
- **Scope data access:** where possible, query objects within the current user's or tenant's permitted dataset so unauthorized records are not loaded.
- **Centralize policy:** use shared authorization logic and deny by default; avoid inconsistent checks across routes.
- **Treat client input as untrusted:** object IDs, owner IDs, tenant IDs, and role values from the request must not be trusted as proof of access.
- **Cover all operations:** read, update, delete, export, download, sharing, and bulk actions need explicit policy checks.
- **Add regression tests:** create A/B test identities and assert allowed and denied access for each object/action combination.
- **Log safely:** record authorization failures and anomalous patterns without logging sensitive object content, tokens, or personal data.

Changing numeric IDs to random values can reduce guessability but is only defense in depth; it is not a replacement for authorization checks.

## 8. Reporting template

For a verified lab finding or authorized assessment, record:

- **Title:** Object-level authorization failure affecting [sanitized feature/action]
- **Prerequisites:** Test role and object ownership
- **Expected:** The policy that should prevent access
- **Observed:** Minimal sanitized evidence showing the policy failure
- **Impact:** The specific confidentiality, integrity, availability, or business risk demonstrated
- **Root cause:** Missing, inconsistent, or incorrectly scoped authorization check
- **Remediation:** Server-side object/action authorization, scoped queries, and regression tests
- **Retest:** Whether the same controlled test is denied after the fix

Keep this learning article separate from sanitized assessment summaries and client reports. Do not copy engagement-specific endpoints, hostnames, requests, evidence, data, or identifiers into public notes.

## 9. Further reading

- [OWASP WSTG v4.2 — Testing for Insecure Direct Object References (WSTG-ATHZ-04)](https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References/)
- [OWASP API Security Top 10 2023 — API1 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)
- [PortSwigger Web Security Academy — IDOR](https://portswigger.net/web-security/access-control/idor)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [Burp Suite Repeater documentation](https://portswigger.net/burp/documentation/desktop/tools/repeater)

---

[Back to Web Penetration Testing](./README.md)
