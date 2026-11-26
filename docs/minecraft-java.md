# Minecraft Java server

## Choose server software

| Type | Use when | Check first |
| --- | --- | --- |
| Vanilla | Standard Java Edition behavior | Official server download and matching client version |
| Fabric | The desired mods support Fabric | Minecraft version, Fabric Loader, Fabric API if required, each mod’s version and side |
| Paper | The desired plugins support Paper | Paper build and plugin compatibility; plugins are not Fabric mods |
| Forge/NeoForge/other | A modpack or mod requires it | Exact loader and pack release; clients may need matching installation |

Do not put Fabric mod files in a Paper `plugins` folder or Paper plugins in a Fabric `mods` folder.

## Check Java

Read the selected Minecraft release’s requirements. Java requirements change between releases and distributions. In Command Prompt:

```text
java -version
```

Check that the reported version and architecture match the server requirements. If multiple Java versions exist, verify which executable the server launch command uses. Follow the game or loader’s documentation for a trusted runtime download.

## Install and first start

1. Create a new, empty folder for this instance, for example `[SERVER_FOLDER]`.
2. Download the official server file or loader into that folder.
3. Follow the current project instructions to create a launch script. Use a conservative memory allocation that leaves room for Windows. Example only:

   ```text
   java -Xms[START_RAM] -Xmx[MAX_RAM] -jar [SERVER_JAR] nogui
   ```

   Replace placeholders with valid values and the exact file name. Do not copy an old command without checking current instructions.
4. Start once from the server folder. It may create configuration files and stop with an EULA message.
5. Read the [Minecraft EULA](https://www.minecraft.net/en-us/eula). Set `eula=true` only if you agree to it.
6. Start again and wait for the server’s ready message, commonly `Done`. Read the full log if it fails.

## Configure and protect

- Stop the server before editing `server.properties` unless the setting explicitly supports live changes.
- Confirm `level-name` points to the intended world. Changing a seed does not regenerate existing chunks.
- For a private Java server, consider enabling the whitelist and adding exact player names through the console. Give operator privileges only to trusted administrators.
- The default Java port is commonly TCP 25565; verify the active setting and any tunnel/forward mapping. A port number alone does not make the server reachable.
- Keep credentials and private addresses out of screenshots, public chats, and documentation.

## Start, save, and stop

Start the intended instance from its folder or management panel. Confirm the process reaches the ready message and the instance is Running. Before stopping, use the documented save/flush command if needed, wait for completion, then issue `stop` or use the panel’s graceful Stop action. Wait for Stopped and process exit before copying world files.

## Add another Minecraft instance

1. Create another clearly named server folder; do not clear or overwrite the first one.
2. Install the chosen server software independently. Give it its own launch command, configuration, logs, and world folder.
3. Check `level-name` before first start.
4. If both instances could run simultaneously, assign distinct local ports and map/firewall only the required game ports.
5. Verify the panel points to the correct working folder and executable.
6. If cloning a world is intended, stop the source server, back it up, restore a copy into the new instance, and verify the destination. Never run both servers against one live world folder.

## Back up and restore

- Stop the server cleanly and confirm it is stopped.
- Copy the entire world folder and related server configuration to dated, separate storage. Preserve previous known-good backups.
- Verify the backup exists and is non-empty. For valuable worlds, test restoring it into a separate temporary server folder.
- To restore, stop the destination server and move its current world aside. Copy the backup into the directory named by `level-name`. Keep compatible server version, loader, datapacks, and mods. Start and inspect logs before inviting players.

Back up the whole world directory, including dimension folders, datapacks, and player data. A live folder copy can fail or capture inconsistent files.

## Official references

- [Minecraft server download](https://www.minecraft.net/en-us/download/server)
- [Minecraft server setup and EULA help](https://help.minecraft.net/hc/en-us/articles/360058525452)
- [Minecraft EULA](https://www.minecraft.net/en-us/eula)
- [Fabric Windows Java guide](https://docs.fabricmc.net/players/installing-java/windows)
- [Fabric mod installation](https://docs.fabricmc.net/players/installing-mods)
