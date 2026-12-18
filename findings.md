# Findings and Risk Hypotheses

## 1. Search HTML reflection
Evidence: evidence/10-search-html-escaping.txt

The search input containing <b>test</b> appeared unescaped in the HTML response and rendered as bold in the browser.

Risk hypothesis: Possible reflected XSS.
Status: Suspected only. JavaScript execution was not demonstrated.
Recommendation: Apply context-aware output encoding.

## 2. Login error messages
Evidence: evidence/11-login-baseline.txt

The login response revealed "No account with that email."

Risk hypothesis: Possible account enumeration.
Status: Potential risk, not confirmed.
Recommendation: Use generic login failure messages.

## 3. CORS configuration
Evidence: evidence/07-security-headers.txt

Wildcard allowed origin and credentials headers were observed together.

Status: Configuration concern, not a confirmed vulnerability. Browsers reject wildcard origins for credentialed CORS responses.
Recommendation: Configure trusted origins explicitly.

## 4. Missing security headers
Evidence: evidence/07-security-headers.txt

CSP, X-Frame-Options, X-Content-Type-Options and HSTS were not observed.
Status: Informational observation.
Recommendation: Review suitable security headers.

## 5. Invalid file request
Evidence: evidence/12-file-invalid-name.txt

An unknown filename returned 404 Not Found.
Status: Expected error handling. No vulnerability demonstrated.
Recommendation: Validate filenames against an allowlist.

## 6. Technology disclosure
Evidence: evidence/02-http-headers.txt

The X-Powered-By header identifies Express.
Status: Informational observation.
Recommendation: Consider disabling unnecessary technology disclosure.

## Conclusion
Reconnaissance identified the service, routes, inputs and potential security review areas. No exploitable vulnerability was confirmed.
