`Trail` is an optional property which generates "particles" that appear from the back of the projectile.

`Trail` have the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Source` | `true` | The rectangle to use as the sprite from `ammo.png`. | `0 0 0 0`
`Offset` | `false` | Offsets from the back of the projectile, in pixels.<br/>For example, specifying `8, 4` would offset the particle's position by 8 pixels to the right and 4 pixels down. | `0, 0`
`Amount` | `false` | Amount of particles to trail behind the projectile. | `4`
`SpawnIntervalInMilliseconds` | `false` | Determines how frequently the particles spawn behind the projectile. | `50`
`ScaleStep` | `false` | Optional property that determines how much to change the scale for each particle. | `0.0`
`SpacingStep` | `false` | Optional property that determines how much to spacing to give between each particle. | `0.25`
`AlphaStep` | `false` | Optional property that determines how much to fade each particle as they are spawned. | `0.1`