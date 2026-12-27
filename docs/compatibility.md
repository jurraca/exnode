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

JSON-RPC implements a Core v32.1-inspired subset. Implementations use Core's
result shapes, field order, and error codes as baselines, but exnode-specific
values, errors, and local limits remain possible. Local differences include a
1,000-request batch cap and unsupported `addr-fetch` connections. The REST
service implements an Esplora-style subset built on the archive, scripthash
index, and mempool. See the [JSON-RPC](reference/rpc.md) and
[REST](reference/rest.md) references for their method and route surfaces,
authentication, and exposure contracts.
