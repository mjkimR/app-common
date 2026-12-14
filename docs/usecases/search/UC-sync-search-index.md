---
id: UC-sync-search-index
title: Synchronize one search scope
summary: "An indexing application reconciles a complete source snapshot with its vector collection and records a successful generation for one scope."
area: search
primary_actor: Indexing application
supporting_actors:
  - Search runtime
  - Embedding provider
  - Qdrant
status: active
capabilities:
  - CAP-SEARCH-indexing
  - CAP-SEARCH-vectors
---

# [UC-sync-search-index] Synchronize one search scope

## 1. Goal

After source changes, the indexing application requests an explicit sync to make one scope searchable.
Writers for the same index, scope and profile share a lock.

## 2. Main success scenario

1. The indexing application selects a scope (`CAP-SEARCH-indexing`).
2. The runtime locks the key and supplies a complete snapshot (`CAP-SEARCH-indexing`).
3. The engine checks Qdrant's scoped inventory (`CAP-SEARCH-vectors`).
4. The provider embeds new or changed text (`CAP-SEARCH-indexing`).
5. The engine updates points before pruning stale ones (`CAP-SEARCH-vectors`, `CAP-SEARCH-indexing`).
6. The engine publishes the scope marker (`CAP-SEARCH-indexing`).
7. The runtime records its generation under the lock (`CAP-SEARCH-indexing`).
8. The application receives the counts (`CAP-SEARCH-indexing`).

```mermaid
sequenceDiagram
    participant A as Indexing application
    participant E as Engine
    participant R as Search runtime
    participant P as Embedding provider
    participant Q as Qdrant
    A->>E: 1. Sync scope
    E->>R: 2. Lock and read snapshot
    E->>Q: 3. Read inventory
    E->>P: 4. Embed changes
    E->>Q: 5. Update then prune
    E->>Q: 6. Publish marker
    E->>R: 7. Record success
    E-->>A: 8. Return counts
```

## 3. Extensions and acceptance criteria

| Covers | Given | When | Then |
| --- | --- | --- | --- |
| Main | Three items | Text changes on one and filters alone on another | One embedding, one refresh, one skip |
| 1a | Blank scope | Sync starts | `SEARCH_INPUT_INVALID` |
| 2a | A previously indexed item | Enumeration raises midway | Source error propagates without pruning |
| 2b, 4a | Duplicate identity or malformed embedding | Validation fails | `SEARCH_SOURCE_INVALID` before point changes |
| 3a | Incompatible collection | Inventory check runs | `CollectionMismatchError` |
| 3b | A and B each hold one item | A supplies a complete empty snapshot | Skip inference. Delete only A's item. A is ready. |
| 4b | All writes and state recording succeed | Caller cancels during inference | Caller receives cancellation after publication. The retry skips published items. |
| 5a | Two of five new items written before failure, one obsolete item | Retry the full snapshot | Two skips, three embeddings, one deletion |
| 6a | Point updates succeeded | Marker write raises | Storage error propagates. No success recorded. |
| 7a | Marker advanced | State recording fails | Scope is unready until successful reconciliation |

## 4. Postconditions

Success leaves the scoped snapshot published with matching generations. The engine requests success recording
only after publication. A failed sync can leave points visible to the next attempt.
