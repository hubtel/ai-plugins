# Application controls

- **Identity lifecycle:** Review registration, invitations, password storage, reset, account recovery, account linking, email and phone changes, account suspension, and staff impersonation. Check MFA and passkey enrollment, replacement, and recovery. Review WebAuthn challenge binding and expiry, origin and relying party validation, and required user verification. Check OTP attempt limits, lifetime, and single use. For OAuth/OIDC check issuer, audience, redirect validation, state, nonce, PKCE, and account mapping as applicable.
- **Session lifecycle:** Trace creation, regeneration after login or privilege change, renewal, logout, expiry, and revocation after credential or role changes. Check cookie attributes and scope, server-side session lifetime, refresh rotation, JWT signature and claims, signing key rotation, and where tokens appear in browser storage, SSR payloads, URLs, logs, and traces.
- **Authorization and tenancy:** Require server-side checks for action, object, tenant, and field access. Trace identifiers into persistence filters and updates. Cover RBAC, administrative and service identities, exports, bulk APIs, file access, queues, and cache keys. Review trust in forwarded headers and identity propagated from a BFF.
- **Browser and input:** Review CSRF protection on state changes, CORS credential policies, output encoding, unsafe HTML, CSP, redirects, untrusted URLs, validation and mass assignment. Trace untrusted data into database queries, command execution, templates, file paths, parsers, outbound requests, and uploads. Check publicly exposed server configuration and frontend bundles.
- **Data and secrets:** Review TLS configuration, key and secret handling, least-privilege access, storage and retention, redaction, backups, exports, and audit logs. Check environment separation and service-to-service authentication.
- **Operations:** Review lockfiles and component advisories when available, CI/CD permissions, build and release provenance, dependency and secret scanning, IAM, debug settings, shared caching, rate limiting, resource limits, error exposure, and alerts for sensitive actions. Record runtime controls that require separate evidence.

## Shared guards

A guard here is any middleware, filter, or wrapper that decides whether a request may reach many routes. One gap in it opens all of them. Read how it chooses which requests to check, and compare that with how the framework chooses the handler. The two must agree on every address.

For each guard, work out from the code what happens in each case:

| Case | Examples |
|------|----------|
| Empty part of the address | `/api/orders//pay`, where the order ID is missing |
| Extra or repeated slashes | `/api//orders/1/pay`, `/api/orders/1/pay/` |
| Encoded characters | `%2F`, `%2e%2e`, double encoding, encoding that fails to decode |
| Letter case | `/API/Orders/1/pay` |
| Other methods and forms of the route | `HEAD`, `OPTIONS`, a method override header, an extra file extension |
| Routes the guard does not list | A new or older route, a second prefix, a rewrite, an internal alias |
| Missing or repeated values | No ID, two IDs that differ between address, header, and body |
| Failure | The guard throws, times out, or its setting is missing |

- **What to look for:** a request that no rule matches should be refused. If it continues to the handler, that is a bypass.
- **How to check the router:** read the installed version's own code or documentation, or the version in the lock file. When you can, run the guard and router locally with a made-up request and a fake upstream. Never send such a request to a live service.
- **If you cannot tell** how the router behaves, report the gap as a `potential-vulnerability` and say what would confirm it. Do not leave it out.
- **Then follow the bypass to the end:** say which handlers it reaches, and whether each one, or the service behind it, still refuses the request.
