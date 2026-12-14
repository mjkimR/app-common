---
id: UC-stream-stored-file
title: Stream a stored file
summary: "An application streams a file and distinguishes an empty result from a failed read."
area: storage
primary_actor: Calling application
supporting_actors:
  - Local filesystem
  - S3 service
status: active
capabilities:
  - CAP-STORAGE-files
---

# [UC-stream-stored-file] Stream a stored file

## 1. Goal

An application with a configured storage client needs to process a file by key without buffering the entire file.

## 2. Main success scenario

1. The application starts iterating the stream.
2. The provider opens the file (`CAP-STORAGE-files`).
3. The provider yields bytes in order (`CAP-STORAGE-files#stream-bytes`).
4. The application reaches the end of the stream.

## 3. Extensions

- **2a.** A missing file ends iteration with `FileNotFoundError`.
- **2b.** A path outside the local root ends iteration with `ValueError`.
- **2c, 3b.** A backend failure stops iteration and propagates the error.
- **3a.** An empty file advances to step 4 with zero bytes.

## 4. Postconditions

Normal completion delivers all bytes. A failed read can leave the application with a partial file.

## 5. Acceptance criteria

| Covers | Given | When | Then |
| --- | --- | --- | --- |
| Main | A 20,000-byte file | Consume the stream | Multiple chunks reproduce the file exactly. |
| 2a | An absent file key | Start reading | Iteration raises `FileNotFoundError`. |
| 2b | A local root | Read `../outside.txt` | Iteration raises `ValueError`. |
| 2c, 3b | S3 denies access or the connection fails midstream | Request the next chunk | The original error reaches the application. |
| 3a | A zero-byte file | Consume the stream | Iteration finishes normally with zero bytes. |
