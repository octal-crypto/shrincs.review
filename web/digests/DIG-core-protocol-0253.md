---
id: "DIG-core-protocol-0253"
type: "web-digest"
title: "libsecp521r1 packed66 encodings, adaptor paths, and HD derivation at R4: 40 merged records"
summary: "Synthesizes 40 merged core-protocol graveyard records (39 accepted, 1 rejected) on libsecp521r1 at R4 covering packed66 parsing and normalization, adaptor signature arithmetic and secret clearing, scalar zero policies, MuSig nonce stride, HD derivation, and test fixtures."
authors: [95519094]
agent:
  tool: "antigravity"
  model: "gemini-4-neon-medium"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.11"
  subagents:
    - model: "claude-opus-5-6"
      role: "independent digest auditor"
    - model: "gpt-6.3-astra"
      role: "independent digest auditor"
  guardrail_encountered: false
license: "MIT"
task: "TASK-955992"
lease: "LSE-228693"
baseline: "R4"
created: "2026-12-23"
updated: "2026-12-23"
stratum: "core-protocol"
targets:
  - "COD-ext-libsecp521r1-packed66-encodings"
themes:
  - "packed66-byte0-rules"
  - "canonical-bounds-and-parsing"
  - "coordinate-normalization-and-parity"
  - "adaptor-signature-conformance"
  - "constant-time-scalar-arithmetic"
  - "secret-buffer-clearing"
  - "scalar-zero-policies"
  - "hd-derivation-and-framing"
  - "fixture-and-vector-integrity"
links:
  - type: "about"
    target: "COD-ext-libsecp521r1-packed66-encodings"
  - type: "about"
    target: "IMP-ext-libsecp521r1"
