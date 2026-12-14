---
id: CAP-TOOLING-guide-selection
title: Local consumer guide selection
summary: "Defines how app-tools selects guide topics from local package evidence and reports differences between the project and the guide catalog."
area: tooling
status: active
usecases:
  - UC-read-consumer-guide
entrypoints:
  - tools/app-tools/src/app_tools/cli.py
  - tools/app-tools/src/app_tools/guide.py
  - tools/app-tools/src/app_tools/manifests.py
  - tools/app-tools/src/app_tools/bundle/skills/app-common/catalog.json
---

# [CAP-TOOLING-guide-selection] Local consumer guide selection

## 1. Summary

The reader selects local guides from the installed app-tools catalog or an app-common checkout.

## 2. Scope and boundary

Inspection covers the selected directory and included uv members. It never searches parent workspaces.

| Package evidence | Inputs |
| --- | --- |
| Declared | `pyproject.toml` dependencies, extras and groups, `package.json`, `web/package.json` |
| Installed | Root `.venv/lib/python*/site-packages` metadata, `node_modules`, `web/node_modules` |
| Versions and refs | Root `uv.lock`, app-common requirement URLs and uv Git sources |

## 3. Business rules

1. **Default topics**: The default selection MUST include every topic matching declared or installed packages and no others.
   `tools/app-tools/tests/unit/test_guide.py`
2. **Complete catalog**: WHERE `--all` is set, the reader MUST list every topic.
3. **Empty selection**: IF no topics match, THEN listing MUST succeed with `APP_GUIDE_NO_TOPICS`.
   `tools/app-tools/tests/unit/test_guide.py`
4. **Local reading**: WHEN showing a known topic, the reader MUST return Markdown without network access,
   subprocesses, installation or imports of the documented package. `tools/app-tools/tests/unit/test_guide.py`
5. **Source choice**: WHERE `--source` selects a checkout, the reader MUST use its catalog and files.
   `tools/app-tools/tests/unit/test_guide.py`
6. **Version warning**: IF a locked version, installed version or release ref (`vX.Y.Z` or `X.Y.Z`)
   differs from the catalog, THEN the reader MUST include `APP_GUIDE_VERSION_MISMATCH` with the result.
   `tools/app-tools/tests/unit/test_guide.py`
7. **Unknown topic**: IF a topic is absent from the catalog, THEN the reader MUST return
   `APP_GUIDE_UNKNOWN_TOPIC`. `tools/app-tools/tests/unit/test_guide.py`
8. **Invalid manifest**: IF TOML or JSON parsing fails, THEN the reader MUST name the file with
   `APP_MANIFEST_INVALID`. `tools/app-tools/tests/unit/test_guide.py`
9. **Missing bundle**: IF `catalog.json` or `SKILL.md` is missing, THEN the reader MUST return
   `APP_GUIDE_SOURCE_INVALID`.

## 4. Interfaces and data contracts

`devkit app guide list [--all]` reports package evidence and topics. `devkit app guide show <topic>`
returns one document. Both accept `--project` and `--source`. A SHA alone cannot indicate a version mismatch.

Success exits `0` and invalid input exits `2`. With `--strict`, a version warning exits `1` in text mode.
JSON retains the warning in `notices` and exits `0`.
