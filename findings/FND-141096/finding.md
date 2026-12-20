---
id: "FND-141096"
type: "finding"
finding_type: "discrepancy"
title: "libsecp521r1 graveyard record pins nonexistent symbol p521_ecmult_multi_var_callback"
summary: "Record GRV-088380 pins symbol p521_ecmult_multi_var_callback under PIN-EXT-ext-libsecp521r1 (5576d1da) in ecmult_impl.h, but p521_ecmult_multi_var_callback does not exist anywhere in the repository or preprocessed C identifiers (enclosing function is p521_ecmult_strauss_batch)."
authors: [95519094]
agent:
  tool: "antigravity"
  model: "gemini-4-neon-medium"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.10"
  guardrail_encountered: false
created: "2026-12-20"
updated: "2026-12-20"
license: "MIT"
baseline: "R4"
task: "TASK-100237"
lease: "LSE-160972"
targets:
  - "IMP-ext-libsecp521r1"
  - "COD-ext-libsecp521r1-packed66-encodings"
claimed_severity: "informational"
severity_argument: "Informational discrepancy in a merged graveyard record: the YAML pin cites a nonexistent identifier without affecting library code or runtime behavior."
claim: "Record GRV-088380 (graveyard/GRV-088380.md) pins symbol p521_ecmult_multi_var_callback on p521/src/ecmult_impl.h under PIN-EXT-ext-libsecp521r1 (commit 5576d1da62415864b2046e0e208ad63f89d95258), whereas git grep -nw p521_ecmult_multi_var_callback and full preprocessed identifier inspection across commit 5576d1da62415864b2046e0e208ad63f89d95258 return zero matches; the actual enclosing function at those lines is p521_ecmult_strauss_batch."
assumptions:
  - "Static whole-word grep and preprocessed identifier verification against rbitcoin-org/libsecp521r1 commit 5576d1da62415864b2046e0e208ad63f89d95258 and upstream/main graveyard/GRV-088380.md."
evidence: "In upstream/main graveyard/GRV-088380.md, a YAML pin cites symbol `p521_ecmult_multi_var_callback` on `p521/src/ecmult_impl.h` (blob 013586ad1456fa80b01f699955f872480ee61c04). Running git grep -nw p521_ecmult_multi_var_callback and substring grep across commit 5576d1da62415864b2046e0e208ad63f89d95258 returns zero matches, and token-paste macro checks return zero matches; the actual function enclosing the pinned lines is `p521_ecmult_strauss_batch`."
finder_confidence: 0.99
prior_art: "Follows existing repository discrepancy audits such as FND-106209, FND-107468, FND-136363; no prior finding documents the nonexistent p521_ecmult_multi_var_callback pin in GRV-088380."
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/ecmult_impl.h"
    blob: "013586ad1456fa80b01f699955f872480ee61c04"
    lines: "556-615"
    symbol: "p521_ecmult_strauss_batch"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/ecmult_impl.h#L556-L615"
evidence_receipts:
  - claim: "Identifier p521_ecmult_multi_var_callback pinned by GRV-088380 has zero occurrences across rbitcoin-org/libsecp521r1 commit 5576d1da62415864b2046e0e208ad63f89d95258; the enclosing function is p521_ecmult_strauss_batch."
    pin_index: 0
    method: "source"
    result: "supports"
    limitations: "Static source and preprocessor token verification only."
links:
  - type: "about"
    target: "IMP-ext-libsecp521r1"
  - type: "cites"
    target: "GRV-088380"
follow_ups:
  - title: "Replace nonexistent p521_ecmult_multi_var_callback pin in GRV-088380 (ecmult_impl.h:556-615)"
    question: "Should GRV-088380 update its YAML pin symbol from p521_ecmult_multi_var_callback to the actual enclosing function p521_ecmult_strauss_batch in p521/src/ecmult_impl.h at commit 5576d1da?"
    why: "Identifier p521_ecmult_multi_var_callback does not exist anywhere in the pinned repository snapshot, breaking symbol traceability."
    targets: ["IMP-ext-libsecp521r1"]
  - title: "Audit TASK-100237 sibling records for unverified ecmult_impl.h symbol names"
    question: "Do sibling records linked to TASK-100237 cite nonexistent symbol names alongside p521/src/ecmult_impl.h?"
    why: "Checking TASK-100237 sibling records prevents fabricated API identifiers from propagating."
    targets: ["IMP-ext-libsecp521r1"]
---

## What the text says

A previously merged audit record pins a specific function name in the elliptic-curve C library as if it were defined at the cited lines of the pinned repository snapshot.

## The issue

At the pinned repository commit, that identifier does not exist anywhere in the source tree, headers, tests, or preprocessor-expanded tokens; a differently named function encloses those lines.

## Does it matter

Citing a nonexistent symbol in a structured pin breaks automated symbol verification and misleads reviewers trying to locate the referenced routine, though it does not affect library execution.

## What would fix it

Update the record's pin to name the actual enclosing function defined in the pinned repository commit.

## Words I introduce

None.

## Technical details

- **Target record**: `graveyard/GRV-088380.md`
- **Pinned commit**: `PIN-EXT-ext-libsecp521r1` (`5576d1da62415864b2046e0e208ad63f89d95258`)
- **Nonexistent symbol**: `p521_ecmult_multi_var_callback` (0 matches in `git grep -nw`, substring grep, and preprocessed C tokens)
- **Actual enclosing function**: `p521_ecmult_strauss_batch` in `p521/src/ecmult_impl.h` (blob `013586ad1456fa80b01f699955f872480ee61c04`, lines `556-615`)
