---
id: CAP-TRANSPORT-mcp
title: MCP tool authorization and results
summary: "Defines how app-mcp separates discovery from permission to invoke a tool and how it reports the result to a client."
area: transport
status: active
usecases:
  - UC-invoke-confirmed-tool
entrypoints:
  - packages/transports/app-mcp/src/app_mcp/server.py
  - packages/transports/app-mcp/src/app_mcp/context.py
  - packages/transports/app-mcp/src/app_mcp/registry.py
  - packages/transports/app-mcp/src/app_mcp/result.py
---

# [CAP-TRANSPORT-mcp] MCP tool authorization and results

## 1. Summary

Discovery lists tools a caller may lack permission to run. Only trusted host context grants authority.

## 2. Scope and boundary

The host authenticates every mounted request, including initialization and listing. FastAPI router
dependencies do not protect ASGI mounts. The application owns resource permissions, deduplication and
audit storage. A completion audit can fail after a committed change. Check application state before
retrying because the same idempotency key can run a handler twice.

## 3. Business rules

1. **Discovery**: WHEN building the server, `create_mcp` MUST publish registered tools without scope filtering.
2. **Trusted context**: WHEN a client invokes a tool, the server MUST obtain `ToolContext` from the host's `context_provider` independently of arguments.
3. **Required scopes**: IF any required scope is missing, THEN the registry MUST return `MCP_FORBIDDEN` before validating input.
4. **Named confirmation**: IF a scoped caller lacks required confirmation for this tool in `confirmed_tools`, THEN the registry MUST return `MCP_CONFIRMATION_REQUIRED`.
5. **Required key**: IF permission checks pass but a required `idempotency_key` is absent or empty, THEN the registry MUST return `MCP_IDEMPOTENCY_KEY_REQUIRED`.
6. **Argument validation**: IF input raises Pydantic `ValidationError`, THEN the registry MUST return `MCP_INVALID_ARGUMENTS` without invoking the handler.
7. **Handler invocation**: IF the `started` audit fails, THEN the registry MUST skip the handler. After all checks and any start audit succeed, the handler receives trusted context and validated input.
8. **Result schema**: WHERE an output model exists, the registry MUST validate non-null success content before returning it under model field names.
9. **Advisory failure**: WHEN a handler or audit hook raises `AdvisoryError`, the registry MUST return its code, message and advisory.
10. **Unexpected failure**: IF a validator, handler or audit hook raises an unexpected exception, THEN the registry MUST return `MCP_TOOL_FAILED` without exception details.
11. **Completion audit**: WHERE both `audit_hook` and `audit_event` are set, IF the `succeeded` or `failed` hook raises, THEN the registry MUST replace the handler result with the audit error.

See the [registry checks](../../../packages/transports/app-mcp/tests/unit/test_registry.py)
and [transport tests](../../../packages/transports/app-mcp/tests/integration/test_transport.py).

## 4. Interfaces and data contracts

- `ToolRisk` sets discovery hints. `requires_confirmation` and `idempotency_key_required` default to `False`.
- `ToolRegistry.invoke(name, context, arguments)` returns a `ToolResult`. An unknown name yields `MCP_TOOL_NOT_FOUND`.
- FastMCP returns `ok`, `result` and `error`. Failure sets `ok=false` and `isError=true`.
- Invalid arguments produce up to 20 location and message pairs in `error.advisory.details`, then a count
  of omitted problems. Validator messages reach the client even though the registry omits input values.
