The parent of a new block or item determines some of the technical properties and effects that it has server-side.

# Blocks

The parent of a new block always determines the following:
* The block states the block has
  <br>
  For example, if you use `minecraft:oak_log` as parent, the block will have 3 block states (one per axis), and these will be placed correctly based on the block face that a player clicks.
* The hitbox and collision box of the block (for now, this may change laer)

It also inherits all the block's `properties` (see <a href="https://github.com/FiddleMC/Fiddle/wiki/Pack-format#items">Pack format</a>).

Some additional effects may be inherited as well, and some additional values in the new block's `.json` file may be required. This is documented per group of blocks below.

<table align="center"><tr><td>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;🧱&nbsp;&nbsp;&nbsp; <b>Parent blocks</b> are being worked on,&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; but they have not been finished yet.&nbsp;&nbsp;&nbsp;&nbsp;
<br><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Currently, only cubes and stairs are supported.&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;
</td></tr></table>

<table>
  <tr>
    <th>Group</th>
    <th>Vanilla blocks</th>
    <th>Block states</th>
    <th>Inherited effects</th>
    <th>Values in <code>.json</code></th>
  </tr>
  <tr>
    <td><img src="images/blocks/Oak_Planks.webp" height="16px"> Cube</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Oak_Stairs_29_JE7_BE6.webp" height="16px"> Stairs</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Stairs/BS">here</a></td>
    <td>-</td>
    <td>
      <details>
        <summary><code>full_block_state</code>*</summary>
        <br>
        The full block state for these stairs.
        <br>
        For example, for <code>more_stairs:calcite_stairs</code> this would be <code>"minecraft:calcite"</code>.
      </details>
    </td>
  </tr>
  <tr>
    <td><img src="images/blocks/Oak_Slab_JE5_BE2.webp" height="16px"> Slab</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Slab/BS">here</a></td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Oak_Fence_29.webp" height="16px"> Fence</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Fence/BS">here</a></td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Oak_Fence_Gate_JE4_BE2.webp" height="16px"> Fence gate</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Fence_Gate/BS">here</a></td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Cobblestone_Wall_JE2_BE2.webp" height="16px"> Wall</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Wall/BS">here</a></td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Oak_Trapdoor_JE4_BE2.webp" height="16px"> Trapdoor</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Trapdoor/BS">here</a></td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Oak_Button_29_JE4.webp" height="16px"> Button</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Button/BS">here</a></td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Oak_Pressure_Plate_JE5_BE2.webp" height="16px"> Non-weighted pressure plate</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Pressure_Plate/BS">here</a></td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Light_Weighted_Pressure_Plate_JE3_BE2.webp" height="16px"> Weighted pressure plate</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Pressure_Plate/BS">here</a></td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Iron_Bars_29_JE3_BE2.webp" height="16px"> Pane</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Iron_Bars/BS">here</a></td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Magenta_Stained_Glass_Pane_JE3_BE2.webp" height="16px"> Stained glass pane</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Glass_Pane/BS">here</a></td>
    <td>Affects the color of a beacon beam</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Quartz_Pillar_29_JE3_BE2.webp" height="16px"> Rotated pillar</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Basalt/BS">here</a></td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Oak_Leaves.webp" height="16px"> Leaves</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Leaves/BS">here</a></td>
    <td>Can decay</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Oak_Sapling_JE14.webp" height="16px"> Sapling</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Sapling/BS">here</a></td>
    <td>After some time passes, a tree can grow from saplings</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Poppy_JE8_BE2.webp" height="16px"> Flower</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td>-</td>
    <td>After some time passes, a tree can grow from saplings</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Sweet_Berry_Bush_Age_3_JE1_BE1.webp" height="16px"> Sweet berry bush</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Sweet_Berries/BS">here</a></td>
    <td>Damages entities in its collision box</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Red_Mushroom_JE9.webp" height="16px"> Mushroom</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td>-</td>
    <td>Spreads to nearby blocks under certain conditions</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Tall_Grass.webp" height="16px"> Tall plant</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Grass/BS">here</a></td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Peony_JE4_BE3.webp" height="16px"> Tall flower</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Flower/BS">here</a></td>
    <td>Can be duplicated by using bone meal</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Tall_Seagrass_JE1_BE2.webp" height="16px"> Tall seagrass</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Seagrass/BS">here</a></td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Small_Dripleaf_JE3.webp" height="16px"> Small dripleaf</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Small_Dripleaf/BS">here</a></td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Lily_Pad_29.webp" height="16px"> Lily pad</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Lily_Pad/BS">here</a></td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Fire.webp" height="16px"> Fire</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Fire/BS">here</a></td>
    <td><ul><li>Spreads to nearby flammable blocks</li><li>Can be attached to a block below or on the side</li><li>Burns out after some time</li><li>Burns up nearby burnable blocks</li></ul></td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Soul_Fire_JE1.webp" height="16px"> Soul fire</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td>-</td>
    <td>Can only be attached to a block below</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Campfire_JE2_BE2.webp" height="16px"> Campfire</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Campfire/BS">here</a></td>
    <td><ul><li>Sets entities on fire</li><li>Can be used to cook food without fuel</li></ul></td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Cake_JE4.webp" height="16px"> Cake</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Cake/BS">here</a></td>
    <td>Can be eaten in block form bite by bite</td>
    <td>-</td>
  </tr>
  <tr>
    <td><img src="images/blocks/Cake_with_Magenta_Candle_JE1.webp" height="16px"> Cake with candle</td>
    <td><details><summary>See all</summary>(To be added)</details></td>
    <td><a href="https://minecraft.fandom.com/wiki/Cake/BS">here</a></td>
    <td>-</td>
    <td>-</td>
  </tr>
