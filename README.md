# 🏦 Bank TX Engine

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Progress-blue?style=for-the-badge)

> A core banking backend built with Node.js & Express to explore how banks process transactions, manage accounts, and maintain an immutable ledger—built purely out of curiosity and for fun!

---

## 💡 Why This Exists
Ever wondered what happens under the hood between clicking **"Send Money"** and seeing a balance update? This project is a zero-pressure engineering sandbox to model real-world financial primitives from scratch—focusing on ledger integrity, atomic state transitions, and clean API architecture.

---

## ⚙️ Core Concepts Explored
- **Account Lifecycle:** Creating accounts, enforcing balance constraints, and preventing overdrafts.
- **Transaction Processing:** Handling deposits, withdrawals, and peer-to-peer transfers reliably.
- **Immutable Ledger:** Recording append-only debit/credit entries rather than blindly mutating balances.
- **Concurrency & Safety:** Guarding against double-spending, race conditions, and duplicate requests (idempotency).

---

## 📂 Project Structure
```text
backend-ledger/
├── src/
│   └── app.js          # Express app configuration & middleware
├── server.js           # Server entry point (Port 3000)
├── package.json        # Dependencies & scripts
└── .gitignore
