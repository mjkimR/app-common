# Verify an app-common change

After [workspace setup](../../README.md#development), choose the [checks for your change](../../AGENTS.md#verification).
Run the [justfile](../../justfile) recipes from the repository root. For documentation, run
`just rules-check docs`. For changes to deployed rules, run `just rules-test` after syncing the bundle.

## Select checks

The [test runner](../../scripts/run-tests.sh) starts pytest separately for each package.
Choose a [test tier](../../README.md#test-tiers-and-source-layout) or pass a repository-relative path.
Combining a `TEST_TIER` filter with an explicit path exits with code `2`.

| What to verify | Example | Coverage limit |
| --- | --- | --- |
| Local behavior | `just test-integration app-testing-base` | SQLite leaves PostgreSQL locks and external services untested. |
| PostgreSQL locking | `just test-pg packages/prebuilt/app-prebuilt-outbox/tests/integration/test_skip_locked.py` | Requires Docker. This run excludes tests marked `docker`. |
| Object storage | `PYTEST_OPTIONS='-q -rs' just test-docker packages/adapters/app-file-storage/tests/integration` | Check the skip reasons. The [SeaweedFS fixture](../../packages/adapters/app-file-storage/tests/integration/conftest.py) can skip when Docker is unavailable. |
| Coverage gaps | `just test-cov app-prebuilt-outbox` | The report uses SQLite. Check locking separately on PostgreSQL. |

## Confirm the intended tests ran

Check the package name, pass count and skip reasons in the output or the full log linked by `devkit run`.
An empty tier or a fully deselected package can exit successfully.
For tests that read another connection's writes, check the [fixture contract](../capabilities/testing/)
in `CAP-TESTING-fixtures`.

## Inspect evidence for a capability rule

Limit each lookup to one package's tests. Set `PYTEST_ADDOPTS` inline for that command only.
Collecting multiple packages together can load the wrong `tests` module and produce
`RULE_EVIDENCE_UNCOLLECTED`.

```bash
PYTEST_ADDOPTS='packages/base/app-layer-base/tests' uv run --no-sync devkit docs show 'CAP-LAYER-command-transactions#nested-participation' --strict
```

Include every directory in the package's pytest `testpaths`, relative to the repository root.
For [app-tools](../../tools/app-tools/pyproject.toml), use
`PYTEST_ADDOPTS='tools/app-tools/tests tools/app-tools/src'` to collect the bundled rule tests under `src` too.

A positive `collected` count with `status=unlinked` means pytest found tests in that package
but none carried a matching `@pytest.mark.contract` marker. Paths in rule text are manual references.
Run the cited file with `just test packages/base/app-layer-base/tests/unit/test_application.py`.

## Check a release

Follow the [release checklist](../../README.md#releases). On a `v*.*.*` tag, check the
[frontend workflow](../../.github/workflows/ui.yml) separately. Its ESLint and template jobs run
independently of the [Python release workflow](../../.github/workflows/ci-cd.yml).
