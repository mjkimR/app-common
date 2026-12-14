---
id: CAP-STORAGE-documents
title: Versioned document storage
summary: "Defines reads, conditional writes and version conflicts within one Firestore collection."
area: storage
status: active
usecases:
  - UC-replace-versioned-document
entrypoints:
  - packages/adapters/app-document-store/src/app_document_store/store.py
  - packages/adapters/app-document-store/src/app_document_store/firestore.py
  - packages/adapters/app-document-store/src/app_document_store/types.py
  - packages/adapters/app-document-store/src/app_document_store/config.py
---

# [CAP-STORAGE-documents] Versioned document storage

## 1. Summary

`app-document-store` returns a payload and an opaque version from one snapshot. Reuse that version unchanged
to replace or delete the same document only while it remains current.

## 2. Scope and boundary

`FirestoreDocumentStore` serves one namespaced collection outside SQL transactions.
Namespaces separate paths. Firestore controls access.

## 3. Business rules

1. **Ordered reads**: `get_many` MUST preserve input order, duplicates and `None` for missing keys.
   `packages/adapters/app-document-store/tests/integration/test_contract.py`
2. **Batch validation**: IF any key is invalid, THEN `get_many` MUST raise `ValueError` before reading.
   `packages/adapters/app-document-store/tests/unit/test_failures.py`
3. **Malformed snapshot**: IF an existing snapshot lacks a version or contains anything other than
   one top-level `data` map, THEN the store MUST raise `InvalidDocument`.
   `packages/adapters/app-document-store/tests/unit/test_failures.py`
4. **Duplicate create**: IF Firestore reports `AlreadyExists`, THEN `create` MUST raise `DocumentAlreadyExists`.
   `packages/adapters/app-document-store/tests/integration/test_contract.py`
5. **Full replacement**: A successful `put` MUST replace the entire payload, dropping omitted fields.
   `packages/adapters/app-document-store/tests/integration/test_contract.py`
6. **Version check**: WHERE `expected_version` is supplied, `put` and `delete` MUST atomically require an
   existing document at that version.
   `packages/adapters/app-document-store/tests/integration/test_contract.py`
7. **Failed precondition**: IF the document changed or disappeared, THEN a conditional write MUST raise `VersionConflict`.
   `packages/adapters/app-document-store/tests/integration/test_contract.py`
8. **Invalid version**: IF the version cannot be parsed, THEN the store MUST raise `ValueError` before writing.
   `packages/adapters/app-document-store/tests/unit/test_failures.py`
9. **Operational failure**: The store MUST propagate SDK failures such as `PermissionDenied` and database `NotFound`.
   `packages/adapters/app-document-store/tests/unit/test_failures.py`

## 4. Interfaces and data contracts

`get` returns `Document(key, data, version)` or `None`. Separate read batches can see different snapshots.
`create` and `put` return the committed version. Without a version, `put` creates or replaces and
`delete` succeeds even for an absent key.
