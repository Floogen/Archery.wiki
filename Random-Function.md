Archery supports two random functions: `RandomRange` and `RandomValue`. These functions can be used with certain properties to allow for randomized value selection.

Note: Random values are recalculated after each successful call.

### RandomRange
Selects a random integer value between `Min` and `Max`.

**Note:** This **does not** accept decimal values (1.0, 1.1, etc.)

Example usage
```jsonc
{
  "Type": "Bow",
  "Name": "Basic Bow",
  "Description": "A basic bow made of wood and string.",

  // Determines the min and max base damage (before account for any additive arrow damage)
  "DamageRange": {
    "Min": 5,
    "Max": 10
  },
  ...
}
```

### RandomValue
Selects a random value from a given list.

**Note:** This **does** accept decimal values (1.0, 1.1, etc.) and other values such as strings ("test", "123", etc.)

Example usage
```jsonc
{
  "Type": "Arrow",
  "Name": "Explosive Arrow",
  "Description": "A basic arrow made of wood with an explosive tip.",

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