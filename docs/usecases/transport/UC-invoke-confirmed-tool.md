---
id: UC-invoke-confirmed-tool
title: Invoke an MCP tool that requires confirmation
summary: "An MCP client invokes a registered tool using authority and confirmation supplied by the authenticated host."
area: transport
primary_actor: MCP client
supporting_actors:
  - Host context provider
  - Tool handler
status: active
capabilities:
  - CAP-TRANSPORT-mcp
---

# [UC-invoke-confirmed-tool] Invoke an MCP tool that requires confirmation

## 1. Goal

An authenticated MCP client needs the result of a confirmed operation. The published tool requires a
scope, confirmation and an idempotency key. It declares an output model and uses no audit hook.

## 2. Main success scenario

1. The MCP client submits arguments for a discovered tool (`CAP-TRANSPORT-mcp#discovery`).
2. The server requests caller context from the host (`CAP-TRANSPORT-mcp#trusted-context`).
3. The registry checks scope, confirmation and key before validating input (`CAP-TRANSPORT-mcp`).
4. The handler receives the trusted context separately from validated input (`CAP-TRANSPORT-mcp#handler-invocation`).
5. The server returns the validated result (`CAP-TRANSPORT-mcp#result-schema`).

```mermaid
sequenceDiagram
    participant C as MCP client
    participant S as Server and registry
    participant P as Host context provider
    participant H as Tool handler
    C->>S: 1. Tool name and arguments
    S->>P: 2. Request caller context
    P-->>S: Trusted context
    S->>S: 3. Authorize and validate
    S->>H: 4. Context and validated input
    H-->>S: Application result
    S-->>C: 5. Validated result
```

## 3. Extensions

- **3a.** Missing scope, confirmation or key ends the call at the first failed check.
- **3b.** Invalid input ends the call with `MCP_INVALID_ARGUMENTS`.
- **4a.** The handler reports an application error. The server returns it to the client.
- **3c, 4b, 5a.** Unexpected validator or handler failures and invalid output end the call with `MCP_TOOL_FAILED`.

## 4. Postconditions

Success delivers the advertised result. Refusal at step 3 leaves the handler uncalled.
Later failures can leave application changes in place.

## 5. Acceptance criteria

| Covers | Given | When | Then |
| --- | --- | --- | --- |
| Main | Host confirms this tool and supplies scope and key | The client submits valid input | The client receives the result for the host-supplied identity. |
| 3a | Missing scope, confirmation for another tool or empty key | The client sends malformed input | The registry reports the first unmet invocation requirement before input errors. |
| 3b | All permissions granted | The client omits a required argument | The error identifies that argument. |
| 4a | Application conflict | The handler raises an advisory | The client receives the conflict code and advisory. |
| 3c, 4b, 5a | Broken validator, unexpected handler exception or malformed output | The client invokes the tool | The client sees a generic failure without private details. |
