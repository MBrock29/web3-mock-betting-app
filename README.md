# Web3 Mock Betting App

A full-stack decentralized betting application built to demonstrate proficiency in **React/Next.js** and **Web3/Ethereum development**. Users can connect their wallet, deposit test ETH, and place bets on Premier League match outcomes with real-time blockchain transaction tracking.

> **Note:** This is a demonstration project using testnet (Sepolia) for educational and portfolio purposes only.

![Next.js](https://img.shields.io/badge/Next.js-14.2-black?logo=next.js)
![Solidity](https://img.shields.io/badge/Solidity-0.8.19-363636?logo=solidity)
![Ethereum](https://img.shields.io/badge/Ethereum-Sepolia-3C3C3D?logo=ethereum)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.4-06B6D4?logo=tailwindcss)

## Features

- **Wallet Integration** - Connect via MetaMask, WalletConnect, or other providers using RainbowKit
- **Deposit/Withdraw** - Manage betting balance through smart contract interactions
- **Live Betting** - Place bets on 10 Premier League fixtures with dynamic odds
- **Odds Display** - Toggle between fractional (UK) and decimal (EU) odds formats
- **Transaction Tracking** - Real-time confirmation status with Etherscan links
- **Responsive Design** - Mobile-first UI built with TailwindCSS

## Tech Stack

### Frontend

- **Framework:** Next.js 14 (React 18, App Router)
- **Styling:** TailwindCSS
- **Web3 Libraries:**
  - [wagmi](https://wagmi.sh/) - React hooks for Ethereum
  - [RainbowKit](https://www.rainbowkit.com/) - Wallet connection UI
  - [ethers.js](https://docs.ethers.org/) - Contract interaction
  - [Alchemy SDK](https://www.alchemy.com/) - Blockchain data queries

### Smart Contracts

- **Language:** Solidity 0.8.19
- **Framework:** [Foundry](https://book.getfoundry.sh/) (Forge, Anvil)
- **Network:** Sepolia Testnet

## Project Structure

```text
web3-mock-betting-app/
├── frontend/                   # Next.js application
│   ├── src/app/
│   │   ├── components/         # React components (Header, Odds, etc.)
│   │   ├── config/             # Wagmi/Web3 configuration
│   │   ├── utils/              # Helper functions
│   │   ├── page.js             # Main betting interface
│   │   ├── layout.js           # Root layout with providers
│   │   └── AppContext.js       # Global state management
│   └── alchemy.js              # Contract config & ABI
├── src/
│   └── Game.sol                # Betting smart contract
├── script/
│   └── DeployGame.sol          # Deployment script
└── foundry.toml                # Foundry configuration
```

## Getting Started

### Prerequisites

- Node.js 18+
- A Web3 wallet (MetaMask recommended)
- Sepolia test ETH ([Faucet](https://sepoliafaucet.com/))

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/yourusername/web3-mock-betting-app.git
   cd web3-mock-betting-app
   ```

2. **Install frontend dependencies**

   ```bash
   cd frontend
   npm install
   ```

3. **Set up environment variables**

   ```bash
   cp .env.example .env.local
   ```

   Add your Alchemy API key and WalletConnect project ID.

4. **Run the development server**

   ```bash
   npm run dev
   ```

5. **Open** [http://localhost:3000](http://localhost:3000)

### Smart Contract Development

The contract is already deployed to Sepolia. To deploy your own:

```bash
# Build the contract
forge build

# Deploy to Sepolia
forge script script/DeployGame.sol:DeployGame --rpc-url $SEPOLIA_RPC_URL --private-key $PRIVATE_KEY --broadcast
```

## How It Works

1. **Connect Wallet** - Click the RainbowKit connect button and select your wallet
2. **Deposit ETH** - Convert test ETH to betting credits (0.1 ETH = 1000 credits)
3. **Place Bet** - Enter amount and click on Home Win (1), Draw (X), or Away Win (2)
4. **Confirm Transaction** - Approve the transaction in your wallet
5. **View Result** - See match outcome and updated balance after confirmation

## Smart Contract

The `Game.sol` contract handles:

- Player balance management via a mapping
- Deposit/withdrawal functions
- Three betting functions (`betHomeTeam`, `betDraw`, `betAwayTeam`)
- On-chain result determination
- Event emission for transaction tracking

**Deployed Contract:** [`0xB4E5710a8329EE5b6c34B18Bbb848e3A2d74ed47`](https://sepolia.etherscan.io/address/0xB4E5710a8329EE5b6c34B18Bbb848e3A2d74ed47) (Sepolia)

## Skills Demonstrated

- **React/Next.js** - Component architecture, hooks, context API, SSR
- **Web3 Integration** - Wallet connection, contract reads/writes, transaction lifecycle
- **Solidity** - State management, mappings, modifiers, events, payable functions
- **Modern Tooling** - Foundry, wagmi v2, TailwindCSS, ESLint
- **UX Patterns** - Loading states, toast notifications, responsive design

## License

This project is for demonstration purposes only.

---

Built by MBrock29.eth | [LinkedIn](https://www.linkedin.com/in/michael-brock-48909998/)
