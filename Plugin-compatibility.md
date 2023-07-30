Bukkit plugins that use 1.13+ namespaced keys (instead of Bukkit names) already work with all new blocks and items in Fiddle!

# Backwards compatibility

<table align="center"><tr><td>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;🧱&nbsp;&nbsp;&nbsp; <b>Backwards compatibility mode</b> has been designed and are being worked on,&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; but has not been finished and added yet.&nbsp;&nbsp;&nbsp;&nbsp;
<br><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Currently, it is always <i>off</i>.&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;
</td></tr></table>

As a server owner, if you have plugins that rely on using Bukkit names, you can choose to use *backwards plugin compatibility mode*.

In this mode, all namespaced keys are placed into the `minecraft:` namespace and given the same Bukkit name.
For example, `masonry:white_bricks` will be automatically replaced by `minecraft:fiddle_masonry_white_bricks`, and have the Bukkit name `FIDDLE_MASONRY_WHITE_BRICKS`.

Using backwards compatibility mode is **permanent** and must be enabled in `fiddle.txt` **before** the first time the server starts with `modded=true` (in `fiddle.txt`).

# How to write compatible code

You can get and use all custom blocks and items with the regular Bukkit API.

### Get a custom Material

<table align="center"><tr><td>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;🧱&nbsp;&nbsp;&nbsp; <b>Getting custom Materials</b> has been designed and are being worked on,&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; but has not been finished and added yet.&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;
</td></tr></table>

✔️ To get a custom `Material`, use its namespaced key:
```java
Material willowLog = Material.matchMaterial("willows:willow_log");
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;🠦 [Material.matchMaterial(...)](https://jd.papermc.io/paper/1.19/org/bukkit/Material.html#matchMaterial(java.lang.String))\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(returns null if the Material doesn't exist)

❌ Do not use `Material.valueOf(...)`

### Save to a database or file

✔️ Use `material.getKey().toString()`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Example return value:* `"willows:willow_log"`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;🠦 [Material.getKey()](https://jd.papermc.io/paper/1.19/org/bukkit/Material.html#getKey())

❌ Do not use `material.toString()` or `material.name()`

### Comparisons

Some of your pack's blocks or items may have been [aliased](https://github.com/FiddleMC/Fiddle/wiki/Aliases).
Therefore, you must never compared namespaced keys of `Material` instances, but instead compare the `Material` instances directly.

❌ Do not do this:

```java
// Comparing two Materials' namespaced keys as strings is bad:
if (block.getType().getKey().toString().equals("willows:willow_log")) {
    ...
}
```

```java
// Comparing two Materials' namespaced keys as NamespacedKeys is bad:
if (block.getType().getKey().equals(new NamespacedKey("willows", "willow_log"))) {
    ...
}
```

✔️ Instead, compare `Material` instances directly:

```java
// Comparing two Materials is good! This example uses equals()
if (block.getType().equals(Material.matchMaterial("willows:willow_log"))) {
    ...
}
```

> ⚠️ Paper plans to replace Bukkit enums, including `Material`, with classes. Therefore, you should only use `.equals(…)`. Do not use `==` comparisons or `switch`.

### Keys in maps

In addition to the above, you must never use `Material` namespaced keys as a key in maps, but instead use `Material` directly.

❌ Do not do this:
```java
// Using Materials' namespaced keys (as strings) as keys in a map is bad:
Map<String, Integer> countPerMaterial = new HashMap<>();
...
countPerMaterial.put("willows:willow_log", 5);
countPerMaterial.put(block.getType().getKey().toString(), 6);
```

```java
// Using Materials' namespaced keys (as NamespacedKeys) as keys in a map is bad:
Map<NamespacedKey, Integer> countPerMaterial = new HashMap<>();
...
countPerMaterial.put(new NamespacedKey("willows", "willow_log"), 5);
countPerMaterial.put(block.getType().getKey(), 6);
```

✔️ Instead, use `Material` directly:

```java
// Using Material as keys in a map is good!
Map<Material, Integer> countPerMaterial = new HashMap<>();
...
countPerMaterial.put(Material.matchMaterial("willows:willow_log"), 5);
countPerMaterial.put(block.getType(), 6);
```

> ⚠️ Paper plans to replace Bukkit enums, including `Material`, with classes. Therefore, you should not use `EnumMap`. Use a map that works for all classes, like `HashMap`, instead.