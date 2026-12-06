# Burp Suite — Web Testing Workflow Reference

> **Status:** Educational/tool reference. Burp Suite is part of my documented web-testing toolset and has been discussed in practical troubleshooting. This guide describes a repeatable workflow; it does not claim that every feature or exercise below has been completed. Record actual lab or assessment outcomes separately.

Use Burp only with applications you own, intentionally vulnerable labs, CTF targets, or systems covered by explicit written authorization. Confirm scope, test accounts, rate limits, exclusions, and evidence-handling rules before sending traffic.

## 1. What Burp Suite is for

Burp Suite is an intercepting web proxy and application-testing platform. It helps a tester observe and deliberately replay HTTP(S) requests, compare responses, and organize evidence while investigating web application behavior.

Core components:
- **Proxy:** inspect browser traffic and HTTP history.
- **Repeater:** replay a selected request with controlled changes.
- **Intruder:** automate request variations; use only when explicitly allowed and rate-limited.
- **Decoder:** transform encoded data for analysis; decoding does not establish that data is safe or meaningful.
- **Comparer:** compare request or response differences.
- **Target / scope tools:** keep the working set aligned with the authorized application.

Feature availability and names can vary by Burp edition and version.

## 2. Safe setup and scope

1. Read the authorization and identify exact in-scope hosts and paths.
2. Configure the project scope before browsing or testing.
3. Exclude third-party hosts, logout actions, destructive workflows, and out-of-scope routes as required by the engagement.
4. Use designated test accounts and synthetic records.
5. Keep proxy interception off when it is not needed; review HTTP history to avoid accidentally replaying unrelated requests.
6. Do not share project files or raw traffic captures without checking for cookies, bearer tokens, personal data, and other secrets.

A discovered subdomain or redirect destination is not automatically in scope. Verify it against the written scope.

## 3. A controlled request-review workflow

### Capture a baseline
- Browse one approved workflow using a test account.
- Find the relevant request in Proxy HTTP history.
- Record the method, path, content type, relevant parameters, authentication context, and baseline response.
- Identify whether the request reads data or changes application state.

### Replay with Repeater
- Send the request to Repeater.
- Preserve a baseline tab before making changes.
- Change one variable at a time.
- Use only benign values and objects created for the test.
- Compare status, response structure, headers, length, and application behavior—not status code alone.
- Stop if the application becomes unstable or unexpected sensitive data appears.

Repeater is useful for controlled manual validation; it is not a substitute for understanding the application's intended behavior.

### Compare responses

Differences can be caused by dynamic timestamps, request identifiers, caching, personalization, anti-automation controls, or normal application state. Repeat a minimal test when permitted and isolate one variable before drawing a conclusion.

A 200 response does not prove authorization succeeded, and a 403 does not by itself prove a control is correctly implemented. Interpret the response in context.

## 4. Applying the workflow to common web-security questions

| Area | Safe question to investigate | Evidence to preserve |
|---|---|---|
| Access control / IDOR | Does the server enforce ownership for a test object across approved test accounts? | Minimal request/response comparison using owned test records |
| Authentication | Does the server enforce the expected authentication state for a protected workflow? | Sanitized response and account state |
| Session management | Are session identifiers rotated and invalidated at the expected lifecycle transitions? | Redacted cookie attributes and controlled before/after behavior |
| Input handling | Does a harmless test value reach a context where it is interpreted unsafely? | Input location, rendering context, and non-destructive response |
| File upload | Are type, storage, retrieval, and access rules enforced for a benign test file? | File metadata and controlled retrieval behavior |
| API behavior | Are authorization and validation enforced server-side for direct API requests? | Sanitized request/response pair and role context |

These are investigation prompts, not a checklist of completed tests or findings.

## 5. Reading common HTTP evidence

- **Status code:** useful context, but not a complete security verdict.
- **Response body:** inspect application-level messages and returned object data; redact private values.
- **Headers:** review caching, content type, redirects, cookie attributes, and security policy.
- **Cookies:** never publish session values. Record only relevant attributes and lifecycle behavior.
- **Timing:** treat small timing differences cautiously; network jitter, load, caching, and asynchronous work can mislead.
- **Length / diff:** useful for comparison, but dynamic content can create noise.

Do not infer exploitability from a single scanner alert or response difference.

## 6. Common limitations and false positives

- Proxy history may contain unrelated browser traffic if scope is not configured carefully.
- Replaying state-changing requests can create duplicate records or trigger real actions.
- Automated Intruder runs can exceed rate limits or disrupt an application.
- Session state, CSRF tokens, nonces, and one-time values may expire between requests.
- WAFs, caching, load balancing, and anti-automation controls can change responses.
- A response difference may reflect normal role or workflow behavior rather than a vulnerability.
- Burp observes traffic; it cannot independently establish business rules or intended authorization policy.

Validate findings against documented application behavior and the agreed test conditions.

## 7. Evidence and reporting

For each verified issue, record:
1. A concise title and affected feature (sanitized for public notes).
2. Required role and preconditions.
3. Expected server-side behavior.
4. Minimal reproducible steps using test accounts and owned data.
5. Sanitized request/response evidence.
6. Security impact and realistic affected boundary.
7. Root cause and actionable remediation.
8. Retest result, when a retest was actually performed.

Redact cookies, authorization headers, tokens, passwords, personal information, and client identifiers before storing or publishing evidence. Keep original engagement evidence only in approved storage.

## 8. Official documentation

- [Burp Suite documentation](https://portswigger.net/burp/documentation)
- [Burp Suite Proxy](https://portswigger.net/burp/documentation/desktop/tools/proxy)
- [Burp Suite Repeater](https://portswigger.net/burp/documentation/desktop/tools/repeater)
- [Burp Suite Intruder](https://portswigger.net/burp/documentation/desktop/tools/intruder)
- [Burp Suite scope](https://portswigger.net/burp/documentation/desktop/tools/target/scope)

---

root@lordkraken:~/cybersecurity-journey/Tools-and-Labs$