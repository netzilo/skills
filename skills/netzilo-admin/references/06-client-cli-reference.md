---
id: '06'
title: Netzilo Client — CLI and Configuration Reference
requires:
- client-device
executable_on:
- netzilo-harness
- human-operator
chars: 27850
sections:
- id: '1'
  title: Global flags (all commands)
  chars: 1580
- id: '2'
  title: Commands
  chars: 14296
- id: '3'
  title: Environment variables beyond flags
  chars: 3231
- id: '4'
  title: Files and state
  chars: 2790
- id: '5'
  title: Desktop app (`netzilo-ui`)
  chars: 3325
---
# Netzilo Client — CLI and Configuration Reference

**Audience:** an AI operator who needs the exact command, flag, environment variable,
file path, or status field for the Netzilo client (`netzilo`, 5.x clients).
Flags not listed here do not exist in this build (in particular there is **no**
`profile`, `lazy-connection`, `block-lan`, `block-inbound`, or `mtu` flag).

Where these run: on the device being diagnosed or deployed. If the machine you work
from has its own Netzilo client, its output describes that machine's enrolment, not the
customer's (`SKILL.md` → "The Netzilo client on your own machine is a tool, not evidence").

Elevation: on Linux/macOS the daemon socket is world-writable, so most commands work
unprivileged; `service`, `ssh`, and a foreground `up -F` with a TUN device require root.
A foreground run as a normal user uses netstack mode (as with `-U`) and needs a writable
`--config`; it is reachable only through its SOCKS5 proxy (`11-connectivity-diagnosis.md`
§8). On Windows run an elevated terminal for `service` and `ssh`. **A Windows `up -F` needs
SYSTEM, not just an elevated shell**: run as an administrator but not as SYSTEM, the
client skips the Windows components that only the service identity may start (the
network filter and session features) and falls back to netstack mode.
`references/40-windows-hosts.md` has the Windows detail.

**Service safety (clients 5.6.645 and later, 2026-12-05).** Stopping keeps the device:
`netzilo service stop`, `netzilo service restart`, `netzilo debug for`, replacing the binary
and restarting, and Ctrl-C on a foreground `up` disconnect only — the WireGuard key, the
configuration and the session stay, and the next start is the same peer. `netzilo down`
disconnects **and signs the user out** (the device stays registered; an SSO device needs
the person to sign in again, a setup-key device reconnects with `up`). Only
`netzilo logout` (alias `deregister`) and `netzilo service uninstall` free the device: the
server deletes the peer and the local key is replaced. A remote session to the device over
Netzilo still ends with any stop. To re-sync prefer `netzilo refresh` (device tool
`mod.refresh`).

**Older clients (before 5.6.645)**: `down`, `service stop`, `service restart`,
`service uninstall`, `debug for` and replacing the binary followed by a restart all ran a
full shutdown that **logged the device out and reset its keys**: a setup-key device then
needed `netzilo up --setup-key <KEY>` again and an SSO device an interactive sign-in by the
person at the device. Plan re-enrolment before any remote stop or restart of such a client.

---

## 1. Global flags (all commands)

Every flag maps to an environment variable `NZ_<FLAG>` (uppercase, `-` → `_`). The earlier
prefixes `NB_` and `WT_` are still read; `NZ_` wins. `NZ_` needs a client built on
2026-11-26 or later; older clients read only `NB_` and `WT_`.

| Flag | Short | Default | Env | Meaning |
|---|---|---|---|---|
| `--config` | `-c` | `/etc/netzilo/config.json` (Win `%PROGRAMDATA%\Netzilo\config.json`) | `NZ_CONFIG` | config file |
| `--daemon-addr` | | `unix:///var/run/netzilo.sock` (Win `tcp://127.0.0.1:40836`) | `NZ_DAEMON_ADDR` | how the CLI reaches the daemon |
| `--management-url` | `-m` | `https://srv.netzilo.com:443` | `NZ_MANAGEMENT_URL` (also `NETZILOSRV`) | management server |
| `--admin-url` | | derived (`srv.`→`go.`; else same host) | `NZ_ADMIN_URL` | dashboard URL used for SSO session flow |
| `--setup-key` | `-k` | | `NZ_SETUP_KEY` | setup key for registration |
| `--setup-key-file` | | | `NZ_SETUP_KEY_FILE` | file containing the key (exclusive with `--setup-key`) |
| `--preshared-key` | | | `NZ_PRESHARED_KEY` | WireGuard PSK; peers must share it to communicate |
| `--hostname` | `-n` | OS hostname | `NZ_HOSTNAME` | peer name |
| `--log-level` | `-l` | `info` | `NZ_LOG_LEVEL` | `panic fatal error warn info debug trace` |
| `--log-file` | | `/var/log/netzilo/client.log` (Win `%PROGRAMDATA%\Netzilo\client.log`) | `NZ_LOG_FILE` | `console` = stdout, `syslog` = syslog |
| `--service` | `-s` | `Netzilo` | `NZ_SERVICE` | OS service name |
| `--anonymize` | `-A` | false | `NZ_ANONYMIZE` | scrub IPs/domains in output |

