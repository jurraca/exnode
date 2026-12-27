# JSON-RPC reference

## Endpoint and authentication

JSON-RPC is enabled unless `--norpc` is supplied. The server listens on
loopback by default. `--rpcport` overrides the chain's default port:

| Network | Default port |
|---|---:|
| mainnet | 8332 |
| testnet | 18332 |
| testnet4 | 48332 |
| signet | 38332 |
| regtest | 18443 |

HTTP Basic authentication is required. The default credential comes from
`<datadir>/<chain>/.cookie`: username `__cookie__` and a fresh random password
written at startup with file mode `0600`. Set both `--rpcuser` and
`--rpcpassword` to add another credential; cookie authentication remains
enabled. See [Operation](../operation.md#service-exposure) before exposing the
service.

## Requests

The server accepts POST requests only, with single requests or batches. It
supports legacy requests and `"jsonrpc":"2.0"`, with positional parameters or
named parameters mapped to method arguments.

Batches are capped at **1,000 requests**. This is an exnode-local resource
limit: an oversize batch is rejected in full before any method executes.

## Method surface

The node dispatches **28 methods**, grouped as follows.

### Blockchain

`getblockchaininfo`, `getbestblockhash`, `getblockcount`, `getblockhash`,
`getblockheader`, `getblock`, `gettxout`, `getdifficulty`, `getblockfilter`.

### Raw transactions

`getrawtransaction`, `decoderawtransaction`, `decodescript`,
`sendrawtransaction`.

### Mempool

`getrawmempool`, `getmempoolentry`, `getmempoolinfo`, `testmempoolaccept`,
`submitpackage`.

### Network and node control

`setmocktime`, `uptime`, `getconnectioncount`, `getnetworkinfo`, `getpeerinfo`,
`setban`, `listbanned`, `clearbanned`, `disconnectnode`, `addconnection`.

## User-affecting restrictions

- `getblockfilter` supports the BIP158 `basic` filter and requires the filter
  index. Either `--blockfilterindex` or `--peerblockfilters` enables it; a
  request can fail while the index is disabled or still catching up.
- With `--prune-witness`, historical full-block and raw-transaction reads can be
  unavailable for pruned data, including through `getblock` and
  `getrawtransaction`.
- `setmocktime` and `addconnection` are regtest-only. Mock time changes the
  node's logical clock, not the pace of existing timers.
- `addconnection` has a narrower connection-type surface than Core:
  `addr-fetch` is unsupported, and requesting v2 transport requires BIP324 to
  be enabled.
- If a required node component is restarting or unavailable, the affected RPC
  request fails rather than dropping the connection and losing the whole batch.

## Compatibility and implementation references

This is a **Core v32.1-inspired subset**, not a drop-in Core interface.
Implementations use Core's result shapes, field order, and error codes as
baselines, but exnode-specific values, errors, and local limits remain possible.
Mempool policy differences are scoped in [Compatibility](../compatibility.md).

`Exnode.RPC.Methods` is the dispatch authority. Parameter handling and result
construction live in `Exnode.RPC.Blockchain`, `Exnode.RPC.RawTx`,
`Exnode.RPC.MempoolRPC`, `Exnode.RPC.Net`, and `Exnode.RPC.Server`; those
implementations, rather than this summary, are authoritative for exact
arguments, schemas, and error replies.
