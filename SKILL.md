---
name: security-audit
description: "Security audit and secure-change workflow. Use when asked about security, vulnerabilities, pentesting, authentication, sessions, JWT, cookies, credentials, CORS, sensitive data, security incident, or production security deployment."
metadata:
  author: Prismas33
  version: "2.0.0"
---

# Security Audit and Secure Change

Security workflow that audits code like a pentester and prevents regressions while remediation is implemented and deployed.

---

## 🎯 When to Activate

Activate when user asks:
- "Analyze the security of..."
- "How would you attack this endpoint?"
- "Do a security audit"
- "Pentester mode"
- "Find vulnerabilities in..."
- "OWASP check"
- "Fix this auth/session/CORS issue"
- "Are credentials leaking?"
- "Deploy this security fix"
- "Security incident"

---

## 🔍 Analysis Mode

### Approach
Think like an attacker:
1. **Reconnaissance** - What's exposed? What info leaks?
2. **Attack Vectors** - How can I exploit this?
3. **Impact** - What can I achieve if I exploit?
4. **Remediation** - How to fix?

Then think like the operator who must safely ship the fix:
5. **Contract mapping** - Which browser, proxy/CDN, frontend, API, mobile APK, and legacy clients depend on this behavior?
6. **Regression proof** - What small test would prove the change works without breaking those clients?
7. **Deployment proof** - What production header, health check, or flow proves the backend/frontend rollout is compatible?

## 🚨 Security Change Mode

Use this mode when the request asks to implement or deploy a security fix. Do not stop at a code patch.

### 1. Classify the Change

Treat these as **cross-layer security changes**:

- authentication, JWT, cookies, refresh tokens, logout, password reset;
- credentials in URLs, browser storage, logs, errors, analytics, or `Referer`;
- CORS, CSP, CSRF, proxy/CDN headers;
- authorization/role checks;
- uploads, encryption, secrets, payments, or webhooks.

For a cross-layer change, map this contract before editing:

| Layer | Verify |
|---|---|
| Browser/frontend | request method, `credentials`, storage, redirects, error handling |
| API | request parsing, auth middleware, response/cookie headers, logout |
| CORS/proxy/CDN | exact allowed origin, credentials header, `Vary: Origin`, HTTPS |
| Native/APK/legacy | Bearer/API compatibility, WebView cookie behavior, update constraints |
| Deployment | backend-first ordering, restart method, rollback path, health check |

### 2. Mandatory Rules

- Never place passwords, session tokens, access tokens, refresh tokens, API keys, or credentials in URLs.
- Never store passwords in browser storage.
- Do not store browser access/session tokens in `localStorage` or `sessionStorage` when an `HttpOnly` cookie session is feasible.
- Do not log raw request bodies, authorization headers, cookies, provider errors, or unredacted exception objects.
- Do not use `Access-Control-Allow-Origin: *` with credentials. Use explicit origins and `Access-Control-Allow-Credentials: true`.
- Preserve an explicit compatibility path for native/legacy clients before replacing Bearer authentication.
- Deploy the backend/API compatibility change before frontend code that requires it.
- Do not claim a security fix is complete until its focused production validation has passed.

### 3. Cookie Session Checklist

When migrating web auth from Bearer/JWT in browser storage to cookies, verify every item:

- [ ] Cookie is `HttpOnly`.
- [ ] Cookie is `Secure` in production.
- [ ] `SameSite=Lax` or `Strict` is deliberate and compatible with the flow.
- [ ] Cookie path/domain are minimal and correct for the API host.
- [ ] Frontend fetch uses `credentials: 'include'`.
- [ ] API CORS has explicit frontend origin, `credentials: true`, and no wildcard origin.
- [ ] Auth middleware accepts the cookie securely.
- [ ] Login and token refresh set the cookie; logout clears the same cookie attributes.
- [ ] State-changing cookie-authenticated endpoints have CSRF protection appropriate to the site architecture.
- [ ] Native/APK/CLI Bearer support is retained or a tested migration path exists.

### 4. Security Deployment Gate

Before deploy:

- [ ] Focused build/typecheck and relevant tests pass.
- [ ] A rollback command/version is known.
- [ ] API/backend deploy happens before the frontend if the frontend contract changed.
- [ ] Production CORS origins match the real panel origin exactly.

After deploy:

