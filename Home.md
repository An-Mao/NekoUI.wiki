# NekoUI

Welcome to the NekoUI wiki!

## Config file
(The configuration directory is located in the game root directory)
### Config  
```
<config>
    <hud>
        <showMinecraftHud>enable</showMinecraftHud>
        <id>default</id>
        <mob>
            <mode>enable</mode>
            <dynamicDisplay>enable</dynamicDisplay>
            <poiShowRadius>80</poiShowRadius>
            <poiSize>3</poiSize>
            <poiRadius>22</poiRadius>
            <poiDynamicSizeMid>7</poiDynamicSizeMid>
            <poiDynamicRadiusMid>11</poiDynamicRadiusMid>
            <poiDynamicSizeClose>11</poiDynamicSizeClose>
            <poiDynamicRadiusClose>5</poiDynamicRadiusClose>
        </mob>
    </hud>
</config>
```  
#### Hud
`showMinecraftHud`  
Optional content:**enable/disenable**  
Show or hide Minecraft Hud  

`id`  
Displayed hud config id,NekoUI-Hud.xml root tag  
<mob>  
`mode`  
Optional content:**enable/disenable**  
Enable/disable mob instructions  

`dynamicDisplay`  
Optional content:**enable/disenable**  
dynamic point  
`poiShowRadius`  
`poiSize`  
`poiRadius`  
`poiDynamicSizeMid`  
`poiDynamicRadiusMid`  
`poiDynamicSizeClose`  
`poiDynamicRadiusClose`  
### hud config  
```
<default>
    <hud>
        <info>
            <mode>enable</mode>
            <x>3</x>
            <y>39</y>
            <space>auto</space>
        </info>
        <item>
            <mode>enable</mode>
            <dynamicDisplay>enable</dynamicDisplay>
            <x>7</x>
            <y>24</y>
            <space>17</space>
        </item>
    </hud>
    <infoKey>
        <s>
            <tipType>icon</tipType>
            <tipId>damage</tipId>
            <tipX>0</tipX>
            <tipY>15</tipY>
            <infoX>15</infoX>
            <infoY>15</infoY>
            <infoColor>336699</infoColor>
            <keyType>0</keyType>
            <key>atkWithItem</key>
        </s>
        <s>
            <tipType>icon</tipType>
            <tipId>exp</tipId>
            <tipX>0</tipX>
            <tipY>30</tipY>
            <infoX>15</infoX>
            <infoY>30</infoY>
            <infoColor>336699</infoColor>
            <keyType>1</keyType>
            <key>XpLevel</key>
        </s>
        <s>
            <tipType>icon</tipType>
            <tipId>hunger</tipId>
            <tipX>0</tipX>
            <tipY>40</tipY>
            <infoX>15</infoX>
            <infoY>40</infoY>
            <infoColor>336699</infoColor>
            <keyType>0</keyType>
            <key>hunger</key>
        </s>
        <s>
            <tipType>icon</tipType>
            <tipId>luck</tipId>
            <tipX>0</tipX>
            <tipY>50</tipY>
            <infoX>15</infoX>
            <infoY>50</infoY>
            <infoColor>336699</infoColor>
            <keyType>0</keyType>
            <key>luck</key>
        </s>
        <s>
            <tipType>icon</tipType>
            <tipId>health</tipId>
            <tipX>0</tipX>
            <tipY>60</tipY>
            <infoX>15</infoX>
            <infoY>60</infoY>
            <infoColor>336699</infoColor>
            <keyType>0</keyType>
            <key>health</key>
        </s>
    </infoKey>
    <infoText>
        <txt>
            <id>lvl</id>
            <con>level:</con>
            <color>669900</color>
        </txt>
        <txt>
            <id>health</id>
            <con>Health:</con>
            <color>669900</color>
        </txt>
        <txt>
            <id>speed</id>
            <con>Speed:</con>
            <color>669900</color>
        </txt>
    </infoText>
    <infoIcon>
        <ico>
            <id>exp</id>
            <width>10</width>
            <height>10</height>
            <mod>minecraft</mod>
            <path>textures/item/experience_bottle.png</path>
        </ico>
        <ico>
            <id>health</id>
            <width>10</width>
            <height>10</height>
            <mod>minecraft</mod>
            <path>textures/mob_effect/regeneration.png</path>
        </ico>
        <ico>
            <id>hunger</id>
            <width>10</width>
            <height>10</height>
            <mod>minecraft</mod>
            <path>textures/mob_effect/hunger.png</path>
        </ico>
        <ico>
            <id>luck</id>
            <width>10</width>
            <height>10</height>
            <mod>minecraft</mod>
            <path>textures/mob_effect/luck.png</path>
        </ico>
        <ico>
            <id>damage</id>
            <width>10</width>
            <height>10</height>
            <mod>minecraft</mod>
            <path>textures/mob_effect/strength.png</path>
        </ico>
        <ico>
            <id>speed</id>
            <width>10</width>
            <height>10</height>
            <mod>minecraft</mod>
            <path>textures/mob_effect/speed.png</path>
        </ico>
    </infoIcon>
</default>
```