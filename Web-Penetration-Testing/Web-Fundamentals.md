# Web Fundamentals for Security Testing

> **Status:** Learning reference. These notes explain foundational concepts; they do not claim a completed lab or assessment.

## What is the web?

The World Wide Web is a system of resources that browsers can request from servers using protocols such as HTTP and HTTPS. A web application commonly includes:

- **Client:** browser or application making requests.
- **Server:** software that receives requests and returns responses.
- **Application logic:** code that implements features and business rules.
- **Database or storage:** data used by the application.
- **Network and infrastructure:** DNS, routing, TLS, proxies, and hosting.

## Typical request flow

1. A user enters a URL or clicks a link.
2. The browser resolves the hostname using DNS.
3. It establishes a connection to the server (and negotiates TLS for HTTPS).
4. It sends an HTTP request.
5. The server processes the request, may interact with other services or storage, and returns an HTTP response.
6. The browser interprets the response and renders content.

This is a simplified model; modern applications may use CDNs, reverse proxies, APIs, caches, and multiple services.

## Static vs. dynamic content

- **Static content:** files served largely as stored, such as images, CSS, and JavaScript.
- **Dynamic content:** responses generated based on application logic, data, user identity, or request parameters.

Dynamic features often introduce security-sensitive logic such as authentication, authorization, validation, and state changes.

## Common components a tester maps

- Pages and routes
- Forms and input fields
- APIs called by the browser
- Authentication and account-recovery flows
- User roles and permissions
- Upload/download features
- Administrative features
- Third-party integrations

## Why this matters for penetration testing

A tester needs to understand how a feature is intended to work before evaluating whether security controls fail. Mapping the application helps identify where user input enters, where data is stored or returned, and which actions require permissions.

## Beginner practice

In an intentionally vulnerable lab or an application you own:

- [ ] Open browser Developer Tools and inspect the Network tab.
- [ ] Visit a page and identify the main document request.
- [ ] Identify requests for CSS, JavaScript, images, and API data.
- [ ] Note the request method, status code, content type, and hostname.
- [ ] Draw a simple client → server → data flow.

## Key takeaway

Web security testing is not only about finding payloads. It starts with understanding the application, its features, data flows, identities, and expected behavior.

## Further reading

- [MDN — How the Web Works](https://developer.mozilla.org/en-US/docs/Learn_web_development/How_the_Web_works)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)

---

[Back to Web Penetration Testing](./README.md)
