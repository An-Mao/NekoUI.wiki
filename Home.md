# NekoUI

Welcome to the NekoUI wiki!
ver 0.0.13+


## Config file  
[config.json](#config.json)  
[hide-gui.json](#hide-gui.json)  
[hotbar.json](#hotbar.json)  
[menu.json](#menu.json)  
[mob-direction.json](#mob-direction.json)  
[screen-elements.json](#screen-elements.json)  

### config.json
```
{
  "renderScreenElement": true,
  "outputGuiId": false,
  "menu": true
}
```  
true Enable, false Disable.  

### hide-gui.json
```
[
  "minecraft:experience_bar",
  "minecraft:hotbar",
  "minecraft:player_health",
  "minecraft:food_level",
  "minecraft:armor_level",
  "minecraft:air_level"
]
```  
Gui ID to be disabled, ID can be viewed by opening outputGuiId


### hotbar.json
```
{
  "enable": true,
  "dynamicDisplay": false,
  "startX": "center",
  "startY": "bottom",
  "x": 7,
  "y": -24,
  "space": 17,
  "direction": "horizontal"
}
```  
direction:horizontal / vertical;


### menu.json
```
{
  "1": {
    "name": "slot?0",
    "type": 2,
    "value": "49"
  },
  "2": {
    "name": "slot?1",
    "type": 2,
    "value": "50"
  },
  "3": {
    "name": "slot?2",
    "type": 2,
    "value": "51"
  },
  "4": {
    "name": "slot?3",
    "type": 2,
    "value": "52"
  },
  "5": {
    "name": "slot?4",
    "type": 2,
    "value": "53"
  },
  "6": {
    "name": "slot?5",
    "type": 2,
    "value": "54"
  },
  "7": {
    "name": "slot?6",
    "type": 2,
    "value": "55"
  },
  "8": {
    "name": "slot?7",
    "type": 2,
    "value": "56"
  },
  "9": {
    "name": "slot?8",
    "type": 2,
    "value": "57"
  },
  "10": {
    "name": "send message",
    "type": 0,
    "value": "test"
  },
  "11": {
    "name": "send command",
    "type": 1,
    "value": "time set day"
  },
  "12": {
    "name": "item?minecraft:apple",
    "type": 1,
    "value": "time set night"
  }
}
```  
"1/2/3": Custom ids can be characters;
"name": Content to display；
> Advanced Display type?value;
>   
> type:slot  
> value:Player Inventory Grid Index(0,1,2,3,4,5...)  
>    
> type:item  
> value:modid:item   
"type": 0 -> chat msg, 1 -> command msg, 2 -> key sim;  

### mob-direction.json
```
{
  "enable": true,
  "dynamicDisplay":true,
  "poiShowRadius":80,
  "poiRadius":22,
  "poiSize":11,
  "poiMaxSize": 11,
  "poiMinSize": 2,
  "ratio":-0.5
}
```  



### screen-elements.json
```
{
  "custom_id_name": {
    "x": "left",
    "y": "center",
    "pos": [
      10,
      0,
      0
    ],
    "elements": [
      {
        "pos": [
          0,
          0
        ],
        "type": 0,
        "parameter": {
          "mod": "minecraft",
          "path": "textures/mob_effect/strength.png",
          "width": 10,
          "height": 10
        }
      },
      {
        "pos": [
          10,
          0
        ],
        "type": 2,
        "parameter": {
          "key": "atkWithItem",
          "color": "rainbow"
        }
      }
    ]
  },
  "exp": {
    "x": "left",
    "y": "center",
    "pos": [
      10,
      12,
      0
    ],
    "elements": [
      {
        "pos": [
          0,
          0
        ],
        "type": 0,
        "parameter": {
          "mod": "minecraft",
          "path": "textures/item/experience_bottle.png",
          "width": 10,
          "height": 10
        }
      },
      {
        "pos": [
          10,
          0
        ],
        "type": 2,
        "parameter": {
          "key": "lvl",
          "color": "ffffff"
        }
      }
    ]
  },
  "hunger": {
    "x": "left",
    "y": "center",
    "pos": [
      10,
      24,
      0
    ],
    "elements": [
      {
        "pos": [
          0,
          0
        ],
        "type": 0,
        "parameter": {
          "mod": "minecraft",
          "path": "textures/mob_effect/hunger.png",
          "width": 10,
          "height": 10
        }
      },
      {
        "pos": [
          10,
          0
        ],
        "type": 2,
        "parameter": {
          "key": "hunger",
          "color": "ffffff"
        }
      }
    ]
  },
  "luck": {
    "x": "left",
    "y": "center",
    "pos": [
      10,
      36,
      0
    ],
    "elements": [
      {
        "pos": [
          0,
          0
        ],
        "type": 0,
        "parameter": {
          "mod": "minecraft",
          "path": "textures/mob_effect/luck.png",
          "width": 10,
          "height": 10
        }
      },
      {
        "pos": [
          10,
          0
        ],
        "type": 2,
        "parameter": {
          "key": "luck",
          "color": "ffffff"
        }
      }
    ]
  },
  "speed": {
    "x": "left",
    "y": "center",
    "pos": [
      10,
      48,
      0
    ],
    "elements": [
      {
        "pos": [
          0,
          0
        ],
        "type": 0,
        "parameter": {
          "mod": "minecraft",
          "path": "textures/mob_effect/speed.png",
          "width": 10,
          "height": 10
        }
      },
      {
        "pos": [
          10,
          0
        ],
        "type": 2,
        "parameter": {
          "key": "speed",
          "color": "ffffff"
        }
      }
    ]
  },
  "health": {
    "x": "left",
    "y": "center",
    "pos": [
      10,
      60,
      0
    ],
    "elements": [
      {
        "pos": [
          0,
          0
        ],
        "type": 0,
        "parameter": {
          "mod": "minecraft",
          "path": "textures/mob_effect/regeneration.png",
          "width": 10,
          "height": 10
        }
      },
      {
        "pos": [
          10,
          0
        ],
        "type": 2,
        "parameter": {
          "key": "health",
          "color": "ffffff"
        }
      }
    ]
  },
  "armor": {
    "x": "left",
    "y": "center",
    "pos": [
      10,
      70,
      0
    ],
    "elements": [
      {
        "pos": [
          0,
          0
        ],
        "type": 0,
        "parameter": {
          "mod": "minecraft",
          "path": "textures/item/iron_chestplate.png",
          "width": 10,
          "height": 10
        }
      },
      {
        "pos": [
          10,
          0
        ],
        "type": 2,
        "parameter": {
          "key": "armor",
          "color": "ffffff"
        }
      }
    ]
  },
  "armor_toughness": {
    "x": "left",
    "y": "center",
    "pos": [
      10,
      80,
      0
    ],
    "elements": [
      {
        "pos": [
          0,
          0
        ],
        "type": 0,
        "parameter": {
          "mod": "minecraft",
          "path": "textures/item/netherite_chestplate.png",
          "width": 10,
          "height": 10
        }
      },
      {
        "pos": [
          10,
          0
        ],
        "type": 2,
        "parameter": {
          "key": "armorToughness",
          "color": "ffffff"
        }
      }
    ]
  },
  "air": {
    "x": "left",
    "y": "center",
    "pos": [
      10,
      90,
      0
    ],
    "elements": [
      {
        "pos": [
          0,
          0
        ],
        "type": 0,
        "parameter": {
          "mod": "minecraft",
          "path": "textures/mob_effect/water_breathing.png",
          "width": 10,
          "height": 10
        }
      },
      {
        "pos": [
          10,
          0
        ],
        "type": 2,
        "parameter": {
          "key": "airSupply",
          "color": "ffffff"
        }
      }
    ]
  },
  "name": {
    "x": "left",
    "y": "center",
    "pos": [
      10,
      100,
      0
    ],
    "elements": [
      {
        "pos": [
          0,
          0
        ],
        "type": 0,
        "parameter": {
          "mod": "minecraft",
          "path": "textures/mob_effect/water_breathing.png",
          "width": 10,
          "height": 10
        }
      },
      {
        "pos": [
          10,
          0
        ],
        "type": 2,
        "parameter": {
          "key": "playerName.js",
          "color": "rainbow"
        }
      }
    ]
  }
}
```  
"x":center,right,left  
"y":center,bottom,top  
"pos": [x,y,z]  
  As opposed to xy,The higher the z, the higher the priority.  
"elements": Array of any number greater than 0
> pos:[x,y] relative to the position of the previous pos.  
> type: 0 or 1  

>> image(0)  
>>> mod: moid  
>>> path: path  
>>> width: image width  
>>> height: image height  

>> key(1)  
>>> If it ends in .js, it will be executed as js code and the corresponding file path should be 'config/NekoUI/JavaScript/'.  
>>> The following variables are passed in:  
>>> player = localPlayer obj  
>>> playerData = localPlayer nbt  

>> Other permitted   
>>> "xp","lvl","health","maxHealth","hunger","atk","atkWithItem","luck","speed","posX","posY","posZ","dayTime","gameTime","airSupply","armor","armorToughness","attackSpeed","attackKnockBack","serverPing";  

>color: Integer color，If it is 'rainbow', it will be displayed as a dynamic color.

