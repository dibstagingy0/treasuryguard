# 🛡️ TreasuryGuard

**Confidential Multi-Signature Vault System**

> Strategic financial privacy for competitive DAOs

---

## 🎯 Purpose

**TreasuryGuard** manages DAO funds with encrypted balances visible only to authorized members.

### Key Innovation

```
Traditional DAO Treasury:
├─ Balance visible to all
├─ Spending visible
└─ Strategic disadvantage

TreasuryGuard:
├─ Balance encrypted (euint256)
├─ Spending encrypted
├─ Multi-sig control
└─ Strategic privacy maintained
```

## ⚡ Features

```
🔐 Encrypted Balances
👥 Multi-Signature Control
📊 Private Spending Limits
🎯 Budget Allocation (encrypted)
⏰ Timelock Withdrawals
🔍 Selective Disclosure
```

## 🏗️ Architecture

```
Shield Treasury Contract
├─ Encrypted Balance (euint256)
├─ Multi-sig System
│   ├─ Threshold voting
│   ├─ Proposal system
│   └─ Execution delay
├─ Budget Management
│   ├─ Department allocations (encrypted)
│   ├─ Spending limits (encrypted)
│   └─ Period tracking
└─ Access Control
    ├─ Role-based permissions
    ├─ Decryption rights
    └─ Proposal rights
```

## 🚀 Quick Start

```bash
git clone [repo]
cd shield-treasury-vault
npm install
npm run deploy
npm run dev
```

## 📖 Usage

### Deposit Funds

```typescript
// Encrypted deposit
await treasury.depositEncrypted(
  encryptedAmount,
  proof
);
```

### Create Spending Proposal

```typescript
await treasury.proposeWithdrawal(
  recipient,
  encryptedAmount,
  "Q1 Marketing Budget",
  proof
);
```

### Vote & Execute

```typescript
// Multi-sig members vote
await treasury.voteOnProposal(proposalId, true);

// After threshold met & timelock
await treasury.executeProposal(proposalId);
```

## 🔐 Privacy Model

```
Total Balance: euint256 (encrypted)
Department Budgets: euint128 (encrypted)
Spending Proposals: euint64 (encrypted amounts)
Voting Records: Public (who voted)
Proposal Outcomes: Public (passed/failed)
```

## 👥 Multi-Sig Configuration

```
Default: 3-of-5 signatures required
Configurable: N-of-M
Timelock: 48 hours after approval
Emergency: 5-of-5 for instant execution
```

## 💻 Tech Stack

```yaml
Contracts: Solidity + FHEVM
Multi-sig: Custom implementation
Frontend: React + TypeScript
Network: Sepolia
```

## 🧪 Testing

```bash
npx hardhat test
# ✓ Deposit encrypted funds
# ✓ Create proposals
# ✓ Multi-sig voting
# ✓ Execute withdrawals
# ✓ Budget tracking
```

## 📄 License

MIT - [LICENSE](LICENSE)

---

**🛡️ Shield Treasury** • *Private DAO finances*
