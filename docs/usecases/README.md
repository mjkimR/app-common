# Use cases by task

Choose the outcome you want to check. Each scenario traces one actor's goal, the branches
that change the result and examples for testing it.

## Handle a request

- [Create a record with ordered hooks](layer/) — `UC-create-with-hooks`
- [Run nested operations in one transaction](layer/) — `UC-compose-a-command`
- [Restore a browser session after reload](auth/) — `UC-restore-browser-session`
- [Invoke an MCP tool that requires confirmation](transport/) — `UC-invoke-confirmed-tool`

## Store, deliver and search data

- [Stream a file and distinguish empty from missing](storage/) — `UC-stream-stored-file`
- [Replace a document without losing a concurrent edit](storage/) — `UC-replace-versioned-document`
- [Deliver a committed event](outbox/) — `UC-relay-outbox-event`
- [Synchronize one search scope](search/) — `UC-sync-search-index`
- [Search current source items](search/) — `UC-search-current-items`

## Maintain a project

- [Read a consumer guide offline](tooling/) — `UC-read-consumer-guide`
- [Update a project to one app-common commit](tooling/) — `UC-update-consumer-pins`

Run `uv run devkit docs resolve UC-relay-outbox-event` to get a scenario's path.
For the guarantees behind its steps, see [capabilities by package](../capabilities/README.md).
