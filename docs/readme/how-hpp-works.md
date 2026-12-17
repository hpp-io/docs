---
description: How the HPP networks, the HPP Stack, and the HPP token fit together
---

# How HPP Works

HPP is a set of networks and products that let AI agents and applications pay, run inference, compute, record state, and deploy services as one continuous flow. This page explains how the pieces connect.

### 1. Networks

**HPP Mainnet** is an Ethereum Layer 2 built on the Arbitrum Nitro Stack. State transitions and dispute resolution anchor to Ethereum, and AnyTrust keeps transaction data available at low cost. It is fully EVM-compatible, uses ETH as its gas token, and runs with [Conduit](https://www.conduit.xyz/) as its Rollup-as-a-Service provider.

**Base** is the first EVM-compatible network HPP is expanding to. The HPP token can be [bridged to Base](/community/bridge) today, and the products of the HPP Stack follow in stages, with a current target of Q1 2027 for the first group.

### 2. The HPP Stack

An agent's work moves through the stack like this:

1. **Pay** — [x402](/x402) completes a payment per call with a single signature. [Smart Wallet](/smart-accounts) holds the funds and enforces the agent's spending limit onchain.
2. **Infer** — [HPP Router](/hpp-router) sends each request to a suitable LLM.
3. **Compute** — [Noösphere](/noosphere) lets a smart contract request off-chain computation and settles and verifies the result onchain.
4. **Record** — [HPPLite](/readme/hpplite) records the application's data changes in order and anchors them onchain.
5. **Deploy** — [somaro](https://somaro.ai) lets the agent publish the finished service itself, with no human account. [HPP Hub](/hub) is where people build apps by describing them.

### 3. A sovereign rollup for each service

HPPLite is the center of the stack. An app chain anchors to its L2, and an L2 anchors to L1. In the same way, each HPPLite service anchors the state of its own database to a parent chain, which today is HPP Mainnet. The service gets an ordered, verifiable history without running a separate chain or node.

Services deployed on somaro run on HPPLite, so their changes are recorded this way with nothing extra required from the app or the agent.

### 4. The HPP token

HPP pays for HPP services, is staked for usage credits and season rewards, and carries voting power in the [HPP DAO](/community/hpp-dao). It is not used for gas. See [Tokenomics](/community/tokenomics).

### 5. Ecosystem partners

HPP’s architecture is co-developed and secured in collaboration with partners including BitGo, Conduit, Orbiter Finance, Aergo, AQT, Booost, and W3DB.

_Holding AERGO or AQT? See the_ [_Migration Guide_](/community/migration-guide) _to convert them to HPP._
