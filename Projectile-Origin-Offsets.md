`ProjectileOrigins` is a list of offsets by direction (based on player's active direction), which shifts the projectile's origin point when the player fires their weapon.

`ProjectileOrigins` have the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Direction` | `false` | When to use this offset, based on the player's [direction](https://github.com/Floogen/Archery/wiki/Projectile-Origin-Offsets#directions). | `N/A`
`Offset` | `false` | How much to offset the projectile's origin in pixels. | `N/A`

### Directions
The following `Direction` values are valid:
Property |
------------ |
`Up`
`Right`
`Down`
`Left`
`Sideways`
`Any`