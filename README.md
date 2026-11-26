# Windows Game Server Setup Guide

Practical notes for hosting **Minecraft Java Edition** and **Palworld** on a Windows laptop, with MCSManager for server control and private remote administration.

This repository documents the setup; it does not install or run a server. Palworld instructions are a general setup guide and should be considered unverified on a particular host until installed and tested there.

## Start here

1. Read [Planning and prerequisites](docs/prerequisites.md) and check the current requirements for your chosen game versions.
2. Follow the [Minecraft Java](docs/minecraft-java.md) guide, the [Palworld](docs/palworld.md) guide, or both. Keep each server instance in its own folder.
3. Set up [MCSManager](docs/management.md) if you want a web panel to start, stop, and inspect instances.
4. Choose a connection method in [Remote access and joining](docs/remote-access.md). The management panel and the game join address serve different purposes.
5. Use the [start, play, and shutdown checklist](checklists/start-and-shutdown.md) each session. Back up before updates or world changes.
6. If something fails, follow [Troubleshooting](docs/troubleshooting.md) and capture the relevant log before changing settings.

## What is covered

| Need | Guide |
| --- | --- |
| Hardware, Windows, versions, and downloads | [Prerequisites](docs/prerequisites.md) |
| Minecraft Java server, multiple instances, worlds, and backups | [Minecraft Java](docs/minecraft-java.md) |
| Palworld dedicated server | [Palworld](docs/palworld.md) |
| MCSManager and Windows background startup | [Management panel](docs/management.md) |
| Private panel access, game tunnels, joining, and network limits | [Remote access](docs/remote-access.md) |
| Minecraft mods, plugins, compatibility, and Chunky | [Mods and plugins](docs/mods-and-plugins.md) |
| Private access, backups, and keeping data out of Git | [Security and backups](docs/security-and-backups.md) |
| Repeatable setup, session, and host records | [Checklists](checklists/) |

## How Codex fits into this setup

Codex helped inspect the Windows host, organize the setup steps, and turn the findings and troubleshooting into reusable documentation. Use it as a hands-on assistant when you want help with a particular step:

- Ask it to inspect the exact server folder, process, version, configuration, or log before suggesting a fix.
- Have it check current official instructions when versions, requirements, ports, or software behavior may have changed.
- Ask for one change at a time, a backup plan before touching a world, and a verification step after each change.
- Keep sign-in, passwords, verification codes, and Windows administrator approval in your hands. Do not paste secrets into Codex chats or public issues.
- Review proposed file, firewall, network, and startup changes before applying them. A running panel process does not prove that a game server is ready.

The guides are intentionally version-aware rather than pinned to one old release. Codex should verify current compatibility and report what it actually observed; it should not claim that an uninstalled or untested server works.

## How this host is intended to work

- The laptop is powered on only for play sessions; it must stay awake and connected while friends are playing.
- MCSManager can start with Windows so the owner can reach the private panel, while the game servers remain stopped until selected.
- Tailscale is for private owner administration. A game tunnel or another authorized game connection method is configured separately for friends outside the home network.
- Players receive only the game join address and game-specific instructions, never the panel address or login.

These are the intended operating choices for this setup, not a guarantee that a particular tunnel, router, ISP, or computer will support every connection method. See [Remote access and joining](docs/remote-access.md).

## Security and privacy

This is a public documentation repository. Do not commit game worlds, server binaries, logs, populated status sheets, player information, private addresses, passwords, recovery codes, tokens, or tunnel credentials. The [.gitignore](.gitignore) covers common local files but is not a security boundary; review every change before committing. Keep secrets in a password manager and local-only notes.

For recovery steps, see [Security and backups](docs/security-and-backups.md). Always stop a server cleanly before copying its world or save files.

## Contributing and keeping this guide current

Use Markdown as the source of truth. Prefer short steps, explain how to verify each result, and link to official documentation. Mark machine-specific observations as observations, not universal fixes. Recheck version-sensitive links before relying on them. Do not include a real host's private configuration in an example.

Before committing, review `git status` and the staged diff. Only commit the guide files you intend to publish. For the local repository workflow, see [Maintaining this GitHub repository](docs/publishing-to-github.md).
