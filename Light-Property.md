`Light` is an optional property which creates a light that emits from the projectile and lasts until the projectile disappears.

`Light` have the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`TextureId` | `true` | Determines which texture the light will use.<br/>[See here for a list of light textures](https://github.com/Floogen/Archery/wiki/Light-Property#light-textures). | `4`
`Offset` | `true` | Offsets from the center of the projectile, in pixels.<br/>For example, specifying `8, 4` would offset the light's position on `Tile` by 8 pixels to the right and 4 pixels down. | `0, 0`
`Color` | `false` | The RGBA color to use for the light. | `[ 255, 255, 255, 255 ]`
`Radius` | `true` | Determines how wide light will be.<br/>This can utilize the [random function](https://github.com/Floogen/SolidFoundations/wiki/Random-Function). | `0.0`
`UpdateIntervalMilliseconds` | `true` | Determines how frequently, in milliseconds, to recalculate the `Radius`. Only applicable if `Radius` is using a randomizer.<br/>This can utilize the [random function](https://github.com/Floogen/SolidFoundations/wiki/Random-Function). | `1000.0`

&nbsp;
## Light Textures
* 1: Lantern
* 2: Window
* 3: Not used by Stardew Valley, framework will use window texture (2)
* 4: Sconce
* 5: Cauldron
* 6: Indoor Window
* 7: Projector
* 8: Fish Tank

&nbsp;
## Example Arrow Using a Light
```json
{
  "Name": "Light Arrow",
  "Description": "...",

  "Icon": {
    "Source": {
      "X": 0,
      "Y": 0,
      "Width": 16,
      "Height": 16
    }
  },

  "Light": {
    "TextureID": 4,
    "Radius": {
      "RandomValue": {
        "Values": [ 0.3, 0.35, 0.4 ]
      }
    },
    "UpdateIntervalMilliseconds": {
      "RandomRange": {
        "Min": 25,
        "Max": 100
      }
    },
    "Color": [ 255, 255, 255, 255 ]
  },
  ...
}
```