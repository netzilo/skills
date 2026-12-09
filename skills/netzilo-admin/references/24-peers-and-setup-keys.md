---
id: '24'
title: Admin Skill — Peers and Setup Keys
requires:
- api
executable_on:
- dashboard-assistant
- netzilo-harness
- human-operator
chars: 23023
sections:
- id: '1'
  title: Peer lifecycle
  chars: 4073
- id: '2'
  title: Peers page — field and action reference
  chars: 4123
- id: '3'
  title: Setup keys — reference
  chars: 3585
- id: '4'
  title: API
  chars: 1658
- id: '5'
  title: Procedures
  chars: 1750
- id: '6'
  title: Diagnosis
  chars: 6308
- id: '7'
  title: Limits that reject a change
  chars: 1081
---
# Admin Skill — Peers and Setup Keys

**Dashboard:** Endpoint → **Peers** (`/peers`, detail `/peer?id=`), Endpoint → **Setup
Keys** (`/setup-keys`). **API:** `/api/peers`, `/api/setup-keys`, `/api/groups`.

Peers are devices; setup keys are the pre-authentication credentials that enrol
devices without a user. This skill covers the peer lifecycle, every peer control, setup
key design, and diagnosis of enrolment and peer-state problems.

---

## 1. Peer lifecycle

