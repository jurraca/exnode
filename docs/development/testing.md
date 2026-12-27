# Testing

## Running tests

```sh
mix test                      # everything, including the bitcoind interop tests
mix test --exclude interop    # without bitcoind
```

The interop tests (tagged `:interop`) run exnode against bitcoind v32.1 on
regtest. They need `vendor/bitcoin/build/bin/bitcoind` and are skipped without
it. See [Installation](../installation.md) for the optional `bitcoind` and
`bitcoin-cli` build.

## Multiple nodes and deterministic time

Tests can run several nodes in one VM. Each node owns a mockable `Exnode.Clock`
value, keeping wall time and monotonic timeouts distinct. Tests advance that
clock and explicitly tick periodic work to exercise expiry, trickle and timeouts
without changing another node's clock. Message barriers control worker/reorg
interleavings.

## Functional scenarios

Functional tests are written as scenarios on `Exnode.Lab`: whole nodes, scripted
peers and a clock the test owns, observed through P2P and RPC only. Each step
returns once the nodes are idle, so scenarios neither sleep nor poll. A node can
also be bitcoind or exnode as an OS process; such a net runs on real time, and
checks wait. A `matrix` runs one scenario with exnode and bitcoind in every role,
bitcoind in all of them included, which tests the scenario itself. A failed
scenario leaves a `timeline.log` of every message, RPC call, clock move and log
event in its `tmp` directory.

See [Fuzzing and vectors](fuzzing-and-vectors.md) for ported Core data,
mutation checks, model properties, differential tests, and replay digests.
