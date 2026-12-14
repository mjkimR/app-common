---
id: CAP-LAYER-command-transactions
title: Command execution and transaction ownership
summary: "Defines when app-layer-base checks command inputs and results, how nested operations share a transaction, and which failures reach the caller."
area: layer
status: active
usecases:
  - UC-compose-a-command
entrypoints:
  - packages/base/app-layer-base/src/app_layer_base/application/commands.py
  - packages/base/app-layer-base/src/app_layer_base/application/transactions.py
---

# [CAP-LAYER-command-transactions] Command execution and transaction ownership

## 1. Scope and ownership

`execute_command` checks types and runs a non-CRUD handler in the caller's async scope.
The application chooses the outer write policy. Its transaction factory owns commit, rollback, close
and after-commit work. See `ARCH-06-runtime-view` for the call path.

## 2. Business rules

1. **Input check**: IF `isinstance(inp, command.inp)` fails, THEN the executor MUST raise `TypeError` before scope entry. [Test][tests]
2. **Handler invocation**: WHEN the scope yields `ctx`, the executor MUST await `handler(ctx, inp)` once with the original input. [Test][tests]
3. **Output check**: IF `isinstance(result, command.out)` fails, THEN the executor MUST raise `TypeError` inside the scope. [Test][tests]
4. **Handler failure**: IF the scope passes through a handler exception, THEN the executor MUST propagate the same exception object. [Test][tests]
5. **Suppressed failure**: IF the scope suppresses a handler or output error, THEN the executor MUST raise `RuntimeError` after exit. [Test][tests]
6. **Exit failure**: IF scope exit fails after a valid result, THEN the executor MUST propagate the exit error. [Test][tests]
7. **Nested participation**: WHEN the owning task joins a compatible transaction, `TransactionScope` MUST reuse the resource without a savepoint. [Test][tests]
8. **Write policy**: IF a nested write requests an upgrade from `write=False`, THEN `TransactionScope` MUST raise `TransactionScopeError` before nested work. [Test][tests]
9. **Task ownership**: IF another task attempts to join or read `tx`, THEN `TransactionScope` MUST raise `TransactionScopeError`. [Test][tests]
10. **Caught failure**: IF the owner catches a nested error, THEN `TransactionScope` MUST leave completion to the owner without forcing rollback. [Test][tests]
11. **Scope reuse**: WHEN the outer transaction ends, even on failed entry, cancellation or failed commit, `TransactionScope` MUST clear ownership and resource state. [Test][tests]
12. **Exit callback**: WHEN the outer factory exits or fails, `TransactionScope` MUST call the configured `on_exit` once after clearing the resource. [Test][tests]

## 3. Interfaces

Import from `app_layer_base.application`.

- `Command(name, handler, inp, out)` is a frozen registration with concrete input and result classes.
- `execute_command(command, inp, *, scope)` returns the checked result without coercion after successful scope exit.
- `TransactionScope(factory, *, on_exit=None)` calls `factory(write=...)`. The synchronous reset must not raise.
- `transaction(write=False)` requests the default policy without guaranteeing read-only SQL.
  `in_tx` reports an active resource. Outside the active body, including during exit, `tx` raises `TransactionScopeError`.

[tests]: ../../../packages/base/app-layer-base/tests/unit/test_application.py
