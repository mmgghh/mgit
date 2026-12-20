# AGENTS.md

## Purpose
`mgit` is a Python CLI wrapper around the system `git` binary: rich log
search/filtering, a git-flow branch model, and safety-railed merge, rebase,
cherry-pick, revert, stash, and conflict helpers. An optional Textual TUI
provides Run/Status/Conflicts/Branches/Log tabs. Diffs can be rendered through
an external `delta` binary when installed.

## Stack
- Python `>=3.11` (`.python-version`: `3.11.13`); setuptools `src/` layout.
- Runtime deps (`pyproject.toml`): `typer>=0.12`, `rich>=13.0`.
- Optional extras: `tui` (`textual>=0.60`), `dev` (`pytest-asyncio>=0.24`).
- Tests: `pytest` with `testpaths = ["tests"]` and `asyncio_mode = "auto"`.
- No lockfile, CI config, linter/typechecker config, or task runner config.

## Commands
- Install editable, optionally with extras: `pip install -e .` or
  `pip install -e ".[tui,dev]"` (README; extras declared in `pyproject.toml`).
- Run: `mgit --help` or `mgit <group> --help` (console script
  `mgit = "mgit.cli.main:main"`).
- Test: `GIT_EDITOR=true pytest` from the repo root; single test:
  `GIT_EDITOR=true pytest tests/test_config.py::test_load_config_defaults`.
  In non-interactive shells `tests/core/test_merge_rebase.py::test_rebase_continue_after_resolving`
  fails if the editor is unset or `GIT_EDITOR=false`.
  `pytest` is not declared in any extra (install it separately); `tests/tui/`
  requires `textual` from the `tui` extra; `delta` is optional and its tests
  skip when absent.
- Lint/typecheck: none configured — do not claim lint or type checks passed.

## Repository layout
- `src/mgit/cli/main.py` — Typer app and top-level command/group registration;
  `main()` converts `GitCommandError` into a clean stderr message and non-zero exit.
- `src/mgit/cli/*_cmds.py` — thin Typer command handlers and subgroups
  registered in `main.py`.
- `src/mgit/cli/console.py` — shared rich consoles, raw output, diff emission.
- `src/mgit/core/` — business logic (branches, flow, log search, merge/rebase,
  conflicts, stash, sync, remotes, tags, nuke, status, repo info, commits).
- `src/mgit/git/` — subprocess boundary: `runner.py` (`run`, `run_bytes`,
  `GitCommandError`), `repo.py` (repo/ref/state queries), `delta.py` (optional
  external delta rendering).
- `src/mgit/config.py` — TOML config defaults and I/O: global
  `~/.config/mgit/config.toml`, per-repo `.mgit.toml`.
- `src/mgit/tui/` — optional Textual app (`app.py`), views, run-form helpers,
  diff widget.
- `tests/` — mirrors packages (`cli/`, `core/`, `git/`, `tui/`, config tests);
  `tests/conftest.py` builds real temp git repos/remotes/conflict states.
- `old/`, `.superpowers/`, `docs/superpowers/` — legacy/planning artifacts; do
  not add or commit `docs/superpowers` (or similar plan/plugin docs).

## Conventions and gotchas
- Shell out to `git` only through `mgit.git.runner.run` / `run_bytes`; core
  modules return/raise `GitCommandError`, and the CLI boundary handles display.
  Keep CLI handlers thin wrappers around `core/`.
- Use `from __future__ import annotations` and modern union syntax (`str | None`).
- Rich markup safety: escape dynamic values with `esc(...)` when markup is
  enabled; print raw git output/diffs/logs with `markup=False` or `emit_raw` so
  bracketed text (e.g. `list[str]`, commit messages with `[bug]`) is preserved.
- Keep the TUI optional: import `textual` lazily inside commands/TUI modules so
  core CLI works without the `tui` extra.
- Conflict continue helpers in `core/conflicts.py` pass `GIT_EDITOR=true`
  (`_NO_EDITOR`) so captured git continuations never launch an editor; preserve this.
- `mgit config set` writes strings; read booleans via `config.get_bool` (handles
  `false`/`0`/`no`/`off`/empty). `diff.side_by_side` defaults on and falls back
  to the default on unreadable config.
- `MGIT_SHOW_GIT_COMMAND=1` echoes git invocations to stderr (diagnostic; TUI Run
  sets it along with `FORCE_COLOR=1`). Diff TTY detection intentionally uses
  `sys.stdout.isatty()` rather than rich's terminal detection.
- Real `git` is required on PATH for both runtime and tests; `delta` is optional
  (its tests skip when absent).
- Unknown/legacy `ignore_me` directories must not be scanned or read.

## Verification checklist
- `GIT_EDITOR=true pytest` passes; `tests/tui/` needs `textual`, and
  `tests/git/test_delta.py`'s `needs_delta` tests skip when `delta` is absent.
- For CLI changes, check `mgit --help` and the affected `<group> --help`.
- Keep changes minimal; remind the user about commit/push when changes are done.
