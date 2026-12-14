---
id: ARCH-05-package-boundaries
title: Package boundaries and transaction ownership
summary: "Maps direct dependencies between Python workspace members by installation mode and identifies who owns CRUD and command transactions."
status: active
---

# [ARCH-05-package-boundaries] Package boundaries and transaction ownership

All three prebuilt services depend on `app-layer-base`. Among the adapters, only `app-ai-catalog` requires it.
An application can use file storage, Firestore, HTTP or vector storage without installing the CRUD stack.

## Which packages does an installation bring in?

![Auth requires HTTP and search requires vector storage. Both share app-layer-base with outbox, AI and the testing package. The development group and env-spec extra add separate dependencies.](assets/package-dependencies.svg)

Follow an arrow from a package to a direct dependency in its `pyproject.toml`.
The [workspace manifest](../../pyproject.toml) defines the members.
The map omits external dependencies, self-references and indirect dependencies.
For example, `app-tools[env-spec]` brings in `app-http-client` through `app-prebuilt-auth`.

| Installation | What the arrows mean |
| --- | --- |
| Runtime | `project.dependencies` lists requirements of the selected package. Installing `app-testing-base` requires `app-layer-base` even though the fixtures serve tests. |
| Development | Each prebuilt package lists `app-testing-base` in `dependency-groups.dev`. `app-layer-base` selects its own `app-layer-base[testing]` extra for development. |
| Optional | `app-tools[env-spec]` installs the four packages whose settings `devkit app env-spec` inspects. The `secrets` and `testing` extras of `app-layer-base` and the `fastembed` extra of `app-prebuilt-search` add only external requirements. |

The [npm package](../../package.json) distributes the ESLint configuration separately.
The [API codegen template](../../templates/api-codegen/README.md) becomes application code when copied.

## Where does a change belong?

| Responsibility | Owner |
| --- | --- |
| CRUD layers, service hooks and command contracts | `app-layer-base` supplies the infrastructure. The application supplies business rules and composes package settings. |
| Integration with one backend | `app-file-storage` handles local and S3 objects, `app-document-store` handles Firestore documents and `app-vector-store` handles Qdrant vectors. |
| Clients and request routing | `app-http-client` provides asynchronous HTTP clients. `app-ai-catalog` creates an `AIClient` from the catalog. The client resolves model names and routes completion, embedding and image generation requests through LiteLLM. |
| Reusable application features | `app-prebuilt-auth` manages authentication and sessions. `app-prebuilt-outbox` captures and delivers events. `app-prebuilt-search` indexes and searches records. |
| MCP transport | `app-mcp` registers tools, checks authorization and translates errors. |
| Tests and development | `app-testing-base` supplies pytest fixtures. `app-tools` ships consumer commands, rules and guides. `app-common-dev` supplies the contributor skill. The root development group installs `devkit-docs` for this repository. |

## Boundary checks

| Constraint | Check |
| --- | --- |
| An adapter MUST NOT import a sibling adapter. Compose integrations in the application. | `RULE-app-adapter-dependency` checks absolute imports in adapter source files. |
| An adapter MUST NOT declare another adapter as a dependency. | Review only. Check the adapter's `pyproject.toml`, including extras. |
| Runtime libraries MUST NOT depend on the devkit CLI or its development APIs. Packages that raise advisory errors use `devkit-advisory`. | Review only. Check runtime requirements for tooling such as `devkit-agt` and `devkit-dist`, which belong in `app-tools`. |
| Routers and API modules MUST NOT import repositories. Route CRUD calls through a use case. | `RULE-app-router-repo-import` checks `repos` imports and allows the `app_layer_base.base.repos.query_options` value object. |

## Who owns the transaction?

| Entry point | Transaction owner |
| --- | --- |
| CRUD write without a session | The use case opens an `AsyncTransaction` and shares its session with the services. |
| CRUD write with an existing session | The caller owns commit, rollback and after-commit dispatch. |
| Non-CRUD command using `TransactionScope` | The outer caller selects the transaction policy. Its factory handles completion. |

To commit two CRUD writes together, call both services with one session from a composite use case.
See `ARCH-06-runtime-view` for the call paths and event dispatch sequence.
