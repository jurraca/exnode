# Command-line reference

## Commands

| Command | Purpose |
|---|---|
| `mix exnode.node` | Run a node until it stops. |
| `mix exnode.reconsider` | List or clear quarantined blocks and a shadow-divergence halt. |
| `mix exnode.restore` | Restore a dirty or faulted store from its latest quiescent snapshot. |

Use `mix help exnode.node`, `mix help exnode.reconsider`, and
`mix help exnode.restore` for the command documentation shipped with the Mix
tasks. Their ExDoc pages are `Mix.Tasks.Exnode.Node`,
`Mix.Tasks.Exnode.Reconsider`, and `Mix.Tasks.Exnode.Restore`.

A reproducible release provides `bin/exnoded`, `bin/exnode-reconsider`, and
`bin/exnode-restore` with the corresponding options; see
[Installation](../installation.md#reproducible-release). Startup examples are in
[Getting started](../getting-started.md), and recovery procedures are in
[Operation](../operation.md).

## Common node options

| Option | Meaning |
|---|---|
| `--chain` | `mainnet`, `testnet`, `testnet4`, `signet`, `regtest` |
| `--connect host:port` | connect only to these peers (repeatable) |
| `--assumevalid <hash>\|0` | as Core's `-assumevalid`; `0` checks every script |
| `--shadow` | cross-check every block with Core's engine |
| `--dbcache <MiB>` | coin cache size |
| `--prefetch <blocks>` | prevout preparation depth; `0` disables it (default 8) |
| `--datadir-cold <dir>` | inputs and witnesses on a second disk |
| `--prune-witness` | keep witness data for the last 288 blocks only |
| `--rpcport`, `--rpcuser`, `--rpcpassword` | JSON-RPC (cookie auth by default) |
| `--blockfilterindex`, `--peerblockfilters` | BIP158 index, BIP157 serving |
| `--indexscripthash`, `--restport <port>` | address index, Esplora REST API (no auth; keep it local) |
| `--no-v2transport` | disable BIP324 |

This table is the common-option summary, not the complete flag list.
`Mix.Tasks.Exnode.Node` documents the full startup surface and constraints.
Script-engine selection is explained in [Script engines](../script-engines.md);
RPC and REST exposure is covered in [JSON-RPC](rpc.md) and [REST](rest.md).
