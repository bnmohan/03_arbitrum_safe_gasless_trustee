# 🔒 Safe Account Abstraction Trustee Escrow

[![Arbitrum Sepolia](https://img.shields.io/badge/Network-Arbitrum_Sepolia-blue?logo=ethereum)](#)
[![Solidity](https://img.shields.io/badge/Solidity-0.8.24-lightgrey?logo=solidity)](https://soliditylang.org/)
[![Foundry](https://img.shields.io/badge/Framework-Foundry-orange)](https://getfoundry.sh/)
[![Safe AA](https://img.shields.io/badge/Safe-Account_Abstraction-green)](https://safe.global)

> **Gasless escrow vault and trustee framework on Arbitrum governed by Safe multi-signature Account Abstraction (AA) consensus.**

---

## 🌟 Executive Overview & Web3 Paradigm Aim

Traditional trust funds and multi-signature payouts face high complexity:
1. **Steep Onboarding Barriers**: Non-crypto native trustees or donors struggle with installing browser extension wallets, keeping seed phrases, and obtaining native gas tokens (ETH) to approve releases.
2. **Centralization Risks**: Placing trustee control in a single wallet creates single points of failure and vulnerability to hacks.

### The Plug-and-Play Solution: Safe Gasless Trustee Escrow
This repository provides a **trustee-escrow vault** governed by a **Safe Multi-sig Smart Account (2-of-3)**. Using Safe's Account Abstraction protocol and gasless relaying, trustees can verify payouts, sign execution payloads off-chain, and submit transactions to the escrow vault **without paying gas or needing native ETH balances**.

---

## 🔬 Key Web3 Technical Concepts & Architecture

### 1. Multi-Signature Account Abstraction (Safe)
- **Safe Smart Account**: Assets are held inside an escrow contract that recognizes a Safe Multi-sig address as its authorized manager.
- **Dynamic Threshold Validation**: Releases are triggered only when the contract validates transaction signatures from the predefined Safe multisig participants.

### 2. Gasless Transaction Relaying (ERC-4337 / Biconomy / Safe Relay)
- **User Operations**: Trustees sign transaction data off-chain using their cryptographic keys.
- **Relayer Processing**: A third-party relayer pays the gas fees on Arbitrum, recovers the gas fee from the escrow vault in stablecoins, or sponsors it, delivering a completely gasless experience to the end-user.

### 3. Layer-2 Speed and Security on Arbitrum
- Operating on **Arbitrum L2** ensures that multi-party signature aggregations and execution callbacks happen quickly and for minimum cost.

---

## 📍 Live On-Chain Deployments (Arbitrum Sepolia Testnet)

| Contract | Network | Deployed Address | Block Explorer |
| :--- | :--- | :--- | :--- |
| **`SafeTrusteeEscrow`** | **Arbitrum Sepolia** | *TBD (Pending Deployment)* | [View on Arbiscan](#) |

- **Deployment Tx Hash**: *TBD (Pending Deployment)*

---

## 🛠️ Project Architecture & Data Schema

```
03_arbitrum_safe_gasless_trustee/
├── README.md                               # Project documentation
├── .gitignore                              # Root git ignore file
├── contracts/
│   ├── src/
│   │   ├── interfaces/
│   │   │   └── ISafe.sol                   # Safe core wallet interface
│   │   ├── mocks/
│   │   │   └── MockSafe.sol                # Mock multisig for local testing
│   │   └── SafeTrusteeEscrow.sol           # Core trustee escrow contract
│   ├── test/
│   │   └── SafeTrusteeEscrow.t.sol         # Automated Forge unit test suite
│   ├── script/
│   │   └── Deploy.s.sol                    # Solidity deployment script
│   ├── foundry.toml                        # Forge compilation configs
│   └── .env                                # Protected deployment keys
└── frontend/
    └── index.html                          # Glassmorphic Dapp gateway UI
```

### On-Chain Data Schema (`SafeTrusteeEscrow.sol`)
* `safeMultisig`: The Safe smart account address authorized to sign transactions.
* `donors[address => uint256]`: Records amounts contributed by different donor addresses.
* `escrowBalances[uint256 => EscrowClaim]`: Maps escrow payout configurations to active release claims.
* `releaseFunds(uint256 claimId, bytes signature)`: Triggers disbursement when a valid Safe-approved execution signature is provided.

---

## 🧰 Technology Stack

- **Smart Contracts**: Solidity `^0.8.24`
- **Development & Testing**: Foundry (`forge`, `cast`)
- **AA Wallet Infrastructure**: Safe Protocol Core SDK
- **Blockchain Network**: Arbitrum Sepolia Testnet (Chain ID `421614`)
- **Frontend Dapp**: Vanilla HTML5 / Modern CSS3 (Glassmorphism), Ethers.js `v6`, Safe Auth & Protocol Kits

---

## 🚀 Quickstart & Local Setup

To easily set up this repository in standalone mode (configure environment files, install local dependencies, and compile contracts in one click), run:
```bash
chmod +x setup.sh
./setup.sh
```


### 1. Smart Contract Compilation & Unit Tests
```bash
cd contracts

# Compile Solidity contracts
forge build

# Run automated unit tests
forge test -vv
```

### 2. Deploying to Arbitrum Sepolia
```bash
cd contracts

# Set environment variables:
# PRIVATE_KEY=your_private_key_here
# ARBITRUM_SEPOLIA_RPC_URL=your_arbitrum_sepolia_rpc_url_here

# Deploy the contract using Foundry script
forge script script/Deploy.s.sol:DeployScript --rpc-url $ARBITRUM_SEPOLIA_RPC_URL --broadcast --verify -vvvv
```

### 3. Launching the Web Dapp
```bash
# Serve frontend folder via HTTP
cd frontend
python3 -m http.server 8000
```
Open **[http://localhost:8000](http://localhost:8000)** in Google Chrome, connect MetaMask to Arbitrum Sepolia, and interact with the trustee panel!

---

## 📜 License
MIT License. Built with ❤️ for the Arbitrum Ecosystem.
