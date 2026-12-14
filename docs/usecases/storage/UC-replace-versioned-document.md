---
id: UC-replace-versioned-document
title: Replace a document without overwriting a concurrent edit
summary: "An application saves a Firestore edit only if its original version still matches."
area: storage
primary_actor: Calling application
supporting_actors:
  - Firestore
status: active
capabilities:
  - CAP-STORAGE-documents
---

# [UC-replace-versioned-document] Replace a document without overwriting a concurrent edit

## 1. Goal

An application has read a document and prepared a complete replacement. It wants to save the edit
without overwriting a newer version or recreating a deleted document.

## 2. Main success scenario

1. The application submits the replacement with the original version.
2. The store requests a conditional write (`CAP-STORAGE-documents#version-check`).
3. Firestore atomically replaces the matching document (`CAP-STORAGE-documents#full-replacement`).
4. The store returns the committed version (`CAP-STORAGE-documents`).

## 3. Extensions

- **2a.** An unreadable version stops the write with `ValueError` before dispatch.
- **3a.** A changed or deleted document stops the write with `VersionConflict`.
- **3b.** An operational failure ends the request with the original SDK error.

## 4. Postconditions

Success confirms the replacement. A conflict preserves the intervening change.
An SDK failure leaves the commit unconfirmed.

## 5. Acceptance criteria

| Covers | Given | When | Then |
| --- | --- | --- | --- |
| Main | `{"old": true}` | Replace with `{}` at the current version | The returned version identifies the empty payload. |
| 2a | A prepared edit | Supply `invalid` as the version | `ValueError` precedes any write. |
| 3a | Two writers read one version | Both submit different edits concurrently | One commits and one receives `VersionConflict`. |
| 3a | Another writer deleted the document | Submit the original version | `VersionConflict` leaves the key absent. |
| 3b | Firestore denies updates | Submit a valid edit | The caller receives `PermissionDenied`. |
