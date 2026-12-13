# Testing Guidelines

The project uses a Zsh-native test runner rather than a language package test
framework. The tests exercise the plugin in isolated temporary data stores and
cover shell-version and platform capability differences explicitly.

| Guide | Purpose |
|---|---|
| [Runner and CI](./runner-and-ci.md) | Local commands, isolation, assertions, and CI matrix |

No frontend, browser E2E, API integration, database integration, or RPC test
system exists in the current repository. Those areas are **not applicable**
unless the repository gains new code that establishes them.
