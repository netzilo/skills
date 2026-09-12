---
id: '13'
title: Reading Netzilo Logs — Client and Management
requires:
- server-shell
- client-device
executable_on:
- netzilo-harness
- human-operator
chars: 79005
sections:
- id: '1'
  title: Method
  chars: 806
- id: '2'
  title: Line anatomy (same on client and management)
  chars: 1957
- id: '3'
  title: Profile a log in one minute
  chars: 1811
- id: '4'
  title: The client log
  chars: 43801
- id: '5'
  title: The management log
  chars: 24898
- id: '6'
  title: Correlating client and server
  chars: 1548
- id: '7'
  title: Worked readings (from real logs, identifiers replaced)
  chars: 2614
- id: '8'
  title: When the log does not explain it
  chars: 371
---
# Reading Netzilo Logs — Client and Management

> **Getting the lines.** From the dashboard assistant and the harness, the client log of a
> connected peer is read directly with `diag.logs` (tail) and `diag.grep` (regex search on
> the device, most recent matches first, with `context` lines, across rotated `.gz` logs
> with `all_files: true`). Search on the device and read excerpts; never pull a whole log.
> Tool cards: `references/37-device-tool-reference.md` §9; the "it was working
> yesterday" playbook: `references/38-device-diagnosis-method.md` §4.6.

**Use this when you are handed a log and asked "what went wrong?"** — the reverse of the
troubleshooting runbooks, which start from a symptom. Everything here is observable
output: the strings the software writes into the customer's own log files, the order
they appear in on a healthy system, and what each family means. The examples are taken
from real client and management logs with identifiers replaced by placeholders.

Companion files: `07-client-troubleshooting.md` §9 (error string → fix),
`03-server-troubleshooting.md` §2/§4a (server strings → fix),
`12-escalation-package.md` (collecting logs for code-level analysis).

---

## 1. Method

1. **Profile before reading.** A client log is dominated by a handful of repeating lines;
   40,000 lines usually collapse to 30 templates. Count first, read second (§3).
2. **Find the last healthy state, then the first thing that broke after it.** Healthy
   states are recognisable sequences (§4.3, §5.2); the first deviation is the lead. When
   the server refused the device (an `rpc error: code = … desc = <reason>` on a login or
   on the live session), go straight to the reason table in §4.8.
3. **Separate noise from signal.** Several loud `WARN`/`ERRO` families are benign or
   cosmetic (§4.6, §5.4). Ruling them out first prevents chasing the wrong line.
4. **Then correlate** across client and server on the WireGuard public key and on
   timestamps converted to UTC (§6).

---

## 2. Line anatomy (same on client and management)

```
2026-09-12T07:42:51-04:00 INFO <source>: gRPC Management connection established - State: READY
2026-09-12T06:37:52Z INFO [accountID: <account-id>, context: GRPC, peerID: <key>] <source>: peer <key> authenticated via client session flow (dashboard)
```

