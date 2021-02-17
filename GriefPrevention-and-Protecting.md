# GriefPrevention and Protecting

Islands plugin supports GriefPrevention plugin integration to handle island protection. Make sure you have GriefPrevention installed on your server. If you don't need to protect any islands, you can use a [version of Islands plugin](https://github.com/aleksilassila/Islands/releases/tag/v5.0.0) that doesn't have GriefPrevention as a dependency. However, this version might crash on some occasions if you decide to use GP protection after all (Blame Spigot).

GriefPrevention should work with Islands out of the box. By default, Islands changes GP world modes for islands and wilderness worlds for you, so you don't need to touch GriefPrevention configuration. Islands plugin also handles creating, deleting and transferring claims, so players don't have to do anything by hand. The claims created by Islands are admin claims, meaning that players can't delete them with `/abandonclaim` command and creating them also doesn't cost any buildblocks.

Trusting other players now works through GP's commands. Players have permission to manage their islands' claims, so they can use commands such as `/trust` and `/containertrust` to trust other players.

If you are new to GriefPrevention, you can check out their [Wiki](https://github.com/TechFortress/GriefPrevention/wiki) for more information.