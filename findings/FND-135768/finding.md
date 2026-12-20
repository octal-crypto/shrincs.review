---
id: "FND-135768"
type: "finding"
title: "SHAKE256 frame-length audit cites nonexistent unprefixed write_frame"
summary: "An archived libsecp521r1 audit labels p521/src/shake256_impl.h lines 122-141 with 'p521_shake256_v4_init and write_frame length-prefixed framing'; write_frame does not exist in the repository (actual: p521_shake256_v4_write_frame)."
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
task: "TASK-098470"
lease: "LSE-150998"
finding_type: "discrepancy"
claimed_severity: "informational"
finder_confidence: 0.99
claim: "GRV-076282 labels p521/src/shake256_impl.h lines 122-141 with nonexistent unprefixed identifier write_frame (0 occurrences in the repository); line 122 defines p521_shake256_v4_write_frame."
targets:
  - "IMP-ext-libsecp521r1"
  - "COD-ext-libsecp521r1-scalar-group-ecmult"
  - "COD-ext-libsecp521r1-packed66-encodings"
  - "GRV-076282"
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/shake256_impl.h"
    blob: "c83552060c21676b6322ce9bc6d93e13d68b273c"
    lines: "122-141"
    symbol: "p521_shake256_v4_write_frame"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/shake256_impl.h#L122-L141"
links:
  - type: "about"
    target: "IMP-ext-libsecp521r1"
  - type: "about"
    target: "COD-ext-libsecp521r1-scalar-group-ecmult"
  - type: "about"
    target: "COD-ext-libsecp521r1-packed66-encodings"
  - type: "cites"
    target: "GRV-076282"
    note: "Archived null-result record attributing shake256_impl.h line 122 to nonexistent unprefixed name write_frame."
assumptions:
  - "rbitcoin-org/libsecp521r1 is evaluated at commit 5576d1da62415864b2046e0e208ad63f89d95258."
evidence: "Full-tree word-boundary search finds zero occurrences of write_frame. In p521/src/shake256_impl.h (blob c83552060c21676b6322ce9bc6d93e13d68b273c), line 122 defines p521_shake256_v4_write_frame."
prior_art: "Checked upstream/main findings (including FND-106430, FND-106428, FND-106146, and FND-107468), graveyard records, and GitHub pull requests; those records address different issues and no existing finding or PR reports the nonexistent unprefixed symbol write_frame in GRV-076282."
severity_argument: "Informational record discrepancy: p521_shake256_v4_write_frame compiles and executes normally inside shake256_impl.h, so there is no library defect, only an omitted p521_shake256_v4_ prefix in the archived review record."
evidence_receipts:
  - claim: "p521/src/shake256_impl.h line 122 defines p521_shake256_v4_write_frame; write_frame has 0 occurrences."
    pin_index: 0
    method: "source"
    result: "supports"
    limitations: "Applies to commit 5576d1da62415864b2046e0e208ad63f89d95258."
follow_ups:
  - title: "Update GRV-076282 shake256_impl.h:122-141 pin to p521_shake256_v4_write_frame"
    question: "Confirm that updating GRV-076282 pins[2] (shake256_impl.h lines 122-141) from write_frame to p521_shake256_v4_write_frame resolves the unprefixed name in GRV-076282."
    why: "Ensures GRV-076282 pins resolve cleanly against p521/src/shake256_impl.h lines 122-141."
    targets: ["IMP-ext-libsecp521r1", "COD-ext-libsecp521r1-packed66-encodings"]
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "Confirm TASK-098470 default path L51 precomputed_ecmult.c safety"
    question: "Confirm for TASK-098470 whether default path line 51 src/precomputed_ecmult.c can overwrite checked-in files."
    why: "Documents resolution of the carrier task question TASK-098470."
    targets: ["IMP-ext-libsecp521r1", "COD-ext-libsecp521r1-scalar-group-ecmult"]
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

In the archived `libsecp521r1` audit of SHAKE256 v4 frame writing and length encoding, the third source reference labels `p521/src/shake256_impl.h` lines 122-141 with a symbol description referencing `write_frame`.

## The issue

This finding is about the archived `libsecp521r1` review record, not a bug in the C library. The unprefixed identifier `write_frame` does not exist anywhere in the repository. At line 122 of `p521/src/shake256_impl.h`, the source defines `p521_shake256_v4_write_frame`.

## Does it matter

Impact is informational only. `p521_shake256_v4_write_frame` compiles and executes normally, so library behavior is unaffected, but the nonexistent unprefixed name `write_frame` breaks automated symbol lookups against the pinned source tree.

## What would fix it

Replace `write_frame` with `p521_shake256_v4_write_frame` in the third source reference of the archived review record.

## Words I introduce

None. All terms come directly from `p521/src/shake256_impl.h` and the cited review record.

## Detailed Verification

- Record checked: `GRV-076282` (`graveyard/GRV-076282.md` on `upstream/main`).
- Repository checked: `rbitcoin-org/libsecp521r1` at commit `5576d1da62415864b2046e0e208ad63f89d95258`.
- `git grep -w write_frame` returns 0 matches across the entire repository.
- `p521/src/shake256_impl.h` line 122: `static void p521_shake256_v4_write_frame(p521_shake256 *st, const unsigned char *data, size_t len) {`.