| Field | Meaning | Pitfalls |
|---|---|---|
| Timestamp | RFC 3339 in the **host's local time with its UTC offset**. Containers usually run in UTC and print `Z`. | The offset can **change within one file** when a laptop moves time zones (observed: `+03:00` then `-04:00`). Convert everything to UTC before comparing client and server. Event payloads shown in the dashboard are UTC. |
| Level | `PANC` `FATL` `ERRO` `WARN` `INFO` `DEBG` `TRAC` | `ERRO` is not always an incident (§4.6). |
| `[key: value, …]` | present on management lines that belong to a request: `context` (`GRPC`, `HTTP`, `SYSTEM`), `requestID`, `accountID`, `peerID` (= the peer's WireGuard public key), `userID`. Some client lines carry `[upstream: …, error: …]`, `[nameservers: …]` or `[key: …]`. | Not every line has it; lines without a bracket cannot be attributed to a request. `requestID` exists only server-side. **The order of the fields inside the bracket is not fixed** and changes from line to line: never grep for a fixed sequence such as `context: GRPC, requestID`; grep for one field at a time (`peerID: <key-prefix>`). |
| `<source>` | a source-location prefix (file and line) the software prints on every line | useful only for the vendor; ignore it when reading and strip it before grouping (§3) |
| Message | free text; identifiers inside are often **truncated** (8- or 20-character key prefixes) | match keys by prefix, take full values from `netzilo status -d` |

macOS system-extension logs (`netzilofilter.log`, `netzilosecurity.log`) use a different
layout: `[YYYY-MM-DD HH:MM:SS.mmm] [LEVEL] Component: message`, local time **without** an
offset.

---

## 3. Profile a log in one minute

Works on server logs (`docker compose logs management`, a `kubectl logs` capture) and on
client log text you read with `diag.logs` or `diag.grep` and saved to a file. A client's
`client.log` file itself is encrypted (§4.1).
The sanitiser collapses IPs, keys, UUIDs and numbers so identical events group together
and nothing sensitive ends up in your notes.

```bash
F=mgmt.log     # docker compose logs --no-color --since 24h management > mgmt.log
SAN='s/^[0-9T:.+Z-]+ //; s/\[[^]]*\] //; s/[A-Za-z0-9_\/.-]+\.go:[0-9]+: /<source>: /; s/[0-9]{1,3}(\.[0-9]{1,3}){3}(:[0-9]+)?/<ip>/g; s/[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}/<uuid>/g; s/[A-Za-z0-9+\/=_-]{40,}/<key>/g; s/(^|[^a-z0-9])[a-z0-9]{20}([^a-z0-9]|$)/\1<id>\2/g; s/[^ ]+@[^ ]+/<email>/g; s/[0-9]+/N/g'

# span and volume
wc -l "$F"; head -1 "$F" | cut -c1-60; tail -1 "$F" | cut -c1-60
# level mix
grep -oE '^[0-9T:.+Z-]+ (TRAC|DEBG|INFO|WARN|ERRO|FATL|PANC)' "$F" | awk '{print $2}' | sort | uniq -c | sort -rn
# what the log is mostly saying
cut -c1-400 "$F" | sed -E "$SAN" | sort | uniq -c | sort -rn | head -40
# only the problems
grep -E '^[0-9T:.+Z-]+ (WARN|ERRO|FATL|PANC)' "$F" | cut -c1-400 | sed -E "$SAN" | sort | uniq -c | sort -rn | head -30
# a window around an anchor (first occurrence), noise filtered
NOISE='ingest queue full|enrichment slots|MITM BYPASS pipe closed'
A=$(grep -n 'Network monitor detected network change' "$F" | head -1 | cut -d: -f1)
sed -n "${A},$((A+300))p" "$F" | grep -vE "$NOISE" | head -60
```

Read the template list top-down: the top entries tell you what mode the system is in
(steady state, reconnect loop, AI traffic heavy, DNS trouble). Then read the WARN/ERRO
list against §4.6 / §5.4 and discard the benign ones. What remains is the story.

---

## 4. The client log

### 4.1 Files

| File | Where | Contents |
|---|---|---|
| `client.log` | `/var/log/netzilo/` (Linux, macOS), `%PROGRAMDATA%\Netzilo\` (Windows) | the daemon log; rotates at 5 MB into `client-<UTC timestamp>.log.gz`, 10 backups, 30 days. **Rotated file names are UTC** even though lines inside are local time. **Encrypted** by clients 5.8.806 and later (the SDK's and the mobile apps' log files too), readable by Netzilo support only: on the device read it with `diag.logs` and `diag.grep` (`37` §9), which return it as text; to give it to Netzilo, send a debug bundle (`12`). |
| `netzilofilter.log`, `netzilosecurity.log` | same directory, macOS only | the two system extensions (network filter, endpoint security). Different format (§2). Included in the debug bundle because they share the directory. |
| `Netzilo.err.log`, `Netzilo.out.log` | `/var/log/` on macOS (outside the bundle); inside `/var/log/netzilo/` on Linux | service stdout/stderr. `err.log` is normally dominated by `http: TLS handshake error from 127.0.0.1:… client sent an HTTP request to an HTTPS server` and `remote error: tls: unknown certificate` — local tools probing the daemon's TLS port with plain HTTP or without trusting its certificate. High volume, not a fault. A **panic traceback** would also land here. `out.log` carries browser-policy and macOS `Failed to kickstart … preferences daemon` messages — cosmetic. |

The directory is readable only by root on macOS (`drwxr--r--`); the debug bundle or
`sudo` is required.

### 4.2 Healthy daemon start (observed order may vary)

```
Starting netzilo service
Starting netzilo service unix:///var/run/netzilo.sock
NWFilter: pipe server started (service-level)                 ← Windows helper channel, logged on every OS
MITM: WASM LLM parser hot-loaded (N bytes) / MITM: embedded WASM parser loaded
MITM: loaded CA from <configdir>/netzilo-ca.pem
starting Netzilo client version <version> on <os>/<arch>       ← the version line
started daemon server: <socket>
[aidr] started
Starting WSS server on <addr>                                      ← the browser-extension channel, normally localhost:41337
MITM: TLS interception enabled (configDir="…")
MITM engine ready on 127.0.0.1:<port> (HTTP/2-capable) / MITM: proxy initialized successfully
unified proxy starting on 127.0.0.1:41339
WASM [semantic-classifier]: updated to <version> / WASM [parser]: updated to <version>   ← hot-loaded bundles from the download server
```

The AI-security rule set arrives from management once the device is connected and has
synced (§4.3), not at boot: `Filters applied: N` (INFO) and, at debug level,
`Rules updated: N loaded, F failed, version=mgmt-sync-<unix>` report the endpoint
filters and their guardrails being loaded into the **intake host**, the in-process
pipeline that evaluates AI traffic; `[intake] …` lines report its stages (§4.5). The
relative order of these lines and of the boot lines above is as observed on the
releases at hand; treat a different order as unremarkable.

A client from **before this release** also printed a local MCP gateway at boot
(`Starting MCP gateway in daemon mode...`, `Starting MCP Gateway on port 41338...`,
`Database path: … mcp.db`, `MCP Gateway IPC service started`, `Posture scanner filter
initialized`, `Static scanner filter initialized`, `[analysis] … scanner added`,
`MCP gateway started successfully on port 41338`, `OAuth token refresh service started`,
`MITM: wired to MCPGateway agent chain`). Those lines no longer exist: seeing them
identifies an old client, and their absence on a current one is not a fault.

Anything missing from this list at boot (for example no `unified proxy starting`, or
`WSS ListenAndServeTLS() failed … bind: address already in use`) points at a port
conflict or a second daemon instance.

### 4.3 Healthy connect (observed order)

```
using Management URL https://<domain>:443
new Admin Panel URL provided, updated to "https://<admin>:443"
generated new Wireguard key / generated new SSH key                ← only on first login, after a deregister, or (clients before 5.6.645) after any logout
using default Wireguard port 51820 / Sock5Port 41339 / WebServPort 41336 / interface utun100|wt0
filling in interface blacklist with defaults: […]
using default DNS route interval 1m0s
loginToManagement DNS <hostname>.<dns-domain>
peer has been successfully registered on Management Service      ← registration (first time)
Routing setup complete
DNS loopback listener started on 127.0.0.1:53 / dns service listening on: <addr>
Upstream nameserver <ip> with type udp                             ← one per distributed resolver
added N search domains to the state. Domain list: "" <dns-domain>
connected to the Signal Service stream
gRPC Signal connection established - State: READY
connected to the Management Service stream
gRPC Management connection established - State: READY
Building network map: N policies, N groups, N peers
Policy evaluation complete: N connectable peers found
peer <key> ICE connection state changed to Connected - ICE layer established
peer <key> WireGuard peer configured: endpoint=<ip:port>, allowedIPs=<overlay-ip>/32, type=host->host
peer <key> connection established successfully [<overlay-ip>]: direct=true, relayed=false, ice=host->host
Sync triggered with forceSync=false / Sync completed successfully
```

Where the sequence stops tells you the layer that failed: no `READY` for management →
control plane unreachable; management `READY` but no signal `READY` → signal path;
both `READY` but no `ICE … Connected` → NAT/relay; `connection established` but the
user still cannot reach the host → policy, route, or the target (see
`11-connectivity-diagnosis.md`).

The `connection established` line carries the verdict in one place: `direct=true,
relayed=false, ice=host->host` is a direct path; `relayed=true` means TURN is carrying
the traffic; `ice=…` shows candidate types (`host`, `srflx`, `relay`) on each side.

A logout or `netzilo down` shows `can't remove file …/token.dat: no such file or
directory` when the device never logged in with SSO — harmless.

Sign-out and device lines (clients 5.6.645 and later):

| Line | Meaning |
|---|---|
| `the user's session ended: the client stops until the user signs in` | the identity provider refused to refresh the session (user disabled or IdP session revoked); the server ended the peer's login and the client waits in `NeedsLogin` |
| `this device is registered to another user: it starts over (a new key) for the user signing in` | a different user signed in through the service; the client made a new key and registers a new peer for them. The old user's peer is left on the server |
| `a new login replaces the pending one` | **Connect** was pressed again while a browser sign-in was still pending; the newer one wins |
| `Logged out. This device was deregistered: …` / `Logged out. This device was reset, but its Netzilo server did not deregister it …` | result of `netzilo logout`/`deregister` (`06` §2) |

### 4.4 The network-change cycle (normal on laptops)

Every Wi-Fi switch, VPN toggle, sleep/wake or docking produces this block. It is loud
and full of `ERRO`, and it is **expected**:

```
Network monitor: default route changed: via <ip>, interface <nil>
Network monitor detected network change, restarting engine
SecurityFilter: disconnected, retrying in 3s                          ← macOS extension IPC drops during restart
Posture check '<name>' FAILED at NetziloChecks  (repeated per check)  ← re-evaluated on every rebuild, see §4.5
Policy evaluation complete: N connectable peers found
Network monitor: stopped
removing search domains from the system / removing match domains from the system   ← macOS
Routing cleanup complete
stopped Netzilo Engine
exiting the Signal service connection retry loop due to the unrecoverable error: context canceled
exiting the Management service connection retry loop due to the unrecoverable error: context canceled
failed while getting Management Service public key: rpc error: code = Canceled desc = context canceled
Stopping previous engine before creating new one
Routing setup complete → DNS loopback listener started → … → gRPC … READY → peer … connection established
```

The `context canceled` errors are the old engine being torn down while the new one
starts. They are a problem only if the sequence **does not** end in `READY` lines.
The same `exiting the … retry loop due to the unrecoverable error:` text followed by
`rpc error: code = PermissionDenied desc = <reason>` instead of `context canceled` is
**not** teardown: the server ended the session. Read the reason in §4.8.

Two macOS-only lines appear in bursts around route changes and are cosmetic:
`Network monitor: error parsing routing message: parse RIB: invalid address` and
`Network monitor: read from routing socket returned less than expected: N bytes`.

### 4.5 Message families and what they mean

Peer lines are keyed by the **WireGuard public key** of the other peer (full, or an
8/20-character prefix), never by its name or overlay IP. Map a key to a device with
`netzilo status -d` on this device or `GET /api/peers` (match on the key prefix).

**Management connection**

| Line | Meaning |
|---|---|
| `Failed to resolve host <domain>: lookup <domain>: no such host` | the host has no working DNS at that moment (usually mid network change). Persistent → the device's resolver or the domain is wrong |
| `failed creating connection to Management Service: <error>` (ERRO) | the client could not even set up the connection (bad management URL, TLS or certificate problem, proxy). The engine start then fails with `failed connecting to Management Service : <error>`. Check the URL and that `https://<domain>` opens from the device |
| `failed while getting Management Service public key: rpc error: code = Unavailable desc = …` | TCP/TLS to the management endpoint failed (connection reset, read error) |
| `… code = DeadlineExceeded desc = context deadline exceeded` | timed out — firewall, proxy, or the server not answering |
| `… code = Canceled …` / `exiting the Management service connection retry loop due to the unrecoverable error: context canceled` | teardown during restart; benign unless nothing reconnects |
| `exiting the Management service connection retry loop due to the unrecoverable error: rpc error: code = PermissionDenied desc = <reason>` (WARN) | **not teardown**: the server ended this device's live session (login expired, peer deleted, user blocked). The device goes to *Needs login*. Look the reason up in §4.8 |
| `failed to login to Management Service: rpc error: code = <code> desc = <reason>` (ERRO) | the server refused a login or registration. The reason text is the diagnosis, §4.8. The daemon repeats it as `failed login: …` (WARN for `InvalidArgument`/`PermissionDenied`, ERRO otherwise) |
| `failed to login to Management Service: rpc error: code = PermissionDenied desc = no peer auth method provided, please use a setup key or interactive SSO login` | the device's key is not registered (deleted peer, reset config, or first run). Follows on `netzilo up` right before SSO/registration; persistent → re-enrol |
| `gRPC Management connection disconnected - State: <state>, Error: <error>` then `gRPC disconnect details - Code: <code>, Message: <message>` (both WARN) | the management connection dropped; the second line carries the gRPC code and the server's message. `Unavailable` / `EOF` = network or server restart, reconnects on its own; `PermissionDenied` + a reason = §4.8 |
| `disconnected from the Management service but will retry silently. Reason: EOF` | server closed the stream (restart, deploy); the client reconnects on its own |
| `could not sync meta with reply: …` / `Error pushing events: …` | side effects of the management connection being down; not separate faults |
| `connected to the Management Service stream` → `gRPC Management connection established - State: READY` | healthy |

**Engine start and tunnel interface**

| Line | Meaning |
|---|---|
| `error while starting Netzilo Connection Engine: <error>` (ERRO) | umbrella line: the engine did not start. **The inner text is the cause** (for example `create wg interface: …`, `up wg interface: …`, `enable server router: …`); read the lines just before it for the detail. The client retries |
| `failed to pull up wgInterface [<name>]: <error>` (ERRO) | the tunnel interface was created but could not be brought up (permissions, a conflicting interface or VPN, a leftover interface from a crashed daemon). Restart the service; if it persists, look for another VPN or tunnel software on the device |
| `failed creating firewall manager: <error>` (ERRO), on Linux preceded by `failed to create nftables manager: <error>` or `failed to create iptables manager: <error>` | the client could not program the host's packet filter. Access rules and routing on this device will not work as expected. Typical causes: a container without `NET_ADMIN`, missing kernel modules, or a host firewall tool holding the tables. Fix the backend, then restart the service |

**Signal**

| Line | Meaning |
|---|---|
| `connected to the Signal Service stream` → `gRPC Signal connection established - State: READY` | healthy |
| `failed to connect to the signalling server: <error>` (ERRO) / `error while connecting to the Signal Exchange Service <uri>: <error>` | the signal endpoint is unreachable or its TLS failed; the engine cannot negotiate peer connections. Check that the signal URL received from management is reachable from the device (`11` §2) |
| `gRPC Signal connection disconnected - State: <state>, Error: <error>` (WARN) / `disconnected from the Signal service but will retry silently. Reason: <error>` (WARN) | the signal stream dropped and the client reconnects on its own. Established tunnels keep working; new peer connections wait until it is back. Continuous → network or proxy between device and signal |
| `disconnected from the Signal Exchange due to an error: didn't receive a registration header from the Signal server whille connecting …` | the stream opened but registration did not complete — typically the network dropped mid-handshake |
| `error while handling message of Peer [key: <key>] error: [wrongly addressed message <key>]` | the key is the **sender**: a peer that has this device in its network map sent it a connection offer, but that peer is **not in this device's map**. The two sides see policy differently (a rule, group or posture check admits the pair on one side only, or one side holds a stale map). Occasional right after a policy or group change: harmless, the next auto-sync fixes it. **Repeating for the same key**: find that peer by key, then compare what the policies and posture checks allow for the two devices (`20` §6); `netzilo status -d` on both shows whether each lists the other |
| `🔄 Auto-sync triggered for unknown peer <8-char prefix>` → `✅ Auto-sync completed for unknown peer …` | a message came from a peer not in the local network map; the client pulled a fresh map. Normal when peers are added; a tight loop means the map never includes that peer (policy/group) |

**Peer connections**

| Line | Meaning |
|---|---|
| `peer <key> ICE connection state changed to Connected - ICE layer established` | a path was found |
| `peer <key> ICE connection state changed to Disconnected - waiting for recovery` | a transient loss; the connection may recover by itself |
| `peer <key> ICE connection state changed to Failed - connection lost` | the path to that peer is gone (network change, the far side went offline). The client retries; recurring for one peer → `11` §2 |
| `peer <key> WireGuard peer configured: endpoint=…, allowedIPs=…, type=host->host` | tunnel endpoint set; `type` shows candidate pairing |
| `peer <key> connection established successfully [<overlay-ip>]: direct=…, relayed=…, ice=…` | the verdict line (§4.3) |
| `failed to establish connection to peer <key>: connection to peer <key> timed out after <duration>` (WARN) | no path was negotiated in time; the client keeps retrying. For one peer only → that peer is offline or does not answer over signal; for every peer → UDP blocked and no working relay (`11` §2) |
| `failed to establish connection to peer <key>: disconnected from peer <key>` | ICE gave up or the far side went away; recurring for one peer → that peer is offline or both sides lack a usable path (`11` §2) |
| `Connection has been already closed or attempted closing not started connection <key>` | cleanup of a connection that never completed; benign on its own |
| `Building network map: N policies, N groups, N peers` / `Policy evaluation complete: N connectable peers found` | how many peers this device is *allowed* to talk to after policies and posture. `0 connectable peers` with peers present = policy or posture blocks everything |
| `Posture check '<name>' FAILED at <check>` where `<check>` is `NBVersionCheck`, `OSVersionCheck`, `GeoLocationCheck`, `NetworkRangeCheck`, `NetziloChecks` or `DateTimeCheck`; and `❌ Posture check '<name>' (ID=…) FAILED` | this device fails that check; the policies using it (and the profiles and published applications that name it) are excluded for this device. The suffix names the failing condition: client version, OS version, country, source network range, endpoint-security items, or time window (`08` §7). Logged at `ERRO` although it is a policy outcome, not a fault |
| `Posture check '<name>' (ID=<id>) NOT EVALUATED: the check uses a condition this client version cannot evaluate; treated as FAILED` | clients **5.0.464 and later**: the check holds a condition this client cannot judge (typically the **Netzilo Gateway** or **Netzilo Extension** item, which only a browser session can pass, `43` §3.4) and the device fails it by design. Clients before 5.0.455 receive such a check as a client-version requirement instead and fail it with the version reason (management logs `… sent as a version requirement`); clients 5.0.455–5.0.463 are protected neither way — state that as a known gap. Expected on every device the check targets; the fix is the check's placement, never the client |

**Relays (STUN/TURN configuration)**

| Line | Meaning |
|---|---|
| `failed to parse TURN URI '<uri>': <error> - skipping this server` (ERRO) | one relay entry sent by management is malformed; the others are used. Fix the entry in Integrations → Networking → TURN/STUN Servers (`08` §8) |
| `no valid TURN servers received, keeping existing configuration` (WARN) | every relay entry in the update was unusable; the device keeps its previous relays. A new device in this state has no relay: fix the relay configuration on the server |

**Routes**

| Line | Meaning |
|---|---|
| `The network [<id>] has not been assigned a routing peer as no peers from the list [<keys>] are currently connected` (WARN) | the route exists, but none of its routing peers is connected to this device right now. Check that the routing peers are online and that a policy lets this device reach them (`22`) |
| `Prefix [<prefix>] is already routed by peer [<key>]. HA routing disabled` / `IP [<ip>] for domain [<domain>] is already routed by peer [<key>]. HA routing disabled` (WARN) | the same prefix is published by two routes through different routing peers that are not one network; only one path is used and failover between them is off. Give them the same network identifier (or one peer group) if they are meant to be HA (`08` §5) |
| `Failed to resolve domains for route [<route>]: <error>` (ERRO) | a domain route could not be resolved on this device; traffic for those names is not routed. Check DNS on the device and that the domains exist |
| `This agent version: <v>, doesn't support default routes, received <prefix>, skipping this prefix` (WARN) | an exit-node (`0.0.0.0/0`) or other very wide route is ignored on this device. Two causes: the client is too old for default routes (upgrade it, `05` §7), or the service runs with custom routing switched off (`NB_DISABLE_CUSTOM_ROUTING=true` in its environment, common in containers). Other routes still work |

**DNS**

| Line | Meaning |
|---|---|
| `DNS loopback listener started on 127.0.0.1:53` / `dns service listening on: <addr>` | local resolver up |
| `binding dns on <addr> is not available, error: <error>` (WARN) | the preferred listen address is taken (another resolver on port 53); the client tries the next address. Only a problem if no `dns service listening on` follows |
| `dns server running with <port> port returned an error: <error>. Will not retry` (ERRO) | the local resolver stopped and will not restart by itself; peer names stop resolving. Restart the service; find what else holds the port |
| `Upstream nameserver <ip> with type udp` | distributed nameserver groups received |
| `skipping nameserver <ip> with type <type>, this peer supports only udp` (WARN) | a nameserver in the group is not a UDP resolver; it is ignored on this device |
| `received a nameserver group with an invalid nameserver list` (ERRO) | after skipping, a group had no usable nameserver; its domains get no resolver. Fix the group in Network → DNS |
| `got an error while connecting to upstream` with `read udp …: i/o timeout` | the upstream did not answer through the tunnel — route/policy to the resolver, or resolver down |
| `got other error while querying the upstream` with `network is unreachable` / `destination address required` / `socket is not connected` / `operation was canceled` | no network at that moment (transition) — benign in bursts around network changes |
| `all queries to the upstream nameservers failed with timeout` (ERRO) | one query failed on every server of the group; each upstream has a 15-second timeout |
| `Temporarily deactivating nameservers group due to timeout` (with `[nameservers: …]` in the bracket) → `Upstream resolving is Disabled for 5s` | after **five consecutive** failed queries the group is deactivated. The `5s` is only the probe interval: the group stays off **until one of its upstreams answers again**, then `upstreams [<list>] are responsive again. Adding them back to system` is logged. While it is off its domains are removed from the host's DNS configuration, so those queries fall to the operating system's other resolvers (and names only the private resolver knows fail). A group that never comes back → route/policy to the resolver, or the resolver is down |
| `not applying the dns configuration update as there is nothing new` | benign |
| `Unable to get system DNS configuration` / `unable to update record of System's DNS config: couldn't get current DNS config: couldn't find the primary service key` | macOS resolver state not readable during transition; persistent → `07` §6 |

**AI security (MITM, intake host, guardrails)**

| Line | Meaning |
|---|---|
| `MITM: loaded CA from …` / `MITM: TLS interception enabled` / `MITM engine ready` / `MITM: proxy initialized successfully` / `unified proxy starting on 127.0.0.1:41339` | interception stack up |
| `MITM: existing CA files invalid (<error>) — regenerating` (WARN) | the local interception CA on disk could not be read or no longer matches; the client creates a new one. **Browsers and tools that trusted the old CA will show certificate errors** until the new CA is trusted again (`07` §9). One-off after a corrupted or hand-edited config directory; repeating on every start → the directory is not writable or is being reset |
| `MITM: engine init failed (<error>) — falling back to HTTP/1.1-only interception` (WARN) | the HTTP/2-capable interception engine did not start; interception continues over HTTP/1.1 only. AI traffic is still inspected, but HTTP/2-only clients may bypass or fail. Restart the service; persistent → collect per `12` |
| `WASM [parser]: updated to <version>` / `WASM [semantic-classifier]: updated to <version>` | parser bundles refreshed from the download server |
| `WASM [<name>]: download HTTP <code> from <url>` (WARN) | the bundle download server answered with an error status; the client keeps the embedded or previously downloaded bundle. `403`/`404` = wrong download URL or bundle not published; repeated `5xx` = the download server. Connectivity from the device to that URL is the check |
| `WASM [<name>]: checksum mismatch (got …, want …) — skipping update` (WARN) | the downloaded bundle does not match its published checksum (truncated download, a proxy rewriting the file, or a half-published release); the client keeps the bundle it has. Recurring → look at what sits between the device and the download server |
| `Filters applied: N` (INFO); at debug `Rules updated: N loaded, F failed, version=mgmt-sync-<unix>` | the **endpoint** filters and their guardrails delivered from management were loaded into the intake host. `Filters applied: 0` = no endpoint filter matches this device (`29` §5.1). `F failed` > 0 = a guardrail did not parse (next row). Gateway-type filters never reach a device: their absence here is not a fault (`29` §5.2) |
| `Failed rules: [<rule ids>]` (WARN), often preceded by `[partition] rule <id>: parse error: …` | the guardrails named did not load on this device (bad YAML or an unsupported field); every other rule is active. Fix each one in the guardrail itself (`28` §7) — the device cannot repair them |
| `Failed to load rules into the intake host: <reason>` / `Failed to apply filters, will retry on next sync` (ERRO) | the device did not accept the rule or filter update and keeps the previous set; the next sync retries. `netzilo refresh` (device tool `mod.refresh`), then read the log again (`29` §5.1); a service restart only with consent (it interrupts the device, and on clients before 5.6.645 logs it out) |
| `[intake] scanner skipped: …` / `[intake] semantic classifier skipped: …` | one stage of the evaluation pipeline failed for that request and was skipped; the pipeline is **fail-open**, so that stage blocked nothing. Occasional = cosmetic; constant → collect per `12` |
| `[intake] framework-hook governance mode: WASM manager not needed` | the pipeline runs in hook/SDK mode for that caller; normal, not a fault |
| `redaction SUPPRESSED on SigV4-signed request …` | a redact action was not applied to a request carrying an AWS SigV4 signature (a rewritten body would no longer match it); the request went on unmodified |
| `[evaluate] hook request missing caller_pid — AIDR graph edge will not be created …` | a coding-agent hook call arrived without the calling process id; it is evaluated as usual, but the behaviour graph gets no process edge for it |
| `[scanner] Scan [tool_output] blocked=false triggered=N loaded=N version=mgmt-sync-N time=N.Nms` | one evaluation; `blocked=true` would be a block. **Verify the exact wording on the client at hand before relying on it**; it has changed between releases |
| `Execute script for rule <id> error: rule:<id>:<line>:<col>: <error>` (WARN; client and gateway) | a scripted (`execute`) guardrail failed — a Starlark parse error (`got string literal, want ')'`, `if statement not within a function`, `cannot reassign global result`) or a runtime error. The rule took its `on_error` verdict (default `allow`; with `block` the caller saw `execute script failed (rule <id>): …`). Saving a guardrail does not check its script: fix it in the guardrail and run it once more on a pilot (`28` §4, `32`) |
| `MITM BYPASS pipe closed: client=… upstream=<ip:port> client→upstream=N bytes upstream→client=N bytes duration=…` | a flow that was passed through without inspection (excluded domain, non-HTTP, or not an intercepted app) — informational |
| `[aidr] ingest queue full, dropping event` | back-pressure in the behaviour-graph ingester; events are being lost. Bursts of thousands during heavy AI traffic. Cosmetic for connectivity; matters if a session's behaviour graph or host activity looks incomplete |
| `enrichment slots saturated (N), skipping URL enrichment for <url>` | metadata enrichment skipped under load; cosmetic |
| `SecurityFilter: connected to extension at <addr>` / `SecurityFilter: disconnected, retrying in 3s` / `MacFilter: extension IPC disconnected, retrying in 3s` | macOS system-extension link; reconnects on its own. Never connecting → extension not approved (`07` §9) |
| `WSS ListenAndServeTLS() failed: listen tcp 127.0.0.1:41337: bind: address already in use` | another process (or a second daemon) holds the local TLS port; the browser-extension channel is down |

**Windows network filter helper (NWFilter)**

On Windows the per-application network filter runs as a helper process that the service
starts and supervises. Its lines are prefixed `NWFilter:`.

| Line | Meaning |
|---|---|
| `NWFilter: pipe server started (service-level)` / `NWFilter: pipe server started` | the channel to the helper is up (the first form is logged on every OS at service start, the second by the engine) |
| `NWFilter: nwfilter.exe (PID=<n>) exited unexpectedly — restarting in <duration>` (WARN) | the helper crashed or was killed and the service restarts it with a growing back-off. Once after an upgrade or a security product scan is harmless. **Repeating** → the helper is being terminated (endpoint-protection software, a driver conflict); check the Windows event log for `nwfilter.exe` and exclude it in the security product |
| `NWFilter: timeout waiting for initial proxy ACK` (WARN) | the helper started but never confirmed that it is redirecting traffic; application filtering and interception on this device are not active until the next successful start. Restart the service; persistent → the helper's driver is not loaded (a reboot after install is the usual fix) |
| `NWFilter: rule push failed: <error>` (WARN) | the current rule set could not be delivered to the helper; it keeps the previous rules. Appears together with the two lines above when the helper is down; alone → restart the service |

### 4.6 Noise you can rule out immediately

`[aidr] ingest queue full, dropping event` · `enrichment slots saturated` ·
`MITM BYPASS pipe closed` · `Network monitor: error parsing routing message` /
`read from routing socket returned less than expected` (macOS) · the `context canceled`
family inside a restart cycle · `got other error while querying the upstream` with
`network is unreachable` during a network change · `can't remove file …/token.dat` ·
`Posture check … FAILED` when the device is *supposed* to fail that check · everything in
`Netzilo.err.log` matching `TLS handshake error`.

### 4.7 What more verbosity adds

`netzilo debug log level debug` (in memory only; lost on restart) adds three things you
cannot get otherwise: **all ICE/STUN/TURN negotiation detail** (at `info` there is none),
a **full dump of the received network map** (every policy, rule, group, peer with IDs
and connected/login-expired flags), and **`Buffered event: {…}`** — the exact JSON of
every event later shown in the dashboard. `trace` adds little beyond per-connection
state churn. WireGuard's own handshake log is a separate switch (`NB_WG_DEBUG=true`,
restart required).

