# Script engines

## Core's kernel executes scripts by default

Networking, header validation, chain selection, non-script block checks, archive
state and mempool policy are implemented in Elixir. By default, script execution
is delegated to the pinned Bitcoin Core v32.1 **libbitcoinkernel** through
`Exnode.Kernel` and a small C NIF adapter. It receives the transaction, spent
outputs and the applicable consensus flags. Native transaction/precomputed data
is reused across that transaction's inputs.

This keeps the native integration narrow while reusing Core's script engine.
It also leaves responsibility for prevout selection, flags and surrounding
consensus checks with exnode. Dirty scheduling protects ordinary BEAM schedulers
from long native CPU calls; it does not isolate native memory corruption or
assertions from the VM. libbitcoinkernel is distinct from the libbitcoin project.

## Choosing an engine

The CLI accepts three engine names:

| `--script-engine` value | Exnode adapter | Execution and availability |
| --- | --- | --- |
| `kernel` | `Exnode.Kernel` | libbitcoinkernel through a native NIF; used by default. |
| `bitcoin-script` | `Exnode.ScriptEngine.BitcoinScript` | The pure-Elixir `bitcoin_script` interpreter, included in the build. |
| `libbitcoin-system` | `Exnode.ScriptEngine.LibbitcoinSystem` | An optional native NIF that must be built before selection. |

`kernel` is the fallback when no engine is configured. Application
configuration (`config :exnode, script_engine: MyEngine`) and the `Exnode.Node`
option `:script_engine` can select another module implementing
`Exnode.ScriptEngine`; an explicit CLI selection takes precedence over
application configuration. Startup refuses a selected engine whose module
cannot be loaded or which reports itself unavailable. In particular,
`libbitcoin-system` refuses to start when its optional NIF is absent. See
[Installation](installation.md#optional-libbitcoin-system-script-engine) for
that build, secp256k1 backends, license, and native-memory limitations.

`Exnode.ScriptEngine.BitcoinScript` is an adapter, not the interpreter itself.
The separate `bitcoin_script` dependency supplies `BitcoinScript.Verifier` and
the script implementation; the adapter handles transaction conversion, flag
translation, input ranges, and result folding.

## Workers and the engine behaviour

Block and mempool verification share the node's bounded `ScriptExec` worker
pool. The native `kernel` and `libbitcoin-system` adapters issue NIF calls that
run on dirty CPU schedulers. `bitcoin-script` instead executes Elixir
interpreter code in the same bounded pool of worker processes.

The behaviour requires `verify_tx/3` and `verify_tx_all/3`. Its optional
`verify_tx_range_all/5` callback allows a large transaction's input ranges to
run as separate jobs; all three built-in adapters implement it. A custom engine
without range support retains whole-transaction jobs rather than repeating full
verification for every would-be slice. Chunk sizes and worker tuning are
documented with the implementation modules.

Engine execution does not move prevout selection, consensus flags, or
surrounding validation into the engine. During block validation, local API and
processing failures are distinct from proven consensus invalidity; see
[Architecture](architecture.md#local-failure-is-different-from-consensus-invalidity)
and [Operation](operation.md#quarantine-and-reconsideration) for quarantine and
recovery behavior.

## Shadow validation

Shadow validation always runs Core in a separate OS process; it is not another
selectable script engine. With the default `kernel`, the node and shadow share
Core's script engine. With `bitcoin-script` or `libbitcoin-system`, shadow
supplies a differential Core script verdict. See
[Operation](operation.md#shadow-validation-and-divergence) for its process
boundary, backpressure, cost, and divergence behavior.
