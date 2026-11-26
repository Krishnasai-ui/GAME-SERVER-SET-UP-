# Planning and prerequisites

## What this guide covers

This guide describes self-hosting Minecraft Java Edition and Palworld on a Windows computer. It does not assume a particular computer, game version, server loader, router access, tunnel provider, or always-on schedule. Fill in placeholders locally, and verify current vendor instructions before installing.

A self-hosted game is available only while the host is powered on, awake, connected to a working network, and running the game server process.

## Plan the setup

Decide these items before downloading anything:

| Decision | Options to evaluate |
| --- | --- |
| Minecraft software | Vanilla, Fabric, Paper, Forge/NeoForge, or software required by a chosen modpack/plugin |
| Who can join | Same LAN, private VPN, game tunnel/relay, or router port forwarding where authorized |
| Management | Console only or a panel such as MCSManager |
| Startup behavior | Manual game start, automatic panel start, or another intentional arrangement |
| Availability | Host only during play, or run longer sessions with power/cooling planned |

A second Minecraft server is a separate instance with its own folder, configuration, world, and port. Never run two instances against the same writable world folder.

## Check the Windows computer

- **Windows:** Settings → System → About. Record edition, version/build, and system type. Confirm that the selected server software supports it.
- **CPU and memory:** Task Manager → Performance → CPU and Memory. Record CPU model/core count and installed/available RAM. Leave enough memory for Windows and other services; do not allocate all RAM to a game.
- **GPU:** Task Manager → Performance → GPU or Device Manager → Display adapters. Dedicated servers usually rely more on CPU, memory, storage, and network than on a powerful GPU; verify any specific requirement.
- **Storage:** File Explorer → This PC. Check free space and drive health. Worlds, logs, updates, and backups need room. Keep valuable backups on separate storage.
- **Network:** Check stability and upload capacity. Local reachability does not prove that players on another network can connect.

## Laptop power, cooling, and storage

- Use the correct power adapter while hosting. Configure Windows so the laptop does not sleep during a session; screen-off is fine if the system stays awake.
- Place the computer on a hard, ventilated surface and keep vents clear. Watch temperatures and performance during long or heavy sessions.
- Leave disk space for game files, logs, world growth, and backups. Chunk pre-generation can use substantial CPU and storage.
- Prefer Ethernet when available. Wi-Fi quality, router isolation, ISP restrictions, CGNAT, firewalls, and VPN policy can all affect remote access.
- Do not change a router or network you do not own or administer.

## Version and download hygiene

1. Choose an exact game/server version.
2. Check the official requirements for that version, including Java/runtime, operating system, loader, dependencies, ports, and client compatibility.
3. Download from the game publisher or project’s official site. Avoid unknown mirrors and repackaged installers.
4. Check signatures or hashes if the publisher provides them. Scan downloads with Windows Security.
5. Record version numbers and install folders. “Latest” can change; do not assume an old guide is current.
6. Approve an administrator prompt only when the publisher, requested action, and destination match what you intended.

## Official starting points

- [Minecraft Java server download](https://www.minecraft.net/en-us/download/server)
- [Minecraft server setup and EULA help](https://help.minecraft.net/hc/en-us/articles/360058525452)
- [Minecraft EULA](https://www.minecraft.net/en-us/eula)
- [Fabric: installing Java on Windows](https://docs.fabricmc.net/players/installing-java/windows)
- [Palworld dedicated server deployment](https://docs.palworldgame.com/getting-started/deploy-dedicated-server/)
- [Palworld requirements](https://docs.palworldgame.com/getting-started/requirements/)
- [Valve SteamCMD documentation](https://developer.valvesoftware.com/wiki/SteamCMD)

Requirements, downloads, compatibility, prices, and free-tier limits can change. Check the official source again on setup day.
