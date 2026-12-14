# Capabilities by package

Open a package's contract to check its observable behavior, scope and interfaces.
For installation and API examples, use the [package catalog](../../README.md#packages).

| Package | Contract |
| --- | --- |
| [app-layer-base](layer/) | `CAP-LAYER-create-hooks`, `CAP-LAYER-command-transactions` |
| [app-testing-base](testing/) | `CAP-TESTING-fixtures` |
| [app-file-storage](storage/) | `CAP-STORAGE-files` |
| [app-document-store](storage/) | `CAP-STORAGE-documents` |
| [app-vector-store](search/) | `CAP-SEARCH-vectors` |
| [app-http-client](http/) | `CAP-HTTP-client` |
| [app-ai-catalog](ai/) | `CAP-AI-catalog` |
| [app-prebuilt-auth](auth/) | `CAP-AUTH-sessions` |
| [app-prebuilt-outbox](outbox/) | `CAP-OUTBOX-delivery` |
| [app-prebuilt-search](search/) | `CAP-SEARCH-indexing` |
| [app-mcp](transport/) | `CAP-TRANSPORT-mcp` |
| [app-tools](tooling/) | `CAP-TOOLING-guide-selection`, `CAP-TOOLING-update-pins` |
| [@app-common/eslint-config](frontend/) | `CAP-FRONTEND-file-size` |

Run `uv run devkit docs resolve CAP-SEARCH-vectors` to find a contract by ID.
Use `uv run devkit docs refs CAP-SEARCH-vectors` to find related [use cases](../usecases/README.md).
