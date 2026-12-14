# Unified guidance: offline operation

The consumer skill ships with app-tools. The contributor skill belongs to the repository-only
`app-common-dev` bundle. The installed guides follow the app-tools version.

## Offline operation

| Environment | Guidance availability | Preparation or limit |
| --- | --- | --- |
| Committed projections, no Python | Read `.agents/skills/app-common/` or `.claude/skills/app-common/` | The consumer must have committed the skill. |
| Existing uv environment | `uv run --no-sync --offline devkit app guide list` or replace `list` with `show <topic>` | Requires installed app-tools and devkit. |
| Fresh clone without projections | `uv sync`, then `uv run devkit sync` | Obtain packages before isolation. |
| Local app-common checkout | Read `tools/app-tools/src/app_tools/bundle/skills/app-common/` | No installation required. |
| `devkit app update` | Requires the remote manifest even for a preview | Update before disconnecting. |
| Package setup or service tests | Depends on the task | Provision dependencies, browser binaries, Docker images and required services separately. |

See `CAP-TOOLING-guide-selection` for version warnings and checkout selection.
See `CAP-TOOLING-update-pins` for updates when APM still manages the skill.
