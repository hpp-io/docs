---
title: Bridge
description: Move HPP and other tokens between Ethereum, HPP Mainnet, and Base
---

# Bridge

HPP is issued on Ethereum and reaches other networks through each network's canonical (native) bridge. The bridge locks tokens on Ethereum and mints the same amount on the destination network, so the total supply of HPP does not change.

## Choose a route

| Route | Bridge | Tokens | To the network | Back to Ethereum |
| --- | --- | --- | --- | --- |
| Ethereum ↔ **HPP Mainnet** | [Arbitrum Bridge](https://bridge.arbitrum.io/?destinationChain=hpp-mainnet&sourceChain=ethereum) | HPP, ETH, USDC | Minutes | About 1 day |
| Ethereum ↔ **Base** | [Superbridge](https://superbridge.app/?fromChainKey=eth&fromTokenAddress=0xe33fbE7584EB79e2673abe576B7AC8C0De62565c&toChainKey=base&toTokenAddress=0xE9BB73eD2EC7B9F0BE463ce8aF24f2cF0ae7CCE6) | HPP | Minutes | Several days |

Times are estimates. The bridge shows the current estimate before you confirm.

**Which network do you need?** Products of the HPP Stack, HPP staking, and governance run on **HPP Mainnet** today. On **Base**, the HPP token is available now, and HPP products are targeted to follow from Q1 2027. See [Networks](/#networks).

## Before you start

* **Keep ETH for fees.** You need ETH on Ethereum to bridge. Both HPP Mainnet and Base also use ETH for network fees, so you need a little ETH there to send tokens after they arrive.
* **Check the token address.** Compare the token in the bridge with the [Token Address](/getting-started/hpp-contracts) page.
* **Add HPP Mainnet to your wallet** if you are bridging there. See [Connect to HPP](/getting-started/connect-to-hpp).
* **Try a small amount first.**

## Ethereum to HPP Mainnet

1. Open the [Arbitrum Bridge](https://bridge.arbitrum.io/?destinationChain=hpp-mainnet&sourceChain=ethereum). The link sets **From** to Ethereum and **To** to HPP Mainnet.
2. Connect your wallet and select the token. If HPP is not in the list, paste its Ethereum address: `0xe33fbE7584EB79e2673abe576B7AC8C0De62565c`
3. Enter the amount, approve the token if asked, and confirm the transfer.
4. The tokens arrive at the same wallet address on HPP Mainnet. USDC arrives as **USDC.e** (Bridged USDC).

**To go back to Ethereum,** switch the direction in the same bridge and start the withdrawal. HPP Mainnet uses Fast Withdrawal, so a withdrawal takes about one day. When it is ready, return to the bridge and claim your tokens on Ethereum, which needs ETH for gas.

## Ethereum to Base

1. Open [Superbridge](https://superbridge.app/?fromChainKey=eth&fromTokenAddress=0xe33fbE7584EB79e2673abe576B7AC8C0De62565c&toChainKey=base&toTokenAddress=0xE9BB73eD2EC7B9F0BE463ce8aF24f2cF0ae7CCE6). The link selects HPP on Ethereum and HPP on Base.
2. Connect your wallet and enter the amount.
3. Choose **Native bridge**, which is Base's canonical bridge.
4. Approve the token if asked, and confirm the transfer.
5. HPP arrives at the same wallet address on Base. If your wallet does not show it, import the token with its Base address: `0xE9BB73eD2EC7B9F0BE463ce8aF24f2cF0ae7CCE6`

**To go back to Ethereum,** switch the direction in Superbridge. The withdrawal takes several days and three transactions: one to start it on Base, then two on Ethereum to prove and finalize it. Superbridge shows when each step is ready.

## Between HPP Mainnet and Base

The canonical bridges do not connect HPP Mainnet and Base directly. Withdraw to Ethereum first, then bridge to the other network. Allow for the withdrawal time of the network you are leaving.

## Testnet

To move test tokens from Ethereum Sepolia to HPP Sepolia, use [Superbridge for HPP Sepolia](https://hpp-sepolia-turdrv0107-c8a38bf8f82a8de2.testnets.rollbridge.app/). You can also get HPP Sepolia ETH directly from the [HPP Sepolia Faucet](https://faucet.hpp.io/).

## Holding AERGO or AQT?

Convert them to HPP in the [HPP Migration Portal](https://portal.hpp.io/migration/). See the [Migration Guide](/community/migration-guide).

## Stay safe

* Open bridges from the links on this page, and check the address in your browser. Never enter your seed phrase or private key on a bridge site.
* The bridge sites are run by third parties. HPP does not operate them.
* Before sending HPP to an exchange, confirm that it supports deposits on the network you are sending from. Deposits on an unsupported network may not be recoverable.
