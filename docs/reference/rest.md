# REST reference

## Esplora endpoint

`--restport <port>` enables the Esplora-style REST API. Add `--indexscripthash`
when address history is needed; the index catches up from committed archive
data. A chain-synced node can still have an address index that is catching up,
as explained in [Operation](../operation.md#monitoring-and-indexes).

Routes cover blocks, transactions, addresses, mempool, and fee estimates.
`Exnode.REST.Esplora` is the authoritative route and parameter reference. The
API is built on the archive, scripthash index, and mempool rather than a
separate indexer service.

## Exposure

The REST API has no authentication; keep it local. Review
[Operation](../operation.md#service-exposure) before enabling it on a shared or
public interface. Startup flags are summarized in
[Command-line reference](cli.md).
