# exnode

A Bitcoin full node written in Elixir/OTP.

> **Status: experimental. Do not use it in production.**

## About

`exnode` is a Bitcoin node: it downloads and validates Bitcoin blocks, selects the chain with the most proof of work, and maintains the mempool and historical chain data. It relays blocks and transactions and exposes chain data to applications through JSON-RPC and REST interfaces. Elixir/OTP coordinates networking, validation, storage, script execution, and optional indexes. [Architecture](docs/architecture.md) explains how these components fit together.

exnode keeps chain history in append-only segments and RocksDB indexes rather
than Core's separate raw-block, undo, and UTXO databases. See
[Storage](docs/storage.md) for the archive model, reorg behavior, durability,
and hot/cold storage.

Script execution is pluggable. The default is Bitcoin Core v32.1's
libbitcoinkernel through `Exnode.Kernel`; pure-Elixir and optional
libbitcoin-system engines are also available. See
[Script engines](docs/script-engines.md).

## Install

Source builds require Erlang/OTP 28, Elixir 1.19, CMake, a C compiler, and the
pinned Bitcoin Core v32.1 checkout. A Docker-based reproducible Linux release
build is also provided. See [Installation](docs/installation.md) for the exact
build commands, optional interoperability and script-engine dependencies, and
release contents.

Elixir 1.20 and OTP 29 are recommended.

## Basic usage

Start a testnet4 node from a source checkout:

```sh
mix exnode.node --chain testnet4 --datadir ~/exnode-testnet4 --listen 48333
```

For mainnet:

```sh
mix exnode.node --chain mainnet --datadir ~/exnode --listen 8333
```

`--datadir` is the parent of the network directory. Starting again with the same
datadir resumes the existing chain. `mix help exnode.node` lists all startup
options; the [command-line reference](docs/reference/cli.md) summarizes the
common flags. See [Getting started](docs/getting-started.md) for validation
options and first-run behavior, and [Operation](docs/operation.md) for indexes,
monitoring, recovery, and service exposure.

## Documentation

| Area | Guides |
|---|---|
| Get started | [Installation](docs/installation.md), [Getting started](docs/getting-started.md), [Operation](docs/operation.md) |
| Design | [Architecture](docs/architecture.md), [Storage](docs/storage.md), [Script engines](docs/script-engines.md) |
| Reference | [Compatibility](docs/compatibility.md), [CLI](docs/reference/cli.md), [JSON-RPC](docs/reference/rpc.md), [REST](docs/reference/rest.md) |
| Development | [Testing](docs/development/testing.md), [Fuzzing and vectors](docs/development/fuzzing-and-vectors.md), [Contributing](docs/development/contributing.md) |

The generated ExDoc site also includes every implementation module and Mix task.
Modules are grouped for navigation, not filtered by public-API stability.

## License

MIT; see [LICENSE](LICENSE). Test vectors, generated seed data and ported logic
from Bitcoin Core are covered by Core's MIT license, reproduced there. See
[Fuzzing and vectors](docs/development/fuzzing-and-vectors.md#provenance-and-licensing)
for provenance.
