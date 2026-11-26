# Minecraft mods and plugins

## Understand the difference

- A **mod** runs through a loader such as Fabric, Forge, or NeoForge. Check the exact Minecraft version, loader, dependencies, and whether it must be installed on the server, client, or both.
- A **plugin** runs on compatible plugin servers such as Paper. Plugins are not interchangeable with Fabric mods.
- Some performance mods are server-side only; gameplay/content mods may require every player to install a matching set. Always check the exact release metadata.

## Examples

- **Chunky** pre-generates chunks. Different builds target different server platforms/loaders. Check the exact build and command syntax for your setup.
- **Lithium** optimizes game logic for supported loaders and versions.
- **FerriteCore** targets memory-use optimization for supported loaders and versions.

Do not assume a project supports the installed Minecraft version just because an older release did. Check the project’s official/current release page, dependencies, environment (server/client), and loader requirements. Sources: [Modrinth](https://modrinth.com/) and [CurseForge Minecraft](https://www.curseforge.com/minecraft).

## Safe install workflow

1. Record game version, Java version, server software, loader/build, mod/plugin list, dependencies, and client requirements.
2. Read the exact release notes and compatibility metadata.
3. Stop the server cleanly and confirm it is stopped.
4. Make and verify a full backup of the world and configuration.
5. Install one change at a time in the correct `mods` or `plugins` directory. Keep prior known-good files outside the active folder.
6. Start and inspect the full log for missing dependencies, wrong loader/version, mixin errors, datapack failures, and world conversion warnings.
7. Test risky changes on a copy of the world.
8. If startup fails, stop the server and roll back the changed file/configuration from the known-good copy. Do not delete the world to fix a software error.

## Chunky pre-generation

Pre-generation can reduce exploration-time world generation spikes, but it uses CPU, disk, and time. Large radii grow rapidly in total area. Use the official [Chunky pregeneration guide](https://github.com/pop4959/Chunky/wiki/Pregeneration) for commands supported by the exact build.

Choose a limited radius, monitor ETA, disk space, server tick delay, and laptop temperature, and run this when players are not using the server. Pause with the supported command if needed, then stop cleanly. Confirm generated chunks and task state before resuming. Avoid starting multiple generation tasks unless you understand the load.
