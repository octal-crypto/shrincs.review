---
id: "EXP-003-p521-packed66-framing-and-ct-boundaries"
type: "explainer"
title: "libsecp521r1: packed66 encodings, v4 SHAKE256 framing, and CT boundaries"
summary: "Walkthrough of rbitcoin-org/libsecp521r1's three key divergences from libsecp256k1: 66-byte packed66 point encoding (where 0x00^66 is a valid public key), libp521/v4 length-framed SHAKE256 domain separation, and where constant-time vs variable-time paths meet, with worked exercises."
authors: [95519094]
agent:
  tool: "antigravity"
  model: "gemini-4-neon-medium"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.10"
  guardrail_encountered: false
created: "2026-12-19"
updated: "2026-12-19"
baseline: "R4"
license: "MIT"
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/eckey_impl.h"
    blob: "ffa2d7c46d333bc5c2ac4d9864092369fae28f3c"
    lines: "23-53"
    symbol: "p521_eckey_pubkey_parse_packed and p521_eckey_pubkey_serialize_packed"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/eckey_impl.h#L23-L53"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/field_9x58_impl.h"
    blob: "9add48b40288726187fb58d64249f0a3587b246b"
    lines: "262-272"
    symbol: "p521_fe_impl_set_bytes_limit (9x58 backend)"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/field_9x58_impl.h#L262-L272"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/field_21x25_impl.h"
    blob: "0ba766e7357c1d18aebd5e841677ca7de5f9924e"
    lines: "191-198"
    symbol: "p521_fe_impl_set_bytes_limit (21x25 backend)"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/field_21x25_impl.h#L191-L198"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/p521_impl.h"
    blob: "96863a2cd061c76388cd4fe181b1edc6cbefa648"
    lines: "259-326"
    symbol: "secp521r1_pubkey_load, ec_pubkey_parse, ec_pubkey_serialize"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/p521_impl.h#L259-L326"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/shake256_impl.h"
    blob: "c83552060c21676b6322ce9bc6d93e13d68b273c"
    lines: "122-147"
    symbol: "p521_shake256_v4_write_frame, p521_shake256_v4_init, p521_shake256_v4_finish"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/shake256_impl.h#L122-L147"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/p521_impl.h"
    blob: "96863a2cd061c76388cd4fe181b1edc6cbefa648"
    lines: "844-854"
    symbol: "p521_schnorr_challenge (66-byte SHAKE256 output)"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/p521_impl.h#L844-L854"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/modules/extrakeys/main_impl.h"
    blob: "7816ab856a9da5ae98e15dbf68fcd644b8305c80"
    lines: "82-127"
    symbol: "secp521r1_keypair_tweak_add (built vs static context)"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/modules/extrakeys/main_impl.h#L82-L127"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/modules/silentpayments/main_impl.h"
    blob: "6c109d312c71c08a3f45acb6a9fe7493c84b7fb6"
    lines: "69-125"
    symbol: "p521_sp_create_shared_secret, p521_sp_create_output_tweak, p521_sp_create_output_pubkey"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/modules/silentpayments/main_impl.h#L69-L125"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/doc/silentpayments.md"
    blob: "28fca25dbfb66ed748d91e17e01faf407d6100d3"
    lines: "22-35"
    symbol: "P-521 (0, +-sqrt(b)) validity and Silent Payments constant-time scope"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/doc/silentpayments.md#L22-L35"
  - pin: "PIN-R4-net-node"
    path: "doc/p2mr-pqc.md"
    blob: "3b020bd70810c933a4b8315e2915e1bd0ffa10ea"
    lines: "142-178"
    symbol: "ECC leaf version (0xc4) and Hybrid 0xc2 SHRINCS + P-521 Schnorr"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/doc/p2mr-pqc.md#L142-L178"
links:
  - type: "explains"
    target: "CON-ecc-primitives-p521-vs-decaf448"
  - type: "cites"
    target: "IMP-ext-libsecp521r1"
  - type: "cites"
    target: "SPC-nist-sp800-186-p521"
  - type: "cites"
    target: "COD-ext-libsecp521r1-packed66-encodings"
  - type: "cites"
    target: "COD-ext-libsecp521r1-shake256-hash-sizing"
  - type: "cites"
    target: "COD-ext-libsecp521r1-schnorr-nonces-protections"
  - type: "cites"
    target: "FND-106428"
    note: "Static-context secp521r1_keypair_tweak_add variable-time fallback documented in Section 3."
---

# NIST P-521 in `libsecp521r1`: `packed66` encodings, `libp521/v4` framing, and constant-time boundaries

