...A content pack for **Archery** allows mod authors to create custom range weapons, ammo and related recipes with the following benefits:
* Completely customizable weapons and projectiles (damage, speed, visuals, etc.)
* Dynamic, animation-supported textures with optional conditions
* Custom material cost and recipe unlock conditions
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
`DisplayName` | **Optional** | The name to display, which supports translations<br/>If not given, the framework will use the `Name` property instead. | `N/A`
`Name` | **Required** | Internal name of the item. Must be unique within the content pack. | `N/A`
`Description` | **Optional** | The description shown upon hovering over the item. Supports translations. | `N/A`
`Icon` | **Required** | The icon settings to use when drawing the item in the menu. | `N/A`
`DirectionalSprites` | **Required** | List of sprites by direction, which are drawn when using the weapon.<br/>[See this page for details](https://github.com/Floogen/Archery/wiki/Directional-Sprites). | `N/A`
`DamageRange` | **Required** | The min and max damage range for the bow. | `N/A`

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
    // Start of upward facing sprites
    "Up": [
      {
        "Source": {
          "X": 64,
          "Y": 32,
          "Width": 16,
          "Height": 32
        },
        "Conditions": [
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "LessThan",
            "Value": 0.5
          }
        ],

        "Arms": [
          {
            "Type": "Back",
            "Source": {
              "X": 64,
              "Y": 0,
              "Width": 16,
              "Height": 32
            }
          },
          {
            "Type": "Front",
            "Source": {
              "X": 0,
              "Y": 32,
              "Width": 16,
              "Height": 32
            }
          }
        ]
      },
      {
        "Source": {
          "X": 64,
          "Y": 32,
          "Width": 16,
          "Height": 32
        },
        "Conditions": [
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "LessThan",
            "Value": 0.8
          },
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "GreaterThanOrEqualTo",
            "Value": 0.5
          }
        ],

        "Arms": [
          {
            "Type": "Back",
            "Source": {
              "X": 80,
              "Y": 0,
              "Width": 16,
              "Height": 32
            }
          },
          {
            "Type": "Front",
            "Source": {
              "X": 0,
              "Y": 32,
              "Width": 16,
              "Height": 32
            }
          }
        ]
      },
      {
        "Source": {
          "X": 64,
          "Y": 32,
          "Width": 16,
          "Height": 32
        },
        "Conditions": [
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "GreaterThanOrEqualTo",
            "Value": 0.8
          }
        ],

        "Arms": [
          {
            "Type": "Back",
            "Source": {
              "X": 96,
              "Y": 0,
              "Width": 16,
              "Height": 32
            }
          },
          {
            "Type": "Front",
            "Source": {
              "X": 0,
              "Y": 32,
              "Width": 16,
              "Height": 32
            }
          }
        ]
      }
    ],

    // Start of downward facing sprites
    "Down": [
      {
        "Source": {
          "X": 0,
          "Y": 32,
          "Width": 16,
          "Height": 32
        },
        "Conditions": [
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "LessThan",
            "Value": 0.5
          }
        ],

        "Arms": [
          {
            "Type": "Back",
            "Source": {
              "X": 0,
              "Y": 0,
              "Width": 16,
              "Height": 32
            }
          },
          {
            "Type": "Front",
            "Source": {
              "X": 0,
              "Y": 32,
              "Width": 16,
              "Height": 32
            }
          }
        ]
      },
      {
        "Source": {
          "X": 0,
          "Y": 32,
          "Width": 16,
          "Height": 32
        },
        "Conditions": [
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "LessThan",
            "Value": 0.8
          },
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "GreaterThanOrEqualTo",
            "Value": 0.5
          }
        ],

        "Arms": [
          {
            "Type": "Back",
            "Source": {
              "X": 16,
              "Y": 0,
              "Width": 16,
              "Height": 32
            }
          },
          {
            "Type": "Front",
            "Source": {
              "X": 0,
              "Y": 32,
              "Width": 16,
              "Height": 32
            }
          }
        ]
      },
      {
        "Source": {
          "X": 0,
          "Y": 32,
          "Width": 16,
          "Height": 32
        },
        "Conditions": [
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "GreaterThanOrEqualTo",
            "Value": 0.8
          }
        ],

        "Arms": [
          {
            "Type": "Back",
            "Source": {
              "X": 32,
              "Y": 0,
              "Width": 16,
              "Height": 32
            }
          },
          {
            "Type": "Front",
            "Source": {
              "X": 0,
              "Y": 32,
              "Width": 16,
              "Height": 32
            }
          }
        ]
      }
    ],

    // Start of left and right sprites
    "Sideways": [
      {
        "AmmoOffset": {
          "X": -2,
          "Y": 0
        },
        "Source": {
          "X": 16,
          "Y": 32,
          "Width": 16,
          "Height": 32
        },
        "Conditions": [
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "LessThan",
            "Value": 0.5
          }
        ],

        "Arms": [
          {
            "Type": "Back",
            "Source": {
              "X": 48,
              "Y": 32,
              "Width": 16,
              "Height": 32
            }
          },
          {
            "Type": "Front",
            "Source": {
              "X": 64,
              "Y": 32,
              "Width": 16,
              "Height": 32
            }
          }
        ]
      },
      {
        "AmmoOffset": {
          "X": -3,
          "Y": 0
        },
        "Source": {
          "X": 32,
          "Y": 32,
          "Width": 16,
          "Height": 32
        },
        "Conditions": [
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "LessThan",
            "Value": 0.8
          },
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "GreaterThanOrEqualTo",
            "Value": 0.5
          }
        ],

        "Arms": [
          {
            "Type": "Back",
            "Source": {
              "X": 48,
              "Y": 32,
              "Width": 16,
              "Height": 32
            }
          },
          {
            "Type": "Front",
            "Source": {
              "X": 80,
              "Y": 32,
              "Width": 16,
              "Height": 32
            }
          }
        ]
      },
      {
        "AmmoOffset": {
          "X": -4,
          "Y": 0
        },
        "Source": {
          "X": 48,
          "Y": 32,
          "Width": 16,
          "Height": 32
        },
        "Conditions": [
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "GreaterThanOrEqualTo",
            "Value": 0.8
          }
        ],

        "Arms": [
          {
            "Type": "Back",
            "Source": {
              "X": 48,
              "Y": 32,
              "Width": 16,
              "Height": 32
            }
          },
          {
            "Type": "Front",
            "Source": {
              "X": 96,
              "Y": 32,
              "Width": 16,
              "Height": 32
            }
          }
        ]
      }
    ]
  }
}
```

The `DirectionalSprites` property determines what sprite to draw when using ("charging") the weapon.
