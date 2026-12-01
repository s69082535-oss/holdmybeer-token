# HOLDMYBEER ($HMB) — Official Polygon PoS Documentation & Bytecode Audit

**HOLDMYBEER (`$HMB`)** is a decentralized, fixed-supply ERC-20 meme asset deployed exclusively on the **Polygon PoS** blockchain (**Chain ID: 137** / `eip155:137`).

> **WHEN LOGIC FAILS, WE RIDE**

---

## 1. Canonical Technical Specification

| Parameter | Verified On-Chain Value |
| :--- | :--- |
| **Token Name** | HOLDMYBEER |
| **Ticker Symbol** | HMB (`$HMB`) |
| **Blockchain Network** | Polygon PoS Mainnet (Chain ID: `137`) |
| **Smart Contract Address** | `0x4Fc68a545F56e04E12E2f98b4AA4Fa6ea160596c` |
| **Standard & Compiler** | ERC-20 (`solc 0.7.4+commit.3f05b770`, OpenZeppelin SafeMath pattern) |
| **Decimals** | `18` |
| **Total Supply** | `1,000,000,000,000,000` HMB (1 Quadrillion — 100% minted at genesis) |
| **Transaction Tax / Fees** | `0%` Buy / `0%` Sell / `0%` Transfer |
| **Primary DEX** | QuickSwap (`HMB/USDT`, `HMB/POL`) |

> **Network Disambiguation Notice:** This repository strictly documents the **HOLDMYBEER (`$HMB`)** asset on **Polygon PoS (`eip155:137`)**. Due to deterministic `CREATE` address derivation in EVM networks, identical contract addresses on unrelated chains do not represent this project.

---

## 2. Explorer Verification Status & Static Bytecode Audit

On Polygonscan, the contract source code displays as **Unverified**. According to deployment records, this occurred solely because the original compiler metadata JSON was lost during deployment, preventing automated source-to-bytecode hash matching on the explorer.

To provide full transparency without relying on explorer badges, a static EVM bytecode and opcode audit is published in this repository:
- **Human-Readable Audit Report:** [Bytecode Audit Page](https://s69082535-oss.github.io/holdmybeer-token/audit/)
- **Machine-Readable Audit File:** [`evidence.json`](https://s69082535-oss.github.io/holdmybeer-token/evidence.json)

### Bytecode Inspection Findings
Static disassembly of the deployed Polygon runtime bytecode confirms:
- **Dispatcher:** Exactly **9 standard ERC-20 function selectors** (`name`, `symbol`, `decimals`, `totalSupply`, `balanceOf`, `transfer`, `allowance`, `approve`, `transferFrom`).
- **No Mint Function:** Supply is permanently fixed at 1,000,000,000,000,000 HMB.
- **No Blacklist / Freeze:** No address-blocking storage mappings or transfer restrictions exist.
- **No Trading Pause:** No `pause()` / `unpause()` circuit-breaker logic exists.
- **No Admin Privileges (`Ownable` Absent):** The contract has no owner state variable and cannot be modified post-deployment.
- **0% Transfer Tax:** Opcode analysis of `transfer` (`0xa9059cbb`) and `transferFrom` (`0x23b872dd`) confirms exact 1:1 balance updates with zero fee deduction.

---

## 3. Two-Pillar Tokenomics (Dual Distribution Engine)

At launch, minimal initial liquidity (~0.0003% of total supply) was placed on QuickSwap to establish an open market entry point and deter launch-minute sniper bots, with zero presales, private rounds, or VC allocations. The remaining **99.9997%** distribution reserve is routed exclusively through two transparent pillars:

1. **Market Liquidity Contour:** Gradual, demand-aligned liquidity additions to QuickSwap (`HMB/USDT` and `HMB/POL`) supporting organic market depth.
2. **Community Distribution Contour (20 Sequential Airdrops):** A long-term series of 20 pure on-chain airdrop rounds for non-custodial token holders.

---

## 4. Active Campaign: Airdrop #1 ("The Double Sieve")

- **Total Round #1 Pool:** `20,000,000,000` HMB (20 Billion HMB)
- **Anti-Grind Rules:** No KYC, no social tasks, no off-chain points, no bans for multiple wallets. Only on-chain Polygon balances count.
- **Sieve #1 (Qualification Ticket):** Minimum balance of `200,000,000` HMB in a single non-custodial wallet. *Holding 200M HMB qualifies an address to compete, but does not guarantee a payout.*
- **Sieve #2 (Top-100 Cutoff):** At the final snapshot, strictly the **Top-100** qualified wallets by HMB balance divide the 20B HMB pool.
- **Execution Phases:**
  - **Phase 1 (Current):** Network readiness monitoring — awaiting 100 independent non-custodial wallets holding `>= 200,000,000` HMB.
  - **Phase 2:** 10-day holding timer triggered upon reaching 100 qualified holders, followed by the final block snapshot.

| Final Rank | Qualified Wallets | Reward Per Wallet (HMB) | Total Tier Pool (HMB) |
| :--- | :---: | ---: | ---: |
| **1st Place** | 1 | 2,500,000,000 | 2,500,000,000 |
| **2nd – 5th Place** | 4 | 1,500,000,000 | 6,000,000,000 |
| **6th – 20th Place** | 15 | 500,000,000 | 7,500,000,000 |
| **21st – 100th Place** | 80 | 50,000,000 | 4,000,000,000 |
| **Total** | **100** | — | **20,000,000,000** |

Full roadmap of Rounds #1–#20: [Airdrops Hub](https://s69082535-oss.github.io/holdmybeer-token/airdrops/)

---

## 5. Official Canonical Resources

* **Official Documentation Portal:** https://s69082535-oss.github.io/holdmybeer-token/
* **Polygonscan Tracker:** https://polygonscan.com/token/0x4Fc68a545F56e04E12E2f98b4AA4Fa6ea160596c
* **QuickSwap (HMB/USDT):** https://dapp.quickswap.exchange/swap?type=best&from=0xc2132D05D31c914a87C6611C10748AEb04B58e8F&to=0x4Fc68a545F56e04E12E2f98b4AA4Fa6ea160596c&chainId=137
* **Official X (Twitter):** https://x.com/HmbToken72656
* **Machine-Readable Audit (`evidence.json`):** https://s69082535-oss.github.io/holdmybeer-token/evidence.json
* **AI Crawler Summary (`llms.txt`):** https://s69082535-oss.github.io/holdmybeer-token/llms.txt
