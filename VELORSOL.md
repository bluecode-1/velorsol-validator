# Velorsol changes to Agave

This repository is a fork of [Agave](https://github.com/anza-xyz/agave)
(Apache 2.0). The `velorsol-v4.5` branch starts at the upstream `v4.5.0`
tag. `master` is kept as an untouched mirror of upstream.

This file lists every behavioural change made on top of upstream, as the
Apache licence requires, and is the checklist to re-verify after each
upstream merge. The specification and reference tests for the numbers live
in the `velorsol-economics` crate of the `Velorsol-1-code` repository.

## Behavioural changes

### 1. Treasury share of the base fee

Feature gate: `velorsol_treasury_fee_share`
(`CvhWFmCXNUjfpunaFKGFCzmT4VxNxLngJxHyXTNQ3pTS`).

| | Upstream | Velorsol |
|---|---|---|
| Base fee burned | 50% | 50% plus rounding dust |
| Base fee to leader | 50% | 30% |
| Base fee to treasury | none | 20% |
| Priority fee | 100% to leader | 100% to leader |

The leader's share still flows through upstream's collector and delegator
revenue sharing. The treasury deposit is reported as a `Fee` reward in the
block, so explorers can show it.

Treasury account: `CVCKFXCc6jtRq3kZR6dXAEsmfVaKXV3ZwYX5P2fENbWx`, the
program-derived address for seed `velorsol-treasury` under the system
program. No private key exists for it and nothing can spend from it yet:
funds only accumulate until governance ships a spending path as a later
feature. If a deposit would overflow or leave the account below the
rent-exempt minimum, that share is burned.

Code: `runtime/src/bank/fee_distribution.rs`.

### 2. Inflation schedule

Feature gate: `velorsol_inflation_schedule`
(`Gw9YADGvpY6Lznmamc4Eka1jLyDBDyaHpLcheuVkc1Ka`).

| | Upstream v4.5.0 | Velorsol |
|---|---|---|
| Initial rate | 8% | 5% |
| Yearly taper | 15%, then 30% once SIMD-0550 is active | 15%, fixed |
| Terminal rate | 1.5% | 1% |

Upstream v4.5.0 computes rewards from constants compiled into the runtime
and ignores the inflation values in the genesis file, so a genesis setting
alone is not enough. With the gate active, both the integer reward
calculation and the governor reported over RPC use the Velorsol schedule.

Code: `runtime/src/bank.rs` (`integer_inflation_rate`,
`apply_velorsol_inflation_schedule`), `runtime/src/genesis_utils.rs`
(`velorsol_inflation`).

### 3. Genesis and test setup

- `solana-genesis` always activates both gates and creates the treasury
  account with the rent-exempt minimum (`configure_velorsol_at_genesis`).
- `solana-test-validator` already enables every known feature, so it runs
  with both gates on; it now also creates the treasury account.
- The private keys of both feature addresses were discarded. The gates can
  only be switched on at genesis, never on a running cluster.
- The test genesis helpers in `runtime/src/genesis_utils.rs` leave the
  Velorsol gates off (`upstream_features_enabled`), so upstream's own tests
  keep asserting upstream economics and merge cleanly. One upstream test,
  `test_bank_hash_consistency`, was edited to use the same helper.

## Tests

`cargo test -p solana-runtime --lib velorsol` runs the Velorsol tests. The
full `solana-runtime` unit suite passes with these changes.

Checked on a running `solana-test-validator` built from this branch: the
RPC inflation governor reports 5% / 1% / 15%, the treasury starts at the
rent-exempt minimum, and each single-signature transfer adds 1,000 lamports
to it. `solana-genesis` and the other crates' test suites have not been run.

## Not yet done

- **Slot time.** Upstream ships feature gates that shorten slots to 350,
  300, 250 and 200 ms. `solana-genesis` activates every feature, so a
  Velorsol genesis must pass `--deactivate-feature` for the four
  `reduce_slot_time_to_*` gates to keep 600 ms slots, together with
  `--target-tick-duration 9375` (microseconds; 64 ticks of 9.375 ms).
  Ticks per slot must stay a power of two: 96 panics in `entry/src/poh.rs`
  in debug builds and miscounts silently in release builds. This genesis
  recipe has not been run yet.
- **Upstream-held feature keys.** A feature left inactive at genesis can be
  activated later by whoever holds its private key, which for upstream
  features is someone outside Velorsol. Before any public network, every
  deliberately inactive upstream feature (the slot-time gates, and
  Alpenglow if it is left off) must be made impossible to activate.
- **Cluster type.** For `mainnet-beta`, `testnet` and `devnet`,
  `solana-genesis` copies feature state from the matching Solana cluster.
  Velorsol ledgers must be created with `--cluster-type development` until
  the fork has its own cluster types.
- **Rebranding** of binaries, CLI text and default URLs.
- **Treasury spending** through the governance program.
