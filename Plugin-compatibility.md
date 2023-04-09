All Bukkit plugins that work with 1.13+ namespaced keys (instead of old Bukkit enum names) already work with all new blocks and items in Fiddle.

# Material

You can get and use all custom blocks and items with the regular Bukkit API.

### Getting a custom Material

✔️ Getting a custom `Material` instance using its namespaced key:
```java
Material willowLog = Material.matchMaterial("willows:willow_log");
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;🠦 [Material.matchMaterial(...)](https://jd.papermc.io/paper/1.19/org/bukkit/Material.html#matchMaterial(java.lang.String))\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(returns null if the Material doesn't exist)

❌ Do not use `Material.valueOf(...)`

Custom blocks and items are included in `Material.values()`.

### Saving to a database or file

✔️ Use `material.getKey().toString()`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Example return value:* `"willows:willow_log"`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;🠦 [Material.getKey()](https://jd.papermc.io/paper/1.19/org/bukkit/Material.html#getKey())

❌ Do not use `material.toString()` or `material.name()`

### Comparisons

Some of your pack's blocks or items may have been [replaced](https://github.com/FiddleMC/Fiddle/wiki/Replacements).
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
// Comparing two Materials is good! This example uses ==
if (block.getType() == Material.matchMaterial("willows:willow_log")) {
    ...
}
```

```java
// Comparing two Materials is good! This example uses equals()
if (block.getType().equals(Material.matchMaterial("willows:willow_log"))) {
    ...
}
```

### Keys in maps

In addition to the above, you must never use `Material` namespaced keys as a key in maps, but instead use `Material` directly.

❌ Do not do this:
```java
// Using Materials' namespaced keys (as strings) as keys in a map is bad:
Map<String, Integer> countPerMaterial = ...
...
countPerMaterial.put("willows:willow_log", 5);
countPerMaterial.put(block.getType().getKey().toString(), 6);
```

```java
// Using Materials' namespaced keys (as NamespacedKeys) as keys in a map is bad:
Map<NamespacedKey, Integer> countPerMaterial = ...
...
countPerMaterial.put(new NamespacedKey("willows", "willow_log"), 5);
countPerMaterial.put(block.getType().getKey(), 6);
```

✔️ Instead, use `Material` directly:

```java
// Using Material as keys in a map is good!
Map<Material, Integer> countPerMaterial = ...
...
countPerMaterial.put(Material.matchMaterial("willows:willow_log"), 5);
countPerMaterial.put(block.getType(), 6);
```