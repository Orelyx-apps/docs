# Trading

## The market

The market lists the busiest Uniswap v4 pools of Robinhood Chain over the last ten minutes, ordered by volume. Memecoins
come first, and all pools are one tab away. ETH, stablecoins and tokenized stocks are filtered out of the memecoin view
so the list stays focused. You can search by symbol, name, token address or pool id.

Each coin has a page with a candle chart, recent trades, holders and its curve figure. For coins launched on Orelyx the
chart is built from the on-chain swaps of the pool, starting at the opening price. The site reads each pool for new swaps
every few seconds and adds them as soon as their block lands.

## Quotes and routing

When you type an amount, the trade panel asks routing providers for the best path across the exchanges of the network and
shows the amount you receive, the average price, the price impact, the minimum you accept and the gas. KyberSwap Aggregator
is asked first, and LI.FI is the backup when KyberSwap has no route. For Orelyx coins the best route is usually the pool of
the coin itself.

| Protection | What it does |
| :--- | :--- |
| Fresh route | Right before you sign, the site fetches a route built for your wallet, so the transaction is current |
| Dry run | The exact transaction is simulated on the live network. If it would fail, nothing is sent and you pay no gas |
| Price check | The route's fill price is compared with the pool's live price. A route that fills more than 20% worse than the market is blocked |

## Slippage

Slippage is the most the price may move against you between signing and confirmation. The default is 3%, and you can choose
1%, 3% or 10%. A higher value makes trades in fast markets more likely to succeed but accepts a worse result. The minimum
you receive at your setting is shown before you confirm.

## Approvals

Selling a token, or paying with any token other than ETH, needs an approval first. The site asks your wallet to approve only
the exact amount of the trade, never an unlimited amount, so no open spending permission is left behind. Paying with ETH
needs no approval.

## Fees

See [fees.md](fees.md): 0.9% in the pool, an optional 0.05% site fee shown before you confirm, and gas.