### 4.8 The server refused the device: the reason table

When management rejects a device, the **reason text** is the diagnosis. It reaches the
log in one of three shapes; recognise the shape first, then look the reason up below.

| Shape | Where | What it tells you |
|---|---|---|
| `failed to login to Management Service: rpc error: code = <code> desc = <reason>` (ERRO), repeated by the daemon as `failed login: rpc error: …` (WARN when the code is `InvalidArgument` or `PermissionDenied`, ERRO otherwise) | client log, during `netzilo up`, at service start, and on every reconnect | a **login or registration** attempt was refused |
| `exiting the Management service connection retry loop due to the unrecoverable error: rpc error: code = PermissionDenied desc = <reason>` (WARN), usually right after `gRPC Management connection disconnected - State: …, Error: …` and `gRPC disconnect details - Code: PermissionDenied, Message: <reason>` | client log, while the device was **already connected** | the server ended a **live session**. The device goes to *Needs login*. Only `context canceled` in this position is teardown (§4.4); a `PermissionDenied` reason never is |
| `login failed: rpc error: code = <code> desc = <reason>` | what `netzilo up` / `netzilo login` print on the terminal | the server answered with `InvalidArgument`, `PermissionDenied`, `NotFound` or `Unimplemented`: the command stops **immediately** — retrying will not help until the cause is fixed |
| `login backoff cycle failed: rpc error: code = <code> desc = <reason>` | same commands | any other code (`Unavailable`, `DeadlineExceeded`, `Internal`, **`FailedPrecondition`**): the command retried for about half a minute and gave up. `Unavailable`/`DeadlineExceeded` = the server was not reachable; `FailedPrecondition` = a definite refusal that merely took the retry path (invalid setup key, registration race — see below) |

