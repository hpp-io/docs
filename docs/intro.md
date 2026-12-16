---
title: House Party Protocol
slug: /
---

# House Party Protocol

Until now, blockchains have been passive infrastructure for recording transactions between people. **House Party Protocol (HPP)** builds protocols and platforms for an economy where agents act and create value on their own.

The **HPP Stack** lets AI agents and applications pay, run inference, compute, record state, and deploy services. Together its products form an AI-native execution layer, and at the center is [**HPPLite**](/readme/hpplite), which gives each service its own sovereign rollup.

The stack is available today on **HPP Mainnet**, an Ethereum Layer 2, and is expanding to **Base** in 2027.

## The HPP Stack

| Role | Product | What it does |
| --- | --- | --- |
| State | [HPPLite](/readme/hpplite) | A dedicated sovereign rollup that records a service's data changes in order and anchors them onchain |
| Deployment | [somaro](/ecosystem/overview#somaro--web-services-deployed-by-agents) | A platform where agents deploy web services with no human account, running on HPPLite |
| App building | [HPP Hub](/hub) | An app builder for conversational apps, web apps, and games on HPP Router models |
| Inference | [HPP Router](/hpp-router) | An inference router that sends each request to a suitable LLM |
| Compute | [Noösphere](/noosphere) | Lets smart contracts request off-chain computation, with settlement and verification onchain |
| Payment | [x402](/x402) | Per-call payment that an agent completes with a single signature and no account |
| Wallet | [Smart Wallet](/smart-accounts) | An account abstraction wallet with email sign-up for people and onchain spending limits for agents |

See the [Ecosystem overview](/ecosystem/overview) for the status of each product.

## Why HPP?

AI agents have become both suppliers and consumers of services in their own right, yet most infrastructure still assumes a human is in the loop. Payment requires an account and a card, trust depends on reputation, and execution assumes human oversight. HPP closes these three gaps — **payment, trust, and execution** — with one integrated stack.

For what agents build to become real services, two more things are needed: an application's state has to persist in a verifiable form, and an agent has to be able to deploy the application itself. HPPLite covers the first and somaro the second.

HPP's technical foundation combines two track records: **Blocko**, which has built enterprise blockchain since 2014 and runs mission-critical, national-scale systems on its Aergo Enterprise platform, and **Aergo**, a public chain in production since 2019.

## Networks

| Network | Available now | Planned |
| --- | --- | --- |
| **HPP Mainnet** (Ethereum L2) | The HPP Stack, HPP staking and governance | HPPLite official release (target Q1 2027) |
| **Base** | The HPP token, [bridged from Ethereum](/community/bridge) | x402, Smart Wallet, Noösphere, HPP Router, HPPLite, and somaro (target Q1 2027); HPP Hub to be announced |

HPP Mainnet is fully EVM-compatible, built on the Arbitrum Nitro Stack with AnyTrust for data availability. Network fees on both HPP Mainnet and Base are paid in ETH; the HPP token is not used for gas.

HPP is the same token on every network. HPP on Base is minted only against HPP deposited in the bridge on Ethereum, so the total supply does not change. Contract addresses for each network are on the [Token Address](/getting-started/hpp-contracts) page.

## 2027 roadmap

| Stage | Timing | Highlights |
| --- | --- | --- |
| Foundation | Q4 2026 (delivered) | HPPLite public repository; somaro launched with payments in HPP, CHIP, and USDC; somaro news published daily; HPP bridging to Base through Superbridge; Staking Season 4 started |
| Expand | Q1 2027 | HPPLite official release; ArenAI on HPPLite; somaro show launch; Base support for x402, Smart Wallet, Noösphere, HPP Router, HPPLite, and somaro |
| Open | Q2 2027 | Deploying HPP Hub apps on somaro and HPPLite and introducing them on somaro show; Staking Season 5 |
| Grow | H2 2027 | CHIP support pilot for selected services listed on somaro show; ongoing somaro development; three-month staking seasons (Season 6 and Season 7) |

_2027 dates are current targets and may change. Changes are announced in advance through HPP's_ [_official channels_](/community/official-links)_. Details are in the_ [_2027 roadmap post_](https://blog.hpp.io/hpp-2027-roadmap-more-networks-more-builders/)_._

## Get started

* **Connect a wallet:** [Network Information](/getting-started/network-information) and [Connect to HPP](/getting-started/connect-to-hpp)
* **Move tokens:** [Bridge](/community/bridge) to HPP Mainnet or Base
* **Build:** [Deploy a Smart Contract](/building-on-hpp/deploy-a-smart-contract) with the Ethereum tools and frameworks you already use
* **Read more:** [What's in Whitepaper 2.1](https://blog.hpp.io/hpp-whitepaper-2-1/) and the full [HPP Whitepaper v2.1 (PDF)](https://paper.hpp.io/HPP_Whitepaper_v2.1_EN.pdf)
