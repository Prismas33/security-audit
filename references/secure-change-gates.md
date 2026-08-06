# Secure Change Gates

Use this reference whenever a security finding changes an authentication, browser, API, proxy, or deployment contract.

## Change Record

```markdown
## Security Change Record

Risk: CRITICAL/HIGH/MEDIUM/LOW
Root cause:
Affected layers: browser | frontend | API | proxy/CDN | native/APK | database
Compatibility decision:
Rollback:

### Pre-deploy proof
- [ ] Focused build/test:
- [ ] Static sensitive-data scan:
- [ ] CORS/preflight check:
- [ ] Native/APK compatibility decision:

### Post-deploy proof
- [ ] API health:
- [ ] Browser login:
- [ ] URL/storage/console inspection:
- [ ] Logout/session expiry:
- [ ] Native/APK smoke test:
```

## Auth Migration Matrix

| Scenario | Required proof |
|---|---|
| Browser login | `Set-Cookie` has `HttpOnly`, `Secure` in production, and deliberate `SameSite`; no JWT is persisted in browser storage. |
| Browser request | Fetch includes credentials and preflight returns exact `Access-Control-Allow-Origin` plus `Access-Control-Allow-Credentials: true`. |
| Logout | Cookie is cleared with matching path/domain/SameSite attributes and protected API requests return 401 afterward. |
| API errors | Logs contain sanitized error metadata, never raw request/auth/cookie/token/provider data. |
| Native APK | Existing Bearer flow remains functional or a versioned replacement and rollout plan exists. |
| Frontend release | Backend supports the new contract before the browser bundle reaches production. |

## Stop Conditions

Stop deployment and repair or roll back when any condition is true:

- Login depends on an API CORS header that is not already live.
- The frontend/API origins are unknown or a wildcard origin is being combined with credentials.
- A JWT/password/token still appears in a URL, browser storage, console, or generated log.
- A fix removes Bearer auth without an explicit APK/native compatibility decision.
- There is no command or version to roll back a production auth change.