---
id: CAP-AI-catalog
title: Typed AI catalog and embedding dimensions
summary: "Defines how app-ai-catalog resolves typed names for LiteLLM calls and determines embedding dimensions from metadata or a probe."
area: ai
status: active
usecases: []
entrypoints:
  - packages/adapters/app-ai-catalog/src/app_ai_catalog/models/client.py
  - packages/adapters/app-ai-catalog/src/app_ai_catalog/models/registry.py
  - packages/adapters/app-ai-catalog/src/app_ai_catalog/models/schemas.py
---

# [CAP-AI-catalog] Typed AI catalog and embedding dimensions

## 1. Summary

Looking up an embedding dimension can trigger a provider call. A successful probe supplies the size
for the model or route and all its aliases until the client reloads the catalog.

## 2. Scope and boundary

`AIClient` resolves typed names. The application supplies the catalog and selects collection members.
LiteLLM selects deployments and calls providers.

## 3. Business rules

1. **Alias validation**: IF an alias chain cycles, ends at an unknown name or resolves to a different type, THEN the registry MUST reject the catalog with `ValueError`.
   `packages/adapters/app-ai-catalog/tests/unit/models/test_registry.py`
2. **Catalog listing**: WHEN asked for a type, the catalog MUST list matching aliases, models and routes in ascending order by `(kind, name)`.
   `packages/adapters/app-ai-catalog/tests/unit/models/test_registry.py`
3. **Typed dispatch**: WHEN a valid alias is used for inference, the client MUST pass the resolved model or route name to LiteLLM.
   `packages/adapters/app-ai-catalog/tests/unit/models/test_client.py`
4. **Invalid target**: IF a requested name is unknown or resolves to the wrong operation type, THEN the client MUST raise `ValueError` before dispatch.
   `packages/adapters/app-ai-catalog/tests/unit/models/test_registry.py`
5. **Configured dimension**: WHEN an embedding target has one distinct `model_info.dimension` value, the client MUST return it without requesting an embedding.
   `packages/adapters/app-ai-catalog/tests/unit/models/test_client.py`
6. **Conflicting dimensions**: IF route deployments declare conflicting dimensions, THEN dimension lookup MUST raise `ValueError` before dispatch.
   Entrypoints: `packages/adapters/app-ai-catalog/src/app_ai_catalog/models/schemas.py`
7. **Dimension probe**: IF the embedding target has no declared or cached dimension, THEN the client MUST request an embedding for `"test"` under the resolved name.
   `packages/adapters/app-ai-catalog/tests/unit/models/test_client.py`
8. **Shared dimension**: WHEN a probe yields a nonempty first vector, the registry MUST reuse its length for later lookups by target name or alias.
   `packages/adapters/app-ai-catalog/tests/unit/models/test_registry.py`

## 4. Interfaces and data contracts

`AIClient.resolve_name(name, expected_type=None)` returns a model or route name.
`get_catalog(model_type)` returns `list[AICatalogItem]`. Collections are separate groups available through
`get_collection(name)` and `get_collections(model_type=None)`.

| Methods on `AIClient` | Target type | Result |
| --- | --- | --- |
| `completion`, `acompletion` | `llm` | Router response for `messages` |
| `embedding`, `aembedding` | `text-embedding` | Router response for `input` |
| `image_generation`, `aimage_generation` | `image-generation` | Router response for `prompt` |
| `get_embedding_dimension(name)`, `aget_embedding_dimension(name)` | `text-embedding` | Integer vector length |

Route lookup ignores deployments without a dimension. The client propagates request and extraction errors.
An empty first vector raises `ValueError`. A failed probe caches no size for that target.
A successful `reload()` replaces the registry from the same catalog path.
