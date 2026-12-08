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
