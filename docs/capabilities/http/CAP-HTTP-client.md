---
id: CAP-HTTP-client
title: Shared HTTP client lifecycle
summary: "Defines when app-http-client creates, reuses and closes its separate asynchronous and synchronous clients."
area: http
status: active
usecases: []
entrypoints:
  - packages/adapters/app-http-client/src/app_http_client/instance.py
  - packages/adapters/app-http-client/src/app_http_client/lifespan.py
---

# [CAP-HTTP-client] Shared HTTP client lifecycle

## 1. Summary

Each process shares one asynchronous client and one synchronous client. Handlers can borrow either
before FastAPI startup. Normal shutdown also closes clients the application registered itself.

## 2. Scope and boundary

`app-http-client` owns registration and shutdown. `httpx2` owns the connection pools.
Closing a borrowed client breaks other callers. `RULE-app-shared-client-close` warns about direct closes.

## 3. Business rules

1. **Lazy creation**: IF a client is missing, THEN its getter MUST create one.
   `packages/adapters/app-http-client/tests/unit/test_instance.py`
2. **Reuse**: WHILE a client is registered, getters and setup for that kind MUST reuse it.
   `packages/adapters/app-http-client/tests/unit/test_instance.py`
3. **Duplicate registration**: IF a setter finds a client of the same kind already registered, THEN the adapter MUST reject the registration with `RuntimeError`.
   `packages/adapters/app-http-client/tests/unit/test_instance.py`
4. **Startup**: WHEN startup succeeds, the lifespan MUST make both clients available before yielding.
   `packages/adapters/app-http-client/tests/unit/test_lifespan.py`
5. **Normal shutdown**: WHEN the lifespan body returns normally, the adapter MUST call the asynchronous close helper first.
   `packages/adapters/app-http-client/tests/unit/test_lifespan.py`
6. **Synchronous shutdown**: WHEN asynchronous close succeeds during shutdown, the adapter MUST call the synchronous close helper.
   `packages/adapters/app-http-client/tests/unit/test_lifespan.py`
7. **Release**: WHEN closing a client, the adapter MUST clear its registration before invoking close.
   `packages/adapters/app-http-client/tests/unit/test_instance.py`
8. **Repeated close**: IF no client of that kind is registered, THEN the close helper MUST return without error.
   `packages/adapters/app-http-client/tests/unit/test_instance.py`

## 4. Interfaces and data contracts

The package exports `get_http_client() -> httpx2.AsyncClient`, `get_http_sync_client() -> httpx2.Client`
and the async context manager `lifespan_http_client(app)`. Both getters are synchronous.

| Helpers in `app_http_client.instance` | Asynchronous client | Synchronous client |
| --- | --- | --- |
| Register | `set_http_client(client)` | `set_http_sync_client(client)` |
| Initialize | `await setup_http_client()` | `setup_http_sync_client()` |
| Close | `await close_http_client()` | `close_http_sync_client()` |

**Cleanup limitation.** Errors propagate to the caller. If setup fails or an exception escapes the
lifespan body, shutdown never runs and existing clients stay registered. If asynchronous close fails,
the synchronous client stays registered.
