---
id: FND-021151
type: finding
title: bdk-dev FullyNodedExport::export_wallet uses wallet.transactions().next() instead of the minimum confirmation height
summary: In bdk-dev src/wallet/export.rs:192-215, FullyNodedExport::export_wallet takes only wallet.transactions().next() to compute rescan blockheight, but Wallet::transactions() is not sorted ascending by confirmation height, exporting a newer blockheight that misses earlier UTXOs.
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
lease: LSE-024088
finding_type: impl-bug
claimed_severity: low
targets:
- IMP-net-wallet
pins:
- pin: PIN-R1-net-wallet
  path: src/wallet/export.rs
  lines: 192-215
  symbol: FullyNodedExport::export_wallet
  permalink: https://github.com/shrincsnet/bdk-dev/blob/88a2202a87c4cce92db474c5c0c4997ada2d4cab/src/wallet/export.rs#L192-L215
- pin: PIN-R1-net-wallet
  path: src/wallet/mod.rs
  lines: 1070-1102
  symbol: Wallet::transactions and Wallet::transactions_sort_by
  permalink: https://github.com/shrincsnet/bdk-dev/blob/88a2202a87c4cce92db474c5c0c4997ada2d4cab/src/wallet/mod.rs#L1070-L1102
claim: In shrincsnet/bdk-dev at commit 88a2202a87c4cce92db474c5c0c4997ada2d4cab, FullyNodedExport::export_wallet (src/wallet/export.rs:192-215) documents that include_blockheight looks up the oldest transaction in the wallet for rescanning, yet reads only wallet.transactions().next(). Because Wallet::transactions() (src/wallet/mod.rs:1070-1102) delegates to TxGraph::list_canonical_txs without ascending height sorting, export_wallet can emit a later transaction's confirmation height instead of the minimum, causing an importing wallet to skip earlier confirmed transactions and UTXOs.
evidence: Static verification of src/wallet/export.rs:192-215 and src/wallet/mod.rs:1070-1102 in shrincsnet/bdk-dev commit 88a2202a87c4cce92db474c5c0c4997ada2d4cab.
severity_argument: 'Low severity under policy/severity.yaml: a functional deviation that exports a non-minimal rescan blockheight, causing incomplete initial rescan without fund loss or cryptographic compromise.'
assumptions:
- Wallet contains confirmed transactions at multiple block heights and FullyNodedExport::export_wallet is called with include_blockheight = true.
finder_confidence: 0.85
prior_art: Distinct from FND-006558 (pk_mux tr() Core compatibility in export_wallet); no prior finding covers transactions().next() rescan blockheight selection.
---

## What the text says

In `bdk-dev`, `FullyNodedExport::export_wallet` (`src/wallet/export.rs` lines 192–215) documents that when `include_blockheight` is `true`, it looks in the wallet's database for the oldest transaction and exports that height as the earliest block to rescan. `Wallet::transactions` (`src/wallet/mod.rs` lines 1070–1102) returns canonical transactions directly from `TxGraph::list_canonical_txs`, with a separate `Wallet::transactions_sort_by` helper for callers needing sorted order.

## The issue

`export_wallet` calls `wallet.transactions().next()` and extracts `confirmation_height_upper_bound().unwrap_or(0)` from only the first yielded transaction. Because `Wallet::transactions()` does not yield transactions sorted in ascending confirmation-height order, `next()` can return a newer confirmed transaction (or an unconfirmed transaction) rather than the oldest confirmed transaction.

## Does it matter

Low severity. In a wallet with transactions across multiple heights, exporting a newer block height causes an importing wallet (such as FullyNoded or Bitcoin Core) to start rescanning after earlier deposits, missing earlier UTXOs and reporting an incomplete balance until manually rescanned from an earlier height.

## What would fix it

Compute the minimum confirmed height across all wallet transactions via `.filter_map(|tx| tx.chain_position.confirmation_height_upper_bound()).min().unwrap_or(0)` instead of taking `.next()`.

## Words I introduce

None.

## Detailed Technical Analysis

In `shrincsnet/bdk-dev` (`88a2202a87c4cce92db474c5c0c4997ada2d4cab`):
1. `src/wallet/export.rs:205-214`:
   ```rust
   let blockheight = if include_blockheight {
       wallet.transactions().next().map_or(0, |canonical_tx| {
           canonical_tx
               .chain_position
               .confirmation_height_upper_bound()
               .unwrap_or(0)
       })
   } else {
       0
   };
   ```
2. `src/wallet/mod.rs:1070-1102`: `Wallet::transactions()` returns `self.tx_graph.list_canonical_txs(...)` directly without sorting by ascending confirmation height (`transactions_sort_by` exists specifically because `transactions()` is not ordered by height).

## Method

A research subagent (`antigravity` using `gemini-4-neon-medium`) statically audited the pinned source files and cross-checked against existing findings; the primary agent independently verified every cited line range and checked prior work.
