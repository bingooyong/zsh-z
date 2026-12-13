# Error Handling and Security

## Return behavior

The plugin is sourced into an interactive shell, so configuration and runtime
errors must return from the function or source operation. They must not close
the caller's shell. The version check and invalid `ZSHZ_DATA` paths are tested
with sentinels after the failing call in `tests/test_config_errors.zsh`.

The automatic `precmd` child suppresses its own diagnostics. A direct command
such as `z --add ...` must still report a bad data path. This distinction is a
contract: do not globally silence errors or make the quiet marker leak into the
parent shell.

## Failure classes

- Invalid options print an error and usage and return non-zero.
- `-r` plus `-t` is rejected unless the call is completion-only.
- A bare filename in `ZSHZ_DATA`, a directory used as the data file, an
  unwriteable path, a failed ownership change, or a failed secure tempfile
  operation returns failure without publishing a partial database.
- A lock acquisition timeout returns `2`; other permission/ownership failures
  generally return non-zero (`1` in the documented paths). Automatic writes
  may swallow the output, but not the foreground return status.
- Empty, malformed, or missing data files are handled as empty state; malformed
  records do not become matches.

References: `zsh-z.plugin.zsh:zshz()`, `_zshz_add_or_remove_path()`, and the
config, datafile, and lock-timeout tests.

## File permissions and atomicity

- New data and lock files are created with `umask 077` and must be `0600`.
- On modern Zsh, `zf_chmod` secures the temporary inode. On Zsh 4.3.11, the
  umask subshell path is used. If securing the tempfile fails, the write fails
  closed and the old database remains in place.
- The normal path writes a temporary sibling and renames it into place. Docker
  bind-mounted data files use the special in-place path; owner mode uses
  `sysopen -o trunc,nofollow` when available and refuses the privileged write
  when it is not.
- Never add a write that truncates the live file before the new contents are
  ready, ignores chmod/chown status, or leaves a tempfile after failure.

## Privileged owner mode and symlinks

`ZSHZ_OWNER` (or `_Z_OWNER`) allows a root shell to maintain an unprivileged
user's data. Creation and successful writes chown both the data file and the
lock file. When owner mode is active, every symlink on the path is inspected
with `zstat -L`; links not owned by root are rejected, including parent
directories and the permanent lockfile. Without owner mode, ordinary symlink
dereferencing remains supported for synced storage.

Do not replace the ownership check with a simple final-component check and do
not follow a user-controlled link with root authority.

## Shell option isolation and quoting

Runtime functions use local options and support callers using `NO_UNSET`,
`NO_NOMATCH`, `WARN_CREATE_GLOBAL`, and `NO_CLOBBER`. The descriptor variable
`tmpfd` is explicitly unset before allocation so `NO_CLOBBER` cannot interpret
it as file descriptor `0`. Path fields are quoted for associative-array keys,
then written in the correct literal/quoted form; special characters including
spaces, brackets, glob characters, quotes, dollar signs, backslashes, and
Unicode are regression-tested.

Keep user shell options unchanged after a call. Do not use unquoted path data,
`eval`, or a math-context associative-array subscript for a path key.

## Logging and sensitive data

The plugin has no logging framework or log sink. User directory paths and the
contents of `~/.z` are sensitive local state. Diagnostics should be concise,
intentional, and written only for the foreground operation that needs them;
never add debug output to the automatic prompt path or print database contents
as a side effect of an error.
