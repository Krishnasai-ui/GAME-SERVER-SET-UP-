# Maintaining this GitHub repository

This repository is already connected to GitHub. Use the commands below from the local guide folder to review and publish documentation updates.

## Before you edit

1. Open PowerShell in the local `windows-game-server-guide` folder.
2. Check the current branch and working tree:

   ```powershell
   git status --short --branch
   ```

3. Confirm the folder is the guide repository:

   ```powershell
   git rev-parse --show-toplevel
   ```

Do not run Git commands from the parent workspace. It can contain unrelated game worlds, backups, or archives.

## Review and publish an update

After editing the Markdown files:

```powershell
git status --short
git diff --check
git diff
```

Read the changes and confirm they contain only the intended documentation. Never add worlds, saves, server binaries, populated local records, credentials, private addresses, or logs. `.gitignore` helps catch common files, but it does not replace review.

Stage only the files you intentionally changed. For example:

```powershell
git add README.md docs checklists .gitignore
git diff --cached --stat
git diff --cached
```

If the staged diff is correct, commit and push:

```powershell
git commit -m "Improve Windows game server guide"
git push
```

GitHub may open its official sign-in or authorization flow. Complete it yourself; do not put passwords, verification codes, or access tokens in this repository or a Codex chat.

## Keep the public repo clean

- Keep the blank [per-computer status sheet](../checklists/status-sheet.md) as a template; store real values in private local notes or a password manager.
- Use placeholders such as `[SERVER_FOLDER]` and `[GAME_JOIN_ADDRESS]` in examples.
- Recheck official documentation when changing version-sensitive instructions.
- Label observations from one setup as observations; do not present them as guaranteed fixes for every Windows host.
- Do not add a license unless the repository owner has chosen the terms they want to grant.
