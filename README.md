# Zhunai · Onchain Labs

**Read-only, auditable tools for onchain infrastructure — RPC health, address validation, bridge status. Testnet-first. No custody.**

Small Python utilities that each do one thing, stay dependency-light, and can never move your funds. Built for developers who want to verify before they trust.

## Start here

| Tool | What it solves |
| --- | --- |
| [rpc-healthcheck](https://github.com/zhunai347890/rpc-healthcheck) | Find dead, slow or wrong-chain RPC endpoints before your app does. Concurrent, JSON output, CI exit codes. |
| [wallet-toolkit](https://github.com/zhunai347890/wallet-toolkit) | Validate and batch-check public EVM addresses with line-numbered reports. No network, no signing. |
| [FREE-TIERS-CN](https://github.com/zhunai347890/web3-toolkit/blob/main/docs/FREE-TIERS-CN.md) | A curated Chinese guide to free developer tiers for RPC, AI, databases and hosting — verified and compliance-first. |

## Currently
- Iterating on `rpc-healthcheck` from real endpoint measurements (env-var URLs, accurate error diagnostics, UTF-8/BOM-safe inputs in sibling tools).
- Keeping the free-tier guide current against provider docs; stale figures get corrected with a dated changelog entry.
- Every tool ships with unit tests and a green CI badge.

## Support this work
These repositories are MIT-licensed and free. Contributions are voluntary and go **directly to the maintainer onchain** — no platform holds the funds, no identity check required. They cover domains, CI minutes and the hours spent keeping these tools small and auditable.

Public receiving addresses (BTC / TRON / EVM multi-chain / Solana), network notes and safety rules: **[docs/SUPPORT.md](https://github.com/zhunai347890/web3-toolkit/blob/main/docs/SUPPORT.md)**

Plain wallet transfer only — no signing, no token approval, no wallet connection. Always match the network before sending.

## Repository map

| Category | Repository |
| --- | --- |
| Index | [web3-toolkit](https://github.com/zhunai347890/web3-toolkit) |
| Testnet tooling | [faucet-claimer](https://github.com/zhunai347890/faucet-claimer) |
| Interactions | [onchain-interactor](https://github.com/zhunai347890/onchain-interactor) |
| Research | [airdrop-tracker](https://github.com/zhunai347890/airdrop-tracker) |
| Bridges | [bridge-monitor](https://github.com/zhunai347890/bridge-monitor) |
| DeFi | [defi-automation](https://github.com/zhunai347890/defi-automation) |
| Flash loans | flashloan-lab (planned - scaffolding ready) |
| Wallets | [wallet-toolkit](https://github.com/zhunai347890/wallet-toolkit) |
| Gas | gas-guardian (planned - scaffolding ready) |
| RPC | [rpc-healthcheck](https://github.com/zhunai347890/rpc-healthcheck) |

## Principles
- **Read-only by default** — dry-run first, no transaction without explicit opt-in.
- **No custody** — no tool here asks for a private key or seed phrase.
- **Auditable over clever** — small modules, explicit limits, standard library where possible.
- **Terms respected** — automation follows each provider's rules.

## Disclaimer
> ⚠️ 仅限测试网、自有资金或获授权环境。绝不提交私钥、助记词或 API Key。
> 不用于攻击、盗取、钓鱼、洗钱或规避监管。Software is provided as-is, without warranty.

All repositories are licensed under MIT. © 2026 Zhunai · Onchain Labs
