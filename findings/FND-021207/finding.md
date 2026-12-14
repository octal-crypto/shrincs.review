---
id: FND-021207
type: finding
title: bdk-dev PsbtUtils::fee_amount and PsbtUtils::fee_rate panic on negative-fee or amount-overflowing PSBTs
summary: In bdk-dev src/psbt/mod.rs:70-87, PsbtUtils::fee_amount returns Option<Amount> but sums input/output amounts with panicking Iterator::sum and calls checked_sub(...).expect(...), causing fee_amount and fee_rate to panic on negative-fee or overflowing PSBTs.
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
lease: LSE-024194
finding_type: impl-bug
claimed_severity: low
targets:
- IMP-net-wallet
pins:
- pin: PIN-R1-net-wallet
  path: src/psbt/mod.rs
  lines: 70-87
  symbol: PsbtUtils::fee_amount and PsbtUtils::fee_rate
  permalink: https://github.com/shrincsnet/bdk-dev/blob/88a2202a87c4cce92db474c5c0c4997ada2d4cab/src/psbt/mod.rs#L70-L87
claim: In shrincsnet/bdk-dev at commit 88a2202a87c4cce92db474c5c0c4997ada2d4cab, PsbtUtils::fee_amount (src/psbt/mod.rs:70-81) has a fallible Option<Amount> return type yet computes input and output totals via Iterator::sum() (which panics on Amount overflow) and subtracts via input_amount.checked_sub(output_amount).expect("input amount must be greater than output amount"). PsbtUtils::fee_rate (lines 83-87) calls self.fee_amount() unconditionally before extracting the transaction, so inspecting any untrusted or partially constructed PSBT with outputs exceeding inputs or overflowing amounts panics the caller.
evidence: Static verification of src/psbt/mod.rs:70-87 in shrincsnet/bdk-dev commit 88a2202a87c4cce92db474c5c0c4997ada2d4cab.
severity_argument: 'Low severity under policy/severity.yaml: causes an unhandled panic (denial of service) when inspecting malformed or negative-fee PSBTs via fallible Option-returning helpers, without affecting unforgeability or key secrecy.'
assumptions:
- Caller invokes PsbtUtils::fee_amount() or fee_rate() on a counterparty-supplied or incomplete PSBT whose outputs exceed inputs or whose amounts overflow Amount.
finder_confidence: 0.9
prior_art: Distinct from FND-020161 (unchecked Amount/FeeRate panics in Wallet::create_tx) and FND-018014 (TxBuilder::current_height); no prior finding covers PsbtUtils::fee_amount / fee_rate.
---

## What the text says

In `bdk-dev`, `src/psbt/mod.rs` lines 70–87 implement `PsbtUtils::fee_amount(&self) -> Option<Amount>` and `PsbtUtils::fee_rate(&self) -> Option<FeeRate>` to compute a PSBT's transaction fee and fee rate from its input UTXOs and outputs.

## The issue

Despite returning `Option<Amount>`, `PsbtUtils::fee_amount` uses `inputs.iter().map(|i| i.value).sum()` and `self.unsigned_tx.output.iter().map(|o| o.value).sum()` (which panic on `u64` satoshi overflow in `bitcoin::Amount`) and then calls `input_amount.checked_sub(output_amount).expect("input amount must be greater than output amount")`. Whenever a PSBT's total output value exceeds its total input value (negative fee) or input/output sums overflow `Amount`, `fee_amount()` panics instead of returning `None`. `PsbtUtils::fee_rate()` calls `self.fee_amount()` on line 84 before attempting `extract_tx()`, inheriting both panics.

## Does it matter

Low severity. Any wallet, co-signer, or service that inspects a counterparty-supplied or partially built PSBT with `fee_amount()` or `fee_rate()` prior to signing will crash with an unhandled panic on malformed or negative-fee PSBTs.

## What would fix it

Use `try_fold(Amount::ZERO, |acc, v| acc.checked_add(v))` for both sums and return `input_amount.checked_sub(output_amount)` directly (propagating `None` instead of calling `.expect(...)`).

## Words I introduce

None.

## Detailed Technical Analysis

In `shrincsnet/bdk-dev` (`88a2202a87c4cce92db474c5c0c4997ada2d4cab`), `src/psbt/mod.rs:70-87`:
```rust
fn fee_amount(&self) -> Option<Amount> {
    let tx = &self.unsigned_tx;
    let utxos: Option<Vec<TxOut>> = (0..tx.input.len()).map(|i| self.get_utxo_for(i)).collect();

    utxos.map(|inputs| {
        let input_amount: Amount = inputs.iter().map(|i| i.value).sum();
        let output_amount: Amount = self.unsigned_tx.output.iter().map(|o| o.value).sum();
        input_amount
            .checked_sub(output_amount)
            .expect("input amount must be greater than output amount")
    })
}

fn fee_rate(&self) -> Option<FeeRate> {
    let fee_amount = self.fee_amount();
    let weight = self.clone().extract_tx().ok()?.weight();
    fee_amount.map(|fee| fee / weight)
}
```
Replacing `.expect(...)` and `.sum()` with checked arithmetic returning `None` prevents crashes on untrusted or incomplete PSBTs.

## Method

A research subagent (`antigravity` using `gemini-4-neon-medium`) statically audited the pinned source files and cross-checked against existing findings; the primary agent independently verified every cited line range and checked prior work.
