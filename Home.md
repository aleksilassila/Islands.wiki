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

That's all you need. However, this plugin can do much more than that. Check out these pages to further customise Islands:
- [config.yml](config.yml)
- [How does the plugin work?](How-does-it-work)
- [Custom Island Shapes](Island-Shapes)
- [Commands And Permissions](Commands-And-Permissions)

## Support

You can discuss this plugin at [SpigotMC](https://www.spigotmc.org/resources/islands-home-islands-with-biomes-for-improved-survival-experience.84303/). If you need help you can contact me there or in discord: 0x3A7F14#9316. If you find a bug, you can report it here by creating [an issue](https://github.com/aleksilassila/Islands/issues).