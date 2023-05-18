`Filter` is an optional property, for both weapons and ammo models, that accepts a list of [regex-supported](https://learn.microsoft.com/en-us/dotnet/api/system.text.regularexpressions.regex) IDs. This property allows for greater control when determining what ammo can be attached to certain weapons and vice versa.

For example, a weapon could utilize `Filter` so that only ammo from a specified content pack can be used with it.
```jsonc
{
  "Type": "Bow",
  "Name": "Exclusive Bow",
  "Description": "A bow which only uses exclusive arrows.",

  // Limits the weapon to only use ammo with the specific ID
  "Filter": [
    "ExampleAuthor.ExampleArcheryPack/Arrow/Exclusive Arrow"
  ],
  ...
}
```

Another example, ammo could utilize the `Filter` property so that it can only be used with weapons that have the name "Exclusive Bow" (regardless of pack origin).
```jsonc
{
  "Type": "Arrow",
  "Name": "Exclusive Arrow",
  "Description": "An arrow which can only be used with the exclusive bow.",

  "BreakChance": 0.9,
  "Damage": 3,

  // Limits the ammo to only use weapons with the relative ID ".*Exclusive Bow"
  "Filter": [
    ".*Exclusive Bow"
  ],
  ...
}
```