Codes as the client sees them: authentication and permission problems arrive as
`PermissionDenied`; "the object is not right" problems as `FailedPrecondition`; "the
object does not exist" as `NotFound`. A reason the server does not translate arrives as
`code = Internal desc = failed handling request`: the real text is then only in the
management log, on a line `got an unhandled error: <reason>` at the same second (§6).

| Reason (`desc = …`) | Code | What happened | What to do |
|---|---|---|---|
| `no peer auth method provided, please use a setup key or interactive SSO login` | `PermissionDenied` | the server does not know this device's key and the request carried neither a setup key nor a login token. **Normal once** at the start of `netzilo up` on a fresh device (the SSO or registration step follows). Persistent, or on a device that used to work → the peer was deleted, or the config was reset | let the login finish; otherwise re-enrol (`netzilo up` with SSO or a setup key). Server side this is the WARN `failed logging in peer <key>: no peer auth method provided…` (§5.4) |
| `peer login has expired, please log in once more` | `PermissionDenied` | an SSO-enrolled peer passed the account's login-expiration (or inactivity) period. On the live session the device is disconnected at that moment; the peer shows **Login required** | the user runs `netzilo up` (or logs in from the tray). To stop it recurring on a server, enrol with a setup key or disable login expiration for that peer (`24` §1). The management log shows one ERRO `failed checkIFPeerNeedsLoginWithoutLock <key>: peer login has expired, please log in once more` per attempt — expected, not a fault |
| `peer is not registered` | `PermissionDenied` (live session) | the peer was **deleted on the server while the device was running** (admin delete, bulk clean-up, user deleted, ephemeral peer expired) | the device must re-enrol: `netzilo up` with SSO or a new setup key. Subsequent automatic attempts show `no peer auth method provided…` until then. Check Activity for `user.peer.delete` / `peer.remove` on that peer |
| `user is blocked` | `PermissionDenied` | the peer's owner is blocked in Team → Users; every peer of that user is refused | intended for offboarding. If not intended, unblock the user (`25` §6) |
| `failed adding new peer: account not found` | `NotFound` | the **setup key is not known to this server at all**: a typo, a key created on another server, or the client points at the wrong management URL | check `netzilo status` / the client config for the management URL; create a new key on the right server (`24` §6). Where the server can attribute the attempt to an account it records `user.failedlogin` with `error_type` `key_not_found` |
| `couldn't add peer: setup key is invalid` | `FailedPrecondition` (so: `login backoff cycle failed`) | the key exists but is **expired, revoked or over its usage limit** | Activity → Events shows `user.failedlogin` with `auth_method: setup_key`, `setup_key_name`, `peer_hostname`, and `error_type` = `expired`, `revoked` or `over_used` (with `usage_limit` and `used_times`); `reason` reads `Setup key expired: <key>`, `Setup key revoked: <key>` or `Setup key usage limit exceeded: <key>`. Create a new key or raise the limit (`24` §3) |
| `maximum number of personal peers reached` | `PermissionDenied` | the account is on the Free plan and already has its 100 devices | remove stale peers or upgrade (`31` §2). Treat the plan as the cause **only** when this exact text is present |
| `peer has been already registered` | `FailedPrecondition` (so: `login backoff cycle failed`) | two registrations of the same key crossed: `netzilo up` run twice at once, or a retry overtaking the first attempt that had already succeeded | run `netzilo status`; the device is usually registered. If it is not, `netzilo down` then `netzilo up` once |
| `invalid jwt token: Error parsing token: Token is expired` / `… Token is not valid yet` / `… Token used before issued` | `PermissionDenied` | the login token's time claims do not fit the server's clock. `is expired` on a token obtained seconds earlier, or `not valid yet` / `used before issued` = **the device or the server clock is wrong**; `is expired` after a long SSO dialogue = the token aged out before the client used it | fix the clock (device first, then server), run `netzilo up` again |
| `invalid jwt token: invalid audience` / `invalid jwt token: invalid issuer` | `PermissionDenied` | the token was issued for a different application or by a different issuer than the server accepts: the server's authentication settings and the identity-provider client the device used disagree | `04` §5.1 (self-hosted: `03` §3). Always a configuration mismatch, never the user |
| `invalid jwt token: Error parsing token: … unable to find appropriate key` | `PermissionDenied` | the token is signed with a key the server cannot find at its configured key location (the server points at another identity provider, or the provider rotated keys and the server has not yet reloaded) | check the identity configuration (`04` §8); the management log carries a WARN `token signed with a key the IdP does not publish` |
| `invalid jwt token: token has been revoked` | `PermissionDenied` | the token was revoked (a logout) before the device used it | run `netzilo up` again |
| `invalid jwt token: token is invalid` | `PermissionDenied` | the token parsed but failed validation for another reason (malformed claims) | `04` §5.1; collect `12` if it persists for one identity provider |
| `unable to fetch account with claims: <error>` | `Internal` (so: `login backoff cycle failed`) | the token was valid but no Netzilo account could be found or created for that user | check that the user exists in Team → Users (or that same-domain auto-join applies, `04` §1); the inner text names the reason |
| `user does not belong to any of the allowed JWT groups` | `PermissionDenied` | Settings → Groups → *JWT allow group* is set and the user's token claim does not contain it | `25` §7 (fix the group in the identity provider, or clear the allow group) |
| `this device is registered to another user; deregister it to sign in as a different user` (servers 5.6.645+; older servers: `invalid user` / `can't login with this credentials`, `PermissionDenied`) | `FailedPrecondition` | the user who signed in is **not the owner of this peer** (the device was enrolled by another user) | a 5.6.645+ client signing in through the service with SSO or a PAT starts over by itself (new key, new peer for the new user; log `this device is registered to another user: it starts over (a new key) for the user signing in`). A foreground client prints `run "netzilo deregister --config <path>"`. Older clients: log in as the owner, or delete the peer and re-enrol. The management log has a WARN `user mismatch when logging in peer <id>: peer user <a>, login user <b>` |
| `registration abandoned: the client gave up while it waited` | `FailedPrecondition` | the client's request ended (timeout, cancelled) before the server wrote its registration; nothing was written | none; the client retries. Many at once = registration burst overloading the server (`03` §5) |
| `client session authentication not configured` | `Unimplemented` | the dashboard tried to log this device in through the browser session, but the server has no client-session audience configured | self-hosted: `03` §3. Meanwhile `netzilo up` (SSO or setup key) works |
| `no pkce authorization flow information available` / `no device authorization flow information available` | `NotFound` | the server has no interactive-login flow configured for this hostname. The client logs `server couldn't find pkce flow, contact admin: …` or `server couldn't find device flow, contact admin: …` (WARN) first | a server configuration problem (`03` §3, `04` §8); use a setup key until fixed |
| `the management server, <url>, does not support SSO providers, please update your server or use Setup Keys to login` (client-side text, no `rpc error` prefix) | — | the server does not offer interactive login at all (very old or minimal server) | upgrade the server or enrol with a setup key |
| `validate access token failed with error: invalid JWT token audience field` (client-side text) | — | the token the identity provider issued does not carry the audience the login flow told the client to expect | identity-provider application configuration vs the server's flow settings (`04` §5.1) |
| `Connection already in progress...` (from the daemon, no `rpc error`) | — | `netzilo up` was called while the service was already connecting | wait, then `netzilo status`; if it stays there for minutes, restart the service |
| `client version X is below the minimum version Y this server accepts: upgrade the client` | `FailedPrecondition` at login and on the periodic sync (so: `login backoff cycle failed`); `PermissionDenied` on the update stream (the client stops its tunnels and logs in again) | the server's `MinClientVersion` is above this client's version; the device keeps retrying and is let in once upgraded. Activity shows Outdated client refused (`peer.version.refused`) | upgrade the client, or lower or remove `MinClientVersion` (`02-server-operations.md` §22.2) |
| `this server computes network maps and requires a client that takes them: upgrade the client` | `FailedPrecondition` at login and on the periodic sync; `PermissionDenied` on the update stream | the server runs `NB_SERVER_NETWORK_MAP=enforce` and this client cannot take a computed network map. Activity: Unsupported client refused, `reason` `computed_network_map_required` | upgrade the client (5.8 or later), or switch the server to `NB_SERVER_NETWORK_MAP=true` (`02` §22.1) |
| `client-side network map calculation is required` | `FailedPrecondition` on the update stream | a client that does not calculate network maps (stock NetBird) tried to sync; such clients are refused on every server setting. Activity: Unsupported client refused, `reason` `client_side_calculation_required` | install the Netzilo client (`05`) |
| `failed handling request` | `Internal`; `FailedPrecondition` or `PermissionDenied` when the server refused the device | an untranslated server error, or a refusal whose reason the server gives to the account's administrators only | for a refusal, Activity has the device's refusal event (`02-server-operations.md` §22.3); otherwise read `got an unhandled error: <reason>` in the management log at that second, then use this table on the inner reason |

