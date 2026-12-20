# Fees

Every fee is listed here. A fee that is not on this page is not charged by Orelyx.

| Fee | Amount | Who gets it |
| :--- | :--- | :--- |
| Trading fee | 0.9% of the amount traded, on every swap in an Orelyx pool | Accrues to the coin's locked position. 85% goes to the creator and 15% to the Orelyx treasury when fees are collected |
| Launch window fee | 99% for the first 6 seconds after a launch, instead of 0.9%. The creator's first buy is exempt | Split like the trading fee |
| Site fee | May be 0.05% of the input on a swap made on the website, shown on the trade panel before you confirm. Swaps made elsewhere do not pay it | The Orelyx treasury, through the routing transaction |
| Network gas | Paid in ETH on every transaction | The network, not Orelyx |

There are no deposit, withdrawal, account, subscription or connection fees.

## How the trading fee is set

The Launcher is the hook of every Orelyx pool. Before each swap its `beforeSwap` function sets the fee of that swap: `TRADE_FEE`
(9000, which is 0.9%) in normal times and `SNIPE_FEE` (990000, which is 99%) inside the launch window. The values are
constants of the contract and cannot be changed.

## Collecting and splitting

Fees build up in the coin's locked position, in ETH from buys and in the coin from sells. Anyone can call the Launcher's
`collect(coin)` function, which pays them out in one transaction:

| Share | Recipient |
| :--- | :--- |
| 85% (`CREATOR_BPS` 8500) | The creator recorded at launch |
| 15% | The treasury, fixed in the Launcher at deployment |

The payout always goes to those two addresses and never to the person who called `collect`. ETH that a recipient cannot
receive is kept as `owedEth` and can be pulled with `withdraw`. The coin's page shows the fees that can be collected right now and has a button that collects them.

## Gas

Gas on Robinhood Chain is typically well under ten cents for a swap. It is paid even when a transaction fails on chain, which
is one reason the site runs a dry run before it lets you sign.
