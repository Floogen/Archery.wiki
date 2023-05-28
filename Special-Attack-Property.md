`SpecialAttack` is an optional property which allows for content pack makers to utilize custom logic upon right-clicking the tool.

&nbsp;
**Note:** Some special attacks may be limited to certain [weapon types](https://github.com/Floogen/Archery/wiki/Weapon-Types).

Custom special attacks must be registered by external C# mods by utilizing the framework's [API](https://github.com/Floogen/Archery/wiki/Using-the-API), specifically the [RegisterSpecialAttack](https://github.com/Floogen/Archery/wiki/Using-the-API#registering-special-attacks) endpoint.

`SpecialAttack` have the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Id` | `true` | The enchantment's full ID. | `N/A`
`TriggerAfterButtonRelease` | `false` | If true, the special attack will not execute until after the right-click button is released. | `false`
`Arguments` | `false` | List of arbitrary argument values. | `N/A`

### Native Special Attacks
Archery contains a few native special attacks that are available for any content pack to use:
Display Name | ID | Weapon Type | Arguments | Description 
------------ | ------------- | ------------- | ------------- | -------------
`Snapshot` | `PeacefulEnd.Archery/Snapshot` | `Bow` | `None` | Fires two arrows in quick succession..
`Snipe` | `PeacefulEnd.Archery/Snipe` | `Any` | `Critical Hit Chance`<br/>`Cooldown In Milliseconds` | Instantly fires a projectile with increased speed. Guaranteed to critical hit.