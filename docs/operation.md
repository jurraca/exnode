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

## Peer timeouts and block serving

`--peertimeout <seconds>` (default `60`) bounds the version handshake and the
initial exchange of messages on a new connection. It is not a continuing
inactivity timeout: later send/receive, ping, and paused-buffer checks use
separate 20-minute timeouts. See the
[CLI reference](reference/cli.md#peers-and-serving).

Block announcements and `getheaders` responses use the committed, servable
active chain. An active but uncommitted tip is not announced or served yet.
`getheaders` is answered during IBD by default (`--no-serve-headers` disables
it) and does not switch to a higher-work header-only fork. If the committed tip
is below the chain's minimum work, exnode returns an explicit empty `headers`
response.

After a reorg, a recently connected stale block can still be fetched directly
when both its header-time age and proof-equivalent work age relative to the
best header are under 30 days, unless it has failed or its witness data was
pruned. Never-connected forks are not served, and this exception does not
change `getheaders` responses.

## Transaction relay under load

Direct peer submissions on the asynchronous relay path get bounded retries only
when verification gives no verdict because of a verification backlog
(`mempool busy`) or a changed tip (`tip-changed`). `mempool busy` does not mean
the mempool's size limit was reached. Retries are driven by relay ticks and
connected-block updates, not by an elapsed-time guarantee; other errors follow
their normal acceptance or rejection paths. Retry exhaustion completes the
pending submission without caching a recent rejection. Pass bounds and queue
ordering are documented in `Exnode.P2P.TxRelay`.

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

Local processing failures during block validation follow the quarantine model
described in
[Architecture](architecture.md#local-failure-is-different-from-consensus-invalidity)
rather than being treated as consensus invalidity. `mix exnode.reconsider`
clears quarantine while the node is stopped once the cause has been addressed.

Supervision provides scoped recovery where possible, not a guarantee that the
entire node always stays up. Storage errors retain the fatal recovery path
described above rather than being treated as consensus invalidity.

## Shadow validation and divergence

With `--shadow`, a separate OS process always runs Core's full chainstate engine
and cross-checks connected and rejected verdicts and tips, regardless of the
selected `Exnode.ScriptEngine`. Its queue applies backpressure and divergences
halt connection by default. With the default `kernel`, the node and shadow share
Core's script engine, so this is not an independent script implementation. With
`bitcoin-script` or `libbitcoin-system`, shadow supplies a differential Core
script verdict. Every mode adds its own storage and validation cost. See
[Script engines](script-engines.md) for the engine relationship.

## Service exposure

Review the [JSON-RPC](reference/rpc.md) and [REST](reference/rest.md)
references before enabling or exposing those services. In particular, the
Esplora REST API has no authentication and should be kept local.
