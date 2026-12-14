---
id: CAP-LAYER-create-hooks
title: Single-record create hooks
summary: "Defines how a CRUD service applies ordered create hooks around one repository write and unwinds them on failure."
area: layer
status: active
usecases:
  - UC-create-with-hooks
entrypoints:
  - packages/base/app-layer-base/src/app_layer_base/base/services/base.py
  - packages/base/app-layer-base/src/app_layer_base/base/services/hooks.py
---

# [CAP-LAYER-create-hooks] Single-record create hooks

## 1. Scope and ownership

`BaseCreateServiceMixin.create` runs independent hooks around one repository write.
Bulk creation has separate hook methods. The session owner completes the transaction (`ARCH-05-package-boundaries`).

## 2. Business rules

1. **Hook configuration**: IF `context_model` omits a key in any installed hook's `required_context_keys`, THEN the service MUST raise `HookContextKeyMissingError` on first use before caller validation. [Test][tests]
2. **Caller context**: IF configuration passes but caller data fails validation, THEN the service MUST raise `ValueError` before hook entry or a write. [Test][tests]
3. **Enter contexts**: WHEN both checks pass, the service MUST enter create hooks in declaration order. [Test][tests]
4. **Prepare fields**: WHEN all contexts are open, the service MUST pass extra fields through the hooks in declaration order before writing. [Test][tests]
5. **Transform result**: WHEN the repository returns a model, the service MUST run post hooks in reverse order. [Test][tests]
6. **Failed write**: IF the repository raises, THEN the service MUST skip post hooks. [Test][tests]
7. **Exit contexts**: WHEN creation succeeds or fails, the service MUST unwind entered contexts in reverse order. [Test][tests]

## 3. Interfaces

`create(session, obj_data, context=None, **update_fields)` returns the final model.
Each `create_prepare_fields` can overwrite earlier values. Each `create_post` can replace its predecessor's result.

Both `Required` and `NotRequired` declare a hook key. Only `Required` obliges the caller to provide it.
`HookContextKeyMissingError` is a `TypeError` with code `HOOK_CONTEXT_KEY_MISSING`.

[tests]: ../../../packages/base/app-layer-base/tests/unit/base/services/test_base.py
