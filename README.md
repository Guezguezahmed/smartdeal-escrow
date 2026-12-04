# SmartDeal Escrow — No-Code Ethereum Smart Contract Builder & NFT Marketplace

[![CI](https://github.com/Guezguezahmed/smartdeal-escrow/actions/workflows/ci.yml/badge.svg)](https://github.com/Guezguezahmed/smartdeal-escrow/actions/workflows/ci.yml)

A decentralized, no-code smart contract builder and Smart Deal NFT marketplace deployed on **Ethereum Sepolia**. Users configure contract presets (such as **Escrow** via a visual block builder) and deploy verifiable EIP-1167 minimal proxy clones on-chain with zero centralized admin privileges.

---

## Architecture & Monorepo Layout

| Path | Role |
|---|---|
| [`contracts/`](./contracts) | Hardhat + Solidity `^0.8.24` (`Escrow`, `ContractFactory`, `SmartDealNFT`, `SDT`, `Marketplace`), OpenZeppelin, 45 automated unit tests |
| [`app/`](./app) | Flutter client (Riverpod, Reown/WalletConnect, visual Scratch-style Escrow block builder, mock & Sepolia chain modes, 37 automated widget/domain tests) |
| [`backend/`](./backend) | NestJS read-only event indexer scaffold (planned Phase 3) |
| [`docs/`](./docs) | Architecture notes & specifications |

---

## Smart Contracts & Sepolia Deployment

- **Factory Address (Sepolia):** `0x0E847b5Dccd09e73199e3689fC4D0D25A0133F08`
- **Escrow Implementation (Sepolia):** `0x4bb80444D6669588F7bf1ed6b0EFE71B7Aacf25E`
- **Verified Safety Guarantees:** Reentrancy-protected fund release & refund flows, factory minimal-proxy cloning (`initialize` locked against re-invocation), deadline-based buyer reclaim, and on-chain Smart Deal NFT marketplace listing/stake/fee logic.

---

## Quick Start

### 1. Run Smart Contract Tests (`contracts/`)

```bash
cd contracts
npm ci
npm test
```

### 2. Run Flutter Client (`app/`)

Mock mode (zero RPC/wallet keys required):

```bash
cd app
flutter pub get
flutter test
flutter run -d macos
```

Live Ethereum Sepolia mode (requires a [Reown](https://cloud.reown.com) project ID & Sepolia RPC URL):

```bash
cd app
flutter run -d macos \
  --dart-define=USE_MOCK=false \
  --dart-define=FACTORY_ADDRESS=0x0E847b5Dccd09e73199e3689fC4D0D25A0133F08 \
  --dart-define=SEPOLIA_RPC_URL=https://eth-sepolia.g.alchemy.com/v2/<YOUR_ALCHEMY_KEY> \
  --dart-define=WALLETCONNECT_PROJECT_ID=<YOUR_REOWN_PROJECT_ID>
```

See [`app/README.md`](./app/README.md) and [`contracts/README.md`](./contracts/README.md) for detailed configuration.

---

## License

MIT License — see [LICENSE](./LICENSE).
