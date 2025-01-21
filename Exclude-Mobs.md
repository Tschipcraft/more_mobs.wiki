## Exclude a specific mob type

To exclude a specific mob type, for example all zombies, you will have to edit the files inside the data pack/mod.

Since Mojang decided to rename the registries for Minecraft 1.21, there are two files to change:

| Minecraft 1.17x-1.20.6                                | Minecraft 1.21+                                      |
| ----------------------------------------------------- | ---------------------------------------------------- |
| _/data/more_mobs/tags/**entity_types**/parsable.json_ | _/data/more_mobs/tags/**entity_type**/parsable.json_ |

### Data Pack version

1. Unzip the data pack and open the files.  

2. Remove any mob types that should be excluded. Make sure that the file is [properly formatted according to the JSON specifications](https://jsonformatter.curiousconcept.com/?template=twospace).

3. Re-zip the data pack if needed.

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

### Mod version

1. Unzip the mod using tools like [7-zip](https://github.com/ip7z/7zip) (or forks of it like [NanaZip](https://github.com/M2Team/NanaZip)) and open the files.  

2. Remove any mob types that should be excluded. Make sure that the file is [properly formatted according to the JSON specifications](https://jsonformatter.curiousconcept.com/?template=twospace).

3. Re-zip the mod and change the file extension back to <kbd>.jar</kbd>.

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

As an alternative to installing third-party tools for unpacking the mod version, you can also [[build the project from source|Building-from-Source]].

## Piglins

Piglins are not located inside the parsable.json file to preserve compatibility with pre-1.16 Minecraft versions. Piglins can be disabled with the command `/scoreboard players set $disable_piglins ts.mm.settings 1` in game.

## For Developers

To summon a mob that won't be affected by More Mobs, you can give it the tag _ts.mm.exclude_.

`/summon zombie ~ ~ ~ {Tags:[ts.mm.exclude]}` or `tag @s add ts.mm.exclude`

***

If you have any questions, need help or want to suggest changes, feel free to [open an issue here on GitHub](https://github.com/Tschipcraft/more_mobs/issues).