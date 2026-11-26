# Security and backups

## Protect management access

- Keep the management panel private or local-only. Do not make its port public or tunnel it as a game endpoint.
- Use a unique, strong panel administrator password and restrict access to trusted devices/users.
- Keep game join details separate from panel details. Friends generally need the game address and required game credentials, never the panel login.
- Do not share passwords, one-time codes, recovery codes, private keys, tunnel credentials, or full private panel URLs in a public repository, screenshot, or chat.
- Keep Windows Firewall enabled and allow only required game processes/ports. Do not disable it as a troubleshooting shortcut.
- Do not change router settings unless authorized by its owner.

## Back up before changes

1. Tell players the server will stop.
2. Use the game’s graceful save/stop process.
3. Confirm the server process is fully stopped.
4. Copy the complete world/save folder and relevant configuration to dated storage separate from the active server folder.
5. Verify the copy exists and is non-empty; periodically test a restore in a separate folder.
6. Keep more than one good copy for valuable worlds. A backup on the same failing disk is not sufficient.

Do not overwrite the only known-good backup. Move the current world aside before restoring. Match game version, loader, mods, and configuration where required.

## Keep secrets and game data out of Git

This repository is intended for documentation. Do not add worlds, server binaries, logs, active configuration files, credentials, player data, or screenshots containing private details. `.gitignore` blocks common examples, but it is not a security boundary: inspect the files selected for every commit.
