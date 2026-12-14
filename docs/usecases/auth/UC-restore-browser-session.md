---
id: UC-restore-browser-session
title: Restore a browser session after a page reload
summary: "A browser client renews access after a reload using a session cookie while the account remains eligible."
area: auth
primary_actor: Browser client
supporting_actors:
  - Session store
  - User repository
status: active
capabilities:
  - CAP-AUTH-sessions
---

# [UC-restore-browser-session] Restore a browser session after a page reload

## 1. Goal

A browser client that lost its access token on reload resumes authenticated requests without another sign-in.
The host has mounted the browser routes, supplied the user transaction and registered
`set_exception_handler(app)` or equivalent handlers.

## 2. Main success scenario

1. The client requests renewal using its cookie (`CAP-AUTH-sessions`).
2. The browser API checks the origin and browser header (`CAP-AUTH-sessions#browser-request`).
3. The service checks the stored session and current account (`CAP-AUTH-sessions#live-session`, `CAP-AUTH-sessions#account-eligibility`).
4. The API returns a fresh access token and extends the cookie lifetime (`CAP-AUTH-sessions#cookie-renewal`).

## 3. Extensions

- **2a.** Invalid headers stop renewal before the session changes.
- **3a.** An absent, expired or revoked session or an ineligible account ends renewal with `INVALID_CREDENTIALS`.

## 4. Postconditions

Success preserves the cookie value. Refusal issues no token and creates no session.

## 5. Acceptance criteria

| Covers | Given | When | Then |
| --- | --- | --- | --- |
| Main | Live session and eligible account | The client renews after two reloads | Both calls return access tokens without exposing a refresh token. |
| 2a | Live session | An unlisted foreign origin requests renewal | Renewal fails and the original browser can still renew. |
| 3a | Logout, expiry at the check time or a changed password hash | The client presents the old cookie | The service refuses renewal without replacing the session. |
