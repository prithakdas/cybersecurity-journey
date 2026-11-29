# Authentication vs. Authorization

> **Status:** Learning reference. Practice using test accounts in a lab.

## Authentication: Who are you?

Authentication verifies a claimed identity. Common examples include:

- Username and password
- Multi-factor authentication
- Passkeys
- Session cookies
- API tokens

## Authorization: What are you allowed to do?

Authorization determines whether an authenticated (or sometimes anonymous) identity can perform an action or access a resource.

Examples:

- A regular user can view their own profile.
- A user cannot modify another user's account.
- An administrator can manage approved administrative functions.
- A public visitor can view public content but cannot access private records.

## Why the distinction matters

An application can authenticate a user correctly but still have an authorization flaw. Being logged in does not automatically mean a user should be able to access every resource or function.

## A simple role/object matrix

| Action | Anonymous | User A | User B | Admin |
|---|---|---|---|---|
| View public page | Allowed | Allowed | Allowed | Allowed |
| View own private object | Denied | Allowed | Allowed | Policy-dependent |
| Access another user's private object | Denied | Denied | Denied | Policy-dependent |
| Perform administrative action | Denied | Denied | Denied | Allowed if assigned |

This is illustrative. Actual expected behavior must come from the application's design and scope.

## What a tester reviews

- Are protected pages and API routes authenticated?
- Does the server check the user's role and object ownership?
- Are permissions checked on every request, not only in the UI?
- Are sensitive operations protected by appropriate reauthentication or stronger controls?
- Are permissions consistent across web pages, APIs, exports, downloads, and bulk actions?

## Safe lab exercise

Using two accounts and test objects that you own:

- [ ] Create or identify a private object for Account A.
- [ ] Confirm Account A can access its own object.
- [ ] Confirm Account B is denied access to Account A's object.
- [ ] Repeat the review for a permitted update action using harmless data.
- [ ] Record expected behavior, observed behavior, and evidence.
- [ ] Do not access real users' private data.

## Key takeaway

Authentication establishes identity. Authorization enforces permissions. Both are necessary, and authorization should be enforced server-side for every sensitive operation.

## Further reading

- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [PortSwigger — Access control](https://portswigger.net/web-security/access-control)

---

[Back to Web Penetration Testing](./README.md)
