Conditional sprites are [Sprites](https://github.com/Floogen/Archery/wiki/Sprites) that utilize [Conditions](https://github.com/Floogen/Archery/wiki/Conditions-Property) via their `Conditions` property. Utilizing this property allows for animated textures and custom sprite behavior.

For example, the [Basic Crossbow](https://github.com/Floogen/Archery/blob/development/Archery/Examples/%5BArchery%5D%20Example%20Pack/Weapons/Basic%20Crossbow/weapon.json) uses `ConditionalIcon` property to draw a different sprite after the weapon has been loaded with bolts:
```jsonc
{
  "Type": "Crossbow",
  "Name": "Basic Crossbow",
  "Description": "A basic crossbow made of wood and string.",

  // Determines where to locate the icon sprite on weapon.png and how to display it to the player
  "Icon": {
    "Source": {
      "X": 0,
      "Y": 0,
      "Width": 16,
      "Height": 16
    }
  },
  "ConditionalIcons": [
    {
      "Source": {
        "X": 16,
        "Y": 0,
        "Width": 16,
        "Height": 16
      },

      "Conditions": [
        {
          "Name": "IsLoaded",
          "Value": true
        }
      ]
    }
  ],
  ...
}
```