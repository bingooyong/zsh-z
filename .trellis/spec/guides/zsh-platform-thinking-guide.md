# Zsh and Platform Thinking Guide

Use this checklist before changing runtime code in this repository. It points
to the concrete contracts in `spec/cli/` and `spec/testing/`.

## Before changing a write or path

- [ ] Does the change preserve `path|rank|epoch` and the legacy `_Z_*` names?
- [ ] Is the path quoted through globbing, associative-array, redirection,
      rename, ownership, and cleanup operations?
- [ ] Is the read performed after the lock is acquired?
- [ ] Does every failure release the flock or fallback lock and remove the
      temporary file without reporting success?
- [ ] Does owner mode reject user-controlled symlinks before privileged writes?
- [ ] Does the behavior still work with `NO_CLOBBER`, `NO_UNSET`, and Zsh
      4.3.11's missing module/builtin fallbacks?

Read `cli/data-and-concurrency.md` and `cli/error-handling-and-security.md`.

## Before changing prompt or completion behavior

- [ ] Will `precmd` remain disowned, quiet, and best-effort?
- [ ] Does a successful `-x` stay removed until `chpwd` runs?
- [ ] Does completion preserve the saved Tab binding and plugin ownership?
- [ ] Does unload remove only state this plugin created?
- [ ] Does `COMPLETE_ALIASES` still have a first-Tab registration path?

Read `cli/completion-and-lifecycle.md` and the focused hook/completion/unload
tests before editing.

## Before claiming verification

- [ ] Run the local syntax checks and `zsh tests/run.zsh`.
- [ ] Use `ZSHZ_HEAVY_TESTS=1` for scale-sensitive changes.
- [ ] Distinguish a capability skip from a pass, and local evidence from remote
      CI or a user's plugin-manager environment.

Read `testing/runner-and-ci.md` for the runner contract.
