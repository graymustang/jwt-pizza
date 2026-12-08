# Skarda Pizza Security Assessment

- **Date:** December 7, 2026
- **Target:** `https://pizza-service.skardapizza.click/`
- **Tool:** Burp Suite

## Executive summary

  I did 9 security checks. Three findings were directly observed, one more finding is suspected, four checks passed in the tested scenarios, and one check was partially verified. No corrections to the partner's backend were reported. Severity ratings use the project's proposed scale (1 = Low, 2 = Medium), not formal CVSS scores.

| Test | Result | Severity |
|---|---|---|
| Framework disclosure | Finding observed | 1 (Low) |
| Weak password policy | Finding observed | 2 (Medium) |
| Missing JWT expiration claim | Finding observed | 2 (Medium, provisional) |
| Login rate limiting | Suspected finding | 2 (Medium, provisional) |
| Stack trace disclosure | Passed | N/A |
| Server-side price validation | Passed | N/A |
| Order authentication | Passed | N/A |
| Customer order isolation | Partially verified | N/A |
| Logout session invalidation | Passed | N/A |

## Findings

### 1. Backend framework disclosure

| Item | Result |
|---|---|
| Date | December 7, 2026 |
| Target | `pizza-service.skardapizza.click` |
| Classification | Security Misconfiguration |
| Severity | 1 (Low) |
| Description | An unsuccessful login response exposed the `X-Powered-By: Express` header, revealing the backend framework. 
| Recommended corrections | Disable the Express header using `app.disable('x-powered-by')` after application initialization. |
| Verification | Header observed during testing |

### 2. Weak password policy

| Item | Result |
|---|---|
| Date | December 7, 2026 |
| Target | `pizza-service.skardapizza.click` |
| Classification | Identification and Authentication Failures |
| Severity | 2 (Medium) |
| Description | Registration accepted a single-character password, increasing susceptibility to password guessing. 
| Recommended corrections | Enforce a server-side minimum password length of 15 characters for password-only authentication, including password changes. |
| Verification | Weak password acceptance reported by tester|

### 3. Missing JWT expiration claim

| Item | Result |
|---|---|
| Date | December 7, 2026 |
| Target | `pizza-service.skardapizza.click` |
| Classification | Identification and Authentication Failures |
| Severity | 2 (Medium, provisional) |
| Description | Burp Decoder showed a JWT issuance claim (`iat`) of `1796690561` but no expiration claim (`exp`). Without a separate lifetime control, a compromised token could remain usable for an extended period. 
| Recommended corrections | Issue JWTs with a defined lifetime, such as one hour, enforce expiry during verification, and revoke legacy tokens as appropriate. |
| Verification | Missing claim observed |

### 4. Potential missing login rate limiting

| Item | Result |
|---|---|
| Date | December 7, 2026 |
| Target | `pizza-service.skardapizza.click` |
| Classification | Identification and Authentication Failures |
| Severity | 2 (Medium, provisional) |
| Description | The tester reported that repeated unsuccessful login requests were not restricted. The number of attempts and configured threshold were not established. 
| Recommended corrections | Review existing controls and implement login rate limiting with a suitable threshold,like five failed attempts per 15 minutes, and return HTTP 429 when appropriate. |
| Verification | Suspected finding |

## Successful and partially verified security checks

### 5. Stack trace disclosure

| Item | Result |
|---|---|
| Date | December 7, 2026 |
| Target | `pizza-service.skardapizza.click` |
| Classification | Security Misconfiguration |
| Method | Submitted invalid login credentials and inspected the response. |
| Expected result | No internal stack trace or file paths disclosed. |
| Actual result | HTTP 404 with `unknown user`, no stack trace or internal file paths observed. Framework header disclosure is separately documented. 
| Corrections | None for this tested error response. |
| Status | Passed |

### 6. Server-side price validation

| Item | Result |
|---|---|
| Date | December 7, 2026 |
| Target | `pizza-service.skardapizza.click` |
| Classification | Business Logic |
| Method | Submitted a modified pizza price in a controlled order test. |
| Expected result | Server rejects or replaces the incorrect price. |
| Actual result | Tester reported that the server restored the original menu price. Stored database price was not independently verified. |
| Corrections | None indicated for the observed response. |
| Status | Passed for response-level validation |

### 7. Order authentication

| Item | Result |
|---|---|
| Date | December 7, 2026 |
| Target | `pizza-service.skardapizza.click` |
| Classification | Authentication |
| Method | Removed the Authorization header from an order retrieval request in Burp Repeater. |
| Expected result | Unauthenticated request rejected. |
| Actual result | Tester reported an Unauthorized response. 
| Corrections | None indicated for the tested scenario. |
| Status | Passed |

### 8. Customer order isolation

| Item | Result |
|---|---|
| Date | December 7, 2026 |
| Target | `pizza-service.skardapizza.click` |
| Classification | Access Control |
| Method | Compared order retrieval responses from two designated test accounts. |
| Expected result | Each account has its own diner ID and receives only its own orders. |
| Actual result | Tester confirmed different diner IDs; exclusive ownership of returned orders was not confirmed. 
| Corrections | Not determined. |
| Status | Partially verified |

### 9. Logout session invalidation

| Item | Result |
|---|---|
| Date | December 7, 2026 |
| Target | `pizza-service.skardapizza.click` |
| Classification | Session Management |
| Method | Repeated a previously authenticated request after logging out. |
| Expected result | Previous session rejected. |
| Actual result | Tester reported an Unauthorized response. |
| Corrections | None indicated for the tested session. |
| Status | Passed |

## Summary of learnings

Jacob's backend was pretty airtight. He had good things like generic login error responses without stack traces, rejection of unauthenticated order requests, and logout session invalidation. Some improvements could be strengthening passwords, defining JWT lifetimes, and adding a login rate limiter. I give him 4.5 out of 5 stars.

It was pretty cool to see what I could do with burp suite. Some of these pen tests could be done by any random person, so it makes sense that we should do the best we can to beef up our security. By pen testing our own sites, we can find vulnerabilities before bad actors do.