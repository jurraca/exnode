# Fuzzing and vectors

## Ported data and differential checks

Core's own test data is ported where it exists: script vectors through the
kernel, BIP324 packets, eviction cases, block filters, and an invalid-block
corpus. Many tests were mutation-checked: a rule was broken on purpose to
confirm that a test fails.

Archive/model properties, Core differential tests and replay/store/index
digests complement ordinary example tests; they check state transitions and
recovery as well as happy paths. See [Testing](testing.md) for the test commands,
deterministic clocks, and functional scenario machinery.

## Provenance and licensing

The build and several tests expect the pinned Core checkout in `vendor/bitcoin`
so they can read ported vectors from Core's sources; see
[Installation](../installation.md).

Test vectors, generated seed data and ported logic from Bitcoin Core are covered
by Core's MIT license, reproduced in `LICENSE`.
