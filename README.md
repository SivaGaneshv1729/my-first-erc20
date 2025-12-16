# MyToken (MTK) | ERC-20 Smart Contract Implementation

![Solidity](https://img.shields.io/badge/Solidity-%5E0.8.0-363636?style=flat-square&logo=solidity)
![Remix IDE](https://img.shields.io/badge/IDE-Remix-007AA6?style=flat-square&logo=remix)
![Ethereum](https://img.shields.io/badge/Network-Ethereum-3C3C3D?style=flat-square&logo=ethereum)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

## 📄 Overview

**MyToken (MTK)** is a standard-compliant ERC-20 cryptocurrency token built on the Ethereum blockchain. This project demonstrates the core fundamentals of smart contract development, including state management, event emission, and the standard approval-transfer workflow used by major DeFi protocols.

The contract is written in **Solidity 0.8.x**, utilizing the latest compiler features for arithmetic safety and gas optimization.

---

## 💎 Token Specifications

| Property | Value | Description |
| :--- | :--- | :--- |
| **Token Name** | `MyToken` | Human-readable name of the asset. |
| **Symbol** | `MTK` | Ticker symbol used by wallets and exchanges. |
| **Decimals** | `18` | Standard Ethereum divisibility (1 Token = 10^18 Wei). |
| **Total Supply** | `1,000,000` | Fixed supply minted to the deployer upon creation. |
| **Standard** | ERC-20 | Follows EIP-20 technical standard. |

---

## 📸 Implementation Evidence

The following screenshots demonstrate the successful development, deployment, and testing of the smart contract.

### 1. Compilation
Successfully compiled using Solidity 0.8.x with no errors or warnings.
![Compilation Success](screenshots/compilation.png)

### 2. Deployment
Contract deployed to the Remix VM (Cancun) environment.
![Deployment Logs](screenshots/deployment.png)

### 3. Token Metadata
Verification of the token name, symbol, decimals, and total supply after deployment.
![Token Info](screenshots/token_info.png)

### 4. Transfer Testing
Successful execution of the `transfer` function, moving tokens between accounts.
![Transfer Test](screenshots/transfer-test.png)

### 5. Events & Logs
Transaction logs showing the emission of `Approval` and `Transfer` events, essential for off-chain tracking.
![Event Logs](screenshots/events.png)

---

## 🛠 Features Implemented

* **Minting:** Total supply is created and assigned to the deployer in the `constructor`.
* **Transfers:** `transfer()` allows direct token movement between addresses.
* **Allowances:** `approve()` lets owners authorize third-party spenders.
* **Delegated Transfers:** `transferFrom()` allows spending on behalf of an owner (essential for DEX interactions).
* **Security:** Checks for zero-addresses and insufficient balances.

---

## 🚀 How to Run

1.  **Open Remix:** Go to [remix.ethereum.org](https://remix.ethereum.org/).
2.  **Load Contract:** Create a file named `MyToken.sol` and paste the source code.
3.  **Compile:** Use the Solidity Compiler tab (Version 0.8.26).
4.  **Deploy:**
    * Go to "Deploy & Run Transactions".
    * Select "Remix VM" as the environment.
    * Input the initial supply (e.g., `1000000000000000000000000` for 1M tokens) into the deploy box.
    * Click **Transact**.

---

## 🧪 Testing Scenarios Executed

| Test Case | Description | Result |
| :--- | :--- | :--- |
| **Initial Supply** | Verified `balanceOf(deployer)` equals `totalSupply`. | ✅ Passed |
| **Valid Transfer** | Sent 500 Wei from Account A to Account B. | ✅ Passed |
| **Insufficient Balance** | Attempted to send more tokens than owned. | ✅ Reverted |
| **Zero Address** | Attempted transfer to `0x000...000`. | ✅ Reverted |
| **Approval** | Account A approved Account B to spend tokens. | ✅ Passed |
