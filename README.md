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

## Verified V1.2 Contracts — X Layer Mainnet (`196`)

All 6 deployed V1.2 core contracts are Sourcify `exact_match` verified. The full deployment record is in the [V1.2 deployment manifest](https://github.com/Okpadokx/okpad/blob/main/deployments/xlayer-196.json).

| Contract | Address | Sourcify | Explorer |
| --- | --- | --- | --- |
| `DirectLaunchFactory` | `0x9f86EE6bFb1A2b2f987e50b1278beD04ABc6571B` | [Exact Match](https://repo.sourcify.dev/196/0x9f86EE6bFb1A2b2f987e50b1278beD04ABc6571B) | [OKX Explorer](https://www.okx.com/web3/explorer/xlayer/address/0x9f86EE6bFb1A2b2f987e50b1278beD04ABc6571B) |
| `FeeRouter` | `0x14489bc7eD406bb64C21632Fb2A8B0c29C581eF1` | [Exact Match](https://repo.sourcify.dev/196/0x14489bc7eD406bb64C21632Fb2A8B0c29C581eF1) | [OKX Explorer](https://www.okx.com/web3/explorer/xlayer/address/0x14489bc7eD406bb64C21632Fb2A8B0c29C581eF1) |
| `LpLocker` | `0x2b04be3aD0A6Fef5fEa96F23490d693c3D68529c` | [Exact Match](https://repo.sourcify.dev/196/0x2b04be3aD0A6Fef5fEa96F23490d693c3D68529c) | [OKX Explorer](https://www.okx.com/web3/explorer/xlayer/address/0x2b04be3aD0A6Fef5fEa96F23490d693c3D68529c) |
| `TaxRouter` | `0x67F693f774667ee555c088ED2aa28C46Cb969bA5` | [Exact Match](https://repo.sourcify.dev/196/0x67F693f774667ee555c088ED2aa28C46Cb969bA5) | [OKX Explorer](https://www.okx.com/web3/explorer/xlayer/address/0x67F693f774667ee555c088ED2aa28C46Cb969bA5) |
| `HolderDividendFactory` | `0x4631D63bd7eF9bfcc6d51d03807f5cC173C53b74` | [Exact Match](https://repo.sourcify.dev/196/0x4631D63bd7eF9bfcc6d51d03807f5cC173C53b74) | [OKX Explorer](https://www.okx.com/web3/explorer/xlayer/address/0x4631D63bd7eF9bfcc6d51d03807f5cC173C53b74) |
| `HolderDividendPool` (implementation) | `0xD1Cdd33d78a774E97CdcE0a223D343001DD3E558` | [Exact Match](https://repo.sourcify.dev/196/0xD1Cdd33d78a774E97CdcE0a223D343001DD3E558) | [OKX Explorer](https://www.okx.com/web3/explorer/xlayer/address/0xD1Cdd33d78a774E97CdcE0a223D343001DD3E558) |

The V1.2 factory supports **29 canonical [quote pairs](https://github.com/Okpadokx/okpad/blob/main/deployments/xlayer-196-quotes.json)**, selected against our [liquidity and compatibility criteria](https://github.com/Okpadokx/okpad/blob/main/docs/QUOTE_PAIR_CRITERIA.md).

## Architecture

| Layer | Stack | What it does |
| --- | --- | --- |
| **Contracts** | Solidity, Foundry | Launch factory, token, permanent LP locker, fee and tax routing, and holder dividends. Unit, fuzz, invariant, and live Mainnet `196` fork tests. |
| **SDK, CLI & MCP** | TypeScript, viem | [`@okpad/sdk`](https://github.com/Okpadokx/okpad/tree/main/sdk) for integrations, [`@okpad/cli`](https://github.com/Okpadokx/okpad/tree/main/cli) for read-only queries and unsigned launch calldata, and [`@okpad/mcp`](https://github.com/Okpadokx/okpad/tree/main/mcp) for AI agents. |
| **Terminal** | Next.js | The [okpad.family](https://okpad.family) web app: launch, trade, charts, and portfolio. |

## Testing and Security

v1.6.1 test baseline, recorded on December 29, 2026:

| Check | Result |
| --- | --- |
| Foundry contract tests | **248 passed, 0 failed**: 221 non-fork tests and 27 live X Layer Mainnet `196` fork tests |
| Fuzzing | **22,000** fuzz runs across 22 fuzz tests, 0 failures |
| Stateful invariants | **7** suites, **65,536** calls, all passed |
| JavaScript / TypeScript tests | **229 passed, 0 failed**; 1 optional live CLI test skipped |
| Dependency audit | **0** vulnerabilities reported by `npm audit` across all 6 workspaces (`web`, `sdk`, `cli`, `mcp`, `indexer`, `examples`) |
| Live Mainnet `196` end-to-end | **21/21** transactions confirmed: launches, swaps, liquidity lock, fee collection, and holder dividends |

The public CI workflows run the 221 non-fork Foundry tests, fuzzing, and invariant checks. The 27 live fork tests, including the V1.2 live fork verification and the 29-quote fork matrix, are run separately; see the [V1.2 live Mainnet verification](https://github.com/Okpadokx/okpad/blob/main/docs/V1_2_MAINNET_VERIFICATION.md).

This is internal testing. The 7 invariant suites also cover some contracts that exist only in source and are not deployed on Mainnet (V2 and the referral vault). The v1.6.1 source for all 6 deployed V1.2 core contracts, including `LaunchMath`, matches the live contracts byte for byte, as checked by [`scripts/verify-live-mainnet.mjs`](https://github.com/Okpadokx/okpad/blob/main/scripts/verify-live-mainnet.mjs).

- [Security policy and disclosure](https://github.com/Okpadokx/okpad/blob/main/SECURITY.md)
- [Security and coverage report](https://github.com/Okpadokx/okpad/blob/main/docs/SECURITY_AUDIT_REPORT.md)
- [Audit readiness report and remaining risks](https://github.com/Okpadokx/okpad/blob/main/docs/AUDIT_READINESS_REPORT.md)
- [V1.2 live Mainnet verification](https://github.com/Okpadokx/okpad/blob/main/docs/V1_2_MAINNET_VERIFICATION.md)
- [Security workflow runs](https://github.com/Okpadokx/okpad/actions/workflows/security.yml)

## Contributing

Contributions go through pull requests into `develop`. See [CONTRIBUTING.md](https://github.com/Okpadokx/okpad/blob/main/CONTRIBUTING.md).
