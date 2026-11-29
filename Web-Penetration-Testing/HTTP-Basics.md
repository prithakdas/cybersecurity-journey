# HTTP Basics for Web Security Testing

> **Status:** Learning reference. Examples use reserved `example.test` domains and placeholder values.

## What is HTTP?

HTTP (Hypertext Transfer Protocol) is an application-layer protocol used by clients and servers to exchange information. HTTPS is HTTP carried over TLS, providing encryption in transit and server authentication (with certificate validation).

## Request anatomy

A request generally contains a method, target path, headers, and sometimes a body.

```http
GET /account HTTP/1.1
Host: example.test
Accept: text/html
User-Agent: ExampleBrowser
```

### Common methods

| Method | Typical purpose |
|---|---|
| GET | Retrieve a resource |
| POST | Submit data or request an action |
| PUT | Replace a resource representation |
| PATCH | Partially update a resource |
| DELETE | Request removal of a resource |
| OPTIONS | Discover communication options, often including CORS-related behavior |

Method semantics depend on the application. Do not assume a method is safe merely because it is commonly used for a particular purpose.

## Response anatomy

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Cache-Control: no-store

<html>...</html>
```

A response includes a status line, headers, and optional body.

### Common status codes

| Code | Meaning |
|---|---|
| 200 | Request succeeded |
| 201 | Resource created |
| 204 | Success with no response body |
| 301 / 302 | Redirect |
| 400 | Bad request |
| 401 | Authentication required or failed |
| 403 | Request understood but access denied |
| 404 | Resource not found |
| 405 | Method not allowed |
| 429 | Rate limit or request quota exceeded |
| 500 | Server-side error |

Status codes alone do not prove a vulnerability. Understand the behavior and context.

## Headers to recognize

- `Host`: target hostname.
- `Content-Type`: media type of the body.
- `Accept`: content types the client can accept.
- `Authorization`: authentication information, if used.
- `Cookie`: cookies sent by the browser.
- `Set-Cookie`: cookies issued by the server.
- `Origin`: origin associated with a request.
- `Referer`: referring URL, subject to browser privacy behavior.
- `Cache-Control`: caching instructions.

## What a tester should observe

When reviewing a request and response, record:

- Method and path
- Query parameters
- Request headers
- Cookies or tokens (redacted in notes)
- Request body and content type
- Response status
- Response headers
- Returned data
- Whether the action changed state
- Which identity and role made the request

## Safe beginner exercise

Use a local lab or application you own:

- [ ] Capture one GET request.
- [ ] Capture one POST request that uses harmless test data.
- [ ] Compare response status codes and content types.
- [ ] Identify cookies and note their security attributes without copying values.
- [ ] Repeat a request in Burp Repeater and compare behavior.
- [ ] Record what you observed—not assumptions.

## Key takeaway

HTTP is the foundation of web application testing. A tester who understands requests, responses, headers, methods, status codes, and state can reason much more effectively about vulnerabilities.

## Further reading

- [MDN — HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [MDN — HTTP request methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)
- [MDN — HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- [PortSwigger — HTTP basics](https://portswigger.net/web-security)

---

[Back to Web Penetration Testing](./README.md)
