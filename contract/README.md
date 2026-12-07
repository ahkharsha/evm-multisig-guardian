# MultiSigWallet Smart Contract

This directory contains the Solidity 0.8.20 `MultiSigWallet` contract, deployment script, and Hardhat unit test suite for `evm-multisig-guardian`.

## Contract Summary

- **Contract:** `MultiSigWallet` (`contracts/MultiSigWallet.sol`)
- **Network:** Ethereum Sepolia (`0xA6E566b61A8596370C384C76d27485742F43e979`, configurable via `hardhat.config.js`)
- **Governance:** M-of-N threshold approvals, `onlySelf` owner/threshold mutations (`addOwner`, `removeOwner`, `changeThreshold`), `30 seconds` execution cooldown, `nonReentrant` execution guard, and oracle risk-score threshold escalation (`aiRiskScore >= 5` requires `threshold + 2` confirmations).
- **Verified Tests:** `36/36` Mocha/Chai Hardhat unit tests passing.

## Setup & Testing

```bash
git clone https://github.com/ahkharsha/evm-multisig-guardian.git
cd evm-multisig-guardian/contract
npm install
npx hardhat test
```

Run a specific suite:

```bash
npx hardhat test --grep "Execution"
```

## Deployment (Sepolia)

Configure `NEXT_PUBLIC_SEPOLIA_RPC` and `NEXT_PUBLIC_PRIVATE_KEY` in `.env`, then run:

```bash
npx hardhat run scripts/deploy.js --network ethereumSepolia
```
