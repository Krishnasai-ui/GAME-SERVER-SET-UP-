# Publish this guide to GitHub

This folder is prepared as the content of one repository. The parent workspace may contain unrelated Minecraft worlds, backups, and large archives. Do not initialize or push the parent workspace as the guide repository.

## Before publishing

1. Create a GitHub account if needed, then create a new **empty** repository named `windows-game-server-guide`. Do not initialize it online with a README, license, or `.gitignore`; the local folder already contains the README and ignore rules.
2. Install Git for Windows from its official site if `git --version` does not work in PowerShell: [Git for Windows](https://git-scm.com/download/win).
3. Open PowerShell in this `windows-game-server-guide` folder, not its parent. For the original workspace used to prepare these files, the folder is:

   ```text
   C:\Users\insst\OneDrive\Documents\ChatGPT\SERVER SETUP FOR MINECRAFT\windows-game-server-guide
   ```

   If the folder was moved, use its new location instead.

## Initialize and review

Run these commands from the guide folder:

```powershell
git init -b main
git rev-parse --show-toplevel
git add README.md .gitignore docs checklists
git status --short
```

Confirm `git rev-parse --show-toplevel` prints the `windows-game-server-guide` directory. Review every staged file in `git status --short`; only this guide’s Markdown files and `.gitignore` should appear. If anything else appears, do not commit it.

Then create the first commit:

```powershell
git commit -m "Add Windows game server setup guide"
```

## Connect and push

Replace `YOUR_GITHUB_NAME` with the account name and repository you created:

```powershell
git remote add origin https://github.com/YOUR_GITHUB_NAME/windows-game-server-guide.git
git push -u origin main
```

Complete GitHub sign-in in the official browser or credential prompt. Do not paste passwords, verification codes, or access tokens into a chat or this repository.

## Keep it clean

Before later commits, run `git status --short` and review the files. `.gitignore` blocks common world, backup, server binary, log, and active-config files, but ignore rules do not replace checking what is being committed. Never publish private addresses, credentials, player information, worlds, or server backups.
