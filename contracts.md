# Contracts

Everything Orelyx uses is public. These are the addresses to check on the explorer. The same data is in
[Orelyx-apps/interfaces](https://github.com/Orelyx-apps/interfaces).

## Robinhood Chain (4663)

| Contract | Address | Role |
| :--- | :--- | :--- |
| Orelyx Launcher | `0xc443BE67e2DAfCf19b9Cdbbf41B65e9C5930A080` | Deploys each coin, is the hook of every Orelyx pool and holds every locked position |
| Treasury | `0x979B295977ee405b58870b401a47EF66C5e79F29` | Receives 15% of the trading fees |
| Uniswap v4 `PoolManager` | `0x8366a39CC670B4001A1121B8F6A443A643e40951` | Holds every pool |
| `PositionManager` | `0x58daec3116aae6D93017bAAea7749052E8a04fA7` | Mints the locked position |
| `StateView` | `0xF3334192D15450CdD385c8B70e03f9A6bD9E673b` | Reports the live state of a pool |
| `V4Quoter` | `0x8Dc178eFB8111BB0973Dd9d722ebeFF267c98F94` | Quotes swaps |
| Universal Router | `0x8876789976dEcBfCbBbe364623C63652db8C0904` | Executes direct swaps |
| Permit2 | `0x000000000022D473030F116dDEE9F6B43aC78BA3` | Token approvals |

## Every Orelyx pool

| Field | Value |
| :--- | :--- |
| `currency0` | Native ETH (`address(0)`) |
| `currency1` | The coin |
| `fee` | The dynamic fee flag (`0x800000`). The Launcher hook sets 0.9% or 99% on each swap |
| `tickSpacing` | 160 |
| `hooks` | The Orelyx Launcher |

The Launcher is a Uniswap v4 hook, so it was deployed with CREATE2 to an address whose lowest 14 bits are `0x2080`
(`BEFORE_INITIALIZE | BEFORE_SWAP`).

## The token

`OrelyxToken` is a plain fixed-supply ERC-20 on OpenZeppelin `ERC20`. Its runtime code has a keccak256 hash of
`0xc13e2614ccd75fa31743325673fa6673fdcaadbb282e367876dc295875fc6111`, which is how a coin is recognised. The source and the
build are in [Orelyx-apps/contracts](https://github.com/Orelyx-apps/contracts).
