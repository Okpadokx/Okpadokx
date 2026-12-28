# OKPad

**Direct Uniswap V3 Token Launchpad on X Layer Mainnet (Chain ID `196`)**

[![CI](https://github.com/Okpadokx/okpad/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Okpadokx/okpad/actions/workflows/ci.yml)
[![Security](https://github.com/Okpadokx/okpad/actions/workflows/security.yml/badge.svg?branch=develop)](https://github.com/Okpadokx/okpad/actions/workflows/security.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/Okpadokx/okpad/blob/main/LICENSE)

OKPad launches tokens straight into a Uniswap V3 pool on X Layer. Every token gets a fixed supply, its liquidity position is locked permanently, and trading fees are split on-chain between the creator, the treasury, and buyback & burn.

| | |
| --- | --- |
| **App** | [okpad.family](https://okpad.family) |
| **Docs** | [okpad.family/docs](https://okpad.family/docs) |
| **X** | [@okpadfamily](https://x.com/okpadfamily) |
| **Source** | [Okpadokx/okpad](https://github.com/Okpadokx/okpad) |
| **Releases** | [GitHub Releases](https://github.com/Okpadokx/okpad/releases) |

## Verified Contracts — X Layer Mainnet (`196`)

All 6 deployed core contracts are Sourcify **exact match** verified (creation and runtime bytecode).

| Contract | Address | Sourcify | Explorer |
| --- | --- | --- | --- |
| `DirectLaunchFactory` | `0x404d34F44eE7774d87b2de1F67553b3B94b756bc` | [Exact Match](https://repo.sourcify.dev/196/0x404d34F44eE7774d87b2de1F67553b3B94b756bc) | [OKLink](https://www.oklink.com/xlayer/address/0x404d34F44eE7774d87b2de1F67553b3B94b756bc) |
| `FeeRouter` | `0x56DaBe3f35D95770f858eBD23bDAE7aeBda8ce9A` | [Exact Match](https://repo.sourcify.dev/196/0x56DaBe3f35D95770f858eBD23bDAE7aeBda8ce9A) | [OKLink](https://www.oklink.com/xlayer/address/0x56DaBe3f35D95770f858eBD23bDAE7aeBda8ce9A) |
| `LpLocker` | `0xF843eB7764B600ed269A7268eAAf5148449ABa79` | [Exact Match](https://repo.sourcify.dev/196/0xF843eB7764B600ed269A7268eAAf5148449ABa79) | [OKLink](https://www.oklink.com/xlayer/address/0xF843eB7764B600ed269A7268eAAf5148449ABa79) |
| `TaxRouter` | `0x9916b85f6fcf412290fBc3Fd3262d510727da922` | [Exact Match](https://repo.sourcify.dev/196/0x9916b85f6fcf412290fBc3Fd3262d510727da922) | [OKLink](https://www.oklink.com/xlayer/address/0x9916b85f6fcf412290fBc3Fd3262d510727da922) |
| `HolderDividendFactory` | `0x0E5A639F612164c4fA7F4a90400f5Ea50E86a675` | [Exact Match](https://repo.sourcify.dev/196/0x0E5A639F612164c4fA7F4a90400f5Ea50E86a675) | [OKLink](https://www.oklink.com/xlayer/address/0x0E5A639F612164c4fA7F4a90400f5Ea50E86a675) |
| `HolderDividendPool` (implementation) | `0xc8d6936f4779cb422c3AD3Bf2a00bD6A1F75E4dC` | [Exact Match](https://repo.sourcify.dev/196/0xc8d6936f4779cb422c3AD3Bf2a00bD6A1F75E4dC) | [OKLink](https://www.oklink.com/xlayer/address/0xc8d6936f4779cb422c3AD3Bf2a00bD6A1F75E4dC) |

## Architecture

| Layer | Stack | What it does |
| --- | --- | --- |
| **Contracts** | Solidity, Foundry | Launch factory, token, permanent LP locker, fee and tax routing, and holder dividends. Unit, fuzz, invariant, and live Mainnet `196` fork tests. |
| **SDK, CLI & MCP** | TypeScript, viem | [`@okpad/sdk`](https://github.com/Okpadokx/okpad/tree/main/sdk) for integrations, [`@okpad/cli`](https://github.com/Okpadokx/okpad/tree/main/cli) for read-only queries and unsigned launch calldata, and [`@okpad/mcp`](https://github.com/Okpadokx/okpad/tree/main/mcp) for AI agents. |
| **Terminal** | Next.js | The [okpad.family](https://okpad.family) web app: launch, trade, charts, and portfolio. Transactions are signed in the user's own wallet. |

## Security

- [Security policy and disclosure](https://github.com/Okpadokx/okpad/blob/main/SECURITY.md)
- [Security and coverage report](https://github.com/Okpadokx/okpad/blob/main/docs/SECURITY_AUDIT_REPORT.md)
- [Security workflow runs](https://github.com/Okpadokx/okpad/actions/workflows/security.yml) publish Slither, fuzzing, invariant, and live Mainnet `196` verification results that anyone can reproduce.

## Contributing

Contributions go through pull requests into `develop`. See [CONTRIBUTING.md](https://github.com/Okpadokx/okpad/blob/main/CONTRIBUTING.md).
