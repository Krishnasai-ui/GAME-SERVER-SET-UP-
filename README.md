# Windows Game Server Setup Guide

A reusable, beginner-friendly guide for setting up Minecraft Java Edition and Palworld dedicated servers on Windows.

This repository is documentation only. It contains no game server files, worlds, backups, private addresses, account information, passwords, or tokens.

## Start here

1. Read [Planning and prerequisites](docs/prerequisites.md).
2. Follow [Minecraft Java setup](docs/minecraft-java.md) and/or [Palworld setup](docs/palworld.md).
3. Configure [management](docs/management.md) and [remote access](docs/remote-access.md) if needed.
4. Before changing software or mods, read [Mods and plugins](docs/mods-and-plugins.md).
5. Use the [setup checklists](checklists/setup.md) and [start/shutdown checklist](checklists/start-and-shutdown.md).
6. Use [troubleshooting](docs/troubleshooting.md) when something fails.

## Important principles

- Check the current official requirements and exact versions before each installation. Game versions, ports, Java requirements, and provider features change.
- Keep each server instance in its own folder. Never run two servers against the same writable world/save.
- Stop a server cleanly before backing up or changing its world, loader, mods, plugins, or server software.
- Keep management access private. Players need the game join address, never the management panel address.
- A laptop that is asleep, shut down, disconnected, or out of power cannot host a game.
- Use placeholders such as `[SERVER_FOLDER]`; replace them locally. Do not commit secrets or personal network details.

## Guide contents

| Topic | Guide |
| --- | --- |
| Hardware, versions, download hygiene | [Prerequisites](docs/prerequisites.md) |
| Minecraft Java server, worlds, multiple instances | [Minecraft Java](docs/minecraft-java.md) |
| Palworld dedicated server | [Palworld](docs/palworld.md) |
| MCSManager and background startup | [Management panel](docs/management.md) |
| Tailscale, tunnels, router forwarding, joining | [Remote access](docs/remote-access.md) |
| Chunky, Lithium, FerriteCore, loaders | [Mods and plugins](docs/mods-and-plugins.md) |
| Common failures and diagnostics | [Troubleshooting](docs/troubleshooting.md) |
| Reusable operating steps | [Checklists](checklists/setup.md) · [Start and shutdown](checklists/start-and-shutdown.md) |
| Per-computer record | [Status sheet](checklists/status-sheet.md) |

## Safety and privacy

See [Security and backups](docs/security-and-backups.md). Never place passwords, recovery codes, private keys, tunnel credentials, real private panel URLs, or player personal information in a public repository. Keep game worlds and server binaries out of this documentation repository; `.gitignore` includes common exclusions as a precaution.

## Official references

The links in each guide point to official vendor or project documentation where available. Recheck the target page and version-specific release notes when following the guide; a link or feature can change after this text was written.

## Repository maintenance

Use Markdown as the source of truth. Keep instructions generic, replace stale links when official documentation moves, and record observations separately from confirmed causes. Do not add personal machine settings to the shared guide.

To publish this folder as a new GitHub repository, follow [Publishing to GitHub](docs/publishing-to-github.md). Publish **this folder only**; the surrounding workspace may contain unrelated world files and backups.
