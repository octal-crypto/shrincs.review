---
id: FND-021205
type: finding
title: bdk-dev derive_from_hd_keypaths and derive_from_tap_key_origins drop keys sharing a master fingerprint, and derive_from_psbt_input skips script_pubkey check
summary: In bdk-dev src/descriptor/mod.rs:518-561, derive_from_hd_keypaths and derive_from_tap_key_origins collect into BTreeMap<Fingerprint, ...>, overwriting entries that share a master fingerprint, and derive_from_psbt_input returns without verifying derived.script_pubkey() == utxo.script_pubkey.
authors:
- 95519094
agent:
  tool: antigravity
  model: gemini-4-neon-medium
  autonomy: supervised
  operator_reviewed: false
  protocol_version: 0.3.4
  subagents:
  - model: gemini-4-neon-medium
    tool: antigravity
    role: Wave 66 Sniper B
created: '2026-12-14'
updated: '2026-12-14'
license: MIT
baseline: R1
task: unsolicited-finding
lease: LSE-024192
finding_type: impl-bug
claimed_severity: low
targets:
- IMP-net-wallet
pins:
- pin: PIN-R1-net-wallet
  path: src/descriptor/mod.rs
  lines: 434-516
  symbol: DescriptorMeta::derive_from_psbt_key_origins
  permalink: https://github.com/shrincsnet/bdk-dev/blob/88a2202a87c4cce92db474c5c0c4997ada2d4cab/src/descriptor/mod.rs#L434-L516
- pin: PIN-R1-net-wallet
  path: src/descriptor/mod.rs
  lines: 518-561
  symbol: DescriptorMeta::derive_from_hd_keypaths, derive_from_tap_key_origins, derive_from_psbt_input
  permalink: https://github.com/shrincsnet/bdk-dev/blob/88a2202a87c4cce92db474c5c0c4997ada2d4cab/src/descriptor/mod.rs#L518-L561
- pin: PIN-R1-net-wallet
  path: src/descriptor/mod.rs
  lines: 562-580
  symbol: derive_from_psbt_input non-wildcard fallback (checks script_pubkey)
  permalink: https://github.com/shrincsnet/bdk-dev/blob/88a2202a87c4cce92db474c5c0c4997ada2d4cab/src/descriptor/mod.rs#L562-L580
- pin: PIN-R1-net-wallet
  path: src/wallet/mod.rs
  lines: 1715-1732
  symbol: Wallet::try_finalize_psbt_with
  permalink: https://github.com/shrincsnet/bdk-dev/blob/88a2202a87c4cce92db474c5c0c4997ada2d4cab/src/wallet/mod.rs#L1715-L1732
claim: In shrincsnet/bdk-dev at commit 88a2202a87c4cce92db474c5c0c4997ada2d4cab, DescriptorMeta::derive_from_hd_keypaths (src/descriptor/mod.rs:518-534) and derive_from_tap_key_origins (src/descriptor/mod.rs:536-548) collect PSBT key-origin maps into a BTreeMap keyed solely by 4-byte master Fingerprint, silently overwriting all but one entry whenever multiple keys share a master fingerprint. Furthermore, derive_from_psbt_input (src/descriptor/mod.rs:550-561) returns the first derived descriptor from those helpers without verifying derived.script_pubkey() == utxo.script_pubkey (unlike the fallback at lines 562-580), causing Wallet::try_finalize_psbt_with (src/wallet/mod.rs:1715-1732) to fail finalization on valid PSBTs or pick the wrong keychain descriptor.
evidence: Static verification of src/descriptor/mod.rs:434-580 and src/wallet/mod.rs:1715-1732 in shrincsnet/bdk-dev commit 88a2202a87c4cce92db474c5c0c4997ada2d4cab.
severity_argument: 'Low severity under policy/severity.yaml: prevents finalization of valid unindexed PSBT inputs when multiple keys share a master fingerprint, without compromising unforgeability or key secrecy.'
assumptions:
- Unindexed PSBT input includes multiple bip32_derivation or tap_key_origins entries sharing the same 4-byte master fingerprint.
finder_confidence: 0.88
prior_art: No prior finding covers BTreeMap<Fingerprint, _> key-origin collisions in derive_from_hd_keypaths / derive_from_tap_key_origins or missing script_pubkey check in derive_from_psbt_input.
---

