A pack contains 4 top-level elements:
* `pack.mcmeta`\
  Contains information about the pack (name, description)
* `fiddle` folder\
  Adds new blocks and items
* `assets` folder (same as [resource packs](https://minecraft.fandom.com/wiki/Resource_pack))\
  Adds visual information (textures, models and block states)
* `data` folder (same as [data packs](https://minecraft.fandom.com/wiki/Data_pack))\
  Adds technical information (crafting recipes, tags and more)

# <img src="images/json.png" height="32px"> `pack.mcmeta`

JSON format (* = required):

<table>
  <tr>
    <td>
      <b><code>pack</code>*</b><br><i>object</i>
      <table>
        <tr>
          <td>
            <b><code>fiddle_pack_format</code>*</b><br><i>string</i>
          </td>
          <td>
            The format of the pack
            <br><br>
            This must be 1.
            <br>
            This is <i>not</i> related to the pack_format in resource and data packs.
          </td>
        </tr>
        <tr>
          <td>
            <b><code>uuid</code>*</b><br><i>string</i>
          </td>
          <td>
            A unique id for this pack
            <br><br>
            This must be a UUID.
            <br>
            To generate a random UUID, simply open: <a href="https://www.uuidgenerator.net/">www.uuidgenerator.net</a>
            <br><br>
            The unique id should never be changed.
            <br>
            The unique id helps a server know, even when the display name of your pack changes, that it is still the same pack.
          </td>
        </tr>
        <tr>
          <td>
            <b><code>display_name</code>*</b><br><i>string</i>
          </td>
          <td>
            A nice human-readable name of the pack
          </td>
        </tr>
        <tr>
          <td>
            <b><code>version</code></b><br><i>string</i>
          </td>
          <td>
            The version of your pack
            <br><br>
            You should update this for each new release of the pack, if it has changes.
            <br>
            A good version example would be <code>"1.3"</code> or <code>"1.9.2"</code>
          </td>
        </tr>
        <tr>
          <td>
            <b><code>description</code></b><br><i>string</i>
          </td>
          <td>
            A nice human-readable description of the pack
          </td>
        </tr>
        <tr>
          <td>
            <b><code>authors</code></b><br><i>[ string ]</i>
          </td>
          <td>
            The main authors of this pack
          </td>
        </tr>
        <tr>
          <td colspan="2">
            <b><code>credits</code></b><br><i>[ object ]</i>
            <br><br>
            Contributors to this pack (pixel artists etc.)
            <table>
              <tr>
                <td>
                  <b><code>name</code>*</b><br><i>string</i>
                </td>
                <td>
                  Name of the contributor
                </td>
              </tr>
              <tr>
                <td>
                  <b><code>role</code></b><br><i>string</i>
                </td>
                <td>
                  Role of the contributor (e.g. <code>"Pixel artist"</code>)
                </td>
              </tr>
            </table>
          </td>
        </tr>
        <tr>
          <td>
            <b><code>website</code></b><br><i>string</i>
          </td>
          <td>
            A website for this pack (or the author's website, or a page where the pack is posted)
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>

#### Examples

`pack.mcmeta` in `Willows.zip`:

> ```json
> {
>   "pack": {
>     "fiddle_pack_format": 1,
>     "uuid": "b8f2e967-a4c2-40h6-8b7a-e3b470d23ffb",
>     "display_name": "Willows",
>     "version": "1.2",
>     "description": "Adds willow trees",
>     "authors": [ "Martijn Muijsers" ],
>     "credits": [
>       {
>         "name": "EnzoMortelli",
>         "role": "Model artist"
>       },
>       {
>         "name": "Thomas Sourtzis",
>         "role": "Plugin tester"
>       }
>     ]
>   }
> }
> ```

*Note:* There is one invalid character in the above UUID, so that you can't accidentally copy it and then forget to change it. You must generate a new UUID for your pack, for example by copying the UUID that you see when you go to: [www.uuidgenerator.net](https://www.uuidgenerator.net)

# <img src="images/folder.png" height="32px"> `fiddle`

This folder contains the definitions of new blocks and items.
For each namespace, it can contain two folders: `blocks` and `items`.

## <img src="images/folder.png" height="16px"> `fiddle/<namespace>/blocks`

This folder contains a file for each new block type.

JSON format (* = required):

<table>
  <tr>
    <td>
      <b><code>base</code>*</b><br><i>string</i>
    </td>
    <td>
      <details>
      <summary>The base of this block</summary>
      <br>
      The base determines which block states this block has (including their collision boxes), and inherits some common effects of all blocks with that base.
      <br>
      <i>For example</i>, if you use the <code>"minecraft:base/block/rotated_pillar"</code> base, the block will have 3 block states (one per axis), and these will be placed correctly based on the block face that a player clicks.
      <br><br>
      The possible bases can be found <a href="https://github.com/FiddleMC/Fiddle/wiki/Bases#blocks">here</a>.
      </details>
    </td>
  </tr>
</table>

```lua
{
  "closest_vanilla_equivalent": "<vanilla block>[<block state>]" or {
      ↳  The closest vanilla equivalent for this block's states,
          in terms of look and feel.
         If it is the same for every of this block's states,
          it can be a string.
         Otherwise, it is an object, with multiple values,
          that each choose a vanilla equivalent for some of this block's states:
        
    "<block state filter>": "<vanilla block>[<block state>]"
        ↳  The vanilla block state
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
    ...
  }   
}
```

#### Examples

`fiddle/willows/blocks/willow_log.json`:
* > ```json
  > {
  >   "base": "minecraft:base/block/rotated_pillar",
  >   "closest_vanilla_equivalent": {
  >     "*": "minecraft:oak_log[=]"
  >   }
  > }
  > ```
* or shorter:
  > ```json
  > {
  >   "base": "minecraft:base/block/rotated_pillar",
  >   "closest_vanilla_equivalent": "minecraft:oak_log[=]"
  > }
  > ```

`fiddle/metal_working/blocks/gold_stairs.json`:
> ```json
> {
>   "base": "minecraft:base/block/stair"
> }
> ```

`fiddle/dirt_shapes/blocks/dirt_slab.json`:
* > ```json
  > {
  >   "base": "minecraft:base/block/slab",
  >   "closest_vanilla_equivalent": {
  >     "type=bottom,waterlogged=false": "minecraft:mud_brick_slab[type=bottom,waterlogged=false]",
  >     "type=bottom,waterlogged=true": "minecraft:mud_brick_slab[type=bottom,waterlogged=true]",
  >     "type=top,waterlogged=false": "minecraft:mud_brick_slab[type=bottom,waterlogged=false]",
  >     "type=top,waterlogged=true": "minecraft:mud_brick_slab[type=bottom,waterlogged=true]",
  >     "type=double,waterlogged=false": "minecraft:dirt",
  >     "type=double,waterlogged=true": "minecraft:dirt",
  >   }
  > }
* or shorter (use `*` and `=` first, then override the cases where `type=double`):
  > ```json
  > {
  >   "base": "minecraft:base/block/slab",
  >   "closest_vanilla_equivalent": {
  >     "*": "minecraft:mud_brick_slab[=]",
  >     "type=double": "minecraft:dirt"
  >   }
  > }
  > ```

## <img src="images/folder.png" height="16px"> `fiddle/<namespace>/items`

This folder contains a file for each new item type.

JSON format (`*` = required):
```lua
{
  "base"*: string
      ↳  The base of this item.
         The base determines which properties this item has,
          and inherits some common effects of all items with that base.
         The possible bases can be found here:
          https://github.com/FiddleMC/Fiddle/wiki/Bases#items
}
```

#### Examples

`fiddle/willows/items/willow_log.json`:
> ```json
> {
>   "base": "minecraft:base/item/block"
> }
> ```

# <img src="images/folder.png" height="32px"> `assets`

This folder contains some of the same subfolders as the `assets` folder in [resource packs](https://minecraft.fandom.com/wiki/Resource_pack).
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

# <img src="images/folder.png" height="32px"> `data`

This folder contains some of the same subfolders as the `data` folder in [data packs](https://minecraft.fandom.com/wiki/Data_pack).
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