Some reasons reach the client **only** in this last form. Whenever the desc is
`failed handling request`, or the code is `Internal`, the management log is the source
of truth (§6), and for a device the server refused, the account's Activity.

---

## 5. The management log

### 5.1 Where and how it is attributed

Self-hosted: the container logs to stdout — `docker compose logs --timestamps management`.
Bracketed context appears on request-bound lines: `context: GRPC` (peer RPCs, carries
`peerID` = WireGuard public key and `accountID`), `context: HTTP` (dashboard/API calls,
carries `requestID`, `accountID`, `userID`), `context: SYSTEM` (background jobs). Lines
without a bracket are background work and cannot be tied to a request.

Three reading rules:

- **Management runs at `info` by default.** A quiet server at `info` prints very little
  per peer; the per-peer explanations (`NOOP`, `FILTER_DIAG`, tenant resolution, JWT
  claim errors, §5.3) exist only at `debug`. If you do not see them, that is the level,
  not the absence of the event.
- **Match case-insensitively.** Error bodies returned to the API and repeated in the
  log are lowercased in places; grep with `-i` and never rely on capitalisation to tell
  two messages apart. Inside `[…]` the field order is not fixed (§2).
- **Debug output can contain secrets** (tokens, setup keys, e-mail addresses). Treat a
  debug capture as sensitive: review it and strip credentials before it leaves the
  customer's machine, and turn the level back to `info` when the reproduction is done.

