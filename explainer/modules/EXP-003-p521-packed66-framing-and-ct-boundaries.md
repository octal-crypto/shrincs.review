---
id: "EXP-003-p521-packed66-framing-and-ct-boundaries"
type: "explainer"
title: "libsecp521r1: packed66 encodings, v4 SHAKE256 framing, and CT boundaries"
summary: "Walkthrough of rbitcoin-org/libsecp521r1 (5576d1da): 66-byte packed66 point encoding (where 0x00^66 is a valid public key), libp521/v4 length-framed SHAKE256 domain separation (contrasted with the node's 0xc4 leaf), and constant-time vs variable-time API boundaries, with worked exercises."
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
    path: "p521/src/modules/schnorrsig/main_impl.h"
    blob: "1388b9f9aba2f0ae14d5b561a090cee6b1fba50e"
    lines: "51-57"
    symbol: "p521_schnorr_nonce (schnorr/nonce 63-byte v4 init)"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/modules/schnorrsig/main_impl.h#L51-L57"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/scalar_impl.h"
    blob: "8278df4baf268279963cdadd4825db7f699ccb2d"
    lines: "176-207"
    symbol: "p521_scalar_set_b66_wide"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/scalar_impl.h#L176-L207"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/curves/secp521r1.h"
    blob: "76a696973965b6a16b1ebf3c4aab824aba6760aa"
    lines: "59-64"
    symbol: "P-521 group order constants"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/curves/secp521r1.h#L59-L64"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/ecmult_gen_impl.h"
    blob: "4aff7f1cfacda0895129a00726ce293943824a68"
    lines: "127-136"
    symbol: "p521_ecmult_gen_blind (default proj_blind = 1)"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/ecmult_gen_impl.h#L127-L136"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/modules/extrakeys/main_impl.h"
    blob: "7816ab856a9da5ae98e15dbf68fcd644b8305c80"
    lines: "100-122"
    symbol: "secp521r1_keypair_tweak_add"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/modules/extrakeys/main_impl.h#L100-L122"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/modules/silentpayments/main_impl.h"
    blob: "6c109d312c71c08a3f45acb6a9fe7493c84b7fb6"
    lines: "69-134"
    symbol: "p521_sp_create_shared_secret, p521_sp_create_output_tweak, p521_sp_create_output_pubkey"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/modules/silentpayments/main_impl.h#L69-L134"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/doc/silentpayments.md"
    blob: "28fca25dbfb66ed748d91e17e01faf407d6100d3"
    lines: "29-35"
    symbol: "Upstream parity and t_k declassification note"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/doc/silentpayments.md#L29-L35"
  - pin: "PIN-R4-net-node"
    path: "doc/p2mr-pqc.md"
    blob: "3b020bd70810c933a4b8315e2915e1bd0ffa10ea"
    lines: "142-178"
    symbol: "P2MR 0xc4 ECC leaf (SHA-512 + x-only even-Y)"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/doc/p2mr-pqc.md#L142-L178"
links:
  - type: "explains"
    target: "IMP-ext-libsecp521r1"
  - type: "explains"
    target: "COD-ext-libsecp521r1-packed66-encodings"
  - type: "explains"
    target: "COD-ext-libsecp521r1-shake256-hash-sizing"
  - type: "explains"
    target: "CON-ecc-primitives-p521-vs-decaf448"
---

## Short answer

Auditing `rbitcoin-org/libsecp521r1` (the standalone C port of `libsecp256k1` to NIST P-521) requires tracking three concrete design properties:

