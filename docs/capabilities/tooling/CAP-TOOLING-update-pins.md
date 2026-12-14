---
id: CAP-TOOLING-update-pins
title: Consumer dependency pin alignment
summary: "Defines which app-common and devkit Git pins the updater changes in a consumer workspace and when it restores manifests."
area: tooling
status: active
usecases:
  - UC-update-consumer-pins
entrypoints:
  - tools/app-tools/src/app_tools/cli.py
  - tools/app-tools/src/app_tools/update.py
  - tools/app-tools/src/app_tools/manifests.py
---

# [CAP-TOOLING-update-pins] Consumer dependency pin alignment

## 1. Summary

The selected app-common commit's root `pyproject.toml` supplies a separate devkit revision.

## 2. Scope and boundary

The updater scans root and included uv member manifests for app-common Git entries in `[tool.uv.sources]`
and `git+https://github.com/mjkimR/app-common.git@<ref>#subdirectory=<path>` URLs with or without `.git`.
Already aligned occurrences count. npm manifests and copied templates stay unchanged.

**Current limitation.** URL matching precedes TOML parsing. A commented URL alone can trigger a rewrite,
root devkit changes and locking without any active app-common dependency.

## 3. Business rules

1. **Commit selection**: WHEN given an annotated tag, the updater MUST use its underlying commit.
   `tools/app-tools/tests/unit/test_update.py`
2. **Workspace pins**: The updater MUST align all matching app-common references to the selected commit.
   `tools/app-tools/tests/unit/test_update.py`
3. **Root sources**: WHEN applying an update, the updater MUST copy available `devkit-agt`,
   `devkit-advisory` and `devkit-dist` sources to the root. `tools/app-tools/tests/unit/test_update.py`
4. **Direct dependencies**: IF a copied source lacks a root declaration, THEN the updater MUST add it
   to `dependency-groups.dev`. `tools/app-tools/tests/unit/test_update.py`
5. **Other devkit packages**: WHEN other `devkit-*` source tables share the `devkit-agt` repository,
   the updater MUST align their refs with it without adding dependencies. `tools/app-tools/tests/unit/test_update.py`
6. **Override URLs**: WHEN a matching devkit Git override has an `@ref` or `rev=` fragment, the updater
   MUST use its package's pin or the harness ref. `tools/app-tools/tests/unit/test_update.py`
7. **Missing pins**: IF upstream supplies none of the three sources, THEN devkit pins MUST stay unchanged.
   `tools/app-tools/tests/unit/test_update.py`
8. **Preview**: WHERE `--dry-run` is set, the updater MUST report the plan without writes or uv commands.
   `tools/app-tools/tests/unit/test_update.py`
9. **Lock failure**: IF `uv lock` exits nonzero, THEN the updater MUST restore rewritten manifests.
   `tools/app-tools/tests/unit/test_update.py`
10. **Sync failure**: IF either sync fails after locking, THEN the updater MUST keep the rewritten manifests.
11. **Legacy skill**: IF `apm.yml` contains `mjkimR/app-common`, THEN the updater MUST skip devkit sync
    with `APP_APM_SUPERSEDED`. `tools/app-tools/tests/unit/test_update.py`
12. **No pin notice**: IF upstream supplies none of the three sources, THEN the updater MUST report
    `APP_UPDATE_DEVKIT_UNPINNED`. `tools/app-tools/tests/unit/test_update.py`
13. **No matches**: IF no manifest matches, THEN the updater MUST stop before writing with
    `APP_UPDATE_NO_DEPENDENCIES`. `tools/app-tools/tests/unit/test_update.py`
14. **Package layout**: WHEN switching layouts, the updater MUST align sibling source paths and existing
    `subdirectory` fields in matching pinned overrides. `tools/app-tools/tests/unit/test_update.py`

## 4. Interfaces and data contracts

`devkit app update [--ref REF]` defaults to `main`. Tags precede branches. A lowercase 40-character SHA
skips Git lookup. Previews still fetch the remote manifest. `--no-sync` stops after locking.

Success exits `0`. Input, remote and command failures exit `2`. With `--strict`, the legacy skill warning
exits `1` in text mode. JSON includes it in `notices` and exits `0`.

### Devkit subdirectories

The `devkit-agt` path selects the sibling directory in either direction. Package names stay unchanged.

| Siblings | `packages/devkit` | `packages/devkit-agt` |
| --- | --- | --- |
| `devkit-core`, `devkit-cli` | `packages/` | `libs/` |
| `devkit-catalog`, `devkit-starter` | `packages/` | `bundles/` |
| `devkit-viewer` | `packages/` | `extensions/` |

The [root manifest](../../../pyproject.toml) uses `devkit-docs` for repository documentation.
The updater adds no such dependency or source. An existing same-repository source follows `devkit-agt`
and keeps its path. Unpinned URLs and unrelated repositories in `tool.uv.override-dependencies` stay unchanged.