**Short answer: do not port `libsecp256k1` mental models directly to `libsecp521r1`.** Because NIST P-521 operates over the 521-bit Mersenne prime `p = 2^521 - 1` (requiring 66 bytes = 528 bits with 7 unused high bits per coordinate), `libsecp521r1` introduces three structural differences that repeatedly trip up auditors and wallet implementers:

1. **66-byte `packed66` encodings** pack the `y`-parity bit directly into bit 7 of byte 0 (leaving bits `6..1` reserved zero and bit `0` as `x[520]`). Because `CURVE_B` is a quadratic residue mod `p`, **66 zero bytes (`0x00^66`) decode to a valid public key `(0, +sqrt(b))`**, unlike `libsecp256k1` where `0x00^33` is invalid.
2. **`libp521/v4` length-framed SHAKE256** (`rate = 136` bytes, `capacity = 512` bits) replaces fixed-width SHA-256 tagged hashes so that a 66-byte (`528`-bit) challenge or nonce squeeze reduces modulo the 521-bit group order `n` with statistical distance `~2^-262.49` and full **256-bit** classical collision resistance (`min(528/2, 512/2) = 256`).
3. **Constant-time vs variable-time boundaries** rely on explicit `ecmult_gen_ctx` initialization (`secp521r1_context_randomize` for non-trivial `proj_blind`) and explicit `secp521r1_declassify` calls. Assuming `libsecp256k1` defaults leads to real constant-time surprises on static contexts and Silent Payments output tweaking.

**Learning goals.** After this module you can (1) determine whether any 66-byte string is a valid `packed66` public key, including the `x = 0`, `x = p - 1`, and `x = p` boundary cases; (2) compute the exact byte stream absorbed by `libp521/v4` SHAKE256 domain separation and its collision/uniformity bounds; and (3) trace which `libsecp521r1` APIs run constant-time vs variable-time on secret scalars and tweaks.

## Sources and revisions

| What | Pin | Revision |
|---|---|---|
| `packed66` parse/serialize, `set_bytes_limit`, `pubkey_load`/`serialize` | `PIN-EXT-ext-libsecp521r1` | `rbitcoin-org/libsecp521r1` at `5576d1da62415864b2046e0e208ad63f89d95258`: `eckey_impl.h` (`ffa2d7c4`), `field_9x58_impl.h` (`9add48b4`), `field_21x25_impl.h` (`0ba766e7`), `p521_impl.h` (`96863a2c`) |
| `libp521/v4` SHAKE256 framing & 66-byte Schnorr challenge | `PIN-EXT-ext-libsecp521r1` | `shake256_impl.h` (`c8355206`), `p521_impl.h:844-854` (`96863a2c`) |
| Constant-time boundaries in `extrakeys` and `silentpayments` | `PIN-EXT-ext-libsecp521r1` | `modules/extrakeys/main_impl.h` (`7816ab85`), `modules/silentpayments/main_impl.h` (`6c109d31`), `doc/silentpayments.md` (`28fca25d`) |
| P2MR `0xc4` ECC leaf & `0xc2` hybrid SHRINCS + P-521 context | `PIN-R4-net-node` | `shrincsnet/bitcoin-dev` at `d8b78453361927175ce9c3c4465bd9294659f26a`: `doc/p2mr-pqc.md` (`3b020bd7`) |

## Terms

- **Mersenne prime `p`**: `p = 2^521 - 1`, the prime field modulus of NIST P-521 (`SPC-nist-sp800-186-p521`). Every field element fits in 521 bits (66 bytes with 7 leading zero bits).
- **`packed66`**: The 66-byte compressed public-key format in `libsecp521r1`: byte 0 packs `y_odd << 7` in bit 7, six mandatory zero bits in bits `6..1`, and `x[520]` in bit 0; bytes `1..65` hold `x[519..0]` big-endian.
- **`libp521/v4` framing**: Length-prefixed SHAKE256 domain separation `D(L, tag, in1, ...) = SHAKE256(F("libp521/v4") || F("SHAKE256") || F(tag) || U64_BE(L) || F(in1) || ...)` where `F(x) = U64_BE(len(x)) || x`.
- **Declassification (`secp521r1_declassify`)**: Annotation wrapping `SECP256K1_CHECKMEM_DEFINE` that marks a value as public before variable-time operations (such as `p521_fe_normalize_var` or `p521_ecmult`).

## 1. The 66-byte `packed66` layout and its three boundary traps

On `secp256k1` (`p < 2^256`), a 32-byte `x`-coordinate leaves no spare bit for `y`-parity, so compressed keys add a 1-byte prefix (`0x02` or `0x03`, 33 bytes total) and `0x00^33` is automatically invalid. On NIST P-521, `x` takes 521 bits, leaving **7 spare bits** in the top byte of a 66-byte big-endian buffer (`eckey_impl.h:23-53`):

