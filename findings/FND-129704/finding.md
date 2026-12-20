---
id: "FND-129704"
type: "finding"
title: "Schnorr self-verify audit cites nonexistent run_ctime_tests instead of run_api_ctime_tests"
summary: "An archived libsecp521r1 audit labels p521/src/ctime_tests.c lines 222-234 as run_ctime_tests, which does not exist in the repository; those lines reside inside static void run_api_ctime_tests(secp521r1_context *ctx) (lines 142-536)."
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
task: "TASK-087271"
lease: "LSE-144345"
finding_type: "discrepancy"
claimed_severity: "informational"
finder_confidence: 0.99
claim: "GRV-081767 labels p521/src/ctime_tests.c lines 222-234 with nonexistent function name run_ctime_tests (0 occurrences in the repository); those lines reside inside static void run_api_ctime_tests(secp521r1_context *ctx) (lines 142-536)."
targets:
  - "IMP-ext-libsecp521r1"
  - "COD-ext-libsecp521r1-packed66-encodings"
  - "COD-ext-libsecp521r1-schnorr-nonces-protections"
  - "GRV-081767"
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/ctime_tests.c"
    blob: "ae2df246c225fc0d39776ca1858ed25c598b32b4"
    lines: "142-234"
    symbol: "run_api_ctime_tests"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/ctime_tests.c#L142-L234"
links:
  - type: "about"
    target: "IMP-ext-libsecp521r1"
  - type: "about"
    target: "COD-ext-libsecp521r1-packed66-encodings"
  - type: "about"
    target: "COD-ext-libsecp521r1-schnorr-nonces-protections"
  - type: "cites"
    target: "GRV-081767"
    note: "Archived null-result record attributing p521/src/ctime_tests.c lines 222-234 to nonexistent function run_ctime_tests."
assumptions:
  - "rbitcoin-org/libsecp521r1 is evaluated at commit 5576d1da62415864b2046e0e208ad63f89d95258."
evidence: "Full-tree word-boundary search finds zero occurrences of run_ctime_tests. In p521/src/ctime_tests.c (blob ae2df246c225fc0d39776ca1858ed25c598b32b4), lines 222-234 reside inside static void run_api_ctime_tests(secp521r1_context *ctx) (lines 142-536)."
prior_art: "Checked upstream/main findings (including FND-106428 on COD-ext-libsecp521r1-schnorr-nonces-protections), graveyard records, and GitHub pull requests; FND-106428 addresses a different issue and no existing finding or PR reports the nonexistent symbol run_ctime_tests in GRV-081767."
severity_argument: "Informational record discrepancy: the constant-time Schnorr signing tests in run_api_ctime_tests execute normally, so there is no library defect, only a nonexistent function name in the archived review record."
evidence_receipts:
  - claim: "p521/src/ctime_tests.c lines 222-234 sit inside run_api_ctime_tests (lines 142-536); run_ctime_tests has 0 occurrences."
    pin_index: 0
    method: "source"
    result: "supports"
    limitations: "Applies to commit 5576d1da62415864b2046e0e208ad63f89d95258."
follow_ups:
  - title: "Verify GRV-081767 pin symbol fix from run_ctime_tests to run_api_ctime_tests"
    question: "Confirm that updating GRV-081767 pins[1] from run_ctime_tests to run_api_ctime_tests resolves all symbol references in GRV-081767."
    why: "Ensures GRV-081767 pins resolve cleanly against p521/src/ctime_tests.c."
    targets: ["IMP-ext-libsecp521r1", "COD-ext-libsecp521r1-schnorr-nonces-protections"]
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "Verify p521_scalar_get_b66 guarantees byte 0 upper 7 bits are zero for all reduced scalars"
    question: "In p521/src/scalar_impl.h and p521/src/modules/extrakeys/main_impl.h lines 107-120, confirm that p521_scalar_get_b66 always writes (out[0] & 0xfe) == 0 because every normalized scalar satisfies s < n < 2^521."
    why: "Confirms canonical 521-bit scalar serialization into keypair->data[0..65]."
    targets: ["IMP-ext-libsecp521r1", "COD-ext-libsecp521r1-packed66-encodings"]
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

In the archived `libsecp521r1` audit of Schnorr signer self-verification test coverage, the second source reference (lines 40-45) labels `p521/src/ctime_tests.c` lines 222-234 with the symbol `run_ctime_tests`.

## The issue

This finding is about the archived `libsecp521r1` review record, not a bug in the C library. The identifier `run_ctime_tests` does not exist anywhere in the repository. Lines 222-234 of `p521/src/ctime_tests.c` belong to `static void run_api_ctime_tests(secp521r1_context *ctx)`, which spans lines 142-536.

## Does it matter

Impact is informational only. The constant-time Schnorr signing tests inside `run_api_ctime_tests` compile and run normally, so library and test behavior is unaffected, but the nonexistent function name `run_ctime_tests` breaks automated symbol lookups against the pinned source tree.

## What would fix it

Replace `run_ctime_tests` with `run_api_ctime_tests` in the archived review record's second source reference.

## Words I introduce

None. All terms come directly from `p521/src/ctime_tests.c` and the cited review record.

## Detailed Verification

### 1. Answer to `TASK-087271` (`p521_scalar_get_b66` byte 0 bits 7..1 at `p521/src/modules/extrakeys/main_impl.h:107-120`)

Inspecting `p521/src/modules/extrakeys/main_impl.h` lines 107 and 118 and `p521/src/scalar_impl.h` confirms that `p521_scalar` maintains the canonical invariant `0 <= sk < n < 2^521` (with limb `d[8] <= 1`), and `p521_scalar_get_b66` extracts `out[0] = (unsigned char)a->d[8]` in constant time with no branches, guaranteeing `(keypair->data[0] & 0xfe) == 0`.

### 2. Objective Discrepancy in `GRV-081767`

In `graveyard/GRV-081767.md`:
- `pins[1]` (lines 40-45): `path: "p521/src/ctime_tests.c"`, `lines: "222-234"`, `symbol: "run_ctime_tests"`

Word-boundary search (`git grep -w run_ctime_tests`) across the pinned repository at `5576d1da62415864b2046e0e208ad63f89d95258` returns **0** occurrences. Lines 222-234 of `p521/src/ctime_tests.c` (blob `ae2df246c225fc0d39776ca1858ed25c598b32b4`) reside inside `static void run_api_ctime_tests(secp521r1_context *ctx)` (lines 142-536).