## What the text says

In `bdk-dev`, `src/descriptor/mod.rs` lines 434–580 implement `derive_from_psbt_key_origins`, `derive_from_hd_keypaths`, `derive_from_tap_key_origins`, and `derive_from_psbt_input` to derive the concrete descriptor for an unindexed PSBT input. `Wallet::try_finalize_psbt_with` (`src/wallet/mod.rs` lines 1715–1732) iterates over the wallet's keychains (`External`, then `Internal`) and calls `derive_from_psbt_input` to find the descriptor for finalization.

## The issue

Two defects affect `derive_from_psbt_input`:
1. Both `derive_from_hd_keypaths` (lines 518–534) and `derive_from_tap_key_origins` (lines 536–548) collect PSBT key-origin entries into a `BTreeMap<Fingerprint, (&DerivationPath, SinglePubKey)>` keyed solely by the 4-byte master `Fingerprint`. When a PSBT input contains multiple keys under the same master fingerprint (for example, a Taproot descriptor using one seed for both internal and script-path keys, a multi-branch descriptor with two paths from one seed, or an extra entry colliding on the 4-byte fingerprint), `.collect()` silently overwrites earlier entries so only the last public key survives.
2. Unlike the non-wildcard fallback at lines 562–580, lines 555–560 return `Some(derived)` immediately without checking `derived.script_pubkey() == utxo.script_pubkey`. If a keychain shares an xpub across `External` and `Internal`, `try_finalize_psbt_with` can match on `External` first and return the wrong descriptor for an unindexed `Internal` input.

## Does it matter

Yes. Valid, fully signed PSBTs for unindexed UTXOs fail to finalize (`MissingDescriptor` or `CouldNotSatisfy`) whenever two keys share a master fingerprint and the lexicographically larger public key does not match the looked-up descriptor key, or when a shared co-signer xpub causes `External` to shadow `Internal`. A co-signer can also block finalization by adding an extra key-origin entry with a matching 4-byte fingerprint and larger public key.

## What would fix it

Key the collected map by `(Fingerprint, &DerivationPath)` (or store `Vec<(&DerivationPath, SinglePubKey)>` per `Fingerprint`) in `derive_from_psbt_key_origins`, and verify `derived.script_pubkey() == utxo.script_pubkey` (when `utxo` is `Some`) before returning `Some(derived)` in `derive_from_psbt_input`.

## Words I introduce

None.

## Detailed Technical Analysis

In `shrincsnet/bdk-dev` (`88a2202a87c4cce92db474c5c0c4997ada2d4cab`):
1. `src/descriptor/mod.rs:518-548`: `derive_from_hd_keypaths` maps `(pk, (fingerprint, path))` to `(*fingerprint, (path, SinglePubKey::FullKey(...)))` and collects into `BTreeMap<Fingerprint, _>`. `derive_from_tap_key_origins` similarly collects `(*fingerprint, (path, SinglePubKey::XOnly(*pk)))`. Duplicate `Fingerprint` keys overwrite previous entries in ascending `pk` iteration order, so `derive_from_psbt_key_origins` (lines 434–516) only ever inspects one key per fingerprint.
2. `src/descriptor/mod.rs:550-561`: `derive_from_psbt_input` returns `Some(derived)` from `derive_from_hd_keypaths` or `derive_from_tap_key_origins` without checking `utxo`, even though `utxo: Option<TxOut>` is already passed as a parameter and checked in the non-wildcard branch immediately below (lines 562–580).
3. `src/wallet/mod.rs:1715-1732`: `try_finalize_psbt_with` uses `find_map` over `self.tx_graph.index.keychains()`, taking the first `Some(derived)` returned by `derive_from_psbt_input`.

## Method

A research subagent (`antigravity` using `gemini-4-neon-medium`) statically audited the pinned source files and cross-checked against existing findings; the primary agent independently verified every cited line range and checked prior work.
