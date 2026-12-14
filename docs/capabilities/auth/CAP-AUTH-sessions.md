---
id: CAP-AUTH-sessions
title: User sessions and machine principals
summary: "Defines which user credentials can grant or renew access in app-prebuilt-auth and which API keys can identify a machine."
area: auth
status: active
usecases:
  - UC-restore-browser-session
entrypoints:
  - packages/prebuilt/app-prebuilt-auth/src/app_prebuilt_auth/user/api/v1/login.py
  - packages/prebuilt/app-prebuilt-auth/src/app_prebuilt_auth/user/deps.py
  - packages/prebuilt/app-prebuilt-auth/src/app_prebuilt_auth/user/services.py
  - packages/prebuilt/app-prebuilt-auth/src/app_prebuilt_auth/user/access_service.py
  - packages/prebuilt/app-prebuilt-auth/src/app_prebuilt_auth/browser/api.py
  - packages/prebuilt/app-prebuilt-auth/src/app_prebuilt_auth/browser/services.py
  - packages/prebuilt/app-prebuilt-auth/src/app_prebuilt_auth/browser/repos.py
  - packages/prebuilt/app-prebuilt-auth/src/app_prebuilt_auth/api_key/deps.py
  - packages/prebuilt/app-prebuilt-auth/src/app_prebuilt_auth/api_key/services.py
---

# [CAP-AUTH-sessions] User sessions and machine principals

## 1. Summary

Bearer access requires an active, approved account and a matching `auth_version`. Renewal also checks
the password fingerprint. Machine keys identify machines independently of user sessions.

## 2. Scope and boundary

The host assigns machine scopes and authorizes operations. HTTP errors assume `set_exception_handler(app)`
from `app-layer-base` or equivalent host handlers. `install_auth` mounts routes without installing handlers.

## 3. Business rules

1. **Bearer access**: WHEN resolving an access token, `get_current_user` MUST reject inactive or unapproved accounts and mismatched token `ver` values.
2. **Access changes**: WHEN an administrator changes access, `AccessService.change` MUST increment `auth_version` to invalidate earlier sessions.
3. **Token renewal**: IF the caller submits an access token or an invalid refresh token, the account is ineligible, `ver` differs from `auth_version` or the password fingerprint differs, THEN the exchange MUST return `401 INVALID_CREDENTIALS`.
4. **Browser request**: IF `X-Browser-Session: 1` is absent or `Origin` matches neither the base URL without its trailing slash nor an allowed origin, THEN browser login, refresh and logout MUST return `403` before mutation.
5. **Live session**: IF no session matches the cookie or `expires_at` is at or before the current time, THEN refresh MUST return `401 INVALID_CREDENTIALS`.
6. **Account eligibility**: IF the user is missing, inactive or unapproved, or the version or password fingerprint differs, THEN browser refresh MUST return `401 INVALID_CREDENTIALS`.
7. **Cookie renewal**: WHEN refresh succeeds, the browser API MUST extend the same cookie and session by resetting their lifetime to `REFRESH_TOKEN_EXPIRE_DAYS`.
8. **Logout**: WHEN logout succeeds, the session store MUST prevent renewal with copied cookies even after a concurrent refresh completes.
9. **Machine identity**: IF a key is missing, invalid, revoked, expired or has no active machine, THEN `get_machine_principal` MUST reject the request with `401 INVALID_API_KEY`.
10. **Management authority**: IF the root key is unset or unmatched, THEN the default `require_key_admin` MUST reject management requests with `401 INVALID_API_KEY`.
11. **Password lockout**: WHILE the shared per-process throttle locks out a caller, form and browser login MUST return `429 TOO_MANY_LOGIN_ATTEMPTS` before password verification.

Integration tests cover [bearer access](../../../packages/prebuilt/app-prebuilt-auth/tests/integration/user/test_auth_http.py),
[login and renewal](../../../packages/prebuilt/app-prebuilt-auth/tests/integration/user/test_login.py),
[access changes](../../../packages/prebuilt/app-prebuilt-auth/tests/integration/google/test_login.py),
[browser sessions](../../../packages/prebuilt/app-prebuilt-auth/tests/integration/browser/test_sessions.py)
and [machine keys](../../../packages/prebuilt/app-prebuilt-auth/tests/integration/api_key/test_api_keys.py).

## 4. Interfaces and data contracts

Paths use the default `/api/v1` prefix. Both refresh routes bypass the password throttle.

| Interface | Result |
| --- | --- |
| `POST /users/login/` (form) or `POST /users/login/refresh` (JSON `refresh_token`) | `access_token`, `token_type` (`bearer`), `expires_in` (seconds) and `refresh_token`. |
| `get_current_user` with bearer token | Detached user. A missing account raises `UserNotFoundException`. |
| `POST /auth/browser/login` (form) or `POST /auth/browser/refresh` (cookie, empty body) | Access fields without `refresh_token`, an `HttpOnly`, `SameSite=lax` cookie (default `app_refresh`) and `Cache-Control: no-store`. Login replaces the submitted session. |
| `POST /auth/browser/logout` | Clears the cookie and returns `204` even on repeat calls. |
| `X-API-Key` | `MachinePrincipal` with `machine_id`, `key_id`, `name` and current `scopes`. |
| `X-Root-API-Key` | Authorizes `/machines` management only. It grants no machine identity. |
