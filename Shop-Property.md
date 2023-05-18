`Shop` is an optional property which allows weapons, ammo and related recipes to be sold at any vanilla or modded shop.

In order for the custom items to appear in the specified shop, the `Owner` or `Context` property must be given.

`Shop` have the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Owner` | `false` | The NPC's shop to add the item to.<br/>This must be given if `Context` is not populated. | `N/A`
`Context` | `false` | The location of the shop to add the item to.<br/>This must be given if `Owner` is not populated. | `N/A`
`Stock` | `false` | The amount of the item to keep in stock at this shop.<br/>If left blank or given a value of `-1`, the item will never run out of stock. | `-1`
`Price` | `false` | The price of the item, based on the currency of the shop.<br/>If left blank, the item will be free of cost. | `0`
`UnlockCondition` | `false` | The [Game State Query](https://github.com/Floogen/Archery/wiki/Game-State-Queries) which determines if the item is to be added to the shop.<br/>Leave blank to always add to the shop. | `N/A`