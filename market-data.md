# Market data

| Data | Where it comes from |
| :--- | :--- |
| Price, trades, holders and the curve figure of Orelyx coins | Read from the chain: the pool's state and its swap events |
| Candles of Orelyx coins | Built from the on-chain swaps, starting at the opening price |
| Older candle history | A public market-data source |
| ETH price in USD | The deepest ETH and USDG pool on the network |
| 1 hour and 1 day change, fully diluted value, daily volume, many token images | Public market-data sources |
| Coin image, lore and links | Saved by the creator with a wallet signature |

Figures from market-data sources can be delayed by a minute or two, can differ slightly from the on-chain figures and can be
missing for tokens that were created very recently. The on-chain figures are the ones that were actually recorded.

Because the market also lists tokens that were created elsewhere, a name or image on the screen is never proof of who made a
token. Check the contract address before you trade anything you did not launch yourself, and use
[Orelyx-apps/verify](https://github.com/Orelyx-apps/verify) to check that a coin is an Orelyx coin.

The same data is available as JSON from the [public API](https://github.com/Orelyx-apps/api).
