# Nuclei — Template-Based Security Checks Reference

> **Status:** Educational tool reference based on Nuclei appearing in the documented tool inventory. This guide explains a scope-first workflow; it is not a record of a completed scan or a claim that every template category has been practiced.

Use Nuclei only against assets you own, intentionally vulnerable labs, CTF infrastructure where scanning is permitted, or systems explicitly covered by written authorization. Confirm exact hosts, paths, exclusions, request limits, testing windows, and stop conditions before running templates. A hostname discovered during reconnaissance is not automatically in scope.

## 1. Purpose and mental model

Nuclei is a template-driven scanner from ProjectDiscovery. A template describes requests or other protocol interactions and the matchers/extractors used to interpret responses. The engine executes selected templates against supplied targets and reports matches.

Treat a result as a **lead requiring validation**, not as a confirmed vulnerability. Reliability depends on template quality, target behavior, response context, configuration, and whether the test actually demonstrates the security condition.

Typical uses include:
- Checking for known exposure or misconfiguration patterns.
- Repeating narrowly selected checks across an approved asset list.
- Running reviewed custom templates in a controlled lab.
- Producing structured output for triage and reporting.

## 2. Scope and pre-run review

Before scanning, document:

- Exact authorized URLs, hosts, ports, and permitted paths.
- Explicit exclusions, third-party dependencies, and redirect policy.
- Allowed template categories, tags, IDs, and protocol types.
- Maximum request rate, concurrency, and testing window.
- Whether authenticated requests, custom headers, or state-changing checks are allowed.
- Whether out-of-band (OAST/Interactsh), fuzzing/DAST, headless browser, network, or file templates are prohibited.
- Output location, evidence retention, redaction, and stop conditions.

Prefer a small lab target or a short approved URL list. Do not use broad target discovery, mass scanning, fuzzing, OAST callbacks, or intrusive templates unless those exact techniques are explicitly authorized.

## 3. Understand templates before execution

A template is executable test logic, not merely a label. Review the YAML and referenced workflows before use:

1. Read the template ID, name, author, tags, severity, and description.
2. Identify protocol, HTTP methods, paths, headers, and request body.
3. Inspect payloads, fuzzing behavior, redirects, retries, and interaction callbacks.
4. Read matchers and extractors to understand what constitutes a match.
5. Determine whether the request is read-only or can change application state.
6. Check template source, version, and recent changes; community templates can contain mistakes or become stale.
7. Exclude anything outside the agreed test plan.

Never assume a template is safe because its severity is informational or its filename sounds harmless.

## 4. Controlled command examples

The placeholders below are documentation examples only. Replace them only with a lab URL or an asset explicitly listed in the written authorization.

### Check the installed version and available options

```bash
nuclei -version
nuclei -h
```

### Run one reviewed template against one lab URL

```bash
nuclei -u https://lab.example.invalid -t ./reviewed-template.yaml -rl 1 -c 1 -bs 1
```

The reserved `.invalid` hostname is a placeholder and will not identify a real target. Use a local intentionally vulnerable lab URL when actually practicing.

### Select a narrow, reviewed template set

```bash
nuclei -u https://lab.example.invalid -t ./reviewed-templates/ -severity info,low -rl 1 -c 1 -bs 1
```

Severity filtering narrows template metadata; it does not guarantee harmless behavior. Inspect every selected template first.

### Read a pre-approved target list and save structured output

```bash
nuclei -list authorized-lab-urls.txt -t ./reviewed-templates/ -rl 1 -c 1 -bs 1 -jsonl -o nuclei-lab-results.jsonl
```

Keep target lists and raw results private when they contain client identifiers, internal addresses, request data, tokens, or personal information. Do not commit raw engagement output to a public repository.

These examples intentionally use low request rates and concurrency. Actual limits must be no higher than the written authorization and may need to be lower for fragile systems.

## 5. Interpreting output

A typical finding can include a template ID, matched host/URL, template metadata, matched location, extracted values, and sometimes request/response evidence.

- **Template ID:** identifies the test logic; retain it for reproducibility.
- **Severity:** template metadata, not an independent risk calculation.
- **Matcher result:** understand the exact condition that matched.
- **Extracted value:** verify what was extracted and whether it is sensitive; redact it.
- **Matched URL:** confirm it is in scope, including redirects and path variations.
- **Request/response:** inspect only in approved storage; output may contain cookies, tokens, or personal data.
- **No result:** does not prove the target is secure. A check may be inapplicable, blocked, misconfigured, or unable to observe the condition.

Record the Nuclei version, template repository/version or commit, selected template IDs, command options, target scope, date, and relevant limitations.

## 6. False positives, false negatives, and triage

Common causes of unreliable results include:

- A generic response string or status code matches without proving the vulnerability.
- A reverse proxy, WAF, CDN, cache, or custom error page changes the response.
- A template assumes a product/version or route that is not actually present.
- A stale template no longer reflects current application behavior.
- Redirects lead to a different host or environment.
- Authentication, tenant, locale, or application state changes the response.
- Rate limiting or transient network errors create incomplete results.
- A template's matcher is too broad, or its extractor captures unrelated content.

Validation process:

1. Re-check the target against written scope.
2. Read the template and identify the exact request and matcher.
3. Reproduce the observation with the minimum safe request in an approved tool such as Burp Repeater.
4. Compare with a baseline and account for authentication, caching, and normal application behavior.
5. Confirm the security condition and realistic impact independently.
6. Report only what the evidence supports; mark unverified scanner output as a lead.

Do not replay a template if doing so could create records, alter data, trigger notifications, or otherwise change application state without explicit permission.

## 7. Safe operations and data handling

- Start with a single target and a reviewed, minimal template set.
- Use low request rates and concurrency; stop on instability, unexpected volume, or owner request.
- Do not enable fuzzing/DAST, headless, network, file, OAST/Interactsh, or intrusive checks by default.
- Treat custom headers and authenticated sessions as secrets.
- Avoid options that store full requests/responses unless explicitly needed and approved.
- Redact authorization headers, cookies, tokens, personal data, internal identifiers, and client details before sharing.
- Keep raw output in approved private storage; publish only generalized lessons.

## 8. Reporting a validated finding

A scanner match alone is not a reportable vulnerability. A useful report records:

1. A concise weakness and affected feature.
2. Preconditions and authorized role.
3. Template ID/version and relevant check logic, where appropriate.
4. Expected versus observed behavior.
5. Minimal sanitized evidence and independent validation.
6. Realistic impact, clearly separated from hypothetical consequences.
7. Root cause and specific remediation.
8. Retest status only when a retest was actually performed.

## 9. Learning status

This page is a study/reference note based on Nuclei being present in the documented tool inventory. It does not claim a new scan, a successful detection, or proficiency with all template types. Add a dated lab record only after running a defined, authorized exercise and documenting its actual scope, configuration, observations, and lessons.

## 10. Official documentation

- [ProjectDiscovery Nuclei documentation](https://docs.projectdiscovery.io/tools/nuclei/overview)
- [Nuclei installation](https://docs.projectdiscovery.io/tools/nuclei/install)
- [Nuclei getting started](https://docs.projectdiscovery.io/tools/nuclei/running)
- [Nuclei templates repository](https://github.com/projectdiscovery/nuclei-templates)
- [Nuclei template authoring](https://docs.projectdiscovery.io/templates/introduction)

---

`root@lordkraken:~/cybersecurity-journey/Tools-and-Labs$`