---

## 2. Commands

### `netzilo up` — register (if needed), log in, connect

| Flag | Default | Meaning |
|---|---|---|
| `--foreground-mode`, `-F` | false | run the engine in this process (no daemon); Ctrl-C disconnects and keeps the identity (5.6.645+; older clients logged out and reset keys, unless `NZ_KEEP_IDENTITY_ON_STOP` was set, which is no longer read) |
| `--userspace-mode`, `-U` | false | userspace TCP/IP stack (netstack); no TUN device, reachable only through the local SOCKS5 proxy (`11-connectivity-diagnosis.md` §8) |
| `--interface-name` | `wt0` (macOS `utun100`) | WireGuard interface; macOS must be `utunN` |
| `--wireguard-port` | `51820` | local WireGuard UDP port |
| `--pat` | | personal access token login (`NZ_PAT`; also `NETZILOPAT` env or stored `pat.dat`) |
| `--device-code` | false | "Sign in with a code entered on any device, for when the browser is not on this machine": prints a page and a code instead of opening a browser here |
| `--allow-server-ssh` | false | allow this peer to run the embedded SSH server (dashboard must also enable it) |
| `--disable-auto-connect` | false | don't connect when the service starts |
| `--dns-resolver-address` | | custom local resolver `ip:port` (e.g. `127.0.0.1:5053`); `""` clears |
| `--dns-router-interval` | `1m` | re-resolve interval for domain routes |
| `--external-ip-map` | | NAT mapping `12.34.56.78/10.0.0.1`, `IP/ifname`, comma list; `""` clears |
| `--extra-iface-blacklist` | | extra interfaces to ignore (defaults: `wt0 wt utun tun0 zt ZeroTier wg ts Tailscale tailscale docker veth br- lo`) |
| `--network-monitor`, `-N` | true on Windows/macOS, false Linux | restart engine on default-route change |
| `--enable-rosenpass` | false | experimental post-quantum PSK rotation |
| `--rosenpass-permissive` | false | also talk to non-Rosenpass peers |
| `--proxy` | | upstream proxy for management/signal/TURN: `http://…`, `socks5://…`, or `auto` |
| `--unified-proxy` | false | (daemon mode forces on) local SOCKS5+HTTP proxy |
| `--mitm` | false | (daemon mode forces on) TLS inspection on the unified proxy |
| `--socks5-port` | `41339` when the CLI reaches the system daemon; otherwise a per-user port derived from the home directory (the same applies to the defaults of `--wireguard-port` and `--web-server-port`) | local SOCKS5 proxy port on `127.0.0.1` (`NB_SOCKS5_LISTENER_PORT` overrides); `netzilo status` does not show it |
| `--web-server-port` | `41336` | local control server port (hooks, browser extension, `/evaluate`); the TLS variant on 41337. There is no `--mcp-gateway-port`: the local MCP gateway of earlier clients is gone |
| `--container-name`, `--parent-pid` | | internal (Windows workspace containers) |

Behaviour: if the daemon is already `Connected` prints `Already connected`. If login is
needed and no key/PAT is given, it starts SSO and prints
`Please do the SSO login in your browser.` with a URL (and a code for the device flow).
With `--device-code` it prints `To sign in, open this page on any device:`, the page,
`and enter the code:` and the code; the person opens the page on any phone or computer,
types the code and signs in, and the command finishes once they have. Use it over SSH, on
a machine whose browser is not the person's, or when the browser sign-in cannot reach
this machine: on a desktop the default browser sign-in returns to a listener on this
machine's `localhost` (`04-identity-and-sso.md` §10), so a sign-in link opened elsewhere
delivers nothing. It needs the server's device-code flow; without one it fails with
`no device authorization flow information available` (`04-identity-and-sso.md` §5.1).
Flags given to `up` are persisted into `config.json` by the daemon and survive a reboot,
but freeing the device (`netzilo logout`/`deregister`, `service uninstall`, and on older
clients any operation under **Service safety** above) rewrites the file with only the
management and admin URLs, so pass them again at the next `up`. Settings that must survive
that go into the service arguments at `service install` (the global flags in §1).