### 5.2 Healthy start (observed order)

```
loading OIDC configuration from the provided IDP configuration endpoint https://<domain>/.well-known/openid-configuration
loaded OIDC configuration …
overriding HttpConfig.AuthIssuer / AuthKeysLocation / DeviceAuthorizationFlow.* / PKCEAuthorizationFlow.* / ClientAuthorizationFlow.* with a new value …   ← normal: endpoints taken from discovery
enabled application metrics and exposing on http://<addr>
using Redis store engine (cached)  |  using Postgres store engine  |  using SQLite store engine
using Postgres as persistent backend for Redis cache                 ← only with the Redis engine
L1 local cache enabled (1GB)  |  L1 local cache DISABLED - all reads will use Redis L2 cache   ← WARN when disabled: expected with several replicas (02 §21)
RedisStore initialized: redis=<addr>, L1=<enabled (1GB)|disabled>, flush=100ms
peer streams are shared with other management instances (instance <id>)   ← Redis engine; device streams tracked across instances
GORM Config: …
Database connection pool configured: MaxOpen=N, MaxIdle=N, MaxLifetime=…, MaxIdleTime=…
database encryption on: key <id> wrapped by <provider> (<key>), N retired key(s) readable   ← only with database encryption on (52)
starting cache warmup...
backfill graph correlations: normalising N graph run(s)
backfill graph correlations: run <uuid>: insert failed: … duplicate key value violates unique constraint …   ← WARN, benign on every restart
backfill event correlation_id: N rows updated / backfill graph correlations: done
could not initialize geo location service: …                         ← WARN; geo posture checks and /api/locations unavailable until fixed
Using Redis for sync cache / set account request buffer interval to Nms
single account mode disabled, accounts number N
Static TURN service configured with N STUN servers and N TURN servers  |  generating cloudflare turn server with url: …   ← which relay source is active
TrustedPeers are configured to default value '0.0.0.0/0', '::/0'. This allows connection IP spoofing.   ← WARN, expected on single-host installs
Using Redis for token revocation cache
cache warmup completed: N accounts in Nms
client session authentication enabled with audience: <client-id>
Sync rate limiter enabled: max_concurrent=N, max_jitter=Nms
running gRPC backward compatibility server: [::]:33073
management server version <version>
running HTTP server and gRPC server on the same port: [::]:<port>      ← serving
loaded N users for org <id> from IDP                                    ← identity provider reachable; repeats on every periodic sync
```

A start that ends before `running HTTP server and gRPC server` failed; the last line
names the reason (`03-server-troubleshooting.md` §2).

### 5.3 Steady-state families

Rows marked **debug** appear only with `--log-level debug` (§5.5).

| Line | Meaning |
|---|---|
| `NOOP: peer <key-prefix> (update meta only)` / `NOOP: peer <key-prefix>, serial N (unchanged)` / `NOOP: peer <peer-id>, its answer is unchanged at serial N` — **debug** | a peer synced and nothing in its network map changed; the most common line on a quiet server at debug |
| `FILTER_DIAG: peer=<peer-id> account.Filters count=N` → `FILTER_DIAG:   [i] id=<filter-id> enabled=… groups=[…] OS=[…]` → `FILTER_DIAG:     group <group-id> name=<name> peers=[…] containsPeer=<true or false>` → `FILTER_DIAG: collectPeerFiltersFromAccount returned N filters for peer=…` — **debug** | the server explaining, per peer, which AI-security filters apply and why (group membership, OS). The direct answer to "why is the filter not applying" on a device (`29` §5.1): find the peer's block and look for `containsPeer=true`. Only **endpoint** filters are listed: gateway-type filters are never sent to endpoints, so a gateway filter missing from a peer's block is by design; for a gateway user the answer is `GET /api/edge/filters/effective?type=gateway&user=…` (`29` §5.2) |
| `found matching tenant with subdomain='…', orgID='…'` / `GetPKCEAuthorizationFlow: new client - hostname='<host>', extracted subdomain=''` / `using root domain organization ID: <id>` — **debug** | login-flow tenant resolution; on single-domain servers the subdomain is always empty |
| `hostname '<host>' doesn't match primary domain '<domain>', treating as no subdomain` — **debug** | a client used a different hostname than the dashboard domain; benign when the management and dashboard hostnames differ by design |
| `Token revoked by user <id>, expires at: …` (INFO) / `token has been revoked` and `Error when validating JWT claims: token has been revoked` — **debug** | a dashboard logout followed by a stale request from the same browser; benign |
| `ephemeral manager: deleting N expired ephemeral peer(s): […]` | ephemeral setup-key peers cleaned up |
| `generating cloudflare turn server with url: …` / `Static TURN service configured …` | relay credentials being issued; tells you which relay source peers receive |
| `loaded N users for org <id> from IDP` | periodic identity-provider sync |

### 5.4 WARN / ERRO families

