# stellar-yield-router

**An automated yield optimiser for Stellar stablecoins — routing idle USDC and PYUSD to the highest real yield across Stellar's RWA and DeFi protocols.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Stellar](https://img.shields.io/badge/Stellar-Soroban-purple)](https://stellar.org/soroban)
[![Status](https://img.shields.io/badge/status-active%20development-green)]()

---

## The problem

Stellar now hosts over **$1.2 billion in tokenised real-world assets** — Stablebonds, USDY from Ondo Finance, Franklin Templeton's FOBXX money market fund, and Blend lending pools — each offering different yields at different times.

But there is no tool to help a user or a protocol automatically put their idle stablecoins to work across these instruments. Today, a USDC holder on Stellar faces three bad options:

1. **Do nothing** — earn 0% while their capital sits idle
2. **Manually monitor yields** — time-consuming, error-prone, requires active management
3. **Pick one protocol and stay** — misses better opportunities as rates shift

This is the same problem Yearn Finance solved on Ethereum in 2020. Stellar's DeFi ecosystem has matured to the point where the same solution is now possible — and overdue.

---

## What this is

`stellar-yield-router` is a non-custodial, automated yield vault built on Soroban smart contracts. Users deposit USDC or PYUSD. The vault continuously monitors yield rates across supported protocols and rebalances allocations to maximise returns — without the user having to do anything.

```
User deposits USDC
        │
        ▼
  ┌─────────────┐
  │ Yield Router│  ← monitors rates, triggers rebalancing
  │   Vault     │
  └─────┬───────┘
        │  allocates to highest-yield option at any given time
        │
   ┌────┴────────────────────────────────────┐
   │             │              │            │
   ▼             ▼              ▼            ▼
 Blend        Stablebond      USDY         FOBXX
(lending)   (treasury bonds) (tokenised  (money market
  pools                        yield)       fund)
```

The router is **non-custodial** — user funds go directly into the underlying protocols via smart contract. The router contract never holds funds; it only manages allocation logic.

---

## Key features

**Automated rebalancing** — a keeper mechanism (callable by anyone) triggers rebalancing when yield differentials between protocols exceed a configurable threshold.

**Non-custodial** — users hold vault shares represented as Soroban tokens. They can redeem at any time. No admin can move user funds.

**Composable** — built on `soroban-defi` primitives and DeFindex vault abstractions. New yield sources can be added via governance without redeploying the core contract.

**Transparent** — all allocation decisions are fully on-chain and auditable. The rebalancing logic is deterministic and visible to anyone reading the contract.

**Emerging-market optimised** — designed with African and LATAM users in mind. Low minimum deposits, USDC and PYUSD support (both live on Stellar), and integration with on/off-ramp infrastructure.

---

## Supported yield sources (target at launch)

| Protocol | Asset type | Notes |
|----------|-----------|-------|
| Blend V2 | Lending pool yield | Variable rate |
| Stablebond (Etherfuse) | Tokenised US Treasuries | Fixed-ish, ~4–5% |
| USDY (Ondo Finance) | Tokenised yield | Variable |
| Franklin Templeton FOBXX | Money market fund | Stable |

Additional sources can be proposed and added via the governance module.

---

## How it works

### Deposits

1. User approves the vault contract to spend their USDC
2. User calls `deposit(amount)` on the vault
3. Vault mints proportional share tokens to the user
4. Vault immediately allocates the deposit to the current best-yield protocol

### Rebalancing

1. Any wallet can call `rebalance()` on the vault at any time
2. The router fetches current yield rates from each protocol (via Reflector oracle feeds and direct protocol reads)
3. If the best available rate exceeds the current allocation rate by the threshold (e.g. 0.5%), the vault withdraws from the lower-yield protocol and deposits into the higher-yield one
4. A small fee is sent to the caller as a keeper incentive

### Withdrawals

1. User calls `withdraw(shares)` on the vault
2. Vault burns the share tokens
3. Vault redeems from the relevant protocol and returns USDC to the user

---

## Architecture

```
stellar-yield-router/
├── contracts/
│   ├── vault/          # Core vault: deposit, withdraw, share accounting
│   ├── router/         # Yield comparison and rebalancing logic
│   ├── adapters/       # Protocol-specific integrations
│   │   ├── blend/
│   │   ├── stablebond/
│   │   ├── usdy/
│   │   └── fobxx/
│   └── governance/     # Adding/removing yield sources
├── sdk/                # TypeScript client SDK for frontend integration
├── tests/              # Integration tests (Soroban testnet)
└── docs/               # Integration guides
```

---

## Built on

`stellar-yield-router` is the first production application built on [`soroban-defi`](https://github.com/stellarforge-labs/soroban-defi), the open-source DeFi primitives library by StellarForge Labs. Specifically, it uses:

- `soroban-defi/interest-rate` — to read and normalise yield rates across protocols
- `soroban-defi/math` — for fixed-point share price calculations and threshold comparisons
- `soroban-defi/fee-accrual` — for keeper fee and protocol fee distribution

It also integrates with:

- **DeFindex** (PaltaLabs) — vault abstraction layer
- **Reflector** — decentralised oracle for asset price feeds
- **Blend V2** — lending pool interface

---

## Why Stellar

Stellar is the right chain for this product for three specific reasons:

**Asset density** — Stellar already hosts more tokenised real-world assets than almost any other chain. The yield sources this router needs to work actually exist here, denominated in assets people actually use (USDC, PYUSD).

**Cost** — rebalancing on Ethereum costs $5–50 in gas per transaction. On Stellar, it costs fractions of a cent. This makes frequent, small rebalances economically viable, which means users capture more of the available yield.

**Target users** — emerging-market users sending and receiving remittances via Stellar should not have to learn DeFi to earn a return on their idle balances. This router makes yield access as simple as depositing into a savings account.

---

## Contributing

This project is actively seeking contributors through the **Drips Wave / Stellar Wave program**.

Contribution areas include:

- Smart contract development (Rust/Soroban) — vault logic, adapters, rebalancing mechanism
- TypeScript SDK development — client library for dApp integrations
- Testing — unit tests, integration tests against Soroban testnet
- Documentation — integration guides, architecture diagrams

Issues will be scoped and labeled for contributor accessibility. Watch this repo for the first Wave cycle.

**Prerequisites:** Rust or TypeScript, Soroban CLI for contract work. Familiarity with DeFi yield mechanics is helpful but not required — we will write onboarding issues with context.

---

## Roadmap

**Phase 1 — Core contracts**
- Vault contract with deposit/withdraw/share accounting
- Blend adapter
- Basic rebalancing logic (two-protocol comparison)

**Phase 2 — Full integration**
- All four launch adapters (Stablebond, USDY, FOBXX)
- Keeper incentive mechanism
- TypeScript SDK

**Phase 3 — Governance and expansion**
- On-chain governance for adding new yield sources
- Testnet deployment and public testing
- Security audit
- Mainnet launch

---

## Organisation

`stellar-yield-router` is a project by [StellarForge Labs](https://github.com/stellarforge-labs), an open-source organisation building foundational infrastructure for the Stellar DeFi ecosystem.

Foundational library: [`soroban-defi`](https://github.com/stellarforge-labs/soroban-defi) — the DeFi primitives SDK this project is built on.

---

## License

MIT — free to use, fork, and build on.
