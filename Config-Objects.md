# Object
An object can be anything. The contents below this are valid objects.

# int
An int is a number without a floating point. They can be negative. Its range is -2147483648 to 2147483647.

# long
A long is a number without a floating point. They can be negative. Its range is -9223372036854775808 to 9223372036854775807.

# double
A double is a number with floating point. Some objects require a double but they don't require the floating point, some objects needs the floating point. The double range is 4.94065645841246544e-324 to 1.79769313486231570e+308.

# boolean
A boolean can have the `true` and `false` value.

# ItemBuilder

| Key | Value Type | Example Value | Description |
|--|--|--|--|
| == | [String](#string) | item-builder | The value **MUST** be `item-builder` |
| type | [Material](#material) | AIR | The type of the item |
| amount | [int](#int) | 32 | The amount of the item. Optional |
| damage | [int](#int) | 60 | The damage of the item. This is how much the item has been used. Optional |
| display-name | [String](#string) | &6Display name | The display name of the item. Accepts color codes and hex colors. See the [String]() definition for more details. Optional |
| lore | [List](#list)\<[String](#string)\> | - '&6Test'<br>- '&6Line 2' | The lore of the item. Optional
| item-flags | [List](#list)\<[ItemFlag](#itemflag)\> | - HIDE_ATTRIBUTES<br> - HIDE_ENCHANTS | The item flags of the item. Optional
| enchantments | [Map](#map)\<[Enchantment](#enchantment), [int](#int)\> | minecraft:sharpness: 5<br>minecraft:unbreaking: 3 | The enchantments of the item. Optional |
| nbt-tags | [Map](#map)\<[String](#string), [Object](#object)\> | test:key_here: value | The nbt tags of the item. Optional |
| unbreakable | [boolean](#boolean) | false | If the item is unbreakable. Optional |
| skull | [UUID](#uuid) or [String](#string) | Player UUID or skull url | The skull of the item. The `type` must be `PLAYER_HEAD`. Optional |
| custom-model-data | [int](#int) | 3000 | The CustomModelData for the item, is generally used for custom textures. Optional |
| custom-data | [Map](#map)<[Object](#object), [Object](#object)> | key: value | The custom data of the item. They are not saved in the item. Planned to be removed. Do not mix it with the `custom-model-data`, they are different things. Optional |
| glow | [boolean](#boolean) | true | If the item should receive a dummy enchantment to receive the item glint. Optional |

# Map
A map obeys the `key: value` format. The key and value types are specified by each object.<br>
Sample Map<[String](#string), [ItemBuilder](#itembuilder)>:
```java
key1:
  ==: item-builder
  type: DIAMOND_SWORD
key2:
  ==: item-builder
  type: IRON_SWORD
```

# List
A list has this format:
```
- Object 1
- Object 2
- Object 3
```
The list type is specified by each object.<br>
Sample List\<[ItemBuilder](#itembuilder)\>:
```
- ==: item-builder
  type: DIAMOND_SWORD
- ==: item-builder
  type: IRON_SWORD
- ==: item-builder
  type: APPLE
```

# UUID
UUIDs have this format: `XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX`

# String
Strings are just normal text. Some objects may format the string using color codes and hex colors.<br>
Hex colors are in this format: `<#hex>`<br>
Example string: `'&cI am a red text with a <#5e0b73>purple hex color'`
![](https://i.imgur.com/Bqv9X4A.png)

# Material
The material is generally the item type or block type. They are listed [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).<br>
If you need it for a specific version, choose it [here](https://helpch.at/docs/) and search for the Material enum.

# Enchantment
The enchantment is a Minecraft enchantment. They have this format: `namespace:enchantment`.<br>
Example enchantment: `minecraft:sharpness`

# ItemFlag
The item flag for an item. They are listed [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html).