| Line | Meaning |
|---|---|
| `failed logging in peer <key>: <reason>` (WARN, `peerID` set) | every refused login, with the reason from §4.8. By far the most common reason is `no peer auth method provided, please use a setup key or interactive SSO login`: a device presented a key the server does not know. At volume (hundreds per hour) it is background noise from stale or uninstalled clients. **The same key repeating** = one device that needs `netzilo up` with a setup key or SSO |
| `failed checkIFPeerNeedsLoginWithoutLock <key>: peer login has expired, please log in once more` (ERRO) | an SSO peer past its login expiration tried to reconnect. **Expected**, one per attempt per expired peer, until the user logs in again; not a fault, despite the level |
| `user mismatch when logging in peer <id>: peer user <a>, login user <b>` (WARN) | a different user than the peer's owner logged in on that device; the client receives `this device is registered to another user; …` (older servers: `invalid user` / `can't login with this credentials`) (§4.8) |
| `peer <id> deregistered by <user>` (INFO) / `peer <id> not deregistered: the request carries no valid token of its user` (WARN) | a device ran `netzilo logout`/`deregister`, **Log out** or uninstall; the server deleted the peer, or refused because the request did not carry the owner's token (nothing changed). `deregistered peer <id>: …` (WARN) = the IdP token revocation after a deregister failed; the peer is gone anyway |
| `write lock acquisition took <N>ms for account <id>` / `read lock acquisition took <N>ms for account <id>` (WARN, over 100 ms) | writers of one account queued behind each other (registration bursts, admin writes, flushes). Occasional hundreds of ms is normal under load; **sustained seconds** mean the account's writes are the bottleneck — check CPU (a CPU limit throttles it, `02` §13) and what is writing |
| `still waiting for the cluster lock <key>: …` (WARN) / `waiting for Redis to take the cluster lock <key>: …` (ERRO) | a writer has waited over 60 s for the account's writer on another instance / **Redis is unreachable**: every write waits until it is back (admin changes and registrations stall) |
| `failed to acquire distributed lock <key>` (ERRO) / `failed to renew distributed lock <key>` (WARN) / `distributed lock <key> was lost while held` (ERRO) | Redis lock trouble: a save gave up after 5 s, or a holder stalled past the 15-second lock lifetime (CPU starvation, Redis outage) |
| `registration of peer <key> abandoned: its client gave up while it waited` (WARN) | the client's request ended before its registration was written; nothing was written. Many = registration burst overload |
| `writing N registrations of account <id> together failed, writing them one by one: …` (WARN) | a batched registration write failed (for example one bad entry); each is retried alone, so only the bad one fails. `registered N peers of account <id> in one write` is the **debug** success line |
| `failed to flush <op> (account=<id>, retry=N): …` (ERRO) / `operation <op> failed after 3 retries, DROPPING` (ERRO) / `failed to re-queue operation <op> (queue full)` (ERRO) | the write-behind queue could not write to Postgres; after 3 retries the write is dropped: look at Postgres health and connections at once. `write-behind: dropped superseded retry …` (INFO) is benign |
| `write-behind: account <id> still has N queued saves after …; serving this read from the database without caching it` (WARN) / `write-behind: waited … for queued saves …` (INFO) | a reload found that account's saves not yet in Postgres; benign unless constant |
| `status flush: could not write account <id> to redis, keeping its patches pending: …` (WARN, at most once a minute) | the status cache flush did not get the account's lock within 1 s; it retries |
| `cache: account <id> entry moved backwards (serial a -> b)` / `failed to count a write of account <id>, dropping its cache entry` (WARN) | cache protection: an older copy was refused, or Redis did not count a write and the entry was dropped (rebuilt from Postgres) |
| `jwt group sync: account <id> not read: …` / `jwt group sync: account <id> not saved (N user(s)): …` (ERRO) | IdP group changes from sign-ins could not be applied; they come back at the users' next sign-in (`25` §4) |
| `job <name>: another management instance is running it, skipping` (INFO) / `job <name>: job lock: …` (WARN) | background job single-flight through Postgres; normal with several instances (`02` §21) |
| `gRPC streams still ending after 20s` / `stopping with N request(s) still being served` (WARN) | a stop did not drain within 20 s; give the container a longer stop grace period |
| `peer <id> of account <id> was changed in place after it was published: its cached JSON is stale` (ERRO) | only with `NB_VERIFY_ENTRY_ENCODING=true`: a code defect in the cache encoding; report it (`12`) |
| `token signed with a key the IdP does not publish: …` (WARN) | a login token whose signing key is unknown at the configured key location; the client receives `invalid jwt token: … unable to find appropriate key` (§4.8). Points at the server's identity configuration, or at a token from another identity provider |
| `got an unhandled error: <reason>` (ERRO) | the reason behind a client-side `code = Internal desc = failed handling request` (§4.8); the only place the real text appears |
| `got a handler error: <message>` (ERRO for a `5xx` answer, **debug** for `4xx`) | the reason behind an API error response. At `info` you therefore see **only server-side failures**; refusals such as `401` `no valid authentication provided` / `token invalid`, `403` for an insufficient role, `404` for an unknown object or tenant, `409`/`412` validation refusals are **not logged** at that level — a customer's "the API returns an error" is not answered by the log unless debug is on. `412` with `Geo location database is not initialized` = geo database missing (see start-up WARN) |
| `JWT groups are enabled but no claim name is set` (ERRO) | Settings → Groups has JWT group sync on with an empty claim name; no groups are synced for anyone. Set the claim (`25` §4) or turn sync off |
| `failed sending SyncResponse rpc error: code = Unavailable desc = transport is closing` | the client disconnected while the server was pushing an update; benign |
| `failed to update sync cache for peer …: context canceled` / `failed to cache account in redis: context canceled` | request cancelled mid-flight (client went away); benign unless constant |
| `error when getting account <id> from the store: record not found` (ERRO), followed by an `account not found` answer | something referenced an account id that does not exist on this server (a token from another server, a stale integration, a deleted tenant) |
| `ai records from peer <id>: <err>` (WARN) | a device's AI session batch (usage or captured content) was refused or not stored; the client sends it again when the store failed |
| `ai usage: N endpoint record(s) dropped: not in a session of their user` (WARN) | a device sent records for a session that is not its user's (or, for a setup-key peer, not the peer's); they are dropped |
| `aidr observations from peer <id>: <err>` (WARN), `… N dropped: they name another user's AI session` | the device's behaviour batch was refused, or part of it named a session that is not its user's and was dropped |
| `auto migrate: …` / `failed creating Store` / `failed retrieving a new idp manager` / `unsupported store type` at start | fatal start-up problems — `03` §2 |
| `database encryption: …` | database encryption (`52-database-encryption.md`). INFO lines at start (`created data encryption key`, `encrypting <table> done, N rows in …`, `key … rewrapped from … key version …`) are expected; `key provider <name>: … (retrying in …)` is an unreachable key store; `a value of <table>.<column> does not decrypt and is returned as stored` and `another instance turned encryption on` need action — `52` §9 |
| `dropped table tools` / `dropped table discovered_tools` / `dropped table discovered_tool_calls`, `deleted N global guardrail row(s)`, `filter <id>: dropped N guardrail reference(s) that no longer exist`, `idx_events_account_timestamp created` — in the start sequence | the migration of the release that removed Edge Tools, discovered tools and the global guardrail catalogue, and that added an index on events. **Expected once**, at the first start after the upgrade; a filter line names a filter whose guardrail list was trimmed of ids that no longer exist. Not an error, whatever the level |

Because API refusals are not logged at `info` and server failures are, a healthy server
under load can look "all errors" at a glance while a misbehaving dashboard produces no
lines at all. Judge by *which* messages appear, not by the count, and switch to `debug`
(§5.5) to see the `4xx` reasons.

### 5.5 What `debug` and `trace` add

`--log-level debug` (in the management `command:`; restart the container) adds
`Login request from peer [<key>] [<ip>]` and `Sync request from peer [<key>] [<ip>]`,
the `NOOP:` and `FILTER_DIAG:` families and the tenant-resolution lines of §5.3,
`got a handler error: …` for every `4xx` API answer, `Error when validating JWT claims:
…` for every rejected dashboard token, update-stream open/close per peer, initial-sync
sizing with the map serial, which token path (JWT vs personal token) authenticated a
request, TURN credential refreshes per peer, `NOOP: peer <id>, its answer is unchanged at
serial N` (a periodic sync whose answer equals the last one sent is not resent),
`registered N peers of account <id> in one write` and `jwt group sync: account <id>, N
user(s) in one save`. Only `trace` adds the **per-request REST access log** and store
lock hold durations — use it for "who called what". **Lock waits over 100 ms are WARN**
(`write lock acquisition took …`, §5.4) and visible at `info`: start lock-contention
questions there. Debug output can carry tokens and keys: apply the
handling rule in §5.1 and return to `info` afterwards.

### 5.6 Signal server

Quiet by design. Start: `signal server version <v>`, `running without TLS` (TLS is
terminated in front of it), `running signal server: [::]:<port>`, `started Signal Service`.
Steady state produces two WARN lines: `peer [<key>] is already registered [new streamID N,
previous StreamID N]. Will override stream.` and `attempted to remove newer registered
stream of a peer … Ignoring.` — a peer reconnected before its old stream closed. In
bursts after network changes this is normal; **continuous** for one peer means that
device reconnects without pause (a restart loop or a flapping network — read its client
log), or two devices run with a copy of the same configuration and take turns. This is a
different fault from the client's `wrongly addressed message` (§4.5), which is about
network-map disagreement, although a flapping peer can produce both.

### 5.7 Gateway (clientless access)

One process, two kinds of lines. Its own lines start with `gateway:` (start, certificate,
binding, one `session vp-<n>-PROXY (<email>) ready|stopped: <reason>` per browser
session, refused credentials, device limits). Everything else comes from the sessions'
guests, which run the client engine: `connected to the Management Service stream`,
`Building network map`, `Posture check '<name>' FAILED at <check>`, and the other §4.5
families, read exactly like a client log but for many users at once. For every
policy a session fails, the guest logs `Posture check '<name>' FAILED at NetziloChecks`
and records a *Peer access blocked* event, usually with the reason `Endpoint checks cannot
be satisfied by a browser session`: expected for endpoint-gated policies. Tie a guest line to
a session by the session's peer address or FQDN in its `ready` line. Healthy start,
every line's meaning and the troubleshooting table: `43-clientless-access-gateway.md`
§10.1 and §11.

### 5.8 The AI Gateway (`netzilo-aigw`)

The AI Gateway is a separate binary on a host of the customer's, never part of
management: it is the same binary as the clientless-access gateway (§5.7) with the
LLM/MCP upstream built in, so its log mixes three prefixes with the lines of its own
peer engine. On Linux read it with `journalctl -u netzilo-aigw` (the binary logs to
stdout; `--log-file <path>` for a file); on macOS and Windows the service writes
`netzilo-aigw.log` in its data directory. The full line table, health endpoints and the
troubleshooting table are `references/27-ai-gateway.md` §9–§10; `27` §6 explains what a
refused caller saw.

**Healthy start** (observed order may vary):

```
gateway: data directory <dir>
gateway: version <v> starting in node mode (management <url>, egress public)
gateway: bound to account <account id>                                   ← the service token resolved the account
gateway: peer <name> connected (…)                                       ← the gateway's own peer logged in
aigw: agent gateway netzilo-aigw serving on http://127.0.0.1:<port> (data <dir>)   ← the built-in upstream is up
gateway ai: listening on tunnel <ip>:8447 (inside the tunnel, plain) → …   /   gateway ai: listening on http://[::]:8447 → …
gateway ai: policy ai-<hash>: N user(s) cached, N filter(s) held, N rule(s) loaded, N failed
gateway ai: providers <hash>: N provider(s) from management  /  … applied to the upstream as <name> (N model(s))
gateway ai: mcp <hash>: N server(s), N virtual MCP(s) from management  /  … applied to the upstream as /mcp/<slug> (<auth>, generation N)
```

