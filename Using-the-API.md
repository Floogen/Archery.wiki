Archery's API allows mod authors to hook into different events (such as `OnWeaponFired`), register enchantments / special attacks and more.

The API also contains other endpoints for managing projectiles and performing other actions.

## Connecting to the API
To utilize the API, you will need to create a SMAPI mod. Next you'll need to [download the latest version of Archery's API](https://github.com/Floogen/Archery/blob/development/Archery/Framework/Interfaces/Internal/IApi.cs) and add it to your mod folder.

You can more details on [Stardew Valley's wiki](https://stardewvalleywiki.com/Modding:Modder_Guide/APIs/Integrations#Using_an_API).

## Using the API
Once you've connected to the API, you can simply hook into any of the events and methods found in the interface.

For example, hooking into the `OnWeaponFired` event allows mod authors to detect when the a custom Archery weapon is fired:
```csharp
using Archery.Framework.Interfaces.Internal;

public void HookIntoAPI()
{
    var api = Helper.ModRegistry.GetApi<IApi>("PeacefulEnd.Archery");
    api.OnWeaponFired += OnWeaponFired;
}

private void OnWeaponFired(object sender, IApi.WeaponFiredEventArgs e)
{
    // Showing available properties from IApi.WeaponFiredEventArgs
    var weaponId = e.WeaponId;
    var ammoId = e.AmmoId;
    var projectile  = e.Projectile;
    var origin = e.Origin;

    // Do stuff!
}
```

### Registering Enchantments
[Enchantments](https://github.com/Floogen/Archery/wiki/Enchantment-Property) are an ammo-only property that enables custom behavior when the projectile is fired or impacts a monster.

To register a special attack, use the `RegisterEnchantment` endpoint as shown below:
```csharp
using Archery.Framework.Interfaces.Internal;

public void HookIntoAPI()
{
    var api = Helper.ModRegistry.GetApi<IApi>("PeacefulEnd.Archery");

    // Note: The arguments parameter refers to IEnchantment.Arguments, which is an arbitrary list of objects content pack makers can pass over
    api.RegisterEnchantment(Archery.manifest, "EnchantmentName", AmmoType.Any, TriggerType.OnFire, (arguments) => "Display Name", (arguments) => GetDescription, DoEnchantment);                    
}

// Note: This method will be called repeatedly until it returns false
private static bool DoEnchantment(IEnchantment enchantment)
{
    // Return false when you are done with the special attack logic
    // Otherwise return true if you need do another loop
}

private static string GetDescription(List<object> arguments)
{
    int targetValue = 5;
    if (arguments.Count > 0)
    {
        try
        {
            targetValue = (int)arguments[0];
        }
        catch (Exception ex)
        {
            Monitor.LogOnce($"Failed to process first argument for ExampleMod/ExampleAuthor/EnchantmentName! See the log for details.", StardewModdingAPI.LogLevel.Error);
            Monitor.LogOnce($"Failed to process first argument for ExampleMod/ExampleAuthor/EnchantmentName:\n{ex}", StardewModdingAPI.LogLevel.Trace);
        }
    }

    return $"Example description with content pack maker argument {targetValue}.";
}
```

To use the enchantment with a content pack, simply pass the enchantment's ID (`YourModsUniqueId/EnchantmentName`) to the `Enchantment.Id` property.

### Registering Special Attacks
[Special Attacks](https://github.com/Floogen/Archery/wiki/Special-Attack-Property) are a weapon-only property that enables custom behavior when the weapon is right-clicked.

To register a special attack, use the `RegisterSpecialAttack` endpoint as shown below:
```csharp
using Archery.Framework.Interfaces.Internal;

public void HookIntoAPI()
{
    var api = Helper.ModRegistry.GetApi<IApi>("PeacefulEnd.Archery");

    // Note: The arguments parameter refers to ISpecialAttack.Arguments, which is an arbitrary list of objects content pack makers can pass over
    api.RegisterSpecialAttack(Archery.manifest, "SpecialAttackName", WeaponType.Bow, (arguments) => "Display Name", (arguments) => "Description.", () => 3000, DoSpecialAttack);            
}

// Note: This method will be called repeatedly until it returns false
private static bool DoSpecialAttack(ISpecialAttack specialAttack)
{
    // Return false when you are done with the enchantment logic
    // Otherwise return true if you need do another loop
}
```

To use the special attack with a content pack, simply pass the special attack's ID (`YourModsUniqueId/SpecialAttackName`) to the `SpecialAttack.Id` property.