---
id: ARCH-06-runtime-view
title: CRUD and command call paths
summary: "Traces CRUD writes and non-CRUD commands through app-layer-base and shows when the transaction owner dispatches a deferred event."
status: active
---

# [ARCH-06-runtime-view] CRUD and command call paths

A CRUD use case opens a transaction by default. For a non-CRUD command, the application supplies the execution
scope. In both paths, a repository can finish its work while the transaction is still open.

![A router reaches the repository through a CRUD use case and service. A command handler reaches domain repositories through the caller’s context.](assets/backend-layers.svg)

## Where the transaction ends

**CRUD create.** The use case passes one session to the service. The service runs its hooks around the
repository call. The repository flushes the row so the hooks can work with the resulting model before commit.
If the use case receives an existing session, it returns control to the caller with the transaction still open.
See `CAP-LAYER-create-hooks` for hook order and failure handling.

**Non-CRUD command.** The application pairs a typed `Command` with a scope that yields its context.
In the path shown, the context uses `TransactionScope` to share a bundle of domain repositories.
`execute_command` checks the handler’s result before leaving the scope. The outer transaction factory
therefore sees a result type error in time to roll back.
See `CAP-LAYER-command-transactions` for scope participation and cleanup.

`ARCH-05-package-boundaries` identifies the owner for each entry point.

## When a create event can leave the transaction

Consider a use case that creates a book and then performs another write in the same `AsyncTransaction`.
The service calls `DomainEventHook.create_post` after the repository returns the book.
The hook captures the event payload and queues a callback on the session.
The second write can still fail.

```mermaid
sequenceDiagram
    participant U as Use case
    participant T as AsyncTransaction
    participant S as Session
    participant C as Create service
    participant H as DomainEventHook
    U->>T: Open transaction
    T-->>U: Session
    U->>C: Create book in this session
    C->>H: Call create_post with the new book
    H->>S: Queue Book.created callback
    H-->>C: Book
    C-->>U: Book
    U->>U: Perform second write
    alt Both writes succeed
        U->>T: Exit normally
        T->>S: Commit
        S-->>T: Commit succeeds
        T->>H: Run callback to publish Book.created
    else Second write raises
        U->>T: Exit with error
        T->>S: Roll back and discard callbacks
    end
    T->>S: Close
```

If commit itself fails, `AsyncTransaction` closes the session without dispatching callbacks.
If publication fails after commit, `run_after_commit` logs the error and continues with the remaining callbacks.
The book stays committed. The callback queue provides no retry.

The [event hook tests](../../packages/base/app-layer-base/tests/unit/base/services/test_event_hook.py) check
when publication starts. The [transaction tests](../../packages/base/app-layer-base/tests/integration/core/database/test_transaction.py)
exercise commit, rollback and dispatch with a joined session.
