Property |  | Description | Default
------------ | ------------- | ------------- | -------------
`Type` | **Required** | The type of the ammo, which determines what weapon can use it.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Ammo-Types). | `N/A`
`DisplayName` | Optional | The name to display, which supports [translations](https://stardewvalleywiki.com/Modding:Translations).<br/>If not given, the framework will use the `Name` property instead. | `N/A`
`Name` | **Required** | Internal name of the item. Must be unique by type within the content pack. | `N/A`
`Description` | Optional | The description shown upon hovering over the item. Supports [translations](https://stardewvalleywiki.com/Modding:Translations). | `N/A`
`Icon` | **Required** | The icon settings to use when drawing the item in the menu.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Sprites). | `N/A`
`ConditionalIcons` | Optional | A list of conditional sprites when drawing the item in the menu.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Conditional-Sprites). | `N/A`
`DirectionalSprites` | **Required** | List of sprites by direction, which are drawn when using the weapon.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Directional-Sprites). | `N/A`
`ProjectileSprite` | **Required** | The sprite to draw after the ammo is fired.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Sprites). | `N/A`
`ConditionalProjectileSprites` | Optional | A list of conditional sprites to draw after the ammo is fired.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Conditional-Sprites). | `N/A`
`Damage` | **Required** | The damage to increase the bow's max hit by. | `N/A`
`CriticalChance` | Optional | The chance that the projectile will be a critical hit.<br/>This is added to the weapon's `CriticalChance` property. | `0.0`
`CriticalDamageMultiplier` | Optional | The amount to increase the damage by if it is a critical hit.<br/>This is added to the weapon's `CriticalDamageMultiplier`. | `1.0`
`BreakChance` | Optional | The chance that the projectile will break upon impact with a monster.<br/>If the projectile does not break, it will drop its item form on the ground. | `1.0`
`MaxTravelDistance` | Optional | The max distance in pixels that the projectile will travel.<br/>Using `-1` will make the projectile fly until it impacts a barrier or monster. | `-1`
`RotationVelocity` | Optional | The speed that the projectile will rotate at once fired. | `0.0`
`Debris` | Optional | The settings used to create debris upon impact of the projectile.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Debris-Property). | `N/A`
`Trail` | Optional | The settings used to create a trail of particles that follow the projectile.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Trail-Property). | `N/A`
`Explosion` | Optional | The settings used to create an explosion upon impact of the projectile.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Explosion-Property). | `N/A`
`ImpactSound` | Optional | The sound settings to be used upon impact of the projectile.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Sound-Property). | `N/A`
`Light` | Optional | The settings used to create a light after the projectile is fired.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Light-Property). | `N/A`
`BounceCountRange` | Optional | The range of times that the projectile will bounces upon impacting a barrier.<br/>Uses the [random range](https://github.com/Floogen/Archery/wiki/Random-Function#randomrange) property. | `N/A`
`CollisionBox` | Optional | The "box" which triggers the impact of the projectile.<br/>By default, it uses the `ProjectileSprite` width and height.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Using-Collision).  | `N/A`
`Filter` | Optional | A list of weapon IDs to exclusively use.<br/>If the weapon is not within this list, the ammo will not be attachable.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Filter-Property). | `N/A`
`Enchantment` | Optional | The enchantment settings to be used.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Enchantment-Property). | `N/A`
