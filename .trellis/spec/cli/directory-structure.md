# CLI Directory Structure

## Repository layout

```text
.
├── zsh-z.plugin.zsh       # main runtime, command, hooks, ZLE widget, unload
├── _zshz                  # zshcompsys completion function
├── README.md              # user-facing installation, options, settings, history
├── LICENSE                # MIT license
├── img/                   # README images and badges
├── tests/                 # test runner, helpers, test_*.zsh, stress script
├── .github/workflows/     # CI matrix for supported Zsh/platforms
└── .trellis/              # AI/Trellis knowledge and task records
```

This is the layout confirmed by the current checkout. There is no `src/`,
`lib/`, `bin/`, service directory, generated application directory, vendor
tree, package manifest, or build directory.

## Where changes belong

- Put runtime behavior in `zsh-z.plugin.zsh`. Keep the public command at
  `zshz()` and keep helpers close to the state they consume. The existing
  nested helpers include `_zshz_add_or_remove_path`, `_zshz_update_datafile`,
  `_zshz_find_matches`, and `_zshz_output`.
- Put completion-only behavior in `_zshz` or in the completion section of the
  plugin. `_zshz` must remain beside the plugin because the plugin adds its
  directory to `fpath` and the `#compdef` file is loaded by zshcompsys.
- Put a behavior regression in the smallest relevant `tests/test_*.zsh` file;
  use `tests/test_helpers.zsh` for shared assertions and fixtures.
- Update `tests/TESTS.md` when a new test file or a non-obvious platform rule
  is introduced. Update `README.md` only for user-visible options, migration,
  compatibility, or installation behavior.
- Keep `.trellis/spec/`, `.trellis/tasks/`, and `.trellis/workspace/` as
  knowledge artifacts. They must not be sourced by the plugin.

## Naming and boundary rules

- Test functions are named `test_*` and are collected by `tests/run.zsh`.
- Runtime functions use the `_zshz_` prefix except for the public `zshz`
  command and the documented `zsh-z_plugin_unload` hook.
- Do not introduce a backend/frontend/service abstraction for code that has no
  consumer in this repository. The current module boundary is the shell
  plugin, its completion function, and its tests.

## References

- `zsh-z.plugin.zsh:271-1577` — command and runtime helpers.
- `zsh-z.plugin.zsh:1588-1889` — hooks, completion widget, and unload.
- `_zshz:1-45` — completion entry point.
- `tests/run.zsh:1-179` — test discovery and isolation.
