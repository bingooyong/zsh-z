# Bootstrap research record

Date: 2026-12-13

## Evidence sources inspected

- `README.md`: installation, user command options, settings, migration format,
  compatibility history, performance claims, and completion caveats.
- `AGENTS.md`: repository safety boundary and Trellis workflow requirements.
- `zsh-z.plugin.zsh`: runtime entry point, helpers, file format, matching,
  locking, permissions, owner mode, hooks, completion, and unload behavior.
- `_zshz`: zshcompsys completion function and `compadd` contract.
- `tests/run.zsh`, `tests/test_helpers.zsh`, `tests/TESTS.md`, and all
  `tests/test_*.zsh`: isolation, assertion behavior, regression boundaries,
  platform skips, and focused examples.
- `.github/workflows/test.yml`: CI platforms and supported Zsh floor.
- Top-level file scan: no package manifest, application build file, service,
  frontend source tree, database schema, deployment workflow, or generated
  runtime directory was found.

## CONFIRMED

- The project is a single-repository, pure Zsh CLI plugin. Runtime state is a
  per-user `~/.z` flat file plus shell state.
- The public interfaces are the `z`/`ZSHZ_CMD` alias, `zshz` options, documented
  `ZSHZ_*` variables and legacy `_Z_*` variables, `precmd`/`chpwd` hooks,
  zshcompsys completion, and the compatible `path|rank|epoch` file format.
- Writes are lock/read/modify/write/secure-temp/replace/release operations;
  automatic `precmd` writes run disowned and best-effort.
- Zsh 4.3.11 is the supported floor. Module fallbacks, strict shell-option
  behavior, Cygwin/MSYS differences, permission `0600`, `ZSHZ_OWNER`, and
  symlink checks are part of the tested compatibility contract.
- The test runner isolates each test's database and treats any stderr as a
  failure. CI exercises modern Linux/macOS, built Zsh 4.3.11, MSYS2, and Cygwin.

## INFERRED

- There is no separate backend/frontend architecture; Trellis's generated
  layers were template defaults and did not correspond to runtime modules.
- The most change-sensitive areas are the write path, path canonicalization,
  background prompt hook, completion ownership, unload, and capability-based
  platform branches. This follows repeated code comments and focused tests,
  not a current production incident.
- The flat-file and shell contracts are the only confirmed external boundary;
  no server-side API, RPC, MQ, or database integration is implied by the code.

## UNKNOWN

- The current user's actual `ZSHZ_DATA` location, plugin manager, `compinit`
  load order, and whether `ZSHZ_OWNER` is used.
- The latest remote CI result and behavior on platforms not represented by the
  workflow matrix.
- Any release or deployment process outside the repository; no release workflow
  was found during this scan.

## Examples carried into the long-term specs

- `tests/test_strict_options.zsh` covers `NO_CLOBBER`, `NO_UNSET`, and related
  caller options.
- `tests/test_owner.zsh` and `tests/test_permissions.zsh` cover privileged
  ownership, symlink rejection, file modes, and fail-closed writes.
- `tests/test_concurrency.zsh`, `tests/test_no_flock.zsh`, and
  `tests/test_external_writer.zsh` cover lock behavior and concurrent writers.
- `tests/test_complete_aliases.zsh`, `tests/test_unload.zsh`, and
  `tests/test_widget.zsh` cover completion and lifecycle ownership.
