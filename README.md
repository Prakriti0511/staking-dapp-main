# **README.md**

```md
# 🚀 Token Staking DApp — Stake Tokens & Earn Rewards (Next.js + Solidity + WAGMI)

Welcome to the **Token Staking DApp**, a decentralized application that allows users to **stake ERC-20 tokens**, **earn rewards**, and optionally participate in an **ICO token sale**.  
This project is built using **Next.js**, **Solidity**, **WAGMI**, **Ethers.js**, and can be deployed on **any EVM-compatible blockchain** (Ethereum, Polygon, Avalanche, BSC, Arbitrum, etc.)

This README provides a **simple beginner-friendly setup guide** to run the project on your system.

---

# 📌 **Features**
- 🔗 Connect wallet using RainbowKit  
- 💰 Stake ERC-20 Tokens  
- 💸 Withdraw / Unstake tokens  
- 🎁 Claim staking rewards  
- 🪙 ICO Token Sale (optional)  
- 📊 Admin dashboard  
- 🌐 Deployable on ANY blockchain  
- 🛠 Built with Next.js 13, WAGMI v0.6, Ethers v5

---

# 📂 **Project Structure**

```

staking-dapp/
│
├── contracts/         # Solidity smart contracts
├── public/            # Images, token logo, static assets
├── src/
│   ├── pages/         # Next.js pages
│   ├── components/    # Reusable UI components
│   ├── contexts/
│   ├── styles/
│   ├── utils/
│   └── abi/           # Contract ABI files
│
├── .env.local         # Environment variables
├── package.json
└── README.md

````

---

# 🧰 **Prerequisites (Install These First)**

### ✔ **1. VS Code**
Download: https://code.visualstudio.com/download

### ✔ **2. Node.js (v18 or above)**
Download: https://nodejs.org/en/download  
Required versions:
- **Node.js: 18.17.1+**
- **NPM: 8.19.0+**

Check installed version:
```bash
node -v
npm -v
````

### ✔ **3. MetaMask Wallet**

Install extension: [https://metamask.io/](https://metamask.io/)

### ✔ **4. RPC Provider (ANKR)**

Create free RPC URL: [https://www.ankr.com/rpc/](https://www.ankr.com/rpc/)

---

# 🚀 **Beginner-Friendly Setup Guide**

Follow these steps exactly:

---

## **1️⃣ Download the Source Code**

Either clone or download the repo:

```bash
git clone <YOUR_REPO_URL>
cd staking-dapp
```

If you downloaded a ZIP file, extract it and open it in VS Code.

---

## **2️⃣ Install Project Dependencies**

Run:

```bash
npm install
```

This installs:

* Next.js
* WAGMI
* Ethers.js
* RainbowKit
* React Icons
* HeadlessUI
* Formspree

---

## **3️⃣ Create Environment Variables**

Create a file in the root project:

```
.env.local
```

Paste the following:

```
# STAKING DAPP ADDRESS
NEXT_PUBLIC_STAKING_DAPP=

# ICO ADDRESS
NEXT_PUBLIC_TOKEN_ICO=

# TOKEN ADDRESSES
NEXT_PUBLIC_DEPOSIT_TOKEN=
NEXT_PUBLIC_REWARD_TOKEN=
NEXT_PUBLIC_TOKEN_LOGO=https://gateway.pinata.cloud/ipfs/QmXTwJ2GgxbWET7uxyKaidT2isPF83YhQP77acskvZbCGu

# ADMIN
NEXT_PUBLIC_ADMIN_ADDRESS=

# CHAIN CONFIG (Example: Ethereum Holesky)
NEXT_PUBLIC_CURRENCY=ETH
NEXT_PUBLIC_CHAIN_ID=17000
NEXT_PUBLIC_NETWORK_NAME=Holesky
NEXT_PUBLIC_NETWORK_DECIMALS=18
NEXT_PUBLIC_NETWORK=holesky

# RPC
NEXT_PUBLIC_HOLESKY_RPC_URL=https://rpc.ankr.com/eth_holesky

# EXPLORERS
NEXT_PUBLIC_ADDRESS_EXPLORER=https://holesky.etherscan.io/address/
NEXT_PUBLIC_TOKEN_EXPLORER=https://holesky.etherscan.io/token/
NEXT_PUBLIC_EXPLORER=https://holesky.etherscan.io/

# FORMSPREE (optional)
NEXT_PUBLIC_FORMSPREE_API=
```

> ⚠️ Replace all empty `=` values with your real contract addresses.

---

## **4️⃣ Deploy Smart Contracts (Remix or Hardhat)**

You can deploy contracts using:

### **Option A — Remix IDE (Beginner Friendly)**

Open: [https://remix-project.org/](https://remix-project.org/)

Steps:

1. Paste your Solidity contracts
2. Compile
3. Deploy on **Holesky testnet** (or any testnet)
4. Copy deployed contract addresses
5. Paste them into `.env.local`

### **Option B — Hardhat (Advanced)**

You can also use Hardhat for deployment.

---

## **5️⃣ Add RPC to MetaMask**

Example: **Ethereum Sepolia RPC**

```
Network: Sepolia Testnet
RPC: https://rpc.ankr.com/eth_holesky
Chain ID: 11155111
Currency: ETH
Explorer: https://holesky.etherscan.io/
```

---

## **6️⃣ Start the Development Server**

Run:

```bash
npm run dev
```

Your DApp runs at:

```
http://localhost:3000
```

---

# 🎯 **How to Use the DApp**

### ✔ Connect Wallet

Click **Connect Wallet** (MetaMask popup will open)

### ✔ Stake Tokens

1. Enter amount
2. Approve token
3. Stake tokens

### ✔ Unstake / Withdraw

Withdraw the tokens you staked.

### ✔ Claim Rewards

If the contract distributes rewards, you’ll see them in the UI.

### ✔ Admin Panel

If your wallet is the admin, you’ll see:

* Update staking duration
* Update reward rate
* Pause/unpause staking

---

# 🌐 **Deployment (Vercel)**

Deploying on Vercel is simple:

1. Push your code to GitHub
2. Go to [https://vercel.com](https://vercel.com)
3. Import project
4. Add your `.env.local` values in Vercel → Project Settings → Environment Variables
5. Deploy

---

# 🛠 **Troubleshooting**

| Issue                          | Cause                    | Fix                           |
| ------------------------------ | ------------------------ | ----------------------------- |
| Wallet not connecting          | Incorrect chain ID       | Check `.env.local`            |
| Contract functions not working | Wrong contract address   | Replace with deployed address |
| ABI missing                    | You forgot to paste ABIs | Add ABI JSON in `/src/abi/`   |
| RPC errors                     | ANKR rate limit          | Use another RPC               |

---

# ❤️ **Credits**

Project inspired by **Daulat Hussain — The Blockchain Coders**
YouTube: [https://www.youtube.com/@daulathussain](https://www.youtube.com/@daulathussain)
Official Site: [https://www.theblockchaincoders.com](https://www.theblockchaincoders.com)

---

# 📜 **License**

This project is for educational and development use.
Feel free to modify and build on top of it!

```