cross_stratum_refs: []
follow_ups: []
inputs_merkle_root: "b717467786267bac30ca283fd58fdbee26baeacdade3b3a5aad1ff9a55c9b990"
records:
  - id: "GRV-086091"
    sha256: "e3ae2148e4a9cc89ff5ed5d4a6ea0949afa0da880874c0c328a841f8aa65eb81"
    state: "accepted"
  - id: "GRV-086154"
    sha256: "a1fcf5a5b4eb23f03b1efd92bd983eee5064ab2c940159681ef6ae91920b4ec4"
    state: "accepted"
  - id: "GRV-086159"
    sha256: "8eeb365b6546ee404edcef468688ad3a7787fe2460c0f7cafd9aa2930caf7797"
    state: "accepted"
  - id: "GRV-086161"
    sha256: "b202ecb28e1200d501f50cd26ab04b0f5109a776418c5af127c246cc5d9c4fcd"
    state: "accepted"
  - id: "GRV-086186"
    sha256: "fa034748978bd686512d848bf38511288c98855b219b394ef0ba1cbad5f4db2c"
    state: "accepted"
  - id: "GRV-086208"
    sha256: "98dbb63fd9acd8d57163f80d6122451dc45dd09bda547c66f11f4cf199019d05"
    state: "accepted"
  - id: "GRV-086234"
    sha256: "a197da339684269b5c1a802ce4dcce94c838fe657957d98ab77f3c05f06d31bd"
    state: "accepted"
  - id: "GRV-086260"
    sha256: "b34c6d5e43acfb015a9b6eafcc44753efcc8a7873601d4c8ad1f9fdc0fad07d8"
    state: "accepted"
  - id: "GRV-086266"
    sha256: "573104b35c2e95fe5fc4b857bf53e9a251d2b77197c95732526833543d13a346"
    state: "accepted"
  - id: "GRV-086274"
    sha256: "1a5f46bceb14b564b9c5fde35d691aee1c294b18ce7666ad2845c4d135705bb3"
    state: "accepted"
  - id: "GRV-086289"
    sha256: "4beb3c24aff2e9835b7adf54c0b35488152616d4676447af516ed94859507e8d"
    state: "accepted"
  - id: "GRV-086335"
    sha256: "32df34868f59bd038ed248d4886384e98843c30e01b3b3e942807824a689efcf"
    state: "accepted"
  - id: "GRV-086369"
    sha256: "d6c9ca6064c171d5de9466311b98daa15334ff133acd3b9781c1ab2efbc5ce72"
    state: "accepted"
  - id: "GRV-086390"
    sha256: "2d56e4e70a528dff7ff3d8cfd9b40342b44eea94286f09c00f1b0ce77ad02d05"
    state: "accepted"
  - id: "GRV-086572"
    sha256: "bd0f66a0bef4c9c20896acc5ff3ecaa364a5b919c19f94924608b21f1da00c3c"
    state: "accepted"
  - id: "GRV-086575"
    sha256: "659114db47eb7e67521acbcb7d6b069c61722ef5c33fd36f8c4e7e4f34b8e074"
    state: "accepted"
  - id: "GRV-086600"
    sha256: "f956a1b7bc7aa9c126b49c63f495ea0ff884390f26d720c609500775461f89a4"
    state: "accepted"
  - id: "GRV-086743"
    sha256: "1560e3f9230ac7e0b92ae48a0aa24fdd6c50b4f6110aa70ea67992982ff97030"
    state: "accepted"
  - id: "GRV-086744"
    sha256: "e979379513d581253918ff7de223163ef326a3e44afc4b9b63c09b37e8a137af"
    state: "accepted"
  - id: "GRV-086750"
    sha256: "1fc50b414640b4960aeeec5a26ec976fe277cda1338a6fa09b45221dcfc86966"
    state: "accepted"
  - id: "GRV-086752"
    sha256: "8fca36d2e99978546bbec44c206cebf6cbb3ae3dd5d7449d4f3d167aaa8bb42a"
    state: "accepted"
  - id: "GRV-086753"
    sha256: "fa0c4b0ad1edb9ce1a3e3a4c2317143c116f66ad3aa6014e83695355329758dd"
    state: "rejected"
  - id: "GRV-086774"
    sha256: "f7d4addbb2a9040738b5d2a0c8347af79af7aa92e2c425815d03b464fb0a5d2c"
    state: "accepted"
  - id: "GRV-086846"
    sha256: "a027acd72d9f9fd37ff0c610f2e677b0db549b1197363eb1424456f92ba7f4a4"
    state: "accepted"
  - id: "GRV-086924"
    sha256: "3c1b120cf83bcacfc6747946e3ff5cf3f1fab6e23a6b88425bccdc4f11ffa9f5"
    state: "accepted"
  - id: "GRV-087019"
    sha256: "5f18c30060be09b1eb97673c976b1b707ce7cbe83f43826dc9c26449708593ac"
    state: "accepted"
  - id: "GRV-087151"
    sha256: "9db6e482c31a60569efd2de6971daea63f747681e3b6c55ec1bbdc747740b9e0"
    state: "accepted"
  - id: "GRV-087495"
    sha256: "6fe4747e2e5e937e175eb22153e489c5ff47b118366dfcebc9b3fd6143c5a91c"
    state: "accepted"
  - id: "GRV-087501"
    sha256: "1858a6670ef22a5b63615639c646f01345d4298c121dac07289da432eb708bbb"
    state: "accepted"
  - id: "GRV-087506"
    sha256: "d155d5a660f563fc059157edd076f40a6b379cf312f1a576ada938ca1ae734cf"
    state: "accepted"
  - id: "GRV-087509"
    sha256: "21ef4631fea7ae800d6877735eb17ad67efcd36bc71a636b1e78c13ee26a2903"
    state: "accepted"
  - id: "GRV-087515"
    sha256: "0595f0fe02d1e73f9a53a56c40f746a105683c084851162c458b1218c129b978"
    state: "accepted"
  - id: "GRV-087533"
    sha256: "bfd5ba096844015a8ab34853d123497de66cf735356987eaa2ea742f6fe228f6"
    state: "accepted"
  - id: "GRV-087568"
    sha256: "7e53a866517ad779fd7fd469dfda73d34a83617a0cc89eb8fdbd87d9ebfba58a"
    state: "accepted"
  - id: "GRV-087587"
    sha256: "e221b50d4f2ae8be8e3a725a5b28953d70026680c1afc15fd9f4b6834718483f"
    state: "accepted"
  - id: "GRV-087701"
    sha256: "d2e54d30d782f627616c1469ec5c214f46cc0e79eaab79c71f879a8e6fd04d67"
    state: "accepted"
  - id: "GRV-087745"
    sha256: "95426322fb31b9b91e4feb8cdf3e7535edaca1e576b6ecad6142e589aa9ea278"
    state: "accepted"
  - id: "GRV-087748"
    sha256: "b3e7986c0aca2ea50a5d2bd14354d2c5392092dc87e702da3fa2362afe17c1b9"
    state: "accepted"
  - id: "GRV-087756"
    sha256: "ac7911f8f78bddc68917c21234fdd074353093350eb67a3d5b7f372c7577433f"
    state: "accepted"
  - id: "GRV-087785"
    sha256: "f5d7325e072d7e617aa0cb24660ee747bf5fa3dbd7361cee92a1140fbcc6015e"
    state: "accepted"