`aigw: the agent gateway did not become healthy in 15s` in place of the `serving on`
line means the built-in upstream did not start and the process exits (`27` §10).

**The three prefixes:**

| Prefix | Who writes it | What it covers |
|---|---|---|
| `gateway:` | the gateway process | start, data directory, account binding, its peer, credential refusals at any door, the browser proxy (§5.7) |
| `aigw:` | the built-in LLM/MCP upstream | its start and health |
| `gateway ai:` | the AI door | listeners, policy (filters and guardrails), providers, MCP servers, identity at the door, refusals, usage upload |

Everything else comes from the gateway peer's own engine and reads like a client log (§4).

**`gateway ai:` families** (from `27` §9.2):

| Line | Meaning |
|---|---|
| `gateway ai: listener on :8447 serves plain HTTP: callers' tokens travel unencrypted (…)` | no certificate on a public door; a warning, not a refusal (`27` §5.1) |
| `gateway ai: no --service-pat: no rules will be loaded and callers on the tunnel cannot be identified` | misconfiguration; chat will be refused until a service token is given |
| `gateway ai: policy ai-<hash>: N user(s) cached, N filter(s) held, N rule(s) loaded, N failed` | gateway filters and guardrails loaded; `failed` counts guardrails that did not parse — fix their YAML (`28` §7) |
| `gateway ai: filters for user <id> peer <id>: […]` | which gateway filters a user received; the first thing to read for "the filter is not applying" to a gateway user (`29` §5.2) |
| `gateway ai: providers <hash>: N provider(s) from management` / `… applied to the upstream as <name> (N model(s))` | provider sync from Edge → Providers (`references/45-ai-gateway-providers-and-limits.md` §4 for its diagnosis) |
| `gateway ai: mcp <hash>: N server(s), N virtual MCP(s) from management` / `… applied to the upstream as /mcp/<slug> (<auth>, generation N)` / `… credential of <user> for /mcp/<slug> written to the upstream` / `… waits for a credential before it can be created` | MCP sync (`references/46-ai-gateway-mcp-servers-and-bundles.md` §8 for its diagnosis); the last form is normal for a per-user server nobody has connected yet |
| `gateway ai: cannot identify <addr>: <err>` / `… unattributed request from <addr> refused (N so far)` / `… passed through …` | identity at the door: the caller could not be mapped to a user; refused on the public door, passed through ungoverned on the tunnel door or with `--ai-allow-unattributed` |
| `gateway ai: N request(s) passed through unattributed` | at shutdown, the total of the previous row |
| `gateway: no data dir: the peer key is not persisted, every start registers a new peer` | the data directory is unusable; every restart creates a new peer until it is fixed |

**Refusal lines** — what the caller got, by line:

| Line | The caller saw |
|---|---|
| `gateway: credential refused at ai <host> for <ip>: <reason>` | 401 `a Netzilo credential is required`; also the activity **Credential refused at gateway** (`gateway.credential_refused`, door `ai`, reason `expired`, `unknown`, `no_user` or `not_in_account`) |
| `gateway ai: refused <model> for <user>: <reason>` | a model-access refusal (400 `type: netzilo_policy`, `no model is granted to this user`, `none of this user's filters grants a model` or `model X is not granted to this user`; gateways before October 2026 answered 403) or a limit refusal (429 / 402). The matching activity is `ai.blocked` with engine `policy` or `limit`, source `gateway` |
| no dedicated line in `27` §9.2 | a guardrail block or redaction: look in Activity for the `ai.*` event with source `gateway`; the caller got 400 `type: netzilo_policy` with the rule's reason (403 on gateways before October 2026), or an MCP tool result `Tool execution failed: Blocked by rule: <name>` |

**Usage lines** (`gateway ai: usage: …`, `27` §8): `N record(s) recovered from the
outbox` after a restart or a failed upload; `… kept, upload failed: …` while management is
unreachable or the token is refused (records are kept and retried); `… N record(s)
dropped: …` when the server rejected a batch as malformed. Successful uploads are logged at
debug level only, so a quiet log is the healthy state; usage missing from the dashboard
with none of these lines is the hourly snapshot (or the window's 15-minute build), not the
gateway — **Refresh** on Agentic Activity builds both now; Edge → Sessions reads
sessions live. A `kept, upload failed` with
HTTP 403 means the service token's user lacks the Admin role.

**Content lines** (`gateway ai: content: …`, `27` §8.1): `N call(s) kept, upload failed`
while management is unreachable (kept in memory and retried); `N call(s) dropped: …` when
the server refused a batch; `N call(s) dropped, the buffer is full` after 64 MB waited.
Calls lost this way show **Content not captured for this call** in the session's
trajectory; their usage is not affected.

---

## 6. Correlating client and server

| Key | Client | Server | Notes |
|---|---|---|---|
| **WireGuard public key** | full in `netzilo status -d` / `status.txt`; **prefix-truncated** in log lines | `peerID` bracket field on every peer RPC line; full in `Login/Sync request from peer [<key>]` at debug | the primary join. Survives anonymisation |
| Overlay IP / FQDN | `connection established … [<overlay-ip>]`, `loginToManagement DNS <fqdn>` | peer record via API | survive anonymisation |
| `requestID` | — | groups all lines of one request | server-only; never reaches the client |
| `accountID` | — | bracket field | get it from the server or API, then join on the key |
| Timestamps | local + offset | usually `Z` | convert to UTC; dashboard event times trail the client log by up to ~30 s because events are batched |
| AIDR `correlation_id`, `run_id`; `ai.*` event metadata `rule_name`, `filter_name`, `request_id`, `call_id`, `session_id` | `Buffered event: {…}` at debug | dashboard event metadata; `/api/aidr/*` (sessions, graph, observations, detections) | joins a dashboard row to the client line that produced it. For a gateway verdict the event's `source` is `gateway` and the join is the gateway's own log (§5.8), not a client log |

Procedure: take the affected device's public key from `netzilo status -d`; on the
server `grep '<first-20-chars>' mgmt.log`; convert the client's failing timestamp to UTC
and read the server lines within ±1 minute; on the client grep the key prefix and the
overlay IP around the same UTC time.

---

## 7. Worked readings (from real logs, identifiers replaced)

**A. "The VPN keeps dropping" on a laptop.** Template profile: 18× `Network monitor:
default route changed`, 18× `detected network change, restarting engine`, 37× `stopped
Netzilo Engine`, and each cycle ends in both `READY` lines within two seconds. Reading:
the device changes networks often (Wi-Fi/dock/sleep); the client restarts cleanly every
time. Not a fault — the user is seeing the reconnect. Only escalate if a cycle fails to
reach `READY`.

**B. `Failed to resolve host <management-domain>` followed by `no such host` for the
dashboard domain too.** Both names failing at the same second, followed by `default route
changed`, then a restart cycle ending in `READY`: the host lost DNS during a network
transition. Benign. If it persisted with a stable network it would be the device's
resolver.

**C. `wrongly addressed message <key>` every ~42 seconds for hours,** with the signal
server showing `peer [<key>] is already registered … Will override stream` for the same
key over the same period. Reading: the key is the *sender*. That device reconnects to
signal without pause and, on every reconnect, offers a connection to this device — which
does not have it in its own network map, so the offer is refused. Two things to check,
in this order: the sender's client log for why it restarts (network flapping, a crash
loop, or two machines running a copied configuration and taking turns), and the two
devices' policies and posture checks for why only one side lists the other (`20` §6). A
re-login on the receiving device changes nothing.

**D. "I cannot reach host X" and the log shows `Posture check 'Enterprise Browser'
FAILED`, `Posture check 'Enforce Workspace' FAILED`, `Policy evaluation complete: 1
connectable peers found`.** Reading: the device fails two posture checks attached to the
policies that would have allowed X; only one peer remains connectable. Not connectivity
— policy design (`21` §5, `20` §6).

**E. `WSS ListenAndServeTLS() failed: … bind: address already in use` at boot, ten times
across restarts.** Reading: something else owns 41337 whenever the daemon starts —
typically a leftover daemon or a developer tool. The tunnel works; the browser extension
channel does not. Find the holder (`lsof -i :41337`).

**F. Management log: 500+ `failed logging in peer … no peer auth method provided` per
12 h, spread across many keys.** Reading: stale clients (uninstalled without logout,
deleted peers still running) knocking. Noise. If one key dominates, that device needs
re-enrolment; nothing to do server-side.

---

## 8. When the log does not explain it

If the sequence stops in an unexpected place, or the same failing line repeats with no
cause in either log, raise verbosity (§4.7, §5.5), reproduce within one daemon lifetime,
and collect per `12-escalation-package.md`. State in the summary which template you
consider the first anomaly, with its UTC time and the peer key prefix.
