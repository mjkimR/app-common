---
id: CAP-STORAGE-files
title: File storage by object key
summary: "Defines file transfers, prefix listings and missing keys for local and S3 storage."
area: storage
status: active
usecases:
  - UC-stream-stored-file
entrypoints:
  - packages/adapters/app-file-storage/src/app_file_storage/interface.py
  - packages/adapters/app-file-storage/src/app_file_storage/providers/local.py
  - packages/adapters/app-file-storage/src/app_file_storage/providers/s3.py
---

# [CAP-STORAGE-files] File storage by object key

## 1. Summary

`app-file-storage` stores bytes by key within one local root or S3 bucket. An empty file exists and reads
back as zero bytes.

## 2. Scope and boundary

The shared contract covers file keys. Locally, uploading `docs/a.txt` can create the directory `docs`.
Listings omit the directory, but `file_exists("docs")` returns `True` and metadata describes the directory.
Reading or deleting it can raise `IsADirectoryError` or `PermissionError`.

The local provider resolves `a/b/../c.txt` to `a/c.txt` under its root. The S3 provider passes
`a/b/../c.txt` unchanged to the S3 client.

## 3. Business rules

1. **Replace bytes**: A successful upload MUST replace the complete contents at the key.
   `packages/adapters/app-file-storage/tests/integration/test_contract.py`
2. **Stream bytes**: WHEN a stream completes, its chunks in order MUST reproduce the file's bytes.
   `packages/adapters/app-file-storage/tests/integration/test_contract.py`
3. **Match prefixes**: `list_files` MUST yield every key starting with the supplied string across all pages.
   `packages/adapters/app-file-storage/tests/integration/test_contract.py`
   `packages/adapters/app-file-storage/tests/integration/test_s3_semantics.py`
4. **Missing read**: IF a file key is absent, THEN downloads, stream iteration and metadata reads MUST raise `FileNotFoundError`.
   `packages/adapters/app-file-storage/tests/integration/test_contract.py`
5. **Missing deletion**: WHEN a file key is absent, `delete_file` MUST complete without error.
   `packages/adapters/app-file-storage/tests/integration/test_contract.py`
6. **Local root**: IF a key resolves outside the root, THEN the local provider MUST raise `ValueError`.
   `packages/adapters/app-file-storage/tests/integration/test_contract.py`
7. **S3 lookup failure**: IF S3 `file_exists` receives a client error other than `404` or `NoSuchKey`, THEN it MUST propagate the error.
   `packages/adapters/app-file-storage/tests/integration/test_s3_semantics.py`
8. **Local version request**: IF `version_id` is non-null, THEN local `download_file` MUST raise `NotImplementedError`.
   `packages/adapters/app-file-storage/tests/integration/providers/test_local.py`

## 4. Interfaces and data contracts

`FileStorageClient.download_file_stream` returns an async iterator of byte chunks.
`list_files("doc")` matches both `doc.txt` and `docs/a.txt`. Metadata includes `path`, byte `size` and a
timezone-aware `last_modified`. S3 `file_exists` returns `False` for `404` and `NoSuchKey`.
Historical downloads require S3 bucket versioning.
