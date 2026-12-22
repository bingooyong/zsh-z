# CLI Quality Guidelines

## Confirmed implementation style

- Keep the runtime dependency footprint inside Zsh. The plugin prefers
  `zsh/files`, `zsh/system`, `zsh/datetime`, and `zsh/zselect`, with explicit
  fallbacks to `chmod`, `chown`, `mv`, `rm`, and `sleep` where modules are
  unavailable. Test helpers may use external tools; that does not make them
  runtime dependencies.
- Use `emulate -L zsh` or `setopt LOCAL_OPTIONS` at boundaries that need it,
  and preserve caller options. The main command deliberately avoids
  `emulate -L zsh` because it would alter `PUSHD_IGNORE_DUPS`; keep that local
  exception documented if touching it.
- Keep global state in the existing `ZSHZ` associative array or documented
  `ZSHZ_*` variables. Nested helpers may use the command's local parsed state.
- Preserve literal path bytes and quote paths at every glob, associative-array,
  redirection, `mv`, `rm`, and `chown` boundary.
- Keep the two frecency/list implementations in sync: `_zshz_find_matches()`
  and the bare-list fast path intentionally duplicate the ranking formula.

## Forbidden changes without explicit compatibility work

- Do not replace the `path|rank|epoch` file with a new schema or remove the
  legacy `_Z_*` variables.
- Do not add a package manager, runtime service, database server, or network
  dependency to this plugin-only repository.
- Do not remove Zsh 4.3.11 fallbacks, Cygwin/MSYS behavior, `NO_CLOBBER`
  handling, owner-mode symlink checks, stable lockfiles, or the `&!` prompt
  write without updating the compatibility matrix and tests.
- Do not weaken tests by deleting assertions, suppressing stderr, or skipping a
  capability check merely to obtain a green run.

## Required validation

For runtime changes, run at least:

```sh
zsh -n zsh-z.plugin.zsh
zsh -n _zshz
zsh tests/run.zsh
```

Use `ZSHZ_HEAVY_TESTS=1` for the CI-equivalent scale cases. A test is failed
when its function returns non-zero or emits any stderr. Changes to locking,
permissions, path canonicalization, strict options, completion, unload, or
platform fallbacks require the corresponding focused test file plus the full
runner.

## Review focus and risk

The high-risk areas are the read-modify-write path, lock release, secure
temporary files, owner/symlink checks, `__zshz_realpath()` on missing paths,
background `precmd`, completion ownership, and cross-platform capability
branches. Treat README performance figures and changelog entries as historical
claims, not as fresh benchmark evidence.
