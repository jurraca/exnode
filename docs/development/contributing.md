# Contributing

## Development workflow

Use [Installation](../installation.md) for the pinned Core and native build
setup, and [Testing](testing.md) for the full and interop test commands. The
[Architecture](../architecture.md), [Storage](../storage.md), and
[Script engines](../script-engines.md) guides describe the ownership,
durability, and validation boundaries that changes need to preserve.

## Documentation workflow

Public guides live in `docs/` and are registered in `mix.exs` through `extras`
and `groups_for_extras`. Module sidebar categories are configured with
`groups_for_modules`. Run `mix docs` after editing configuration or guides.

Maintainer working notes live separately in `docs-internal/`. Public guides
should describe verified behavior and user-relevant tradeoffs rather than
copying unresolved implementation notes wholesale.
