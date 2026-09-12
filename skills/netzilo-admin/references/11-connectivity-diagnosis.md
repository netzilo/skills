---
id: '11'
title: Netzilo — End-to-End Connectivity Diagnosis ("Host X is unreachable")
requires:
- api
- client-device
- server-shell
executable_on:
- netzilo-harness
- human-operator
chars: 37482
sections:
- id: '0'
  title: Classify the target (2 minutes)
  chars: 1827
- id: '1'
  title: Is the Netzilo layer up on both ends?
  chars: 1879
- id: '2'
  title: Can A and the remote peer see each other?
  chars: 3678
- id: '3'
  title: Does policy allow it? (resolve it, don't eyeball it)
  chars: 4007
- id: '4'
  title: Is the route correct and delivered? (routed hosts and exit nodes)
  chars: 2740
- id: '5'
  title: Verify the routing peer itself (run on R)
  chars: 3078
- id: '6'
  title: Name resolution
  chars: 2896
- id: '7'
  title: Server-side checks (self-hosted only)
  chars: 928
- id: '8'
  title: 'A probe peer from your own shell: `netzilo up -F -U` and its SOCKS5 proxy'
  chars: 3982
- id: '9'
  title: Report template
  chars: 1262
- id: '10'
  title: 'Through the gateway or the reverse proxy: session peer to target'
  chars: 8963
---
# Netzilo — End-to-End Connectivity Diagnosis ("Host X is unreachable")

> **Running this from the agent.** The device-side steps of this procedure (§1, §2, §4, §6)
> can be executed on the affected peer through the device tools — `diag.route_match`
> answers "does traffic to X go through Netzilo on this device" in one call, `diag.dns`
> resolves X the way the tunnel would, `diag.status {full: true}` shows direct-or-relayed
> per peer, and `diag.probe` tests the port from the device. The routing-peer checks in §5
> can run the same way on R. Playbook with stop conditions and OS branches:
> `references/38-device-diagnosis-method.md` §4.2; each tool's arguments and output:
> `references/37-device-tool-reference.md`. Device tools reach a device only over its live
> management connection: a device whose management or signal is down, or whose login has
> expired, shows offline, and for it every step here is by hand or from the API.

**How access is decided.** A current client receives from management the policies,
groups, peers, routes and posture checks that concern it and computes on the device which
peers it may connect to. The initiating side enforces; the receiving side accepts. When A
fails a posture check, the peers and routes that policy would give it simply disappear
from A: nothing on A says "denied". The API tells you what policy *should* allow (§3);
A's `netzilo status -d` and its log tell you what A *computed* (`Policy evaluation
complete: N connectable peers found`, `❌ Posture check '<name>' (ID=…) FAILED`).

**Audience:** an AI operator who has been told "device A cannot reach host X over
Netzilo" and must find the reason with evidence, not guesses. This runbook is the
procedure; `07-client-troubleshooting.md` and `08-network-administration.md` hold the
per-component detail it points to. Work top to bottom; stop at the first failing check
and fix it before continuing.

You will need: shell access to device **A** (source), the admin API token established in `SKILL.md`
(`09-api-and-automation.md` §1), and — when X is behind a route — shell access to the
routing peer **R**. Ask for the exact target: IP or name, port/protocol, and what "fails"
means (timeout, refused, DNS error, TLS error).

---

## 0. Classify the target (2 minutes)

| X is… | Path | Decisive checks |
|---|---|---|
| another Netzilo peer (`100.64.0.0/10` address or `<name>.netzilo.network`) | A ⇄ X directly (WireGuard, P2P or relayed) | §1, §2, §3 |
| a host in a LAN/VPC published by a **route** (private IP or a domain route) | A → routing peer R → X | §1, §2 (A→R), §4, §5 |
| an Internet host through an **exit node** | A → exit node R → Internet | §1, §2, §4 (with `0.0.0.0/0`), §5 |
| a DNS name that does not resolve | any of the above | §6 first |

Get the facts from A:

```bash
netzilo status -d                      # management/signal/relays, peers, routes
netzilo routes list                    # routes A currently holds and which are selected
getent hosts X ; dig +short X          # what X resolves to on A
ip route get <X-ip>                    # Linux: which interface A would use (expect wt0)
```

If `ip route get` does not choose `wt0` (macOS: `route -n get <X-ip>` → `utun100`;
Windows: `Find-NetRoute -RemoteIPAddress <X-ip>` → the `wt0` adapter), the problem is on
A: no route (§4) or a conflicting local route. On Linux Netzilo's routes live in table
7120 (`netzilo`), and policy rule 100 (`lookup main suppress_prefixlength 0`) is
consulted before rule 110 (`not fwmark 0x1bd00 lookup netzilo`), so **any main-table
route covering X other than the default route wins**, however broad (`ip route show
table all | grep <prefix>`, `ip rule`). On macOS and Windows an identical local prefix
makes the client skip its own route, logged as `Skipping adding a new route for network …
because it already exists`. The typical case is a home LAN numbered like the office
route.

A peer's own Netzilo IP needs no route: `netzilo routes list` and `diag.route_match` do
not list it, and that says nothing about peer-to-peer traffic.

---

## 1. Is the Netzilo layer up on both ends?

**A is the customer's device.** Every command in this file runs on their device, their
routing peer or their server, through them or through access they granted. Your own
machine's client is not A unless the customer enrolled it as a test peer (`SKILL.md`).

On A (`netzilo status -d`):

- `Management: Connected` and `Signal: Connected` — otherwise `07` §4 first; nothing
  below will work. Management and signal both use TCP 443. When gRPC over HTTP/2 is
  broken on the path, the client falls back to WebSocket by itself (`grpc: connected to …
  via WebSocket fallback` in the log is a success). A TLS-inspecting proxy shows as an
  `x509: certificate signed by unknown authority` error (`07` §9).
- `Relays: n/m Available` with at least one available — otherwise only direct P2P can
  work; fix relay reachability (`07` §4, `03` §4 for self-hosted, where the relay is
  coturn on UDP 3478 for STUN/TURN and TCP 5349 for TURNS).
- `Daemon status: NeedsLogin` → session expired. Management answers `peer login has
  expired, please log in once more`, and the client stops retrying until the person runs
  `netzilo up` or presses Connect in the app (`07` §2). Device tools cannot reach it in
  this state.

On the other end (X if it is a peer, R if it is a routing peer): same checks. If you
cannot log in there, the API and dashboard tell you: `GET /api/peers` → `connected`,
`last_seen`, `login_expired`; in the dashboard, Peers → search the name → green dot =
online; "Login required" badge = expired session. An expired or offline remote looks the
same from A: Disconnected, with no flag of its own. Do not rely on peer approval to hold
a device off the network; to keep a device out, block its user or delete the peer. An
**offline routing peer** is the single most common cause of "the whole office network
disappeared".

---

## 2. Can A and the remote peer see each other?

On A, find the remote peer (X, or R for routed traffic) in `netzilo status -d`:

| Observation | Meaning | Action |
|---|---|---|
| Peer **not listed** | A's map does not include it: no enabled policy connects A's groups with the peer's groups, A fails a posture check that policy carries, or the peer's login has expired | §3; on A grep the log for `Posture check .* FAILED` |
| `Status: Disconnected`, handshake `-` | listed but no tunnel established | read A's log for the peer's WireGuard public key (the table below); compare `Relays` on both; check `Last connection update`; run `netzilo debug for 3m -A` on A while retrying |
| `Status: Connected`, `Connection type: Relayed` | works but via TURN | acceptable; if throughput is the complaint, open outbound UDP on both networks or set `--external-ip-map` on servers behind 1:1 NAT |
| `Connected`, but nothing passes either way; `Quantum resistance: false (connection won't work without a permissive mode)` | one side runs Rosenpass in strict mode, the other does not run it; A's log has `remote peer with public key … does not support rosenpass` | permissive mode on the strict side, or enable Rosenpass on both |
| `Connected`, `Last WireGuard handshake` older than 3 minutes | stale tunnel: a healthy one re-handshakes about every 2 minutes plus a 25 s keepalive, so up to about 2.5 minutes is normal | `netzilo down` then `netzilo up` on A; `netzilo refresh` only requests a sync and does not rebuild existing tunnels |
| `Connected`, handshake recent, but `ping <peer-netzilo-ip>` fails | policy allows the connection but not ICMP, or the peer's OS firewall drops it | check the rule protocol (ALL or ICMP needed for ping); test the real port instead: `nc -vz -w3 <ip> <port>` |
| `Connected`, ping OK, port refused/timeouts | policy port list or target service | `nc -vz`; §3 ports; on X `ss -ltnp` to confirm the service listens on all interfaces, and X's own firewall |

**Why a listed peer stays Disconnected.** Connection lines in the client log are keyed by
the peer's WireGuard public key (`netzilo status -d` shows it), not by IP or name; search
for a prefix of it.

| A's log for that key | Reading | Next |
|---|---|---|
| `failed to establish connection to peer <key>: connection to peer <key> timed out after 3…s` (30–45 s) | the remote never answered the offer: offline, login expired, signal down there, or it does not have A in its map | the remote's `connected` / `login_expired` in the API, then `netzilo status -d` on the remote |
| `peer <key> ICE connection state changed to Failed - connection lost`, then `disconnected from peer <key>` | offers were exchanged but no usable path exists, including the relay: UDP blocked and TURN unreachable on at least one side | `Relays` on both ends; `07` §4 |
| `error while handling message of Peer [key: <key>] … wrongly addressed message <key>`, then `Auto-sync triggered for unknown peer` | the sender (`<key>`) has A in its map; A does not have the sender. The two sides see policy differently, typically A is the source and fails posture | §3 with posture; A's `Posture check .* FAILED` lines |

**After a network change** (Wi-Fi switch, sleep, docking): on macOS and Windows the
client's network monitor restarts the connection on an interface change. On Linux it is
off by default and each peer recovers when ICE fails and reconnects, which can take tens
of seconds.

A quick two-sided test: on X run `sudo tcpdump -ni wt0 host <A-netzilo-ip>` (macOS
`utun100`) while A connects. Packets arriving on X but no reply → X's service/OS
firewall. No packets arriving → tunnel or policy on A's side.

---

## 3. Does policy allow it? (resolve it, don't eyeball it)

Policies are allow-only, evaluated between **groups**; both A and the destination must
be in groups covered by an **enabled** policy/rule with a matching protocol and port,
and every posture check attached to that policy must pass for A.

Dashboard: Peers → A → **Assigned Groups**; same for the destination peer; Network →
Policies → filter Sources/Destinations by those groups. API (faster and exact):

```bash
export NZ_URL=https://<domain>/api NZ_TOKEN=nzl_...
nz() { curl -sS -H "Authorization: Token $NZ_TOKEN" -H 'Accept: application/json' "$NZ_URL$1" "${@:2}"; }
A=$(nz /peers | jq -r '.[] | select(.name=="<A-name>") | .id')
B=$(nz /peers | jq -r '.[] | select(.name=="<X-or-R-name>") | .id')
nz /groups > /tmp/g.json
GA=$(jq -r --arg p "$A" '[.[] | select(.peers[]?.id==$p) | .id] | @json' /tmp/g.json)
GB=$(jq -r --arg p "$B" '[.[] | select(.peers[]?.id==$p) | .id] | @json' /tmp/g.json)
echo "A groups: $(jq -r --arg p "$A" '[.[] | select(.peers[]?.id==$p) | .name] | join(",")' /tmp/g.json)"
echo "B groups: $(jq -r --arg p "$B" '[.[] | select(.peers[]?.id==$p) | .name] | join(",")' /tmp/g.json)"
nz /policies | jq --argjson ga "$GA" --argjson gb "$GB" '
  .[] | select(.enabled) | . as $p | .rules[] | select(.enabled)
  | select( (any(.sources[]; IN($ga[])) and any(.destinations[]; IN($gb[])))
         or (.bidirectional and any(.sources[]; IN($gb[])) and any(.destinations[]; IN($ga[]))) )
  | {policy:$p.name, rule:.name, protocol, bidirectional, ports, port_ranges, allowed_routes, posture:$p.source_posture_checks, any_check_must_pass:$p.any_check_must_pass}'
```

The query prints every enabled rule where at least one of A's groups is a source and at
least one of the destination peer's groups is a destination (or the reverse for
bidirectional rules). Interpretation:

- **No rule printed** → this is the cause. Either add A/destination to the right groups
  or create a policy (`08` §4). Group membership and policy permission are separate:
  every peer is always in `All`, but membership grants nothing by itself. Access comes
  only from an enabled policy that names the group, such as the `Default` policy
  (`All → All`) while it exists and is enabled.
- Rule printed but **protocol/ports** exclude the traffic (e.g. TCP 443 only, user tries
  SSH) → extend ports or add a rule. One-way TCP/UDP rules need explicit ports.
- Rule printed with **posture checks** → check A against each (`nz /posture-checks/<id>`).
  The evidence is on A: its log has `❌ Posture check '<name>' (ID=<id>) FAILED` and
  `Posture check '<name>' FAILED at <check type>` for the check it fails, and the peer
  (or the route whose routing peer it is) is missing from `netzilo status -d`. The
  account may also record the evaluation naming A:
  `nz "/events/paginated?limit=50&code=policy.evaluation&code=peer.access.blocked&q=<A-name>" | jq '.events[] | {timestamp,meta}'`
  — on current clients `meta.not_applied[]` names the policy, the failing check and the
  reason (sent only when the outcome changes); on older clients `peer.access.blocked`
  does, recorded only while a destination peer is connected. No event proves nothing.
- Tunnel failures between A and B on current clients: `code=peer.tunnel.failed&q=<A-name>`
  — `reason` `peer_offline` (B not connected), `timeout`, `ice_failed` (NAT/relay, §5) or
  `signal_unavailable` (A cannot reach signal).
- Rule has **`allowed_routes`** → routed destinations must fall inside those CIDRs (§4).
- Policy just changed → peers pick up changes within ~30 s; `netzilo refresh` on A
  requests a sync at once.

Direction reminder: the initiating side enforces the rule and the receiving side
accepts, so after a policy or posture fix the change must reach **A** (check `netzilo
status` on A shows the peer listed). The two ends can disagree: a destination lists A
even while A, failing posture, does not list it; A's log then shows `wrongly addressed
message <destination key>` (§2).

---

## 4. Is the route correct and delivered? (routed hosts and exit nodes)

Dashboard: Network → Routes → the network containing X's prefix (or `0.0.0.0/0` for
exit nodes). API: `nz /routes | jq '.[] | {network_id,network,domains,peer,peer_groups,groups,access_control_groups,enabled,metric,masquerade}'`.

Checklist:

1. **Route enabled** and its **network/domains** actually contain X's IP (a `/24` that
   does not cover X is a frequent miss).
2. **Distribution groups** include a group A belongs to → A must show the route in
   `netzilo routes list` (`Status: Selected`). If A does not see it: A not in the group,
   route disabled, A fails a posture check or has no policy to the routing peer (routes
   whose routing peer A may not connect to are withheld, §3), or another route with the
   same prefix is selected — `netzilo routes select <id>`.
3. **Routing peer R** (or a peer in the routing group) is **Linux**, **online**, and
   **connected to A** (§2 with R as the remote peer). *Selected* is only A's choice: with
   no routing peer connected the route is removed from A's OS and traffic to X falls back
   to A's own default route (for an exit node, A quietly uses its local internet). A's log
   says so: `The network [<id>] has not been assigned a routing peer as no peers from the
   list [...] are currently connected`; when one is picked, `New chosen route is <id> with
   peer <key> …`. With HA, at least one routing peer must be connected; `netzilo status
   -d` on A shows `Routes:` per peer, which is the peer carrying each network right now.
4. **Policy A → R** exists (§3 with B = R) for the protocol/ports of the traffic to X.
   Routed traffic is checked against the policy between A's group and R's group; if the
   rule carries `allowed_routes`, X must be inside one of them. If the route has
   **Policy Groups** (`access_control_groups`), the rule must reference that group.
5. **Masquerade**: on unless X's network has a return route to `100.64.0.0/10` via R.
   With masquerade **off** and no return route, packets reach X but replies never come
   back (tcpdump on R shows requests only).
6. **Metric / HA**: two networks with overlapping prefixes → the lower metric wins;
   `netzilo routes list` on A shows which is selected. A's log shows `Prefix [<cidr>] is
   already routed by peer [<key>]. HA routing disabled` when two networks cover the same
   prefix.
7. **Local route conflict on A**: §0 (`ip route get`, `route -n get`, `Find-NetRoute`).
8. **Exit node not applied on A**: `doesn't support default routes … skipping this
   prefix` in A's log means A does not program default routes in its current mode (an
   older client, or `NB_DISABLE_CUSTOM_ROUTING=true` in its service environment).

---

## 5. Verify the routing peer itself (run on R)

```bash
netzilo status -d | head -20                 # R connected; A listed as a connected peer
sysctl net.ipv4.ip_forward                   # must be 1 (the client sets it)
ip route get <X-ip>                          # must exit via R's LAN/VPC interface, not wt0
ping -c2 <X-ip>; nc -vz -w3 <X-ip> <port>    # R itself must reach X
ip rule show | grep -i netzilo               # fwmark rule (priority 110) → table 7120
ip route show table 7120                     # Netzilo routes on R
```

Firewall rules the client installs on R (inspect, do not edit by hand):

```bash
sudo nft list table inet netzilo              # nftables backend
#   chains: netzilo-acl-input-rules / -output-rules (policies for R itself),
#           netzilo-rt-fwd (allowed forwarded traffic), netzilo-rt-nat (masquerade)
sudo iptables -S | grep -i NETZILO            # iptables backend
#   chains: NETZILO-ACL-INPUT, NETZILO-ACL-OUTPUT, NETZILO-RT-FWD, NETZILO-RT-NAT
sudo iptables -t nat -S NETZILO-RT-NAT        # MASQUERADE for the routed network when masquerade is on
```

Absence of `netzilo-rt-fwd` / `NETZILO-RT-FWD` rules for X's prefix means R has not
received the route (or is not the selected router) — go back to §4. Presence of the
rules but no traffic → look at the packets:

```bash
sudo tcpdump -ni wt0 host <A-netzilo-ip> and host <X-ip>     # arriving from A?
sudo tcpdump -ni <lan-iface> host <X-ip>                    # forwarded to X? replies?
sudo conntrack -L 2>/dev/null | grep <X-ip>                 # NAT state (if conntrack installed)
```

| tcpdump result | Cause | Fix |
|---|---|---|
| nothing on `wt0` | A is not sending via R (route not selected on A, or policy A→R blocks) | §4.2, §3 |
| on `wt0` but nothing on LAN interface | forwarding blocked: `ip_forward=0`, another host firewall (ufw/firewalld default `FORWARD DROP`), or `netzilo-rt-fwd` lacks the prefix | `sysctl -w net.ipv4.ip_forward=1`; allow forwarding in the host firewall (`ufw route allow in on wt0 out on <lan>`; firewalld `--add-masquerade`/zone forward); check §4 |
| out to LAN, no reply | X's own firewall, X's security group/NSG does not allow R's IP, or masquerade off without return route | fix X's firewall/SG (source = R's LAN IP, or `100.64.0.0/10` if masquerade off); enable masquerade |
| reply reaches R but not A | asymmetric routing on R (multiple interfaces), `rp_filter` | `NB_USE_LEGACY_ROUTING=true` in the service environment, or `sysctl net.ipv4.conf.all.rp_filter=2` |
| ICMP works, TCP does not | MTU/fragmentation on the LAN path or a middlebox | try `ping -M do -s 1200 <X-ip>` from R; lower MTU on the LAN hop; Netzilo tunnel MTU is fixed at 1280 |

Cloud specifics for R: the instance's **security group / NSG must allow egress to X**
and X's group must allow ingress from R's private IP (or the whole subnet). For traffic
to other VPCs/subnets the VPC route tables must route R's subnet ↔ X's subnet. For
exit nodes R needs a public egress path (NAT gateway or public IP) and the SG must allow
outbound Internet.

---

## 6. Name resolution

```bash
# on A
netzilo status | grep Nameservers          # n/m Available
getent hosts <peer>.netzilo.network        # peer names must resolve to 100.64.x.y
getent hosts <internal-name>               # names behind a private DNS server
```

| Symptom | Cause | Fix |
|---|---|---|
| peer names do not resolve | Netzilo resolver not installed on A (backend problem); on Linux in resolvconf or file mode with no primary nameserver group, the log has `unable to configure DNS for this peer using file manager without a nameserver group with all domains configured` | `07` §6; add a primary group (no match domains) for A's groups |
| private names do not resolve | no nameserver group distributed to A's groups, or the DNS server is itself behind a route (needs route + policy allowing UDP/TCP 53 A → R) | Network → DNS → Servers tab: distribution groups; add route/policy for the resolver |
| match-domain resolver ignored | A's DNS manager cannot do match domains: on Linux, resolvconf or direct-file mode (`System DNS manager discovered: <x>` in the log); on Windows, a GPO-pushed NRPT policy overriding local rules (`Get-DnsClientNrptPolicy`) | add a primary (no match domains) nameserver group for `All`; on Linux move the host to systemd-resolved or NetworkManager |
| name resolves to a public IP while a private one is expected | split-horizon: match domain missing or wrong; or the group was deactivated after upstream timeouts (next row) | add the domain to the nameserver group's Match Domains |
| lookups take ~15–45 s, or work intermittently | each upstream gets 15 s; after 5 failures the group is deactivated (`all queries to the upstream nameservers failed with timeout`), its domains leave the host configuration, and a primary group stops being the catch-all, until `upstreams … are responsive again` | make the upstream reachable through the tunnel (route + policy for port 53) |
| the name resolves correctly but one browser dials port 443 for a plain-HTTP site (`<name>:443 … connection was refused` in the client or guest log), and the IP works | the browser pinned the name to HTTPS (HSTS or a cached redirect), usually after a public wildcard record for the internal domain answered for it over HTTPS | the one-site reset in that browser and the DNS record: `43-clientless-access-gateway.md` §11.3a |
| domain route not applied | domain routes are resolved on A through the host resolver about every minute; the resolved IPs must be routable through R; `Failed to resolve domains for route [<id>]` in A's log | wait / `netzilo refresh`; check "Keep Routes" |

Testing peer names from the agent: `diag.dns` without `server` asks the nameserver
group's upstream, which does not know peer names or custom zones; pass the address from
the `DNS loopback listener started on <addr>` log line as `server` instead
(`38-device-diagnosis-method.md` §4.3).

---

## 7. Server-side checks (self-hosted only)

If many peers are affected at once, or §1 fails for everyone. For signal and STUN/TURN
specifically — the components that decide whether two peers can find each other and
whether a relayed path exists — use `03-server-troubleshooting.md` §4a, which tests each
in isolation. Quick first pass:

```bash
# on the server
C=$( [ -f /opt/netzilo/run/docker-compose.yml ] && echo /opt/netzilo/run || echo /opt/netzilo ); cd "$C"
sudo docker compose ps                                   # management, signal, coturn up?
sudo docker compose logs --tail=100 management | grep -iE "error|warn" | tail -20
sudo ss -lunp | grep -E ':3478|:5349'                    # relay listening
```

Then `03-server-troubleshooting.md` §4. Relay outages turn every non-P2P connection
into `Disconnected`; management outages stop policy/route updates but existing tunnels
keep working until keys rotate.

---

## 8. A probe peer from your own shell: `netzilo up -F -U` and its SOCKS5 proxy

When you have a shell with the `netzilo` binary but no running client you may use — or you
want a test that touches nothing on the host — start a throwaway peer in the foreground in
userspace mode. It answers "can a Netzilo peer in these groups reach X on this port" in
under a minute, without a TUN device, routes, or changes to the host's DNS.

`-F` (`--foreground-mode`) runs the engine in this process instead of a daemon; Ctrl-C stops
it. `-U` (`--userspace-mode`) uses the userspace TCP/IP stack: the peer's only way in is a
**local SOCKS5 proxy on `127.0.0.1`**. Run as a normal user, the client uses userspace mode
even without `-U`. Always choose the port yourself with `--socks5-port`: `netzilo status`
does not show it, and a run that is not root otherwise listens on a per-user port derived
from the home directory, not on `41339`. `NB_SOCKS5_LISTENER_PORT` overrides the flag.

```sh
D=$(mktemp -d)   # its own config, log and socket path, so a running client on this host is untouched
netzilo up -F -U -l debug --socks5-port 1080 \
  --management-url https://srv.netzilo.com:443 --pat "$NETZILOPAT" \
  --config "$D/config.json" --log-file console --daemon-addr "unix://$D/daemon.sock" > "$D/probe.log" 2>&1 &
tail -f "$D/probe.log"    # keep this open for the whole test, in a second shell if you have one
# A second probe on the same host also needs --wireguard-port 51821 (any free port).
```

**The log is the only view into a foreground client.** It has no daemon, so `netzilo status`
cannot see it, and nothing else reports what it is doing. Always run it with `-l debug`
(`--log-level debug`) and keep reading the log while you test: enrolment, the connection
to management and each peer connection are recorded there and nowhere else. At debug level
each connection through the proxy logs its path — `Dial Netzilo Route <addr>` went into
the tunnel, `Dial System Route <addr>` left through the host's own network (the
destination is not a Netzilo address or route), and `failed to dial via Netzilo route`
names the error. It is up when the log shows `Netzilo engine started, FQDN: … the
IP is: …` (`grep -m1 'engine started' "$D/probe.log"`). When a request through the proxy
fails, read the lines it produced before drawing a conclusion. Then send traffic through
the proxy. Use the **`socks5h`** form so
the proxy resolves names through Netzilo DNS; plain `socks5` resolves on the host, whose
resolver knows no Netzilo names.

```sh
curl -sv --socks5-hostname 127.0.0.1:1080 http://db-proxy.netzilo.network:8080/  # HTTP(S)
curl -sv -x socks5h://127.0.0.1:1080 https://10.20.5.7/                            # same, proxy URL form
nc -vz -X 5 -x 127.0.0.1:1080 10.20.5.7 5432                                      # any TCP port (OpenBSD nc)
ssh -o ProxyCommand='nc -X 5 -x 127.0.0.1:1080 %h %p' admin@10.20.5.7              # SSH through it
ALL_PROXY=socks5h://127.0.0.1:1080 some-cli ...                                    # tools that honour ALL_PROXY
```

Read the result the way §3 and §4 read policy and routes:

- **The probe is its own peer.** It registers in the account with the groups its PAT's user
  or its setup key gives it, and policy applies to it, not to the affected device. A
  success proves the path works *for a peer in those groups*; compare its groups with
  device A's before you call A's problem solved. A failure where A's groups would pass is
  a policy finding about the probe, not about A.
- **It tests the Netzilo path only.** Routed destinations (§4) and exit nodes apply to it
  like any peer. Destinations outside Netzilo leave through the host's own network.
- **TCP through SOCKS5 only.** `ping` does not go through a SOCKS5 proxy; test a port.
- **Clean up.** Stop it with Ctrl-C (`kill %1`) and delete `$D`. If the peer stays listed
  in the dashboard, remove it (`DELETE /api/peers/{id}`) so it does not linger in the
  account's groups.

## 9. Report template

State the classification (§0), then the first failing check and its evidence, e.g.:

> A (`laptop-jane`, groups `developers`) → X `10.20.5.7:5432` via route `dc-1`
> (`10.20.0.0/16`, routing peer `dc-router-1`, masquerade on). A and `dc-router-1` are
> connected P2P. Policy `dev-to-dc` allows TCP 5432 `developers → dc-routers`. On
> `dc-router-1`, tcpdump shows SYNs leaving `ens5` to 10.20.5.7 with no reply; the
> database host's security group only permits `10.20.1.0/24`. Fix: allow `10.20.9.15/32`
> (router's private IP) on port 5432 in that security group.

Always include the commands you ran and their output, what you changed, and how to
revert it. Label each finding as observation, hypothesis, confirmed cause or verified
recovery, and name what corroborates it (`38-device-diagnosis-method.md` §2). Common
premature conclusions: high latency on a direct connection does not by itself exclude
Netzilo; two events at the same time are not yet cause and effect; two resolvers that
disagree do not prove the client's DNS is missing; a route lookup that misses does not
exclude direct peer traffic. An HTTP endpoint that answers with an expected 401 is
reachable; only a connection failure (refused, timeout, TLS error) is not.

## 10. Through the gateway or the reverse proxy: session peer to target

A browser behind the clientless gateway (`43-clientless-access-gateway.md`) or a user of a
published application (`44-published-applications.md`) reaches a target through a
**session peer**: `vp-<n>-PROXY` (gateway; one per user and browser) or `vp-<n>-RPROXY`
(reverse proxy; one per user). It is an ordinary peer of the user's account, with the
user's groups, but it runs inside the gateway or reverse-proxy process: there is no shell
and no `netzilo status` for it, and its log lines are in that container's log, mixed with
every other session's. In the sections above it is **A**; the target, or the routing peer
in front of it, is the remote side. Work in this order and stop at the first finding.

### 10.1 Reproduce it without a browser

Through the gateway, any label other than the extension's (`netzilo`) needs no posture
assertion; the first request starts a session (5–15 s), later ones take milliseconds:

```bash
export TOKEN=nzl_...   # the affected user's PAT or a fresh identity-provider token; never into a ticket
for i in 1 2 3; do
  curl -sS -o /dev/null -w '%{http_code} %{time_total}s\n' -m 40 \
    --proxy "https://<gateway>:8443" --proxy-user "diag:$TOKEN" "http://<target>:<port>/"
done
```

This starts a session of its own for that user (label `diag`), apart from the browser's;
it ends after the idle timeout. Through the reverse proxy: `44-published-applications.md`
§11.1 with the user's token. `unset TOKEN` afterwards.

| Answer | Meaning | Next |
|---|---|---|
| `200` (or the target's own status) | the path works for this user now | if the browser still fails, it is the browser's session or the extension (`43` §11.2–11.4) |
| `407` / `401` | the credential was refused | not connectivity: `43` §11.3, `44` §11.2 |
| `403` from the gateway | nothing routes the address for the user (a current gateway waits up to 20 s for a new session's route first) | §3 and §4 with the **user's** groups |
| `503` (`Connecting`, `Retry-After`) | the session or its route is not up yet | §10.3, §10.4 |
| `504` after about 20 s, or a timeout | the route exists, the connection to the target or its routing peer never completed | §10.3, then §10.4 |
| `502` | the target or routing peer refused the connection | §5 on the routing peer, then the target itself |

### 10.2 Find the session peer

The container logs one `ready` line per session start:

```bash
# compose
sudo docker compose logs --since 2h gateway       | grep -E 'session vp-[0-9]+-PROXY \(<email>\) ready'
sudo docker compose logs --since 2h reverse-proxy | grep -E 'session vp-[0-9]+-RPROXY \(<email>\) ready'
# Kubernetes
kubectl logs deploy/net-gateway --since=2h       | grep -E '\(<email>\) ready'
kubectl logs deploy/net-reverse-proxy --since=2h | grep -E '\(<email>\) ready'
# e.g. gateway: session vp-8-RPROXY (sarah@example.com) ready: peer 100.95.91.242/16 vp-8-rproxy.netzilo.network, …
```

Then its state at management (`connected`, `login_expired`, `last_login`, `groups`):

```bash
curl -sS -H "Authorization: Token $ADMIN_TOKEN" https://<api-host>/api/peers \
  | jq '.[] | select(.name=="vp-8-RPROXY") | {id, ip, dns_label, connected, login_expired, last_login, groups: [.groups[].name]}'
```

The API does not show peer keys; the logs on both sides name peers by WireGuard public
key. A host prints its own with `sudo netzilo status --json | jq -r .publicKey`; another
peer's key is in `sudo netzilo status -d` under its IP.

### 10.3 Read the session side (the gateway or reverse-proxy log)

```bash
sudo docker compose logs --since 30m <gateway|reverse-proxy> 2>&1 \
  | grep -E 'level=(warning|error)' | sed -E 's/time="[^"]*"//' | sort | uniq -c | sort -rn | head -20
```

| Line | Meaning | Next |
|---|---|---|
| `The network [<prefix>] has not been assigned a routing peer as no peers from the list [<key>] are currently connected` | the session has the route; its routing peer is not connected yet | normal for a few seconds after the session starts; persisting: §10.4 on that routing peer |
| `failed to dial via Netzilo route <name>:<port>: context deadline exceeded` | a request waited for that route and gave up | §10.4 |
| `failed to establish connection to peer <key>: connection to peer <key> timed out after 37.039s`, repeating every ~38 s for the **same** key | the session keeps offering a connection to that peer and gets no answer | §10.4 on the host whose `publicKey` is `<key>`: usually it does not know the session peer |
| `destination is not routable through the tunnel` (debug) or `403` | no route or policy gives the user's groups this address | §3, §4 |
| `Route ACL check for <ip> … drop=true` (debug) | the session's policy dropped it | §3; activity *Peer access blocked* names the check |
| `failed to login to Management Service: … peer login has expired`, then `peer has been successfully registered` | the session peer's login had expired and was renewed | expected after Expire All Logins or a login expiry; if the target still does not answer: §10.5 |
| `gRPC Signal connection disconnected … RST_STREAM with error code: INTERNAL_ERROR` in waves 60 s apart | the server's Caddy cuts Signal streams | `02-server-operations.md` §24.2 |

A reverse proxy's access line gives each request's status and time; the Workplace dialog's
`GET <app>/.netzilo/status` answering `200 23B` after `3s`, over and over, means the
session's tunnel cannot reach the target (a `200 18B` is ready).

### 10.4 Read the target side (shell on the target or its routing peer)

```bash
sudo netzilo status -d | grep -B1 -A12 '<session IP or vp-n name>'      # listed? Status? Last WireGuard handshake?
```

Then its client log, with the device tools on that peer (the file is encrypted by clients
5.8.806 and later):

```
diag.grep {pattern: "<session key>", max_matches: 20}
diag.grep {pattern: "Network map from management at serial", max_matches: 5}
```

| What you see | Meaning | Next |
|---|---|---|
| the session peer is **not listed** in `status -d`, and the log has `error while handling message of Peer [key: <session key>] error: [wrongly addressed message …]` | this host has no peer for the session: management has not given it the session in its map. "Wrongly addressed" means "an offer from a peer I don't know", not a wrong key | look for `🔄 Auto-sync triggered for unknown peer <first 8 of key>` then `✅ Auto-sync completed` |
| that auto-sync completed **without** a `Network map from management at serial` line right after it, and the serial stays the same | management answered "unchanged": the host is not told about the session peer. The host runs one auto-sync per unknown key, then ignores it | §10.5 |
| a new `Network map … at serial` line appears and the next offer connects (`ICE connection state changed to Connected`, `connection established successfully`) | recovered; how long it took is the delay | if it took minutes after a login renewal: §10.5 |
| listed, `Status: Connecting` or `Disconnected` | the host knows the session but the connection does not come up | §2 (ICE, relays, the `failed to establish connection` lines on both sides) |
| listed, `Connected`, yet the request fails | the tunnel is up; the problem is beyond it | §5 (forwarding, masquerade, firewall of the routing peer), then the target's own firewall and service |

### 10.5 Management: why the target was not told

```bash
# compose: management's log for the session peer's key
sudo docker compose logs --since 2h management | grep -F '<session key>'
# Kubernetes
kubectl logs deploy/net-management --since=2h | grep -F '<session key>'
```

- `failed logging in peer <key>: peer login has expired, please log in once more`, then
  `peer <key> authenticated via …`: the session peer was expired (Expire All Logins, a
  scheduled expiry, a sign-out) and renewed. With a management image built before
  10 December 2026, 12:00 UTC the renewal was not announced to other peers until an
  unrelated change moved the account's network serial, so the target kept a map without the
  session (§10.4). **Workaround:** save any policy unchanged: every peer's next sync
  (within 30 s) carries the session again. **Fix:** update management
  (`02-server-operations.md` §24.7).
- The session peer is still `login_expired: true` (§10.2) and not renewing: the session
  cannot sign in; `43` §11.3 / `44` §11.2 for the credential.
- `Peer access blocked` events for the session peer: a policy's posture check excludes it
  from the target's map (§3; `43` §3.4, `44` §4.1).
- None of these: compare the user's groups with the policy and route (§3, §4); a session
  peer has the user's groups and nothing else.

### 10.6 Report

Add to the §9 report: the session peer (name, IP, key), when it started (`ready` line),
the §10.1 answers with times, the session-side lines (§10.3), the target-side lines with
the serial before and after (§10.4), and management's lines for the key (§10.5).