1. **`packed66` makes `0x00^66` a valid public key.** Because $p = 2^{521} - 1$ fits in 521 bits and $66 \times 8 = 528$ bits leaves 7 spare bits in byte 0, `libsecp521r1` packs the `y`-parity bit into bit 7 of byte 0 and checks that bits `6..1` are zero. Unlike `secp256k1` (where $x = 0$ is off-curve because $0^3 + 7$ is a non-residue), on P-521 $y^2 = x^3 - 3x + b$ has $b$ as a quadratic residue mod $p$, so `0x00^66` parses as the valid on-curve point $(0, s)$ with even $s = b^{2^{519}} \bmod p$.
2. **`libp521/v4` frames every SHAKE256 input with 8-byte big-endian lengths, whereas the SHRINCSNET `0xc4` leaf uses SHA-512.** `libsecp521r1` derives 66-byte (528-bit) outputs from SHAKE256 (`rate = 136`, `capacity = 512`, 256-bit classical collision bound) so wide modular reduction into `[0, n)` has statistical distance $\le 2^{-262}$ from uniform. This is distinct from the SHRINCSNET node's `0xc4` ECC leaf (`doc/p2mr-pqc.md:142-178`), which uses tagged SHA-512 and x-only even-$y$ public keys.
3. **Several CT/blinding edges mirror upstream `libsecp256k1` parity rather than diverging from it.** `p521_ecmult_gen` is algorithmically constant-time via its fixed-shape comb, while `secp521r1_context_randomize` adds defense-in-depth projective blinding (default `proj_blind = 1`, matching upstream); `secp521r1_keypair_tweak_add` falls back to variable-time `p521_ecmult` on static contexts (`FND-106428`); and Silent Payments declassifies `t_k` for upstream parity before variable-time tweaking on both sender and scanner paths.

## Learning goals

After reading this module, a reviewer can:
- Apply the complete `packed66` acceptance rule (byte-0 mask, canonical $x < p$, quadratic-residue RHS) and classify boundary inputs `0x00^66`, `x = p - 1`, and `x = p`.
- Compute the exact byte stream absorbed by `p521_shake256_v4_init`, distinguish `schnorr/nonce` (63-byte header) from `schnorr/challenge` (67-byte header), and verify the statistical distance of 528-bit modular reduction mod $n$.
- Distinguish algorithmic constant-time execution from defense-in-depth projective blinding and trace where variable-time paths are entered in `extrakeys` and `silentpayments`.

## Terms

| Term | Meaning in this module | Concept record |
|---|---|---|
| `packed66` | 66-byte compressed P-521 point encoding: bit 7 of byte 0 is `y`-parity, bits `6..1` are reserved zero, and bit 0 + bytes `1..65` hold 521-bit big-endian $x < p$. | `CON-ecc-primitives-p521-vs-decaf448` |
| `libp521/v4` | Length-framed SHAKE256 domain-separation protocol absorbing `"libp521/v4\x00..."` + tag + output length + 8-byte length-prefixed frames. | `CON-ecc-primitives-p521-vs-decaf448` |
| Projective blinding | Multiplying Jacobian $(X, Y, Z)$ by a random field element `proj_blind` (defense-in-depth side-channel hardening, separate from algorithmic constant-time control flow). | `CON-ecc-primitives-p521-vs-decaf448` |
| Declassification (`secp521r1_declassify`) | Valgrind/MSan memory-checker annotation marking a buffer as public; it does **not** make subsequent variable-time operations constant-time. | `CON-ecc-primitives-p521-vs-decaf448` |

## 1. `packed66` encoding and the `0x00^66` zero-sentinel trap

NIST P-521 (`SPC-nist-sp800-186-p521`) is defined over the Mersenne prime $p = 2^{521} - 1$ with curve equation $y^2 \equiv x^3 - 3x + b \pmod{p}$. Storing a 521-bit coordinate in 66 bytes (528 bits) leaves 7 high bits in `byte[0]`. `p521_eckey_pubkey_serialize_packed` and `p521_eckey_pubkey_parse_packed` (`p521/src/eckey_impl.h:23-53`) lay out byte 0 as:

```
bit:    7         6  5  4  3  2  1     0
      +---------+-------------------+------+
      | y_odd   |  reserved (000000)| x520 |   bytes 1..65 = x[519..0]
      +---------+-------------------+------+
```

### Complete acceptance rule (`eckey_impl.h:28-38`)

