<h2 align="center">Welcome to the More Mobs wiki!</h2>

### **Wiki Pages:**
- [[Variated Mooshrooms|Mooshroom-Varation]]
- [[Upside down spiders|Upside-Down-Spiders]]
- Custom Mob Heads/Transformations:
  - [[Skeleton Transformation|Skeleton-Transformations]]
  - [[Stray Transformation|Stray-Transformations]]
  - [[Wither Skeleton Transformation|Wither-Skeleton-Transformations]]
  - [[Zombie Transformation|Zombie-Transformations]]
  - [[Husk Transformation|Husk-Transformations]]
  - [[Drowned Transformation|Drowned-Transformations]]
  - [[Piglin Transformation|Piglin-Transformations-(!NEW)]]
  - [[Pillager Transformation|Pillager-Transformations-(!NEW)]]
  - [[Evoker Transformation|Evoker-Transformations-(!NEW)]]
  - [[Vindicator Transformation|Vindicator-Transformations-(!NEW)]]

### **Menu:**
![Menu](https://github.com/Tschipcraft/more_mobs/blob/master/wiki/menu.svg)
<br>
This menu can be accessed with the command `/trigger menu`.

### **Available Settings:**
![Custom Heads: on/off; Drop Custom Heads: on/off; Upside Down Spiders: on/off](https://github.com/Tschipcraft/more_mobs/blob/master/wiki/settings.svg)
<br>
This menu can be accessed with the command `/function more_mobs:settings` in game.

This data pack features a version checker which notifies you, if you are playing with an (to the data pack) unknown version. If the data pack works fine, and I'm just too lazy to update it in time, you can turn it off with the command `/scoreboard players set global tvc_ignore 1`.

### **Exclude Mobs:**

#### Exclude specific mob type

To exclude a specific mob type, for example all zombies, you will have to edit the data pack.

1. Unzip the data pack
2. Navigate to /data/more_mobs/tags/entity_types/parsable.json and remove any mob types that should be excluded
3. Rezip the data pack if needed

<details>
<summary>The parsable.json file should look something like this: (Click to expand)</summary>

```json
{
    "replace": false,
    "values": [
        "minecraft:mooshroom",
        "minecraft:skeleton",
        "minecraft:stray",
        "minecraft:wither_skeleton",
        "minecraft:husk",
        "minecraft:zombie",
        "minecraft:drowned",
        "minecraft:pillager",
        "minecraft:evoker",
        "minecraft:vindicator"
    ]
}

```

</details>

#### Piglins

Piglins are not located inside the parsable.json file to preserve compatibility with pre-1.16 Minecraft versions. A way to disable Piglins will be added in the future.

#### For Developers

To summon a mob that won't be affected by More Mobs, you can give it the tag exclude.

`/summon zombie ~ ~ ~ {Tags:[exclude]}` or `tag @s add exclude`

In a future update, the tag conventions from [Smithed](https://wiki.smithed.dev/conventions/tag-specification/) will be implemented.

***

![Thumbnail](https://img.youtube.com/vi/sruFdJCgIDo/maxresdefault.jpg)