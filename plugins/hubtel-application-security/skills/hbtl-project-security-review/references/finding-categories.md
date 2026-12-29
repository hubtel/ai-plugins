# Finding categories

Every finding has one category from this list. The category is part of the finding's stable ID, so use the names exactly as written and never invent one. The same list is the `category` enum in [`assets/findings.schema.json`](../assets/findings.schema.json); change both together.

Pick the category of the control that failed, not of the impact. When more than one seems to fit:

1. Use the matching row below.
2. If no row matches, use the more specific category.
3. If they are equally specific, use the one that appears first in the list.

| Situation | Category |
|-----------|----------|
| No caller is verified at all, even if ownership is also unchecked | `missing-authentication` |
| The caller is verified, but not matched to the record | `missing-ownership-check` |
| The browser asks for OTP or approval, but the server does not require it | `client-side-enforcement` |
| OTP can be guessed or requested without limits | `weak-otp-or-mfa`, not `missing-rate-limit` |
| A shared guard lets through a request that it does not recognise | `fail-open`, with the guard as the primary location |
| Both the amount and the destination are trusted from the client | Two findings, one for each category |
| A redirect target is untrusted | `open-redirect`, or `cross-site-scripting` only if the code shows that script can run |
| Personal data is put in a URL path or query | `sensitive-data-in-logs` |
| Personal or card data is kept longer than needed in the browser | `personal-data-exposure` |

## List

| Category | Use when |
|----------|----------|
| `missing-authentication` | A route or action that needs a verified caller accepts anyone. |
| `missing-ownership-check` | The caller is not checked against the owner, tenant, or merchant of the record. |
| `missing-role-check` | The caller is known, but their role or permission is not checked. |
| `client-side-enforcement` | A required step or limit, such as OTP or approval, is enforced only in the browser or app. |
| `weak-otp-or-mfa` | OTP or MFA attempts, lifetime, reuse, or binding are not controlled. |
| `weak-session` | Session creation, renewal, expiry, logout, or cookie settings are unsafe. |
| `weak-token-validation` | Signature, issuer, audience, expiry, or claims of a token are not verified. |
| `weak-account-recovery` | Password reset, recovery, or contact-change flows can be abused. |
| `token-in-browser-storage` | Credentials are readable by page scripts, URLs, or server-rendered payloads. |
| `client-controlled-amount` | Amount, price, fee, currency, or discount is trusted from the client. |
| `client-controlled-destination` | Beneficiary, payout account, or merchant is trusted from the client. |
| `missing-idempotency` | Retries, duplicate events, or repeated requests can repeat a financial or state change. |
| `race-condition` | Concurrent requests can break a balance, limit, or state rule. |
| `invalid-state-transition` | An order, payment, or account can move to a state it should not reach. |
| `unverified-webhook` | A provider callback is trusted without verifying its signature, freshness, or source. |
| `unverified-payment-status` | Payment success is accepted without checking the provider or authoritative record. |
| `ledger-or-reconciliation-gap` | Balance changes are not atomic, traceable, or reconciled. |
| `sql-injection` | Untrusted data reaches a database query unsafely, including NoSQL queries. |
| `command-injection` | Untrusted data reaches a shell, template engine, or code evaluation. |
| `path-injection` | Untrusted data changes a file path or an upstream URL path or query. |
| `server-side-request-forgery` | Untrusted data chooses the host the server connects to. |
| `cross-site-scripting` | Untrusted data is rendered as HTML or script. |
| `unsafe-deserialization` | Untrusted data is parsed by an unsafe deserializer or XML parser. |
| `unsafe-file-upload` | Uploaded files are not restricted by type, size, name, or storage location. |
| `mass-assignment` | Whole request bodies are bound to records or upstream requests. |
| `missing-input-validation` | Input bounds, type, or format are not checked, and no more specific category fits. |
| `cross-site-request-forgery` | A state change relies on cookies without an origin or token check. |
| `open-redirect` | Untrusted data chooses where the user is sent. |
| `permissive-cors` | Cross-origin access is wider than needed. |
| `insecure-cross-window-message` | `postMessage` is sent to any origin, or received without checking its source. |
| `missing-security-headers` | CSP, framing, or other browser protections are missing. |
| `untrusted-third-party-script` | Scripts from outside hosts run without integrity checks or control. |
| `untrusted-header-forwarding` | Client-supplied headers are trusted or passed to internal services. |
| `hardcoded-secret` | A credential is committed to source, configuration, or history. |
| `secret-in-client-bundle` | A key or credential is shipped to browsers or mobile apps. |
| `weak-cryptography` | Algorithms, modes, randomness, or key handling are unsafe. |
| `insecure-transport` | TLS is missing, disabled, or not verified. |
| `sensitive-data-in-logs` | Secrets, personal data, or payment data are written to logs or traces, or put in URLs that are usually logged. |
| `personal-data-exposure` | Personal or payment data is returned, shared, or kept beyond what is needed, including with analytics. |
| `verbose-error` | Errors reveal internal details. |
| `fail-open` | A failed or missing dependency, check, or value results in access or success. |
| `missing-rate-limit` | Sensitive or costly actions can be repeated without limits. |
| `missing-audit-log` | A sensitive action leaves no usable record of who did it. |
| `vulnerable-dependency` | A component with a known vulnerability is used in an affected way. |
| `insecure-pipeline` | CI/CD permissions, provenance, or build steps are unsafe. |
| `insecure-configuration` | A debug, cloud, container, or framework setting is unsafe, and no more specific category fits. |
| `logic-error` | Business logic is wrong, and no more specific category fits. |
| `other` | Nothing above fits. Suggest a new category in `notes`. |
