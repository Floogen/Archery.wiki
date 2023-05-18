Conditional sprites are [Sprites](https://github.com/Floogen/Archery/wiki/Sprites) that utilize [Conditions](https://github.com/Floogen/Archery/wiki/Conditions-Property) via their `Conditions` property. Utilizing this property allows for animated textures and custom sprite behavior.

### Basic Example
For a basic example, the [Basic Crossbow](https://github.com/Floogen/Archery/blob/development/Archery/Examples/%5BArchery%5D%20Example%20Pack/Weapons/Basic%20Crossbow/weapon.json) uses `ConditionalIcon` property to draw a different sprite after the weapon has been loaded with bolts:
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
  ...
}
```

### Complex Example
For a more complex example, the [Magic Bow](https://github.com/Floogen/Archery/blob/development/Archery/Examples/%5BArchery%5D%20Example%20Pack/Weapons/Magic%20Bow/weapon.json) uses `Conditions` in its [Directional Sprites](https://github.com/Floogen/Archery/wiki/Directional-Sprites). Specifically, it animates when held after being fully charged:
```jsonc
{
  "Type": "Bow",
  "Name": "Magic Bow",
  "Description": "A magic bow that requires no arrows to fire.",

  ...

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
            "Operator": "LessThan",
            "Value": 1.0
          },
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
      },
      {
        "AmmoOffset": {
          "X": -4,
          "Y": 0
        },
        "Source": {
          "X": 48,
          "Y": 0,
          "Width": 16,
          "Height": 32
        },
        "Conditions": [
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "GreaterThanOrEqualTo",
            "Value": 1.0
          },
          {
            "Name": "FrameDuration",
            "Value": 150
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
      },
      {
        "AmmoOffset": {
          "X": -4,
          "Y": 0
        },
        "Source": {
          "X": 64,
          "Y": 0,
          "Width": 16,
          "Height": 32
        },
        "Conditions": [
          {
            "Name": "CurrentChargingPercentage",
            "Operator": "GreaterThanOrEqualTo",
            "Value": 1.0
          },
          {
            "Name": "FrameDuration",
            "Value": 300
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