A configuration other than the default keeps its session tokens in
`<config-basename>.token.dat` beside it, so several `--config` instances on one machine do
not share a sign-in.

**`this device is registered to another user`**: the server refuses a sign-in by a user
other than the one who owns the peer (`FailedPrecondition`, message
`this device is registered to another user; deregister it to sign in as a different user`;
older servers answered `invalid user` / `can't login with this credentials`). A foreground
`up` prints `this device is registered to another user: run "netzilo deregister --config
<path>" to sign in as a different user` and stops retrying. A JWT or PAT sign-in through the
service starts over by itself: the client makes a new WireGuard key and registers a new
peer for the user signing in (log: `this device is registered to another user: it starts
over (a new key) for the user signing in`); the other user's peer stays on the server
untouched until an admin removes it.

### `netzilo login` — authenticate without connecting
Same auth options as `up` (`--setup-key`, `--pat`, `--management-url`, `--device-code`). With
`--log-file console` it runs without the daemon and writes the config directly.

### `netzilo down` — disconnect and sign out (the device stays registered)
"Disconnects and signs the user out, as the tray's Disconnect does. The device stays
registered: the next "netzilo up" is the same device." Tears down the tunnel, restores
DNS/routes/firewall, calls management `Logout` (the peer's login is marked expired when
login expiration is on, and the access token is revoked) and deletes `token.dat`. The
WireGuard key and `config.json` are kept. It works when the client is not up and offline
(the CLI waits 7 s for the daemon; the daemon gives the server call 15 s). On clients before 5.6.645 `down` also **reset the
WireGuard keys** and the next `up` registered a new peer.

### `netzilo logout` (alias `deregister`) — free the device for anyone to sign in
"Log out and free this device so anyone can sign in on it" (clients 5.6.645 and later).
It signs out like `down`, then the server **deletes the peer** and the client resets its
configuration (management and admin URLs kept, new key); it also forgets the desktop app's
saved workplaces for the user running it, and opens or prints the logout URL. Output:

- `Logged out. This device was deregistered: the next sign-in registers it for whoever
  signs in.` — the server deleted the peer (event `user.peer.delete`).
- `Logged out. This device was reset, but its Netzilo server did not deregister it (not
  reached, or an older server): an administrator may remove the old device there.` — it
  works offline; the old peer stays until an admin deletes it (`24` §2).

Only the peer's **owner** can free it: the server deletes a user's peer only for a valid
token of that same user (a JWT, or an unscoped, unexpired PAT of that account; the stored
PAT from `deploy-user` is used when no browser session exists); a setup-key peer (no user)
can be freed by its own device. Otherwise nothing changes on the peer and management logs
`peer <id> not deregistered: the request carries no valid token of its user`. A peer
already gone counts as deregistered. `--config <file>` frees that configuration's
foreground client instead (stop it first; without the file: `no configuration at <path>:
nothing to deregister`). Timeout 30 s.

### `netzilo status`

| Flag | Meaning |
|---|---|
| `--detail`, `-d` | per-peer details |
| `--json` / `--yaml` | machine-readable |
| `--ipv4` | print only this peer's Netzilo IPv4 |
| `--filter-by-ips a,b` | only those peers (implies detail) |
| `--filter-by-names peer-a,peer-b.netzilo.network` | prefix match on FQDN |
| `--filter-by-status connected\|disconnected` | |
| `-A` | anonymize |