</table>

<!--- tile states are not supported yet

#### <img src="images/blocks/Oak_Sign_29.webp" height="32px"> `minecraft:base/block/standing_sign`

A standing sign.

[Block states](https://minecraft.fandom.com/wiki/Sign/BS)

*Examples:*
* `minecraft:oak_sign`
* `minecraft:warped_sign`

#### <img src="images/blocks/Oak_Wall_Sign_29_JE2_BE2.webp" height="32px"> `minecraft:base/block/wall_sign`

A sign attached to the side of a block with its back.

[Block states](https://minecraft.fandom.com/wiki/Sign/BS)

*Examples:*
* `minecraft:oak_wall_sign`
* `minecraft:warped_wall_sign`

#### <img src="images/blocks/Oak_Hanging_Sign_JE1_BE1.webp" height="32px"> `minecraft:base/block/ceiling_hanging_sign`

A hanging sign attached to the bottom of the block above.

[Block states](https://minecraft.fandom.com/wiki/Sign/BS)

*Examples:*
* `minecraft:oak_hanging_sign`
* `minecraft:warped_hanging_sign`

#### <img src="images/blocks/Oak_Wall_Hanging_Sign_JE1_BE1.webp" height="32px"> `minecraft:base/block/wall_hanging_sign`

A hanging sign attached to the side of a block.

[Block states](https://minecraft.fandom.com/wiki/Sign/BS)

*Examples:*
* `minecraft:oak_wall_hanging_sign`
* `minecraft:warped_wall_hanging_sign`

-->

#### <img src="images/blocks/Block_of_Amethyst_JE3_BE1.webp" height="32px"> `minecraft:base/block/amethyst`

The same as `minecraft:block`, but plays an amethyst sound when hit by a projectile.
This base only has 1 block state.

*Example:* `minecraft:amethyst_block`

#### <img src="images/blocks/Budding_Amethyst_JE3_BE1.webp" height="32px"> `minecraft:base/block/budding_amethyst`

The same as `minecraft:amethyst_block`, but randomly grows amethyst clusters over time.
This base only has 1 block state.

*Example:* `minecraft:budding_amethyst`

#### <img src="images/blocks/Amethyst_Cluster_29_JE1.webp" height="32px"> `minecraft:base/block/amethyst_cluster`

A (partially grown) amethyst cluster.

[Block states](https://minecraft.fandom.com/wiki/Amethyst_Cluster/BS)

*Examples:*
* `minecraft:amethyst_cluster`
* `minecraft:medium_amethyst_bud`

# Items

The base of a new item determines which properties this item has, and inherits some common effects of all items with that base.

<table align="center"><tr><td>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;🧱&nbsp;&nbsp;&nbsp; <b>Bases</b> have been designed and are being worked on,&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; but they have not been finished and added yet.&nbsp;&nbsp;&nbsp;&nbsp;
<br><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Currently, only <code>minecraft:base/item</code> and <code>minecraft:base/item/block</code> are supported.&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;
</td></tr></table>

#### <img src="images/items/Brick_JE2_BE2.webp" height="32px"> `minecraft:base/item`

The base for any item that does not fit one of the other bases.

*Examples:*
* `minecraft:brick`
* `minecraft:gold_nugget`
* `minecraft:spider_eye`
* `minecraft:totem_of_undying`
* `minecraft:pottery_shard_archer`

#### <img src="images/blocks/Stone_Bricks_JE3_BE2.webp" height="32px"> `minecraft:base/item/block`

The item form of a block.

*Examples:*
* `minecraft:oak_planks`
* `minecraft:stone_bricks`
* `minecraft:spruce_button`
* `minecraft:orange_tulip`
* `minecraft:grass`
* `minecraft:dragon_egg`
* `minecraft:chest`
* `minecraft:blue_shulker_box`

#### <img src="images/items/oak_door.png" height="32px"> `minecraft:base/item/double_high_block`

The item form of an object that is 2 blocks tall.

*Examples:*
* `minecraft:oak_door`
* `minecraft:iron_door`
* `minecraft:sunflower`
* `minecraft:tall_grass`
* `minecraft:small_dripleaf`

#### <img src="images/items/Music_Disc_13_JE1_BE1.webp" height="32px"> `minecraft:base/item/record`

A music disc.

*Examples:*
* `minecraft:music_disc_cat`
* `minecraft:music_disc_pigstep`
* `minecraft:music_disc_5`