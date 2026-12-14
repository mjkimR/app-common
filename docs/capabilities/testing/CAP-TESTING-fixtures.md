---
id: CAP-TESTING-fixtures
title: Database isolation and FastAPI test clients
summary: "Defines which writes survive a test transaction and how the two app-testing-base pytest plugins handle FastAPI dependencies and lifespan."
area: testing
status: active
usecases: []
entrypoints:
  - packages/base/app-testing-base/src/app_testing_base/plugin.py
  - packages/base/app-testing-base/src/app_testing_base/db/fixtures.py
  - packages/base/app-testing-base/src/app_testing_base/db/cleanup.py
  - packages/base/app-testing-base/src/app_testing_base/client/fixtures.py
  - packages/base/app-testing-base/src/app_testing_base/http_plugin.py
---

# [CAP-TESTING-fixtures] Database isolation and FastAPI test clients

## 1. Summary

On PostgreSQL, a default `session` commit releases a savepoint. Use `@pytest.mark.real_commit`
when a worker on another connection needs to read the row. Use a disposable database because
real commits and SQLite tests require table cleanup.

## 2. Scope and boundary

`app-testing-base` supplies pytest sessions and in-process FastAPI clients. The application owns
model registration and lifespan resources. The [verification guide](../../development/verification.md)
lists the checks that exercise PostgreSQL row locking.

## 3. Business rules

1. **Backend selection**: WHEN a test requests the default database URL, the plugin MUST supply in-memory SQLite.
2. **Unknown backend**: IF the requested backend is unsupported, THEN the `db_url` fixture MUST raise `ValueError`.
3. **PostgreSQL rollback**: WHERE a PostgreSQL test uses `session` without `real_commit`, the fixture MUST roll back
   its outer transaction at teardown, including writes committed through that session.
   `packages/base/app-testing-base/tests/integration/test_db_fixtures.py`
4. **Worker visibility**: WHERE a PostgreSQL test marks `real_commit`, the `session` fixture MUST allow committed
   writes to become visible to independent connections.
   `packages/prebuilt/app-prebuilt-outbox/tests/integration/test_skip_locked.py`
5. **Table cleanup**: WHEN a SQLite or `real_commit` session ends, the fixture MUST empty existing tables
   registered in `Base.metadata` (public schema on PostgreSQL).
   `packages/base/app-testing-base/tests/integration/test_db_fixtures.py`
6. **Teardown error**: IF rollback or table cleanup fails, THEN `session` MUST report a `RuntimeError`.
7. **Shared request session**: WHILE the asynchronous `client` is active, the plugin MUST override
   `app_layer_base.core.database.deps.get_session` with the test session.
8. **Override removal**: WHEN `client` teardown completes normally, the plugin MUST remove the `get_session` key even if it previously had an override.
9. **HTTP lifespan**: WHEN a test uses `http_client`, the HTTP-only plugin MUST run the supplied app's lifespan
   around the test. `packages/base/app-testing-base/tests/integration/test_http_plugin.py`
10. **HTTP dependencies**: WHERE the HTTP-only plugin supplies the client, it MUST leave the application's
    dependency overrides unchanged. `packages/base/app-testing-base/tests/integration/test_http_plugin.py`
11. **Missing application**: IF the HTTP-only test requests `http_client` without supplying `app`, THEN fixture
    setup MUST raise `NotImplementedError`. `packages/base/app-testing-base/tests/integration/test_http_plugin.py`

## 4. Interfaces and data contracts

`app_testing_base.plugin` accepts `--db-type sqlite` (default) or `--db-type postgres` (aliases
`postgresql` and `pg`). Testcontainers uses `POSTGRES_VERSION` (default `16`). Import models before
`setup_database` creates tables from `Base.metadata`.

On PostgreSQL, the default `session` and the patched engine module's `get_session_maker()` share a
connection. The separate `session_maker` fixture stays bound to the engine. A successful rollback
isolates the next test only from writes on the shared connection. With `real_commit`, teardown runs
`TRUNCATE … RESTART IDENTITY CASCADE`. SQLite uses `DELETE`.

| FastAPI fixture | Application contract |
| --- | --- |
| `app_testing_base.plugin` → `client` | Async `AsyncClientWithJson` over ASGI. Supply `app` or expose `app` or `create_app()` in `app.main` or `main`. |
| `app_testing_base.http_plugin` → `http_client` | Synchronous `TestClient` with a supplied `app` fixture. Requests no database session. |

Both plugins accept `client_headers` (default `{}`).
