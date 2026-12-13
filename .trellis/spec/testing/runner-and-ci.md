# Test Runner and CI

## Local runner

The canonical command is:

```sh
zsh tests/run.zsh
```

`tests/run.zsh` sources the plugin once, sources `test_helpers.zsh` and every
`test_*.zsh`, collects `test_*` functions, sorts them by name, and executes
each function in a fresh temporary directory and subshell. It exports
`ZSHZ_DATA=$TESTDIR/.z`, captures stdout/stderr separately, and removes the
fixture directory after each test.

The runner fails when the function returns non-zero **or when stderr is
non-empty**. A test can be selected by glob, for example:

```sh
zsh tests/run.zsh 'test_concurrent_*'
zsh tests/run.zsh 'test_owner_*' 'test_permissions_*'
```

The runner fails if no tests are discovered or a requested pattern matches no
function. `ZSHZ_DEBUG=1` is set before sourcing so global/nested-variable
warnings are part of the contract. Tests use `_test_skip` for capability-based
skips, and a skip is reported rather than silently counted as a pass.

## Test areas

The current suite includes regression coverage for:

- add, remove, recursive remove, fallback-to-path, listing, common-root,
  frecency/rank/time matching, aging, case modes, uncommon mode, and tilde;
- malformed data, empty/missing files, special characters, Unicode, symlinks,
  legacy variables, strict shell options, emulation, and custom `ZSHZ_CD`;
- locking, concurrent writers, external writers, lock timeout, no-flock
  fallback, stale locks, tempfile cleanup, permission `0600`, chown, and
  fail-closed chmod;
- precmd/chpwd behavior, completion ordering, `COMPLETE_ALIASES`, ZLE widget
  parsing, fpath ownership, re-source, and unload behavior.

Use the corresponding `tests/test_*.zsh` file as the first regression location
for a change. Do not move an assertion to a broad smoke test when a focused
fixture already models the contract.

## CI matrix

`.github/workflows/test.yml` runs on pushes to `master`/`develop` and pull
requests:

- Ubuntu and macOS with system Zsh, syntax checks, and the heavy suite;
- an Ubuntu job that builds Zsh `4.3.11` from a SHA-256-pinned source archive
  and prepends it to `PATH` for child shells;
- MSYS2 and Cygwin Windows jobs with LF checkout settings and the heavy suite.

Capability-dependent tests may skip when `zsh/system`, POSIX mode bits, real
symlinks, or a usable pty are unavailable. MSYS2 and Cygwin are intentionally
different: Cygwin resolves the symlinks used by some tests, while stock MSYS2
may not. Do not convert a legitimate capability skip into an unconditional
assertion without checking the platform contract.

## Evidence limits

Local test results prove only the local interpreter and filesystem behavior.
They do not prove the latest remote CI run, a user's plugin-manager load order,
or production data compatibility beyond the file-format tests. Record those as
unknown until observed directly.
