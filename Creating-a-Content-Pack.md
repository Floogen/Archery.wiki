A content pack for **Archery** allows mod authors to create custom range weapons, ammo and related recipes with the following benefits:
* Completely customizable weapons and projectiles (damage, speed, visuals, etc.)
* Dynamic, animation-supported textures with optional conditions
* Custom material cost and recipe unlock conditions
* Ability to add custom weapons, ammo and recipes to any vanilla or modded shop
* Custom special attacks (for weapons) and enchantments (for ammo) via the API

Archery content packs are compatible with other Archery packs, meaning you can have as many custom weapons as you would like!

### TL;DR Edition
1. Create a parent folder with the content pack's name.

    a. Optionally create a `i18n` folder under the parent folder to host the mod's [translations](https://stardewcommunitywiki.com/Modding:Modder_Guide/APIs/Translation).
2. Create and fill in `manifest.json` as a [content pack](https://stardewcommunitywiki.com/Modding:Modder_Guide/APIs/Manifest).
3. Optionally create a `Weapons` folder, add it under the content pack's main folder.

    a. Create a sub-folder under `Weapons` with the name of the weapon.

    b. Create a `weapon.json` under the created sub-folder, using the required fields [found here](https://github.com/Floogen/Archery/wiki/Weapon-Properties).

    c. Create a `weapon.png` under the same sub-folder
4. Optionally create an `Ammo` folder, add it under the content pack's main folder.

    a. Create a sub-folder under `Ammo` with the name of the ammo.

    b. Create a `ammo.json` under the created sub-folder, using the required fields [found here](https://github.com/Floogen/Archery/wiki/Ammo-Properties).

    c. Create a `ammo.png` under the same sub-folder

### Tip: Reloading Archery Packs
It is highly recommended to utilize the [SMAPI command](https://github.com/Floogen/Archery/wiki/SMAPI-Commands#reloading) `archery_reload` while designing your content pack. This allows for reloading your content pack while playing Stardew Valley, skipping the need to restart the game for every change you make.

***
# Structure
An **Archery** content pack consists of the following structure:
```
[Archery] Example Pack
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

After that, you'll want to create the `manifest.json` file under that folder. Detailed instructions can be found on the [Stardew Valley Wiki](https://stardewcommunitywiki.com/Modding:Modder_Guide/APIs/Manifest). Additionally, you can check out the [example manifest.json](https://github.com/Floogen/Archery/blob/development/Archery/Examples/%5BArchery%5D%20Example%20Pack/manifest.json) as a reference.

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

&nbsp;
# Creating Weapons

### The folder structure
You will first need to create a `Weapons` folder underneath your main content pack folder.

After creating the `Weapons` folder you will want to create a sub-folder **for every weapon** you want to add, like so:
```
.
└── Weapons
    ├── Basic Bow
    │
    └── Basic Crossbow
```

You can also have sub-folders under the `Weapons` folder for organizing, like so:
```
.
└── Weapons
    ├── Bows
    │   ├── Basic Bow
    │   └── Magic Bow
    │
    └── Crossbows
        └── Basic Crossbow
```

&nbsp;
## Adding the Weapon
To add a weapon to your content pack, the framework requires a `weapon.json` under each sub-folder of `Weapons`.

For example: 
```
.
└── Weapons
    ├── Basic Bow
    │   ├── weapon.json
    │   └── weapon.png
    │
    └── Basic Crossbow
        ├── weapon.json
        └── weapon.png
```

The file `weapon.json` determines the appearance and behavior for the weapon.

An overview of the primary properties for `weapon.json`:

Property |  | Description | Default
------------ | ------------- | ------------- | -------------
`Type` | **Required** | The type of the weapon.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Weapon-Types). | `N/A`
`DisplayName` | Optional | The name to display, which supports translations<br/>If not given, the framework will use the `Name` property instead. | `N/A`
`Name` | **Required** | Internal name of the item. Must be unique by type within the content pack. | `N/A`
`Description` | Optional | The description shown upon hovering over the item. Supports translations. | `N/A`
`Icon` | **Required** | The icon settings to use when drawing the item in the menu. | `N/A`
`DirectionalSprites` | **Required** | List of sprites by direction, which are drawn when using the weapon.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Directional-Sprites). | `N/A`
`DamageRange` | **Required** | The min and max damage range for the bow.<br/>Uses the [random range](https://github.com/Floogen/Archery/wiki/Random-Range) property. | `N/A`

[See the Weapon Properties page](https://github.com/Floogen/Archery/wiki/Weapon-Properties) for details on all the available properties.


### Basic JSON example
This is a simple `weapon.json`, which adds a basic bow.

```jsonc
{
  "Type": "Bow",
  "Name": "Basic Bow",
  "Description": "A basic bow made of wood and string.",

  // Determines where to locate the icon sprite on weapon.png and how to display it to the player
  "Icon": {
    "Source": {
      "X": 0,
      "Y": 0,
      "Width": 16,
      "Height": 16
    },

    "Scale": 4.0
  },

  // Determines the min and max base damage (before account for any additive arrow damage)
  "DamageRange": {
    "Min": 5,
    "Max": 10
  },

  // How fast the projectile flies after being fired
  "ProjectileSpeed": 10.5,

  // The time (in milliseconds) for the bow to fully charge
  "ChargeTimeRequiredMilliseconds": 300,

  // The following determines what bow and arm sprites to draw based on the direction and other given conditions
  "DirectionalSprites": {
    ...
  }
}
```

The `DirectionalSprites` property determines what sprite to draw when using ("charging") the weapon, based on the player's current direction. The value has been omitted in the above example due to its length, but a detailed example can be [found here](https://github.com/Floogen/Archery/wiki/Directional-Sprites).

### Basic sprite example
The corresponding `weapon.png`

![](https://github.com/Floogen/Archery/blob/development/Archery/Examples/%5BArchery%5D%20Example%20Pack/Weapons/Basic%20Bow/weapon.png)

See the [example pack](https://github.com/Floogen/Archery/blob/development/Archery/Examples/%5BArchery%5D%20Example%20Pack/Weapons) for references on how to create your weapons.

&nbsp;
# Creating Ammo

### The folder structure
You will first need to create a `Ammo` folder underneath your main content pack folder.

After creating the `Ammo` folder you will want to create a sub-folder **for every ammo** you want to add, like so:
```
.
└── Ammo
    ├── Basic Arrow
    │
    └── Basic Bolt
```

You can also have sub-folders under the `Ammo` folder for organizing, like so:
```
.
└── Ammo
    ├── Bows
    │   └── Basic Arrow
    │
    └── Crossbows
        └── Basic Bolt
```

&nbsp;
## Adding the Ammo
To add a ammo to your content pack, the framework requires a `ammo.json` under each sub-folder of `Ammo`.

For example: 
```
.
└── Ammo
    ├── Basic Arrow
    │   ├── ammo.json
    │   └── ammo.png
    │
    └── Basic Bolt
        ├── ammo.json
        └── ammo.png
```

The file `ammo.json` determines the appearance and behavior for the ammo.

An overview of the primary properties for `ammo.json`:

Property |  | Description | Default
------------ | ------------- | ------------- | -------------
`Type` | **Required** | The type of the ammo, which determines what weapon can use it.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Ammo-Types). | `N/A`
`DisplayName` | Optional | The name to display, which supports translations<br/>If not given, the framework will use the `Name` property instead. | `N/A`
`Name` | **Required** | Internal name of the item. Must be unique by type within the content pack. | `N/A`
`Description` | Optional | The description shown upon hovering over the item. Supports translations. | `N/A`
`Icon` | **Required** | The icon settings to use when drawing the item in the menu. | `N/A`
`DirectionalSprites` | **Required** | List of sprites by direction, which are drawn when using the weapon.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Directional-Sprites). | `N/A`
`ProjectileSprite` | **Required** | The sprite to draw after the ammo is fired.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Projectile-Sprites). | `N/A`
`Damage` | **Required** | The damage to increase the bow's max hit by. | `N/A`

[See the Ammo Properties page](https://github.com/Floogen/Archery/wiki/Ammo-Properties) for details on all the available properties.


### Basic JSON example
This is a simple `ammo.json`, which adds a basic bow.

```jsonc
{
  "Type": "Arrow",
  "Name": "Basic Arrow",
  "Description": "A basic arrow made of wood with stone tips.",

  "BreakChance": 0.9,
  "Damage": 3,

  "Icon": {
    "Source": {
      "X": 0,
      "Y": 0,
      "Width": 16,
      "Height": 16
    }
  },

  "ProjectileSprite": {
    "Source": {
      "X": 20,
      "Y": 7,
      "Width": 8,
      "Height": 1
    }
  },
  "CollisionBox": {
    "X": 0,
    "Y": 0,
    "Width": 4,
    "Height": 4
  },

  "Tail": {
    "Source": {
      "X": 7,
      "Y": 18,
      "Width": 1,
      "Height": 1
    },
    "Offset": {
      "X": 10,
      "Y": 1
    },
    "Amount": 8,
    "SpawnIntervalInMilliseconds": 40,
    "ScaleStep": 0.01,
    "SpacingStep": 0.25
  },
  "Debris": {
    "Source": {
      "X": 0,
      "Y": 0,
      "Width": 16,
      "Height": 16
    },
    "Amount": 6
  },

  "DirectionalSprites": {
    "Sideways": [
      {
        "Source": {
          "X": 20,
          "Y": 7,
          "Width": 8,
          "Height": 1
        }
      }
    ],
    "Down": [
      {
        "Source": {
          "X": 0,
          "Y": 16,
          "Width": 16,
          "Height": 16
        }
      }
    ]
  }
}

```

The `DirectionalSprites` property determines what sprite to draw when using ("charging") the weapon, based on the player's current direction.

### Basic sprite example
The corresponding `ammo.png`

![](https://github.com/Floogen/Archery/blob/development/Archery/Examples/%5BArchery%5D%20Example%20Pack/Ammo/Basic%20Arrow/ammo.png)

See the [example pack](https://github.com/Floogen/Archery/blob/development/Archery/Examples/%5BArchery%5D%20Example%20Pack/Ammo) for references on how to create your projectiles.

***

# Next Step
If you're looking for examples, see the [example pack](https://github.com/Floogen/Archery/blob/development/Archery/Examples/%5BArchery%5D%20Example%20Pack).

See this page for a [full list of weapon properties](https://github.com/Floogen/SolidFoundations/wiki/Weapon-Properties).

See this page for a [full list of ammo properties](https://github.com/Floogen/SolidFoundations/wiki/Ammo-Properties).