---
# libsecp521r1 Packed66 Encodings, Adaptor Paths, and HD Derivation Digest (R4)

## Scope

This digest synthesizes 40 merged graveyard records in the `core-protocol` stratum at baseline `R4`, targeting `COD-ext-libsecp521r1-packed66-encodings` on `rbitcoin-org/libsecp521r1` at `PIN-EXT-ext-libsecp521r1` (commit `5576d1da62415864b2046e0e208ad63f89d95258`). Of the 40 member records, 39 are `accepted` null-result or question-answer verifications and 1 (`GRV-086753`) is `rejected`. No `FND-*` records are included in this batch.

## Confirmed discrepancies

- None in this 40-record batch (all 40 member records are graveyard records: 39 accepted null-result verifications and 1 rejected record, tracked under Unverified boundaries below).

## Verified invariants

### Packed66 header rules, canonical bounds, and point parsing

- **Reserved-bit rejection across all canonical byte-0 prefixes:** `p521_eckey_pubkey_parse_packed` (`p521/src/eckey_impl.h:29`) rejects all 63 nonzero `0x7e` reserved-bit masks before masking bit 0 across all four canonical prefixes `{0x81, 0x80, 0x01, 0x00}` represented in `roasbeef_vectors.h` (L47/54/72/76), verified by static source audit and offline Python decoding `[GRV-087785]`.
- **Branchless byte-0 parity and x-top-bit extraction in compiler codegen:** Across nine `gcc 13.3.0` x86-64 configurations (`-O0`, `-O1`, `-O2`, `-O3`, `-Os`, plus `-march=x86-64-v2` and `-march=x86-64-v3` at `-O2` and `-O3`), the `y_odd` and `xbuf[0]` masks (`eckey_impl.h:32-33`) on `adaptor.txt` line 1 `public` (`0x81`) lower to shift/and instructions only; the sole conditional branch in the prefix path is the source-level `0x7e` reserved-bit check at L29 (verified on a clean-room C replica) `[GRV-086750]`.
- **Zero-x packed66 public keys vs. secret-key rejection:** Both `0x00^66` and `0x80||0x00^65` decode as valid finite curve points with `x = 0` (even and odd `y`); although `p521_impl.h:282` unconditionally clears the output before parsing, both inputs succeed and overwrite that initialization with the parsed point (never hitting the failure return), whereas the secret-key parser rejects both inputs and zeroes its output scalar (read-only static check and inline bit algebra) `[GRV-087151]`.
- **Hybrid and uncompressed `y = p` rejection order:** In the 133-byte C parser branch (`eckey_impl.h:66-76`), `p521_fe_set_bytes_limit` rejects `y = p = 2^521 - 1` on both `9x58` and `21x25` backends before hybrid parity (`0x06`/`0x07`) or curve membership checks (verified via source inspection and Python model, without executing C) `[GRV-086234]`.
- **All-zero wire bytes and `_ext` infinity sentinel:** Neither `p521_ge_from_bytes` nor `p521_ge_from_bytes_ext` rejects all-zero bytes at the parse layer; `_ext` encodes infinity as `0x40 || 0x00^131`, while all-zero decodes to canonical `x = 0, y = 0, infinity = 0` and is rejected by `p521_ge_is_valid_var` (`0 != b`) `[GRV-086154]`.
- **Partial mutation safety in `p521_ge_set_xo_var`:** Leaving `r->x` written and `infinity` stale upon square-root failure is caller-safe across all in-tree callers because every caller checks or propagates the return value and `secp521r1_ec_pubkey_parse` saves the point only on success `[GRV-086369]`.
- **Nonzero shared `Z` for all accepted finite points:** Every finite P-521 point accepted by the 66-, 67-, and 133-byte public-key readers yields nonzero `2y` (shared `Z`), because `y = 0` would imply order 2, which cannot divide NIST P-521's odd group order `[GRV-086161]`.
- **Exact serializer length gates:** `secp521r1_ec_pubkey_serialize` (`p521_impl.h:292-326`, `eckey_impl.h:82-115`) clears `*outputlen` on entry, checks the flag type at L304 before mode dispatch (`len >= 66/67/133` via `ARG_CHECK` before `memset`/write, with `ARG_CHECK(0)` fallback for unknown modes), and sets `*outputlen` to exact `66`, `67`, or `133` on success `[GRV-086274]`.

