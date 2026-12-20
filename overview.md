# Overview

[Orelyx](https://orelyx.vercel.app) is a memecoin launchpad and trading interface on Robinhood Chain, an
Ethereum-compatible network with chain ID 4663. The tagline is "Raw memes, refined on-chain."

Anyone with a self-custody wallet and a little ETH for gas can launch a coin in one transaction, without code and without
asking anyone. The whole supply of 1,000,000,000 tokens goes straight into a Uniswap v4 pool, and the liquidity stays locked.
Every coin can be traded from its first block, on Orelyx and on anything else that reads the same pool.

## What Orelyx is, and is not

| Orelyx is | Orelyx is not |
| :--- | :--- |
| An interface to public contracts: it reads the chain and prepares transactions | A custodian. It never holds your funds and never sees your private key |
| A Launcher contract with no owner and no admin function | An exchange with an order book or a market maker. The pool is the other side of every trade |
| A market that lists every coin launched there, with charts, trades and holders | An adviser. It shows data and never says what to buy |

If the website disappeared, every coin and every pool would keep working, because they live on the chain.

## What you can do

| Part | What it does | Page |
| :--- | :--- | :--- |
| Launch | Turns a name, a ticker and an image into a live market in one transaction, with an optional first buy | [launch.md](launch.md) |
| Trade | Lists the busiest memecoins and pools, with live prices, candles, recent trades and holders, and swaps | [trading.md](trading.md) |
| Creator fees | The creator of a coin earns 85% of its trading fees, for as long as the coin trades | [fees.md](fees.md) |
| Account | Your balances of Orelyx coins and the coins you created | [account.md](account.md) |
| Bulletin | Announcements about the product, the network and security | [account.md](account.md#bulletin) |

## Getting started

1. Install a wallet that supports EVM networks, or use WalletConnect with a mobile wallet.
2. Connect it on the site. If the wallet asks to add or switch networks, check that the chain ID is 4663.
3. Get a little ETH on Robinhood Chain for gas and for any buy.
4. Open **Trade** to buy or sell, or **Launch** to create a coin.

## Networks

| Network | Chain ID | RPC | Explorer |
| :--- | ---: | :--- | :--- |
| Robinhood Chain | 4663 | `https://rpc.mainnet.chain.robinhood.com` | [robinhoodchain.blockscout.com](https://robinhoodchain.blockscout.com) |
| Robinhood Chain development network | 46630 | `https://rpc.testnet.chain.robinhood.com` | [explorer.testnet.chain.robinhood.com](https://explorer.testnet.chain.robinhood.com) |

The site runs on mainnet. A build can also run on the development network to try things; the Launcher is deployed on
mainnet only. The contract addresses are in [contracts.md](contracts.md).
