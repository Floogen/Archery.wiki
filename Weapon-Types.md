Weapons consist of two types: `Bow` and `Crossbow`.

These types determine the default [ammo type](https://github.com/Floogen/Archery/wiki/Ammo-Types) to accept and what arm sprites to use.

`Crossbow` types come with added benefit of being preemptively rechargeable, allowing players to instantly fire after reloading.

## Bow
`Bow` types accept the `Arrow` or `Any` ammo type by default. This can be overridden by using the [Filter property](https://github.com/Floogen/Archery/wiki/Filter-Property).

Bows use the internal `BowArms.png` by default, though it can by overridden by using a custom `arms.png`. See the [custom arms](https://github.com/Floogen/Archery/wiki/Custom-Player-Arms).

![](https://github.com/Floogen/Archery/blob/development/Archery/Framework/Assets/BowArms.png)


## Crossbow
`Crossbow` types accept the `Bolt` or `Any` ammo type by default. This can be overridden by using the [Filter property](https://github.com/Floogen/Archery/wiki/Filter-Property).

Crossbows use the internal `CrossbowArms.png` by default, though it can by overridden by using a custom `arms.png`. See the [custom arms](https://github.com/Floogen/Archery/wiki/Custom-Player-Arms) page for details.

![](https://github.com/Floogen/Archery/blob/development/Archery/Framework/Assets/CrossbowArms.png)

Crossbows come with the benefit of being able to use the `AmmoCountOnReload` property, allowing players to preemptively reload their weapon before using it.