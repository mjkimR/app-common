---
id: UC-search-current-items
title: Find current authorized items by similarity
summary: "A search application ranks candidates from one vector scope and returns only items accessible in the selected source snapshot."
area: search
primary_actor: Search application
supporting_actors:
  - Search runtime
  - Embedding provider
  - Qdrant
status: active
capabilities:
  - CAP-SEARCH-indexing
  - CAP-SEARCH-vectors
---

# [UC-search-current-items] Find current authorized items by similarity

## 1. Goal

When a reader searches a snapshot, the search application needs current, permitted results in indexed
rank order. It has authorized the pairing of vector and source scopes.

## 2. Main success scenario

1. The search application submits the reader's query and filters (`CAP-SEARCH-indexing`).
2. The engine checks vector scope readiness (`CAP-SEARCH-indexing`).
3. The provider embeds the query (`CAP-SEARCH-indexing`).
4. Qdrant ranks candidates in that scope (`CAP-SEARCH-vectors`).
5. The runtime loads current items the reader can access (`CAP-SEARCH-indexing`).
6. The engine filters and groups them in rank order (`CAP-SEARCH-indexing`).
7. The application receives current content with indexed scores (`CAP-SEARCH-indexing`).

```mermaid
sequenceDiagram
    participant A as Search application
    participant E as Engine
    participant P as Embedding provider
    participant Q as Qdrant
    participant R as Search runtime
    A->>E: 1. Request matches
    E->>E: 2. Check readiness
    E->>P: 3. Embed query
    loop Until full, out of candidates or at budget
        E->>Q: 4. Rank scoped candidates
        E->>R: 5. Load permitted items
        E->>E: 6. Filter and group
    end
    E-->>A: 7. Current results
```

## 3. Extensions and acceptance criteria

| Covers | Given | When | Then |
| --- | --- | --- | --- |
| Main | Of four indexed notes, one was deleted, one restricted, one reclassified and one edited | Search for notes | Only the edited note appears with current text |
| 1a | Both grouping options | Submit query | `SEARCH_INPUT_INVALID` before lookup |
| 2a | Only B has synchronized | Search A | Empty, unready result without inference |
| 2b | Different vector name | Validate collection | `CollectionMismatchError` |
| 3a, 5a | Nonfinite query vector or unrequested hydrated identity | Engine validates provider or source output | `SEARCH_SOURCE_INVALID` with no results |
| 4a | Archived on main, active on branch | Search main vectors for active branch items | Branch text qualifies with the main score. Branch-only items lack candidates. |
| 6a | First candidate inaccessible | Another page fits the budget | Resume at step 4 to fill the result |
| 6b | Both candidates denied, budget two | Request three items | Ready, zero returned, `candidate_limit_reached=True` |

## 4. Postconditions

Results contain at most the requested number of authorized matches. Provider, runtime and storage
exceptions propagate. Search never publishes points or advances sync state.