Summary fields: `OS`, `Daemon version`, `CLI version`, `Management: Connected|Disconnected, reason: …`,
`Signal: …`, `Relays: n/m Available`, `Nameservers: n/m Available`, `FQDN`,
`Netzilo IP`, `Interface type: Kernel|Userspace|N/A`, `Quantum resistance`, `Routes`,
`Peers count: n/m Connected`. `Interface type` is `Kernel` only when the Linux kernel
WireGuard module is in use; it is always `Userspace` on macOS and Windows and does not
indicate netstack mode, which `netzilo status` does not report. Detail per peer: `Status`, `Connection type: P2P|Relayed`,
`Direct`, `ICE candidate (Local/Remote)` (`host`, `srflx`, `relay`, `prflx`),
`ICE candidate endpoints`, `Last connection update`, `Last WireGuard handshake`,
`Transfer status (received/sent)`, `Quantum resistance`, `Routes`, `Latency`.

If the daemon is not logged in the output is `Daemon status: NeedsLogin` (or
`LoginFailed`) with instructions to run `netzilo up` or `netzilo up --management-url … --setup-key …`.

JSON keys: `management{url,connected,error}`, `signal{…}`, `relays{total,available,details[]}`,
`dnsServers[]`, `netziloIp`, `publicKey`, `fqdn`, `usesKernelInterface`, `routes`,
`peers{total,connected,details[{fqdn,netziloIp,publicKey,status,connectionType,direct,
iceCandidateType,iceCandidateEndpoint,lastWireguardHandshake,transferReceived,transferSent,latency,routes}]}`.

### `netzilo refresh` — force a network-map sync (bypasses the 30 s interval)
Error `failed to refresh: client is not connected` when the engine is down. Sends the
current posture signals and applies the returned network map; it does not rebuild
existing tunnels and never logs the device out. Device tool: `mod.refresh`.

### `netzilo routes` — client-side route selection
- `netzilo routes list` (`ls`) → `ID`, `Network` or `Domains` + `Resolved IPs`, `Status: Selected|Not Selected`
- `netzilo routes select <id…>|all [-a|--append]` — selecting deselects the others unless `-a`
- `netzilo routes deselect <id…>|all`
The CLI is the only place to choose routes: the desktop app has no routes menu.

### `netzilo ssh [user@]host [-p 44338]` — SSH to a peer over the tunnel
Requires root/Administrator. Default user `root`. Target must have SSH enabled both
locally (`--allow-server-ssh`) and in the dashboard (peer → SSH Access). Auth is by the
peers' Netzilo keys; the target OS user must exist. Server listens on the peer's Netzilo
IP, TCP 44338. Interactive shell only (no scp/port-forward).

### `netzilo service install|uninstall|start|stop|restart|run`
`install` registers the OS service (Linux systemd `Netzilo.service`, macOS launchd
`Netzilo`, Windows SCM `Netzilo`), adds the Windows firewall rule `Netzilo Client`, and
generates/trusts the `Netzilo Edge CA`. Any global flag passed to `install` is baked into
the service arguments (e.g. `--log-level debug`, `--config`, `--management-url`,
`--log-file`). `stop` (and therefore `restart`, and an OS-initiated service stop) only
disconnects on clients 5.6.645 and later: identity and session stay (older clients ran
the full logout; see **Service safety** above). `uninstall` **frees the device** like
`netzilo logout` (the server deletes the peer; with the daemon down it frees the
configuration file directly), forgets the saved workplaces, and removes the macOS system
extension, stale DNS state, force-installed browser extensions, and the
`NODE_EXTRA_CA_CERTS` environment entry (the CA itself stays trusted).

### `netzilo debug`
- `netzilo debug bundle [-A]` → zip path (e.g. `/tmp/netzilo-debug-*/netzilo.debug.*.zip`,
  Windows `%PROGRAMDATA%\Netzilo\netzilo.debug.*.zip`). Contains **every file in the log
  directory** plus `status.txt`. On Windows the log directory is also the config
  directory, so the bundle includes `config.json`, `token.dat`, and CA files — review
  before sharing. The client log files in it are encrypted (clients 5.8.806 and later),
  readable by Netzilo support only. `-A` anonymizes. Fails with
  `log file is set to console, cannot create debug bundle` if the service logs to console.
- `netzilo debug log level <panic|fatal|error|warn|info|debug|trace>` — runtime only;
  reverts at daemon restart.
- `netzilo debug for <duration>` (e.g. `5m`) — down → trace → up → wait → down → bundle,
  then restores the previous log level. On clients 5.6.645 and later its down steps only
  disconnect (the device stays signed in); on older clients they were real logouts and
  the device ended signed out — there, raise the level with `netzilo debug log level`
  (`mod.loglevel`) and bundle instead.
