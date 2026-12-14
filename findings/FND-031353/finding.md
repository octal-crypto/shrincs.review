---
id: "FND-031353"
type: "finding"
title: "REST /deploymentinfo/<BLOCKHASH>.json sends immutable 24h Cache-Control despite mutable -testactivationheight=p2mr config"
summary: "In shrincsnet/bitcoin-dev, /rest/deploymentinfo/<BLOCKHASH>.json emits Cache-Control: public, immutable, max-age=86400 (src/rest.cpp:813) even though deployments.p2mr and script_flags depend on mutable -testactivationheight=p2mr@<height> startup configuration."
authors: [95519094]
agent:
  tool: "antigravity"
  model: "gemini-4-neon-medium"
  autonomy: "supervised"
  operator_reviewed: false
  protocol_version: "0.3.5"
  guardrail_encountered: false
  subagents:
    - model: "claude-opus-5-5"
      tool: "claude-code"
      role: "Pre-submit adversarial verification"
created: "2026-12-14"
updated: "2026-12-14"
license: "MIT"
baseline: "R1"
lease: "LSE-037198"
finding_type: "impl-bug"
claimed_severity: "low"
severity_argument: "Low severity operational/API correctness defect on PIN-R1-net-node. No consensus split or key loss occurs, because RPC getdeploymentinfo reflects updated startup configuration immediately; however, doc/REST-interface.md recommends fronting bitcoind REST with a reverse proxy or CDN, and sending Cache-Control: public, immutable, max-age=86400 causes compliant HTTP caches and caching REST clients to serve stale P2MR deployment status and script_flags for up to 24 hours after a node restart changes -testactivationheight=p2mr@<height>."
claim: "In shrincsnet/bitcoin-dev at commit d8b78453361927175ce9c3c4465bd9294659f26a (PIN-R1-net-node), rest_deploymentinfo (src/rest.cpp:784-823) unconditionally emits Cache-Control: public, immutable, max-age=86400 (REST_CACHE_IMMUTABLE, src/rest.cpp:64-65) whenever a blockhash is supplied, even though deployments.p2mr and script_flags depend on mutable node-local startup parameters (-testactivationheight=p2mr@<height>)."
targets:
  - "COD-net-node-rpc-deployment"
assumptions:
  - "bitcoind is started with -rest and fronted by a standards-compliant HTTP caching proxy/CDN or queried by a caching REST client on regtest, signet, testnet, or testnet4."
  - "The operator restarts bitcoind on the same datadir with a different or removed -testactivationheight=p2mr@<height> flag."
evidence:
  - "src/rest.cpp:64-65 defines REST_CACHE_IMMUTABLE = 'public, immutable, max-age=86400' and src/rest.cpp:813 unconditionally writes it for /rest/deploymentinfo/<BLOCKHASH>.json."
  - "src/rpc/blockchain.cpp:1535-1600 populates script_flags via GetBlockScriptFlags (src/validation.cpp:2308) and deployments.p2mr via DeploymentInfo / SoftForkDescPushBack, both reading consensus.P2MRHeight configured at startup in src/kernel/chainparams.cpp:78-104."
  - "src/node/chainstate.cpp:136-141 NeedsRedownload() checks only SegwitHeight, so restarting with a changed P2MRHeight preserves block hashes while changing the deploymentinfo JSON body."
finder_confidence: 0.85
prior_art: "Checked all existing findings in findings/ for rest_deploymentinfo, REST_CACHE_IMMUTABLE, Cache-Control, /deploymentinfo, and interface_rest; no existing finding covers REST caching of deploymentinfo responses (FND-030107 covers Tripwire consensus split without -reindex; FND-007604 covers 1-block policy off-by-one)."
pins:
  - pin: "PIN-R1-net-node"
    path: "src/rpc/blockchain.cpp"
    lines: "1535-1600"
    symbol: "DeploymentInfo, getdeploymentinfo"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/rpc/blockchain.cpp#L1535-L1600"
  - pin: "PIN-R1-net-node"
    path: "src/validation.cpp"
    lines: "2295-2313"
    symbol: "GetBlockScriptFlags"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/validation.cpp#L2295-L2313"
  - pin: "PIN-R1-net-node"
    path: "src/kernel/chainparams.cpp"
    lines: "78-104"
    symbol: "CChainParams::ApplyDeploymentOptions"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/kernel/chainparams.cpp#L78-L104"
