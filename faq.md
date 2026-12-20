# FAQ

**Does Orelyx hold my funds?** No. Every action is a transaction in your own wallet.

**Can the creator rug a coin?** The creator cannot remove liquidity, mint more coins or change the token, because the
Launcher owns the liquidity and has no way to remove it, and the token has no owner. A creator can still sell the coins they
hold, which moves the price.

**Who gets the trading fee?** 0.9% of each swap in an Orelyx pool: 85% to the creator and 15% to the treasury.

**What is the launch window?** The first 6 seconds, when every swap except the creator's first buy pays 99%.

**How big is the supply?** 1,000,000,000 for every coin, minted once.

**Can I launch without ETH?** The first buy is optional, but gas is paid in ETH.

**Can the Launcher be upgraded?** No. It has no owner and no upgrade path. A fix would be a new Launcher at a new address.

**Where is the source?** In [Orelyx-apps/contracts](https://github.com/Orelyx-apps/contracts), with a script that rebuilds it
and compares it with the code on chain.

**Is there an API?** Yes, a read-only one: [Orelyx-apps/api](https://github.com/Orelyx-apps/api).

**Which networks?** Robinhood Chain (4663). See [overview.md](overview.md#networks).
