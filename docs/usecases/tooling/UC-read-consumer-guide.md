---
id: UC-read-consumer-guide
title: Read a consumer guide offline
summary: "A consumer maintainer finds guidance for a local project and can read setup instructions before installing a package."
area: tooling
primary_actor: Consumer maintainer
supporting_actors: []
status: active
capabilities:
  - CAP-TOOLING-guide-selection
---

# [UC-read-consumer-guide] Read a consumer guide offline

## 1. Goal

A maintainer with devkit and app-tools installed needs integration instructions offline.
For direct file access, see [offline operation](../../guide-offline-review.md).

## 2. Main success scenario

1. The maintainer requests the project's guides (`CAP-TOOLING-guide-selection`).
2. The reader lists topics and package evidence (`CAP-TOOLING-guide-selection`).
3. The maintainer selects a topic (`CAP-TOOLING-guide-selection`).
4. The reader shows its Markdown, source and version (`CAP-TOOLING-guide-selection`).

## 3. Extensions and acceptance criteria

### Read a guide

| Covers | Given | When | Then |
| --- | --- | --- | --- |
| Main | `app_http_client` is declared | Select `http/setup` | The installed catalog supplies the guide. |
| 1a, 1c | A checkout has local edits and storage is absent | Request `storage/setup` directly from that checkout | The edits appear offline. |
| 2b, 2c | Only the lockfile names storage, at a different version | List matching topics | The empty list includes a version warning. Request all topics to find `storage/setup` at step 3. |

### Stop on invalid input

| Covers | Given | When | Then |
| --- | --- | --- | --- |
| 1b | Empty checkout | List topics | `APP_GUIDE_SOURCE_INVALID` |
| 2a | Malformed `pyproject.toml` | List topics | `APP_MANIFEST_INVALID` names the file. |
| 3a | A path outside the catalog | Request `../../pyproject.toml` | `APP_GUIDE_UNKNOWN_TOPIC` with no file contents |

## 4. Postconditions

Success identifies the guide's source. All outcomes leave the project and installed packages unchanged.
