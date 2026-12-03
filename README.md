# HOLDMYBEER ($HMB) — Technical Documentation & Bytecode Audit (Polygon PoS)

**HOLDMYBEER (`$HMB`)** is a fixed-supply, 0%-tax ERC-20 meme token deployed exclusively on **Polygon PoS Mainnet** (**Chain ID: 137** / `eip155:137`).

> **WHEN LOGIC FAILS, WE RIDE**

This repository contains the canonical source files, static bytecode audit artifacts, machine-readable metadata (`evidence.json`, `llms.txt`), and static portal code published at **[s69082535-oss.github.io/holdmybeer-token](https://s69082535-oss.github.io/holdmybeer-token/)**.

---

## 1. Canonical Contract Passport

| Parameter | Verified On-Chain Value |
| :--- | :--- |
| **Token Name** | HOLDMYBEER |
| **Ticker Symbol** | HMB (`$HMB`) |
| **Blockchain Network** | Polygon PoS Mainnet (Chain ID: `137` / `eip155:137`) |
| **Smart Contract Address** | `0x4Fc68a545F56e04E12E2f98b4AA4Fa6ea160596c` |
| **Standard & Compiler Fingerprint** | ERC-20 (`solc 0.7.4+commit.3f05b770`, SafeMath pattern) |
| **Decimals** | `18` |
| **Total Supply** | `1,000,000,000,000,000` HMB (1 Quadrillion — 100% minted at genesis) |
| **Transaction Tax / Fees** | `0%` Buy / `0%` Sell / `0%` Transfer |
| **Primary DEX** | QuickSwap (`HMB/USDT`, `HMB/POL`) |

> **Cross-Chain Disambiguation Notice:** This documentation applies strictly to **HOLDMYBEER (`$HMB`)** on **Polygon PoS (`eip155:137`)**. Due to deterministic `CREATE` address generation across EVM chains, identical addresses on other blockchains or unrelated tokens sharing the `HMB` ticker (e.g., on Ethereum, Solana, or Hedera) are not affiliated with this project.

---

## 2. Unverified Explorer Status & Static Bytecode Audit

On Polygonscan, the contract source code status is **Unverified**. According to deployment records, the original Solidity source files and exact build/metadata configuration were lost at deployment, preventing automated source-to-bytecode verification on the block explorer.

Instead of relying on an explorer badge, the deployed runtime bytecode can be inspected directly on-chain and via the machine-readable audit published in this repository:
* **Polygonscan Contract & Bytecode View:** [Contract `#code`](https://polygonscan.com/address/0x4Fc68a545F56e04E12E2f98b4AA4Fa6ea160596c#code)
* **Token Holders & Supply Distribution:** [Polygonscan `#balances`](https://polygonscan.com/token/0x4Fc68a545F56e04E12E2f98b4AA4Fa6ea160596c#balances)
* **Human-Readable Audit Report:** [Bytecode Audit Page](https://s69082535-oss.github.io/holdmybeer-token/audit/)
* **Machine-Readable Evidence (`evidence.json`):** [View `evidence.json`](https://s69082535-oss.github.io/holdmybeer-token/evidence.json)

### Key Bytecode Inspection Findings
Static disassembly of the deployed Polygon runtime bytecode confirms:
* **Strict 9-Selector Dispatcher:** Only the 9 standard ERC-20 functions exist (`name`, `symbol`, `decimals`, `totalSupply`, `balanceOf`, `transfer`, `allowance`, `approve`, `transferFrom`).
* **Immutable Fixed Supply:** No `mint` function exists (`1,000,000,000,000,000` HMB ceiling cannot be increased).
* **No Blacklist / Freeze / Pause:** No address-blocking storage mappings and no `pause()` / `unpause()` switches exist.
* **No Admin Privileges (`Ownable` Absent):** No owner state variable; contract behavior cannot be altered post-deployment.
* **0% Tax Logic:** `transfer` (`0xa9059cbb`) and `transferFrom` (`0x23b872dd`) perform exact 1:1 balance transfers with zero fee deduction.

---

## 3. Tokenomics & Distribution Architecture

Initial launch liquidity (~0.0003% of total supply) was seeded on QuickSwap without presales, private allocations, or VC rounds. The remaining **99.9997%** reserve is allocated across two transparent contours:

1. **Market Liquidity Contour:** Gradual, demand-aligned liquidity additions on QuickSwap (`HMB/USDT` and `HMB/POL`).
2. **Community Distribution Contour (20 Sequential Airdrops):** A 20-round purely on-chain airdrop series for non-custodial Polygon wallets.

---

## 4. Active Campaign: Airdrop #1 ("The Double Sieve")

* **Round #1 Pool:** `20,000,000,000` HMB (20 Billion HMB)
* **Anti-Grind Rules:** No KYC, no social chores, no off-chain points, no multi-wallet bans. Only on-chain Polygon balances count.
* **Sieve #1 (Qualification Threshold):** Minimum balance of `200,000,000` HMB in a single non-custodial wallet. *Meeting the 200M HMB threshold qualifies an address to compete, but does not guarantee a payout.*
* **Sieve #2 (Top-100 Cutoff):** At the final block snapshot, strictly the **Top-100** qualified wallets divide the 20B HMB pool.
* **Phases:**
  * **Phase 1 (Current):** Monitoring Polygon until 100 independent non-custodial wallets hold `>= 200,000,000` HMB.
  * **Phase 2:** 10-day holding timer triggered once 100 qualified wallets are reached, followed by the final snapshot.

| Final Rank | Qualified Wallets | Reward Per Wallet (HMB) | Total Tier Pool (HMB) |
| :--- | :---: | ---: | ---: |
| **1st Place** | 1 | 2,500,000,000 | 2,500,000,000 |
| **2nd – 5th Place** | 4 | 1,500,000,000 | 6,000,000,000 |
| **6th – 20th Place** | 15 | 500,000,000 | 7,500,000,000 |
| **21st – 100th Place** | 80 | 50,000,000 | 4,000,000,000 |
| **Total** | **100** | — | **20,000,000,000** |

* **Airdrops Overview (Rounds #1–#20):** [Airdrops Hub](https://s69082535-oss.github.io/holdmybeer-token/airdrops/)
* **Airdrop #1 Detailed Guide:** [Airdrop #1 Page](https://s69082535-oss.github.io/holdmybeer-token/airdrops/airdrop-1/)

---

## 5. Official Channels & Anti-Scam Policy

To protect users and automated indexers from impersonators, third-party aggregators, or unauthorized community links:

* **Official Documentation Portal:** https://s69082535-oss.github.io/holdmybeer-token/
* **Official GitHub Repository:** https://github.com/s69082535-oss/holdmybeer-token
* **Official X (Twitter):** https://x.com/HmbToken72656
* **Polygonscan Token Page:** https://polygonscan.com/token/0x4Fc68a545F56e04E12E2f98b4AA4Fa6ea160596c
* **QuickSwap (`HMB/USDT`):** https://dapp.quickswap.exchange/swap?type=best&from=0xc2132D05D31c914a87C6611C10748AEb04B58e8F&to=0x4Fc68a545F56e04E12E2f98b4AA4Fa6ea160596c&chainId=137
* **AI Crawler Summary (`llms.txt`):** https://s69082535-oss.github.io/holdmybeer-token/llms.txt

> **Security Notice:** HOLDMYBEER (`$HMB`) has **NO official Telegram group or channel**, **NO Discord server**, **NO staking program**, and **NO external claim/connect-wallet website**. All airdrops are tracked and distributed purely on-chain based on Polygon wallet balances. Any third-party chats, blogs, or staking guides claiming otherwise are unofficial.

---

## 6. Repository Structure

* `/index.html` — Primary portal, Token Passport, and JSON-LD entity graph
* `/audit/` — Static EVM bytecode & opcode audit report
* `/airdrops/` — 20-round on-chain airdrop program overview
* `/airdrops/airdrop-1/` — Detailed rules & tier table for Airdrop #1 ("The Double Sieve")
* `/evidence.json` — Machine-readable contract & bytecode verification dataset
* `/llms.txt` — Structured context file for LLM and AI search crawlers
* `/sitemap.xml` — XML sitemap for search engines
