# NekoUI

Welcome to visit the Neko UI Wiki
Applicable to versions **24.08.1700** and above

**This page is based on the Chinese translation, there may be errors, welcome to point out!**

## List of configuration files  

- [config.json](#configjson)
- [hide-gui.json](#hide-guijson)
- [hotbar.json](#hotbarjson)
- [menu-config.json](#menu-configjson)
- [mob-direction.json](#mob-directionjson)
- [screen-elements.json](#screen-elementsjson)
- [ban-screen.json](#ban-screenjson)
- [health-bar.json](#health-barjson)
- [pages.json](#pagesjson)
- [projects.json](#projectsjson)  

<br>

## config.json
***
```
{
  "renderScreenElement": true,//Render screen elements. When turned off, no content in screen-elements.json will be rendered.
  "outputGuiId": false,//Output the registered ID of Gui. This function has been invalid since 1.2x.x.
  "outputScreenPathName": false,//Output the path of the screen interface (Screen).
  "menu": true,//Shortcut menu.
  "autoPage": false//Auto page mode of the menu. When enabled, pages are automatically generated based on the content of projects.json.
}
```
<br>


## hide-gui.json
***
```
[
  "minecraft:experience_bar",//Format: modid:id
  "minecraft:hotbar"
]
```  
Disable the display of certain guis. It becomes invalid after 1.2x.x. When renderScreenElement is enabled, some original elements are automatically disabled.


## hotbar.json
***
Configuration file for rendering the shortcut bar
```
{
  "enable": true,//Whether to enable.
  "dynamicDisplay": false,//Dynamic display.
  "startX": "center",//The origin X coordinate of the rendering. 【center】is the center of the screen, 【right】is the width of the screen, and other contents are 0.
  "startY": "bottom",//The origin Y coordinate of the rendering. 【center】is the center of the screen, 【bottom】is the height of the screen, and other contents are 0.
  "x": 7,//X-axis offset.
  "y": -24,//Y-axis offset.
  "space": 17,//The spacing of each grid.
  "direction": "horizontal"//Direction, <horizontal>Horizontal, <vertical>Vertical
}
```   


## projects.json
***
Project configuration file
```
{
  "1": {//Project ID can be non-numeric
    "name": "slot?0",
           //The displayed content. Except for the following cases, it is directly rendered as text.
           //When it is 【slot?x】, it displays the player's item, where x is the index of the item grid.
           //When it is 【item?modid:item】, the item is rendered. modid is the id of the mod, and item is the registered id of the item.
           //When it is 【image?modid:path/image】, the image is rendered.
    "type": 2, //Operation type 【0】Send ordinary chat messages, 【1】Send commands, 【2】Simulate key presses, 【3】Run Js scripts.
    "value": "49" //Operation value. In the simulated key press mode, it needs to be the key value. In the script mode, it needs to be the js file name. The js file should be located in the JavaScript folder of this mod.
  }
}
```  
Note: In the script mode, the following variables have been passed to js and can be used directly  
> minecraft: The Minecraft instance. 

## mob-direction.json
***
Mob direction indicator configuration file  
```
{
  "enable": true,//Whether to enable.
  "dynamicDisplay": true,//Dynamic display size.
  "poiShowRadius": 80,//Rendering radius.
  "poiSize": 11,//Size of the point for rendering.
  "poiRadius": 22,//Render the mobs within this distance.
  "poiMaxSize": 9,//Maximum size of the point for rendering.
  "poiMinSize": 2,//Minimum size of the point for rendering.
  "ratio": -0.5,//Scaling ratio.
  "onlyLivingEntity": true,//Render only living entities.
  "notInListMode": true,//Render when the mob is not in the list.
  "entityList": {//Entity list.
    "minecraft.chest_minecart": true//【modid:entity】 When it is true, it will be rendered regardless of any situation. When it is false, it will not be rendered regardless of any situation.
  },
  "defaultColor": "0xFF000000",//Default rendering color.
  "useEggColor": true,//Generate the rendering color of each entity based on the spawn egg.
  "eggLayerIndex": 0,//Spawn egg layer index.
  "entityColors": {//Color list of entity points.
    "minecraft.player": "0x56FFFFFF"//The rendering color of each entity point can be set separately.
  }
}
```  



## screen-elements.json
***
```
{
  "custom_id_name": {//Custom ID.
    "x": "left",//The origin X coordinate of the rendering. 【center】is the center of the screen, 【right】is the width of the screen, and other contents are 0.
    "y": "center",//The origin Y coordinate of the rendering. 【center】is the center of the screen, 【bottom】is the height of the screen, and other contents are 0.
    "pos": [//Offset.
      10,//X-axis offset.
      0,//Y-axis offset.
      0//Z-axis offset. The higher the z, the upper the rendering layer (just the layer is upper, not the distance is upper. The higher the z, the smaller the probability of being blocked by other elements, but it is not that the higher the better).
    ],
    "elements": [//Rendering elements.
      {
        "pos": [//Coordinate offset. The offset here is relative to the pos with the z-axis above for the convenience of the requirements of the rendering coordinate when there are multiple rendering elements.
          0,//X-axis offset.
          0//Y-axis offset.
        ],
        "type": 0,//Rendering type. In the high version, it has been changed to text format, although filling in numbers can also be used. 【0 or Image】Render an image.
        "parameter": {//Rendering parameters. Different modes have different parameter requirements.
          "mod": "minecraft",//The mod of the image to be referenced.
          "path": "textures/mob_effect/strength.png",//Image path.
          "width": 10,//Rendering width.
          "height": 10//Rendering height.
        }
      },
      {
        "pos": [//Coordinate offset. The offset here is relative to the pos with the z-axis above for the convenience of the requirements of the rendering coordinate when there are multiple rendering elements.
          10,
          0
        ],
        "type": 2,//Rendering type.
        "parameter": {//Parameters.
          "key": "atkWithItem",
          "color": "rainbow"//0xffffffff format. When it is "rainbow", it is a dynamic rainbow color.
        }
      }
    ]
  }
}
```  
Rendering types  
> The following require four necessary parameters (mod, path, width, height).
>> 【**0** or **Image**】Render an image.  
>
> The following require two necessary parameters (key, color).
>> 【**1** or **Self**】Render the content of the key.
>> 【**2** or **Custom**】Get information based on the key and then render. The key supports the following contents ("xp", "lvl", "health", "maxHealth", "hunger", "atk", "atkWithItem", "luck", "speed", "posX", "posY", "posZ", "dayTime", "gameTime", "airSupply", "armor", "armorToughness", "attackSpeed", "attackKnockBack", "serverPing"), and other contents are invalid.
>> 【**3** or **PlayerData**】Get the player's attributes based on the Key and then render. The key is the registered ID of the attribute modifier.
>> 【**4** or **Js**】Execute the js script. If the content is returned, it is rendered. The script can also render itself. The key is the js file, and the file should be located in the JavaScript folder of this mod.
>
> The following requires one necessary parameter (key).
>> 【**5** or **Slot**】Render the item in the player's item slot. The key is the grid index.   


Note: In the script mode, the following variables have been passed to js and can be used directly.  
> x: The x point of the drawing.  
> y: The y point of the drawing.  
> screenWidth: The width of the screen.  
> screenHeight: The height of the screen.  
> server: The connected server.  
> player: The local player.  
> playerNbt: The nbt of the player.  
> guiGraphics: The drawing class. Content can be drawn using this variable.  
> minecraft: Minecraft instance.  

## health-bar.json
***
```
{
  "enable": true,//Enable the mob health bar.
  "renderDistance": 30,//Rendering distance.
  "renderTop": 0.5,//Rendering top position.
  "renderHealthBar": true,//Render the health bar.
  "renderHealthBarText": true,//Render the health text.
  "renderEffect": true,//Render the mob effect.
  "effectRenderImage": true,//Render the effect image.
  "effectImageRotationAngle": 10000,//Rotation offset of the effect image.
  "renderOnlyView": true//Render only the mobs seen.
}
```

## menu-config.json
***
```
{//This file is only valid when the automatic page mode is enabled.
  "sectors": 9,//Number of items per page.
  "innerRadius": 20,//Inner circle radius.
  "outerRadius": 80,//Outer circle radius.
  "SelectColor": "50ffffff",//Deprecated.
  "UsualColor": "70000000"//Deprecated.
}
```
## pages.json
***
```
{//This file is only valid when the automatic page mode is disabled.
  "page1": {//Page ID.
    "title": "Item Page",//Page title.
    "projectNumber": 9,//Number of page elements.
    "innerRadius": 30,//Inner circle radius.
    "outerRadius": 60,//Outer circle radius.
    "projects": {//Projects.
      "1": {//Index of the page project.
        "key": "2",//Project ID. It should be the project ID in projects.json.
        "textNormalColor": "0xff00ffff",//Normal color of the text. When it is "auto", the color of the color scheme is used.
        "textHighlightColor": "0xff00ff00",//Highlight color of the text. When it is "auto", the color of the color scheme is used.
        "backgroundNormalColor": "0x70000000",//Normal color of the background. When it is "auto", the color of the color scheme is used.
        "backgroundHighlightColor": "0x50ffffff",//Highlight color of the background. When it is "auto", the color of the color scheme is used.
      }
   }
}
``` 