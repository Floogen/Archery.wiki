Property |  | Description | Default
------------ | ------------- | ------------- | -------------
`Type` | **Required** | The type of the weapon.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Weapon-Types). | `N/A`
`DisplayName` | Optional | The name to display, which supports [translations](https://stardewvalleywiki.com/Modding:Translations).<br/>If not given, the framework will use the `Name` property instead. | `N/A`
`Name` | **Required** | Internal name of the item. Must be unique by type within the content pack. | `N/A`
`Description` | Optional | The description shown upon hovering over the item. Supports [translations](https://stardewvalleywiki.com/Modding:Translations). | `N/A`
`Icon` | **Required** | The icon settings to use when drawing the item in the menu.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Sprites). | `N/A`
`ConditionalIcons` | Optional | A list of conditional sprites when drawing the item in the menu.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Conditional-Sprites). | `N/A`
`DirectionalSprites` | **Required** | List of sprites by direction, which are drawn when using the weapon.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Directional-Sprites). | `N/A`
`DamageRange` | **Required** | The min and max damage range for the bow.<br/>Uses the [random range](https://github.com/Floogen/Archery/wiki/Random-Function#randomrange) property. | `N/A`
`CriticalChance` | Optional | The chance that the projectile will be a critical hit.<br/>This is added to the ammo's `CriticalChance` property. | `0.0`
`CriticalDamageMultiplier` | Optional | The amount to increase the damage by if it is a critical hit.<br/>This is added to the ammo's `CriticalDamageMultiplier`. | `1.0`
`ProjectileSpeed` | Optional | The velocity in which the projectile will travel at. | `1.0`
`ProjectileOrigins` | Optional | A list of directional offsets for the projectile's origin.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Projectile-Origin-Offsets) | `N/A`
`Knockback` | Optional | Determines how much to push a monster back after being impacted with the projectile. | `1.0`
`ChargeTimeRequiredMilliseconds` | Optional | The amount of milliseconds it takes for the weapon to be ready to fire. | `1000`
`ConsumeAmmoChance` | Optional | The chance that the ammo will be consumed after firing the weapon. | `1.0`
`MagazineSize` | Optional | The amount of ammo to refill after charging.<br/>Only usable with `WeaponType.Crossbow`. | `1.0`
`CanAutoFire` | Optional | If true, the weapon will automatically fire when holding down the tool button. | `false`
`AutoFireRateMilliseconds` | Optional | The amount of milliseconds between each automatic shot.<br/>Requires `CanAutoFire` to be true. | `300.0`
`InternalAmmoId` | Optional | The full ID of the ammo to use internally. This prevents the user from attaching other ammo to the weapon.<br/>Internal ammo never runs out.<br/>See the [Magic Bow](https://github.com/Floogen/Archery/blob/development/Archery/Examples/%5BArchery%5D%20Example%20Pack/Weapons/Magic%20Bow/weapon.json) for an example. | `N/A`
`WeightedInternalAmmoIds` | Optional | A list of weighted ammo IDs that can be randomly used when firing.<br/>If `InternalAmmoId` is given, then this property will be ignored.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Weighted-Ammo-Selections). | `N/A`
`StartChargingSound` | Optional | The sound settings to be used upon starting to charge.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Sound-Property). | `N/A`
`FinishChargingSound` | Optional | The sound settings to be used upon fully charging the weapon.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Sound-Property). | `N/A`
`FiringSound` | Optional | The sound settings to be used upon firing.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Sound-Property). | `N/A`
`Filter` | Optional | A list of ammo IDs to exclusively use.<br/>If the ammo is not within this list, it will not be attachable.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Filter-Property). | `N/A`
`SpecialAttack` | Optional | The special attack settings to be used upon right clicking.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Special-Attack-Property). | `N/A`