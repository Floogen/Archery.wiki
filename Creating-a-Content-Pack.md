...A content pack for **Archery** allows mod authors to create custom range weapons, ammo and related recipes with the following benefits:
* Completely customizable weapons and projectiles (damage, speed, visuals, etc.)
* Dynamic, animation-supported textures with optional conditions
* Custom material cost and recipe unlock conditions
* Custom special attacks (for weapons) and enchantments (for ammo) via the API

Archery content packs are compatible with other Archery packs, meaning you can have as many custom buildings as you would like!

### TL;DR Edition
1. Create a parent folder with the content pack's name.

    a. Optionally create a `i18n` folder under the parent folder to host the mod's [translations](https://stardewcommunitywiki.com/Modding:Modder_Guide/APIs/Translation).
2. Create and fill in `manifest.json` as a [content pack](https://stardewcommunitywiki.com/Modding:Modder_Guide/APIs/Manifest).
3. Optionally create a `Weapons` folder, add it under the content pack's main folder.

    a. Create a sub-folder under `Weapons` with the name of the weapon.

    b. Create a `weapon.json` under the created sub-folder, using the required fields [found here](https://github.com/Floogen/Archery/wiki/Weapon-Properties).

    c. Create a `weapon.png` under the same sub-folder
4. Optionally create a `Ammo` folder, add it under the content pack's main folder.

    a. Create a sub-folder under `Ammo` with the name of the ammo.

    b. Create a `ammo.json` under the created sub-folder, using the required fields [found here](https://github.com/Floogen/Archery/wiki/Ammo-Properties).

    c. Create a `ammo.png` under the same sub-folder

### Tip: Reloading Archery Packs
It is highly recommended to utilize the [SMAPI command](https://github.com/Floogen/Archery/wiki/SMAPI-Commands#reloading) `archery_reload` while designing your content pack. This allows for reloading your content pack while playing Stardew Valley, skipping the need to restart the game for every change you make.

***
# Structure
An **Archery** content pack consists of the following structure:
```
[SF] Example Pack
├── manifest.json
│
├── i18n
│   └── default.json
│
├── Weapons
│   ├── Basic Bow
│   │   ├── weapon.json
│   │   └── weapon.png
│   └── Basic Crossbow
│       ├── weapon.json
│       └── weapon.png
└── Ammo
    ├── Basic Arrow
    │   ├── ammo.json
    │   └── ammo.png
    └── Basic Bolt
        ├── ammo.json
        └── ammo.png
```

If this is your first time creating a content pack, it may be useful to read the [Stardew Valley Wiki for creating a content pack](https://stardewvalleywiki.com/Modding:Content_packs).

&nbsp;
# First Steps
The first step to making your content pack is to create a top level folder with the name of your content pack. For example: `[Archery] Example Pack`.

After that, you'll want to create the `manifest.json` file under that folder. Detailed instructions can be found on the [Stardew Valley Wiki](https://stardewcommunitywiki.com/Modding:Modder_Guide/APIs/Manifest). Additionally, you can check out the [example manifest.json](https://github.com/Floogen/SolidFoundations/blob/development/SolidFoundations/Examples/%5BSF%5D%20Example%20Pack/manifest.json) as a reference.

For example:
```
[Archery] Example Pack
└──  manifest.json
```
<br/><br/>
It is important to note that the `manifest.json` file must contain the following for it to be a content pack by Archery:
```json
"ContentPackFor": {
    "UniqueID": "PeacefulEnd.Archery",
    "MinimumVersion": "USE.LATEST.VERSION"
}
```

**Note:** Replace `"MinimumVersion": "USE.LATEST.VERSION"` with the latest version number of Archery [found here](https://github.com/Floogen/Archery/blob/development/Archery/Archery.csproj#L3).
