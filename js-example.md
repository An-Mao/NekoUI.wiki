# js example
## **Center Health Bar**
### _Renders a health bar in the center of the screen for both the player and the gazing entity_

Save this code as a file ending in .js, e.g. “CenterHealth.js”, and put it in “config/NekoUI/JavaScript”, the full path should be “your game dir/config/NekoUI/JavaScript/CenterHealth.js”.  
ver 1.21.1
```
/**
 The following variables are passed in when called from the js file
 (int)x
 (int)y
 (int)screenWidth
 (int)screenHeight
 (ServerData)server
 (LocalPlayer)player
 (CompoundTag)playerNbt
 (GuiGraphics)guiGraphics
 (Minecraft)minecraft
**/

//Import the required packages
var Draw = Java.type("dev.anye.mc.cores.render.DrawSector");
var _Math = Java.type("dev.anye.core.math._Math");
var _MathCDT = Java.type("dev.anye.core.math._MathCDT");
var ColorCDT = Java.type("dev.anye.core.color._ColorCDT");
var EntityHelper = Java.type("dev.anye.mc.cores.helper.entity.EntityHelper");
var ColorSupport = Java.type("dev.anye.core.color._ColorSupport");
var FormatToString = Java.type("dev.anye.core.format._FormatToString");
var Integer = Java.type("java.lang.Integer");

//color
var renderColor = ColorSupport.HexToColor("0x55ff0000");
var textColor = ColorSupport.HexToColor("0x55ffffff");


var poseStack = guiGraphics.pose();
poseStack.pushPose();
//Moving the rendering position
poseStack.translate(x,y,0);
//check player
if(player != null && player.getHealth() > 0){
    //Calculating Render Size
    var size = _MathCDT.ARC_175 -  player.getHealth() / player.getMaxHealth() * 170 * _MathCDT.ARC;
    //render health bar
    Draw.draw(poseStack,64,32,62,30,size ,_MathCDT.ARC_175,renderColor);
    //Splicing health strings
    var text = String(FormatToString.formatValue(player.getHealth(),0) + "/" + FormatToString.formatValue(player.getMaxHealth(),0));
    //render health text;
    guiGraphics.drawString(minecraft.font,text, _Math.half(-minecraft.font.width(text)) , 32, textColor,false);
    //get view entity
    var lookedAtEntity = EntityHelper.getViewLivingEntity(player, 15);
    //check entity
    if (lookedAtEntity != null && lookedAtEntity.getHealth() > 0) {
        //Calculating Render Size
        size = _MathCDT.ARC_185 + lookedAtEntity.getHealth() / lookedAtEntity.getMaxHealth() * 170 * _MathCDT.ARC;
        //render health bar
        Draw.draw(guiGraphics.pose(), 64, 32, 62, 30, _MathCDT.ARC_185, size, renderColor);
        //Splicing health strings
        text = String(FormatToString.formatValue(lookedAtEntity.getHealth(),0) + "/"+FormatToString.formatValue(lookedAtEntity.getMaxHealth(),0));
        //render health text;
        var line = -32 - minecraft.font.lineHeight;
        guiGraphics.drawString(minecraft.font, text, _Math.half(-minecraft.font.width(text)),line, textColor,false);
    }
}
poseStack.popPose();

//Returns empty text if no additional text rendering is required
"";
```
Save the above code and add the following code to “screen-elements.json” which is located under “config/NekoUI”.
```
  "center_health": {
    "x": "center",
    "y": "center",
    "pos": [
      0,
      0,
      0
    ],
    "elements": [
      {
        "pos": [
          0,
          0
        ],
        "type": "Js",
        "parameter": {
          "key": "CenterHealth.js",
          "color": "ffffff"
        }
      }
    ]
  }
```
**Note the json format**