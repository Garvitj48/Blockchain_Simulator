# 🏦 Blockchain-Backed Banking Management System

A full-stack banking management system with a **custom blockchain ledger** built entirely in C and C++. Every financial transaction — deposit, withdrawal, transfer — is recorded as an immutable block in a linked-list blockchain, with hash-chaining to detect any tampering. A lightweight C++ HTTP server exposes a REST API consumed by a browser-based frontend.

---

## Features

- **Custom Blockchain Ledger** — Every transaction creates a new block linked via hash chaining. The chain can be inspected and validated at any time to detect tampering or corruption.
- **Hash Integrity Verification** — Each block stores the previous block's hash. A dedicated `/api/validate_chain` endpoint recomputes and cross-checks every hash in the chain.
- **Full Account CRUD** — Create, view, update, and delete bank accounts with ID, name, phone number, and balance.
- **Banking Transactions** — Deposit, withdraw, and transfer funds between accounts. All transactions are logged to the blockchain.
- **User Authentication** — Register and login system backed by a separate user store (`users.dat`).
- **Persistent Storage** — Account and user data is saved to binary `.dat` files on shutdown and reloaded on startup.
- **Graceful Shutdown** — Handles `SIGINT`/`SIGTERM` signals to flush all data before exit.
- **Web UI** — Clean single-page browser interface served directly by the C++ server.
- **Cross-platform CI** — GitHub Actions workflow builds and tests on both Ubuntu and Windows.

---

## Project Structure

```
├── web_server.cpp          # C++ HTTP server — all REST API route handlers
├── httplib.h               # cpp-httplib (header-only HTTP library)
├── CMakeLists.txt          # CMake build config
├── c_backend/
│   ├── backend.h           # Public API — all exposed functions and structs
│   └── backend.c           # Core logic — blockchain, accounts, auth, file I/O
├── www/
│   ├── index.html          # Single-page frontend UI
│   ├── app.js              # Frontend logic (fetch API calls)
│   └── style.css           # Styles
├── users.dat               # Persistent user store (binary)
└── accounts.dat            # Persistent account store (binary)
```

---

## How the Blockchain Works

Each financial transaction (deposit, withdraw, transfer) is added to a **pending pool**. When the pool fills a block (currently set to 1 transaction per block for instant confirmation), a new `Block` is created containing:

- Block index and timestamp
- Transaction data (from/to account IDs, amount, remark)
- Previous block's hash
- Current block's hash (computed via DJB2 over block contents)

Blocks are stored as a **singly linked list** in memory (`blockchainHead → ... → blockchainTail`). The `/api/validate_chain` endpoint walks the entire chain, recomputes every hash, and verifies linkage — any modification to historical data breaks the chain and is immediately detected.

---

## Getting Started

### Prerequisites

- **CMake** 3.29+
- **GCC / G++** (Linux) or **MSVC / MinGW** (Windows)
- A C++20 capable compiler

### Build

```bash
git clone https://github.com/your-username/blockchain-banking-system.git
cd blockchain-banking-system

cmake -S . -B build
cmake --build build
```

On Windows with MinGW:
```bash
cmake -S . -B build -G "MinGW Makefiles"
cmake --build build
```

### Run

```bash
cd build
./web_server       # Linux/macOS
web_server.exe     # Windows
```

Then open **http://localhost:8080** in your browser.

> The server must be run from a directory where it can write `users.dat` and `accounts.dat`, and where the `./www` folder is accessible.

---

## API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/register` | Register a new user |
| `POST` | `/api/login` | Login with ID, username, and password |
| `POST` | `/api/create_account` | Create a new bank account |
| `POST` | `/api/deposit` | Deposit funds (creates blockchain transaction) |
| `POST` | `/api/withdraw` | Withdraw funds (creates blockchain transaction) |
| `POST` | `/api/transfer` | Transfer funds between accounts (creates blockchain transaction) |
| `POST` | `/api/view_account` | Get details of a single account |
| `GET` | `/api/accounts` | List all accounts |
| `POST` | `/api/update_account` | Update account name or phone number |
| `POST` | `/api/delete_account` | Delete an account |
| `GET` | `/api/blockchain` | View the full blockchain ledger |
| `GET` | `/api/validate_chain` | Validate blockchain integrity |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Core logic | C (C99) |
| HTTP server | C++20, [cpp-httplib](https://github.com/yhirose/cpp-httplib) (header-only) |
| Build system | CMake 3.29 |
| Frontend | HTML, CSS, Vanilla JS |
| Persistence | Binary flat files (`.dat`) |
| CI/CD | GitHub Actions (Ubuntu + Windows) |

---

## Author

**Garvit Joshi**  
B.Tech Computer Science — Graphic Era Hill University (2024–2028)  
[GitHub](https://github.com/Garvitj48)
---

## License

MIT License — free to use, modify, and distribute.
