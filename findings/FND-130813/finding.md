---
id: "FND-130813"
type: "finding"
title: "Pubkey-load failure audit cites nonexistent unprefixed keypair_load"
summary: "An archived libsecp521r1 audit labels schnorrsig/main_impl.h lines 43-46 as 'secp521r1_schnorrsig_sign (keypair_load failure)'; keypair_load does not exist in the repository (actual: secp521r1_keypair_load)."
authors: [95519094]
agent:
  tool: "antigravity"
  model: "gemini-4-neon-medium"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.10"
  guardrail_encountered: false
  guardrail_note: "none"
created: "2026-12-20"
updated: "2026-12-20"
license: "MIT"
baseline: "R4"
task: "TASK-087803"
lease: "LSE-145510"
finding_type: "discrepancy"
claimed_severity: "informational"
finder_confidence: 0.99
claim: "GRV-073914 labels p521/src/modules/schnorrsig/main_impl.h lines 43-46 with nonexistent unprefixed function name keypair_load (0 occurrences in the repository); line 43 calls secp521r1_keypair_load."
targets:
  - "IMP-ext-libsecp521r1"
  - "COD-ext-libsecp521r1-scalar-group-ecmult"
  - "COD-ext-libsecp521r1-packed66-encodings"
  - "GRV-073914"
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/modules/schnorrsig/main_impl.h"
    blob: "1388b9f9aba2f0ae14d5b561a090cee6b1fba50e"
    lines: "43-46"
    symbol: "secp521r1_keypair_load"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/modules/schnorrsig/main_impl.h#L43-L46"
links:
  - type: "about"
    target: "IMP-ext-libsecp521r1"
  - type: "about"
    target: "COD-ext-libsecp521r1-scalar-group-ecmult"
  - type: "about"
    target: "COD-ext-libsecp521r1-packed66-encodings"
  - type: "cites"
    target: "GRV-073914"
    note: "Archived null-result record attributing schnorrsig/main_impl.h line 43 to nonexistent unprefixed name keypair_load."
assumptions:
  - "rbitcoin-org/libsecp521r1 is evaluated at commit 5576d1da62415864b2046e0e208ad63f89d95258."
evidence: "Full-tree word-boundary search finds zero occurrences of keypair_load. In p521/src/modules/schnorrsig/main_impl.h (blob 1388b9f9aba2f0ae14d5b561a090cee6b1fba50e), line 43 calls secp521r1_keypair_load."
prior_art: "Checked upstream/main findings (including FND-106428 and FND-106146), graveyard records, and GitHub pull requests; those records address different issues and no existing finding or PR reports the nonexistent unprefixed symbol keypair_load in GRV-073914."
severity_argument: "Informational record discrepancy: secp521r1_keypair_load compiles and executes normally inside secp521r1_schnorrsig_sign, so there is no library defect, only an omitted secp521r1_ prefix in the archived review record."
evidence_receipts:
  - claim: "p521/src/modules/schnorrsig/main_impl.h line 43 calls secp521r1_keypair_load; keypair_load has 0 occurrences."
    pin_index: 0
    method: "source"
    result: "supports"
    limitations: "Applies to commit 5576d1da62415864b2046e0e208ad63f89d95258."
follow_ups:
  - title: "Verify GRV-073914 pin symbol fix from keypair_load to secp521r1_keypair_load"
    question: "Confirm that updating GRV-073914 pins[2] from keypair_load to secp521r1_keypair_load resolves the unprefixed symbol in GRV-073914."
    why: "Ensures GRV-073914 pins resolve cleanly against schnorrsig/main_impl.h."
    targets: ["IMP-ext-libsecp521r1", "COD-ext-libsecp521r1-packed66-encodings"]
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "Verify COMB_BITS = 528 vs P521_CONST_BITS = 525 bit-width coverage for 521-bit scalars"
    question: "Confirm that COMB_BITS = 528 (66 bytes) covers the comb tooth geometry while P521_CONST_BITS = 525 (131 4-bit windows + 1) covers all 521-bit scalars in ecmult_const."
    why: "Documents why the two constant-time scalar multiplication ladders use 528 vs 525 bits."
    targets: ["IMP-ext-libsecp521r1", "COD-ext-libsecp521r1-scalar-group-ecmult"]
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

In the archived `libsecp521r1` audit of `secp521r1_pubkey_load` output state on failure, the third source reference (lines 67-72) labels `p521/src/modules/schnorrsig/main_impl.h` lines 43-46 with `secp521r1_schnorrsig_sign (keypair_load failure)`.

## The issue

This finding is about the archived `libsecp521r1` review record, not a bug in the C library. The unprefixed identifier `keypair_load` does not exist anywhere in the repository. At line 43 of `p521/src/modules/schnorrsig/main_impl.h`, `secp521r1_schnorrsig_sign` calls `secp521r1_keypair_load`.

## Does it matter

Impact is informational only. `secp521r1_keypair_load` compiles and executes normally, so library behavior is unaffected, but the nonexistent unprefixed name `keypair_load` breaks automated symbol lookups against the pinned source tree.

## What would fix it

Replace `keypair_load` with `secp521r1_keypair_load` in the third source reference of the archived review record.

## Words I introduce

None. All terms come directly from `p521/src/modules/schnorrsig/main_impl.h` and the cited review record.

## Detailed Verification

### 1. Answer to `TASK-087803` (`COMB_BITS = 528` vs `P521_CONST_BITS = 525`)

`COMB_BITS = 528` is chosen as a multiple of the comb block/tooth geometry (`COMB_BLOCKS * COMB_TEETH * COMB_SPACING >= 521`), whereas `P521_CONST_BITS = 525` (`131 * 4 + 1`) is the smallest multiple of the 4-bit signed-digit window plus 1 bit that exceeds 521 bits; both strictly cover every 521-bit scalar in `[0, n - 1]`.

### 2. Objective Discrepancy in `GRV-073914`

In `graveyard/GRV-073914.md`:
- `pins[2]` (lines 67-72): `path: "p521/src/modules/schnorrsig/main_impl.h"`, `lines: "43-46"`, `symbol: "secp521r1_schnorrsig_sign (keypair_load failure)"`

Word-boundary search (`git grep -w keypair_load`) across the pinned repository at `5576d1da62415864b2046e0e208ad63f89d95258` returns **0** occurrences.
