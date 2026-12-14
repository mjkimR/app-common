---
id: UC-compose-a-command
title: Compose a command in one transaction
summary: "A calling application runs a command and a nested operation in one transaction while retaining control of completion."
area: layer
primary_actor: Calling application
supporting_actors:
  - Command handler
  - Transaction factory
status: active
capabilities:
  - CAP-LAYER-command-transactions
---

# [UC-compose-a-command] Compose a command in one transaction

## 1. Goal

The application wants a document rename and its audit entry to share one transaction.
It supplies a registered command and an execution scope with a non-raising reset callback.

## 2. Main success scenario

1. The application submits the rename request and its scope.
2. The executor checks the input (`CAP-LAYER-command-transactions#input-check`).
3. The application scope opens a write transaction (`CAP-LAYER-command-transactions#write-policy`).
4. The executor calls the handler (`CAP-LAYER-command-transactions#handler-invocation`).
5. The handler renames the document and delegates the audit to a nested operation on the same resource
   (`CAP-LAYER-command-transactions#nested-participation`).
6. The executor checks the result before exit (`CAP-LAYER-command-transactions#output-check`).
7. The factory completes the transaction before the scope resets (`CAP-LAYER-command-transactions#exit-callback`).
8. The application receives the result.

## 3. Extensions and acceptance criteria

Failures end the command. In 5b and 5c the owner can complete the audit in its own task and resume at step 6.

| Covers | Given | When | Then |
| --- | --- | --- | --- |
| Main | One write scope | Rename and audit succeed | The factory opens, commits and closes once before reset. |
| 2a | A typed request is expected | The caller passes a dictionary | `TypeError` precedes scope entry. |
| 3a, 5d, 7a | Cleanup propagates errors | Entry fails, the handler raises, the task is cancelled or commit fails | The caller receives the failure after one reset. |
| 5a | A non-write transaction | The audit requests a write | `TransactionScopeError` prevents audit entry. |
| 5b | An active transaction | Another task tries to join | That task receives `TransactionScopeError`. The owner retains its resource. |
| 5c | The owner catches a nested error | It completes the audit and exits normally | The factory can commit. No savepoint undoes nested work. |
| 6a | The factory rolls back on error | The handler returns the wrong type | The factory sees `TypeError` and rolls back. |
| 7b | A handler or output error | The supplied scope suppresses it | The caller receives `RuntimeError`. |

## 4. Postconditions

Success returns a checked result after outer scope exit. Failure returns no result.
The scope is reusable after exit. The factory determines which changes persist.
