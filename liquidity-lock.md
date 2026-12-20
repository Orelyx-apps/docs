# Locked liquidity

The liquidity of every Orelyx coin is held by the Launcher, and the Launcher cannot give it back.

## What is locked

The Launcher creates the position and owns it from the first moment, inside the launch transaction. There is never a moment
in which the creator or anyone else holds it.

| The Launcher has | The Launcher does not have |
| :--- | :--- |
| `collect(coin)`, which settles the fees of a position and pays them to the creator and the treasury | An owner or an admin function |
| `launch`, which creates the coin, its pool and its position | Any code path that removes liquidity, or transfers or approves a position |
| The hook callbacks that set the fee of each swap | A way to change a fee, the fee split or the treasury |

The only thing it does with a position is to decrease it by zero, which settles the fees. The liquidity is therefore locked
forever and the pool can never be emptied, so there is always liquidity to sell into.

## Check it yourself

- The source and a script that rebuilds the bytecode are in [Orelyx-apps/contracts](https://github.com/Orelyx-apps/contracts).
  `npm run reproduce:onchain` compares the build with the code of the deployed Launcher.
- [Orelyx-apps/verify](https://github.com/Orelyx-apps/verify) checks that an address is the Launcher or a coin the Launcher
  launched.
- On the explorer, the pool of an Orelyx coin shows the Launcher as its hook and as the owner of its position.

## What the lock does not mean

The lock protects the liquidity. It does not make a coin safe or valuable. A coin can still lose all of its price, creators
can still promote it badly and names can be misleading. See [security.md](security.md).
