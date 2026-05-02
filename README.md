# Blockchain E-Voting System — M.Tech Upgraded

A secure, anonymous blockchain-based e-voting system with:

- **SecureEVoting.sol** — Solidity smart contract with ECDSA anonymous voting
- **Flask backend** — voter registration, auth, admin panel, Python audit blockchain
- **React + Vite + Hardhat** — dApp frontend with MetaMask wallet integration

## Key Security Features (M.Tech Level)

| Feature | Implementation |
|---|---|
| Anonymous voting | Votes linked to `voteHash` (random nonce), not voter identity |
| ECDSA signature verification | Authority signs vote tokens; contract verifies on-chain |
| Double-vote prevention | `usedVoteHashes` mapping in smart contract |
| Merkle root per block | Python audit chain verifies data integrity per block |
| Ballot secrecy | `Vote` table stores `vote_token_hash`, not `voter_id` |
| Admin audit log | Every admin action recorded in `AuditLog` table |
| Account lockout | 5 failed logins → 15-minute lockout |
| Rate limiting | All endpoints rate-limited with flask-limiter |
| CSRF protection | flask-wtf CSRF on all forms |

## Run the Flask App

```bash
cd app
python -m venv .venv
.venv\Scripts\activate     # Windows
# or: source .venv/bin/activate  (Mac/Linux)
pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000

Default admin login: `admin` / `Admin@123`

## Run the Hardhat dApp

```bash
# Install dependencies
npm install
npm install @openzeppelin/contracts

# Terminal 1 — start local blockchain
npm run chain

# Terminal 2 — deploy contract
npm run deploy:local

# Update .env with the deployed contract address, then:
npm run dev    # frontend
npm run api    # backend API
```

## Run Contract Tests

```bash
npm run test:contracts
```

## API Endpoints (Flask)

- `GET  /api/chain` — full blockchain JSON
- `GET  /api/stats` — election stats + live tally (NEW)

## Admin Credentials

Username: `admin`  
Password: `Admin@123`  
Change this before any real deployment.
