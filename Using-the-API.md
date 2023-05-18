# What does the API do?
The API allows mod authors to hook into different events (such as `OnWeaponFired`), register enchantments / special attacks and more.

The API also contains other endpoints for managing projectiles and other properties.

## Connecting to the API
To utilize [Archery's API](https://github.com/Floogen/Archery/blob/development/Archery/Framework/Interfaces/Internal/IApi.cs), you will need to create a SMAPI mod. Next you'll need to [download the latest version](https://github.com/Floogen/Archery/blob/development/Archery/Archery.csproj#L3) of Archery and add it to your mod folder.

You can more details on [Stardew Valley's wiki](https://stardewvalleywiki.com/Modding:Modder_Guide/APIs/Integrations#Using_an_API).

## Using the API
Once you've connected to the API, you can simply hook into any of the events and methods found in the interface.

For example, hooking into the `OnWeaponFired` event allows mod authors to detect when the a custom Archery weapon is fired:
```csharp
using Archery.Framework.Interfaces.Internal;

public void HookIntoAPI()
{
    var api = Helper.ModRegistry.GetApi<IApi>(this.ModManifest.UniqueID);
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


### Registering Special Attacks
