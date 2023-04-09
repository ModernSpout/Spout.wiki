# Development folder

When you are making a pack, you can also put the pack files into a regular folder directly (for example `fiddle_packs/Willows`), so that it is easier to edit.
Fiddle will load every `.rar` file, `.zip` file or folder that is in the `fiddle_packs` folder.

# In a plugin

Additionally, you can also embed a Fiddle pack inside a Bukkit plugin.
Just place the Fiddle pack files directly into the plugin `.jar` file, and add the plugin to the `plugins` folder as usual.

*Also see:* [Making a plugin for Fiddle](https://github.com/FiddleMC/Fiddle/wiki/Making-a-plugin-for-Fiddle)

# Namespace

Every resource in a pack has a namespace.
You must use a fitting namespace for your pack.
For example, for a pack named Willows, you could use the namespace `willows:`, so that a new block named `willow_log` has the namespaced key `willows:willow_log`.
Also, all file folders are in a namespace folder (for example the folder `assets/<namespace>/textures`, which would be `assets/willows/textures` for the `willows:` namespace).

# Structure

To make adding content as easy as possible, packs follow the same format as a vanilla [resource](https://minecraft.fandom.com/wiki/Resource_pack) or [data pack](https://minecraft.fandom.com/wiki/Data_pack).
Fiddle packs allow you to add new block states, textures and models (like a resource pack) and crafting recipes, tags and more (like a data pack).

## [🠦 Pack format](https://github.com/FiddleMC/Fiddle/wiki/Pack-format)