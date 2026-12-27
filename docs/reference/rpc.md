# JSON-RPC reference

## Endpoint and authentication

`--rpcport` selects the JSON-RPC port. `--rpcuser` and `--rpcpassword` configure
credentials in addition to the `.cookie` file; cookie authentication is the
default. See [Command-line reference](cli.md) for the other node options and
[Operation](../operation.md#service-exposure) for service-exposure guidance.

## Methods and compatibility

The node implements a subset of Bitcoin Core v32.1 JSON-RPC methods with Core's
result shapes, field order, and error codes/messages. `Exnode.RPC.Methods` is the
dispatch point and compatibility reference. Method implementations are grouped
in `Exnode.RPC.Blockchain`, `Exnode.RPC.RawTx`, `Exnode.RPC.MempoolRPC`, and
`Exnode.RPC.Net`; their moduledocs and function docs contain the method-specific
parameters and results.

This is a subset, not a claim that every Core RPC method is available. Mempool
policy and other known differences are scoped in
[Compatibility](../compatibility.md).
