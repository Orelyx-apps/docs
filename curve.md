# The price curve

The pool of a coin behaves like a bonding curve: every buy raises the price, every sell lowers it, and the formula is the
same for everyone.

## Shape

| Property | Value |
| :--- | :--- |
| Pool | ETH (`currency0`) and the coin (`currency1`), tick spacing 160 |
| Position | One single-sided position from tick -887200 to tick 200160 |
| Opening price | Tick 200480, two tick spacings above the top of the position. It values the full supply at about 2 ETH |
| Liquidity at the opening price | None. The step between the opening price and the position holds no liquidity, so the first buy crosses it at once |

The opening price is fixed in ETH, not in dollars, so every coin has the same curve whenever it was launched. Because the
numbers are constants of the Launcher, anyone can recompute where a coin started and how much of its supply has been bought
from the pool's live state.

When someone buys, ETH flows into the pool and coins flow out of the position, which moves the price up. When someone
sells, coins flow back and ETH flows out, which moves the price down. There is no order book and no Orelyx desk on the
other side: the pool is the counterparty.

## Why the pool opens above the position

If the pool opened exactly on the edge of its position, the launch would need extra ETH as a margin, and that ETH would
stay in the locked position. Opening a little above the edge means the position holds coins only and a launch needs no ETH.

## The curve figure

The curve figure on a coin's page is the share of the supply that has been bought out of the pool, from 0 to 100. It is
calculated from the pool's live liquidity and price, not from trade history, and it moves in both directions: buys push it
up and sells push it down.

## Prices on the site

The price on Orelyx is the price anyone gets by reading the pool. Orelyx cannot set, delay or hide the price of a coin.
Dollar values multiply the ETH amount by the ETH price, which is read from the deepest ETH and USDG pool, so the dollar
value of a coin can change while its price in ETH does not.
