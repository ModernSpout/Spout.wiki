The archetype of a new block or item determines the technical properties that the block or item will have on the server side.

# Blocks

The archetype of a new block determines which block states this block has (including their collision boxes), and inherits all the effects of that type of block.
For example, if you use the `minecraft:rotated_pillar_block` archetype, the block will have 3 block states (one per axis), and these will be placed correctly based on the block face that a player clicks.

#### <img src="images/blocks/Oak_Planks.webp" height="32px"> `minecraft:block`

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

#### <img src="images/blocks/Quartz_Pillar_29_JE3_BE2.webp" height="32px"> `minecraft:rotated_pillar`

A cube that can be placed in 3 directions, one per axis.

[Block states](https://minecraft.fandom.com/wiki/Block_states#Purpur_and_Quartz_Pillar)

*Examples:*
* `minecraft:oak_log`
* `minecraft:oak_wood`
* `minecraft:deepslate`
* `minecraft:basalt`
* `minecraft:bone_block`
* `minecraft:purpur_pillar`

#### <img src="images/blocks/Oak_Leaves.webp" height="32px"> `minecraft:leaves`

A leaves block.

[Block states](https://minecraft.fandom.com/wiki/Block_states#Leaves)

*Examples:*
* `minecraft:oak_leaves`
* `minecraft:azalea_leaves`
* `minecraft:flowering_azalea_leaves`

#### <img src="images/blocks/Oak_Stairs_29_JE7_BE6.webp" height="32px"> `minecraft:stair`

A block shaped like stairs.

[Block states](https://minecraft.fandom.com/wiki/Block_states#Stairs)

*Examples:*
* `minecraft:oak_stairs`
* `minecraft:cobblestone_stairs`
* `minecraft:purpur_stairs`

#### <img src="images/blocks/Oak_Slab_JE5_BE2.webp" height="32px"> `minecraft:slab`

A slab (slab blocks can be a bottom, top or double slab).

[Block states](https://minecraft.fandom.com/wiki/Block_states#Slabs)

*Examples:*
* `minecraft:oak_slab`
* `minecraft:cobblestone_slab`
* `minecraft:sandstone_slab`
* `minecraft:smooth_stone_slab`
* `minecraft:petrified_oak_slab`

#### <img src="images/blocks/Cobblestone_Wall_JE2_BE2.webp" height="32px"> `minecraft:wall`

A wall.

[Block states](https://minecraft.fandom.com/wiki/Block_states#Walls)

*Examples:*
* `minecraft:cobblestone_wall`
* `minecraft:stone_wall`
* `minecraft:nether_brick_wall`

#### <img src="images/blocks/Oak_Fence_29.webp" height="32px"> `minecraft:fence`

A fence.

[Block states](https://minecraft.fandom.com/wiki/Block_states#Fences)

*Examples:*

* `minecraft:oak_fence`
* `minecraft:bamboo_fence`
* `minecraft:cherry_fence`
* `minecraft:warped_fence`
* `minecraft:nether_brick_fence `

#### <img src="images/blocks/Oak_Fence_Gate_JE4_BE2.webp" height="32px"> `minecraft:fence_gate`

A fence gate.

[Block states](https://minecraft.fandom.com/wiki/Block_states#Fence_Gates)

*Examples:*
* `minecraft:oak_fence_gate`
* `minecraft:bamboo_fence_gate`
* `minecraft:cherry_fence_gate`
* `minecraft:warped_fence_gate`

#### <img src="images/blocks/Oak_Sapling_JE14.webp" height="32px"> `minecraft:sapling`

A sapling, from which a type of tree can grow.

[Block states](https://minecraft.fandom.com/wiki/Block_states#Saplings)

*Examples:*
* `minecraft:oak_sapling`
* `minecraft:cherry_sapling`

#### <img src="images/blocks/Poppy_JE8_BE2.webp" height="32px"> `minecraft:flower`

A small flower.
This type only has 1 block state.

[Block states](https://minecraft.fandom.com/wiki/Block_states#Saplings)

*Examples:*
* `minecraft:dandelion`
* `minecraft:oxeye_daisy`
* `minecraft:orange_tulip`

#### <img src="images/blocks/Fire.webp" height="32px"> `minecraft:fire`

A fire block that can be attached to a block below or on the side, and that burns out after some time.

[Block states](https://minecraft.fandom.com/wiki/Block_states#Fire)

*Example:* `minecraft:fire`

#### <img src="images/blocks/Soul_Fire_JE1.webp" height="32px"> `minecraft:soul_fire`

A fire block that can be attached to a block below.
This type only has 1 block state.

*Example:* `minecraft:soul_fire`

<!--- not supported yet

#### <img src="images/blocks/Oak_Sign_29.webp" height="32px"> `minecraft:standing_sign`

A standing sign.

[Block states](https://minecraft.fandom.com/wiki/Sign#Block_states)

*Examples:*
* `minecraft:oak_sign`
* `minecraft:warped_sign`

#### <img src="images/blocks/Oak_Wall_Sign_29_JE2_BE2.webp" height="32px"> `minecraft:wall_sign`

A sign attached to the side of a block with its back.

[Block states](https://minecraft.fandom.com/wiki/Sign#Block_states)

*Examples:*
* `minecraft:oak_wall_sign`
* `minecraft:warped_wall_sign`

#### <img src="images/blocks/Oak_Hanging_Sign_JE1_BE1.webp" height="32px"> `minecraft:ceiling_hanging_sign`

A hanging sign attached to the bottom of the block above.

[Block states](https://minecraft.fandom.com/wiki/Sign#Block_states)

*Examples:*
* `minecraft:oak_hanging_sign`
* `minecraft:warped_hanging_sign`

#### <img src="images/blocks/Oak_Wall_Hanging_Sign_JE1_BE1.webp" height="32px"> `minecraft:wall_hanging_sign`

A hanging sign attached to the side of a block.

[Block states](https://minecraft.fandom.com/wiki/Sign#Block_states)

*Examples:*
* `minecraft:oak_wall_hanging_sign`
* `minecraft:warped_wall_hanging_sign`

#### <img src="images/blocks/Block_of_Amethyst_JE3_BE1.webp" height="32px"> `minecraft:amethyst`

The same as `minecraft:block`, but plays an amethyst sound when hit by a projectile.
This type only has 1 block state.

*Example:* `minecraft:amethyst_block`

#### <img src="images/blocks/Budding_Amethyst_JE3_BE1.webp" height="32px"> `minecraft:budding_amethyst`

The same as `minecraft:amethyst_block`, but randomly grows amethyst clusters over time.
This type only has 1 block state.

*Example:* `minecraft:budding_amethyst`

#### <img src="images/blocks/Amethyst_Cluster_29_JE1.webp" height="32px"> `minecraft:amethyst_cluster`

A (growing) amethyst cluster.

[Block states](https://minecraft.fandom.com/wiki/Block_states#Amethyst_Buds_and_Amethyst_Cluster)

*Examples:*
* `minecraft:amethyst_cluster`
* `minecraft:medium_amethyst_bud`

-->

# Items

The archetype of a new item determines which properties this item has, and inherits all the effects of that type of item.

#### <img src="images/items/Brick_JE2_BE2.webp" height="32px"> `minecraft:item`

The archetype for any item that does not fit one of the other archetypes.

*Examples:*
* `minecraft:brick`
* `minecraft:gold_nugget`
* `minecraft:spider_eye`
* `minecraft:totem_of_undying`
* `minecraft:pottery_shard_archer`

#### <img src="images/blocks/Stone_Bricks_JE3_BE2.webp" height="32px"> `minecraft:block`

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

#### <img src="images/items/oak_door.png" height="32px"> `minecraft:double_high_block`

The item form of an object that consists of 2 vertically stacked blocks.

*Examples:*
* `minecraft:oak_door`
* `minecraft:iron_door`
* `minecraft:sunflower`
* `minecraft:tall_grass`
* `minecraft:small_dripleaf`

#### <img src="images/items/Music_Disc_13_JE1_BE1.webp" height="32px"> `minecraft:record`

A music disc.

*Examples:*
* `minecraft:music_disc_cat`
* `minecraft:music_disc_pigstep`
* `minecraft:music_disc_5`