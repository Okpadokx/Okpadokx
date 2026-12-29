# OKPad

**Direct Uniswap V3 Token Launchpad on X Layer Mainnet (Chain ID `196`)**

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
| **Release** | [OKPad v1.5.0](https://github.com/Okpadokx/okpad/releases/tag/v1.5.0) · [All releases](https://github.com/Okpadokx/okpad/releases) |

## Verified V1.1 Contracts — X Layer Mainnet (`196`)

All 6 deployed V1.1 core contracts are Sourcify `exact_match` verified. The full deployment record is in the [V1.1 deployment manifest](https://github.com/Okpadokx/okpad/blob/main/deployments/xlayer-196.json).

| Contract | Address | Sourcify | Explorer |
| --- | --- | --- | --- |
| `DirectLaunchFactory` | `0x6312F9f362d13fc18b1CD38ADECf451175b55b74` | [Exact Match](https://repo.sourcify.dev/196/0x6312F9f362d13fc18b1CD38ADECf451175b55b74) | [OKX Explorer](https://www.okx.com/web3/explorer/xlayer/address/0x6312F9f362d13fc18b1CD38ADECf451175b55b74) |
| `FeeRouter` | `0x29AF442e4B6Eb624B5D32e96aC6c76C7dC911a87` | [Exact Match](https://repo.sourcify.dev/196/0x29AF442e4B6Eb624B5D32e96aC6c76C7dC911a87) | [OKX Explorer](https://www.okx.com/web3/explorer/xlayer/address/0x29AF442e4B6Eb624B5D32e96aC6c76C7dC911a87) |
| `LpLocker` | `0xA4863CAFbD7B000920481DE217A37bF024D1AD30` | [Exact Match](https://repo.sourcify.dev/196/0xA4863CAFbD7B000920481DE217A37bF024D1AD30) | [OKX Explorer](https://www.okx.com/web3/explorer/xlayer/address/0xA4863CAFbD7B000920481DE217A37bF024D1AD30) |
| `TaxRouter` | `0xB3F5400D5AF6Ae431D3a4783f34eC7b24Ad2b3Ed` | [Exact Match](https://repo.sourcify.dev/196/0xB3F5400D5AF6Ae431D3a4783f34eC7b24Ad2b3Ed) | [OKX Explorer](https://www.okx.com/web3/explorer/xlayer/address/0xB3F5400D5AF6Ae431D3a4783f34eC7b24Ad2b3Ed) |
| `HolderDividendFactory` | `0x55E83fdbEc49Ed22a901C843b3c66f888568F91b` | [Exact Match](https://repo.sourcify.dev/196/0x55E83fdbEc49Ed22a901C843b3c66f888568F91b) | [OKX Explorer](https://www.okx.com/web3/explorer/xlayer/address/0x55E83fdbEc49Ed22a901C843b3c66f888568F91b) |
| `HolderDividendPool` (implementation) | `0x0d640057570704Df3258E54C72049e12C2CACe59` | [Exact Match](https://repo.sourcify.dev/196/0x0d640057570704Df3258E54C72049e12C2CACe59) | [OKX Explorer](https://www.okx.com/web3/explorer/xlayer/address/0x0d640057570704Df3258E54C72049e12C2CACe59) |

The V1.1 factory supports **29 canonical [quote pairs](https://github.com/Okpadokx/okpad/blob/main/deployments/xlayer-196-quotes.json)**, selected against our [liquidity and compatibility criteria](https://github.com/Okpadokx/okpad/blob/main/docs/QUOTE_PAIR_CRITERIA.md).

## Architecture

| Layer | Stack | What it does |
| --- | --- | --- |
| **Contracts** | Solidity, Foundry | Launch factory, token, permanent LP locker, fee and tax routing, and holder dividends. Unit, fuzz, invariant, and live Mainnet `196` fork tests. |
| **SDK, CLI & MCP** | TypeScript, viem | [`@okpad/sdk`](https://github.com/Okpadokx/okpad/tree/main/sdk) for integrations, [`@okpad/cli`](https://github.com/Okpadokx/okpad/tree/main/cli) for read-only queries and unsigned launch calldata, and [`@okpad/mcp`](https://github.com/Okpadokx/okpad/tree/main/mcp) for AI agents. |
| **Terminal** | Next.js | The [okpad.family](https://okpad.family) web app: launch, trade, charts, and portfolio. |

## Testing and Security

v1.5.0 test baseline, recorded on December 28, 2026:

| Check | Result |
| --- | --- |
| Foundry contract tests | **235 passed, 0 failed**: 212 non-fork tests and 23 live X Layer Mainnet `196` fork tests |
| Fuzzing | **18,000** fuzz runs across 18 fuzz tests, 0 failures |
| Stateful invariants | **7** suites, **65,536** calls, all passed |
| JavaScript / TypeScript tests | **216 passed, 0 failed**; 1 optional live CLI test skipped |
| Dependency audit | **0** vulnerabilities reported by `npm audit` across all 6 workspaces (`web`, `sdk`, `cli`, `mcp`, `indexer`, `examples`) |
| Live Mainnet `196` end-to-end | **21/21** transactions confirmed: launches, swaps, liquidity lock, fee collection, and holder dividends |

The public CI workflows run the 212 non-fork Foundry tests, fuzzing, and invariant checks. The 23 live fork tests are run separately.

This is internal testing. **OKPad has not completed an independent third-party security audit.** The 7 invariant suites also cover some contracts that exist only in source and are not deployed on Mainnet (V2 and the referral vault). The v1.5.0 source includes later `LaunchMath` and related contract fixes that are not yet deployed to the live V1.1 contracts.

- [Security policy and disclosure](https://github.com/Okpadokx/okpad/blob/main/SECURITY.md)
- [Security and coverage report](https://github.com/Okpadokx/okpad/blob/main/docs/SECURITY_AUDIT_REPORT.md)
- [Audit readiness report and remaining risks](https://github.com/Okpadokx/okpad/blob/main/docs/AUDIT_READINESS_REPORT.md)
- [V1.1 live Mainnet verification](https://github.com/Okpadokx/okpad/blob/main/docs/V1_1_MAINNET_VERIFICATION.md)
- [Security workflow runs](https://github.com/Okpadokx/okpad/actions/workflows/security.yml)

## Contributing

Contributions go through pull requests into `develop`. See [CONTRIBUTING.md](https://github.com/Okpadokx/okpad/blob/main/CONTRIBUTING.md).
