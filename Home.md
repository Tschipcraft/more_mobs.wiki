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
  - [[Piglin Transformation|Piglin-Transformations]]
  - [[Pillager Transformation|Pillager-Transformations]]
  - [[Evoker Transformation|Evoker-Transformations]]
  - [[Vindicator Transformation|Vindicator-Transformations]]

### **Menu:**
![Menu](https://github.com/Tschipcraft/more_mobs/blob/master/wiki/menu.svg)
<br>
This menu can be accessed with the command `/trigger tschipcraft.menu`.

### **Available Settings:**
![Custom Heads: on/off; Drop Custom Heads: on/off; Upside Down Spiders: on/off](https://github.com/Tschipcraft/more_mobs/blob/master/wiki/settings.svg)
<br>
This menu can be accessed with the command `/function more_mobs:settings` or via the menu mentioned above in game.

* **Custom Heads:** If turned on, custom player heads will be given to supported humanoid mobs. To configure this on a mob-type or mob-to-mob basis, see the Exclude Mobs section below. (Default: true)
  * **Drop Custom Heads:** If turned on, mobs will occasionally drop their given custom head upon death (Default: true)
* **Add additional loot to some mobs:** If turned on, some mobs will receive additional loot. This includes for example low value tools and low value fishing loot. This loot is also documented in this wiki for every custom head in the Mob Transformation pages. (Default: true)
  * **Add additional valuable loot to some mobs:** If turned on, some mobs will receive additional, considerably valuable loot. This includes for example Dragon Breath, Totem of Undying and Elytra. (Default: true)
* **Upside Down Spiders:** If enabled, spiders hanging on the ceiling will turn upside down. (Default: true)
* **Let mobs with custom heads burn in daylight:** If enabled, undead mobs with custom heads will burn in the daylight. (Default: true) (Only available in Minecraft 1.19.4 and above)

This data pack features a version checker which notifies you, if you are playing with an (to the data pack) unknown version. If the data pack works fine, and I'm just too lazy to update it in time, you can turn it off with the command `/scoreboard players set $global tvc_ignore 1`.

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

Piglins are not located inside the parsable.json file to preserve compatibility with pre-1.16 Minecraft versions. Piglins can be disabled with the command `/scoreboard players set $disable_piglins ts.mm.settings 1` in game.

#### For Developers

To summon a mob that won't be affected by More Mobs, you can give it the tag ts.mm.exclude.

`/summon zombie ~ ~ ~ {Tags:[ts.mm.exclude]}` or `tag @s add ts.mm.exclude`

### Compatibility
This data pack implements the [Smithed](https://wiki.smithed.dev/conventions/) and essential [MC Datapacks Discord Server](https://mc-datapacks.github.io/en/conventions/index.html) Conventions to ensure data pack compatibility.

If you still however encounter an issue, feel free to [open one here in GitHub](https://github.com/Tschipcraft/more_mobs/issues).

***

![Thumbnail](https://i.ytimg.com/vi/sruFdJCgIDo/maxresdefault.jpg)