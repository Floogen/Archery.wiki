`DirectionalSprites` is a list of sprites by direction (based on player's active direction), which are drawn when using the weapon or ammo.

All directional sprites utilize the [sprite model](https://github.com/Floogen/Archery/wiki/Sprites).

`DirectionalSprites` have the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Up` | `false` | The sprites to draw when the player is facing upwards. | `N/A`
`Right` | `false` | The sprites to draw when the player is facing to the right. | `N/A`
`Down` | `false` | The sprites to draw when the player is facing downwards. | `N/A`
`Left` | `false` | The sprites to draw when the player is facing to the left. | `N/A`
`Sideways` | `false` | The sprites to draw when the player is facing to the left or right. | `N/A`
`Any` | `false` | The sprites to draw when the player is facing any direction.<br/>This property will be ignored if a specified direction property is populated (e.g. if `Up` is given and the player is facing upwards, this property will be ignored). | `N/A`