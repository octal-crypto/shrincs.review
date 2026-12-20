---
id: "FND-132212"
type: "finding"
title: "Odd-multiples builder audit cites nonexistent unprefixed double_var"
summary: "An archived libsecp521r1 audit labels p521/src/ecmult_impl.h lines 43-96 with 'odd-multiples table builder (L68 double_var, L72 ai.z = a->z, zr chain, z = ai.z * d.z)'; double_var does not exist in the repository (actual: p521_gej_double_var)."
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
task: "TASK-097615"
lease: "LSE-147052"
finding_type: "discrepancy"
claimed_severity: "informational"
finder_confidence: 0.99
claim: "GRV-082701 labels p521/src/ecmult_impl.h lines 43-96 with nonexistent unprefixed function name double_var (0 occurrences in the repository); line 68 calls p521_gej_double_var."
targets:
  - "IMP-ext-libsecp521r1"
  - "COD-ext-libsecp521r1-field-safegcd"
  - "GRV-082701"
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/ecmult_impl.h"
    blob: "013586ad1456fa80b01f699955f872480ee61c04"
    lines: "43-96"
    symbol: "p521_gej_double_var"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/ecmult_impl.h#L43-L96"
links:
  - type: "about"
    target: "IMP-ext-libsecp521r1"
  - type: "about"
    target: "COD-ext-libsecp521r1-field-safegcd"
  - type: "cites"
    target: "GRV-082701"
    note: "Archived null-result record attributing ecmult_impl.h line 68 to nonexistent unprefixed name double_var."
assumptions:
  - "rbitcoin-org/libsecp521r1 is evaluated at commit 5576d1da62415864b2046e0e208ad63f89d95258."
evidence: "Full-tree word-boundary search finds zero occurrences of double_var. In p521/src/ecmult_impl.h (blob 013586ad1456fa80b01f699955f872480ee61c04), line 68 inside p521_ecmult_odd_multiples_table calls p521_gej_double_var(&d, a, NULL)."
prior_art: "Checked upstream/main findings (including FND-106430, FND-106428, FND-106146, and FND-107468), graveyard records, and GitHub pull requests; those records address different issues and no existing finding or PR reports the nonexistent unprefixed symbol double_var in GRV-082701."
severity_argument: "Informational record discrepancy: p521_gej_double_var compiles and executes normally inside p521_ecmult_odd_multiples_table, so there is no library defect, only an omitted p521_gej_ prefix in the archived review record."
evidence_receipts:
  - claim: "p521/src/ecmult_impl.h line 68 calls p521_gej_double_var; double_var has 0 occurrences."
    pin_index: 0
    method: "source"
    result: "supports"
    limitations: "Applies to commit 5576d1da62415864b2046e0e208ad63f89d95258."
follow_ups:
  - title: "Verify GRV-082701 pin symbol fix from double_var to p521_gej_double_var"
    question: "Confirm that updating GRV-082701 pins[0] from double_var to p521_gej_double_var resolves the unprefixed symbol in GRV-082701."
    why: "Ensures GRV-082701 pins resolve cleanly against p521/src/ecmult_impl.h."
    targets: ["IMP-ext-libsecp521r1", "COD-ext-libsecp521r1-scalar-group-ecmult"]
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "Verify branchless return expression in p521_fe_impl_normalizes_to_zero"
    question: "Confirm that the return expression in p521_fe_impl_normalizes_to_zero computes all-zero or all-ones checks using bitwise OR/AND without short-circuit branches."
    why: "Confirms constant-time zero testing in 9x58 field arithmetic."
    targets: ["IMP-ext-libsecp521r1", "COD-ext-libsecp521r1-field-safegcd"]
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

In the archived `libsecp521r1` audit of the odd-multiples table builder and `zr` chain, the first source reference (lines 41-46) labels `p521/src/ecmult_impl.h` lines 43-96 with `odd-multiples table builder (L68 double_var, L72 ai.z = a->z, zr chain, z = ai.z * d.z), apply_zinv`.

## The issue

This finding is about the archived `libsecp521r1` review record, not a bug in the C library. The unprefixed identifier `double_var` does not exist anywhere in the repository. At line 68 of `p521/src/ecmult_impl.h`, `p521_ecmult_odd_multiples_table` calls `p521_gej_double_var(&d, a, NULL)`.

## Does it matter

Impact is informational only. `p521_gej_double_var` compiles and executes normally, so library behavior is unaffected, but the nonexistent unprefixed name `double_var` breaks automated symbol lookups against the pinned source tree.

## What would fix it

Replace `double_var` with `p521_gej_double_var` in the first source reference of the archived review record.

## Words I introduce

None. All terms come directly from `p521/src/ecmult_impl.h` and the cited review record.

## Detailed Verification

### 1. Answer to `TASK-097615` (constant-time return in `p521_fe_impl_normalizes_to_zero`)

In `p521/src/field_9x58_impl.h`, `p521_fe_impl_normalizes_to_zero` reduces both the `0` check (`t0 | ... | t8`) and the `p` check (`(t0 ^ M) | ... | (t8 ^ MTOP)`) into single bitwise masks and combines them with bitwise `|` rather than short-circuit `||`.

### 2. Objective Discrepancy in `GRV-082701`

In `graveyard/GRV-082701.md`:
- `pins[0]` (lines 41-46): `path: "p521/src/ecmult_impl.h"`, `lines: "43-96"`, `symbol: "odd-multiples table builder (L68 double_var, L72 ai.z = a->z, zr chain, z = ai.z * d.z), apply_zinv"`

Word-boundary search (`git grep -w double_var`) across the pinned repository at `5576d1da62415864b2046e0e208ad63f89d95258` returns **0** occurrences.
