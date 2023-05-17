These are templates to make content pack creation easier for standard sized items.

# Bow
The following template uses the [Basic Bow](https://github.com/Floogen/Archery/tree/development/Archery/Examples/%5BArchery%5D%20Example%20Pack/Weapons/Basic%20Bow) found in the example pack.

Sprite:

![](https://github.com/Floogen/Archery/blob/development/Archery/Examples/%5BArchery%5D%20Example%20Pack/Weapons/Basic%20Bow/weapon.png)

Template:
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

    "Scale": 3.0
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

  // The special attack to use upon right-clicking
  "SpecialAttack": {
    "Id": "PeacefulEnd.Archery/Snapshot"
  },

  // Optional, but when specified allows for the player to create this weapon if they have the requirements
  "Recipe": {
    // This unlock condition uses GameStateQuery to only show the recipe if the player has learned it
    "UnlockCondition": "PLAYER_HAS_CRAFTING_RECIPE Current ExampleAuthor.ExampleArcheryPack/Bow/Basic Bow",
    "Ingredients": [
      {
        "Id": 388,
        "Amount": 5
      },
      {
        "Id": 440,
        "Amount": 1
      }
    ],

    // The shop that the recipe will be available at
    "Shop": {
      "Owner": "Marlon",
      "Stock": 1,
      "Price": 500,

      // This unlock condition uses GameStateQuery to only sell this recipe if the player doesn't already have it
      "UnlockCondition": "!PLAYER_HAS_CRAFTING_RECIPE Current ExampleAuthor.ExampleArcheryPack/Bow/Basic Bow"
    }
  },

  // The shop that the weapon will be available at
  "Shop": {
    "Owner": "Marlon",

    // Using the value -1 tells the framework to use an infinite stock
    "Stock": -1,
    "Price": 100
  },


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

# Crossbow
The following template uses the [Basic Crossbow](https://github.com/Floogen/Archery/tree/development/Archery/Examples/%5BArchery%5D%20Example%20Pack/Weapons/Basic%20Crossbow) found in the example pack.

Sprite:

![](https://github.com/Floogen/Archery/blob/development/Archery/Examples/%5BArchery%5D%20Example%20Pack/Weapons/Basic%20Crossbow/weapon.png)

Template:
```jsonc
{
  "Type": "Crossbow",
  "Name": "Basic Crossbow",
  "Description": "A basic crossbow made of wood and string.",

  // Determines where to locate the icon sprite on weapon.png and how to display it to the player
  "Icon": {
    "Source": {
      "X": 0,
      "Y": 0,
      "Width": 16,
      "Height": 16
    }
  },
  "ConditionalIcons": [
    {
      "Source": {
        "X": 16,
        "Y": 0,
        "Width": 16,
        "Height": 16
      },

      "Conditions": [
        {
          "Name": "IsLoaded",
          "Value": true
        }
      ]
    }
  ],

  // Determines the min and max base damage (before account for any additive arrow damage)
  "DamageRange": {
    "Min": 5,
    "Max": 10
  },

  // How fast the projectile flies after being fired
  "ProjectileSpeed": 10.5,

  // The time (in milliseconds) for the bow to fully charge
  "ChargeTimeRequiredMilliseconds": 1000,
  "AmmoCountOnReload": 3,

  // Optional, but when specified allows for the player to create this weapon if they have the requirements
  "Recipe": {
    // This unlock condition uses GameStateQuery to only show the recipe if the player has learned it
    "UnlockCondition": "PLAYER_HAS_CRAFTING_RECIPE Current ExampleAuthor.ExampleArcheryPack/Crossbow/Basic Crossbow",
    "Ingredients": [
      {
        "Id": 388,
        "Amount": 5
      },
      {
        "Id": 440,
        "Amount": 1
      }
    ],

    // The shop that the recipe will be available at
    "Shop": {
      "Owner": "Marlon",
      "Stock": 1,
      "Price": 500,

      // This unlock condition uses GameStateQuery to only sell this recipe if the player doesn't already have it
      "UnlockCondition": "!PLAYER_HAS_CRAFTING_RECIPE Current ExampleAuthor.ExampleArcheryPack/Crossbow/Basic Crossbow"
    }
  },

  // The shop that the weapon will be available at
  "Shop": {
    "Owner": "Marlon",

    // Using the value -1 tells the framework to use an infinite stock
    "Stock": -1,
    "Price": 100
  },


  // The following determines what bow and arm sprites to draw based on the direction and other given conditions
  "DirectionalSprites": {
    // Start of upward facing sprites
    "Up": [
      {
        "Source": {
          "X": 32,
          "Y": 16,
          "Width": 16,
          "Height": 16
        },
        "Conditions": [
          {
            "Name": "IsLoaded",
            "Value": true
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
              "X": 48,
              "Y": 0,
              "Width": 16,
              "Height": 32
            }
          }
        ]
      },
      {
        "Source": {
          "X": 64,
          "Y": 0,
          "Width": 16,
          "Height": 16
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
              "X": 32,
              "Y": 0,
              "Width": 16,
              "Height": 32
            }
          },
          {
            "Type": "Front",
            "Source": {
              "X": 48,
              "Y": 0,
              "Width": 16,
              "Height": 32
            }
          }
        ]
      },
      {
        "Source": {
          "X": 64,
          "Y": 0,
          "Width": 16,
          "Height": 16
        },
        "Conditions": [
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "LessThan",
            "Value": 0.9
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
              "X": 32,
              "Y": 0,
              "Width": 16,
              "Height": 32
            },
            "Offset": {
              "X": 0,
              "Y": 1
            }
          },
          {
            "Type": "Front",
            "Source": {
              "X": 48,
              "Y": 0,
              "Width": 16,
              "Height": 32
            },
            "Offset": {
              "X": 0,
              "Y": 1
            }
          }
        ]
      },
      {
        "Source": {
          "X": 64,
          "Y": 0,
          "Width": 16,
          "Height": 16
        },
        "Conditions": [
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "GreaterThanOrEqualTo",
            "Value": 0.9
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
            },
            "Offset": {
              "X": 0,
              "Y": 2
            }
          },
          {
            "Type": "Front",
            "Source": {
              "X": 48,
              "Y": 0,
              "Width": 16,
              "Height": 32
            },
            "Offset": {
              "X": 0,
              "Y": 2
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
          "Y": 16,
          "Width": 16,
          "Height": 16
        },
        "Offset": {
          "X": 0,
          "Y": 64
        },
        "Conditions": [
          {
            "Name": "IsLoaded",
            "Value": true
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
          }
        ]
      },
      {
        "Source": {
          "X": 0,
          "Y": 32,
          "Width": 16,
          "Height": 16
        },
        "Offset": {
          "X": 0,
          "Y": 64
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
          "X": 16,
          "Y": 32,
          "Width": 16,
          "Height": 16
        },
        "Offset": {
          "X": 0,
          "Y": 64
        },
        "Conditions": [
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "LessThan",
            "Value": 0.9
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
              "X": 16,
              "Y": 32,
              "Width": 16,
              "Height": 32
            }
          }
        ]
      },
      {
        "Source": {
          "X": 32,
          "Y": 32,
          "Width": 16,
          "Height": 16
        },
        "Offset": {
          "X": 0,
          "Y": 64
        },
        "Conditions": [
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "GreaterThanOrEqualTo",
            "Value": 0.9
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
              "X": 32,
              "Y": 32,
              "Width": 16,
              "Height": 32
            }
          }
        ]
      }
    ],

    // Start of left and right sprites
    "Right": [
      {
        "HideAmmo": true,
        "Source": {
          "X": 16,
          "Y": 16,
          "Width": 16,
          "Height": 16
        },
        "Offset": {
          "X": 4,
          "Y": -2
        },
        "Conditions": [
          {
            "Name": "IsLoaded",
            "Value": true
          }
        ],

        "Arms": [
          {
            "Type": "Front",
            "Source": {
              "X": 19,
              "Y": 14,
              "Width": 10,
              "Height": 4
            }
          }
        ]
      },
      {
        "DisableRotation": true,
        "HideAmmo": true,
        "Source": {
          "X": 0,
          "Y": 48,
          "Width": 16,
          "Height": 16
        },
        "Offset": {
          "X": 2,
          "Y": 2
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
            "Type": "Front",
            "DisableRotation": true,
            "Source": {
              "X": 19,
              "Y": 14,
              "Width": 10,
              "Height": 4
            },
            "Offset": {
              "X": 0,
              "Y": 1
            }
          }
        ]
      },
      {
        "DisableRotation": true,
        "HideAmmo": true,
        "Source": {
          "X": 0,
          "Y": 48,
          "Width": 16,
          "Height": 16
        },
        "Offset": {
          "X": 1,
          "Y": 2
        },
        "Conditions": [
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "LessThan",
            "Value": 0.9
          },
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "GreaterThanOrEqualTo",
            "Value": 0.5
          }
        ],

        "Arms": [
          {
            "Type": "Front",
            "DisableRotation": true,
            "Source": {
              "X": 19,
              "Y": 14,
              "Width": 10,
              "Height": 4
            },
            "Offset": {
              "X": 0,
              "Y": 2
            }
          }
        ]
      },
      {
        "DisableRotation": true,
        "HideAmmo": true,
        "Source": {
          "X": 0,
          "Y": 48,
          "Width": 16,
          "Height": 16
        },
        "Offset": {
          "X": 2,
          "Y": 2
        },
        "Conditions": [
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "GreaterThanOrEqualTo",
            "Value": 0.9
          }
        ],

        "Arms": [
          {
            "Type": "Front",
            "DisableRotation": true,
            "Source": {
              "X": 19,
              "Y": 14,
              "Width": 10,
              "Height": 4
            },
            "Offset": {
              "X": 0,
              "Y": 1
            }
          }
        ]
      }
    ],
    "Left": [
      {
        "HideAmmo": true,
        "Source": {
          "X": 16,
          "Y": 16,
          "Width": 16,
          "Height": 16
        },
        "Offset": {
          "X": 4,
          "Y": 1
        },
        "Conditions": [
          {
            "Name": "IsLoaded",
            "Value": true
          }
        ],

        "Arms": [
          {
            "Type": "Front",
            "Source": {
              "X": 19,
              "Y": 14,
              "Width": 10,
              "Height": 4
            }
          }
        ]
      },
      {
        "FlipHorizontally": true,
        "DisableRotation": true,
        "HideAmmo": true,
        "Source": {
          "X": 0,
          "Y": 48,
          "Width": 16,
          "Height": 16
        },
        "Offset": {
          "X": -18,
          "Y": 2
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
            "Type": "Front",
            "FlipHorizontally": true,
            "DisableRotation": true,
            "Source": {
              "X": 19,
              "Y": 14,
              "Width": 10,
              "Height": 4
            },
            "Offset": {
              "X": -44,
              "Y": 1
            }
          }
        ]
      },
      {
        "FlipHorizontally": true,
        "DisableRotation": true,
        "HideAmmo": true,
        "Source": {
          "X": 0,
          "Y": 48,
          "Width": 16,
          "Height": 16
        },
        "Offset": {
          "X": -17,
          "Y": 2
        },
        "Conditions": [
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "LessThan",
            "Value": 0.9
          },
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "GreaterThanOrEqualTo",
            "Value": 0.5
          }
        ],

        "Arms": [
          {
            "Type": "Front",
            "FlipHorizontally": true,
            "DisableRotation": true,
            "Source": {
              "X": 19,
              "Y": 14,
              "Width": 10,
              "Height": 4
            },
            "Offset": {
              "X": -44,
              "Y": 2
            }
          }
        ]
      },
      {
        "FlipHorizontally": true,
        "DisableRotation": true,
        "HideAmmo": true,
        "Source": {
          "X": 0,
          "Y": 48,
          "Width": 16,
          "Height": 16
        },
        "Offset": {
          "X": -18,
          "Y": 2
        },
        "Conditions": [
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "GreaterThanOrEqualTo",
            "Value": 0.9
          }
        ],

        "Arms": [
          {
            "Type": "Front",
            "FlipHorizontally": true,
            "DisableRotation": true,
            "Source": {
              "X": 19,
              "Y": 14,
              "Width": 10,
              "Height": 4
            },
            "Offset": {
              "X": -44,
              "Y": 1
            }
          }
        ]
      }
    ]
  }
}
```

# Arrow
The following template uses the [Basic Arrow](https://github.com/Floogen/Archery/tree/development/Archery/Examples/%5BArchery%5D%20Example%20Pack/Ammo/Basic%20Arrow) found in the example pack.

Sprite:

![](https://github.com/Floogen/Archery/tree/development/Archery/Examples/%5BArchery%5D%20Example%20Pack/Ammo/Basic%20Arrow/ammo.png)

Template:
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

  "Trail": {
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


  "Recipe": {
    "UnlockCondition": "PLAYER_HAS_CRAFTING_RECIPE Current ExampleAuthor.ExampleArcheryPack/Arrow/Basic Arrow",
    "Ingredients": [
      {
        "Id": 388,
        "Amount": 5
      },
      {
        "Id": 390,
        "Amount": 2
      }
    ],
    "OutputAmount": 5,

    "Shop": {
      "Owner": "Marlon",
      "Stock": 1,
      "Price": 500,

      "UnlockCondition": "!PLAYER_HAS_CRAFTING_RECIPE Current ExampleAuthor.ExampleArcheryPack/Arrow/Basic Arrow"
    }
  },

  // Sell an infinite number of arrows at Marlon's shop
  "Shop": {
    "Owner": "Marlon",
    "Stock": -1,
    "Price": 10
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

# Bolt
The following template uses the [Basic Bolt](https://github.com/Floogen/Archery/tree/development/Archery/Examples/%5BArchery%5D%20Example%20Pack/Ammo/Basic%20Bolt) found in the example pack.

Sprite:

![](https://github.com/Floogen/Archery/tree/development/Archery/Examples/%5BArchery%5D%20Example%20Pack/Ammo/Basic%20Bolt/ammo.png)

Template:
```jsonc
{
  "Type": "Bolt",
  "Name": "Basic Bolt",
  "Description": "A basic bolt made of wood with stone tips.",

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
      "X": 23,
      "Y": 7,
      "Width": 5,
      "Height": 1
    },
    "CollisionBox": {
      "X": 0,
      "Y": 0,
      "Width": 4,
      "Height": 4
    }
  },

  "DirectionalSprites": {
    "Sideways": [
      {
        "Source": {
          "X": 23,
          "Y": 7,
          "Width": 5,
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
  },

  "BreakChance": 0.9,
  "Debris": {
    "Source": {
      "X": 0,
      "Y": 0,
      "Width": 16,
      "Height": 16
    },
    "Amount": 6
  },
  "Damage": 3,

  "Recipe": {
    "UnlockCondition": "PLAYER_HAS_CRAFTING_RECIPE Current ExampleAuthor.ExampleArcheryPack/Bolt/Basic Bolt",
    "Ingredients": [
      {
        "Id": 388,
        "Amount": 5
      },
      {
        "Id": 390,
        "Amount": 2
      }
    ],
    "OutputAmount": 5,

    "Shop": {
      "Owner": "Marlon",
      "Stock": 1,
      "Price": 500,

      "UnlockCondition": "!PLAYER_HAS_CRAFTING_RECIPE Current ExampleAuthor.ExampleArcheryPack/Bolt/Basic Bolt"
    }
  },

  // Sell an infinite number of bolts at Marlon's shop
  "Shop": {
    "Owner": "Marlon",
    "Stock": -1,
    "Price": 10
  }
}
```