| Stage | What happens | Admin control |
|---|---|---|
| Enrolment | device runs `netzilo up` with SSO (bound to a user), a **setup key** (no user; joins the key's auto-groups), or a PAT (bound to the token's user) | setup keys; user auto-groups; group propagation |
| Approval (Cloud) | with peer approval enabled a new peer shows **Approval required** and an admin clears it with **Approve**. Treat this as a review queue, not as a gate: **do not rely on peer approval to keep a device off the network**. To keep a device out, block its user or delete the peer | Peers → Approve; Block User; Delete |
| Active | connected/disconnected status, last seen, security posture | groups, SSH, login expiration, rename |
| Login expiration (SSO peers) | after the account's expiration period the peer needs re-login (**Login required** badge) | Settings → Authentication; per-peer toggle |
| Inactivity expiration (SSO peers) | idle peers are expired after the configured period | Settings → Authentication |
| Ephemeral (setup-key option) | peer is deleted once it has not been seen for 10 minutes and no management instance holds its stream (a gateway's browser-session peer: 12 h). Peers of a deleted account are dropped | key setting |
| Reverse-proxy tunnel (published applications) | one peer per **user** (any address, system, browser or API client), named `vp-<n>-RPROXY`, platform *browser*, not ephemeral (removed by inactivity expiration when that is on), and kept: the same peer reconnects after the idle stop or a restart. A user served through a customer's web proxy has one more per proxy, registered as `vp-<proxy token name>-RPROXY` and owned by the user (`44` §6.1). Reports the latest browser's public IP and operating system, every browser it has served (*Chrome 154.0.0.0, Firefox 156.0*), its sessions (application, source IP, client, OS; live within 15 minutes), the reverse proxy's version, and the Netzilo Gateway posture item. Not a browser's gateway session (absent from `gateway-sessions` and the Workplace's Private access status); no device tools | `44-published-applications.md` §10.3 |
| Browser session (clientless access) | a gateway registers one peer per user per browser, named `vp-<n>-PROXY`, platform *browser*, showing the browser's OS, the gateway's version and the browser's public IP; always ephemeral. Only that exact name with the browser platform is treated this way; any other device, whatever its name, is an ordinary peer. Two gateways can each have a `vp-1-PROXY`: tell them apart by peer id | `43-clientless-access-gateway.md` §10.3 |
| Sign-out (device kept) | `netzilo down`, the tray's **Disconnect**, `mod.disconnect`: the peer's login is marked expired (when login expiration is on) and the token revoked; the peer, its key, IP and groups stay. On clients 5.6.645 and later a service stop/restart or upgrade only disconnects | the person signs in again (`netzilo up`) |
| Deregister (device freed) | `netzilo logout` / `netzilo deregister`, the tray's **Log out**, client uninstall (clients 5.6.645 and later): the server deletes the peer (event `user.peer.delete`, management log `peer <id> deregistered by <user>`) and the device starts over with a new key. Only the peer's **own user** can do this (their JWT, or their unscoped unexpired PAT); a setup-key peer can free itself. Anyone else's request changes nothing (log `peer <id> not deregistered: the request carries no valid token of its user`) | none needed; offline or refused deregisters leave the old peer for an admin to delete |
| Another user signs in | refused with `this device is registered to another user; deregister it to sign in as a different user`. A service sign-in by SSO or PAT then starts over with a new key and registers a **new peer** for the new user; the first user's peer stays | delete the old peer when it is no longer used |
| Deletion | peer removed; device must re-enrol | Delete / bulk delete; deleting a user deletes their peers |

Peer IPs come from `100.64.0.0/10`; the DNS label derives from the name.

---

## 2. Peers page — field and action reference

List columns: **Name** (green/gray dot = online/offline, owner e-mail; exit-node
indicator), **Address** (DNS label + IP, copyable; hover: public
IP, domain, region), **Groups** (click → "Assigned Groups" modal), **Last seen**, **OS**,
**Version** ("Update available" tooltip when behind the latest release), status badges
(**Approval required** + **Approve**; **Expiration disabled**; red **Login required** —
"This peer is offline and needs to be re-authenticated because its login has expired."),
actions ⋮. Filters: All / Online / Offline, **Pending Approvals**, group selector,
search "by name, IP, owner or group". A reverse-proxy peer (`vp-<n>-RPROXY`) with live sessions shows
**N sessions** under Last seen; hovering it or the name lists those sessions (application,
source IP, client, OS) — `44-published-applications.md` §10.3.

Row actions: View Details; Enable/Disable **Login Expiration** (disabled for setup-key
peers: "Login expiration is disabled for all peers added with an setup-key."); Enable/
Disable **SSH Access** (confirm "Enable SSH Server for <name>? Experimental feature…");
Add Exit Node (Linux); **Delete** ("Are you sure you want to delete this peer?").

Multi-select bar: **Assign Groups** (add, or **Overwrite Existing Groups** which removes
previous groups; `All` is never touched), **Sync Peers** (forces connected peers to
re-sync; reports "n succeeded, m failed (not connected)"), **Delete All** (up to 1000).

Detail page (`/peer?id=`): rename (pencil; "Domain Name Preview" shows the resulting DNS
label), **Login Expiration** toggle ("Enable to require SSO login peers to
re-authenticate when their login expires."), **SSH Access** toggle ("Enable the SSH
server on this peer to access the machine via an secure shell."), **Assigned Groups**
(typing a new name + Enter creates a group), **Behavior Sessions** (agent and program
sessions observed on the device, with **View Graph**; admins only, hidden while the peer
has none), information card (Device ID, Netzilo IP, Public IP, Domain Name, AD
Domain Name, Hostname, Region, Operating System, **Browser** (gateway sessions only, e.g.
`Edge 154.0.0.0`), Security Score with eleven posture indicators, Last seen, Agent Version,
UI Version, **Attestation**: Valid, Missing, Revoked, Invalid or Not checked, whether the
device's last request came from a Netzilo release build, recorded under every
`ClientAttestation` setting, `56-client-attestation.md` §3), **Sessions** (reverse-proxy peers only: every application, source IP, client
and OS the user's tunnel served, first and last seen, live ones with a green dot), and
**Network Routes** for this peer
(Add Exit Node, Add Route → New Network Route / Existing Network).

Security Score indicators (tooltips): Firewall, Antivirus (active and up to date), Disk
Encryption, OS up to date, Virtual device, Screen locked, Device Integrity, Enterprise
Workspace, Enterprise Browser, Netzilo Gateway ("Peer is a Netzilo gateway session"),
Netzilo Extension ("Device carries the Netzilo browser extension").
Grades: A ≥ 80, B ≥ 60, C ≥ 40, D ≥ 20, F below.

How the score is computed (points for each signal that is true; the total is clamped to
0–100; management stores it and recalculates it when the peer next reports its device):

| Signal | Windows | Linux, macOS | Android, iOS |
|---|---|---|---|
| Antivirus active | +50 | +5 | — |
| Firewall on | +20 | +5 | — |
| Disk encryption on | +10 | +10 | — |
| OS up to date | +15 | +70 | +10 |
| Screen lock | +5 | +5 | +10 |
| Enterprise Workspace | +30 | +30 | +30 |
| Enterprise Browser | +30 | +30 | +30 |
| Netzilo Gateway session | +50 | +50 | +50 |
| Netzilo Extension | +15 | +15 | — |
| Virtual device | −5 | −5 | −50 |
| Being debugged | −50 | −30 | not debugged: **+80** |

A gateway session reports only the gateway signal: 50 (C) on a desktop OS, 100 (A) on a
mobile one. Every desktop client reports the extension signal, so its 15 points are a
constant on Windows, Linux and macOS, not a measure. The score is informational; posture
checks, not the grade, decide access.

---

## 3. Setup keys — reference

Page text: "Setup keys are pre-authentication keys that allow to register new machines
in your network."

**Create New Setup Key** ("Use this key to register new machines in your network"):

| Field | UI help | Semantics |
|---|---|---|
| Name | "Set an easily identifiable name for your key" | required |
| Make this key reusable | "Use this type to enroll multiple peers" | off = **one-off** (usage 1); on = **reusable** |
| Usage limit | "For example, set to 30 if you want to enroll 30 peers" | blank/0 = unlimited |
| This key expires | "Disable to create a key that never expires" | default on |
| Expires in | "Should be between 1 and 365 days." | default 7 days |
| Ephemeral Peers | "Peers that are offline for over 10 minutes will be removed automatically" | for autoscaling/containers |
| Auto-assigned groups | "These groups will be automatically assigned to peers enrolled with this key" | applies to peers enrolled **after** the change |

Success modal: "This key will not be shown again, so be sure to copy it and store in a
secure location."

Table: Name & Key (validity dot, first 5 chars + `****`), Usage (`x of N Peers` /
`One-off`), Last used, Groups (editable), Ephemeral badge, Expires (date or "Never"),
copy, **Renew**, Delete. Filter Valid / All. States: valid, overused, expired, revoked.

**Renew** ("Create a new key from this key's settings. The current key is revoked and
profiles that use it get the new key.") opens **Renew Setup Key** with the key's name,
type, usage limit, expiry, ephemeral flag and groups filled in. Confirming creates a new
key, revokes the old one, and moves every profile whose Enterprise Workspace enclave used
the old key to the new one (devices get the change with the next sync). The dialog then
shows the new key once, as after **Create** ("Setup key renewed"; copy it now). Peers
enrolled with the old key stay connected. Use it for an expired, over-used or exposed key,
then update the scripts, images and secrets that carry the old key: they are refused with
`setup key is invalid` from then on. Events: `setupkey.add` (meta `renewed_from`, the old
key's first characters), `setupkey.revoke`, and `profile.updated` per moved profile.

Facts: revoking/deleting/expiring a key **does not disconnect** peers already enrolled
with it; a one-off key is consumed by the first device; an ephemeral key marks peers
ephemeral for their lifetime. Registrations arriving together (a morning burst, an
autoscaling group) are written in batches of up to 256 per account (5.6.648+), each counted against
the key in order: a one-off key still enrols exactly one device and a usage limit holds
exactly; the rest get `couldn't add peer: setup key is invalid`. Setup-key peers are exempt from login expiration and have
no owner (they appear under **Agents** in the AI Agent Activity report). Their AI
sessions are owned by the peer (`peer:<dns label>`), shown with the peer's name as the
user and the peer's groups, in Edge → Sessions and the Agentic Activity window.
The report's Agents tab counts their events only, so for a current client it shows
verdicts, not clean calls.

What a device sees when a key is refused (details and the activity fields in §6): a key
that **exists here but is expired, revoked or over-used** is refused with
`couldn't add peer: setup key is invalid`; a key **unknown to this server** (wrong server,
wrong URL, typo) is refused with `failed adding new peer: account not found`. The two are
told apart by that text alone — the dashboard shows nothing for the second case.

---

## 4. API

Prefer this over dashboard clicking when you hold an API token: read the current
object, change one field, write it back, then re-read to verify. Ask the customer for a
token as described in `00-operator-playbook.md` §4.1. Remember every `PUT` replaces the
whole object — always `GET` first.

```
GET /api/peers ; GET /api/peers-stream (SSE) ; GET/PUT/DELETE /api/peers/{id}
POST /api/peers/bulk-delete {"peer_ids":[…]} ; POST /api/peers/sync {"peer_ids":[…]}
GET/POST /api/setup-keys ; GET/PUT/DELETE /api/setup-keys/{id}
POST /api/setup-keys/{id}/renew   (body as POST /api/setup-keys; answer: the new key, with its key, once)
GET/POST /api/groups ; GET/PUT/DELETE /api/groups/{id}
```
Peer update body: `{"name":"…","ssh_enabled":false,"login_expiration_enabled":true,"inactivity_expiration_enabled":false,"approval_required":false}`.
Setup key body: `{"name":"asg-web","type":"reusable","expirable":true,"expires_in":2592000,"revoked":false,"auto_groups":["<gid>"],"usage_limit":0,"ephemeral":true}` (seconds; 86400–31536000). Revoke: `PUT` with `"revoked":true`.
Group membership: `PUT /api/groups/{id} {"name":"…","peers":["<peer-id>", …]}`.

Peer read fields useful for reports: `connected`, `last_seen`, `last_login`,
`login_expired`, `login_expiration_enabled`, `approval_required`, `os`, `kernel_version`,
`version`, `ui_version`, `hostname`, `dns_label`, `ip`, `connection_ip`, `country_code`,
`city_name`, `serial_number`, `user_id`, `groups[]`, `meta.netzilo_meta.*` posture flags,
`attestation` (`valid`, `missing`, `revoked`, `unknown_key`, `expired`, `invalid`, or empty
when not checked yet; `56-client-attestation.md` §3).

---

## 5. Procedures

### 5.1 Key strategy
| Use | Key |
|---|---|
| one server | one-off, 1–7 days, auto-group `servers` |
| fleet / IaC | reusable, usage limit = expected count, 30 days, auto-groups per role |
| autoscaling / Kubernetes / CI | reusable, **ephemeral**, usage unlimited, auto-group `k8s-routers` or `ci` |
| kiosk / shared device | reusable, no expiry (This key expires off), auto-group `kiosks` |
Rotate keys on a schedule (create new → update automation → delete old).

### 5.2 Enrol a user device without SSO prompts
Not possible with setup keys if the device must be tied to a user; use `netzilo deploy-user`
or a PAT (`05-client-install-and-deploy.md` §8.3).

### 5.3 Bulk group changes
Peers → select → Assign Groups (add) or Overwrite Existing Groups (replace). API: edit
each group's `peers` list.

### 5.4 Force re-authentication of everyone
Immediate: Settings → Authentication → **Expire All Logins** (owners and admins;
`POST /api/accounts/{id}/expire-logins`). Every device a person added with SSO disconnects
and shows **Login required** until its user signs in again; the identity provider asks for
the password again; setup-key and service users' devices stay (`25` §4b). Gradual: lower
**Peer login expiration**; SSO peers must re-login when their current period ends.

### 5.5 Approve pending peers (Cloud)
Peers → **Pending Approvals** → **Approve** per peer (`PUT … {"approval_required":false}`).
If a pending device should *not* be on the network, do not leave it pending: delete the
peer (and block its user if it was SSO-enrolled). Pending is a review state, not a block.

### 5.6 Clean stale peers
Filter Offline, sort by Last seen, multi-select → Delete All. API recipe in
`09-api-and-automation.md` §4.4.

---

## 6. Diagnosis

| Symptom | Cause | Check / fix |
|---|---|---|
| New device does not appear | wrong management URL on the client; key not known here or invalid; the device never finished `netzilo up` | `grep ManagementURL` in the client config; read the client's `login failed:` / `login backoff cycle failed:` text and use the two rows below; Pending Approvals (Cloud) |
| `login backoff cycle failed: rpc error: code = FailedPrecondition desc = couldn't add peer: setup key is invalid` (after ~30 s of retries) | the key **exists on this server** but is expired, revoked, or over its usage limit | Activity → Events → `user.failedlogin`: `auth_method: setup_key`, `setup_key_name`, `peer_hostname`, and `error_type` = `expired`, `revoked` or `over_used` (with `usage_limit`/`used_times`); `reason` reads `Setup key expired: <key>`, `Setup key revoked: <key>` or `Setup key usage limit exceeded: <key>`. Create a new key, or raise the limit on a reusable one |
| `login failed: rpc error: code = NotFound desc = failed adding new peer: account not found` (immediate) | the key is **not known to this server at all**: typo, a key from another server or tenant, or the client points at the wrong management URL | check the management URL on the device first; then create a key on the right server. Where the server can attribute the attempt to an account, `user.failedlogin` carries `error_type: key_not_found` and `reason: Setup key not found: <key>` |
| Device that was working shows **Needs login**, log has `… unrecoverable error: rpc error: code = PermissionDenied desc = peer is not registered` | the peer was **deleted on the server while the device was running** (delete, bulk clean-up, user deleted, ephemeral expiry) | re-enrol: `netzilo up` with SSO or a new setup key. Later automatic attempts show `no peer auth method provided…` until then (`13` §4.8) |
| `peer has been already registered` | two registrations of the same key crossed (`netzilo up` twice at once) | `netzilo status`; usually already registered. Otherwise `netzilo down` then `netzilo up` once |
| `registration abandoned: the client gave up while it waited` (`FailedPrecondition`); management WARN `registration of peer <key> abandoned: its client gave up while it waited` | the client's request ended (timeout, cancelled `up`) before the server wrote its registration; nothing was written, so no half-registered peer exists. Many at once means the server is overloaded by a registration burst | the client retries by itself; if many: check management CPU and the lock-wait WARNs (`03` §5) |
| `this device is registered to another user; deregister it to sign in as a different user` (`FailedPrecondition`; older servers: `invalid user`) | a different user signed in on a device whose peer is owned by someone else | a service SSO/PAT sign-in starts over by itself (new peer); a foreground client: `netzilo deregister --config <path>` (`06` §2). Delete the first user's peer when it is no longer used |
| Peer shows **Login required** and users complain | login expiration period elapsed | user runs `netzilo up`; extend the period; for servers use setup keys |
| Peer keeps disappearing | enrolled with an **ephemeral** key and goes offline > 10 min | use a non-ephemeral key for permanent devices |
| Peer disappeared right after the user logged out / uninstalled | `netzilo logout`/`deregister`, the tray's **Log out** or uninstall freed the device (5.6.645+): event `user.peer.delete` by that user | by design; the next sign-in registers a new peer |
| Two entries for the same device | another user signed in on it (new peer per user); an offline or refused deregister; or a client older than 5.6.645 re-enrolled after `netzilo down`, a service restart or a Linux one-liner upgrade (each reset its key) | delete the stale entry; upgrade by binary replacement |
| Cannot toggle login expiration | setup-key peer | by design |
| Duplicate name shows `-1` suffix | DNS label collision | rename |
| Groups assigned but policy not working | group propagation or policy issue | `20-policies-access-control.md` §6 |
| Version column says "Update available" | client older than latest release | upgrade (`05` §7) |
| **Attestation** Missing, Invalid or Revoked | an old or non-release client, a wrong device clock, a revoked key | `56-client-attestation.md` §7 |
| The same machine shows up as a new peer after a disk image, a restore or a board swap | 5.8.801+ clients encrypt their key to the hardware: a `config.json` from another machine does not decrypt, so the device enrolls anew | by design; delete the old peer (`05` §10.1) |
| Security score low / F | posture flags red on detail page | fix device settings; the score is informational unless a posture check uses those items |
| Bulk delete fails | > 1000 selected | batch |
| `rpc error: code = PermissionDenied desc = setup keys are disabled for this account` | Settings → Authentication → **Disable setup key usage** is on; nothing was counted on the key. Activity: `user.failedlogin` with `error_type: setup_key_disabled` | turn the switch off for the registration, or enrol the device with SSO (`25` §4b). Devices registered before keep working |
| `rpc error: code = PermissionDenied desc = personal access tokens are disabled for this account` on `netzilo up --pat` | **Disable PAT usage** is on (`error_type: pat_disabled`) | enrol with SSO or a setup key, or turn the switch off (`25` §4b) |
| Device shows **Login required** right after an admin used **Expire All Logins**; `PermissionDenied … login has expired` | by design: every device a person added with SSO (or with their PAT) was expired | the user signs in again (`netzilo up`); a device added with a user's PAT logs in again with it |
| `rpc error: code = PermissionDenied desc = maximum number of personal peers reached` on the device | Free plan (100 peers) | upgrade or remove peers (`31` §2). Treat the plan as the cause **only** when this exact text is returned; any other refusal is one of the rows above |

Events: `user.peer.add`, `setupkey.peer.add`, `user.peer.delete`, `peer.rename`,
`peer.group.add/delete`, `peer.ssh.enable/disable`, `peer.login.expiration.enable/disable`,
`peer.login.expire`, `peer.approve`, `setupkey.add/update/revoke/overuse/deleted`,
`setupkey.group.add/delete`.

## 7. Limits that reject a change

| Setting | Accepted range | Message when out of range |
|---|---|---|
| Peer login expiration | one hour to 180 days | `peer login expiration can't be larger than 180 days`, or a message naming the one-hour floor |
| Setup key lifetime | 1 to 365 days | `expiresIn should be between 1 day and 365 days` |

**Login expiration cannot be changed on a setup-key peer.** Attempting it returns
`this peer hasn't been added with the SSO login, therefore the login expiration can't be
updated`. This is by design: setup-key peers have no user to re-authenticate. The
dashboard says the same thing in a tooltip on the disabled control. If a customer needs
periodic re-authentication on such a device, it must be re-enrolled through single
sign-on instead.

**Deleting a network deletes every route inside it.** The delete action on a network row
removes all of that network's routing-peer routes at once, not just one. The confirmation
says so. Deleting a single route uses the action on the inner row instead. See
`22-network-routes-and-exit-nodes.md`.
