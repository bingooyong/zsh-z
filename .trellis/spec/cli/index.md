# Zsh-z CLI Plugin Guidelines

This repository is a single-package Zsh plugin. The runtime is not a web
backend or frontend: the public boundary is a Zsh command/alias, shell hooks,
completion functions, environment variables, and a per-user flat file.

## Spec index

| Guide | Purpose |
|---|---|
| [Directory structure](./directory-structure.md) | Real repository boundaries and where changes belong |
| [Data and concurrency](./data-and-concurrency.md) | `~/.z` format, ranking, locking, atomic writes, and compatibility |
| [Error handling and security](./error-handling-and-security.md) | Return behavior, permissions, owner mode, symlink checks, and strict options |
| [Completion and lifecycle](./completion-and-lifecycle.md) | Hooks, completion, plugin ownership, and unload behavior |
| [Quality guidelines](./quality-guidelines.md) | Zsh compatibility, safe shell patterns, and review requirements |

## Confirmed architecture

- `zsh-z.plugin.zsh` contains the command and all runtime helpers. The main
  entry point is `zshz()`; helpers are nested where they need the command's
  parsed state.
- `_zshz` is the only completion file. It calls `zshz --complete` and formats
  the returned paths for `compadd`.
- `tests/` is the only automated test layer. There is no service process,
  HTTP/RPC/MQ interface, SQL database, package manager, or frontend source
  tree in this checkout.
- `.trellis/` contains project knowledge and workflow state. It is not part of
  the runtime plugin and must not be imported by Zsh code.

## Evidence boundary

The statements above are confirmed by `README.md`, `zsh-z.plugin.zsh`, `_zshz`,
`tests/run.zsh`, and `.github/workflows/test.yml`. Actual user configuration,
plugin-manager load order, and the latest remote CI result remain unknown and
must be checked when a task depends on them.
