# app-common documentation

Use the [package catalog](../README.md#packages) for installation and public APIs.
For integration examples, run `uv run devkit app guide list` in the consuming project.
See [offline access](guide-offline-review.md) to prepare those guides before disconnecting.

## Change a package

| Question | Start here |
| --- | --- |
| Which packages depend on this code? | [Package dependencies](architecture/README.md#package-dependencies) |
| Who owns the transaction? | [Backend call paths](architecture/README.md#backend-call-paths) |
| What behavior do callers rely on? | [Capabilities by package](capabilities/README.md) |
| How does a task succeed or fail? | [Use cases by task](usecases/README.md) |
| Which tests cover the change? | [Verification guide](development/verification.md) |

## Trace a change from the command line

After [workspace setup](../README.md#development), run these commands from the repository root.
The first finds contracts for `app-layer-base`. The next two follow the create hook contract
to its use case and print the path to the scenario.

```bash
uv run devkit docs list --file packages/base/app-layer-base
uv run devkit docs refs CAP-LAYER-create-hooks
uv run devkit docs resolve UC-create-with-hooks
```

For test evidence, use the [single-package lookup](development/verification.md#inspect-evidence-for-a-capability-rule).
Before editing a document, run `uv run devkit get-context docs`.
