The base of a new block or item determines some of the technical properties that it has server-side.

# Blocks

The base of a new block determines which block states this block has (including their collision boxes), and inherits some common effects of all blocks with that base.
For example, if you use the `minecraft:rotated_pillar_block` base, the block will have 3 block states (one per axis), and these will be placed correctly based on the block face that a player clicks.

<table align="center"><tr><td>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;🧱&nbsp;&nbsp;&nbsp; <b>Bases</b> have been designed and are being worked on,&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; but they have not been finished and added yet.&nbsp;&nbsp;&nbsp;&nbsp;
<br><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Currently, only <code>minecraft:base/block</code> and <code>minecraft:base/block/stairs></code> are supported.&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;
</td></tr></table>

#### <img src="images/blocks/Oak_Planks.webp" height="32px"> `minecraft:base/block`

The most basic type of block: a cube with only 1 block state.

*Examples:*
* `minecraft:oak_planks`
* `minecraft:cobblestone`
* `minecraft:red_concrete`
* `minecraft:waxed_exposed_cut_copper`
* `minecraft:glowstone`
* `minecraft:dried_kelp_block`
* `minecraft:reinforced_deepslate`
* `minecraft:lodestone`

#### <img src="images/blocks/Quartz_Pillar_29_JE3_BE2.webp" height="32px"> `minecraft:base/block/rotated_pillar`

A cube that can be placed in 3 directions, one per axis.
The placement direction depends on the block face that a player clicks.

