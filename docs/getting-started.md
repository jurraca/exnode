# Getting started

exnode is experimental; use a test network while evaluating it.

## Start a node

Start a testnet4 node from a source checkout:

```sh
mix exnode.node --chain testnet4 --datadir ~/exnode-testnet4 --listen 48333
```

For mainnet:

```sh
mix exnode.node --chain mainnet --datadir ~/exnode --listen 8333
```

A packaged release built as described in [Installation](installation.md) uses
`bin/exnoded` with the same options.

## Data directory and resume

`--datadir` is the parent of the network directory: the mainnet command above
opens `~/exnode/mainnet/index` and `~/exnode/mainnet/archive`. Starting with the
same datadir resumes the existing chain.

Every `/address` and `/scripthash` REST route, including stats, history, and
UTXO routes, requires `--indexscripthash`. Block, transaction, mempool, and fee
routes do not. The index catches up from committed archive data, and a
successful address response does not prove that it has reached the chain tip.
See [REST](reference/rest.md) and [Operation](operation.md) for index readiness
and recovery behavior.

## Validation and startup options

Assumevalid skips eligible historical script checks while retaining non-script
checks. `--assumevalid 0` checks every script as blocks are validated; it does
not retroactively revalidate history already stored in the datadir.

`mix help exnode.node` provides command help. The
[command-line reference](reference/cli.md) collects supported startup, storage,
networking, and service flags; test-only and unresolved switches are omitted.
