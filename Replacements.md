When you load a pack, it loads every block, item, model, crafting recipe, etc.
But sometimes, there may be multiple packs that add the same block or item.
This currently happens frequently with mods: there are a *lot* of [mods that add their own copper to Feed the Beast](https://ftb.fandom.com/wiki/Copper)).

For example, there may be a pack called Masonry that adds `masonry:tuff_stairs`, and also a pack called More Stairs that adds `more_stairs:tuff_stairs`.
Similarly for items, there may be a pack called All The Nuggets that adds `all_the_nuggets:copper_nugget`, and also a pack called Metal Constructions that adds `metal_construction:copper_nugget`.

In this case, it's not nice to have multiple versions of the same item.
To avoid having multiple versions of the same item, while still making it possible for server owners to use both these packs if they want, Fiddle allows servers to define that some blocks/items from packs are **replaced** by a single version.

# Configuring replacements

In the global configuration (`config/fiddle-global.yml`) there is a setting `replacements` with a subsetting 'materials', which initially is empty:
```yaml
replacements:
  global:
    materials: []
```

Here is an example where 1 duplicate version of `tuff_stairs` and 2 duplicate versions of `copper_nugget` (one of which is called `copper_shard` in its pack) are replaced:

```yaml
replacements:
  global:
    materials:
    - replace:
      - masonry:tuff_stairs
      by: more_stairs:tuff_stairs
    - replace:
      - all_the_nuggets:copper_nugget
      - copper_craziness:copper_shard
      by: metal_construction:copper_nugget
```

There is always one final version to use, given in `by`.
Every other version, given in the list `replace`, will be replaced by the version in `by`.

<div align="center">
  <table>
    <tr>
      <td>
        <div align="center">
          <table>
            <tr>
              <td>
                <h1>❗</h1>
              </td>
              <td>
                <b>You cannot replace blocks/items that already exist in the world</b>
              </td>
            </tr>
          </table>
        </div>
        If you ever started the server with some block or item, then it may have been saved into the world or into plugin data.
        <br>
        Currently, it is not possible to load the world data without having those blocks and items registered with their own namespaced key.
        Therefore, you can not put the namespaced key of those blocks or items (that may already exist in the world data) into a <code>replace</code> list.
        <br><br>
        That means, that if you want to replace a version of a block or item, you <b>have to</b> put it in a <code>replace</code> <b>before</b> you ever start the server and confirm that you want to add them.
        <br>
        Once you have started the server and confirmed that you want to add a block/item, that block/item can not be replaced anymore.
      </td>
    </tr>
  </table>
</div>

# Effects

## Packs

All occurrences of a replaced block/item in a pack get replaced by their replacement.
For example, if on a server, `masonry:tuff_stairs` is replaced by `more_stairs:tuff_stairs` (like in the example above), and the Masonry pack has a crafting recipe for making `masonry:tuff_stairs`, then that crafting recipe will still be added, but will give `more_stairs:tuff_stairs` instead.

## Plugins

Plugins will work as normal, provided that they [compare `Material` instances directly](https://github.com/FiddleMC/Fiddle/wiki/Plugin-compatibility#comparisons).

#### Mechanism

For any block or item that has been replaced, [`Material.matchMaterial(<namespaced key>)`](https://jd.papermc.io/paper/1.19/org/bukkit/Material.html#matchMaterial(java.lang.String)) will return the replacement `Material`.

For example, if on a server, `masonry:tuff_stairs` is replaced by `more_stairs:tuff_stairs` (like in the example above), and the Masonry pack includes a plugin with the following code specifically made for `masonry:tuff_stairs`:
```java
@EventHandler
public void onBlockBreak(BlockBreakEvent event) {
    if (event.getBlock().getType() == Material.matchMaterial("masonry:tuff_stairs")) {
        event.getPlayer().sendMessage("So you think you are tuff?");
    }
}
```
then the `Material.matchMaterial("masonry:tuff_stairs")` call will return the actual `Material` instance that is used on the server, in this case `more_stairs:tuff_stairs`, and the code will still work correctly.

So this:
```java
System.out.println(Material.matchMaterial("masonry:tuff_stairs").getKey().toString());
```
would print "`more_stairs:tuff_stairs`".