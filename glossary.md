# Glossary

| Term | Meaning |
| :--- | :--- |
| Launcher | The Orelyx contract that launches coins, locks their liquidity, sets their fees and pays them out |
| Coin | A token launched by the Launcher |
| Pool | A Uniswap v4 pool of ETH and one coin |
| Hook | A contract that a Uniswap v4 pool calls around swaps. The Launcher is the hook of every Orelyx pool |
| Locked liquidity | Liquidity that nobody can withdraw |
| Curve | The price path of the pool: buys raise the price, sells lower it |
| Curve figure | The share of the supply that has been bought out of the pool |
| Launch window | The first 6 seconds after a launch, when swaps pay a 99% fee |
| Sniper | A bot that buys the instant a coin appears |
| First buy | The creator's optional buy inside the launch transaction, up to 1 ETH |
| Slippage | How far the price may move against you before a trade fails |
| Permit2 | The Uniswap contract that handles token approvals |
| Gas | The fee paid in ETH to the network for a transaction |
| FDV | Fully diluted value: price times the whole supply |
