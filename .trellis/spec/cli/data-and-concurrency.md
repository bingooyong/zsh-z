# Data, Ranking, and Concurrency

## Persistent contract

The default data file is `~/.z`. `ZSHZ_DATA` selects another path and the
legacy `_Z_DATA` name remains supported. Each valid line is:

```text
/literal/path|rank|epoch_seconds
```

The format is compatible with `rupa/z` and can be shared with it. Paths are
stored as literal paths; malformed lines are discarded on read. Do not change
field order, separators, numeric meaning, or the default path without an
explicit compatibility plan.

Evidence: `README.md` migration section, `zsh-z.plugin.zsh` line parsing in
`zshz()`, `_zshz_update_datafile()`, and `tests/test_datafile.zsh`.

## Add and remove semantics

- `--add` canonicalizes the input with `${path:A}` by default, or lexical
  `${path:a}` when `ZSHZ_NO_RESOLVE_SYMLINKS` (or `_Z_NO_RESOLVE_SYMLINKS`) is
  set. It skips `$HOME` and every path under `ZSHZ_EXCLUDE_DIRS` (or the
  legacy exclusion variable), and rejects a path that is not a directory.
- Re-adding a path increments its rank and refreshes its timestamp. Existing
  entries whose directories disappeared are removed unless they are protected
  by `ZSHZ_KEEP_DIRS`.
- When the combined rank exceeds `ZSHZ_MAX_SCORE` (default `9000`), all ranks
  are multiplied by `0.99`; entries below rank `1` are then dropped.
- `-x` removes one canonical path and `-xR` removes it and descendants. The
  target may already be missing. Removing `/` recursively is a destructive
  whole-database operation and has a confirmation path in the command.
- After a successful removal, `DIRECTORY_REMOVED` prevents the next `precmd`
  from immediately re-adding the current directory; `chpwd` clears that flag.

## Query semantics

- Default matching is frecency: stored rank is weighted by age using the
  formula implemented in `_zshz_find_matches()` and mirrored in the bare-list
  fast path. `-r` selects rank and `-t` selects recency; the two are mutually
  exclusive except in completion mode.
- Spaces in a query become wildcard separators. `-c` anchors matches under the
  current directory, with a special case for `/`.
- Matching honors `ZSHZ_CASE=ignore` or `smart`; otherwise a sensitive match is
  preferred and an insensitive fallback is used. `ZSHZ_TRAILING_SLASH` changes
  the final path-element match rule.
- `-l` lists, `-e` echoes, and the default action changes directory. Common-root
  calculation and `ZSHZ_UNCOMMON` are observable behavior and are covered by
  dedicated tests.

## Write protocol

Every write is read-modify-write and follows this order:

1. Resolve and validate the data path.
2. Create the data file and stable `${ZSHZ_DATA}.lock` at mode `0600` when
   needed.
3. Acquire the lock before reading the current file.
4. Write a secured temporary file, then replace the data file atomically.
5. Apply `ZSHZ_OWNER` ownership rules and clean up the temporary file.
6. Release the lock in the `always` block on every exit path.

When `zsh/system` provides `zsystem flock`, `ZSHZ_LOCK_TIMEOUT` bounds lock
waits (default `1` second). Without it, the fallback uses atomic
`${datafile}.lock.d` creation, removes locks older than 30 seconds, and returns
status `2` on timeout. The permanent lock file is deliberately not deleted;
unlinking it would permit two inodes to be locked at once.

On Cygwin/MSYS, rename failures can be retried briefly with `zsh/zselect`.
The fallback must not turn a failed write into success or leave a temporary
file behind.

## Concurrent and automatic writes

`__zshz_precmd()` skips `$HOME`, excluded trees, and a just-removed directory,
then runs `zshz --add "$PWD"` as a disowned `&!` job. This is intentionally
best-effort and must not block or print asynchronous diagnostics into the
prompt. A foreground `z --add ...` remains the diagnostic path for users.

Do not move the read before lock acquisition, remove the stable lock, or make
the automatic hook foreground without evidence and cross-platform tests.

## No server-side persistence

There is no SQL database, network API, RPC, message queue, or deployment-side
state in this repository. The flat file and Zsh process state are the complete
confirmed persistence boundary.
