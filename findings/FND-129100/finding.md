---
id: "FND-129100"
type: "finding"
title: "Storage cmov audit cites nonexistent run_ctime_tests instead of run_api_ctime_tests"
summary: "An archived libsecp521r1 audit labels p521/src/ctime_tests.c lines 164-231 as run_ctime_tests, which does not exist in the repository; those lines reside inside static void run_api_ctime_tests(secp521r1_context *ctx) (lines 142-536)."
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
task: "TASK-087039"
lease: "LSE-143744"
finding_type: "discrepancy"
claimed_severity: "informational"
finder_confidence: 0.99
claim: "GRV-073417 labels p521/src/ctime_tests.c lines 164-231 with nonexistent function name run_ctime_tests (0 occurrences in the repository); those lines reside inside static void run_api_ctime_tests(secp521r1_context *ctx) (lines 142-536)."
targets:
  - "IMP-ext-libsecp521r1"
  - "COD-ext-libsecp521r1-schnorr-nonces-protections"
  - "COD-ext-libsecp521r1-scalar-group-ecmult"
  - "GRV-073417"
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/ctime_tests.c"
    blob: "ae2df246c225fc0d39776ca1858ed25c598b32b4"
    lines: "142-231"
    symbol: "run_api_ctime_tests"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/ctime_tests.c#L142-L231"
links:
  - type: "about"
    target: "IMP-ext-libsecp521r1"
  - type: "about"
    target: "COD-ext-libsecp521r1-schnorr-nonces-protections"
  - type: "about"
    target: "COD-ext-libsecp521r1-scalar-group-ecmult"
  - type: "cites"
    target: "GRV-073417"
    note: "Archived null-result record attributing p521/src/ctime_tests.c lines 164-231 to nonexistent function run_ctime_tests."
assumptions:
  - "rbitcoin-org/libsecp521r1 is evaluated at commit 5576d1da62415864b2046e0e208ad63f89d95258."
evidence: "Full-tree word-boundary search finds zero occurrences of run_ctime_tests. In p521/src/ctime_tests.c (blob ae2df246c225fc0d39776ca1858ed25c598b32b4), lines 164-231 reside inside static void run_api_ctime_tests(secp521r1_context *ctx) (lines 142-536)."
prior_art: "Checked upstream/main findings (including FND-106428 on COD-ext-libsecp521r1-schnorr-nonces-protections), graveyard records, and GitHub pull requests; FND-106428 addresses a different issue and no existing finding or PR reports the nonexistent symbol run_ctime_tests in GRV-073417."
severity_argument: "Informational record discrepancy: the constant-time API tests in run_api_ctime_tests execute normally, so there is no library defect, only a nonexistent function name in the archived review record."
evidence_receipts:
  - claim: "p521/src/ctime_tests.c lines 164-231 sit inside run_api_ctime_tests (lines 142-536); run_ctime_tests has 0 occurrences."
    pin_index: 0
    method: "source"
    result: "supports"
    limitations: "Applies to commit 5576d1da62415864b2046e0e208ad63f89d95258."
follow_ups:
  - title: "Verify GRV-073417 pin symbol fix from run_ctime_tests to run_api_ctime_tests"
    question: "Confirm that updating GRV-073417 pins[5] from run_ctime_tests to run_api_ctime_tests resolves all symbol references in GRV-073417 against p521/src/ctime_tests.c."
    why: "Ensures GRV-073417 source references resolve cleanly under automated lookup."
    targets: ["IMP-ext-libsecp521r1", "COD-ext-libsecp521r1-schnorr-nonces-protections"]
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "Verify secp521r1_adaptor_presign declassifies R before p521_ge_eq_var(&R, &T) at line 172"
    question: "In p521/src/modules/schnorrsig/main_impl.h lines 169-175, confirm that R = k*G + T is declassified as a public pre-signature nonce point before variable-time comparison against T."
    why: "Confirms constant-time hygiene of the R == T guard in adaptor presigning."
    targets: ["IMP-ext-libsecp521r1", "COD-ext-libsecp521r1-scalar-group-ecmult"]
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

In the archived `libsecp521r1` audit of `p521_fe_storage_cmov` branchlessness in `p521_ecmult_gen`, the sixth source reference (lines 87-92) labels `p521/src/ctime_tests.c` lines 164-231 with the symbol `run_ctime_tests (context_randomize, pubkey_create, keypair_create, schnorrsig_sign)`.

## The issue

This finding is about the archived `libsecp521r1` review record, not a bug in the C library. The identifier `run_ctime_tests` does not exist anywhere in the repository. Lines 164-231 of `p521/src/ctime_tests.c` belong to `static void run_api_ctime_tests(secp521r1_context *ctx)`, which spans lines 142-536.

## Does it matter

Impact is informational only. The constant-time test cases inside `run_api_ctime_tests` compile and run as intended, so library and test behavior is unaffected, but the nonexistent function name breaks automated symbol lookups against the pinned source tree.

## What would fix it

Replace `run_ctime_tests` with `run_api_ctime_tests` in the archived review record's sixth source reference.

## Words I introduce

None. All terms come directly from `p521/src/ctime_tests.c` and the cited review record.

## Detailed Verification

### 1. Answer to `TASK-087039` (`p521_ge_eq_var(&R, &T)` check in `secp521r1_adaptor_presign`)

Inspecting `p521/src/modules/schnorrsig/main_impl.h` lines 161-175 confirms:

- Although `k != 0` at line 161 algebraically implies `k*G != O` and therefore `R = k*G + T != T` in a fault-free execution, checking `p521_ge_eq_var(&R, &T)` at line 172 provides a defensive guard against a hardware fault collapsing `k*G` to infinity (which would otherwise emit a pre-signature with `R == T`).
- Because `R` is published directly in the pre-signature output, declassifying `R` at line 171 before the variable-time `p521_ge_eq_var(&R, &T)` check is sound.

### 2. Objective Discrepancy in `GRV-073417`

In `graveyard/GRV-073417.md`:
- `pins[5]` (lines 87-92): `path: "p521/src/ctime_tests.c"`, `lines: "164-231"`, `symbol: "run_ctime_tests (context_randomize, pubkey_create, keypair_create, schnorrsig_sign)"`

Word-boundary search (`git grep -w run_ctime_tests`) across the pinned repository at `5576d1da62415864b2046e0e208ad63f89d95258` returns **0** occurrences. Lines 164-231 of `p521/src/ctime_tests.c` (blob `ae2df246c225fc0d39776ca1858ed25c598b32b4`) reside inside `static void run_api_ctime_tests(secp521r1_context *ctx)` (lines 142-536).