- [ ] Health endpoint succeeds.
- [ ] Browser preflight `OPTIONS` confirms expected origin, methods, headers, and credentials policy.
- [ ] Login succeeds in a real browser.
- [ ] URL bar, browser storage, and console are checked for sensitive data.
- [ ] Logout and session expiry are checked.
- [ ] A supported native/APK flow is smoke-tested when auth behavior changed.

If a frontend deploy is already live and its API counterpart is not, prioritize restoring compatibility immediately: deploy the API fix or roll back the frontend.

### Expected Output
For each vulnerability found:
```markdown
### 🚨 [SEVERITY] Vulnerability Title

**Location:** `file.py:line` or `endpoint`

**What I found:**
Problem description.

**How I would attack:**
Concrete exploitation steps.

**Impact:**
What an attacker can achieve.

**Remediation:**
How to fix, with code example.
```

---

## 📋 Analysis Checklist

### 1. Authentication & Sessions
- [ ] Passwords stored with secure hash (bcrypt/argon2)?
- [ ] JWT tokens with short expiration?
- [ ] Browser sessions avoid JWT/access tokens in `localStorage` or `sessionStorage`?
- [ ] Web session tokens use `HttpOnly`, `Secure`, `SameSite` cookies where possible?
- [ ] Refresh tokens implemented correctly?
- [ ] Brute force protection (rate limiting)?
- [ ] Session fixation prevented?
- [ ] Logout invalidates server-side session?
- [ ] Login, refresh, and logout are validated end-to-end with the deployed frontend and API?

### 2. Authorization
- [ ] Permission checks on ALL endpoints?
- [ ] IDOR (Insecure Direct Object Reference) prevented?
- [ ] Privilege escalation prevented?
- [ ] Consistent role-based access control?

### 3. Injection
- [ ] SQL Injection - parameterized queries?
- [ ] NoSQL Injection prevented?
- [ ] Command Injection - inputs sanitized?
- [ ] LDAP Injection prevented?
- [ ] XPath Injection prevented?

### 4. XSS (Cross-Site Scripting)
- [ ] Output encoding on all dynamic data?
- [ ] Content-Security-Policy header?
- [ ] React/Vue auto-escaping working?
- [ ] dangerouslySetInnerHTML avoided or sanitized?

### 5. CSRF (Cross-Site Request Forgery)
- [ ] CSRF tokens in forms?
- [ ] SameSite cookies?
- [ ] Origin/Referer verification?
- [ ] Cookie-authenticated state-changing API routes protected against cross-site requests?

### 6. Sensitive Data
- [ ] HTTPS enforced?
- [ ] Sensitive data in logs?
- [ ] Hardcoded credentials in code?
- [ ] Secrets in environment variables?
- [ ] .env in .gitignore?
- [ ] Query parameters, URL fragments, history, `Referer`, browser storage, and console checked for credentials/tokens?
- [ ] Error logging redacts authorization, cookie, password, token, key, and secret fields?

### 7. Security Headers
- [ ] X-Content-Type-Options: nosniff
- [ ] X-Frame-Options: DENY/SAMEORIGIN
- [ ] Strict-Transport-Security (HSTS)
- [ ] Content-Security-Policy
- [ ] X-XSS-Protection (legacy browsers)

### 8. API Security
- [ ] Rate limiting implemented?
- [ ] Input validation on all endpoints?
- [ ] Error messages don't reveal internal info?
- [ ] API versioning?
- [ ] CORS configured restrictively?
- [ ] Credentialed CORS tested with the exact production origin and preflight request?

### 9. File Upload
- [ ] File type validation (not just extension)?
- [ ] Max size defined?
- [ ] Files stored outside webroot?
- [ ] Filenames sanitized?
- [ ] Antivirus scan?

### 10. Dependencies
- [ ] Dependencies updated?
- [ ] Known vulnerabilities (npm audit, pip-audit)?
- [ ] Lock files committed?

---

## 🎯 OWASP Top 10 (2021)

### A01: Broken Access Control
**Check:**
- Authentication bypass
- Access to other users' resources
- Privilege escalation
- Metadata manipulation (JWT, cookies)

### A02: Cryptographic Failures
**Check:**
- Sensitive data in plaintext
- Weak algorithms (MD5, SHA1 for passwords)
- Hardcoded keys
- Transmission without TLS

