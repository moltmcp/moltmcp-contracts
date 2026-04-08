# moltmcp-contracts

> EVM smart contracts for MoltMCP payment escrow and settlement on Base.

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Base](https://img.shields.io/badge/chain-Base-0052FF?logo=coinbase)](https://base.org)
[![Solidity](https://img.shields.io/badge/solidity-0.8.24-363636?logo=solidity)](https://soliditylang.org)

---

## Overview

This repo contains the Solidity smart contracts powering MoltMCP's on-chain payment escrow and settlement layer on **Base**. All AI agent transactions are settled transparently via these contracts.

---

## Architecture

```
MoltMCPRegistry
  └── PaymentIntentFactory
        └── PaymentIntent (per transaction)
              ├── initializePaymentIntent()
              ├── finalizePaymentIntent()
              ├── cancelPaymentIntent()
              └── disputePaymentIntent()
```

---

## Contract Functions

| Function | Description |
|----------|-------------|
| `initializePaymentIntent` | Creates escrow and locks USDC funds |
| `finalizePaymentIntent` | Verifies delivery proof and releases funds to merchant |
| `cancelPaymentIntent` | Refunds funds after timeout expires |
| `disputePaymentIntent` | Initiates on-chain dispute resolution |
| `registerMerchant` | Adds merchant to verified registry |

---

## Getting Started

### Prerequisites

- [Foundry](https://book.getfoundry.sh/getting-started/installation)
- Node.js 18+

### Install

```bash
git clone https://github.com/jackyixuan/moltmcp-contracts.git
cd moltmcp-contracts
forge install
```

### Build

```bash
forge build
```

### Test

```bash
forge test
```

### Deploy to Base

```bash
forge script script/Deploy.s.sol \
  --rpc-url https://mainnet.base.org \
  --broadcast \
  --verify
```

---

## Contract Addresses (Base Mainnet)

| Contract | Address |
|----------|---------|
| MoltMCPRegistry | `0x0000000000000000000000000000000000000000` |
| PaymentIntentFactory | `0x0000000000000000000000000000000000000000` |

> Contracts pending audit before mainnet deployment.

---

## Security

Smart contracts are **pending third-party audit**. Do not use in production with real funds until audit is complete.

For vulnerability reports: **security@moltmcp.dev**

---

## License

[MIT](LICENSE) © 2025 MoltMCP
