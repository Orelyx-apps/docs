# Troubleshooting

| Problem | What to check |
| :--- | :--- |
| The wallet does not connect | Unlock the wallet, reload the page and try again. For a mobile wallet use WalletConnect |
| The wallet shows another chain ID | Stop. The chain ID of Robinhood Chain is 4663. Switch the network in the wallet |
| A swap fails the dry run | The price moved past your slippage, or the pool refused the trade. Nothing was sent. Raise the slippage a little or try a smaller amount |
| The panel says the route fills far below the market | The route would give you more than 20% less than the pool's live price. The site blocks it. Try again in a moment |
| Not enough ETH | You need ETH for the buy and for gas. Keep a little more than the amount you want to spend |
| A new coin has no 24 hour change or volume figures | Those come from market-data sources that need some time to see a new pool. The on-chain price is there |
| The coin does not show an image | The creator has not saved details for it, or the signature step was not finished |
| A price on another site differs | Each site reads and rounds the same pool at a different moment, and dollar values depend on the ETH price used |
| My launch is stuck | Check the transaction on the [explorer](https://robinhoodchain.blockscout.com). If it failed, nothing was created and only gas was spent |