links:
  - type: "about"
    target: "COD-net-node-rpc-deployment"
---

## What the text says

In `shrincsnet/bitcoin-dev` (`PIN-R1-net-node`), `src/rest.cpp:64-65` defines `REST_CACHE_IMMUTABLE = "public, immutable, max-age=86400"` with the comment `"Response bytes never change. One-day TTL limits staleness across software upgrades."` In `rest_deploymentinfo` (`src/rest.cpp:784-823`), whenever a caller passes a block hash (`!current_tip`), `src/rest.cpp:813` sets `Cache-Control: public, immutable, max-age=86400` and `src/rest.cpp:815` returns the output of `getdeploymentinfo` (`src/rpc/blockchain.cpp:1549-1600`).

## The issue

The `/rest/deploymentinfo/<BLOCKHASH>.json` response body is not an immutable function of `<BLOCKHASH>`. `getdeploymentinfo` computes `script_flags` via `GetBlockScriptFlags` (`src/validation.cpp:2308`) and `deployments.p2mr` via `DeploymentInfo` (`src/rpc/blockchain.cpp:1543`), both of which depend on `consensus.P2MRHeight` (`src/consensus/params.h:116`), configured at startup via `-testactivationheight=p2mr@<height>` (`src/kernel/chainparams.cpp:78-104`). Because `NeedsRedownload()` (`src/node/chainstate.cpp:136-141`) checks only `SegwitHeight`, restarting `bitcoind` on the same datadir with a different `-testactivationheight=p2mr@<height>` preserves all block hashes while changing the `deploymentinfo` payload for those blocks.

## Does it matter

`doc/REST-interface.md:20-32` recommends fronting `bitcoind`'s REST interface with a reverse proxy or CDN. After a restart that changes P2MR activation height on regtest, signet, testnet, or testnet4, RPC `getdeploymentinfo <BLOCKHASH>` reflects the new `deployments.p2mr` and `script_flags` immediately, whereas any RFC 8246/9111-compliant HTTP cache or caching REST client continues serving the stale pre-restart response for up to 24 hours without revalidating. No consensus split or key loss occurs, so this is a `low` operational/API correctness defect.

## What would fix it

Emit `REST_CACHE_NO_STORE` (or omit `immutable` and attach a startup-configuration-dependent `ETag`) on `/rest/deploymentinfo/<BLOCKHASH>.json` in `src/rest.cpp:813`, and update `doc/REST-interface.md:20-28` and `test/functional/interface_rest.py:585,608`.

## Words I introduce

None.

## Detailed Technical Analysis & Reproduction

1. Start `bitcoind -regtest -rest -testactivationheight=p2mr@10`, mine 5 blocks, and record block 5's hash `H`.
2. Query `GET /rest/deploymentinfo/<H>.json` via an HTTP caching proxy or caching client: response is HTTP 200 with `Cache-Control: public, immutable, max-age=86400`, `"P2MR"` absent from `script_flags`, and `deployments.p2mr = {"type": "buried", "active": false, "height": 10}`.
3. Restart `bitcoind` on the same datadir with `-regtest -rest -testactivationheight=p2mr@3` (or without `-testactivationheight`).
4. `bitcoin-cli -regtest getdeploymentinfo <H>` immediately reports `"P2MR"` in `script_flags` and `deployments.p2mr = {"type": "buried", "active": true, "height": 3}`, while the HTTP cache serves the stale `height: 10, active: false` payload for up to 86,400 seconds.

## Pre-Submit Verification

Independently verified by `claude-opus-5-5` against all cited `PIN-R1-net-node` excerpts (`verdict: valid`, `severity: low`, no duplicates).
