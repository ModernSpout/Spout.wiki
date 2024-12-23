# Structure

A pack contains:
* `pack.mcmeta`\
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Pack information, such as the pack name and author
* `assets` folder\
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Same as [resource packs](https://minecraft.fandom.com/wiki/Resource_pack): e.g. textures and models for your custom blocks and items
* `data` folder\
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Same as [data packs](https://minecraft.fandom.com/wiki/Data_pack): e.g. crafting recipes, loot tables and tags for your custom blocks and items
* `content` folder\
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Custom blocks and item properties, e.g. type of block (cube, stairs, slab etc.) and explosion resistance

<details>
<summary><h2><img src="images/json.png" height="32px"> <code>pack.mcmeta</code></h2></summary>

This file contains information about the pack.
This is similar to (but not the same as!) the `pack.mcmeta` file in resource and data packs.

JSON format (* = required):

<table>
  <tr>
    <td>
      <b><code>pack</code>*</b><br><i>object</i>
      <table>
        <tr>
          <td>
            <b><code>supported_formats</code>*</b><br><i>integer</i> | <i>[ integer ]</i> | <i>object</i>
          </td>
          <td>
            The formats of Fiddle pack that are supported.
            <br>
            The current format is <b>2</b>, so that is the version you should use for new packs.
            <br><br>
            This can be a single integer, a list of integers, or an object denoting an inclusive range.<br>Examples:
            <ul>
              <li><code>"supported_formats": 2</code><br>to indicate support for version 2</li>
              <li><code>"supported_formats": [1, 3]</code><br>to indicate support for versions 1 and 3</li>
              <li><code>"supported_formats": {"min_inclusive": 2, "max_inclusive": 4}</code><br>to indicate support for versions 2, 3 and 4</li>
            </ul> 
            <br>
            This number is <i>not</i> the same number as the <code>pack_format</code> in resource and data packs. Below is a table of which Fiddle pack version corresponds to which resource and data pack version:
            <details>
              <summary><b>Version table</b></summary>
              <table>
                <tr><th>Fiddle</th><th>Resource pack</th><th>Data pack</th><th>Minecraft version</th></tr>
                <tr><td>2</td><td>22</td><td>26</td><td>1.20.4</td>
                <tr><td>1</td><td>15</td><td>15</td><td>1.20.1</td>
              </table>
            </details>
            <br>
            You <i>can</i> use overlays (with Fiddle pack versions, not data pack or resource pack versions).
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
            To generate a new UUID for a new pack, simply open: <a href="https://www.uuidgenerator.net/">www.uuidgenerator.net</a>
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
            <b><code>technical_name</code>*</b><br><i>string</i>
          </td>
          <td>
            The name of the pack to use internally
            <br><br>
            This is the name of the data pack in the <code>/datapack</code> command.
            <br><br>
            It can only contain lowercase letters (<code>a-z</code>), digits (<code>0-9</code>) and underscores (<code>_</code>).
            <br>
            For example, a good technical name of a pack called "Glowing Mushrooms" would be <code>"glowing_mushrooms"</code>.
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
            This can be formatted however you like.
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
            <br>
            (This can also include some of the <code>authors</code> from above again, if you want to specify a specific role.)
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
        <!--
        <tr>
          <td colspan="2">
            <b><code>resource_pack_meta</code>*</b><br><i>object</i>
            <br><br>
            The meta for the resource pack data included in this pack
            <br><br>
            This is intended to correspond to the <a href="https://minecraft.fandom.com/wiki/Resource_pack#Contents"><code>pack.mcmeta</code></a> in resource packs.
            <table>
              <tr>
                <td colspan="2">
                  <b><code>pack</code></b><br><i>object</i>
                  <table>
                    <tr>
                      <td>
                        <s><b><code>pack_format</code></b></s>
                      </td>
                      <td>
                        <small>(not needed, it will be determined by Fiddle automatically)</small>
                      </td>
                    </tr>
                    <tr>
                      <td>
                        <b><code>description</code></b><br><a href="https://minecraft.fandom.com/wiki/Commands#Raw_JSON_text"><i>JSON text</i></a>
                      </td>
                      <td>
                        Text shown below the pack name in the resource pack menu
                      </td>
                    </tr>
                  </table>
                </td>
              </tr>
              <tr>
                <td>
                  <s><b><code>filter</code></b></s>
                </td>
                <td>
                  <small>(<code>filter</code> on <code>resource_pack_meta</code> is not supported.)</small>
                </td>
              </tr>
            </table>
          </td>
        <tr>
        -->
        <!--
        <tr>
          <td colspan="2">
            <b><code>data_pack_meta</code></b><br><i>object</i>
            <br><br>
            The meta for the data pack data included in this pack
            <br><br>
            This is intended to correspond to the <a href="https://minecraft.fandom.com/wiki/Data_pack#pack.mcmeta"><code>pack.mcmeta</code></a> in data packs.
            <br>
            It is required if this pack contains a <code>data</code> folder (which will be almost always the case, since it is necessary for adding crafting recipes or block drops).
            <table>
              <tr>
                <td colspan="2">
                  <b><code>pack</code></b><br><i>object</i>
                  <table>
                    <tr>
                      <td>
                        <s><b><code>pack_format</code></b></s>
                      </td>
                      <td>
                        <small>(not needed, it will be determined by Fiddle automatically)</small>
                      </td>
                    </tr>
                    <tr>
                      <td>
                        <b><code>description</code></b><br><a href="https://minecraft.fandom.com/wiki/Commands#Raw_JSON_text"><i>JSON text</i></a>
                      </td>
                      <td>
                        Text that appears when hovering over the data pack's name in the <code>/datapack list</code> command
                      </td>
                    </tr>
                  </table>
                </td>
              </tr>
              <tr>
                <td>
                  <b><code>filter</code></b>
                </td>
                <td>
                  The same as for data packs: see the <a href="https://minecraft.fandom.com/wiki/Data_pack#pack.mcmeta">wiki page</a>
                </td>
              </tr>
            </table>
          </td>
        <tr>
        -->
        <tr>
          <td>
            <b><code>data_pack_description</code></b><br><i>string</i>
          </td>
          <td>
            Text that appears when hovering over the data pack's name in the <code>/datapack list</code> command
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>

#### Examples

`pack.mcmeta`:

> ```json
> {
>   "pack": {
>     "supported_formats": 1,
>     "uuid": "b8f2e967-a4c2-40h6-8b7a-e3b470d23ffb",
>     "display_name": "Willows",
>     "version": "1.2",
>     "description": "Adds willow trees",
>     "authors": [ "Martijn Muijsers" ],
>     "credits": [
>       {
>         "name": "Enzo Mortelli",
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

*Note:* There is one invalid character in the above UUID, so that you can't accidentally copy it and then forget to change it. You must generate a new UUID for your pack, for example by copying the random UUID that you see when you go to: [www.uuidgenerator.net](https://www.uuidgenerator.net)

</details>

<details>
<summary><h2><img src="images/folder.png" height="32px"> <code>assets</code></h2></summary>

This folder is identical to the `assets` folder in [resource packs](https://minecraft.fandom.com/wiki/Resource_pack).\
Amongst others, it contains block states, models and textures.

The top-level subfolders have a namespace as name (for example `assets/minecraft` for vanilla resources, or `assets/willows` for resources for a pack named Willows).

Wiki links for some subfolders:
* [`blockstates`](https://minecraft.fandom.com/wiki/Tutorials/Models#Block_states)
* [`models/block`](https://minecraft.fandom.com/wiki/Tutorials/Models#Block_models)
* [`models/item`](https://minecraft.fandom.com/wiki/Tutorials/Models#Item_models)
* [`textures/<type>`](https://minecraft.fandom.com/wiki/Resource_pack#Textures)
* [`lang`](https://minecraft.fandom.com/wiki/Resource_pack#Language)

<details>
<summary><h4>Examples</h4></summary>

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

</details>

</details>

<details>
<summary><h2><img src="images/folder.png" height="32px"> <code>data</code></h2></summary>

This folder is identical to the `data` folder in [data packs](https://minecraft.fandom.com/wiki/Data_pack).\
Amongst others, it contains crafting recipes, loot tables and tags.

The top-level subfolders have a namespace as name (for example `data/willows` for resources for a pack named Willows).

Wiki links for some subfolders:
* [`recipes`](https://minecraft.fandom.com/wiki/Recipe#JSON_format)
* [`tags/<type>`](https://minecraft.fandom.com/wiki/Tag#JSON_format)
* [`loot_tables/<type>`](https://minecraft.fandom.com/wiki/Loot_table)

<details>
<summary><h4>Examples</h4></summary>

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

</details>

</details>

<!--- not finished design yet
# Templates

Making resource packs and data packs typically involves a lot of copy-pasting.
To avoid this and make creating packs a lot easier, Fiddle adds the ability to use templates.

A template is a piece of JSON, that can have some open variables.
You can then re-use this piece of JSON anywhere else, each time with different values for the variables.

## Using a template



## Usage

In a JSON template (which is just another regular `.json` file), any value can be replaced with a [JSONPath](https://github.com/json-path/JsonPath) expression. 

Instead of
```
"some_key": "Willow Log"
```
you can also write
```json
"some_key": "$.block_name"
```

TODO can also use in keys, and with some complex

"@$<arbitrary text>": {
  "key": {
    "@template": "..."
    ...
  },
  "value": ...
}

if a template is needed in a key

Any key that actually starts with "@" needs to start with "\\\\@", any key/value that actually starts with "\$" needs to start with "\\\\$"

This makes the value for the key `some_key` equal to the variable at the .

For example, in this template \
`assets/example/blockstates/rotating_pillar_template.json`
(based on `assets/minecraft/blockstates/oak_log.json`):
> ```json
> {
>   "variants": {
>     "axis=x": {
>       "^model": "$.horizontal_model",
>       "x": 90,
>       "y": 90
>     },
>     "axis=y": {
>       "^model": "$.vertical_model",
>     },
>     "axis=z": {
>       "^model": "$.horizontal_model",
>       "x": 90
>     }
>   }
> }
> ```

The values of `"model"` are dynamic: they can be set per usage of the template.

Now we can write the earlier given example of  as:
Another JSON file `assets/willows/blockstates/willow_log.json` can use the template as follows:
> ```json
> {
>   "@template": "example:assets/blockstates/rotating_pillar_template",
>   "vertical_model": "willows:block/willow_log",
>   "horizontal_model": "willows:block/willow_log_horizontal"
> }
> ```

An object with an `"@template"` key is always replaced by that template (by the name `<namespace>:<path without namespace without .json>`), with JSONPath expressions in the template evaluated on rest of the object itself.

So, in the example above, the template would be filled by evaluating the JSONPath expressions on
```json
{
  "vertical_model": "willows:block/willow_log",
  "horizontal_model": "willows:block/willow_log_horizontal"
}
```

## Included

Many templates are already included with Fiddle.
They will help you define new blocks, items, models, crafting recipes and more much faster.
You can find them in the [GitHub repository `templates` folder](https://github.com/FiddleMC/Fiddle/tree/master/templates).

## Built-in

There are also some templates you can use that do not have a `.json` file anywhere.
These are templates that are not really templates, but rather built-in functions that you can use in your JSON.
Templates just provide an easy way for you to use them.

These are the built-in templates:

#### `fiddle:builtin/join_to_string`

This template accepts one parameter `items`, which must be an array.
It returns a string, which is all items in `items` joined to a string, in order.
Each item in `items` must be a primitive value (i.e. not an object or array).

For example:
```json
{
  "block.willows.willow_log": {
    "@template": "fiddle:builtin/join_to_string",
    "items": [
      "$.willow_display_name"
      "$."
    ]
  }
}
```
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


#### `fiddle:builtin/blockstate_to_item_model`

This template returns a reference to an item model that is created for the blockstate referenced in the `blockstate` parameter.

For example
-->

<details>
<summary><h2><img src="images/folder.png" height="32px"> <code>content</code></h2></summary>

This folder contains the new blocks and items.
For each namespace, it can contain two folders: `blocks` and `items`.

<details>
<summary><h3><img src="images/folder.png" height="16px"> <code>content/&lt;namespace&gt;/blocks</code></h3></summary>

This folder contains a file for each new block type.

JSON format (* = required):

<table>
  <tr>
    <td>
      <b><code>parent</code>*</b><br><i>string</i>
    </td>
    <td>
      <details>
        <summary>The parent block of this block</summary>
        <br>
        The parent determines which block states this block has (including their collision boxes), and inherits some of the effects of that parent.
        <br>
        <i>For example</i>, if you use <code>"minecraft:oak_log"</code> as parent, the block will have 3 block states (one per axis), and these will be placed correctly based on the block face that a player clicks.
        <br><br>
        The effects of the parent that will be inherited can be found on the <a href="https://github.com/FiddleMC/Fiddle/wiki/Parents#blocks">Parents</a> page.
      </details>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <b><code>properties</code></b><br><i>object</i>
      <table>
        <tr>
          <td>
            <b><code>parent</code></b><br><i>string</i>
          </td>
          <td>
            <details>
              <summary>The parent from which the properties are inherited</summary>
              <br>
              By default, all properties are inherited from the top-level <code>parent</code> value (described above), but if you would like to inherit properties from a different block, you can set this value.
              <br>
              For example, you could make a block <code>more_slabs:obsidian_slab</code>, with parent <code>"minecraft:blackstone_slab"</code> and properties parent <code>"minecraft:obsidian"</code>, so that it has the same explosion resistance etc. as obsidian.
            </details>
          </td>
        </tr>
        <tr>
          <td>
            <b><code>map_color</code></b><br><i>string</i>
          </td>
          <td>
            <details>
              <summary>The map color of the block</summary>
              <br>
              This must be one of the <a href="https://minecraft.wiki/w/Map_item_format#Base_colors">existing map color names</a>, formatted as a namespaced key, for example <code>"minecraft:metal"</code> or <code>"minecraft:color_blue"</code>.
            </details>
          </td>
        </tr>
        <tr>
          <td>
            <b><code>explosion_resistance</code></b><br><i>float</i>
          </td>
          <td>
            <details>
              <summary>The explosion resistance of the block</summary>
              <br>
              This must be 0 or higher.
              <br>
              You can find the explosion resistance (als called "blast resistance") of vanilla blocks <a href="https://minecraft.wiki/w/Explosion#Blast_resistance">here</a>.
            </details>
          </td>
        </tr>
        <tr>
          <td>
            <b><code>destroy_time</code></b><br><i>float</i>
          </td>
          <td>
            <details>
              <summary>The time it takes to break the block</summary>
              <br>
              For blocks that can be broken, this must be either 0 or higher (0 for instant break). For blocks that are unbreakable (like barrier blocks), this value can be set to -1.
              <br>
              You can find the destroy time (also called "hardness") of vanilla blocks <a href="https://minecraft.wiki/w/Breaking#Blocks_by_hardness">here</a>.
            </details>
          </td>
        </tr>
        <tr>
          <td>
            <b><code>requires_correct_tool_for_drops</code></b><br><i>boolean</i>
          </td>
          <td>
            <details>
              <summary>Whether this block requires the correct type of tool (for example, axe or pickaxe) for drops</summary>
              <br>
              The correct type of tool is determined by a block tag (for example <code>#mineable/axe</code>).
            </details>
          </td>
        </tr>
        <tr>
          <td>
            <b><code>friction</code></b><br><i>float</i>
          </td>
          <td>
            <details>
              <summary>How much entities slide over this block</summary>
              <br>
              This must be between 0.001 and 0.999 (inclusive).
              <br>
              For example, the default value is 0.6, but for ice it is 0.98, and for blue ice it is 0.989.
            </details>
          </td>
        </tr>
        <tr>
          <td>
            <b><code>ignited_by_lava</code></b><br><i>boolean</i>
          </td>
          <td>
            Whether this block can catch fire when close to lava
          </td>
        </tr>
        <tr>
          <td>
            <b><code>instrument</code></b><br><i>string</i>
          </td>
          <td>
            <details>
              <summary>The instrument played when this block is below a note block</summary>
              <br>
              This must be one of the <a href="https://minecraft.wiki/w/Note_Block#Instruments">existing instruments</a>, formatted as a namespaced key, for example <code>"minecraft:iron_xylophone"</code> or <code>"minecraft:creeper"</code>.
            </details>
          </td>
        </tr>
      </table>
    </td>
  </tr>
  <tr>
    <td>
      <b>parent-specific values</b>(*)
    </td>
    <td>
      Depending on the value of <code>parent</code>, there may be some other values that are possible or required. For example, for stairs blocks, an additional <code>full_block_state</code> value is required. You can find which additional values exist on the <a href="https://github.com/FiddleMC/Fiddle/wiki/Parents#blocks">Parents</a> page.
    </td>
  </tr>
</table>

#### Examples

`content/willows/blocks/willow_log.json`:
> ```json
> {
>   "parent": "minecraft:oak_log"
> }
> ```

`content/metal_working/blocks/gold_stairs.json`:
> ```json
> {
>   "parent": "minecraft:bamboo_stairs"
> }
> ```

`content/dirt_shapes/blocks/dirt_slab.json`:
> ```json
> {
>   "parent": "minecraft:mud_brick_slab"
> }

</details>

<details>
<summary><h3><img src="images/folder.png" height="16px"> <code>content/&lt;namespace&gt;/items</code></h3></summary>

This folder contains a file for each new item type.

JSON format (`*` = required):

<table>
  <tr>
    <td>
      <b><code>parent</code>*</b><br><i>string</i>
    </td>
    <td>
      <details>
        <summary>The parent item of this item</summary>
        <br>
        The parent determines which properties this item has,
        and inherits some of the effects of that item.
        <br>
        <i>For example</i>, if you use the <code>"minecraft:stone_bricks"</code> as parent, the item will be a block item.
        <br><br>
        The effects of the parent that will be inherited can be found on the <a href="https://github.com/FiddleMC/Fiddle/wiki/Parents#items">Parents</a> page.
      </details>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <b><code>properties</code></b><br><i>object</i>
      <table>
        <tr>
          <td>
            <b><code>parent</code></b><br><i>string</i>
          </td>
          <td>
            <details>
              <summary>The parent from which the properties are inherited</summary>
              <br>
              By default, all properties are inherited from the top-level <code>parent</code> value (described above), but if you would like to inherit properties from a different item, you can set this value.
            </details>
          </td>
        </tr>
        <tr>
          <td>
            <b><code>max_stack_size</code></b><br><i>int</i>
          </td>
          <td>
            The max stack size, between 1 and 64 (inclusive)
          </td>
        </tr>
        <tr>
          <td>
            <b><code>is_fire_resistant</code></b><br><i>boolean</i>
          </td>
          <td>
            If true, this item does not get destroyed from burning in fire or lava (just like netherite items)
          </td>
        </tr>
      </table>
    </td>
  </tr>
  <tr>
    <td>
      <b>parent-specific values</b>(*)
    </td>
    <td>
      Depending on the value of <code>parent</code>, there may be some other values that are possible or required. For example, for block items, an additional <code>block</code> value is possible (but not required). You can find which additional values exist on the <a href="https://github.com/FiddleMC/Fiddle/wiki/Parents#items">Parents</a> page.
    </td>
  </tr>
</table>

#### Examples

`content/willows/items/willow_log.json`:
> ```json
> {
>   "parent": "minecraft:oak_log"
> }
> ```

</details>

</details>