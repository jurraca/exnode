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

## Basic node options

| Option | Default and meaning |
|---|---|
| `--chain <name>` | `mainnet`; one of `mainnet`, `testnet`, `testnet4`, `signet`, `regtest`. |
| `--datadir <dir>` | `~/.exnode`; the parent of the network-specific data directory. |
| `--listen <port>` | Listener off; `0` binds a free port. |
| `--connect <host[:port]\|[ipv6]:port>` | Repeatable; use only the listed outbound peers. An omitted port uses the chain default. Incompatible with `--noconnect`. |
| `--max-connections <n>` | `200`; startup is refused if the file-descriptor budget is insufficient. |

## Validation and script execution

| Option | Default and meaning |
|---|---|
| `--assumevalid <64-hex-hash\|0>` | Chain default; `0` verifies every script as new blocks arrive, without retroactively revalidating the existing datadir. |
| `--script-engine <kernel\|bitcoin-script\|libbitcoin-system>` | `kernel` unless application configuration overrides it. Startup refuses an unavailable engine. |
| `--script-workers <n>` | Scheduler-derived automatic cap for block and mempool script jobs; explicit values must be at least `1`. |
| `--shadow` | Off; cross-check with Core's chainstate engine in a separate OS process. |
| `--no-halt-on-divergence` | Divergence halts connection by default; this disables that halt. |

See [Script engines](../script-engines.md) for engine dependencies, execution
models, and the relationship between engine selection and shadow validation.

## Peers and serving

| Option | Default and meaning |
|---|---|
| `--peertimeout <seconds>` | `60`; integer at least `1`. Bounds version-handshake and initial send/receive progress, not continuing inactivity. |
| `--serve-headers` / `--no-serve-headers` | Header serving is on; the negative form disables `getheaders` responses. |
| `--no-v2transport` | BIP324/v2 transport is on; this disables it. |

## Storage

| Option | Default and meaning |
|---|---|
| `--datadir-cold <dir>` | Unset; places input and witness segments on another disk. |
| `--prune-witness` | Off; retain witness data only for the last `288` blocks. |
| `--dbcache <MiB>` | `450`; coin-cache budget, not a limit on total node memory. |
| `--prefetch <blocks>` | `8`; prevout-preparation depth. `0` disables prefetch. |

## Services

| Option | Default and meaning |
|---|---|
| `--rpcport <port>` | RPC is enabled on the chain's default port; this overrides the port. |
| `--norpc` | Disables JSON-RPC. |
| `--rpcuser`, `--rpcpassword` | Add a Basic Auth credential; cookie authentication remains enabled. Set both. |
| `--blockfilterindex` | Off; build the BIP158 basic-filter index. |
| `--peerblockfilters` | Off; serve BIP157 filters and implicitly enable the block-filter index. |
| `--indexscripthash` | Off; build the scripthash-history index required by every `/address` and `/scripthash` REST route. |
| `--restport <port>` | Off; serve unauthenticated Esplora-style REST on loopback by default. Only address/scripthash routes require the scripthash index. |

See [JSON-RPC](rpc.md) and [REST](rest.md) for authentication, method and route
surfaces, index requirements, and exposure constraints.

## Advanced options

`Mix.Tasks.Exnode.Node` documents additional sync and milestone options
(`--sync-mode`, `--milestone`, `--milestone-skip-witness`,
`--bulk-milestone-ibd`), proxy and network-selection options (`--noconnect`,
`--proxy`, `--onion`, `--no-proxyrandomize`, `--onlynet`), ban and ASMap options
(`--ban`, `--bantime`, `--banlist`, `--asmap`), JSON status output
(`--status-file`), and storage/runtime tuning (`--kv-cache-mib`,
`--batch-blocks`, `--batch-mib`, `--snapshot-every`,
`--chain-state-heap-mib`, `--decode-budget-mib`).

Test-only switches and options whose supported status is unresolved are
intentionally omitted from this public quick reference.

## Recovery options

| Command | Options and precautions |
|---|---|
| `mix exnode.reconsider` | `--all`, `--clear-halt`, or positional block hashes. Run with the node stopped; restore a dirty or faulted store first and clear marks only after addressing their cause. |
| `mix exnode.restore` | `--datadir-cold <dir>` selects cold storage. `--force-from-snapshot` is only for a confirmed non-media fault; it cannot repair damaged media or corrupted SST/segment data. Run with the node stopped. |

See [Operation](../operation.md) for snapshot limitations, quarantine, and
recovery procedures.
