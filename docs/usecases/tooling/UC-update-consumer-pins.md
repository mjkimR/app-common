---
id: UC-update-consumer-pins
title: Update a consumer workspace to one app-common commit
summary: "A consumer maintainer updates a workspace and determines which changes remain if locking or synchronization fails."
area: tooling
primary_actor: Consumer maintainer
supporting_actors: [GitHub, uv, devkit]
status: active
capabilities:
  - CAP-TOOLING-update-pins
---

# [UC-update-consumer-pins] Update a consumer workspace to one app-common commit

## 1. Goal

A maintainer selects an app-common revision for a consumer workspace with Git, uv, devkit and app-tools.

## 2. Main success scenario

1. The maintainer requests an update at the root (`CAP-TOOLING-update-pins`).
2. The updater retrieves the revision and pins from GitHub (`CAP-TOOLING-update-pins`).
3. The updater aligns the manifests (`CAP-TOOLING-update-pins`).
4. uv locks the workspace (`CAP-TOOLING-update-pins`).
5. uv synchronizes the environment (`CAP-TOOLING-update-pins`).
6. Devkit deploys the updated bundle (`CAP-TOOLING-update-pins`).
7. The updater reports the commands run (`CAP-TOOLING-update-pins`).

## 3. Extensions and acceptance criteria

### Apply the update

| Covers | Given | When | Then |
| --- | --- | --- | --- |
| Main | Only a member uses app-common | Select a commit with all three devkit pins | The member moves to the commit. The root declares all three packages. Both syncs run. |
| Main | A pinned `devkit-cli` override uses `packages/devkit-cli` | Switch to the `packages/devkit-agt` layout | The override uses `libs/devkit-cli`. |
| 2c, 5a | Upstream has no devkit pins | Update without syncing | Only app-common pins move. Locking runs with `APP_UPDATE_DEVKIT_UNPINNED` in the report. |
| 3d | Only a comment matches | Apply a revision pinning `devkit-agt` | The comment changes. The root gains the pin and locking proceeds. |
| 6a | APM still lists app-common | Apply with synchronization | Environment sync runs. Deployment is skipped with `APP_APM_SUPERSEDED`. |

### Stop before writing

| Covers | Given | When | Then |
| --- | --- | --- | --- |
| 3c | Annotated tag | Preview the tag | The plan names its commit. No uv commands run. |
| 1a | Missing root manifest | Request update | `APP_MANIFEST_MISSING` |
| 2a | No matching tag or branch | Select that name | `APP_UPDATE_REF_NOT_FOUND` |
| 2b | Remote manifest unavailable | Preview a full SHA | `APP_UPDATE_REMOTE_UNAVAILABLE` |
| 3a | Malformed root TOML | Request update | `APP_MANIFEST_INVALID` |
| 3b | Only an excluded member matches | Request update | `APP_UPDATE_NO_DEPENDENCIES` |

### Stop after writing

| Covers | Given | When | Then |
| --- | --- | --- | --- |
| 4a | Rewritten manifests | Lock fails | `APP_STEP_FAILED` lists restored files. |
| 5b, 6b | Lock succeeded | Either sync fails | `APP_STEP_FAILED` names the command. Pins remain and no later step runs. |

## 4. Postconditions

After an applied update, matching references point to the selected commit and locking has succeeded.
Only a failed lock restores rewritten manifests.
