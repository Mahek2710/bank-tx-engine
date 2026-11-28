
# Backend Ledger

A Node.js and Express REST API for managing users, accounts, balances, and financial transactions. Built with MongoDB and Mongoose, the application implements JWT-based authentication and an immutable ledger system to maintain transaction records.

## Features

- **User Authentication** – User registration, login, and logout using JWT.
- **Password Security** – Password hashing with bcrypt.
- **Token Blacklisting** – Revokes authentication tokens during logout.
- **Account Management** – Create and retrieve user accounts.
- **Account Status Management** – Support for active, frozen, and closed account states.
- **Balance Calculation** – Calculates account balances through ledger aggregation.
- **Immutable Ledger** – Maintains debit and credit entries that cannot be modified or deleted.
- **Transaction Management** – Records financial transactions between accounts.
- **Idempotency Support** – Uses idempotency keys to prevent duplicate transaction processing.
- **Initial Funds** – Supports initial-fund transfers restricted to system users.
- **Database Transactions** – Uses MongoDB transactional operations for data consistency.
- **Email Notifications** – Sends notifications through Nodemailer.

## Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express 5 | REST API framework |
| MongoDB | Database |
| Mongoose | MongoDB object modeling |
| JSON Web Tokens | Authentication |
| bcryptjs | Password hashing |
| Nodemailer | Email notifications |
| dotenv | Environment configuration |
| cookie-parser | Cookie handling |

## Project Structure

```text
backend-ledger/
├── src/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   ├── account.controller.js
│   │   ├── auth.controller.js
│   │   └── transaction.controller.js
│   ├── middleware/
│   │   └── auth.middleware.js
│   ├── models/
│   │   ├── account.model.js
│   │   ├── blackList.model.js
│   │   ├── ledger.model.js
│   │   ├── transaction.model.js
│   │   └── user.model.js
│   ├── routes/
│   │   ├── account.routes.js
│   │   ├── auth.routes.js
│   │   └── transaction.routes.js
│   ├── services/
│   │   └── email.service.js
│   └── app.js
├── server.js
├── package.json
└── package-lock.json
```

## Prerequisites

- Node.js 18 or newer
- MongoDB (local installation or MongoDB Atlas)
- npm

## Installation

Clone the repository:

```bash
git clone https://github.com/ankurdotio/backend-ledger.git
cd backend-ledger
```

Install dependencies:

```bash
npm install
```

## Environment Variables

Create a `.env` file in the root directory:

```env
MONGO_URI=mongodb://localhost:27017/backend-ledger
JWT_SECRET=your_secure_jwt_secret
```

Configure any additional environment variables required by your email service.

## Running the Server

Start the application:

```bash
npm start
```

For development with Nodemon:

```bash
npm run dev
```

The API runs at:

```text
http://localhost:3000
```

## API Documentation

### Health Check

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Check API availability |

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Authenticate a user |
| POST | `/api/auth/logout` | Log out and blacklist the token |

### Accounts

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/accounts` | Create an account |
| GET | `/api/accounts` | Retrieve user accounts |
| GET | `/api/accounts/balance/:accountId` | Retrieve an account balance |

### Transactions

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/transactions` | Create a transaction |
| POST | `/api/transactions/system/initial-funds` | Add initial funds (system user only) |

Most account and transaction endpoints require authentication.

### Authentication Header

JWT tokens can be supplied through an HTTP-only cookie or the Authorization header:

```http
Authorization: Bearer <token>
```

## Ledger System

The application follows a ledger-based approach to maintain financial records.

Each ledger entry contains:

| Field | Description |
|---|---|
| `account` | Associated account |
| `amount` | Transaction amount |
| `transaction` | Associated transaction |
| `type` | `CREDIT` or `DEBIT` |

Ledger entries are immutable. Update and delete operations are restricted to preserve transaction history and maintain financial consistency.

## Data Models

- **User** – Stores application user information and authentication credentials.
- **Account** – Represents an account owned by a user, including its status.
- **Transaction** – Records financial transfers, transaction status, and idempotency information.
- **Ledger** – Stores individual debit and credit entries associated with accounts and transactions.
- **Blacklist** – Maintains revoked JWT tokens to prevent their reuse.

## Scripts

| Command | Description |
|---|---|
| `npm start` | Start the server |
| `npm run dev` | Start the server using Nodemon |
| `npm test` | Test script (if configured) |

## Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a pull request.

## License

This project is licensed under the ISC License.
