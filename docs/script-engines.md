# Script engines

## Elixir owns the node; Core's kernel executes scripts by default

Networking, header validation, chain selection, non-script block checks, archive
state and mempool policy are implemented in Elixir. Script execution is delegated
to the pinned Bitcoin Core v32.1 **libbitcoinkernel** through `Exnode.Kernel`
and a small C NIF adapter. It receives the transaction, spent outputs and the
applicable consensus flags. Native transaction/precomputed data is reused across
that transaction's inputs.

This keeps the native integration narrow while reusing Core's script engine.
It also leaves responsibility for prevout selection, flags and surrounding
consensus checks with exnode. Dirty scheduling protects ordinary BEAM schedulers
from long CPU calls; it does not isolate native memory corruption or assertions
from the VM. libbitcoinkernel is distinct from the libbitcoin project.

## Pluggable engines

The engine is pluggable through `Exnode.ScriptEngine`:

- `--script-engine kernel` is the default and uses libbitcoinkernel.
- `--script-engine bitcoin-script` uses the pure-Elixir `bitcoin_script`
  interpreter through `Exnode.ScriptEngine.BitcoinScript`.
- `--script-engine libbitcoin-system` uses
  `Exnode.ScriptEngine.LibbitcoinSystem`, which must be built first.

libbitcoinkernel is needed to build exnode whichever engine runs. See
[Installation](installation.md#optional-libbitcoin-system-script-engine) for the
optional libbitcoin-system build, secp256k1 backends, license, and native-memory
limitations.

Engine execution does not move prevout selection, consensus flags, or surrounding
validation into the engine. Local API and processing failures are distinct from
proven consensus invalidity; see [Architecture](architecture.md#local-failure-is-different-from-consensus-invalidity)
and [Operation](operation.md#quarantine-and-reconsideration) for quarantine and
recovery behavior.

## Shadow validation

Shadow validation is a separate Core chainstate cross-check, not another
selectable script engine. See [Operation](operation.md#shadow-validation-and-divergence)
for its process boundary, backpressure, cost, and divergence behavior.
