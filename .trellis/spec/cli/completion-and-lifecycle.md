# Completion and Plugin Lifecycle

## Loading order and compatibility

The plugin requires Zsh `4.3.11` or newer. If the caller is emulating sh,
bash, or ksh, the file re-sources itself inside `emulate zsh -c` and preserves
the path with shell quoting. Do not assume a pure-Zsh caller or use syntax that
breaks the supported floor.

`_zshz` must be in the same directory as `zsh-z.plugin.zsh`. The plugin adds
that directory to `fpath` only when it is not already present, and records the
exact path it added. Completion still requires `compinit`/zshcompsys in the
user's shell setup.

## Public alias and hooks

The command is an alias named by `ZSHZ_CMD`, then legacy `_Z_CMD`, then `z`.
The plugin registers `__zshz_precmd` and `__zshz_chpwd` with `add-zsh-hook`.
Those hooks are part of the public lifecycle and must be removed by unload.

## `_zshz` completion contract

`_zshz` invokes `zshz --complete` and passes bare path results to `compadd`.
It displays `~` when `ZSHZ_TILDE=1`. Default completion is frecent order;
`ZSHZ_COMPLETION=legacy` selects the older alphabetical matching path.

The command's ZLE widget:

- saves the previous main Tab binding once;
- joins multiple search words with `*` while preserving options and `--`;
- avoids retriggering after an already-completed absolute path;
- dynamically registers the alias with `compdef _zshz` on first use when
  `COMPLETE_ALIASES` would otherwise bypass alias expansion;
- delegates to the saved binding after its preprocessing.

If a later plugin replaces Tab without invoking the saved widget, automatic
`COMPLETE_ALIASES` registration cannot run. The documented manual `compdef`
fallback remains valid.

## Unload ownership

`zsh-z_plugin_unload` removes only state owned by this plugin:

- its `precmd`/`chpwd` hooks;
- its ZLE widget and its Tab binding only when still bound to that widget;
- functions and the alias it defined;
- fpath entries it added, preserving plugin-manager entries;
- completion mappings it registered, preserving pre-existing mappings and the
  static `zshz` registration.

Re-sourcing is supported. Ownership records must survive a re-source so unload
does not strand the first fpath entry or remove another plugin's mapping.
The unload tests cover duplicate fpath entries, changed command names, and
reassigned completion mappings.

References: `zsh-z.plugin.zsh:1588-1889`, `_zshz`, `tests/test_complete_aliases.zsh`,
`tests/test_unload.zsh`, and `tests/test_resource.zsh`.
