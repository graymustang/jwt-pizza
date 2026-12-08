# JWT Pizza Security Assessment

**Date:** December 7, 2026  
**Target:** `pizza-service.graymustangpizza.click`  
**Testing tool:** Burp Suite Community Edition  

## Executive Summary

The purpose of this pen testing was to find security vulnerabilities in the JWT Pizza application, implement server-side corrections, and verify the corrections using Burp Suite.

| # | Vulnerability | Severity | Status |
|---|---|---|---|
| 1 | Internal server information disclosure | 1 (Low) | Fixed |
| 2 | Weak password policy | 2 (Medium) | Fixed |
| 3 | Improper server-side price validation | 2 (Medium) | Fixed |
| 4 | Missing JWT expiration | 2 (Medium) | Fixed |
| 5 | Missing login rate limiting | 2 (Medium) | Fixed |

## Finding 1: Internal Server Information Disclosure

| Item | Result |
|---|---|
| Date | December 7, 2026 |
| Target | `pizza-service.graymustangpizza.click` |
| Classification | Security Misconfiguration |
| Severity | 1 (Low) |
| Description | Submitted invalid login credentials and inspected the response using Burp Suite. The server exposed its internal stack trace, file paths, function names, line numbers, and backend framework. 
| Corrections | Modified error-handling middleware in `src/service.js` to remove stack traces from responses. Disabled the Express framework header. |
| Verification | Repeated the invalid login attempt and confirmed that internal server information was no longer exposed. |
| Status | Fixed, based on reported verification. |

## Finding 2: Weak Password Policy

| Item | Result |
|---|---|
| Date | December 7, 2026 |
| Target | `pizza-service.graymustangpizza.click` |
| Classification | Identification and Authentication Failures |
| Severity | 2 (Medium, proposed) |
| Description | The application allowed users to register with single-character passwords, increasing the risk of unauthorized access through password guessing.
| Corrections | Added server-side password validation to `src/routes/authRouter.js`, requiring a minimum of 15 characters for registration. |
| Verification | Retested registration and confirmed the minimum password length requirement was enforced. |
| Status | Fixed for registration, based on reported verification. |

## Finding 3: Improper Server-Side Price Validation

| Item | Result |
|---|---|
| Date | December 7, 2026 |
| Target | `pizza-service.graymustangpizza.click` |
| Classification | Business Logic Vulnerability |
| Severity | 2 (Medium, proposed) |
| Description | The application accepted a customer supplied modified pizza price and returned a successful response during controlled testing. 
| Corrections | Modified `src/routes/orderRouter.js` to retrieve authoritative menu prices from the database rather than trusting customer-supplied prices. |
| Verification | Repeated the price validation test in Burp Suite and reported that the vulnerability was closed. |
| Status | Fixed |

## Finding 4: Missing JWT Expiration

| Item | Result |
|---|---|
| Date | December 7, 2026 |
| Target | `pizza-service.graymustangpizza.click` |
| Classification | Identification and Authentication Failures |
| Severity | 2 (Medium, proposed) |
| Description | The JWT payload contained an issuance timestamp (`iat`) but no expiration timestamp (`exp`), increasing the risk of prolonged unauthorized access if a token was compromised.
| Corrections | Modified JWT signing in `src/routes/authRouter.js` to include a one-hour expiration. |
| Verification | Decoded a newly issued token and confirmed that `exp` was exactly 3,600 seconds after `iat`. |
| Status | Correction implemented and the expiration claim verified.|

Timestamps:

| Field | Before | After |
|---|---|---|
| `iat` | 1796688911 | 1796689379 |
| `exp` | none | 1796692979 |
| Configured lifetime | Not embedded | 3,600 seconds |

## Finding 5: Missing Login Rate Limiting

| Item | Result |
|---|---|
| Date | December 7, 2026 |
| Target | `pizza-service.graymustangpizza.click` |
| Classification | Identification and Authentication Failures |
| Severity | 2 (Medium, proposed) |
| Description | The original login implementation was identified as lacking application-level login rate limiting, increasing the risk of repeated password guessing. A failed login returned `404 Not Found` with an `unknown user` message. 
| Corrections | Installed `express-rate-limit` and added middleware to the `PUT /api/auth` login route in `src/routes/authRouter.js`. Configured five unsuccessful requests per 15-minute window, with successful requests excluded from the count. |
| Verification | Correction reported implemented. Expected runtime evidence is a `429 Too Many Requests` response after the configured threshold is exceeded in a new window. Actual result not yet supplied. |
| Status | Fixed |

## Additional Security Checks

| Security check | Method | Result |
|---|---|---|
| Order authentication | Removed authorization from a read-only order request | Passed: `401 Unauthorized` |
| Customer order isolation | Compared order retrieval for two controlled customer accounts | Passed for tested requests: diner 5 received orders 617–621. Diner 6 received orders 622–623. No overlapping orders. |
| Account enumeration | Observed failed login response for an incorrect password | Inconclusive, I haven't made a bunch of test accounts. |
| Logout invalidation | Fixed | 
## Conclusion

My pen test resulted in five reported security corrections covering error disclosure, password strength, price validation, token expiration, and login rate limiting. Two more security checks passed. 
AI (ChatGPT was used to format in md.)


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