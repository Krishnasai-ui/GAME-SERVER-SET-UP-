# Troubleshooting

Use this order: confirm the host and process are running, read the complete relevant log, verify paths and versions, then change one thing and retest. “Possible causes” below are diagnostic possibilities unless a specific machine’s evidence confirms them.

| Symptom | Possible causes | Check | Safe next step |
| --- | --- | --- | --- |
| Panel unavailable or HTTP 502 | Panel/daemon stopped, proxy target wrong, port conflict, private VPN path offline | Check service/process state, panel and daemon logs, local panel URL, configured target, private VPN status | Start supported services or correct only the verified target; keep the panel private |
| Services fail after reboot | Startup trigger disabled, wrong account/path, dependency not ready, service failure | Inspect Task Scheduler/Services history, action, arguments, working directory, Windows logs, process state | Use the vendor-supported Windows method; test sign-in; keep game auto-start off if manual control is wanted |
| Browser opens unexpectedly | Startup action or batch file launches a URL | Inspect startup items, scheduled actions, shortcut target, and batch files | Adjust only the confirmed browser-launch action; verify panel works and games remain stopped |
| VPN or tunnel offline | Host asleep/offline, agent stopped/signed out, provider issue, network policy or protocol block | Check power/network, agent state/log, provider status, account/device authorization, current network restrictions | Restore with official steps and verify endpoint mapping; do not expose the panel as a workaround |
| Friends cannot join | Wrong address/port/protocol, server not ready, firewall, NAT/CGNAT, version mismatch, tunnel mapping | Test locally, inspect listener log, verify protocol/mapping, compare client version, test outside network | Fix only the identified endpoint or network path; do not share panel credentials/address |
| Minecraft fails to start | Wrong Java/JAR, EULA, loader/dependency, bad path, datapack/world metadata issue | Read latest log/crash report and first fatal exception; run `java -version`; verify JAR, loader, world folder and config | Use compatible software/runtime; test a copy or restore verified backup; do not delete the world |
| Version/mod incompatibility | Game, loader, API, mod/plugin, or client versions mismatch | Compare release metadata and inspect `requires`, loader, side, and dependency errors | Stop, back up, change one component, and roll back from known-good files if it fails |
| Backup/restore fails | Live copy, wrong folder, incomplete copy, disk full, permissions, mismatched version | Check stopped state, timestamps, sizes/file counts, destination, free disk, test restore separately | Preserve source and backup; create another copy to separate storage; test restore in a new folder |

The causes in the table are diagnostic possibilities, not claims about a particular computer or guaranteed fixes. For world or datapack errors, preserve the world and inspect the first relevant exception, world metadata, datapacks, and version compatibility before making changes. Never assume a world is disposable because startup failed.

## Capture useful diagnostics

Record the time, exact error text, game/server version, loader/mod list, relevant log excerpt, process state, and tunnel state. Remove player personal data and redact passwords, tokens, private IPs, and private panel addresses before sharing diagnostics.
