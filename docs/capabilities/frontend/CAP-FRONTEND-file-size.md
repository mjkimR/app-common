---
id: CAP-FRONTEND-file-size
title: Svelte and TypeScript file size limits
summary: "Defines the shared ESLint preset's line counts, route limits, exclusions and single-file exceptions for frontend source."
area: frontend
status: active
usecases: []
entrypoints:
  - packages/tooling/eslint-config/structure.js
---

# [CAP-FRONTEND-file-size] Svelte and TypeScript file size limits

## 1. Summary

The shared ESLint preset caps route files at 200 counted lines. An exception for
`src/routes/(app)/projects/[id]/+page.svelte` can allow 230 lines while the neighboring
`i/+page.svelte` still fails at 201.

## 2. Scope and boundary

The preset configures parsers and `max-lines` relative to the frontend config. The project chooses
generated or vendored paths to ignore and reviews exceptions under the
[frontend guide](../../../tools/app-tools/src/app_tools/bundle/skills/app-common/references/ui/structure.md).

## 3. Business rules

1. **Source limits**: WHEN an included file has no exception, the preset MUST apply the first matching limit in the table below.
   `packages/tooling/eslint-config/tests/integration/structure.test.js`
2. **Exclusions**: The preset MUST exclude `**/*.{test,spec}.*`, `**/*.d.ts` and paths matching the caller's `ignores` from its size checks.
   `packages/tooling/eslint-config/tests/integration/structure.test.js`
3. **Line count**: The size check MUST skip blank lines and standalone JavaScript or TypeScript comments while counting Svelte markup and styles, including HTML and CSS comments.
   `packages/tooling/eslint-config/tests/integration/structure.test.js`
4. **Invalid exception**: IF an exception violates the input contract below, THEN `structure` MUST throw an `Error` identifying the file during configuration.
   `packages/tooling/eslint-config/tests/unit/structure.test.js`
5. **Literal path**: WHEN an exception is valid, the preset MUST apply its ceiling only to that file, treating SvelteKit group parentheses and parameter brackets literally.
   `packages/tooling/eslint-config/tests/integration/structure.test.js`
6. **Limit exceeded**: WHEN an included file exceeds its ceiling, ESLint MUST report a `max-lines` error.
   `packages/tooling/eslint-config/tests/integration/structure.test.js`

## 4. Interfaces and data contracts

Both `@app-common/eslint-config` and `@app-common/eslint-config/structure` export the named function
`structure({ ignores = [], exceptions = [] } = {})`. It returns an array of ESLint flat configuration objects.
`ignores` accepts an array of glob strings. The defaults include authored UI under `src/lib/components/ui/`.

| Source path | Maximum counted lines |
| --- | ---: |
| `src/routes/**/*.{ts,svelte}` | 200 |
| `src/**/*.svelte` | 500 |
| `src/**/*.ts`, including `.svelte.ts` | 400 |

Each entry in `exceptions` has three fields.

| Field | Accepted value |
| --- | --- |
| `file` | A unique, exact `src/` path ending in `.ts` or `.svelte`. Use forward slashes. Empty, `.` and `..` segments and the characters `\`, `*`, `?`, `{`, `}` and `!` are invalid. |
| `max` | A JavaScript safe integer strictly above the file's default limit. |
| `reason` | A string with at least one non-whitespace character. |
