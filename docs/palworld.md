# Palworld dedicated server

## Install route

Pocketpair documents Windows installation through Steam or SteamCMD. Steam may be simpler for a first-time Windows setup; SteamCMD is command-line oriented. Follow the current official instructions because app IDs, requirements, and commands can change.

- [Pocketpair: deploy a dedicated server](https://docs.palworldgame.com/getting-started/deploy-dedicated-server/)
- [Pocketpair: server requirements](https://docs.palworldgame.com/getting-started/requirements/)
- [Valve: SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD)

Before creating another instance, inspect the management panel’s list and verify each working directory contains the actual server executable and data. An instance name alone does not prove the server is installed or ready.

## Check requirements and compatibility

Read the current official requirements for the exact game version. CPU, memory, storage, operating system, ports, supported platforms, and cross-play can change. Do not treat an old tutorial’s numbers or startup flags as guaranteed current requirements.

Confirm host and player game versions/platforms are compatible. Check current cross-play instructions for the exact release.

## First launch and configuration

1. Install into a dedicated `[SERVER_FOLDER]` and verify the expected executable exists.
2. Record the installed version from Steam/SteamCMD or the startup log.
3. Start once and wait for the ready/listening state. Confirm the process is running and note the configured listener port/protocol.
4. Use the official sample configuration for the installed version. On Windows, verify the active configuration path from the current guide; the current documentation describes `Pal\Saved\Config\WindowsServer` for active settings.
5. Keep a copy of the original configuration before editing. Treat admin and server passwords as secrets.
6. Verify the intended direct-connect, server-list, or platform-specific joining method before inviting players.

An MCSManager instance can exist even when game server files are missing. Verify the working directory, executable, successful startup log, save/config folders, and a clean stop before calling it ready.

## Start, stop, and back up

- Start using the documented Steam/SteamCMD method or the configured panel instance. A launcher window alone does not prove the dedicated server is ready.
- Stop through the panel’s graceful Stop action or documented server method. Wait for the process to exit and confirm the save time updates. Avoid force-ending except as a last resort.
- Back up the saved-data directory and active configuration with the server stopped. Built-in periodic backups do not replace a separate backup copy.
- Test a restore in a separate folder when practical. Preserve the existing save before replacing anything and match the game version.

## Official references

- [Dedicated server deployment](https://docs.palworldgame.com/getting-started/deploy-dedicated-server/)
- [Dedicated server requirements](https://docs.palworldgame.com/getting-started/requirements/)
- [Server configuration](https://docs.palworldgame.com/settings-and-operation/configuration/)
- [Server arguments](https://docs.palworldgame.com/settings-and-operation/arguments/)
- [SteamCMD documentation](https://developer.valvesoftware.com/wiki/SteamCMD)
