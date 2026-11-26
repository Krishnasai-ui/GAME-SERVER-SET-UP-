# Web management with MCSManager

MCSManager can provide a web interface for managing server processes. Its Windows release and service behavior may differ by version; use the current MCSManager documentation for the exact build.

- [MCSManager documentation](https://docs.mcsmanager.com/)
- [Microsoft Task Scheduler overview](https://learn.microsoft.com/en-us/windows/win32/TaskSchd/about-the-task-scheduler)

## Install and configure

1. Download the Windows release from the official MCSManager documentation or linked project release.
2. Install the panel and daemon according to current Windows instructions. Keep their folders separate from Minecraft and Palworld server folders.
3. Create instances with the correct working directory, executable, arguments, and environment. Verify each field before starting.
4. Set a unique panel administrator credential. Do not reuse game passwords.
5. Keep the panel bound to localhost or a private VPN interface when possible. Do not expose its management port to the public internet or create a game tunnel for the panel.
6. Record the private panel address locally as `[PRIVATE_PANEL_ADDRESS]`; do not publish it in a public guide.

## Start and stop individual servers

- Before Start, verify the selected instance name, folder, world/save, and current state.
- Wait for the game’s own ready message. A panel showing a process as Running does not necessarily mean the game completed startup.
- Use the graceful Stop action and wait for the process to exit before backing up or editing files.
- Keep game auto-start and auto-restart disabled if manual game control is desired.

Starting the management service at sign-in does not require starting the game instances.

## Background startup without a browser popping open

Use the supported Windows service or startup method for the installed MCSManager version. Do not assume Linux service instructions apply to Windows.

If using Task Scheduler or a startup shortcut, inspect its command, arguments, working directory, and any batch file. The panel service and a browser-launch command may be separate actions. Adjust only the identified browser-launch action; verify the panel still works and all game instances remain stopped. Avoid killing a console process just to hide its window.

Test startup safely at sign-in or reboot: confirm the management services are running, the private panel responds, no browser opens unexpectedly, and game instances remain stopped. Maintain a documented way to stop or recover the services.

## Private access

Use a private network path such as a mesh VPN for owner administration. Restrict panel access to trusted devices and users. Do not enable a public relay/Funnel for the management panel. Remote game access for friends is a separate setup; see [Remote access](remote-access.md).
