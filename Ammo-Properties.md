Property |  | Description | Default
------------ | ------------- | ------------- | -------------
`Type` | **Required** | The type of the ammo, which determines what weapon can use it.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Ammo-Types). | `N/A`
`DisplayName` | **Optional** | The name to display, which supports translations<br/>If not given, the framework will use the `Name` property instead. | `N/A`
`Name` | **Required** | Internal name of the item. Must be unique by type within the content pack. | `N/A`
`Description` | **Optional** | The description shown upon hovering over the item. Supports translations. | `N/A`
`Icon` | **Required** | The icon settings to use when drawing the item in the menu. | `N/A`
`DirectionalSprites` | **Required** | List of sprites by direction, which are drawn when using the weapon.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Directional-Sprites). | `N/A`
`ProjectileSprite` | **Required** | The sprite to draw after the ammo is fired.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Projectile-Sprites). | `N/A`
`Damage` | **Required** | The damage to increase the bow's max hit by. | `N/A`
