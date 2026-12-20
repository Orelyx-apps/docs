# Launch a coin

Launching is one transaction to the Orelyx Launcher, a contract with no owner and no admin function.

## The launch form

| Field | Rule |
| :--- | :--- |
| Name | 2 to 32 characters |
| Ticker | 2 to 10 letters or numbers. Shown in capitals |
| Image | PNG, JPG, GIF or WebP, at most 4 MB. Optional |
| Lore | Up to 280 characters. Optional |
| X, Telegram, website | Links that start with `https://`. Optional |
| First buy | 0 to 1 ETH. Optional |

## What happens in the transaction

| Step | What the Launcher does |
| :--- | :--- |
| 1. Token | Deploys a new token with a fixed supply of 1,000,000,000 (18 decimals), minted once to the Launcher |
| 2. Pool | Creates the Uniswap v4 pool of ETH and the coin, with the Launcher as its hook and a fee that the hook sets on every swap |
| 3. Locked position | Adds the whole supply to the pool as one single-sided position that the Launcher owns. The launch sends no ETH into the position |
| 4. Dust | Burns the rounding dust that did not fit in the position, so no supply is left outside the pool |
| 5. First buy | If you sent ETH, buys from the new pool on your behalf and sends the coins to your wallet |

The token has no owner, no mint function, no transfer tax, no blacklist, no pause switch and no upgrade path. Nobody can
create more coins or change its rules, including you and Orelyx.

## First buy

The first buy is made by the Launcher inside the launch transaction, at the opening price and on the same curve as everyone
who buys later. It pays the normal 0.9% fee, and it is exempt from the launch window fee below. It is capped at 1 ETH so a
mistyped amount cannot drain a wallet. A first buy has no discount, no reserved allocation and no vesting.

## Launch window

For the first 6 seconds after a launch, every swap except the creator's first buy pays a fee of 99%. A bot that buys the
instant a coin appears loses almost everything it spends, and the fee it pays is added to the fees of the coin. After 6
seconds the fee is 0.9% for everyone. The window is measured in seconds, not blocks.

## Coin details

After the transaction confirms, the site asks you to sign one message. It is not a transaction and costs no gas. It proves
that the wallet which launched the coin is the one saving its image, lore and links. The server checks the signature
against the creator that the Launcher recorded, so nobody else can change how your coin is shown. A signature is valid for
10 minutes and only for exactly the details that were signed.

## After the launch

The coin appears on the market, with its page, chart and trades. As the creator you earn 85% of its trading fees; see
[fees.md](fees.md). The name, ticker and code of the token never change. To use another name, launch a new coin.
