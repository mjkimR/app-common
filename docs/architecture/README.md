# Architecture

Start with the [application overview](assets/app-common-overview.svg) and `ARCH-03-context`
to see which settings and external services the application supplies.

## Package dependencies

In `ARCH-05-package-boundaries`, follow the arrows from each package to its dependencies.
The [dependency diagram](assets/package-dependencies.svg) separates required packages from test dependencies and optional extras.

![Prebuilt services depend on app-layer-base. Auth also uses the HTTP client and search uses the vector store.](assets/package-dependencies.svg)

## Backend call paths

Follow the [CRUD and command paths](assets/backend-layers.svg) in `ARCH-06-runtime-view` to trace transaction ownership and deferred events.
Compare [two write scenarios](../usecases/layer/) in `UC-create-with-hooks` and `UC-compose-a-command`.

![A CRUD use case passes a session through the service to the repository. The application supplies the command transaction scope.](assets/backend-layers.svg)

Run `uv run devkit docs list architecture` for file paths, or return to the [documentation guide](../README.md).
