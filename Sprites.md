`Sprites` have the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Source` | `true` | The rectangle to use as the sprite from `ammo.png` or `weapon.png`. | `N/A`
`Scale` | `false` | The amount to scale the sprite by. | `4f`
`Offset` | `false` | The amount to offset the sprite by in pixels. | `0 0`
`FlipHorizontally` | `false` | If true, the sprite will be flipped horizontally. | `false`
`FlipVertically` | `false` | If true, the sprite will be flipped vertically. | `false`
`Conditions` | `false` | List of [Conditions](https://github.com/Floogen/Archery/wiki/Conditions-Property) to check against.<br/>If all the conditions are valid, then the frame will be used.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Conditional-Sprites). | `N/A`


### Weapon Sprites
Weapons have additional properties when using [Directional Sprites](https://github.com/Floogen/Archery/wiki/Directional-Sprites), on top of the ones specified in `Sprites`:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Arms` | `false` | The rectangle to use as the arm's sprite from `weapon.png`.<br/>If a [custom arm](https://github.com/Floogen/Archery/wiki/Custom-Player-Arms) tilesheet is given, it will be used instead of the default tilesheet. | `N/A`
`HideAmmo` | `false` | If true, the ammo will not be drawn while holding the weapon. | `false`
`AmmoOffset` | `false` | The amount to offset the ammo sprite by in pixels. | `0 0`
`DisableRotation` | `false` | If true, the sprite will not be rotated when the player's arms are moving while facing left or right.<br/>Only usable when charging or aiming the weapon. | `false`

### Ammo Sprites
Ammo have additional properties when using [Directional Sprites](https://github.com/Floogen/Archery/wiki/Directional-Sprites), on top of the ones specified in `Sprites`:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`DisableRotation` | `false` | If true, the sprite will not be rotated when the player's arms are moving while facing left or right.<br/>Only usable when charging or aiming the weapon. | `false`