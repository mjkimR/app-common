---
id: CAP-SEARCH-indexing
title: Scoped indexing and search over current source items
summary: "Defines how app-prebuilt-search reconciles complete snapshots with caller-supplied embeddings and returns ranked items from an authorized source."
area: search
status: active
usecases:
  - UC-sync-search-index
  - UC-search-current-items
entrypoints:
  - packages/prebuilt/app-prebuilt-search/src/app_prebuilt_search/usecases.py
  - packages/prebuilt/app-prebuilt-search/src/app_prebuilt_search/contracts.py
  - packages/prebuilt/app-prebuilt-search/src/app_prebuilt_search/projection.py
  - packages/prebuilt/app-prebuilt-search/src/app_prebuilt_search/runtime.py
  - packages/prebuilt/app-prebuilt-search/src/app_prebuilt_search/filters.py
  - packages/prebuilt/app-prebuilt-search/src/app_prebuilt_search/schemas.py
---

# [CAP-SEARCH-indexing] Scoped indexing and search over current source items

## 1. Summary

`sync` publishes one scope and profile. `search` ranks indexed vectors but displays current authorized
content. An edited passage can retain its earlier score.

## 2. Scope and boundary

The application supplies an embedding provider and stable `(source_id, item_id)` pairs.
It authorizes whole-scope indexing separately from reader access. **Raise on partial enumeration.**
When iteration ends normally, sync treats the snapshot as complete. An empty snapshot deletes all
indexed items for that scope and profile.

`SearchService` owns SQLAlchemy transactions. With `SearchEngine`, the application's `SearchRuntime`
owns snapshots, locks, state and hydration. `CAP-SEARCH-vectors` owns vector storage.

## 3. Business rules

1. **Profile isolation**: WHEN embedding identity, dimension, recipe version or filter definitions change,
   the engine MUST use a separate collection.
   `packages/prebuilt/app-prebuilt-search/tests/integration/test_search.py`
2. **Snapshot lock**: The runtime MUST lock the index, scope and profile together from before enumeration
   through publication and success recording.
   `packages/prebuilt/app-prebuilt-search/tests/integration/test_concurrency.py`
3. **Invalid snapshot**: IF iteration raises, identities repeat, text is blank or filters are invalid,
   THEN sync MUST stop before writing points.
   `packages/prebuilt/app-prebuilt-search/tests/integration/test_search.py`
4. **Staged embeddings**: IF inference fails or returns a wrong count, wrong dimension or nonfinite value,
   THEN sync MUST preserve existing points.
   `packages/prebuilt/app-prebuilt-search/tests/integration/test_projection.py`
   `packages/prebuilt/app-prebuilt-search/tests/integration/test_search.py`
5. **Incremental publication**: The engine MUST embed only new items and items whose text fingerprint changed.
   `packages/prebuilt/app-prebuilt-search/tests/integration/test_runtime.py`
6. **Scoped deletion**: WHEN upserts and payload refreshes succeed, sync MUST remove missing items only
   from the selected scope and profile.
   `packages/prebuilt/app-prebuilt-search/tests/integration/test_search.py`
7. **Cancellation**: IF cancelled during reconciliation, THEN the engine MUST finish external work
   before releasing the lock.
   `packages/prebuilt/app-prebuilt-search/tests/integration/test_runtime.py`
8. **Readiness**: `index_ready=True` MUST require a success timestamp and a nonempty generation
   matching the scope marker in the selected collection.
   `packages/prebuilt/app-prebuilt-search/tests/integration/test_runtime.py`
9. **Unavailable index**: IF the scope is unready, THEN a valid search MUST return an empty, unready
   result without inference, collection creation or sync.
   `packages/prebuilt/app-prebuilt-search/tests/integration/test_search.py`
10. **Candidate scope**: The engine MUST combine vector scope with every candidate filter, even across snapshots.
    `packages/prebuilt/app-prebuilt-search/tests/integration/test_runtime.py`
11. **Hydration identity**: IF hydration returns a duplicate or unrequested identity, THEN the engine MUST
    raise `SEARCH_SOURCE_INVALID`.
    `packages/prebuilt/app-prebuilt-search/tests/integration/test_search.py`
12. **Current matches**: The engine MUST keep the first ranked hit per group whose current authorized
    item has nonblank text and passes all final filters.
    `packages/prebuilt/app-prebuilt-search/tests/integration/test_runtime.py`
13. **Candidate budget**: The engine MUST set `candidate_limit_reached` exactly when it exhausts the
    budget before filling the requested limit.
    `packages/prebuilt/app-prebuilt-search/tests/integration/test_search.py`

## 4. Interfaces and data contracts

**Publication.** Text and display metadata stay at the source. Changes to filters or `index_metadata`
alone refresh payloads. Qdrant writes can survive a failed sync under the previous marker. If the marker advances but state recording fails,
the scope becomes unready. Repeat a complete sync to reconcile either failure. A matching generation
confirms completion, without guaranteeing freshness or detecting individual point loss.

Before checking readiness, `search` raises `SEARCH_INPUT_INVALID` for blank scopes or queries,
scopes over 255 characters, queries over 4,000 characters, a `limit` outside 1–100 or a supplied
`score_threshold` that is nonfinite or outside [−1, 1].

**Retrieval.** The application authorizes the `scope` and `source_scope` pairing and omits missing
or inaccessible items during hydration. With different scopes, candidates use only the vector scope
unless explicitly filtered. Final filters always apply to current values. `total` counts returned items.

**Indexed offsets.** `SearchHit.index_metadata` describes the indexed snapshot. Before using offsets,
the application validates them against current text in `SearchSource.hydrate` or its custom
`SearchRuntime.hydrate`. The SQLAlchemy runtime forwards hits to the source.

For the standalone `sync_snapshot` helper, the caller owns the scoped inventory, lock, fingerprints,
cancellation and success recording. See the [search guide](../../../packages/prebuilt/app-prebuilt-search/README.md).
