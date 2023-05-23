`Recipe` is an optional property which allows weapons and ammo to be created via recipes. Recipes can be locked behind requirements using [Game State Queries](https://github.com/Floogen/Archery/wiki/Game-State-Queries) via the `UnlockCondition` property.

&nbsp;
**Note:** Custom ammo and weapons are not currently usable as ingredients for other recipes.

`Recipe` have the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Ingredients` | `false` | The list of [ingredients](https://github.com/Floogen/Archery/wiki/Recipe-Property#ingredients) required for the recipe to be crafted. | `N/A`
`OutputAmount` | `false` | The amount of the item to output once the recipe is used in the crafting menu. | `1`
`Shop` | `false` | The [shop](https://github.com/Floogen/Archery/wiki/Shop-Property) that the recipe will appear for sale in. | `N/A`
`UnlockCondition` | `false` | The [game state query](https://github.com/Floogen/Archery/wiki/Game-State-Queries) which determines if the recipe is unlocked.<br/>Leave blank for the player to immediately know the recipe. | `N/A`


### Ingredients
`Ingredients` has the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Id` | `true` | The ingredient's object ID.<br/>[See here](https://stardewvalleywiki.com/Modding:Items/Object_sprites) for a list of vanilla sprites with their ID value.<br/>This supports [Json Asset](https://www.nexusmods.com/stardewvalley/mods/1720) objects. | `N/A`
`Amount` | `true` | The required amount of the ingredient. | `N/A`