---
id: UC-create-with-hooks
title: Create a record with ordered hooks
summary: "A calling use case creates one record through a service that runs two hooks around a repository write."
area: layer
primary_actor: Calling use case
supporting_actors:
  - Repository
status: active
capabilities:
  - CAP-LAYER-create-hooks
---

# [UC-create-with-hooks] Create a record with ordered hooks

## 1. Goal

A calling use case applies two hooks to one create request in its open session.
The service declares A before B. Both contexts propagate errors.

## 2. Main success scenario

1. The caller supplies the session, input and context.
2. The service checks hook declarations before caller data (`CAP-LAYER-create-hooks#hook-configuration`, `CAP-LAYER-create-hooks#caller-context`).
3. The service enters A then B (`CAP-LAYER-create-hooks#enter-contexts`).
4. A and B prepare fields in order (`CAP-LAYER-create-hooks#prepare-fields`).
5. The service requests one repository write (`CAP-LAYER-create-hooks`).
6. B then A process the model (`CAP-LAYER-create-hooks#transform-result`).
7. The service exits B then A (`CAP-LAYER-create-hooks#exit-contexts`).
8. The caller receives the final model.

```mermaid
sequenceDiagram
    participant S as Service
    participant A as Hook A
    participant B as Hook B
    participant R as Repository
    S->>A: 3. Enter
    S->>B: 3. Enter
    S->>A: 4. Prepare fields
    S->>B: 4. Refine fields
    S->>R: 5. Create
    R-->>S: 5. Model
    S->>B: 6. Post
    S->>A: 6. Post
    S->>B: 7. Exit
    S->>A: 7. Exit
```

## 3. Extensions and acceptance criteria

| Covers | Given | When | Then |
| --- | --- | --- | --- |
| Main | A sets a field | B replaces it | The repository receives B's value once. A processes B's result last. |
| 2a | B requires `user_id` but the model omits it | The caller supplies an otherwise valid empty context | `HookContextKeyMissingError` (`HOOK_CONTEXT_KEY_MISSING`) precedes hook entry and any write. |
| 2b | All hook keys are declared | The caller supplies an unknown key | `ValueError` precedes hook entry and any write. |
| 3a, 4a | A entered | B fails during entry or preparation | No write occurs. B exits before A only if B entered successfully. |
| 5a | Both hooks entered | The repository raises | Neither post hook runs. B exits before A. |
| 6a | The write returned a model | B fails during post-processing | A skips post-processing. B exits before A. |

## 4. Postconditions

The caller receives the final model or the propagated error after all entered contexts unwind.
The session owner decides whether to commit.