1. **Byte-0 check:** `(pub[0] & 0x7E) == 0`, so only four byte-0 values are permitted: `{0x00, 0x01, 0x80, 0x81}`.
2. **Parity extraction and masking:** The parser extracts `odd = pub[0] >> 7` and clears bit 7 (`x_bytes[0] = pub[0] & 0x01`) **before** passing `x_bytes` to `p521_fe_set_bytes_limit`. Raw `0x80 || 0x00^65` is therefore never passed directly to the field decoder; it is masked to `0x00^66` first.
3. **Canonical field check ($x < p$):** Both `field_9x58_impl.h:262-272` and `field_21x25_impl.h:191-198` verify that the top bits above bit 520 are zero and reject only the all-ones limb vector ($x = 2^{521} - 1 = p$).
4. **Curve membership:** Compute $\mathrm{rhs} = x^3 - 3x + b \bmod p$ and check that $\mathrm{rhs}$ is a quadratic residue mod $p$. Because $p \equiv 3 \pmod{4}$, the candidate square root is $s = \mathrm{rhs}^{(p+1)/4} = \mathrm{rhs}^{2^{519}} \bmod p$, and the parser selects whichever of $\{s, p - s\}$ matches `odd`.

### Three boundary cases

| Case | `packed66` bytes | Field decode ($x < p$) | On-curve? | Notes |
|---|---|---|---|---|
| $x = 0$, even $y$ | `0x00 \|\| 0x00^65` | **Accepted** | **Yes** | $\mathrm{Legendre}(b, p) = 1$; $s = b^{2^{519}} \bmod p$ is even (and $p - s$ is odd). |
| $x = p - 1$, even $y$ | `0x01 \|\| 0xFF^64 \|\| 0xFE` | **Accepted** | **Yes** | $x \equiv -1 \pmod p \implies \mathrm{rhs} = b + 2$; $\mathrm{Legendre}(b + 2, p) = 1$. |
| $x = p$ (all-ones) | `0x01 \|\| 0xFF^65` | **Rejected (`0`)** | N/A | All limbs equal `P521_FE_M` and top limb equals `P521_FE_TOPM`. |

Because `0x00^66` is a valid public key, any code that treats all-zero 66-byte buffers as an "empty/error sentinel" creates a bug. In particular, `secp521r1_ec_pubkey_serialize` (`p521/src/p521_impl.h:318`) calls `memset(output, 0, len)` and sets `*outputlen = 0` on error; if a caller ignores both the return value `0` and `*outputlen`, the zeroed 66-byte buffer silently parses back as $(0, s)$.

## 2. `libp521/v4` SHAKE256 framing vs. the node `0xc4` leaf

### Why 66-byte SHAKE256 outputs for scalar uniformity

The P-521 group order $n$ (`p521/src/curves/secp521r1.h:59-64`) is 521 bits, strictly larger than $2^{512}$:
$$2^{520} < n < 2^{521}, \qquad g = 2^{521} - n \approx 2^{258.5}.$$