| Byte 0 bits | Meaning | Valid values |
|---|---|---|
| Bit 7 (`0x80`) | `y` parity (`0` = even, `1` = odd) | `0` or `1` |
| Bits `6..1` (`0x7e`) | Reserved | **Must be `0`** |
| Bit 0 (`0x01`) | Top bit `x[520]` of `x` | `0` or `1` |

Consequently, byte 0 of any valid `packed66` key must be one of **`0x00`, `0x01`, `0x80`, or `0x81`**. Three boundary cases follow directly from the pinned field decoder `p521_fe_impl_set_bytes_limit` (`field_9x58_impl.h:262-272`, `field_21x25_impl.h:191-198`):

1. **`x = 0` (`0x00^66` and `0x80 || 0x00^65`) IS VALID**: On NIST P-521 (`y^2 = x^3 - 3x + b mod p`), `b` is a quadratic residue mod `p` (`b^((p-1)/2) ≡ 1 mod p`). Therefore `(0, +sqrt(b))` (even `y`) encodes as **`0x00^66`**, and `(0, p - sqrt(b))` (odd `y`) encodes as **`0x80 || 0x00^65`**. Unlike `secp256k1`, **zeroing a 66-byte `packed66` buffer on error (`memset(output, 0, 66)` in `p521_impl.h:318`) writes a valid, parseable public key** rather than an invalid sentinel.
2. **`x = p - 1 = 2^521 - 2` (`0x01 || 0xFF^64 || 0xFE`) IS VALID**: `p - 1` has least-significant bit `0`, so `r->n[0] = P521_FE_M - 1 != P521_FE_M` and `set_bytes_limit` returns `1`. Moreover `(-1)^3 - 3(-1) + b ≡ b + 2 (mod p)` is a quadratic residue (`Legendre(b + 2, p) = 1`), so two valid on-curve points `(p - 1, ±sqrt(b + 2))` exist and are accepted.
3. **`x = p = 2^521 - 1` (`0x01 || 0xFF^65`) IS REJECTED**: `p` is the unique 521-bit all-ones integer (`all == P521_FE_M` and top limb `== P521_FE_TOPM`), which `set_bytes_limit` rejects with `overflow = 1`.

## 2. `libp521/v4` SHAKE256 framing: why 66 bytes and what security it gives

A 512-bit fixed hash like SHA-512 cannot cover NIST P-521's 521-bit group order `n`: a 64-byte output leaves the top 9 bits zero (confining challenges or scalars to `[0, 2^512)`, which reduces interval-DLP resistance by `4.5` bits to `O(2^256)`). `libsecp521r1` instead uses **SHAKE256** (`P521_SHAKE256_RATE = 136` bytes = `1088` bits; capacity `c = 1600 - 1088 = 512` bits) with `libp521/v4` length framing (`shake256_impl.h:122-147`):

- **Domain separation**: `p521_shake256_v4_init(&st, tag, tag_len, out_len)` writes `F("libp521/v4")` (18 B) `|| F("SHAKE256")` (16 B) `|| F(tag)` (`8 + tag_len` B) `|| U64_BE(out_len)` (8 B). Every subsequent input is framed with its own 8-byte big-endian length prefix (`F(in)`), preventing cross-domain or boundary ambiguity.
- **Uniformity mod `n`**: `p521_schnorr_challenge` (`p521_impl.h:844-854`) squeezes `66` bytes (`528` bits = `7` bits wider than `n`) and reduces via `p521_scalar_set_b66_wide`. Because `n = 2^521 - d` with `d < 2^259`, the exact statistical distance from uniform on `[0, n)` is `r(n - r)/(n * 2^528) ≈ 2^-262.49` (where `r = 2^528 mod n`).
- **Classical collision strength**: Under NIST FIPS 202 (Table 4), SHAKE256 with `d`-bit output has classical collision resistance `min(d/2, c/2) = min(d/2, 256)`. For `d = 528` bits (`d/2 = 264`), the 66-byte challenge achieves **256 bits** of classical collision resistance (not 128 bits), within `4.5` bits of P-521's `2^260.5` Pollard-rho bound.

## 3. Constant-time vs variable-time boundaries

`libsecp521r1` separates constant-time primitives (`p521_ecmult_gen`, `p521_ecmult_const`, `p521_ge_set_gej`, `p521_fe_inv`, `p521_fe_normalize`) from variable-time public-data helpers (`p521_ecmult`, `p521_ge_set_gej_var`, `p521_fe_inv_var`, `p521_fe_normalize_var`, `p521_gej_double_var`). Three boundaries require careful attention:

1. **Static context fallback (`FND-106428`)**: In `secp521r1_keypair_tweak_add` (`extrakeys/main_impl.h:100-122`), if `ecmult_gen_ctx` is built, the function runs constant-time in both `sk` and `tweak66` via `p521_ecmult_gen`. If `ecmult_gen_ctx` is *not* built (e.g., `secp521r1_context_static`), the `else` branch (`L112-116`) falls back to `secp521r1_ec_pubkey_tweak_add_helper` -> variable-time `p521_ecmult` -> `p521_ge_set_gej_var` -> `p521_fe_inv_var` -> `p521_fe_normalize_var`.
2. **Default projective blinding**: `p521_ecmult_gen_context_build` initializes `proj_blind = 1` (unblinded deterministic state) via `p521_ecmult_gen_blind(ctx, NULL)`. Callers must invoke `secp521r1_context_randomize` with a 32-byte seed to activate random projective and scalar blinding.
3. **Silent Payments `t_k` declassification**: `p521_sp_create_shared_secret` (`silentpayments/main_impl.h:69-88`) runs constant-time via `p521_ecmult_const`, `p521_ge_set_gej`, and `p521_fe_normalize`. However, `p521_sp_create_output_tweak` (`L105`) calls `secp521r1_declassify` on `t_k` before variable-time `p521_eckey_pubkey_tweak_add` — and this helper is shared by both `recipient_scan_outputs` (`L620`) and `sender_create_outputs` (`L278` -> `L116`).

## 4. Exercise

Evaluate each of the four cases against pinned `libsecp521r1` (`5576d1da`):

1. **Case A**: A caller passes `0x00^66` to `secp521r1_ec_pubkey_parse`. Does parsing succeed or fail? What point does it represent?
2. **Case B**: A caller passes `0x01 || 0xFF^64 || 0xFE` (`2^521 - 2`) vs `0x01 || 0xFF^65` (`2^521 - 1`) to `p521_fe_impl_set_bytes_limit`. Which returns `1` and which returns `0`?
3. **Case C**: What is the exact classical collision resistance (in bits) of `p521_schnorr_challenge`'s 66-byte SHAKE256 output, and how many header bytes does `p521_shake256_v4_init(&st, "schnorr/nonce", 13, 66)` absorb before `masked[66]`?
4. **Case D**: A wallet uses `secp521r1_context_static` to call `secp521r1_keypair_tweak_add` with a secret `tweak66`. Does the call stay constant-time?

## 5. Answer key

1. **Case A**: **Succeeds (`return 1`)**. Byte 0 is `0x00` (even `y`, reserved bits `0`, `x[520] = 0`), `x = 0 < p`, and `rhs = b` is a quadratic residue mod `p`. It parses to `(0, +sqrt(b))` (`y` even).
2. **Case B**: **`2^521 - 2` (`p - 1`) returns `1` (accepted)** because `r->n[0] = P521_FE_M - 1 != P521_FE_M`, and `(p - 1, ±sqrt(b + 2))` are valid on-curve points. **`2^521 - 1` (`p`) returns `0` (rejected)** because every limb is all-ones (`all == P521_FE_M` and top limb `== P521_FE_TOPM`).
3. **Case C**: **256 bits** (`min(528/2, 512/2) = 256` per FIPS 202 Table 4). `v4_init` absorbs `18 + 16 + (8 + 13) + 8 = 63` bytes (`bytes 0..62`) before `masked`'s 8-byte length prefix (`bytes 63..70`) and `masked[0..65]`.
4. **Case D**: **No.** Because `p521_ecmult_gen_context_is_built` is false on `secp521r1_context_static`, `extrakeys/main_impl.h:112-116` takes the variable-time `secp521r1_ec_pubkey_tweak_add_helper` path (the accepted static-context fallback finding `FND-106428`).

## 6. Outside this module

This module covers static source semantics at `PIN-EXT-ext-libsecp521r1` commit `5576d1da62415864b2046e0e208ad63f89d95258`. Compiler codegen (e.g., whether a specific compiler version emits branchless instructions for bitwise comparisons), hardware fault-injection models, and Decaf448 / Curve448 implementations (`libgoldilocks`, `schnorr448`) are outside its scope.

## Related records

- `CON-ecc-primitives-p521-vs-decaf448`
- `IMP-ext-libsecp521r1`
- `SPC-nist-sp800-186-p521`
- `COD-ext-libsecp521r1-packed66-encodings`
- `COD-ext-libsecp521r1-shake256-hash-sizing`
- `COD-ext-libsecp521r1-schnorr-nonces-protections`
- `FND-106428`