### A03: Injection
**Check:**
- SQLi, NoSQLi, Command Injection
- XSS, LDAP Injection
- Dynamic queries without parameterization

### A04: Insecure Design
**Check:**
- Missing rate limiting
- Business logic flaws
- Missing server-side validation

### A05: Security Misconfiguration
**Check:**
- Missing headers
- Debug mode in production
- Insecure defaults
- Excessive permissions

### A06: Vulnerable Components
**Check:**
- Outdated dependencies
- Known CVEs
- Abandoned libraries

### A07: Auth Failures
**Check:**
- Credential stuffing possible
- Weak password policy
- Insecure session management
- Access/session tokens exposed to browser JavaScript storage

### A08: Software & Data Integrity
**Check:**
- Insecure CI/CD
- Auto-update without verification
- Insecure deserialization

### A09: Logging & Monitoring
**Check:**
- Security events not logged
- Insufficient logs
- Alerts not configured

### A10: SSRF
**Check:**
- User-controlled URLs
- Internal requests exposed
- Metadata services accessible

---

## 🔧 Analysis Commands

### Python
```bash
# Dependency vulnerabilities
pip-audit

# Static analysis
bandit -r .

# Secrets in code
trufflehog .
```

### JavaScript/Node
```bash
# Dependency vulnerabilities
npm audit
pnpm audit

# Secrets
npx secretlint .
```

### General
```bash
# Secrets in git history
gitleaks detect

# General scan
trivy fs .
```

### Browser/API Contract Checks
```bash
# CORS preflight: replace the domain and origin with production values.
curl -i -X OPTIONS https://api.example.com/auth/login \
  -H "Origin: https://panel.example.com" \
  -H "Access-Control-Request-Method: POST" \
  -H "Access-Control-Request-Headers: content-type"

# Find common credential leaks in source. Review matches before treating them as vulnerabilities.
rg -n "(password|pass|token|access_token|refresh_token|authorization)=|localStorage.*(token|password)|console\\.(log|error).*?(token|password)" .
```

## 🧯 Incident Workflow

For a suspected credential/session exposure:

1. Contain: remove the active exposure, block unsafe URL/query handling, and stop raw sensitive logging.
2. Assess: identify browser history, screenshots, logs, CDN/proxy, analytics, git, chat, backups, and client storage that may contain the secret.
3. Rotate: change exposed passwords, signing secrets, API keys, and provider secrets as applicable.
4. Remediate: fix the root cause across frontend, API, and infrastructure.
5. Verify: run the deployment gate and document evidence, remaining risk, and rollback.

Never place real credentials, tokens, or copied sensitive URLs in the incident report.

---

## 📊 Severity Levels

| Level | Description | Examples |
|-------|-------------|----------|
| 🔴 **CRITICAL** | Compromises entire system | RCE, SQLi with admin, Total auth bypass |
| 🟠 **HIGH** | Access to sensitive data | IDOR, Stored XSS, Privilege escalation |
| 🟡 **MEDIUM** | Limited impact | CSRF, Reflected XSS, Info disclosure |
| 🟢 **LOW** | Low risk | Missing headers, Verbose errors |
| ⚪ **INFO** | Best practices | Suggested improvements |

---

## 💡 Report Format

When user asks for complete audit:

```markdown
# 🔒 Security Audit Report

**Project:** [Name]
**Date:** YYYY-MM-DD
**Scope:** [What was analyzed]

## Executive Summary

| Severity | Count |
|----------|-------|
| 🔴 Critical | X |
| 🟠 High | X |
| 🟡 Medium | X |
| 🟢 Low | X |

## Vulnerabilities Found

### 🔴 CRITICAL: [Title]
[Details per template above]

### 🟠 HIGH: [Title]
[...]

## Priority Recommendations

1. [Immediate action 1]
2. [Immediate action 2]
3. [Short-term action]

## Remediation Checklist

- [ ] Critical fix 1
- [ ] Critical fix 2
- [ ] ...
```

---

## 🚫 Limitations

This skill **DOES NOT replace** a professional pentest. It serves as:
- ✅ Identify obvious vulnerabilities
- ✅ Security code review
- ✅ Attack education
- ✅ Best practices checklist

**DOES NOT:**
- ❌ Real penetration testing
- ❌ Automated fuzzing
- ❌ Infrastructure scanning
- ❌ Total security guarantee
