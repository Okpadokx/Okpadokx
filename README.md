# OKPad

**Launch and trade tokens on X Layer Mainnet (Chain ID `196`)**

[![CI](https://github.com/Okpadokx/okpad/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Okpadokx/okpad/actions/workflows/ci.yml)
[![Security](https://github.com/Okpadokx/okpad/actions/workflows/security.yml/badge.svg?branch=main)](https://github.com/Okpadokx/okpad/actions/workflows/security.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/Okpadokx/okpad/blob/main/LICENSE)

OKPad launches tokens straight into a Uniswap V3 pool on X Layer. Every token has a fixed supply and permanently locked liquidity. Creators choose from 29 supported quote pairs and can enable holder dividends for token stakers. Users sign transactions in their own wallet.

| | |
| --- | --- |
| **App** | [okpad.family](https://okpad.family) |
| **Docs** | [okpad.family/docs](https://okpad.family/docs) |
| **X** | [@okpadfamily](https://x.com/okpadfamily) |
| **Source** | [Okpadokx/okpad](https://github.com/Okpadokx/okpad) |
| **Release** | [Latest OKPad release](https://github.com/Okpadokx/okpad/releases/latest) · [All releases](https://github.com/Okpadokx/okpad/releases) |

## Verified V1.4 Contracts — X Layer Mainnet (`196`)

All 6 deployed V1.4 core contracts are Sourcify `exact_match` verified. The full deployment record is in the [V1.4 deployment manifest](https://github.com/Okpadokx/okpad/blob/main/deployments/xlayer-196.json).

| Contract | Address | Sourcify | Explorer |
| --- | --- | --- | --- |
| `DirectLaunchFactory` | `0xB168b75fb978f0133A414F75a351142eF78Af874` | [Exact Match](https://repo.sourcify.dev/196/0xB168b75fb978f0133A414F75a351142eF78Af874) | [OKX Explorer](https://www.okx.com/web3/explorer/xlayer/address/0xB168b75fb978f0133A414F75a351142eF78Af874) |
| `FeeRouter` | `0x69C0ddEB1C230f26bDCfb15e9611E7d2e1203fa8` | [Exact Match](https://repo.sourcify.dev/196/0x69C0ddEB1C230f26bDCfb15e9611E7d2e1203fa8) | [OKX Explorer](https://www.okx.com/web3/explorer/xlayer/address/0x69C0ddEB1C230f26bDCfb15e9611E7d2e1203fa8) |
| `LpLocker` | `0x9eBF608FeD22f5C149784Ff2a11a1B62D36fd2Cb` | [Exact Match](https://repo.sourcify.dev/196/0x9eBF608FeD22f5C149784Ff2a11a1B62D36fd2Cb) | [OKX Explorer](https://www.okx.com/web3/explorer/xlayer/address/0x9eBF608FeD22f5C149784Ff2a11a1B62D36fd2Cb) |
| `TaxRouter` | `0xb88aE7D084ee1369A5b7ec60d62b9004eF2D5D9E` | [Exact Match](https://repo.sourcify.dev/196/0xb88aE7D084ee1369A5b7ec60d62b9004eF2D5D9E) | [OKX Explorer](https://www.okx.com/web3/explorer/xlayer/address/0xb88aE7D084ee1369A5b7ec60d62b9004eF2D5D9E) |
| `HolderDividendFactory` | `0x0C4635D1e3af24586Bd7BEe1Bc1fdE0f1d1705Ca` | [Exact Match](https://repo.sourcify.dev/196/0x0C4635D1e3af24586Bd7BEe1Bc1fdE0f1d1705Ca) | [OKX Explorer](https://www.okx.com/web3/explorer/xlayer/address/0x0C4635D1e3af24586Bd7BEe1Bc1fdE0f1d1705Ca) |
| `HolderDividendPool` (implementation) | `0xe36c8Bf16a20f5045173524D5b40Ab2f86549B5E` | [Exact Match](https://repo.sourcify.dev/196/0xe36c8Bf16a20f5045173524D5b40Ab2f86549B5E) | [OKX Explorer](https://www.okx.com/web3/explorer/xlayer/address/0xe36c8Bf16a20f5045173524D5b40Ab2f86549B5E) |

The V1.4 factory supports **29 canonical [quote pairs](https://github.com/Okpadokx/okpad/blob/main/deployments/xlayer-196-quotes.json)**, selected against our [liquidity and compatibility criteria](https://github.com/Okpadokx/okpad/blob/main/docs/QUOTE_PAIR_CRITERIA.md).

## Architecture

| Layer | Stack | What it does |
| --- | --- | --- |
| **Contracts** | Solidity, Foundry | Launch factory, token, permanent LP locker, fee and tax routing, and holder dividends. Unit, fuzz, invariant, and live Mainnet `196` fork tests. |
| **SDK, CLI & MCP** | TypeScript, viem | [`@okpad/sdk`](https://github.com/Okpadokx/okpad/tree/main/sdk) for integrations, [`@okpad/cli`](https://github.com/Okpadokx/okpad/tree/main/cli) for read-only queries and unsigned launch calldata, and [`@okpad/mcp`](https://github.com/Okpadokx/okpad/tree/main/mcp) for AI agents. |
| **Terminal** | Next.js | The [okpad.family](https://okpad.family) web app: launch, trade, charts, and portfolio. |

## Testing and Security

v1.7.0 test baseline, recorded on December 29, 2026:

| Check | Result |
| --- | --- |
| Foundry contract tests | **237 non-fork tests passed (0 failed)** across 28 suites in CI, plus live X Layer Mainnet `196` fork verification |
| Fuzzing | **22,000** fuzz runs across 22 fuzz tests, 0 failures |
| Stateful invariants | **7** suites, **65,536** calls, all passed |
| JavaScript / TypeScript tests | **239 passed, 0 failed**; 1 optional live CLI test skipped |
| Dependency audit | **0** vulnerabilities reported by `npm audit` across all 6 workspaces (`web`, `sdk`, `cli`, `mcp`, `indexer`, `examples`) |
| Live Mainnet `196` end-to-end | V1.4 smoke verification passed: `V14STD` launch and `LpLocker.collectFees(99915)` with the exact 70/10/20 split |

The public CI workflows run the 237 non-fork Foundry tests, fuzzing, and invariant checks. The 32 live fork tests across 9 suites, including the V1.3/V1.4 mainnet fork rehearsal and the 29-quote fork matrix, are run separately; see the [V1.4 live Mainnet verification](https://github.com/Okpadokx/okpad/blob/main/docs/V1_4_MAINNET_VERIFICATION.md).

This is internal testing. The 7 invariant suites also cover some contracts that exist only in source and are not deployed on Mainnet (V2 and the referral vault). The v1.7.0 source for all 6 deployed V1.4 core contracts, including `LaunchMath`, matches the live contracts byte for byte, as checked by [`scripts/verify-live-mainnet.mjs`](https://github.com/Okpadokx/okpad/blob/main/scripts/verify-live-mainnet.mjs).

- [Security policy and disclosure](https://github.com/Okpadokx/okpad/blob/main/SECURITY.md)
- [Security and coverage report](https://github.com/Okpadokx/okpad/blob/main/docs/SECURITY_AUDIT_REPORT.md)
- [Audit readiness report and remaining risks](https://github.com/Okpadokx/okpad/blob/main/docs/AUDIT_READINESS_REPORT.md)
- [V1.4 live Mainnet verification](https://github.com/Okpadokx/okpad/blob/main/docs/V1_4_MAINNET_VERIFICATION.md)
- [Internal security review history (V1.1 → V1.4 + app)](https://github.com/Okpadokx/okpad/blob/main/docs/INTERNAL_REVIEW_HISTORY.md)
- [Risk-to-test map](https://github.com/Okpadokx/okpad/blob/main/docs/RISK_TO_TEST_MAP.md)
- [Security workflow runs](https://github.com/Okpadokx/okpad/actions/workflows/security.yml)

## Contributing

Contributions go through pull requests into `develop`. See [CONTRIBUTING.md](https://github.com/Okpadokx/okpad/blob/main/CONTRIBUTING.md).