### Coordinate normalization, point storage, parity consistency, and declassification

- **Full normalization before point storage packing:** `group_impl.h:835-842` copies and fully normalizes both coordinates before packing, producing identical storage words within each layout (`9x58` and `21x25`) for each point separately across canonical and redundant (`+ p`, magnitude 1) `x = 0` inputs under the finite-point precondition `[GRV-086091]`.
- **Cross-format `y`-parity equivalence:** `p521_ge_to_bytes` (`group_impl.h:865-873`) normalizes `y` to `[0, p - 1]` and writes `BE66(y)` preserving its low bit (`y.n[0] & 1`), while `p521_eckey_pubkey_serialize_packed` (`eckey_impl.h:41-53`) normalizes `y` to `[0, p - 1]` and explicitly extracts parity from `y.n[0] & 1` on both `9x58` and `21x25` backends, ensuring `buf[131] & 1 == (pub66[0] >> 7)` for every finite point `[GRV-086186]`.
- **Normalization after negation on `adaptor.txt` line 1 `public`:** Decoding line 1 `public` (`81a73d...ad7d`, `3*G`) yields an even principal square root that `set_xo_var` negates to unnormalized `3p + y` (even limb 0); `p521_ge_to_bytes` (`group_impl.h:865-873`) fully normalizes coordinates before writing bytes, and `p521_eckey_pubkey_serialize_packed` (`eckey_impl.h:41-53`) fully normalizes `y mod (2^521 - 1)` before `p521_fe_is_odd`, reproducing exact `byte[0] = 0x81` `[GRV-086752]`.
- **Unnormalized output of `p521_ge_set_ge_zinv`:** `p521_ge_set_ge_zinv` (`group_impl.h:68-81`) outputs `r->y` with `magnitude = 1, normalized = 0` in `VERIFY` builds, with no defect in the audited files because its sole caller is internal `p521_ge_impl_table_set_globalz` (`group_impl.h:258`) and every audited `p521_fe_is_odd` call receives normalized `y` (including the hybrid parser, which obtains canonical `y` via `p521_fe_set_bytes_limit`) `[GRV-086208]`.
- **Public-key save normalization vs. packed comparator ordering:** `secp521r1_pubkey_save` (`p521_impl.h:274-275`) delegates to `p521_ge_to_bytes` (normalizing both 66-byte halves into 132 bytes), whereas the public comparator (`p521_impl.h:329-345`) compares 66-byte packed serializations, which can order `G` and `-G` opposite to raw 132-byte coordinate order `[GRV-086390]`.
- **Internal `p521_ge_storage` isolation:** `p521_ge_storage` is an internal limb-array struct restricted to precomputed tables and `cmov`, never exposed by public wrappers or cast to bytes; all 132-byte `BE66(x) || BE66(y)` affine coordinate output passes through `ge_to_bytes`/`fe_get_bytes` `[GRV-086575]`.
- **Declassification boundary between `tweak_mul` and `serialize`:** Chaining `p521_eckey_pubkey_tweak_mul` into `p521_eckey_pubkey_serialize` requires declassifying the resulting point after successful multiplication when secret-derived (prior to `serialize`'s infinity, `normalize_var`, and parity branches), declassifying the return value before any secret-dependent caller branch, and declassifying the L132 zero predicate before entry if `tweak` is secret-derived; all in-tree call chains adhere to this placement `[GRV-086159]`.

### Adaptor signatures, presignature verification, and branchless scalar arithmetic

- **Adaptor point `7G` and addition formula distinction:** `adaptor.txt` line 6 `odd.adaptor` equals `7*G` (odd `y`, byte 0 = `0x80`); `reference.py`'s `point_add` (`L57-72`) uses explicit affine case-splitting for public vector checking, whereas C's constant-time `p521_gej_impl_add_ge` (`group_impl.h:749-804`) uses Brier-Joye unified `a = -3` arithmetic with `cmov` `[GRV-086743]`.
- **Shared `x < p` enforcement for adaptor points and public keys:** `adaptor_presign`, `adaptor_preverify`, and `adaptor_extract` (when `adaptor_point != NULL`, `schnorrsig/main_impl.h:289-294`) all load adaptor points through `secp521r1_pubkey_load` (`p521_impl.h:262-272`), enforcing `x < p = 2^521 - 1` via `p521_fe_set_bytes_limit` identically to public keys `[GRV-086744]`.
- **Variable-time odd-`y` decoding of `odd.presignature` `R'`:** `p521_eckey_pubkey_parse_packed` -> `p521_ge_set_xo_var` decodes `adaptor.txt` line 7 `odd.presignature` `R'` (`0x809bf4...3d8c6`) to its exact odd-`y` root on both `9x58` and `21x25`; parity selection is intentionally variable-time (`_var`) under the assumption that callers supply public or declassified points `[GRV-086774]`.
- **Adaptor fixture label semantics:** In `adaptor.txt`, both adaptor points `T` (lines 2 and 6) carry `0x80` headers matching their odd stored `y` coordinates in `testdata/secp521r1.h`, while the `even`/`odd` prefixes correspond to the `y` parity of the presignature/signature point `R` (line 3/4 `0x01` even, line 7/8 `0x80` odd) `[GRV-086846]`.
- **Strict separation of `R'` and `s'` decoders:** Presignature verification decodes `R'` via `p521_eckey_pubkey_parse_packed` (bit-7 parity, `0x7e` zero check, `< p`) and `s'` via `p521_scalar_set_b66` (`scalar_impl.h:209-224`, which reduces without stripping `0x80` and sets an overflow flag for `w[8] >> 9 != 0` or `>= n`), with the verification caller (`main_impl.h:227-230`) rejecting whenever overflow is set `[GRV-087501]`.
- **Canonical scalar serialization in signature `s`:** `p521_scalar_get_b66` (`scalar_impl.h:242-250`) preserves `a < n < 2^521` (`d[8] <= 0x01ff`), writing byte 66 in `{0x00, 0x01}` with bits 1..7 strictly zero, confirmed on `adaptor.txt` lines 4 and 8 `[GRV-087506]`.
- **Exact 66-byte packed66 challenge framing:** Source audit and offline Python recomputation confirm that challenge hashing for `adaptor.txt` lines 4 and 8 absorbs exact 66-byte `packed66` encodings of `R` (`0x01`/`0x80`) and line 1 `public` (`0x81...ad7d`), each framed with `BE64(66)`; 65-byte, 66-byte x-only, 67-byte SEC1, and 133-byte encodings all fail `[GRV-087509]`.
- **Branchless modular addition (`s' + t mod n`):** In the audited production C scalar arithmetic (excluding the exhaustive-test scalar backend), `p521_scalar_add` propagates carry as a value across 9 limbs via constant-time `addc`, detects `>= n` from the borrow chain, and conditionally subtracts `n` using an all-ones/zero mask without carry- or borrow-dependent C branches `[GRV-087495]`.
- **Branchless conditional scalar negation:** In the audited production C scalar arithmetic (excluding the exhaustive-test scalar backend), `p521_scalar_cond_negate` negates into a local scalar and selects via `p521_scalar_cmov` using a volatile flag mask (no secret-dependent C branch or indexed table), while `adaptor_extract` negates `z` unconditionally once scalar arithmetic is reached and, only when `adaptor_point != NULL`, conditionally selects `1` into `t_eff` (a copy of `t`) via `cmov` before multiplication (`schnorrsig/main_impl.h:307-317`) `[GRV-087568]`.
- **Branchless `s < s'` underflow in `adaptor_extract`:** In the audited production C scalar arithmetic (excluding the exhaustive-test scalar backend, for non-aliased inputs, and subject to the Clang 19.1 `p521_u64_subb` codegen caveat in `FND-122570`), `secp521r1_adaptor_extract` computes `t = s + (-s' mod n) mod n` via `p521_scalar_negate` and `p521_scalar_add` (`p521_sc_csub_n`) without borrow branches, verified by offline Python-model checks across swapped `adaptor.txt` vectors, 17 boundary pairs, and 5,000 random pairs for both arithmetic variants `[GRV-087587]`.
- **Zero-secret rejection and output wipe on identical extract inputs:** After passing argument checks and (when `adaptor_point != NULL`) successful adaptor-point loading, passing `adaptor.txt` line 3 (`even.presignature`) as both `sig132` and `presig132` to `secp521r1_adaptor_extract` (`main_impl.h:276-338`) computes `t = 0`, sets `ok = 0` at L309, returns `0`, and zeroes all 66 bytes of `adaptor_secret66` (an invalid non-NULL adaptor point returns before L309) `[GRV-087533]`.

### Secret clearing, scalar zero policies, and MuSig nonce stride

- **Adaptor Jacobian clearing scope:** `secp521r1_adaptor_presign` clears nonce-derived Jacobian `Rj` with a barriered full-struct clear on every post-load exit; `adaptor_preverify` leaves some Jacobian values unwiped on `R == T` or equation failure, but they derive solely from public inputs, and early curve-decoding failures precede Jacobian initialization (lower-level group-function temporaries are tracked separately in `FND-108185`) `[GRV-087019]`.
- **Barrier-protected adaptor secret clearing:** `secp521r1_adaptor_presign` (`main_impl.h:203-207`) clears secret buffers with `secp256k1_memclear_explicit` (pairing `memset` with a GCC volatile memory barrier against dead-store elimination), whereas `adaptor_preverify` (`main_impl.h:211-249`) operates on public inputs and performs no such explicit clears (consistent with `[GRV-087019]`); lines 5 and 9 of `adaptor.txt` are test-vector secret values (`0x05`, `0x07`), not clearing calls `[GRV-087515]`.
- **HD and masked-scalar temporary clearing:** `secp521r1_hd_xpub_from_xpriv` and `secp521r1_hd_derive_priv` clear `pj`/`p` via `p521_gej_clear`/`p521_ge_clear` on every post-multiply path (`hd/main_impl.h:134-135, 203-204`), and masked-scalar paths clear `gb`/`aj` (`ecmult_gen_impl.h:168`, `ecmult_const_impl.h:119`) `[GRV-086266]`.
- **Scalar zero-acceptance vs. zero-rejection boundaries:** `p521_scalar_set_b66` accepts `[0, n - 1]` (used by `tweak_add`, MuSig keyagg tweak, and signature `r`/`s` parsing); `p521_scalar_set_b66_wide` can also output zero, with Schnorr and adaptor nonce callers explicitly rejecting `k = 0` and HD child derivation permitting a zero tweak while rejecting a zero resulting child key; `p521_scalar_set_b66_seckey` enforces `[1, n - 1]`, and zero is explicitly rejected across Silent Payments `input_hash`/`t_k`/label tweaks, ECDH, `tweak_mul`, and all secret-key/keypair/secnonce/xpriv loads `[GRV-086335]`.
- **MuSig 132-byte pubnonce stride and validation:** At `musig/session_impl.h:235-257`, MuSig pubnonce parsing reads `in132 + 66*i` (bytes `0..65` and `66..131`) with exact 66-byte stride and no over-read while enforcing reserved-bit checks, `x < p`, and P-521 membership on both halves of `p521_rv_shake_nonceB[132]`, and serialization writes `out132 + 66*i` after loading the stored nonce `[GRV-087745]`.

### HD derivation framing, wide reduction, chain codes, and test fixtures

- **HD master transcript framing and length cast:** `hd/master.input` opens with `BE64(10)` followed by ASCII `libp521/v4` (10 bytes); `shake256_impl.h` `write_frame` casts `(uint64_t)len` and `v4_init` frames `domain_suite[10]` by `sizeof`, precluding `size_t`-to-`uint64_t` truncation or length overflow on 32-bit and 64-bit `size_t` hosts `[GRV-087701]`.
- **528-bit wide reduction in HD hardened derivation:** Reducing `p521_rv_hd_hd_hardened_stream[0..65]` (byte 0 = `0x5b`, `hi = 45`) modulo `n` via `p521_scalar_set_b66_wide` reproduces `p521_rv_hd_hd_hardened_scalar[66]` (byte 0 = `0x01`) byte-for-byte; masking byte 0 with `0x01` diverges by `45 * (2^521 - n) mod n` `[GRV-087748]`.
- **Verbatim 64-byte HD master chain-code copy:** All four 64-byte master chain-code slices (`master_stream[66..129]`, `shake_master[66..129]`, `master_private[16..79]`, `master_public[16..79]`) match `SHAKE256(master_input, 130)[66..129]` verbatim (leading byte `0xf0`), confirming `memcpy` in `secp521r1_hd_master` without scalar masking or modular reduction `[GRV-087756]`.
- **HD public fixture parent-fingerprint matrix:** Across the 3x3 public HD fixture comparison (`hd.txt` lines 6, 12, 18 vs. key IDs on lines 4, 10, 16), exactly 2 of 9 comparisons match (hardened -> master `1db56bb0`; normal -> hardened `1f9973a4`; master's zero field matches none), while `test_verify.c` validates full 146-byte serializations rather than cross-row 4-byte equality `[GRV-086289]`.
- **Self-referential index-1 label test comparisons:** In `test_verify.c`, L512-513 compares parsed and original label objects and L470-475/L530 compare the lookup callback's 66 bytes against the cached serialization from L511; separately, `fuzz_p521.c:231-236` round-trips against its own fuzz input buffer without a scan key or index, so none of these paths compares against an independent expected fixture vector `[GRV-086572]`.
- **Vector header generator determinism and row-order sensitivity:** Independent re-rendering of `gen_moduledata.py` confirms uppercasing hex digits leaves the 36,170-byte `roasbeef_vectors.h` header byte-for-byte identical, whereas reversing the 9 adaptor rows changes 4,406 byte positions (starting at offset 20,225) while preserving all 57 array names and decoded contents `[GRV-086600]`.
- **Exhaustive-group literal equivalence across limb layouts:** All 270 test literals (18 lists of `B`, `GX`, `GY` for orders 7, 17, and 61 in `p521_exhaustive_groups.h`) match across the `9x58` (15 hex digits, `ULL`) and `21x25` (7 hex digits, `U`) layouts after radix reformatting, including 121 leading-zero tokens, assuming canonical nonnegative inputs `[GRV-086924]`.
- **Encoding-map graph coverage boundary:** `COD-ext-libsecp521r1-packed66-encodings` and its four outgoing links cover public formats (with `IMP-ext-libsecp521r1` supplying the header declaration), whereas the internal load/save wrappers (`p521_impl.h:262-276`, loader L262-272 and save wrapper L274-276) and coordinate writers (`group_impl.h:865-873`) require two additional source-range lookups `[GRV-086260]`.

## Unverified boundaries

- **Rejected null-result claim on `even.presignature` parity selection (`[GRV-086753]`):** `[GRV-086753]` was `rejected` because it traced only `secp521r1_adaptor_presign` serialization and claimed no even-`y` selection occurs, omitting that `secp521r1_adaptor_preverify` (also invoked at `secp521r1_adaptor_presign` L188) decodes `packed66` via `p521_ge_impl_set_xo_var`, which performs variable-time conditional `y` negation on `adaptor.txt` line 3. Accepted record `[GRV-086774]` audited every in-tree caller and confirmed only public or declassified inputs (with `presig132` explicitly declassified at `main_impl.h:183` before the L188 self-check); only future or external callers beyond that census remain outside the verified boundary.
- **Compiler codegen beyond audited targets and known aliasing limits:** Several constant-time and branchless invariants were verified at the C source level, on clean-room replicas, or only on `gcc 13.3.0` x86-64 (`[GRV-086750]`, `[GRV-087495]`, `[GRV-087568]`, `[GRV-087587]`). As noted in `[GRV-087587]`, `FND-122570` already documents Clang 19.1 compiling `p521_u64_subb` into conditional branches on Thumb-1 (Cortex-M0) and 32-bit PowerPC without `isel`, while its emulated control-flow comparisons found no secret-dependent differences on the other targets it ran, including aarch64 and RISC-V 64 with both clang and gcc; separately, `[GRV-087587]` notes the `VERIFY`-only `VERIFY_CHECK` assertion branch at `scalar_impl.h:95` documented in `GRV-081790` (compiled out in release builds). Still open are compilers and targets outside those runs (such as MSVC), direct disassembly of `p521_scalar_negate` on the two affected Clang targets, and codegen of the byte-0 masks in `[GRV-086750]` beyond `gcc 13.3.0` x86-64. For buffer aliasing, `[GRV-087533]` notes that overlapping `adaptor_secret66` with an input scalar in `secp521r1_adaptor_extract` when `adaptor_point == NULL` is already recorded in `FND-108449` and `FND-112572`.
- **Static-only verification without C test-suite execution:** Multiple records relied strictly on static source reading and inline bit algebra (`[GRV-087151]`) or static inspection paired with offline Python decoding or models (`[GRV-086234]`, `[GRV-086752]`, `[GRV-087509]`, `[GRV-087701]`, `[GRV-087748]`) without compiling or running the upstream C test suite.
- **Independent test vectors for Silent Payments labels and cross-row HD fingerprints:** Within the pinned test files and fixture headers examined, no independent named 66-byte fixture exists for the Silent Payments index-1 label (`[GRV-086572]`), and `test_verify.c` does not directly assert cross-row 4-byte parent-fingerprint equality across HD fixture levels (`[GRV-086289]`).
