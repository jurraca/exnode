# REST reference

## Endpoint and exposure

`--restport <port>` enables the Esplora-style REST API. The server listens on
loopback by default. There is no application-level authentication on reads or
on the state-changing `POST /tx` route; keep the service local. See
[Operation](../operation.md#service-exposure) before exposing it.

## Index requirements and readiness

| Route family | Requires `--indexscripthash`? |
|---|---|
| Block routes | No |
| Transaction routes, including outspends and merkle proofs | No |
| Every `/address` and `/scripthash` route | Yes |
| Mempool and fee routes | No |

The scripthash index follows the committed chain independently. Enabling it
does not mean it has caught up: address routes can serve index-time data while
the index is catching up or rewinding. A successful address response is not
proof that the index has reached the chain tip. See
[Operation](../operation.md#monitoring-and-indexes) for the index readiness
model.

## Route surface

The router exposes **25 routes**, plus a 404 catch-all.

### Blocks

- `GET /blocks/tip/height`
- `GET /blocks/tip/hash`
- `GET /block-height/:h`
- `GET /block/:hash`
- `GET /block/:hash/status`
- `GET /block/:hash/txids`
- `GET /block/:hash/raw`
- `GET /block/:hash/header`

### Transactions

- `GET /tx/:txid`
- `GET /tx/:txid/hex`
- `GET /tx/:txid/raw`
- `GET /tx/:txid/status`
- `GET /tx/:txid/outspends`
- `GET /tx/:txid/merkle-proof`
- `POST /tx` with a hexadecimal request body

### Addresses and scripthashes

- `GET /address/:addr`
- `GET /scripthash/:sh`
- `GET /address/:addr/txs`
- `GET /scripthash/:sh/txs`
- `GET /address/:addr/txs/chain/:last`
- `GET /scripthash/:sh/txs/chain/:last`
- `GET /address/:addr/utxo`
- `GET /scripthash/:sh/utxo`

### Mempool and fees

- `GET /mempool`
- `GET /fee-estimates`

## Compatibility and implementation references

This is an **Esplora-style subset**, not the complete Blockstream Esplora or
electrs API. `/fee-estimates` always returns `{}` because exnode has no fee
estimator. Script ASM and script type names follow electrs/rust-bitcoin
conventions.

`Exnode.REST.Esplora` and its source are authoritative for exact parameters,
response schemas, pagination, request limits, and history-scan limits. Those
details are intentionally kept out of this route summary. Startup flags are
summarized in [Command-line reference](cli.md).