[Block states](https://minecraft.fandom.com/wiki/Basalt/BS)

*Examples:*
* `minecraft:oak_log`
* `minecraft:oak_wood`
* `minecraft:deepslate`
* `minecraft:basalt`
* `minecraft:bone_block`
* `minecraft:purpur_pillar`

#### <img src="images/blocks/Oak_Leaves.webp" height="32px"> `minecraft:base/block/leaves`

A leaves block.

[Block states](https://minecraft.fandom.com/wiki/Leaves/BS)

*Examples:*
* `minecraft:oak_leaves`
* `minecraft:azalea_leaves`
* `minecraft:flowering_azalea_leaves`

#### <img src="images/blocks/Oak_Stairs_29_JE7_BE6.webp" height="32px"> `minecraft:base/block/stairs`

A block shaped like stairs.

[Block states](https://minecraft.fandom.com/wiki/Stairs/BS)

*Examples:*
* `minecraft:oak_stairs`
* `minecraft:cobblestone_stairs`
* `minecraft:purpur_stairs`

#### <img src="images/blocks/Oak_Slab_JE5_BE2.webp" height="32px"> `minecraft:base/block/slab`

A slab (slab blocks can be a bottom, top or double slab).

[Block states](https://minecraft.fandom.com/wiki/Slab/BS)

*Examples:*
* `minecraft:oak_slab`
* `minecraft:cobblestone_slab`
* `minecraft:sandstone_slab`
* `minecraft:smooth_stone_slab`
* `minecraft:petrified_oak_slab`

#### <img src="images/blocks/Cobblestone_Wall_JE2_BE2.webp" height="32px"> `minecraft:base/block/wall`

A wall.

[Block states](https://minecraft.fandom.com/wiki/Wall/BS)

*Examples:*
* `minecraft:cobblestone_wall`
* `minecraft:stone_wall`
* `minecraft:nether_brick_wall`

#### <img src="images/blocks/Oak_Fence_29.webp" height="32px"> `minecraft:base/block/fence`

A fence.

[Block states](https://minecraft.fandom.com/wiki/Fence/BS)

*Examples:*

* `minecraft:oak_fence`
* `minecraft:bamboo_fence`
* `minecraft:cherry_fence`
* `minecraft:warped_fence`
* `minecraft:nether_brick_fence `

#### <img src="images/blocks/Oak_Fence_Gate_JE4_BE2.webp" height="32px"> `minecraft:base/block/fence_gate`

A fence gate.

[Block states](https://minecraft.fandom.com/wiki/Fence_Gate/BS)

*Examples:*
* `minecraft:oak_fence_gate`
* `minecraft:bamboo_fence_gate`
* `minecraft:cherry_fence_gate`
* `minecraft:warped_fence_gate`

#### <img src="images/blocks/Oak_Trapdoor_JE4_BE2.webp" height="32px"> `minecraft:base/block/trapdoor`

A trapdoor.

[Block states](https://minecraft.fandom.com/wiki/Trapdoor/BS)

*Examples:*
* `minecraft:oak_trapdoor`
* `minecraft:bamboo_trapdoor`
* `minecraft:cherry_trapdoor`
* `minecraft:warped_trapdoor`
* `minecraft:iron_trapdoor`

#### <img src="images/blocks/Oak_Button_29_JE4.webp" height="32px"> `minecraft:base/block/button`

A button.

[Block states](https://minecraft.fandom.com/wiki/Button/BS)

*Examples:*
* `minecraft:oak_button`
* `minecraft:bamboo_button`
* `minecraft:cherry_button`
* `minecraft:warped_button`
* `minecraft:stone_button`
* `minecraft:polished_blackstone_button`

#### <img src="images/blocks/Oak_Pressure_Plate_JE5_BE2.webp" height="32px"> `minecraft:base/block/pressure_plate`

A non-weighted pressure plate.

[Block states](https://minecraft.fandom.com/wiki/Pressure_Plate/BS)

*Examples:*
* `minecraft:oak_pressure_plate`
* `minecraft:bamboo_pressure_plate`
* `minecraft:cherry_pressure_plate`
* `minecraft:warped_pressure_plate`
* `minecraft:stone_pressure_plate`
* `minecraft:polished_blackstone_pressure_plate`

#### <img src="images/blocks/Light_Weighted_Pressure_Plate_JE3_BE2.webp" height="32px"> `minecraft:base/block/weighted_pressure_plate`

A weighted pressure plate.

[Block states](https://minecraft.fandom.com/wiki/Pressure_Plate/BS)

*Examples:*
* `minecraft:light_weighted_pressure_plate`
* `minecraft:heavy_weighted_pressure_plate`

#### <img src="images/blocks/Iron_Bars_29_JE3_BE2.webp" height="32px"> `minecraft:base/block/iron_bars`

A horizontal divider block.

[Block states](https://minecraft.fandom.com/wiki/Iron_Bars/BS)

*Examples:*
* `minecraft:iron_bars`
* `minecraft:glass_pane`

#### <img src="images/blocks/Magenta_Stained_Glass_Pane_JE3_BE2.webp" height="32px"> `minecraft:base/block/stained_glass_pane`

The same as `minecraft:iron_bars`, but affects the color of a beacon beam that passes through.

[Block states](https://minecraft.fandom.com/wiki/Glass_Pane/BS)

*Examples:*
* `minecraft:white_stained_glass_pane`
* `minecraft:pink_stained_glass_pane`

#### <img src="images/blocks/Oak_Sapling_JE14.webp" height="32px"> `minecraft:base/block/sapling`

A sapling, from which a type of tree can grow.

[Block states](https://minecraft.fandom.com/wiki/Sapling/BS)

*Examples:*
* `minecraft:oak_sapling`
* `minecraft:cherry_sapling`

#### <img src="images/blocks/Poppy_JE8_BE2.webp" height="32px"> `minecraft:base/block/flower`

A small flower.
This base only has 1 block state.

*Examples:*
* `minecraft:dandelion`
* `minecraft:oxeye_daisy`
* `minecraft:orange_tulip`

#### <img src="images/blocks/Sweet_Berry_Bush_Age_3_JE1_BE1.webp" height="32px"> `minecraft:base/block/sweet_berry_bush`

A sweet berry bush.

[Block states](https://minecraft.fandom.com/wiki/Sweet_Berries/BS)

*Example:* `minecraft:sweet_berry_bush`

#### <img src="images/blocks/Red_Mushroom_JE9.webp" height="32px"> `minecraft:base/block/mushroom`

A small mushroom.
This base only has 1 block state.

*Examples:*
* `minecraft:red_mushroom`
* `minecraft:brown_mushroom`

#### <img src="images/blocks/Tall_Grass.webp" height="32px"> `minecraft:base/block/tall_plant`

One block part of a 2-block tall plant.

[Block states](https://minecraft.fandom.com/wiki/Grass/BS)

*Examples:*
* `minecraft:tall_grass`
* `minecraft:large_fern`

#### <img src="images/blocks/Peony_JE4_BE3.webp" height="32px"> `minecraft:base/block/tall_flower`

One block part of a 2-block tall flower.

[Block states](https://minecraft.fandom.com/wiki/Flower/BS)

*Examples:*
* `minecraft:sunflower`
* `minecraft:lilac`
* `minecraft:rose_bush`
* `minecraft:peony`

#### <img src="images/blocks/Small_Dripleaf_JE3.webp" height="32px"> `minecraft:base/block/small_dripleaf`

One block part of a 2-block tall small dripleaf plant.

[Block states](https://minecraft.fandom.com/wiki/Small_Dripleaf/BS)

*Example:* `minecraft:small_dripleaf`

#### <img src="images/blocks/Tall_Seagrass_JE1_BE2.webp" height="32px"> `minecraft:base/block/tall_seagrass`

One block part of a 2-block tall seagrass plant.

[Block states](https://minecraft.fandom.com/wiki/Seagrass/BS)

*Example:* `minecraft:tall_seagrass`

#### <img src="images/blocks/Lily_Pad_29.webp" width="32px"> `minecraft:base/block/waterlily`

A lily pad.

[Block states](https://minecraft.fandom.com/wiki/Lily_Pad/BS)

*Example:* `minecraft:lily_pad`

#### <img src="images/blocks/Fire.webp" height="32px"> `minecraft:base/block/fire`

A fire block that can be attached to a block below or on the side, and that burns out after some time.

[Block states](https://minecraft.fandom.com/wiki/Fire/BS)

*Example:* `minecraft:fire`

#### <img src="images/blocks/Soul_Fire_JE1.webp" height="32px"> `minecraft:base/block/soul_fire`

A fire block that can be attached to a block below.
This base only has 1 block state.

*Example:* `minecraft:soul_fire`

#### <img src="images/blocks/Campfire_JE2_BE2.webp" height="32px"> `minecraft:base/block/campfire`

A campfire.

[Block states](https://minecraft.fandom.com/wiki/Campfire/BS)

*Examples:*
* `minecraft:campfire`
* `minecraft:soul_campfire`

#### <img src="images/blocks/Cake_JE4.webp" height="32px"> `minecraft:base/block/cake`

A cake.

[Block states](https://minecraft.fandom.com/wiki/Cake/BS)

*Example:* `minecraft:cake`

#### <img src="images/blocks/Cake_with_Magenta_Candle_JE1.webp" height="32px"> `minecraft:base/block/candle_cake`

A cake with a candle.

[Block states](https://minecraft.fandom.com/wiki/Cake/BS)

*Examples:*
* `minecraft:white_candle_cake`
* `minecraft:pink_candle_cake`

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