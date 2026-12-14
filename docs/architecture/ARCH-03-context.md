---
id: ARCH-03-context
title: Application and development boundaries
summary: "Describes how a host application connects app-common libraries to external services and how developers consume packages, tools and copied frontend sources."
status: active
---

# [ARCH-03-context] Application and development boundaries

The consuming application is the running system. Its users, API clients and MCP clients interact with the host.
The host selects libraries, supplies settings and connects them to its own resources. A project that only needs
object storage can use `app-file-storage` without mounting a router or adopting the CRUD layers.

![The host composes runtime libraries while fixtures, devkit and ESLint support development.](assets/app-common-overview.svg)

## Runtime connections

| Boundary | What the host supplies | What the library connects |
| --- | --- | --- |
| HTTP requests | FastAPI application, dependencies and business rules | `app-layer-base` connects CRUD routes to application use cases. |
| MCP requests | Authenticated request context and registered handlers | [app-mcp](../../packages/transports/app-mcp/README.md) checks tool scopes and translates results and errors for MCP clients. |
| Relational data and events | Database, schema migrations and a publisher for outgoing events | [app-prebuilt-outbox](../../packages/prebuilt/app-prebuilt-outbox/README.md) records events alongside business writes. Its relay calls the supplied publisher outside the claim transaction. |
| Files and documents | Storage location or cloud configuration | `app-file-storage` accesses local files or S3-compatible storage. `app-document-store` accesses Firestore. |
| Semantic search | A source of searchable items and a way to hydrate authorized hits | [app-prebuilt-search](../../packages/prebuilt/app-prebuilt-search/README.md) uses `app-vector-store` for Qdrant operations. |

These connections depend on the features the host selects. For example, an application using local files
needs no S3 endpoint. See `ARCH-05-package-boundaries` for the dependencies between packages and the owner
of each transaction.

## What reaches a consumer

| Consumer | Distribution | Where a change takes effect |
| --- | --- | --- |
| Python application | [Git dependencies](../../README.md#installation) select package subdirectories at one app-common commit. | The application's installed libraries change when it moves the pin and resolves its dependencies. Packages that raise advisories use `devkit-advisory` at runtime. |
| Test suite | `app-testing-base` provides a pytest plugin. | The test process loads shared database and HTTP fixtures. |
| Developers and coding agents | [app-tools](../../tools/app-tools/pyproject.toml) registers the `devkit app` commands and the `app-common` bundle. | Devkit deploys the consumer skill, rules and onboarding playbook from the installed bundle. The repository-only `app-common-dev` bundle supplies the `app-common-contributor` skill. |
| Frontend lint process | The [root npm package](../../package.json) ships `@app-common/eslint-config` as a Git dependency. | The frontend pins the preset in its own npm project. ESLint loads it through the project's flat config (`CAP-FRONTEND-file-size`). |

## What the frontend owns

The application owns its UI components. It can also take a source copy of the
[API generator](../../templates/api-codegen/README.md). The copy includes `src/`, `tests/` and `tsconfig.json`.
The template's private npm manifest, lockfile and ESLint config stay here for verification.

The backend exports OpenAPI. The copied generator reads that document from a file or HTTP endpoint and emits
TypeScript declarations by operation tag. Shared types live in `common.d.ts` and the client can import aggregate
types from `index.d.ts`. The frontend can check for drift without writing declarations.

The source commit in a copied file records its origin. Updating the ESLint or Python dependency leaves the
generator untouched. To adopt a template fix, maintainers compare the recorded commit with the revision that
contains the fix and port the relevant changes into their copy.
