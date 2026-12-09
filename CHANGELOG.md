# Changelog

All notable changes to this package are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Fixed

- **The CLA check can no longer leave a pull request waiting forever.** Since
  2026-12-02 GitHub blocks `pull_request_target` by default in public
  repositories, so the CLA run ended in `startup_failure`: no jobs, no logs,
  and a required check that never reports does not fail a pull request, it
  stalls it. `recheck` could not clear it either, because it only re-ran runs
  whose conclusion was `failure`. The `recheck` path now publishes the `CLA`
  commit status itself and re-runs `startup_failure`, `cancelled` and
  `timed_out` runs as well.
- `CONTRIBUTING.md` cloned the fork from `langchain-vericto`, the
  repository's former name; it is `vericto/langchain` now, so the copied
  command landed in a directory that did not match. The package itself is
  still published as `langchain-vericto`.
- `README.md` described `make lint` as ruff and mypy only; it also runs the
  import-rule check, which is what fails first when an import is added in the
  wrong place.

### Added

- `startup-failure-guard.yml`: a daily job that fails when any workflow run in
  this repository ended in `startup_failure`, so a trigger the organisation's
  Actions event policy does not allow is noticed the next day instead of after
  days of silently blocked pull requests.

## [0.1.1] - 2026-12-09

**Republished.** `langchain-vericto` 0.1.0 was uploaded to PyPI on 2026-11-15
and disappeared from the index on 2026-12-07, together with the other two
Vericto Python packages: `pypi.org/simple/langchain-vericto/` returns 404, which
is a deleted project and not a quarantined one. PyPI never lets a filename be
reused, even after a project is deleted and recreated, so 0.1.0 cannot be
uploaded again. No change to the integration.

## [0.1.0] - 2026-11-15

First release.

### Added

- `VerictoSQLCheck`, a LangChain tool (`BaseTool`, typed `args_schema`, sync and
  async) that checks a SQL statement with Vericto without running it and returns
  a structured verdict as JSON: `decision`, `allowed`, `blocked`, `rule_codes`,
  `messages`, `suggested_fix`, `findings`, `rewritten_query`, provenance (`mode`,
  `engine_version`, `ruleset_version`, `event_id`) and a `summary` for the model.
  With a `ToolCall`, the `ToolMessage` carries the verdict dict as its
  `artifact`. `VerictoSQLCheck.from_database(db)` shares a database's guard and
  dialect.
- `VerictoSQLDatabase` (extra `sql`), a `langchain_community` `SQLDatabase` that
  checks every statement before it runs (`run`, `run_no_throw`,
  `SQLDatabaseToolkit`, `QuerySQLDatabaseTool`) in the engine's dialect, and
  refuses blocked ones with a message naming the rule and the suggested fix
  (`on_block="return"`, default) or `vericto.VerictoBlocked` (`"raise"`). Built on
  the Vericto SDK's `vericto.langchain` integration.
- Offline mode (`offline=True` or `VERICTO_OFFLINE=1`): the standard rules of the
  local engine in the Vericto CLI 2.1.0+, no account, no network. Online mode
  (`VERICTO_API_KEY`, `VERICTO_DATABASE_ID`): your workspace's rules through the
  Vericto Runtime API.
- `fail_mode="closed"` by default for both classes; `"open"` and `None`
  (`VERICTO_FAIL_MODE`) are opt-in.
- LangChain standard tests (`langchain-tests` 1.1.9): `ToolsUnitTests` and,
  offline against the real engine, `ToolsIntegrationTests`.
