Sometimes, there may be multiple packs that add the same block or item.
This currently happens frequently with mods: there are a *lot* of [mods that add their own copper to Feed The Beast](https://ftb.fandom.com/wiki/Copper)).

For example, there may be a pack called Masonry that adds `masonry:tuff_stairs`, and also a pack called More Stairs that adds `more_stairs:tuff_stairs`.
Similarly for items, there may be a pack called All The Nuggets that adds `all_the_nuggets:copper_nugget`, and also a pack called Metal Constructions that adds `metal_construction:copper_nugget`.

In this case, it's not nice to have multiple versions of the same item.
To avoid having multiple versions of the same item, while still making it possible for server owners to use both these packs if they want, Fiddle allows servers to define that some block/item keys from one pack are **aliases** for another.

# Configuring aliases

In the global configuration (`config/fiddle-global.yml`) there is a setting `aliases` &gt; `global` &gt; `materials`, which initially is empty:
```yaml
aliases:
  global:
    materials: []
```

Here is an example where 1 duplicate key of `tuff_stairs` and 2 duplicate keys of `copper_nugget` (one of which is called `copper_shard` in its pack) are replaced:

```yaml
aliases:
  global:
    materials:
    - from:
      - more_stairs:tuff_stairs
      to: masonry:tuff_stairs
    - from:
      - all_the_nuggets:copper_nugget
      - copper_craziness:copper_shard
      to: metal_construction:copper_nugget
```

`to` is the key that is used for the block/item on the server.\
`from` is a list of keys that are just aliases: they are replaced with the `to` key.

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
                <b>You cannot replace block/item keys that already exist in the world</b>
              </td>
            </tr>
          </table>
        </div>
        If you ever started the server with some block or item, then it may have been saved into the world or into plugin data.
        <br>
        Currently, it is not possible to load the world data without having those blocks and items registered with their own namespaced key.
        Therefore, you can not put the namespaced key of those blocks or items (that may already exist in the world data) into a <code>from</code> in the configuration.
        <br><br>
        That means, that if you want to alias a version of a block or item key instead of actually loading it, you <b>have to</b> put it in a <code>from</code> <b>before</b> you ever start the server and confirm that you want to add them.
        <br>
        Once you have started the server and confirmed that you want to add a block/item with a certain key, that key can not be replaced anymore.
      </td>
    </tr>
  </table>
</div>

# Effects

## Packs

All occurrences of an aliased block/item key (in a `from`) get replaced by the one configured as `to`.

For example, if `more_stairs:tuff_stairs` is replaced by `masonry:tuff_stairs` (like in the example above), and the More Stairs pack has a crafting recipe giving `more_stairs:tuff_stairs`, then that crafting recipe will still be added, but `more_stairs:tuff_stairs` will be read as `masonry:tuff_stairs` instead.

## Plugins

All plugins that [use direct comparisons for `Material`](https://github.com/FiddleMC/Fiddle/wiki/Plugin-compatibility#comparisons) will work as normal.

#### Example

If `more_stairs:tuff_stairs` is replaced by `masonry:tuff_stairs`, and you write the following code:
```java
@EventHandler
public void onBlockBreak(BlockBreakEvent event) {
    if (event.getBlock().getType() == Material.matchMaterial("more_stairs:tuff_stairs")) {
        event.getPlayer().sendMessage("So you think you are tuff?");
    }
}
```
then the code will work for `masonry:tuff_stairs` blocks too.

#### How it works

For any block/item key that has been replaced, [`Material.matchMaterial(<namespaced key>)`](https://jd.papermc.io/paper/1.19/org/bukkit/Material.html#matchMaterial(java.lang.String)) will return the `Material` configured as `to`.

So, for the example above, this:
```java
System.out.println(Material.matchMaterial("more_stairs:tuff_stairs").getKey().toString());
```
would print "`masonry:tuff_stairs`".