- A 512-bit hash is sufficient for a Schnorr **challenge** (indeed, the SHRINCSNET node's `0xc4` leaf uses tagged SHA-512 challenges directly with no reduction needed because $n > 2^{512}$).
- For **uniform scalar/nonce generation**, however, zero-padding a 512-bit digest into 521 bits leaves 9 known-zero high bits — a severe known-bit bias rather than uniform sampling mod $n$.
- `libsecp521r1` therefore squeezes $L = 528$ bits (66 bytes) from SHAKE256 and reduces mod $n$ via `p521_scalar_set_b66_wide` (`p521/src/scalar_impl.h:176-207`). Writing $2^{528} = 128 n + r$ with $r = 128 g$, the total-variation distance from uniform on $[0, n)$ is
  $$\Delta = \frac{r(n - r)}{n \cdot 2^{528}} \approx 9.583 \times 10^{-80} \approx 2^{-262.49},$$
  well below the classical Pollard-rho bound $\sqrt{\pi n / 4} \approx 2^{260.3}$ (plain $\sqrt{n} \approx 2^{260.5}$). Under FIPS 202 Table 4, SHAKE256 (`rate = 136`, `capacity = 512`) provides $\min(L/2, 256) = 256$ bits of classical collision resistance.

### Exact `libp521/v4` byte stream (`shake256_impl.h:122-147`)

`p521_shake256_v4_init(st, tag, taglen, out_len)` absorbs:
1. 18-byte fixed domain prefix: `"libp521/v4\x00"` (11 bytes) + 7 context/version bytes (`18` bytes total) + 16-byte reserved zero block (`16` bytes) -> **34 bytes** (`bytes 0..33`),
2. `write_frame(tag, taglen)`: 8-byte big-endian `taglen` + `tag` bytes -> **`8 + taglen` bytes**,
3. 8-byte big-endian `out_len` -> **8 bytes**.

Total init header = **`50 + taglen` bytes** before the first caller frame:
- `schnorr/nonce` (`modules/schnorrsig/main_impl.h:51-57`, `taglen = 13`): **`63` bytes** (`bytes 0..62`) before `masked[66]`'s 8-byte length prefix.
- `schnorr/challenge` (`p521/src/p521_impl.h:844-852`, `taglen = 17`): **`67` bytes** (`bytes 0..66`) before `r_enc66`'s 8-byte length prefix.

### Scope contrast: `libsecp521r1` vs. SHRINCSNET node `0xc4` leaf

| Property | `libsecp521r1` (`PIN-EXT-ext-libsecp521r1`) | Node `0xc4` ECC leaf (`PIN-R4-net-node`, `doc/p2mr-pqc.md:142-178`) |
|---|---|---|
| Hash / framing | SHAKE256 `libp521/v4` (66-byte output, length-framed) | Tagged SHA-512 (64-byte challenge, no reduction needed) |
| Public-key encoding | 66-byte `packed66` with explicit `y`-parity bit | 66-byte x-only, implicit even-$y$ |

Reviewers must not assume `libsecp521r1`'s `schnorrsig` module is wire-compatible with the node's `0xc4` consensus verifier.

## 3. Constant-time execution, projective blinding, and variable-time boundaries

`libsecp521r1` separates constant-time primitives (`p521_ecmult_gen`, `p521_ecmult_const`, `p521_ge_set_gej`, `p521_fe_inv`, `p521_fe_normalize`) from variable-time public-data helpers (`p521_ecmult`, `p521_ge_set_gej_var`, `p521_fe_inv_var`, `p521_fe_normalize_var`, `p521_gej_double_var`). Three boundaries — all mirroring upstream `libsecp256k1` conventions rather than diverging from it — require care:

1. **Static-context fallback (`FND-106428`, `extrakeys/main_impl.h:100-122`):** When `ecmult_gen_ctx` is built, `secp521r1_keypair_tweak_add` runs constant-time in both `sk` and `tweak66` via `p521_ecmult_gen`. On `secp521r1_context_static` (`built == 0`), the `else` branch (`L112-116`) falls back to `secp521r1_ec_pubkey_tweak_add_helper` -> `p521_eckey_pubkey_tweak_add`, which calls variable-time `p521_ecmult` followed by `p521_ge_set_gej_var` (`eckey_impl.h:120`) -> `p521_fe_inv_var` / `p521_fe_normalize_var`.
2. **Algorithmic CT vs. projective blinding (`ecmult_gen_impl.h:127-136`):** `p521_ecmult_gen`'s fixed-shape comb is algorithmically constant-time even before randomization. `p521_ecmult_gen_context_build` initializes deterministic `proj_blind = 1` via `p521_ecmult_gen_blind(ctx, NULL)` (upstream parity); callers must invoke `secp521r1_context_randomize` with an unpredictable 32-byte seed to activate defense-in-depth projective and scalar blinding (and note that randomization does not blind `p521_ecmult_const`).
3. **Silent Payments `t_k` declassification (`silentpayments/main_impl.h:69-134`, `doc/silentpayments.md:29-35`):** `p521_sp_create_shared_secret` (`L69-88`) uses `p521_ecmult_const` (which is constant-time in its secret scalar for a public, non-infinity base point), `p521_ge_set_gej`, and `p521_fe_normalize`. Next, `p521_sp_create_output_tweak` (`L105`) calls `secp521r1_declassify` on `t_k` (matching upstream `libsecp256k1` parity per `doc/silentpayments.md:29-35`) before `p521_sp_create_output_pubkey` (`L116-134`) runs variable-time `p521_eckey_pubkey_tweak_add`. Because `secp521r1_declassify` is only a Valgrind/MSan annotation and not a timing mitigation, **both** `recipient_scan_outputs` (`L620`) and `sender_create_outputs` (`L278`) execute variable-time wNAF and inversion on `t_k`.

## 4. Exercise

Evaluate each of the four cases against pinned `libsecp521r1` (`5576d1da`):

1. **Case A:** A caller passes `0x00^66` to `secp521r1_ec_pubkey_parse`. Does parsing succeed or fail? What point does it represent?
2. **Case B:** A caller passes `0x01 || 0xFF^64 || 0xFE` ($p - 1 = 2^{521} - 2$) vs. `0x01 || 0xFF^65` ($p = 2^{521} - 1$) to `p521_fe_impl_set_bytes_limit`. Which returns `1` and which returns `0`?
3. **Case C:** What is the classical collision resistance (in bits) of `p521_schnorr_challenge`'s 66-byte SHAKE256 output, and how many init-header bytes does `p521_shake256_v4_init` absorb for `"schnorr/nonce"` vs. `"schnorr/challenge"`?
4. **Case D:** A wallet uses `secp521r1_context_static` to call `secp521r1_keypair_tweak_add` with a secret `tweak66`. Does the call stay constant-time?

## 5. Answer key

1. **Case A:** **Succeeds (`return 1`)**. Byte 0 is `0x00` (`(0x00 & 0x7E) == 0`, even `y`, `x[520] = 0`), $x = 0 < p$, and $\mathrm{Legendre}(b, p) = 1$. It parses to $(0, s)$ where $s = b^{2^{519}} \bmod p$ is even.
2. **Case B:** **$p - 1 = 2^{521} - 2$ returns `1` (accepted)** because `r->n[0] = P521_FE_M - 1 != P521_FE_M`, and $(p - 1, s')$ / $(p - 1, p - s')$ with $s' = (b + 2)^{2^{519}} \bmod p$ are valid on-curve points ($\mathrm{Legendre}(b + 2, p) = 1$). **$p = 2^{521} - 1$ returns `0` (rejected)** because every limb is all-ones (`all == P521_FE_M` and top limb `== P521_FE_TOPM`).
3. **Case C:** **256 bits** ($\min(528/2, 512/2) = 256$ per FIPS 202 Table 4). `v4_init` absorbs `50 + 13 = 63` bytes (`bytes 0..62`) for `"schnorr/nonce"` (`schnorrsig/main_impl.h:51-57`), and `50 + 17 = 67` bytes (`bytes 0..66`) for `"schnorr/challenge"` (`p521_impl.h:844-852`).
4. **Case D:** **No.** Because `p521_ecmult_gen_context_is_built` is false on `secp521r1_context_static`, `extrakeys/main_impl.h:112-116` enters `secp521r1_ec_pubkey_tweak_add_helper` -> variable-time `p521_ecmult` and `p521_ge_set_gej_var` (`FND-106428`).

## 6. Outside this module

This module covers static source semantics at `PIN-EXT-ext-libsecp521r1` commit `5576d1da62415864b2046e0e208ad63f89d95258` and the `0xc4` leaf specification at `PIN-R4-net-node` (`doc/p2mr-pqc.md:142-178`). Compiler codegen, hardware fault-injection models, and Decaf448 / Curve448 implementations (`libgoldilocks`, `schnorr448`) are outside its scope.

## Related records

- `CON-ecc-primitives-p521-vs-decaf448`
- `IMP-ext-libsecp521r1`
- `SPC-nist-sp800-186-p521`
- `COD-ext-libsecp521r1-packed66-encodings`
- `COD-ext-libsecp521r1-shake256-hash-sizing`
- `COD-ext-libsecp521r1-schnorr-nonces-protections`
- `FND-106428`