Tray: **Support → Collect Data** / **Open Logs Folder**.

### `netzilo hook` — coding-agent hooks (Claude Code, Codex, Gemini CLI, OpenClaw)
`netzilo hook install|uninstall|verify --framework=claude-code|codex|gemini|openclaw [--url http://localhost:41336/evaluate]`.

What `install` registers per framework: `claude-code` (alias `claude`) — `PreToolUse`,
`PostToolUse`, `PostToolUseFailure`, `UserPromptSubmit`, `SessionStart`, `SessionEnd`;
`codex` — `PreToolUse`, `PermissionRequest`, `PostToolUse`, `UserPromptSubmit`,
`SessionStart`; `gemini` — `BeforeTool`, `AfterTool`, `BeforeModel`, `AfterModel`,
`SessionStart`, `SessionEnd`; `openclaw` — an in-process plugin (installed with
`openclaw plugins install`, configured with `openclaw config set
plugins.entries.netzilo.config.<key>`) whose keys are `endpoint`, `timeout_ms`
(200), `timeout_policy` (`allow` | `block`) and the circuit breaker. Hook state lives in
`NETZILO_HOOK_STATE_DIR` (default `$TMPDIR/netzilo-hook`). Config locations, what
`verify` prints and how a block looks to each agent: `10-ai-security-aidr.md` §4.

### `netzilo deploy-user` — provision a user + PAT and store it locally
Flags: `--fullname`, `--email`, `--groups a,b`, `--password`, `--tokenname`,
`--tokenexp` (1–365 days), `--servicetoken` (admin/service PAT, required for creation),
`--usertoken` (store an existing PAT instead), `--apiurl` (default = management URL),
`--accountid`, `--use-current-user`, `--config-file <json>` (`${VAR}` expansion),
`--debug`. Stores the PAT encrypted in `pat.dat`; `netzilo up` then logs in with it.

### `netzilo version` — prints the version, e.g. `5.1.571`.

### Hidden / platform-specific
`netzilo record` (Windows session recording; started from the tray), `netzilo webproxy`
(internal). Anything else printed by `--help` that is not listed here is internal.

---

## 3. Environment variables beyond flags

