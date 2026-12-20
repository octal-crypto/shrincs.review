---
id: "FND-129388"
type: "finding"
title: "Field parser rejection audit cites nonexistent run_ctime_tests instead of run_field_scalar_group_ctime_tests"
summary: "An archived libsecp521r1 audit labels p521/src/ctime_tests.c lines 73-90 as run_ctime_tests, which does not exist in the repository; those lines reside inside static void run_field_scalar_group_ctime_tests(void) (lines 60-140)."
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
task: "TASK-087164"
lease: "LSE-144035"
finding_type: "discrepancy"
claimed_severity: "informational"
finder_confidence: 0.99
claim: "GRV-077684 labels p521/src/ctime_tests.c lines 73-90 with nonexistent function name run_ctime_tests (0 occurrences in the repository); those lines reside inside static void run_field_scalar_group_ctime_tests(void) (lines 60-140)."
targets:
  - "IMP-ext-libsecp521r1"
  - "COD-ext-libsecp521r1-packed66-encodings"
  - "COD-ext-libsecp521r1-scalar-group-ecmult"
  - "GRV-077684"
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/ctime_tests.c"
    blob: "ae2df246c225fc0d39776ca1858ed25c598b32b4"
    lines: "60-90"
    symbol: "run_field_scalar_group_ctime_tests"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/ctime_tests.c#L60-L90"
links:
  - type: "about"
    target: "IMP-ext-libsecp521r1"
  - type: "about"
    target: "COD-ext-libsecp521r1-packed66-encodings"
  - type: "about"
    target: "COD-ext-libsecp521r1-scalar-group-ecmult"
  - type: "cites"
    target: "GRV-077684"
    note: "Archived null-result record attributing p521/src/ctime_tests.c lines 73-90 to nonexistent function run_ctime_tests."
assumptions:
  - "rbitcoin-org/libsecp521r1 is evaluated at commit 5576d1da62415864b2046e0e208ad63f89d95258."
evidence: "Full-tree word-boundary search finds zero occurrences of run_ctime_tests. In p521/src/ctime_tests.c (blob ae2df246c225fc0d39776ca1858ed25c598b32b4), lines 73-90 reside inside static void run_field_scalar_group_ctime_tests(void) (lines 60-140)."
prior_art: "Checked upstream/main findings (including FND-106146 on COD-ext-libsecp521r1-packed66-encodings), graveyard records, and GitHub pull requests; FND-106146 addresses a different issue and no existing finding or PR reports the nonexistent symbol run_ctime_tests in GRV-077684."
severity_argument: "Informational record discrepancy: the constant-time field parsing tests in run_field_scalar_group_ctime_tests execute normally, so there is no library defect, only a nonexistent function name in the archived review record."
evidence_receipts:
  - claim: "p521/src/ctime_tests.c lines 73-90 sit inside run_field_scalar_group_ctime_tests (lines 60-140); run_ctime_tests has 0 occurrences."
    pin_index: 0
    method: "source"
    result: "supports"
    limitations: "Applies to commit 5576d1da62415864b2046e0e208ad63f89d95258."
follow_ups:
  - title: "Verify GRV-077684 pin symbol fix from run_ctime_tests to run_field_scalar_group_ctime_tests"
    question: "Confirm that updating GRV-077684 pins[4] from run_ctime_tests to run_field_scalar_group_ctime_tests resolves all symbol references in GRV-077684."
    why: "Ensures GRV-077684 pins resolve cleanly against p521/src/ctime_tests.c."
    targets: ["IMP-ext-libsecp521r1", "COD-ext-libsecp521r1-field-safegcd"]
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "Verify secp521r1_declassify only fires when SECP521R1_FLAGS_BIT_CONTEXT_DECLASSIFY is set"
    question: "In p521/src/p521_impl.h lines 253-257, confirm that secp521r1_declassify gates SECP256K1_CHECKMEM_DEFINE on ctx->declassify and never declassifies secret scalars or comb indices."
    why: "Confirms constant-time taint discipline under Valgrind and MSan."
    targets: ["IMP-ext-libsecp521r1", "COD-ext-libsecp521r1-scalar-group-ecmult"]
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

In the archived `libsecp521r1` audit of `p521_fe_set_bytes_limit` rejection timing, the fifth source reference (lines 82-86) labels `p521/src/ctime_tests.c` lines 73-90 with the symbol `run_ctime_tests`.

## The issue

This finding is about the archived `libsecp521r1` review record, not a bug in the C library. The identifier `run_ctime_tests` does not exist anywhere in the repository. Lines 73-90 of `p521/src/ctime_tests.c` belong to `static void run_field_scalar_group_ctime_tests(void)`, which spans lines 60-140.

## Does it matter

Impact is informational only. The constant-time field parsing tests inside `run_field_scalar_group_ctime_tests` compile and run normally, so library and test behavior is unaffected, but the nonexistent function name `run_ctime_tests` breaks automated symbol lookups against the pinned source tree.

## What would fix it

Replace `run_ctime_tests` with `run_field_scalar_group_ctime_tests` in the archived review record's fifth source reference.

## Words I introduce

None. All terms come directly from `p521/src/ctime_tests.c` and the cited review record.

## Detailed Verification

### 1. Answer to `TASK-087164` (`secp521r1_declassify` under Valgrind/MSan)

Inspecting `p521/src/p521_impl.h` lines 126, 161, 168, and 253-257 confirms:

- `secp521r1_declassify(ctx, x, len)` only invokes `SECP256K1_CHECKMEM_DEFINE(x, len)` when `ctx->declassify` is enabled (which requires `SECP256K1_CHECKMEM_RUNNING()` at context creation).
- All 9x64/18x30 secret scalars, blinding factors, and 11x6x8 comb indices remain marked secret (`CHECKMEM_UNDEFINE`) throughout computation; `secp521r1_declassify` is applied only to public outputs (public keys, nonces `R`, boolean validity flags) so CI constant-time checks remain intact.

### 2. Objective Discrepancy in `GRV-077684`

In `graveyard/GRV-077684.md`:
- `pins[4]` (lines 82-86): `path: "p521/src/ctime_tests.c"`, `lines: "73-90"`, `symbol: "run_ctime_tests"`

Word-boundary search (`git grep -w run_ctime_tests`) across the pinned repository at `5576d1da62415864b2046e0e208ad63f89d95258` returns **0** occurrences. Lines 73-90 of `p521/src/ctime_tests.c` (blob `ae2df246c225fc0d39776ca1858ed25c598b32b4`) reside inside `static void run_field_scalar_group_ctime_tests(void)` (lines 60-140).
