# Welcome to the Islands wiki!

Here I will give more detailed explanation of how Islands plugin works, how you can set it up and how to further configure the plugin.

## Getting Started

Setting up the plugin is fairly easy. First, grab the latest .jar from [SpigotMC](https://www.spigotmc.org/resources/islands-home-islands-with-biomes-for-improved-survival-experience.84303/) or [releases](https://github.com/aleksilassila/Islands/releases). After you have moved the .jar to plugins/ folder, add following lines to your `bukkit.yml` file.
You will also have to install VoidGenerator plugin. Alternatively you can use other generators that generate empty worlds too.

```
worlds:
  <Islands World Name>:
    generator: VoidGenerator:PLAINS
```

Replace `<Islands World Name>` with the **value of** `islandsWorldName` from `plugins/Islands/config.yml`.
You may want to also make sure that `level-name` in `server.properties` matches `islandsWorldName`.
This is because the world specified in `level-name` holds player inventory data. If you set up automatic `wilderness` wipes, make sure you are not using the world specified in `level-name` as wilderness.

**Should you not set the world generator for `islands` world, your islands will spawn in normal world instead of an empty one.** If you are using Multiverse to create the world, still add the necessary lines to bukkit.yml **before** you create the world. Multiverse with this plugin is known to cause some issues with world generation.

To enable island protection, GriefPrevention plugin must be installed on the server.
Islands plugin uses GP to claim new islands for players, and should not interfere with your existing claims in other worlds.
See [GriefPrevention And Protecting](GriefPrevention-and-Protecting) page for more information about protecting and GP.

Also it is recommended to allocate > 2GB of memory (bare minimum!) to the server, 
since the plugin needs 2 additional worlds to be active (wilderness and islandSource worlds).
If you experience server freezes when creating an island (like my demo server), 
it's probably because your server can't handle all the worlds.

### Optional (but recommended)

You also should set `level-type` as `FLAT` in server.properties. This ensures that the "void darkness" starts at level 0.
Normal worlds have void darkness start at around level 64, which makes the void below islands look dark if the island is located below level 64.

The plugin will generate `wilderness` world for you, which is where players will spawn when they jump off their island.
You can change the world name with `wildernessWorldName` in the plugin config.
*Unless `wildernessWorldName` is the same as `level-name`, deleting this world should not wipe players' inventories.*

If you are using plugins that define same commands as islands (home, visit), you can choose which command gets ran using [commands.yml](https://bukkit.gamepedia.com/Commands.yml). If you are using other home plugin with islands, you can [configure](config.yml) islands to use prefix /island before /islands:home command (/home -> /is home). Because Islands will still define the /home command (cannot be changed), you will have to add following lines to your `commands.yml` file under `aliases`:

```
  home:
  - essentials:home
```

"essentials:home" is the wanted home command with plugin prefix. If you are using something else than essentials for your homes, replace "essentials" part with the name of that plugin.

That's all you need. However, this plugin can do much more than that. Check out these pages to further customize Islands:
- [Commands And Permissions](Commands-And-Permissions)
- [config.yml](config.yml)
- [How does the plugin work?](How-does-it-work)
- [Custom Island Shapes](Island-Shapes)
- [Custom messages and locales](Messages-And-Locales)

If you have a public server with my plugin, feel free to hit me up. I'd be happy to pay you a visit or even play a little :)

## Support

You can discuss this plugin at [SpigotMC](https://www.spigotmc.org/resources/islands-home-islands-with-biomes-for-improved-survival-experience.84303/). If you need help you can contact me there or in discord: 0x3A7F14#9316. If you find a bug, you can report it here by creating [an issue](https://github.com/aleksilassila/Islands/issues).

Note that this wiki is most likely full of typos, bad grammar or I may have explained some things unclearly. If you notice any major inconveniences, feel free to edit this wiki or hit me up.

## Compiling

Nothing special, except the project uses IF GUI management library. Download that and add it as a library. Make sure you extract the library to the artifact output jar. I will use maven or something in the future I promise
