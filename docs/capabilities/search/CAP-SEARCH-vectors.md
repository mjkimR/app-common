---
id: CAP-SEARCH-vectors
title: Qdrant storage for caller-supplied vectors
summary: "Defines the collection compatibility, point replacement and filtered retrieval contracts of app-vector-store for one dense embedding space."
area: search
status: active
usecases:
  - UC-sync-search-index
  - UC-search-current-items
entrypoints:
  - packages/adapters/app-vector-store/src/app_vector_store/store.py
  - packages/adapters/app-vector-store/src/app_vector_store/config.py
  - packages/adapters/app-vector-store/src/app_vector_store/client.py
  - packages/adapters/app-vector-store/src/app_vector_store/local.py
---

# [CAP-SEARCH-vectors] Qdrant storage for caller-supplied vectors

## 1. Summary

`QdrantVectorStore` borrows a client and stores one named dense vector per indexed point.
Equal dimensions alone cannot establish that two vectors belong to the same embedding space.

## 2. Scope and boundary

Callers supply computed vectors and identify the model, revision and preprocessing with `embedding_id`.
Changing spaces requires reindexing in a new collection. The engine in `CAP-SEARCH-indexing` calls the provider.

Direct callers authorize selectors and assign IDs unique across tenants in the collection.
An empty filter matches every point.

## 3. Business rules

1. **Storage selection**: IF the mode is missing or conflicts with its location, THEN `QdrantSettings` MUST reject it.
   `packages/adapters/app-vector-store/tests/unit/test_config.py`
2. **Managed lifetime**: `open_qdrant` MUST close its client on exit, including exceptional exit.
   `packages/adapters/app-vector-store/tests/unit/test_config.py`
3. **Embedded cancellation**: IF a managed local or memory operation is cancelled, THEN the adapter MUST
   finish submitted work before propagating cancellation.
   `packages/adapters/app-vector-store/tests/integration/test_local.py`
4. **Collection compatibility**: IF the schema differs from the single declared vector name, dimension
   or distance, THEN validation MUST raise `CollectionMismatchError` without replacing the collection.
   `packages/adapters/app-vector-store/tests/integration/test_store.py`
5. **Missing collection**: Reads, deletes and payload replacements MUST NOT create a collection.
   `packages/adapters/app-vector-store/tests/integration/test_store.py`
6. **Dimension check**: IF any vector length is wrong, THEN `upsert` MUST raise `ValueError` before creation or writes.
   `packages/adapters/app-vector-store/tests/integration/test_store.py`
7. **Stable ID**: WHEN an ID repeats, `upsert` MUST replace its vector and entire payload.
   `packages/adapters/app-vector-store/tests/integration/test_store.py`
8. **Payload replacement**: Overwrites MUST replace each selected point's entire payload and preserve its vector.
   `packages/adapters/app-vector-store/tests/integration/test_store.py`
9. **Filtered retrieval**: `search` and `scroll` MUST return only matches, with payloads and without vectors.
   `packages/adapters/app-vector-store/tests/integration/test_store.py`
10. **Remote indexes**: IF a remote index definition conflicts, THEN `ensure_payload_indexes` MUST raise `CollectionMismatchError`.
    `packages/adapters/app-vector-store/tests/integration/test_remote.py`

## 4. Interfaces and data contracts

`validate_collection` checks compatibility and returns `False` for absence. A nonempty `upsert`,
`ensure_collection` or `ensure_payload_indexes` can create a missing collection.

`upsert` and `overwrite_payloads` count submitted operations. Earlier batches can survive failure.
Repeat complete replacements with stable IDs to reconcile them.

See the [adapter guide](../../../packages/adapters/app-vector-store/README.md) for configuration,
client ownership and selectors.