| Variable | Effect |
|---|---|
| `NETZILOSRV` | management URL override (CLI and desktop app; the desktop app's **Default Workplace**, `47-agentic-access-workplace.md` §9.2) |
| `NETZILOPAT` | PAT used for login when no setup key is given |
| `NB_FORCE_WS=1` | gRPC over WebSocket to management/signal (when HTTP/2 is blocked by a proxy) |
| `NB_WG_KERNEL_DISABLED=true` | force userspace WireGuard on Linux |
| `NZ_USE_NETSTACK_MODE=true` | netstack mode (no TUN; `NB_USE_NETSTACK_MODE` is still read); `NB_SOCKS5_LISTENER_PORT` sets the SOCKS5 port |
| `NB_USE_LEGACY_ROUTING=true` | Linux legacy routing (suggested when `rp_filter` sysctl fails on exit-node setups) |
| `NB_DISABLE_CUSTOM_ROUTING=true` | do not install routes; the client then logs `doesn't support default routes … skipping this prefix` for any `/7`-or-wider prefix and exit nodes stop working (`07-client-troubleshooting.md` §7) |
| `NB_DISABLE_ROUTE_CACHE=true` | Windows route cache off |
| `NB_ENABLE_LOCAL_FORWARDING=true` | userspace-filter local forwarding |
| `NZ_SKIP_NFTABLES_CHECK=true` | use iptables instead of nftables |
| `NB_LOG_FORMAT=json` | JSON logs |
| `NB_WG_DEBUG=true` | WireGuard-go debug logging |
| `NB_CONN_RETRY_INTERVAL_TIME` (2m), `NB_CONN_MAX_RETRY_INTERVAL_TIME` (10m), `NB_CONN_MAX_RETRY_TIME_TIME` (14d), `NB_CONN_RETRY_MULTIPLIER` (1.7) | the daemon's outer loop that restarts the engine after it exits (Go durations, e.g. `30s`, `5m`, `48h`). It is **not** the management/signal reconnect: while the engine runs, a lost management or signal connection is retried on its own backoff for up to 3 months and needs no tuning and no restart |
| `GRPC_GO_LOG_VERBOSITY_LEVEL=99 GRPC_GO_LOG_SEVERITY_LEVEL=info` | gRPC logging |
| `NETZILO_HOOK_URL`, `NETZILO_HOOK_TIMEOUT_MS` (5000), `NETZILO_HOOK_POLICY` (`allow` \| `block`), `NETZILO_HOOK_SKIP`, `NETZILO_HOOK_STATE_DIR` (default `$TMPDIR/netzilo-hook`) | agent hook behaviour (see `10-ai-security-aidr.md` §4) |

There is no environment variable for ICE / NAT-traversal detail: the connection library's
lines are part of the client log at `debug` (tagged `[pion: …]`), so use
`netzilo debug log level debug` (device tool `mod.loglevel`) at runtime; no restart is
needed.

**Where service environment variables live.** Variables in the shell that runs
`netzilo up` reach a foreground client only; the daemon reads its own service environment,
and every change to it takes effect at the next service start (which on clients before
5.6.645 logs the device out, **Service safety**). Linux: a systemd drop-in, `sudo systemctl edit Netzilo` →
`[Service]` / `Environment=NB_FORCE_WS=1`. macOS: an `EnvironmentVariables` dictionary in
`/Library/LaunchDaemons/Netzilo.plist`. Windows: the service's `Environment` value at
`HKLM\SYSTEM\CurrentControlSet\Services\Netzilo\Environment`, type `REG_MULTI_SZ`, one
`NAME=value` per line, for example
`reg add HKLM\SYSTEM\CurrentControlSet\Services\Netzilo /v Environment /t REG_MULTI_SZ /d "NB_FORCE_WS=1" /f`
from an elevated prompt; machine-wide user variables set through System Properties do not
reach the SYSTEM service until a reboot. Windows detail: `references/40-windows-hosts.md`.

---

## 4. Files and state

| Item | Linux | macOS | Windows |
|---|---|---|---|
| Config | `/etc/netzilo/config.json` | same | `%PROGRAMDATA%\Netzilo\config.json` |
| Log | `/var/log/netzilo/client.log` | same | `%PROGRAMDATA%\Netzilo\client.log`; panics in `service.log`. Encrypted by clients 5.8.806 and later: read with `diag.logs` / `diag.grep` |
| SSO tokens | `/etc/netzilo/token.dat` (deleted on `down`, `logout`); another `--config`: `<config-basename>.token.dat` beside it | same | `%PROGRAMDATA%\Netzilo\token.dat` |
| PAT store | `~/.config/netzilo/pat.dat` (or `$XDG_CONFIG_HOME`) | `~/Library/Application Support/Netzilo/pat.dat` | `%PROGRAMDATA%\Netzilo\pat.dat` |
| TLS-inspection CA | `/etc/netzilo/netzilo-ca.pem`, `netzilo-ca-key.pem` | same | `%PROGRAMDATA%\Netzilo\netzilo-ca.pem` |
| Skip-domain config | — | — | `%PROGRAMDATA%\Netzilo\container.json` (fetched from `pkg.netzilo.com/download/configs/container.json`) |
| Daemon socket | `/var/run/netzilo.sock` | same | `tcp://127.0.0.1:40836` |
| Binary | `/usr/bin/netzilo` (installer) | `/Applications/Netzilo.app/Contents/MacOS/netzilo` | `%PROGRAMDATA%\Netzilo Client\netzilo.exe` (install dir; `wintun.dll` sits beside it) |
| Service | `Netzilo.service` | launchd `Netzilo` | SCM `Netzilo` |

Two Windows folders are easy to confuse: `%PROGRAMDATA%\Netzilo Client\` is the **install**
directory (binaries; the installer adds it to `PATH`), `%PROGRAMDATA%\Netzilo\` is the
**state** directory (config, tokens, logs, CA). A **non-administrator (per-user) install**
has no service and no TUN device: a per-user client runs in netstack mode as the signed-in
user, with config `%PROGRAMDATA%\netzilo\usservice<N>.json` and log
`%PROGRAMDATA%\netzilo\usservice<N>.log` (one `<N>` per user), and listens for the CLI on
`tcp://127.0.0.1:<port>` where the port — like its SOCKS5 and WireGuard ports — is derived
from the user's home directory rather than being `40836` / `41339` / `51820`. The CLI of
the same user finds it without flags; `diag.config` shows the paths in use.
`references/40-windows-hosts.md` has the Windows detail.

`config.json` keys: `PrivateKey`, `PreSharedKey`, `ManagementURL`, `AdminURL`,
`WgIface`, `WgPort`, `UseNetstack`, `Sock5Port`, `WebServPort`,
`NetworkMonitor`, `IFaceBlackList`, `DisableIPv6Discovery`, `RosenpassEnabled`,
`RosenpassPermissive`, `ServerSSHAllowed`, `SSHKey`, `AuthFlowType` (`session|pkce|device`),
`NATExternalIPs`, `CustomDNSAddress`, `DisableAutoConnect`, `DNSRouteInterval`,
`ClientCertPath`/`ClientCertKeyPath` (mTLS to management), `UnifiedProxyEnabled`,
`MITMEnabled`, `ICEProxyURL`. Editing the file requires `sudo netzilo service restart`;
prefer passing flags to `netzilo up`, which persists them.

Log rotation is built in (5 MB, 10 files, 30 days, gzip).

---

## 5. Desktop app (`netzilo-ui`)

The Netzilo desktop app (macOS, Windows, Linux) is a tray icon plus a window that shows
the Workplace, the same page as the dashboard's `/workplace`
(`47-agentic-access-workplace.md` §9). It talks to the client service like the CLI does.

- **Window:** 900 × 850 (also the minimum size). The app starts with its window open;
  closing the window keeps the app in the tray. Starting the app again, or tray →
  **Open...**, shows the window. On macOS the app has a Dock icon while the window is
  open, and clicking the Dock icon reopens the window. Signed out, the window shows the
  workplace picker (`47` §9.2); signed in, the Workplace, signed in with the client's own
  sign-in.
- **Start at sign-in (Windows):** the autostart starts the app in the tray only, with
  `--minimized` (the per-user install's autostart: `--nonadmin=true --minimized`).
- **Tray menu** (a click on the icon), in order: the status line (**Connected** /
  **Disconnected**, not clickable), **Open...**, **Connect**, **Disconnect**, **Refresh**,
  **Log out**, **Record Session** (Windows), **Workspaces → Terminate All / Reset Contents**
  (Windows), **Support → Collect Data / Open Logs Folder**, **Version → GUI: <v> /
  Service: <v> / Download latest version** (the last only when an update exists),
  **Quit**. **Connect** is enabled only while disconnected and signs in in the browser
  when the client needs it; **Disconnect** and **Refresh** only while connected. Tooltip
  "Netzilo (Connected)" / "Netzilo (Disconnected)". **Disconnect** signs the user out and
  keeps the device registered (as `netzilo down`); **Log out** frees the device (as
  `netzilo logout`): the server deletes the peer, the saved workplaces are forgotten and
  the window returns to the workplace picker, its page storage cleared. A new **Connect**
  while a browser sign-in is still pending replaces it (the service logs
  `a new login replaces the pending one`). A sign-in started from the app's main screen
  keeps the browser on its result page; from the tray or the CLI it opens the Workplace.

The tray of earlier versions also had **Admin Panel**, **Network Routes** and **Advanced
→ Allow SSH / Connect on Startup / Enable Quantum-Resistance / Server Settings** with a
settings window. They are gone; use:

| Earlier tray item | Now |
|---|---|
| Admin Panel | **Dashboard** in the Workplace menu (owners and admins) |
| Network Routes | `netzilo routes list` / `select` / `deselect` (§2) |
| Allow SSH | `netzilo up --allow-server-ssh` |
| Connect on Startup | on by default; `netzilo up --disable-auto-connect` turns it off |
| Enable Quantum-Resistance | `netzilo up --enable-rosenpass` (and `--rosenpass-permissive`) |
| Server Settings (Management URL, Admin URL, Pre-shared Key, Interface Name, Interface Port, Config File, Log File) | the global flags `--management-url`, `--admin-url`, `--preshared-key`, `--config`, `--log-file` (§1); `--interface-name`, `--wireguard-port` on `netzilo up`; another server is also the picker's **Add Workplace** (`47` §9.2) |

Session expiry: the app shows "Netzilo Session Expired — You need to re-authenticate…";
on headless Unix hosts `wall` broadcasts "Netzilo connection session expired". Status
then shows `NeedsLogin`; run `netzilo up`, or **Connect** in the desktop app.
