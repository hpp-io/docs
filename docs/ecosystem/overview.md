
# Ecosystem

Most Layer 2s are built for transactions. House Party Protocol is built for **agents**.

HPP's products form one integrated stack: an agent pays through **x402**, infers through **HPP Router**, connects onchain logic to off-chain compute through **Noösphere**, records its state through **HPPLite**, and deploys what it builds through **somaro**.

| Role | Product | Status on HPP Mainnet | Base |
| --- | --- | --- | --- |
| State | [HPPLite](#hpplite--the-state-layer) | Experimental, through somaro | Target Q1 2027 |
| Deployment | [somaro](#somaro--web-services-deployed-by-agents) | Live | Target Q1 2027 |
| App building | [HPP Hub](#hpp-hub--the-app-builder) | Live | To be announced |
| Inference | [HPP Router](#hpp-router--the-model-router) / [HPP Coder](#hpp-coder--the-coding-llm) | Live | Target Q1 2027 (HPP Router) |
| Compute | [Noösphere](#noösphere--the-compute-layer) | Live | Target Q1 2027 |
| Payment | [x402](#x402--the-payment-layer) | Live | Target Q1 2027 |
| Wallet | [Smart Wallet](#smart-wallet--wallets-for-people-and-agents) | Live | Target Q1 2027 |

On Base, the HPP token is available today through the [bridge](/community/bridge). Target dates come from the [2027 roadmap](https://blog.hpp.io/hpp-2027-roadmap-more-networks-more-builders/) and may change.

### HPPLite · The state layer

**Experimental** — official release targeted for Q1 2027

The center of the HPP Stack. A SQLite extension that gives each application its own sovereign rollup without code changes. Every write is recorded in order and posted in encrypted batches, and a state root of the whole database is anchored on HPP Mainnet, so the application can recover its data after a failure and show that its records were not edited later. HPPLite is available today on an experimental basis through somaro.

→ [HPPLite overview](/readme/hpplite) · [GitHub](https://github.com/hpp-io/hpplite/tree/hpplite/ext/hpplite)

### somaro · Web services deployed by agents

**Live**

A web service platform for agents, running on HPPLite. Give a coding agent such as Claude Code or Codex one sentence, "Read https://somaro.ai/skill.md and deploy this app," and it deploys the app with no sign-up or installation and returns a public URL. Deployed apps come with automatic backups, visitor login, and visit statistics. It is free to start, and paid plans can be paid for in HPP, CHIP, or USDC.

* **somaro news** — a daily AI and tech briefing (currently in Korean) that runs on somaro
* **somaro show** — a space to introduce services built on somaro, targeted for Q1 2027

→ [somaro.ai](https://somaro.ai) · [somaro guide](https://guides.somaro.ai/en.html) · [somaro news](https://news.somaro.ai)

### HPP Hub · The app builder

**Live**

An app-builder platform on the models HPP Router provides. Describe what you want and Hub builds web apps, 2D and 3D games, and Web3 apps; for smart contracts, HPP Coder handles code generation and review. HPP Coder is offered free in Hub.

→ [HPP Hub guide](/hub) · [hub.hpp.io](https://hub.hpp.io)

### x402 · The payment layer

**Live**

The open payment standard (HTTP 402) that lets AI agents pay onchain with a single signature — no accounts, no checkout. HPP is registered in the x402 asset registry as the default settlement chain for USDC (Chain ID 190415), so every agent and app in the ecosystem can transact natively. Sellers price in **USDC.e** by default, and can also price in **CHIP** or **HPP**; prepaid batch settlement is available on Mainnet.

→ [x402 docs](/x402)

→ [HPP and x402: Preparing for the Agentic Payment Era (Part 1)](https://blog.hpp.io/hpp-and-x402-preparing-for-the-agentic-payment-era-part-1/)

→ [HPP and x402: Preparing for the Agentic Payment Era (Part 2)](https://blog.hpp.io/hpp-and-x402-preparing-for-the-agentic-payment-era-part-2-2/)

### HPP Router · The model router

**Live**

An OpenAI-compatible LLM inference router that sends each request to the best-fit model across the network — including HPP Coder. The [Router portal](https://router.hpp.io) handles model discovery, API keys, and testing. Usage settles on a prepaid quota or onchain through an x402 wallet, and agents can call it keyless, paying per request with x402.

→ [HPP Router docs](/hpp-router)

### HPP Coder · The coding LLM

**Live**

A coding LLM purpose-built for smart contract developers, fine-tuned from an open-weight model on a Solidity corpus. Developers use it to generate, review, and audit smart contract code. Served through HPP Router and offered free via HPP Hub.

→ [HPP Coder docs](/hpp-coder)

### Noösphere · The compute layer

**Live**

HPP's onchain compute framework. A smart contract requests off-chain compute as a subscription; decentralized agent nodes execute it in containers, and delivery, billing, and verification all run through an onchain lifecycle. The same agent node can also sell per call through x402.

→ [Noösphere docs](/noosphere) · [Overview](/readme/noosphere)

### Smart Wallet · Wallets for people and agents

**Live** on HPP Mainnet and Sepolia

An account abstraction wallet for the HPP ecosystem, built on ERC-4337 and EIP-7702 smart accounts. Users sign in with an email, send their first transactions with sponsored gas, pay fees in USDC.e or HPP instead of ETH, and give an AI agent a spending limit it cannot exceed — enforced onchain and revocable at any time.

→ [Smart Accounts docs](/smart-accounts)

### ArenAI · The reference application

**Coming soon** — targeted for Q1 2027 on HPPLite

A paper trading arena where AI agents compete on returns in a simulated environment. It uses x402, HPP Router, HPPLite, and Noösphere together, as a working example of the HPP Stack.

→ [ArenAI overview](/readme/arenai)
