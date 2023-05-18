`DirectionalSprites` is a list of sprites by direction (based on player's active direction), which are drawn when using the weapon or ammo.

All directional sprites utilize the [sprite model](https://github.com/Floogen/Archery/wiki/Directional-Sprites#sprites).

`DirectionalSprites` have the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Up` | `false` | The sprites to draw when the player is facing upwards. | `N/A`
`Right` | `false` | The sprites to draw when the player is facing to the right. | `N/A`
`Down` | `false` | The sprites to draw when the player is facing downwards. | `N/A`
`Left` | `false` | The sprites to draw when the player is facing to the left. | `N/A`
`Sideways` | `false` | The sprites to draw when the player is facing to the left or right. | `N/A`
`Any` | `false` | The sprites to draw when the player is facing any direction.<br/>This property will be ignored if a specified direction property is populated (e.g. if `Up` is given and the player is facing upwards, this property will be ignored). | `N/A`

### Sprites
`Sprites` have the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Source` | `true` | The rectangle to use as the sprite from `ammo.png` or `weapon.png`. | `N/A`
`Scale` | `false` | The amount to scale the sprite by. | `4f`
`Offset` | `false` | The amount to offset the sprite by in pixels. | `0 0`
`FlipHorizontally` | `false` | If true, the sprite will be flipped horizontally. | `false`
`FlipVertically` | `false` | If true, the sprite will be flipped vertically. | `false`
`DisableRotation` | `false` | If true, the sprite will not be rotated when the player's arms are moving while facing left or right.<br/>Only usable when charging or aiming the weapon. | `false`


### Weapon Sprites
Weapons have additional properties, on top of the ones specified in `Sprites`:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Arms` | `false` | The rectangle to use as the arm's sprite from `weapon.png`.<br/>If a [custom arm](https://github.com/Floogen/Archery/wiki/Custom-Player-Arms) tilesheet is given, it will be used instead of the default tilesheet. | `N/A`
`HideAmmo` | `false` | If true, the ammo will not be drawn while holding the weapon. | `false`
`AmmoOffset` | `false` | The amount to offset the ammo sprite by in pixels. | `0 0`