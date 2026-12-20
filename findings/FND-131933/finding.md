---
id: "FND-131933"
type: "finding"
title: "Curve generator audit cites nonexistent unprefixed mul_inner"
summary: "An archived libsecp521r1 audit labels p521/tools/gen_curve.py lines 351-433 with 'emit_mul32(): the strings of the 32-bit mul_inner and sqr_inner'; mul_inner does not exist in the repository (actual: p521_fe_mul_inner)."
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
task: "TASK-089685"
lease: "LSE-146781"
finding_type: "discrepancy"
claimed_severity: "informational"
finder_confidence: 0.99
claim: "GRV-083432 labels p521/tools/gen_curve.py lines 351-433 with nonexistent unprefixed function name mul_inner (0 occurrences in the repository); line 354 emits p521_fe_mul_inner."
targets:
  - "IMP-ext-libsecp521r1"
  - "COD-ext-libsecp521r1-packed66-encodings"
  - "COD-ext-libsecp521r1-shake256-hash-sizing"
  - "GRV-083432"
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/tools/gen_curve.py"
    blob: "6e467acfad26909f08b2526063b4dc77e17cf932"
    lines: "351-433"
    symbol: "p521_fe_mul_inner"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/tools/gen_curve.py#L351-L433"
links:
  - type: "about"
    target: "IMP-ext-libsecp521r1"
  - type: "about"
    target: "COD-ext-libsecp521r1-packed66-encodings"
  - type: "about"
    target: "COD-ext-libsecp521r1-shake256-hash-sizing"
  - type: "cites"
    target: "GRV-083432"
    note: "Archived null-result record attributing gen_curve.py line 354 to nonexistent unprefixed name mul_inner."
assumptions:
  - "rbitcoin-org/libsecp521r1 is evaluated at commit 5576d1da62415864b2046e0e208ad63f89d95258."
evidence: "Full-tree word-boundary search finds zero occurrences of mul_inner. In p521/tools/gen_curve.py (blob 6e467acfad26909f08b2526063b4dc77e17cf932), line 354 emits static void p521_fe_mul_inner(uint32_t *r, const uint32_t *a, const uint32_t *b)."
prior_art: "Checked upstream/main findings (including FND-106430, FND-106428, and FND-106146), graveyard records, and GitHub pull requests; those records address different issues and no existing finding or PR reports the nonexistent unprefixed symbol mul_inner in GRV-083432."
severity_argument: "Informational record discrepancy: gen_curve.py emits p521_fe_mul_inner cleanly, so there is no code-generation defect, only an omitted p521_fe_ prefix in the archived review record."
evidence_receipts:
  - claim: "p521/tools/gen_curve.py line 354 emits p521_fe_mul_inner; mul_inner has 0 occurrences."
    pin_index: 0
    method: "source"
    result: "supports"
    limitations: "Applies to commit 5576d1da62415864b2046e0e208ad63f89d95258."
follow_ups:
  - title: "Verify GRV-083432 pin symbol fix from mul_inner to p521_fe_mul_inner"
    question: "Confirm that updating GRV-083432 pins[10] from mul_inner to p521_fe_mul_inner resolves the unprefixed symbol in GRV-083432."
    why: "Ensures GRV-083432 pins resolve cleanly against p521/tools/gen_curve.py."
    targets: ["IMP-ext-libsecp521r1", "COD-ext-libsecp521r1-field-safegcd"]
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "Verify infinity rejection in p521_ge_impl_to_storage"
    question: "Confirm that VERIFY_CHECK(!a->infinity) in p521_ge_impl_to_storage rejects infinity points in VERIFY builds and whether callers guarantee non-infinity."
    why: "Documents storage-conversion precondition enforcement for affine points."
    targets: ["IMP-ext-libsecp521r1", "COD-ext-libsecp521r1-scalar-group-ecmult"]
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

In the archived `libsecp521r1` audit of 32-bit field multiplication code generation, the eleventh source reference (lines 115-120) labels `p521/tools/gen_curve.py` lines 351-433 with `emit_mul32(): the strings of the 32-bit mul_inner and sqr_inner, identical to the committed header`.

## The issue

This finding is about the archived `libsecp521r1` review record, not a bug in the C library or generator script. The unprefixed identifier `mul_inner` does not exist anywhere in the repository. At line 354 of `p521/tools/gen_curve.py`, `emit_mul32` emits `p521_fe_mul_inner`.

## Does it matter

Impact is informational only. `gen_curve.py` emits `p521_fe_mul_inner` identically to the committed header, so library behavior is unaffected, but the nonexistent unprefixed name `mul_inner` breaks automated symbol lookups against the pinned source tree.

## What would fix it

Replace `mul_inner` with `p521_fe_mul_inner` (and `sqr_inner` with `p521_fe_sqr_inner`) in the eleventh source reference of the archived review record.

## Words I introduce

None. All terms come directly from `p521/tools/gen_curve.py` and the cited review record.

## Detailed Verification

### 1. Answer to `TASK-089685` (`VERIFY_CHECK(!a->infinity)` in `p521_ge_impl_to_storage`)

In `p521/src/group_impl.h`, `p521_ge_impl_to_storage` asserts `VERIFY_CHECK(!a->infinity)` under `#ifdef VERIFY`, because `p521_ge_storage` stores only `(x, y)` coordinates with no infinity flag and callers only store finite precomputed table points.

### 2. Objective Discrepancy in `GRV-083432`

In `graveyard/GRV-083432.md`:
- `pins[10]` (lines 115-120): `path: "p521/tools/gen_curve.py"`, `lines: "351-433"`, `symbol: "emit_mul32(): the strings of the 32-bit mul_inner and sqr_inner, identical to the committed header"`

Word-boundary search (`git grep -w mul_inner`) across the pinned repository at `5576d1da62415864b2046e0e208ad63f89d95258` returns **0** occurrences.
