# Operation

## Monitoring and indexes

`scripts/soak.sh` runs and monitors a long testnet4 node.

Serving and index workers read through published committed archive readers,
avoiding a round trip through the archive owner for each historical output.
Optional indexes follow the committed chain independently, remember their own
tip and rewind on reorg. They can be rebuilt from the archive without having
observed live validation events. This avoids a separate indexer process or
service, but their CPU, reads and native database work still compete with sync.

The index follower publishes each batch of rows and its index tip atomically
with `sync: false`. Index-ready is therefore a query availability milestone
with a different durability policy from the canonical archive. A node can be
chain-synced while its address history is still catching up. See
[Architecture](architecture.md) for the stored, active, committed, and
index-ready distinctions.

## Crash recovery and storage faults

After a crash or power loss, the node refuses to open a dirty store directly.
`mix exnode.restore` (or `bin/exnode-restore`) replaces a dirty `index/` whole
from the latest complete snapshot, truncates hot/cold append-only segments to
the snapshot's exact `ends`, wipes ephemeral `staging/`, restores (or wipes) any
dirty derived index store, and clears `flush.lock`.

Any storage I/O error, checksum mismatch, missing or short segment, or archive
integrity failure permanently latches a store fault, halts the node immediately,
and retains `flush.lock` with the fault record. A partially failed archive
append can already have changed files and ETS state, so restarting from the last
commit is preferable to continuing with an old struct.

Local snapshots hard-link immutable SST files on the same volume and share the
append-only segment files. Consequently, `--force-from-snapshot` cannot recover
from damaged storage media or corrupted SST/segment data. Media faults require
replacing failing hardware and resyncing from the network or restoring an
independent off-volume backup; local snapshots are not independent backups.

Pending admission uses unsynced writes into `staging/`, so a `:stored` reply is
not a promise that every accepted body survives power loss. Missing bodies are
downloaded again after restore.

## Quarantine and reconsideration

A proven invalid block can invalidate descendants and affect its source peer. A
kernel API error, worker exception or local processing bug is not that proof:
the block is quarantined, its crash report and mark are persisted, and its header
is not marked consensus-invalid. `mix exnode.reconsider` clears quarantine while
the node is stopped once the cause has been addressed.

Supervision provides scoped recovery where possible, not a guarantee that the
entire node always stays up. Storage errors retain the fatal recovery path
described above rather than being treated as consensus invalidity.

## Shadow validation and divergence

With `--shadow`, a separate OS process runs Core's full chainstate engine and
cross-checks connected and rejected verdicts and tips. Its queue applies
backpressure and divergences halt connection by default. This checks exnode's
surrounding consensus implementation, but it shares Core's script engine and
adds its own storage and validation cost; it is not an independent
cryptographic implementation. See [Script engines](script-engines.md) for the
relationship between shadow validation and the selected script engine.

## Service exposure

Review the [JSON-RPC](reference/rpc.md) and [REST](reference/rest.md)
references before enabling or exposing those services. In particular, the
Esplora REST API has no authentication and should be kept local.
