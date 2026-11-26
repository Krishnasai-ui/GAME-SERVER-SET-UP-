# Remote access and joining

Management access and game access are different:

| Purpose | Who needs it | Typical approach |
| --- | --- | --- |
| Manage the host or panel | Owner/trusted administrators | Local access or a private mesh VPN; keep the panel private |
| Join the game | Players | LAN, authorized router forwarding, or a game-specific tunnel/relay/host |

Do not give players the management panel address or credentials. Give them only the game-specific `[GAME_JOIN_ADDRESS]`, port if required, and version/platform instructions.

## Choose a connection method

- **Same local network:** start the game server, use the host’s LAN address and configured port, and check Windows Firewall on the active private profile.
- **Router forwarding:** only when authorized to administer the router. Reserve/identify the host’s LAN address, allow only the required game port/protocol in Windows Firewall, forward that port on the router, and test from a separate network. Never forward the panel port.
- **No router access or forwarding unavailable:** consider a reputable game tunnel that explicitly supports the game and protocol, or use hosted server rental. Check UDP/TCP support, account setup, free-tier limits, address stability, and current terms. Do not guess or bypass router credentials.
- **Owner needs remote panel access:** use a private mesh VPN connecting trusted owner devices. A private VPN is not automatically a public game endpoint; friends need to be authorized on it if using it for game access.

## Network limits and safety

CGNAT, ISP restrictions, school/work/hotel networks, firewall policy, and blocked protocols can prevent inbound connections. A tunnel cannot bypass every restriction and may not be allowed on managed networks. Test only on networks where you have permission.

Keep Windows Firewall enabled. Allow only the needed game executable/port and protocol. Confirm the tunnel maps the external endpoint to the correct local game port. Java Minecraft commonly uses TCP; Palworld’s default listener is commonly UDP, but verify the installed version/configuration and tunnel support.

The laptop, game process, and tunnel agent must stay powered and connected. Sleep, shutdown, or loss of network stops remote play.

## Test joining

1. Start the server and wait for its ready/listening log.
2. Verify the panel targets the intended server folder and the listener port/protocol.
3. Verify the router forward or tunnel is online and maps to the correct local endpoint.
4. Test with a client on the host or local network.
5. Ask one trusted player on a different network to test. A same-Wi-Fi test does not prove remote reachability.
6. Confirm client edition/platform, version, loader/modpack, whitelist, and password requirements.
7. Record exact error, time, server log, and connection state without sharing credentials or private addresses publicly.

For Minecraft Java, players usually use Multiplayer → Add Server or Direct Connection. For Palworld, follow current platform-specific direct-connect or server-list instructions.

## Official starting points

- [Tailscale for Windows](https://tailscale.com/docs/install/windows/msi)
- [Tailscale Serve and Funnel](https://tailscale.com/docs/features/tailscale-serve)
- [Playit: Minecraft Java server](https://playit.gg/support/how-to-setup-a-mc-server/)
- [Playit: Palworld on Windows](https://playit.gg/support/palworld-server-windows/)
