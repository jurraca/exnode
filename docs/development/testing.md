# Testing

## Running tests

```sh
mix test                      # all tests; :interop skips without bitcoind
mix test --exclude interop    # explicitly omit Core interop tests
```

The interop tests (tagged `:interop`) run exnode against bitcoind v32.1 on
regtest. They need `vendor/bitcoin/build/bin/bitcoind` and are skipped without
it. See [Installation](../installation.md) for the optional `bitcoind` and
`bitcoin-cli` build.

## Multiple nodes and deterministic time

Lower-level tests can run several nodes in one VM with independent mockable
`Exnode.Clock` values, keeping wall time and monotonic timeouts distinct. An
all-in-VM `Exnode.Lab` net instead shares one manual clock across its nodes, so
advancing it moves every node together.

`Chain.new` builds deterministic chain values from genesis, with an optional
explicit first-block time. `Chain.recent/0` intentionally reads wall time to put
a chain out of IBD; use a fixed-time chain when byte-for-byte reproducibility is
required.

## Functional scenarios

```sh
mix test test/exnode/functional
mix test test/exnode/functional --exclude interop
```

Functional tests use `Exnode.Lab` with whole nodes, scripted peers, and a
timeline. Assertions primarily observe P2P and RPC, with explicit exceptions
for disconnection reasons and final process, log, and OS-status checks.

### All-in-VM nets

An all-`:exnode` net shares a frozen manual clock. Its steps end at an idle
barrier: nodes and scripted peers have handled the work caused by the step.
`tick/1` runs periodic work without moving the clock; `advance/2` moves one
second at a time and ticks after each second.

The idle barrier requires the whole VM to be quiet, so scenarios using it cannot
run asynchronously. Manual periodic ticks also do not virtualize every timer;
the barrier is not a proof that no real timer can fire later.

### Nets with OS processes

The node roles are:

- `:exnode`: an exnode node in the test VM.
- `:core`: the pinned bitcoind as an OS process; these scenarios are tagged
  `:interop`.
- `:exnode_os`: exnode as an OS process, running the current Mix test build
  through its CLI, not a packaged release.

Any `:core` or `:exnode_os` node puts the whole net on real time. `settle/1` is
then a no-op, checks retry, and `await/3` waits for a condition. Virtual-time
operations such as `tick/1`, `advance/2`, and `refute_sent/2` raise instead of
claiming a finished virtual state.

`matrix/4` runs every `:exnode`/`:core` combination of the scenario's roles,
including an all-Core control. Scripted peers use plain v1 frames; the Lab's
BIP324 scenarios use node-to-node connections.

By default, final checks reject unexpected process restarts and OS exits, and
logged errors are failures unless `:allow_errors` is set. A failed scenario
writes `timeline.log` in its temporary directory, including messages, RPC calls,
clock moves, disconnections, logs, and OS output.

See [Fuzzing and vectors](fuzzing-and-vectors.md) for ported Core data,
mutation checks, model properties, differential tests, and replay digests.
