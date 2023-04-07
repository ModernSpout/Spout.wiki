New content is added to Fiddle with **packs**.

# Adding packs

Packs can be placed into the `fiddle_packs` folder in the server root.
A Fiddle pack is an archive file (`.rar` or `.zip`), for example: `fiddle_packs/Willows.rar`.

# Making packs

To make adding content as easy as possible, packs follow the same format as a vanilla [resource](https://minecraft.fandom.com/wiki/Resource_pack) or [data pack](https://minecraft.fandom.com/wiki/Data_pack).
Fiddle packs allow you to add new block states, textures and models (like a resource pack) and crafting recipes, tags and more (like a data pack).

When you are making a pack, you can also put the pack files into a regular folder directly (for example `fiddle_packs/Willows`), so that it is easier to edit.
Fiddle will load every `.rar` file, `.zip` file or folder that is in the `fiddle_packs` folder.

Every resource in a pack has a namespace.
You must use a fitting namespace for your pack.
For example, for a pack named Willows, you could use the namespace `willows:`, so that a new block named `willow_log` has the namespaced key `willows:willow_log`.
Also, all file folders are in a namespace folder (for example the folder `assets/<namespace>/textures`, which would be `assets/willows/textures` for the `willows:` namespace).

A pack contains 4 top-level elements:
* `pack.mcmeta`\
  Contains information about the pack (name, description)
* `extensions` folder\
  Adds new blocks and items
* `assets` folder (same as resource packs)\
  Adds visual information (textures, models and block states)
* `data` folder (same as data packs)\
  Adds technical information (crafting recipes, tags and more)

# `pack.mcmeta`

This is *similar* to (but not the same as) the `pack.mcmeta` in resource and data packs.

JSON format (`*` = required):
```lua
{
  "pack"*: {
    "fiddle_pack_format"*: string - The format of the pack. This must be 1.
        This is NOT related to the pack_format in resource and data packs.
    "display_name": string - A nice human-readable name of the pack.
    "description": string - A nice human-readable description of the pack.
  }
}
```

#### Example

> ```json
> {
>   "pack": {
>     "fiddle_pack_format": 1,
>     "display_name": "Willows",
>     "description": "Adds willow trees"
>   }
> }
> ```

# `extensions`

This folder contains the definitions of the new blocks and items.
For each namespace, it can contain two folders: `blocks` and `items`.

## `extensions/<namespace>/blocks`

This folder contains a file for each new block type.

JSON format (`*` = required):

```lua
{
  "archetype"*: string - The archetype of this block.
      The archetype determines which block states this block has,
        and inherits all the effects of that type of block.
      For example, if you use the "minecraft:rotated_pillar_block" archetype,
        the block will have 3 block states (one per axis),
        and these will be placed correctly based on the block face that a player clicks.
      The possible archetypes can be found here:
        https://github.com/FiddleMC/Fiddle/wiki/Archetypes#Blocks
  "closest_vanilla_equivalent"*: "<vanilla block>[<block state>]" or {
    "<block state filter>": "<vanilla block>[<block state>]",
    ...
  } - The closest vanilla equivalent for this block's states,
        in terms of look and feel.
      For every state of this block, the closest vanilla equivalent
        must have exactly the same collision box
        (i.e. every block state of stairs should have another stairs'
        similar state as a vanilla equivalent).
      The hitbox (where you can aim to click a block) can be different,
        but should be the same whenever possible
        (i.e. choosing 'minecraft:oak_sapling', which has a large hitbox,
        for a small flower is allowed, but just annoying).
      If it is a string with the format "<vanilla block>[=]",
        for example "minecraft:oak_stairs[=]",
        the closest vanilla equivalent for each block state will be set
        to the corresponding block state in the vanilla block.
      If it is a string with a specific block state ("<vanilla block>[<block state>]")
        (or no block state for blocks without any states), for example
        "minecraft:barrel[facing=up,open=true]" or "minecraft:magma_block"
      If it is a single string with a vanilla block and block state
        ("<vanilla block>[<block state>]"), the closest vanilla equivalent for each
        block state will be that single block state.
      If it is
}
```

#### Examples

`extensions/willows/blocks/willow_log.json`:
> ```json
> {
>   "archetype": "minecraft:rotated_pillar_block",
>   "closest_vanilla_equivalent": {
>     "*": "minecraft:oak_log[=]"
>   }
> }
> ```

or shorter:
> ```json
> {
>   "archetype": "minecraft:rotated_pillar_block",
>   "closest_vanilla_equivalent": "minecraft:oak_log[=]"
> }
> ```

`extensions/dirt_shapes/blocks/dirt_slab.json`:
> ```json
> {
>   "archetype": "minecraft:slab_block",
>   "closest_vanilla_equivalent": {
>     "type=bottom,waterlogged=false": "minecraft:mud_brick_slab[type=bottom,waterlogged=false]",
>     "type=bottom,waterlogged=true": "minecraft:mud_brick_slab[type=bottom,waterlogged=true]",
>     "type=top,waterlogged=false": "minecraft:mud_brick_slab[type=bottom,waterlogged=false]",
>     "type=top,waterlogged=true": "minecraft:mud_brick_slab[type=bottom,waterlogged=true]",
>     "type=double,waterlogged=false": "minecraft:dirt",
>     "type=double,waterlogged=true": "minecraft:dirt",
>   }
> }
or shorter (use `*` and `=` first, then override the cases where `type=double`):
> ```json
> {
>   "archetype": "minecraft:slab_block",
>   "closest_vanilla_equivalent": {
>     "*": "minecraft:mud_brick_slab[=]",
>     "type=double": "minecraft:dirt"
>   }
> }
> ```

## `extensions/<namespace>/items`

This folder contains a file for each new item type.

JSON format (`*` = required):
```lua
{
  "archetype"*: string - The archetype of this item.
    The archetype determines which properties this item has,
        and inherits all the effects of that type of item.
      The possible archetypes can be found here:
        https://github.com/FiddleMC/Fiddle/wiki/Archetypes#Items
    The possible archetypes are:
      - "minecraft:block"
          An item form of a block with the same namespaced key.
}
```

#### Examples

`extensions/willows/items/willow_log.json`:
> ```json
> {
>   "archetype": "minecraft:block"
> }
> ```

# `assets` (resource pack)

This folder contains some of the same subfolders as the `assets` folder in resource packs.
The top-level subfolders have a namespace as name (for example `assets/minecraft` for vanilla resources, or `assets/willows` for resources for a pack named Willows).

* [`<namespace>/blockstates`](https://minecraft.fandom.com/wiki/Tutorials/Models#Block_states)
* [`<namespace>/models/block`](https://minecraft.fandom.com/wiki/Tutorials/Models#Block_models)
* [`<namespace>/models/item`](https://minecraft.fandom.com/wiki/Tutorials/Models#Item_models)
* [`<namespace>/textures/<type>`](https://minecraft.fandom.com/wiki/Resource_pack#Textures)
* [`<namespace>/lang`](https://minecraft.fandom.com/wiki/Resource_pack#Language)

#### Examples

`assets/willows/blockstates/willow_log.json`
(based on `assets/minecraft/blockstates/oak_log.json`):
> ```json
> {
>   "variants": {
>     "axis=x": {
>       "model": "willows:block/willow_log_horizontal",
>       "x": 90,
>       "y": 90
>     },
>     "axis=y": {
>       "model": "willows:block/willow_log"
>     },
>     "axis=z": {
>       "model": "willows:block/willow_log_horizontal",
>       "x": 90
>     }
>   }
> }
> ```

`assets/willows/models/block/willow_log_horizontal.json`
(based on `assets/minecraft/models/block/oak_log_horizontal.json`):
> ```json
> {
>   "parent": "minecraft:block/cube_column_horizontal",
>   "textures": {
>     "end": "willows:block/willow_log_top",
>     "side": "willows:block/willow_log"
>   }
> }
> ```

`assets/willows/models/item/willow_sapling.json`
(based on `assets/minecraft/models/item/oak_sapling.json`):
> ```json
> {
>   "parent": "minecraft:item/generated",
>   "textures": {
>     "layer0": "willows:block/willow_sapling"
>   }
> }
> ```

`assets/willows/lang/en_us.json`
(based on `assets/minecraft/lang/en_us.json`):
> ```json
> {
>   "block.willows.willow_basket": "Willow Basket",
>   "block.willows.willow_log": "Willow Log",
>   "block.willows.willow_planks": "Willow Planks",
>   "block.willows.willow_sapling": "Willow Sapling",
>   "block.willows.willow_wood": "Willow Wood",
>   "block.willows.stripped_willow_log": "Stripped Willow Log",
>   "block.willows.stripped_willow_wood": "Stripped Willow Wood",
>   "item.willows.willow_twig_bundle": "Willow Twig Bundle"
> }
> ```

# `data` (data pack)

This folder contains some of the same subfolders as the `data` folder in data packs.
The top-level subfolders have a namespace as name (for example `data/willows` for resources for a pack named Willows).

* [`data/<namespace>/recipes`](https://minecraft.fandom.com/wiki/Recipe#JSON_format)
* [`data/<namespace>/tags/<type>`](https://minecraft.fandom.com/wiki/Tag#JSON_format)
* [`data/<namespace>/loot_tables/<type>`](https://minecraft.fandom.com/wiki/Loot_table)

#### Examples

`data/willows/recipes/willow_planks.json`
(based on `data/minecraft/recipes/oak_planks.json`):
> ```json
> {
>   "type": "minecraft:crafting_shapeless",
>   "category": "building",
>   "group": "planks",
>   "ingredients": [
>     {
>       "tag": "willows:willow_logs"
>     }
>   ],
>   "result": {
>     "count": 4,
>     "item": "willows:willow_planks"
>   }
> }
> ```

`data/willows/tags/blocks/willow_logs.json`
(based on `data/minecraft/tags/blocks/oak_logs.json`):
> ```json
> {
>   "values": [
>     "willows:willow_log",
>     "willows:willow_wood",
>     "willows:stripped_willow_log",
>     "willows:stripped_willow_wood"
>   ]
> }
> ```

`data/willows/loot_tables/blocks/willow_bookshelf.json`
(based on `data/minecraft/loot_tables/blocks/bookshelf.json`):
> ```json
> {
>   "type": "minecraft:block",
>   "pools": [
>     {
>       "bonus_rolls": 0.0,
>       "entries": [
>         {
>           "type": "minecraft:alternatives",
>           "children": [
>             {
>               "type": "minecraft:item",
>               "conditions": [
>                 {
>                   "condition": "minecraft:match_tool",
>                   "predicate": {
>                     "enchantments": [
>                       {
>                         "enchantment": "minecraft:silk_touch",
>                         "levels": {
>                           "min": 1
>                         }
>                       }
>                     ]
>                   }
>                 }
>               ],
>               "name": "willows:willow_bookshelf"
>             },
>             {
>               "type": "minecraft:item",
>               "functions": [
>                 {
>                   "add": false,
>                   "count": 3.0,
>                   "function": "minecraft:set_count"
>                 },
>                 {
>                   "function": "minecraft:explosion_decay"
>                 }
>               ],
>               "name": "minecraft:book"
>             }
>           ]
>         }
>       ],
>       "rolls": 1.0
>     }
>   ]
> }
> ```