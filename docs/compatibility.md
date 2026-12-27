# Compatibility

exnode is experimental and is not production ready. Compatibility statements
below are scoped to the interface being discussed; they are not a claim of
complete Bitcoin Core equivalence.

## Reference baseline

The supported network names are `mainnet`, `testnet`, `testnet4`, `signet`, and
`regtest`. The build and interoperability tests use Bitcoin Core v32.1; see
[Installation](installation.md) for the pinned source revision and build.

Peer block decoding supports plain v1 messages and BIP324 encrypted v2
transport. `--no-v2transport` disables BIP324. The default script engine is
Core's libbitcoinkernel; see [Script engines](script-engines.md) for the
alternative engines and their different implementation boundaries.

## Peer protocol differences

Exnode does not advertise `NODE_BLOOM` or serve BIP37 filtered blocks. A peer
that sends `mempool`, `filterload`, `filteradd`, or `filterclear` is
disconnected, including during IBD. This is separate from optional BIP157
compact-filter serving with `--peerblockfilters`.

## Consensus rules and mempool policy have separate boundaries

The cluster mempool implements replacement, fee/size limits, relay and eviction
policy separately from block validity. Its optimal cluster linearizer can differ
from Core's budget-limited linearization in edge cases. Memory limits use exnode's
own estimates rather than Core's C++ allocation accounting.

The kernel C API exposes consensus script flags, not all of Core's policy-only
flags. Consequently some transactions rejected by Core's standardness policy
are accepted by exnode's mempool. These are documented compatibility differences,
not additional block-validity rules. The gaps are listed in the moduledocs of
`Exnode.Mempool.Policy`, `Exnode.Mempool.Pool` and `Exnode.P2P.TxRelay`.

## Assumevalid

`--assumevalid <hash>|0` follows Core's `-assumevalid` model. Eligible
historical script checks may be skipped while non-script checks are retained;
`0` checks every script as new blocks are validated. It does not retroactively
revalidate history already stored in the datadir. See
[Getting started](getting-started.md#validation-and-startup-options).

## RPC and REST interfaces

### JSON-RPC

JSON-RPC implements a Core v32.1-inspired subset. Implementations use Core's
result shapes, field order, and error codes as baselines, but exnode-specific
values, errors, and local limits remain possible. Local differences include a
1,000-request batch cap and unsupported `addr-fetch` connections. See the
[JSON-RPC reference](reference/rpc.md) for the method surface, authentication,
and restrictions.

### REST

The REST service is an Esplora-style subset, not the complete Blockstream
Esplora or electrs API. Every `/address` and `/scripthash` route requires
`--indexscripthash`; block, transaction, mempool, and fee routes do not.
`/fee-estimates` returns `{}` because exnode has no fee estimator. Address
responses can reflect the index tip while it is catching up or rewinding. See
the [REST reference](reference/rest.md) for routes, index readiness, and
exposure constraints.
