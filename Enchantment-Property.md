`Enchantment` is an optional property which allows for content pack makers to utilize custom logic after the projectile is fired or impacts a monster.

Custom enchantments must be registered by external C# mods by utilizing the framework's [API](https://github.com/Floogen/Archery/wiki/Using-the-API), specifically the [RegisterEnchantment](https://github.com/Floogen/Archery/wiki/Using-the-API#registering-enchantments) endpoint.

`Enchantment` have the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Id` | `true` | The enchantment's full ID. | `N/A`
`TriggerChance` | `true` | The chance that the enchantment will be triggered.<br/>Use `1.0` for always triggers and `0.0` for never triggers. | `0.0`
`Arguments` | `false` | List of arbitrary argument values. | `N/A`

### Native Enchantments
Archery contains a few native enchantments that are available for any content pack to use:
Display Name | ID | Trigger Type | Arguments | Description 
------------ | ------------- | ------------- | ------------- | -------------
`Drain` | `PeacefulEnd.Archery/Drain` | `OnImpact` | `None` | Restores 10% of the damage done as stamina.
`Seeker` | `PeacefulEnd.Archery/Seeker` | `OnFire` | `None` | Faintly moves toward enemies.
`Shock` | `PeacefulEnd.Archery/Shock` | `OnImpact` | `None` | Briefly stuns enemies upon impact.
`Vampiric` | `PeacefulEnd.Archery/Vampiric` | `OnImpact` | `None` | Restores 10% of the damage done as health.