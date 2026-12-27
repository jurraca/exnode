# Architecture

## Supervision and failure boundaries

The node is an OTP supervision tree. Each part is its own BEAM process (or
group of processes) with its own restart policy:

```
Node (rest_for_one)
├─ Shadow.Monitor         optional: Core's engine in a separate OS process, cross-checks every block
├─ Headers                header tree, proof of work, headers presync (anti-DoS)
├─ ScriptExec             bounded script workers for blocks and the mempool
├─ ChainState             the only writer of the archive; picks the best chain, connects and disconnects blocks
├─ Relay                  MempoolVerify, Mempool (cluster mempool), TxRelay
├─ P2P                    AddrMan, SyncState, BlockDownload, BlockServing,
│                         HighBandwidth, Connman + one process per peer, optional Listener
└─ Services               BIP158 filter index, scripthash index, JSON-RPC, Esplora REST
```

Restart boundaries follow ownership and dependencies. A mempool failure restarts
the relay subtree while peers can stay connected; a chain-state restart also
restarts downstream consumers of its views. Repeated failures can exhaust a
subtree's restart budget and propagate to the node supervisor. These are BEAM
process boundaries; native code loaded into the VM shares its address space.

The supervision layout is defined in `Exnode.Node`.

## A block from the network to disk

1. A **peer** process decodes the message (plain v1 or BIP324 encrypted v2)
   and checks for a mutated body before changing download ownership.
2. **Headers** checks the header (PoW, difficulty, timestamps, version) and
   adds it to the header tree. Low-work header chains go through Core's
   presync/redownload state machine first.
3. **BlockDownload** fetches blocks along the best header chain from several
   peers (16 in flight per peer, a 1024-block window, byte estimates and stall
   timeouts). A received block remains reserved while it is checked, preventing
   another peer from selecting it again before it is stored.
4. The peer runs context-free `CheckBlock` work in parallel with other peers.
   **ChainState** applies the acceptance checks and stores the body in `pending`.
   During IBD it replies before activation finishes, so downloads can continue.
5. A persistent activation plan performs contextual/non-script checks in order,
   using earlier provisional blocks' coin-view deltas. Prevout prefetch overlaps
   this work. Script jobs go to the bounded **ScriptExec** pool, which calls the
   configured engine. Native engines use dirty CPU schedulers; `bitcoin-script`
   executes Elixir in the worker processes. Scripts from several blocks can
   overlap.
6. Only the successful prefix validated under the configured mode is retired
   into the archive. A failing ancestor discards dependent speculative results.
   Connected blocks accumulate in a batch, with the active tip potentially ahead
   of the durable tip.
7. A commit syncs segment files, then writes one synced atomic RocksDB batch
   containing canonical indexes and archive metadata/tip. Non-split stores include
   pending-body deletions in that batch; split stores delete staging rows
   separately after canonical publication. Recovery truncates uncommitted segment
   tails. A clean boot reloads usable pending bodies, while `mix exnode.restore`
   wipes staging.
8. Optional indexes follow the committed chain in their own processes. With
   `--shadow`, committed blocks and rejected-block verdicts are cross-checked
   against Core's engine; divergence halts connection by default.

## Parallel work, one owner of canonical chain changes

`Exnode.Chain.State` alone mutates the archive and publishes the active tip. Its
activation plan is persistent state driven by bounded turns and completion
messages. The default path keeps non-script preparation ordered and overlaps
scripts across up to eight provisional blocks. Later blocks can use earlier
deltas, but cannot become active before their ancestors succeed.

Jobs carry plan/body identities so obsolete results cannot publish into a new
branch or body retry. Short-lived workers can prepare archive append records
while later blocks validate (`:archive_prep`, default `true`). Prepared records
are checked against block identity and expected ids. Mismatches and ordinary
worker errors fall back to inline archiving; storage faults keep their fatal
path. Script and preparation work can overlap, but canonical activation and
commit ordering remain centralized in ChainState.

## Resource limits follow real work lifetimes

Blocks and mempool verification share a per-node `Exnode.Validation.ScriptExec`
pool. Oldest-block priority keeps the retirement head progressing, and mempool
work has a reserved share. Pipeline depth, estimated retained bytes, request
bytes and peer slots limit admission rather than spawning work for every input
at once. These are separate budgets, not a single hard limit on total process
memory.

Cancelling a block does not stop an executing dirty NIF. Queued work can be
dropped, but running native work retains its slot until native execution
returns. Startup also uses a file-descriptor budget in `Exnode.FdBudget` for
peers, archive readers and RocksDB table files, fitting the store's open-file
allowance to the OS limit.

Large batches are an allocation concern as well as an I/O concern. Spend and
txindex operations are packed into binaries in memory and expanded at the KV
boundary, preserving the on-disk rows. Process-local heap/binary-virtual-heap
settings address BEAM collection behavior; a virtual-heap floor is an accounting
threshold, not preallocated RAM or a physical-memory cap.

## Acceptance, activation and durability are different milestones

| Milestone | Meaning |
|---|---|
| Stored | The body is in `pending` and eligible for later activation; validation may still fail. |
| Active (`tip`) | Ordered validation completed under the configured mode and the block joined the selected chain. |
| Committed (`committed`) | Segment sync and the synced atomic KV publication completed. |
| Index-ready | A particular optional index has caught up to the committed target. |

[Storage](storage.md) describes the commit protocol and durability boundaries;
[Operation](operation.md) describes index readiness, crash recovery, and the
operational meaning of these milestones.

## Prefetch is advisory, with an explicit validity window

`Exnode.Chain.Prefetch` prepares bodies and committed prevout answers ahead of
the owner. A result is usable when its archive epoch is unchanged, or when
exactly one commit has occurred and revalidation drops every affected answer so
the owner reads it again. Two commits or a disconnect make the result stale.
Speculative deltas, the live overlay and the batch retain precedence over
committed answers. Cache hints may omit redundant reads, but an omitted key is
unresolved and falls back normally if the cache no longer answers it.

This preserves correctness across commits/reorgs and worker failure. The cost
is wasted work when results become stale: prefetch depth is a storage/workload
tuning parameter, not a guaranteed speedup. `--prefetch 0` disables it. The
`perf` log separates used/stale results, worker work and owner resolution.

## Local failure is different from consensus invalidity

During block validation, a proven invalid block can invalidate descendants and
affect its source peer. An engine API error, worker exception or local
processing bug is not that proof: the block is quarantined, its crash report and
mark are persisted, and its header is not marked consensus-invalid.

Storage errors keep the fatal recovery path rather than becoming consensus
invalidity. See [Operation](operation.md) for quarantine reconsideration,
storage-fault handling, scoped supervision recovery, and shadow divergences.
See [Compatibility](compatibility.md) for the separate consensus and mempool
policy boundaries.
