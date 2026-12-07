# EVM Multi-Signature Governance Wallet (`evm-multisig-guardian`)

[![Deployment Status](https://img.shields.io/badge/Deployment-Live-brightgreen)](https://multisig-task-onchain.vercel.app)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Repository-blue)](https://github.com/ahkharsha/evm-multisig-guardian)
[![Solidity](https://img.shields.io/badge/Solidity-0.8.20-363636)](./contract/contracts/MultiSigWallet.sol)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

<img src="https://github.com/user-attachments/assets/f0f1b147-7476-4650-a324-2f27119e71e8" alt="MultiSig Guardian Logo" width="175"/>

Threshold M-of-N EVM Multi-Signature Wallet and on-chain governance dApp featuring self-governed owner management, cooldown-enforced execution, and dynamic confirmation escalation via an off-chain risk oracle.

---

## Quick Links

- **Live Web UI:** [https://multisig-task-onchain.vercel.app](https://multisig-task-onchain.vercel.app)
- **Sepolia Contract:** [0xA6E566b61A8596370C384C76d27485742F43e979](https://sepolia.etherscan.io/address/0xA6E566b61A8596370C384C76d27485742F43e979) (Ethereum Sepolia Testnet)
- **Repository:** [https://github.com/ahkharsha/evm-multisig-guardian](https://github.com/ahkharsha/evm-multisig-guardian)
- **Demo Video:** [Watch Walkthrough](http://youtu.be/pe2unzAxV0M)

---

## Interface Previews

<table>
  <tr>
    <td align="center">
      <strong>Auth & Landing Page</strong><br/>
      <img src="https://github.com/user-attachments/assets/264172c3-67cd-4eaf-94c7-840974b2b148" alt="Auth Page" width="400"/>
    </td>
    <td align="center">
      <strong>Owner Nomination Flow</strong><br/>
      <img src="https://github.com/user-attachments/assets/0b30bddf-333c-45eb-bc8d-e104bcfac668" alt="Nominate Page" width="400"/>
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>Owner Console & Proposal Creation</strong><br/>
      <img src="https://github.com/user-attachments/assets/783db2fa-9a8b-40e5-af97-1449741754af" alt="Owner UI" width="400"/>
    </td>
    <td align="center">
      <strong>Active Proposal Queue</strong><br/>
      <img src="https://github.com/user-attachments/assets/f73adcb0-0831-48c6-8f6f-0180b8bf0653" alt="Proposal List" width="400"/>
    </td>
  </tr>
</table>

---

## Smart Contract Architecture (`contract/contracts/MultiSigWallet.sol`)

### Core Threshold Multi-Sig Mechanics
1. **Initialization & Invariants:** Constructor validates `threshold > 0`, `threshold <= initialOwners.length`, non-zero `oracle`, and deduplicated non-zero initial owner addresses.
2. **Proposal Lifecycle (`propose`):** Only registered owners can submit arbitrary `(to, value, data)` call proposals; the proposer auto-confirms on creation and emits `ProposalCreated`.
3. **Confirmations (`confirm`):** Owners approve active, unexecuted, uncancelled proposals (`onlyOwner`, `exists`, `notExecuted`, `notCancelled`), preventing double confirmations.
4. **Execution Guards (`execute`):** Enforces a `nonReentrant` lock, a `30 seconds` anti-front-running cooldown (`block.timestamp >= p.createdAt + 30 seconds`), threshold satisfaction, and low-level `.call{value: p.value}(p.data)` verification.
5. **Conditional Cancellation (`cancel`):** The original proposer can cancel immediately prior to execution; any other owner can cancel once confirmations reach `threshold`.

### On-Chain Governance & Risk-Aware Escalation
- **Self-Governed Membership (`onlySelf`):** `addOwner(address)`, `removeOwner(address)`, and `changeThreshold(uint256)` are executable strictly via approved multi-sig proposals targeting `address(this)`, with open `nominateOwner(address)` proposals requiring `threshold` approvals.
- **Oracle Risk Escalation (`submitRiskScore`):** Authorized `aiOracle` (off-chain listener in `AI Oracle/ai-oracle-server.js`) scores proposals (`0`-`10`) on `ProposalCreated`. Proposals scored `>= 5` automatically escalate required approvals from `threshold` to `threshold + 2`.

---

## Verified Hardhat Test Suite & Gas Profile

Executed with Hardhat (`Solc 0.8.20`, optimizer enabled at `1000` runs, EVM target `paris`):

- **Test Result:** **36/36 unit tests passing** (`1 s`) across Deployment (`7`), Proposals (`5`), Confirmations (`9`), Execution (`2`), Cancellation (`4`), Owner Management (`3`), AI Oracle Integration (`3`), and Nomination (`3`).

### Observed Gas Benchmarks (`REPORT_GAS=true`)

| Contract / Method | Min Gas | Max Gas | Avg Gas | Calls Observed |
| :--- | ---: | ---: | ---: | ---: |
| **Deployment (`MultiSigWallet`)** | - | - | `2,049,094` | `3.4%` of 60M block limit |
| `propose(address,uint256,bytes)` | `188,631` | `234,107` | `193,869` | `26` |
| `nominateOwner(address)` | - | - | `188,164` | `2` |
| `execute(uint256)` | `77,932` | `122,134` | `97,251` | `3` |
| `confirm(uint256)` | - | - | `57,845` | `13` |
| `cancel(uint256)` | `49,994` | `54,225` | `50,699` | `6` |
| `submitRiskScore(uint256,uint8)` | - | - | `47,690` | `1` |

---

## Local Setup

```bash
git clone https://github.com/ahkharsha/evm-multisig-guardian.git
cd evm-multisig-guardian

# 1. Frontend Dashboard (Next.js 15 / React 19 / ethers v6)
cd client
npm install
npm run dev   # http://localhost:3000

# 2. Smart Contract Tests (Hardhat)
cd ../contract
npm install
npx hardhat test
```

---

## Project Structure

```plaintext
evm-multisig-guardian/
├── contract/         # Solidity 0.8.20 MultiSigWallet, Hardhat config, deployment & 36 unit tests
├── client/           # Next.js 15 + Chakra UI / Tailwind governance dashboard
├── AI Oracle/        # Node.js / ethers v6 ProposalCreated listener & risk-scoring oracle service
├── LICENSE
└── README.md
```

---

## License

Released under the [MIT License](./LICENSE).
