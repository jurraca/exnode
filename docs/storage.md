# Storage and libbitcoin heritage

## An archive instead of a UTXO set

Bitcoin Core stores raw blocks (`blk*.dat`), undo data (`rev*.dat`) and a UTXO
database. exnode stores the chain once, split into parts:

- **Segments**: append-only files of outputs, inputs and witnesses. Blocks,
  outputs and inputs get increasing ids.
- **RocksDB index**: the tx index, block metadata, and spend records
  (`output id + spending block → input id`).

The archive keeps historical outputs and transaction occurrences, including
disconnected branches. Spendability is a selected-chain query: creation and
spending-block membership, plus BIP30 duplicate-txid/overwrite rules, determine
which coin exists. A reorg removes the disconnected blocks' spend records;
block records retain spent-output IDs and overwrite metadata for disconnects.
There are no separate `rev*.dat` undo files, but undo information is still needed.

This gives serving, validation and indexes one historical store. The tradeoff
is permanent history/index growth, lookup work to establish spendability, and
reconstruction work when exact raw blocks are requested. The tx index is always
present because the archive needs it; it is not an optional query-only index.
An in-memory coin overlay/cache (`--dbcache`, 450 MiB by default) accelerates the
selected-chain view and masks uncommitted spends. Like Core's `-dbcache`, the
budget is the cache's own memory (coin entries and the eviction queue); the
node's total memory is higher.

Outputs, which prevout lookup reads, stay in the hot directory. `--datadir-cold`
places input and witness segments elsewhere. `--prune-witness` removes eligible
old witness segments while retaining base transaction history; recent blocks
remain fully servable and older full-witness reads report that data was pruned.
The hot/cold split saves fast-disk space while making reconstruction and index
backfill sensitive to the cold device's read performance.

The archive is rbitcoin-style, and its fail-stop durability model is
libbitcoin-style. This is design heritage, not a claim that the optional
libbitcoin-system script engine provides the database. Bitcoin Core's
libbitcoinkernel and the libbitcoin project are also distinct components.

## Commit and durability boundaries

The commit order makes the canonical KV metadata the authority for segment ends
and the durable tip. New segment directory entries are synced before committed
metadata can reference them. Canonical consensus state (`index/`, single-writer,
`sync: true` only with `use_fsync`, `atomic_flush`, `paranoid_checks`, and
`absolute_consistency` WAL recovery) is separated from ephemeral download/header
staging (`staging/`, whose WAL and directory are fsynced before clean-close
unlock and whose cached headers verify their recomputed hash on reload) and
per-index single-writer query stores (`derived/filters/` and
`derived/scripthash/`, each with its own `flush.lock` and quiescent snapshots
taken between batches and on clean shutdown).

Pending-body deletion has a separate durability boundary in split stores:
canonical archive state is published first, then `staging_kv` rows are deleted
with `sync: false` in both synchronous and asynchronous commits. Non-split stores
include those deletions in the canonical batch. A clean boot reloads usable
pending rows; `mix exnode.restore` wipes staging.

`flush.lock` enforces a strict clean-close gate on each store: the lock is
created and fsynced before opening the store and removed only after a clean,
fault-free shutdown. After every canonical commit (or every `--snapshot-every`
commits during IBD, always near tip and on clean shutdown), exnode takes a
quiescent RocksDB checkpoint (flushing memtables and hard-linking immutable
SSTs) and rotates `snapshots/primary` and `snapshots/secondary` via atomic
directory renames.

Batching amortizes sync costs, but the active/committed gap is workload-dependent
rather than a fixed batch-age delay. Size and age limits are not the only
triggers: a synchronous commit occurs when no known header has more work than
the active tip, including an equal-work best header on another branch, and when
a reorg replacement strictly exceeds the work of the branch it left. Disconnects,
validation failure or quarantine, halts, and orderly shutdown also have commit
paths. Exact thresholds are documented in `Exnode.Chain.State`.

See [Operation](operation.md) for pending-admission durability, dirty-store
restoration, fault latching, and the limits of local snapshots as backups.

## Read contracts

`read_block` reconstructs exact raw blocks and checks their base merkle root
and witness commitment; a pruned full-witness block is reported as unavailable.
`read_block_txs` can also reconstruct base transactions from witness-pruned
history. The narrower `Exnode.Archive.read_index_facts` API reads base records,
derives stripped txids and checks their merkle root/record identity for indexing.
It does not read or authenticate witness data and is not a block-admission path.

Serving and index workers use published committed readers rather than calling
the archive owner for every historical output. The index follower publishes rows
and its tip with a different durability policy from the canonical archive; see
[Operation](operation.md) for index readiness and rebuild behavior.
