---
id: "FND-132368"
type: "finding"
title: "Field inversion test audit cites nonexistent unprefixed get_bytes"
summary: "An archived libsecp521r1 audit labels p521/src/tests.c lines 86-91 with 'inv then get_bytes without normalize'; get_bytes does not exist in the repository (actual: p521_fe_get_bytes)."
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
task: "TASK-097667"
lease: "LSE-147204"
finding_type: "discrepancy"
claimed_severity: "informational"
finder_confidence: 0.99
claim: "GRV-082436 labels p521/src/tests.c lines 86-91 with nonexistent unprefixed function name get_bytes (0 occurrences in the repository); line 90 calls p521_fe_get_bytes."
targets:
  - "IMP-ext-libsecp521r1"
  - "COD-ext-libsecp521r1-scalar-group-ecmult"
  - "GRV-082436"
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/tests.c"
    blob: "d6e5dcc2728174aebed50d5a26c335980b8f4d4a"
    lines: "86-91"
    symbol: "p521_fe_get_bytes"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/tests.c#L86-L91"
links:
  - type: "about"
    target: "IMP-ext-libsecp521r1"
  - type: "about"
    target: "COD-ext-libsecp521r1-scalar-group-ecmult"
  - type: "cites"
    target: "GRV-082436"
    note: "Archived null-result record attributing tests.c line 90 to nonexistent unprefixed name get_bytes."
assumptions:
  - "rbitcoin-org/libsecp521r1 is evaluated at commit 5576d1da62415864b2046e0e208ad63f89d95258."
evidence: "Full-tree word-boundary search finds zero occurrences of get_bytes. In p521/src/tests.c (blob d6e5dcc2728174aebed50d5a26c335980b8f4d4a), line 90 calls p521_fe_get_bytes."
prior_art: "Checked upstream/main findings (including FND-106430, FND-106428, FND-106146, and FND-107468), graveyard records, and GitHub pull requests; those records address different issues and no existing finding or PR reports the nonexistent unprefixed symbol get_bytes in GRV-082436."
severity_argument: "Informational record discrepancy: p521_fe_get_bytes compiles and executes normally inside tests.c, so there is no library defect, only an omitted p521_fe_ prefix in the archived review record."
evidence_receipts:
  - claim: "p521/src/tests.c line 90 calls p521_fe_get_bytes; get_bytes has 0 occurrences."
    pin_index: 0
    method: "source"
    result: "supports"
    limitations: "Applies to commit 5576d1da62415864b2046e0e208ad63f89d95258."
follow_ups:
  - title: "Verify GRV-082436 pin symbol fix from get_bytes to p521_fe_get_bytes"
    question: "Confirm that updating GRV-082436 pins[8] from get_bytes to p521_fe_get_bytes resolves the unprefixed symbol in GRV-082436."
    why: "Ensures GRV-082436 pins resolve cleanly against p521/src/tests.c."
    targets: ["IMP-ext-libsecp521r1", "COD-ext-libsecp521r1-field-safegcd"]
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "Verify w == 0 handling in p521_ecmult_verify_antipa"
    question: "Confirm that p521_ecmult_verify_antipa handles w == 0 cleanly without misreporting r == infinity."
    why: "Confirms zero-generator-scalar boundary handling in Antipa multi-scalar multiplication."
    targets: ["IMP-ext-libsecp521r1", "COD-ext-libsecp521r1-scalar-group-ecmult"]
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

In the archived `libsecp521r1` audit of field inversion normalization guarantees, the ninth source reference (lines 113-118) labels `p521/src/tests.c` lines 86-91 with `inv then get_bytes without normalize`.

## The issue

This finding is about the archived `libsecp521r1` review record, not a bug in the C library. The unprefixed identifier `get_bytes` does not exist anywhere in the repository. At line 90 of `p521/src/tests.c`, the test calls `p521_fe_get_bytes`.

## Does it matter

Impact is informational only. `p521_fe_get_bytes` compiles and executes normally, so library behavior is unaffected, but the nonexistent unprefixed name `get_bytes` breaks automated symbol lookups against the pinned source tree.

## What would fix it

Replace `get_bytes` with `p521_fe_get_bytes` in the ninth source reference of the archived review record.

## Words I introduce

None. All terms come directly from `p521/src/tests.c` and the cited review record.

## Detailed Verification

### 1. Answer to `TASK-097667` (`w == 0` in `p521_ecmult_verify_antipa`)

In `p521/src/ecmult_impl.h`, when `w == 0`, `p521_scalar_split_g` produces `w0 = w1 = 0` (`bits_w0 = bits_w1 = 0`), so the `G` terms are skipped while the `u*P` and `v*R` terms still execute normally, yielding infinity if and only if `u'*P + v*R == O`.

### 2. Objective Discrepancy in `GRV-082436`

In `graveyard/GRV-082436.md`:
- `pins[8]` (lines 113-118): `path: "p521/src/tests.c"`, `lines: "86-91"`, `symbol: "inv then get_bytes without normalize"`

Word-boundary search (`git grep -w get_bytes`) across the pinned repository at `5576d1da62415864b2046e0e208ad63f89d95258` returns **0** occurrences.
