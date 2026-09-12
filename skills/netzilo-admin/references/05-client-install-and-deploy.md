---
id: '05'
title: Netzilo Client — Installation, Enrollment and Fleet Deployment
requires:
- client-device
executable_on:
- netzilo-harness
- human-operator
chars: 35218
sections:
- id: '0'
  title: Facts you need before touching a device
  chars: 3987
- id: '1'
  title: Enrollment methods (decide first)
  chars: 1842
- id: '2'
  title: Windows
  chars: 4678
- id: '3'
  title: macOS
  chars: 2032
- id: '4'
  title: Linux
  chars: 2845
- id: '5'
  title: Mobile
  chars: 283
- id: '6'
  title: Containers and Kubernetes
  chars: 7386
- id: '7'
  title: Upgrading clients
  chars: 1865
- id: '8'
  title: Fleet deployment patterns
  chars: 2574
- id: '9'
  title: Post-install verification checklist
  chars: 646
- id: '10'
  title: What enrollment changes on the device
  chars: 3028
- id: '11'
  title: Platform details that cause first-install tickets
  chars: 2956
- id: '12'
  title: What Cloud customers must allow outbound
  chars: 718
---
# Netzilo Client — Installation, Enrollment and Fleet Deployment

**Audience:** an AI operator installing the Netzilo client on end-user devices and
servers, enrolling them (SSO, setup key, or PAT), deploying at scale, upgrading and
uninstalling.

Companion documents: `06-client-cli-reference.md` (every command and flag),
`07-client-troubleshooting.md` (symptom → fix).

---

## 0. Facts you need before touching a device

| Item | Value |
|---|---|
| Binary / CLI name | `netzilo` (GUI: `netzilo-ui`) |
| OS service name | `Netzilo` on Linux (systemd `Netzilo.service`), macOS (launchd `Netzilo`), Windows (SCM `Netzilo`) |
| Config file | Linux/macOS `/etc/netzilo/config.json`; Windows `%PROGRAMDATA%\Netzilo\config.json`. Since 5.8.801 its WireGuard key is stored encrypted to the device's hardware (§10.1) |
| Log file | Linux/macOS `/var/log/netzilo/client.log` (5 MB × 10, 30 days, gzip); Windows `%PROGRAMDATA%\Netzilo\client.log`. Encrypted by clients 5.8.806 and later, readable by Netzilo support only (`13` §4.1) |
| Daemon socket | `unix:///var/run/netzilo.sock`; Windows `tcp://127.0.0.1:40836` |
| Default management URL | `https://srv.netzilo.com:443` (Netzilo Cloud). Self-hosted: `https://<your-domain>` |
| Default admin URL | `https://go.netzilo.com:443` (derived automatically from the management URL: `srv.` → `go.`; for self-hosted it equals the management host) |
| WireGuard interface / port | `wt0` (Linux, Windows), `utun100` (macOS); UDP `51820`; MTU fixed 1280 |
| Peer IP range | `100.64.0.0/10`; peer FQDN `<name>.netzilo.network` (cloud) or `<name>.<dns-domain>` set on the server |
| Local loopback ports the daemon opens | 41336 (local control HTTP: hooks, browser extension, `/evaluate`), 41337 (the same over TLS, WSS), 41339 (SOCKS5/HTTP proxy with TLS inspection), 40836 (Windows daemon gRPC); 17998/17999 on macOS (filter extension). Clients from before this release also opened 41338 for a local MCP gateway; it no longer exists |
| Outbound requirements | TCP 443 to the management/signal/relay hosts; UDP any (ideally) for direct peer connections; without UDP the client works via TURN over TCP/TLS |
| Inbound requirements | none |

Download URLs (base `https://pkg.netzilo.com`; a self-hosted dashboard may point to a
mirror via `NETZILO_PKG_BASE_URL`, same paths):

| Platform | URL |
|---|---|
| Windows online installer (downloads the package at install time) | `/download/windows/netzilo_setup.exe` |
| Windows x64 offline installer | `/download/windows/x64/nz_installer_64.exe` |
| Windows x64 MSI | `/download/windows/x64/netzilo_x64.msi` |
| macOS Intel pkg | `/download/macos/amd64/nz_installer_amd64.pkg` |
| macOS Apple Silicon pkg | `/download/macos/arm64/nz_installer_arm64.pkg` |
| Linux one-liner | `curl -fsSL https://pkg.netzilo.com/download/linux/install_netzilo_linux.sh \| sh` |
| Linux raw binary | `/download/linux/netzilo` (amd64) |
| Coding-agent hooks installer | `curl -fsSL https://pkg.netzilo.com/download/plugin/install.sh \| sh` |
| Android | Google Play `io.netzilo.app` |
| iOS | App Store id `6532624291` |
| Enterprise Browser (Windows / macOS / mobile) | `/download/windows/browser_setup.exe`, `/download/macos/{amd64,arm64}/NetziloEnterpriseBrowser_{amd64,arm64}.dmg`, Play `com.netzilo.browser2`, App Store id `6747919491` |
| Browser extension | Chrome Web Store `kdcpnkonhjcknlkjmjapclhpoamlckji`; Edge Add-ons `efflopncanncclcfnddajplbnmhoebml`; Firefox `netzilo-secure-browser`; Safari App Store id `6740890085` |

Both the dashboard (Peers → Add Peer, or `/install`) and the pages above show these
links; the dashboard auto-selects the visitor's OS. The dashboard's Linux snippet appends
`--management-url <grpc endpoint>` when the deployment configures one.

All URLs above were verified live (HTTP 200) at the time of writing. The management
server's `GET /api/getclient?os=…` redirect points at different filenames
(`windows/x64/netzilo_installer_amd64.exe`, `macos/*/netzilo_installer_*.pkg`) which
currently return **404** — do not hand out that endpoint; use the dashboard links.

Not available: an apt/yum repository, a Homebrew tap or a winget/choco package. The
container image is `ghcr.io/netzilo/net-client` (§6); there is no `netzilo/netzilo`
Docker Hub image. Older documentation that mentions one or apt repository steps is out of
date; do not promise them.

---

## 1. Enrollment methods (decide first)

| Method | Use when | How | Peer semantics |
|---|---|---|---|
| **SSO (interactive)** | user devices | `netzilo up`, or **Connect** in the desktop app (its workplace picker or tray menu, `06` §5) → browser login; `netzilo up --device-code` signs in with a code on another device | peer is bound to the user; **login expiration** applies (account default 24 h, admin-configurable); inactivity expiration can apply |
| **Setup key** | servers, containers, IaC, kiosks | `netzilo up --setup-key <KEY>` | peer has no user; never expires by login; auto-assigned to the key's groups; `ephemeral` keys remove the peer 10 min after it goes offline |
| **PAT (personal access token)** | headless devices that must act as a user (AI agents, CI runners) | `netzilo up --pat nzl_…` or env `NETZILOPAT`, or `netzilo deploy-user` | peer bound to the token's user |

**No client at all: clientless access.** Where a device must not or cannot get the client
(contractors, partners, unmanaged devices), a Chromium-based browser or Firefox with only
the Netzilo browser extension can reach internal web resources through the Netzilo
gateway, under the user's policies. It covers web traffic only and never passes endpoint
posture checks: `43-clientless-access-gateway.md`.

Self-hosted always add `--management-url https://<domain>` (the admin URL is derived).
The management URL is persisted in `config.json`; subsequent `netzilo up` needs no flags.

Setup keys are created in Dashboard → Endpoint → **Setup Keys** → **Create Setup Key**:
name, "Make this key reusable" (off = one-off), usage limit (blank = unlimited),
"This key expires" (1–365 days, default 7), "Ephemeral Peers", auto-assigned groups. The
key is shown once. Revoking or deleting a key **does not** disconnect peers already
enrolled with it.

---

## 2. Windows

Four installer files deliver the same client. **Every switch, property and exit code is in
`48-installer-command-lines.md`** — read it before writing a deployment command; the
files take different switches. Host behaviour: `40-windows-hosts.md` §2–3.

| Form | File | Switches | Use |
|---|---|---|---|
| Online installer | `netzilo_setup.exe` | — | interactive install by a person with internet access; it downloads the package from `pkg.netzilo.com` at install time and fails offline with "failed to download installer." |
| Offline installer | `nz_installer_64.exe` | `/S` silent, `NONADMIN=1` (last argument), `CONFIGFILE="<path>"` (quoted, last; never both — `48` §5) | a person installing without internet at install time |
| Pack | `nz_installer_64.pack`, renamed to `.exe` | `-q` / `-s`, `-na`, `--config-file=<path>` | scripts needing non-admin mode and a config file together (`48` §6) |
| MSI | `netzilo_x64.msi` | properties `NONADMIN=1`, `CONFIGFILE=<path>`; add `/norestart` (or `REBOOT=ReallySuppress`) | **every managed deployment** — Intune (Win32 app), SCCM, GPO — in **device (system) context** |

Installers named `netzilo_setup_<name>.exe`, `nz_installer_64_<name>.exe` or
`netzilo_x64_<name>.msi` download that tenant's configuration and write it over the
device's `config.json` **on every run, upgrades included** — upgrade with the plain-named
file to keep a device's identity (`48` §8).

**Interactive:** download, run, accept the UAC prompt. There is no need to "run as
Administrator": the installer starts unelevated and elevates itself. Files go to
`%ProgramData%\Netzilo Client\` (`netzilo.exe`, `netzilo-ui.exe`, `installer.exe`,
`nwfilter.exe`, `nzcontainer.exe`, drivers, `wintun.dll`); configuration and logs go to
`%ProgramData%\Netzilo\`. The `Netzilo` service and its drivers are installed and started,
the desktop app's autostart is registered for the user, and the firewall rules `Netzilo` and
`Netzilo Client` are created. `%ProgramData%\Netzilo Client` is appended to the machine
`Path` (the user `Path` for a non-admin install); scripts should still use the full path to
`netzilo.exe`. **An install whose UAC prompt is cancelled or refused fails (exit 1)** — it
does not fall back to non-admin mode.

**Silent (SCCM/Intune/GPO):**

```powershell
msiexec /i netzilo_x64.msi /qn /norestart /l*v C:\Windows\Temp\netzilo_msi.log
# then enroll servers/kiosks (elevated PowerShell); user devices sign in from the desktop app
& "$env:ProgramData\Netzilo Client\netzilo.exe" up --management-url https://<domain> --setup-key <KEY>
```

Deploy in device context: the MSI is per-user scoped and its install engine elevates
itself, so in user context a standard user gets a UAC prompt they cannot complete. Detect
the install by file (`%ProgramData%\Netzilo Client\netzilo.exe`), not by ProductCode — it
changes every build (`48` §3.4). The online installer always reports success and needs
internet in the deployment context, so it is the wrong form for a managed rollout. For user devices with SSO, let the user press **Connect** on **Default Workplace** in the
desktop app's window (or **Connect** in its tray menu); the installer starts the service,
and the desktop app starts at sign-in, in the tray (`06` §5).

**Non-admin install:** `NONADMIN=1` (MSI and NSIS EXEs) or `-na` (pack), and every install
on Windows on ARM, is non-admin mode: a per-user client with userspace networking (no TUN adapter, no drivers, no
workspace, no AI network filter), a per-user daemon port, and
`%ProgramData%\netzilo\usservice<N>.json` / `.log` instead of `config.json` /
`client.log`. Switching non-admin → admin mode is a full uninstall followed by a fresh
install. ARM64 devices always get the network client only (no drivers, workspace or AI
network filter). Prefer elevated x64 installs.

**Verify:** `sc.exe query Netzilo` → RUNNING; `& "$env:ProgramData\Netzilo Client\netzilo.exe" status`.

**Uninstall:** Settings → Apps → Netzilo Client, or
`"%ProgramData%\Netzilo Client\installer.exe" -u` (silent: `-u -q`). This removes the
program files, services and drivers **and deletes `%ProgramData%\Netzilo`** (config, the
peer's identity, tokens, logs), `C:\Netzilo`, workspace containers, and
`HKLM\Software\Netzilo` / `HKCU\Software\Netzilo`. A reinstall therefore becomes a **new
peer**: SSO users sign in again, and the stale peer should be deleted in the dashboard.
Collect any logs you need before uninstalling. A failed install rolls back the same way.
If the `Netzilo Edge CA` root remains in the machine store afterwards
(`certutil -store Root "Netzilo Edge CA"`), remove it with
`certutil -delstore Root "Netzilo Edge CA"`.

---

## 3. macOS

**Interactive:** download the pkg for the chip (Apple menu → About This Mac; "Apple M…"
= arm64). Install. The pkg places `/Applications/Netzilo.app` (bundle id
`com.netzilo.client`, minimum macOS 12) with `Contents/MacOS/netzilo`, `netzilo-ui` and
`NetziloFilterManager.app` (system extensions `com.netzilo.NetziloFilter`,
`com.netzilo.NetziloSecurity`). The postinstall script runs
`service stop/uninstall/install/start` and appends
`export PATH="/Applications/Netzilo.app/Contents/MacOS:$PATH"` to the installing user's
`~/.zshrc` (or `~/.bashrc`), then launches the desktop app (menu-bar icon and the
Workplace window, `06` §5).

Consequences to tell users: open a **new** terminal before `netzilo` is on PATH, or use
the full path `/Applications/Netzilo.app/Contents/MacOS/netzilo`. Nothing is put in
`/usr/local/bin`. The first activation prompts to allow the system extension in
System Settings → General → Login Items & Extensions (Network Extensions); until
approved, per-app traffic interception is inactive (VPN connectivity still works).

**Silent (MDM):** `sudo installer -pkg nz_installer_arm64.pkg -target /`, then
`sudo /Applications/Netzilo.app/Contents/MacOS/netzilo up --management-url https://<domain> --setup-key <KEY>`
for headless Macs, or leave SSO to the user. Pre-approve the system extensions
(`com.netzilo.NetziloFilter`, `com.netzilo.NetziloSecurity`) with an MDM
SystemExtensions payload so users are not prompted.

**Verify:** `sudo launchctl print system/Netzilo | head`, `netzilo status`.

**Uninstall:** `sudo /Applications/Netzilo.app/Contents/MacOS/netzilo service uninstall`
(this also removes the system extension via `NetziloFilterManager --uninstall`, cleans
`scutil` DNS state, removes force-installed browser extensions and the
`NODE_EXTRA_CA_CERTS` LaunchAgent), then `sudo rm -rf /Applications/Netzilo.app
/etc/netzilo /var/log/netzilo`. The `Netzilo Edge CA` remains in the System keychain;
remove via Keychain Access if desired. Remove the PATH line from `~/.zshrc`.

---

## 4. Linux

**One-liner (any distro with systemd, amd64):**

```bash
curl -fsSL https://pkg.netzilo.com/download/linux/install_netzilo_linux.sh | sh
```

What it does (read from the published script; x86_64 and systemd only, no arguments, no
environment variables): downloads `https://pkg.netzilo.com/download/linux/netzilo` into
`/opt/netzilo` and checks it against the published `netzilo.sha256` (a mismatch stops with
`the downloaded client does not match its published checksum`); if `/usr/bin/netzilo`
exists it runs that installed client's `service stop` and `service uninstall`; installs the
new binary to `/usr/bin/netzilo`; `netzilo service install` (writes and enables the
systemd unit) and `netzilo service start`. It needs `sudo` (unless run as root), `wget`,
`sha256sum` and systemd. It ends with `Connect this device with: sudo netzilo up
--setup-key <key>`. Running it again is the upgrade path, but the `service uninstall` of
the installed client frees the device (a 5.6.645+ client deregisters it, an older one logs
it out and resets its key), so the device must enrol again — see §7.

**Manual (air-gapped or arm64 unavailable):**

```bash
sudo install -m 0755 netzilo /usr/bin/netzilo
sudo netzilo service install && sudo netzilo service start
netzilo up --management-url https://<domain> --setup-key <KEY>
```

Requirements: root for kernel WireGuard and TUN (`/dev/net/tun`), `nft` or `iptables`
present (nftables preferred; `NZ_SKIP_NFTABLES_CHECK=true` forces iptables). Without the
`wireguard` kernel module the client falls back to userspace WireGuard
(`Interface type: Userspace` in status; functional, slower). Non-root runs are forced into
netstack mode.

**Headless SSO:** `netzilo up` on a server without a browser prints a URL and a code
(device-code flow) — paste the URL into any browser. On any machine,
`netzilo up --device-code` asks for that flow explicitly (over SSH, or when the browser is
on another device: `06` §2). Prefer setup keys for servers.

**Persistent flags for the service:** `sudo netzilo service install --log-level debug`
bakes flags into the unit; or set `NZ_*` env vars in the unit's environment
(`systemctl edit Netzilo`; `NB_*` names are still read, `06` §1).

**Uninstall:** `sudo netzilo service uninstall; sudo rm -f /usr/bin/netzilo; sudo rm -rf /opt/netzilo /etc/netzilo /var/log/netzilo`
(on clients 5.6.645 and later `service uninstall` deregisters the device, so the server
removes the peer; on older clients run `sudo netzilo down` first and delete the peer in
the dashboard).
The CA anchor `netzilo-mitm-ca.crt` stays under `/usr/local/share/ca-certificates/` (or
`/etc/pki/ca-trust/source/anchors/`); remove it and run `update-ca-certificates`
(`update-ca-trust extract` on RHEL) for a full clean-up, and remove the
`NODE_EXTRA_CA_CERTS` line from `/etc/environment`.

---

## 5. Mobile

Android (`io.netzilo.app`) and iOS (`6532624291`): install, tap **Connect**, sign in with
email. Self-hosted: change the server in the app's settings before connecting (the app's
"Server" field takes the management URL). Rosenpass/PQC is not available on mobile.

---

## 6. Containers and Kubernetes

The client is published as a container image for `linux/amd64` and `linux/arm64`:

| Image | Mode | Needs | State volume |
|---|---|---|---|
| `ghcr.io/netzilo/net-client:rootless-latest` (`<version>-rootless`) | netstack, userspace WireGuard; runs as UID 1000, works with any UID in group `0` | nothing: no capabilities, no TUN device, no sysctl; a read-only root filesystem is fine | `/var/lib/netzilo` |
| `ghcr.io/netzilo/net-client:latest` (`<version>`) | kernel interface, nftables/iptables NAT | `NET_ADMIN`, `/dev/net/tun`; as a routing peer or exit node also `net.ipv4.ip_forward=1` | `/etc/netzilo` |

`latest` and `rootless-latest` follow each release; `<version>` tags pin one. Default to
the rootless image: it runs where the operator has no admin rights on the host, on
OpenShift (`restricted-v2`) and under Kubernetes restricted pod security.

```bash
docker run -d --restart=unless-stopped --name netzilo --hostname <peer-name> \
  -e NZ_SETUP_KEY=<KEY> -e NZ_MANAGEMENT_URL=https://<management> \
  -e NZ_CONFIG_KEY=<32 random hex characters, one per container> \
  -v netzilo-client:/var/lib/netzilo \
  ghcr.io/netzilo/net-client:rootless-latest
```

The dashboard shows this command with the account's values under **Endpoint > Peers > Add
Peer > Docker**, with a new random `NZ_CONFIG_KEY` each time the dialog opens
(`openssl rand -hex 16` makes one by hand). The kernel image (root, needs host admin rights) takes the same variables
plus the TUN device and `NET_ADMIN`, `ip_forward` when it routes, and its state at
`/etc/netzilo`:

```bash
docker run -d --restart=unless-stopped --name netzilo --hostname <peer-name> \
  --cap-add=NET_ADMIN --device /dev/net/tun \
  --sysctl net.ipv4.ip_forward=1 \
  -e NZ_SETUP_KEY=<KEY> -e NZ_MANAGEMENT_URL=https://<management> \
  -e NZ_CONFIG_KEY=<32 random hex characters, one per container> \
  -v netzilo-client-root:/etc/netzilo \
  ghcr.io/netzilo/net-client:latest
```

Do not point it at a volume a rootless container already uses: the two images keep their
state at different paths.

- **Variables.** Every client flag is `NZ_<FLAG>` (`06` §1): `NZ_SETUP_KEY`,
  `NZ_MANAGEMENT_URL` (on Netzilo Cloud `https://srv.netzilo.com`), `NZ_LOG_LEVEL`, and so on.
  `NZ_` needs an image built on 2026-11-26 or later; an older image reads only `NB_`, which
  every version still accepts: an older image given only `NZ_SETUP_KEY` never enrolls.
- **Identity.** The volume holds `config.json`, whose WireGuard key is the peer. Stopping
  or restarting the container neither logs the peer out nor resets its configuration (since
  5.6.645 a stop never does; older images got this from `NZ_KEEP_IDENTITY_ON_STOP=true`,
  which the images still set and current clients no longer read), so a restarted,
  recreated or upgraded container with the same volume is the same peer and the setup key
  is not used again. Without the
  volume every new container enrolls as a new peer; for short-lived containers use an
  **ephemeral** setup key (peers removed 10 minutes after going offline).
- **`NZ_CONFIG_KEY` (5.8.801 and later).** A container cannot read the host's hardware
  serial numbers, so it has no device id of its own. `NZ_CONFIG_KEY` is that id: when the
  serials come back empty on Linux, the client uses it as the device's id and encrypts the
  WireGuard key in `config.json` with it (§10.1). Rules:
  - **one value per container**, random (32 hex characters). Two containers with the same
    value share a device id, and either one can read the other's key;
  - **keep it with the volume**: recreate or upgrade the container with the same value. A
    different value cannot read the stored key, so the container starts with a new key and
    enrolls again as a new peer (with the setup key still set; otherwise it stays logged out);
  - without it a container stores its key in plain text, as before 5.8.801, and still works;
  - in Kubernetes keep it in a secret next to the setup key; a value shared by every
    replica of a Deployment gives them one device id, so use a StatefulSet or one secret
    key per pod when that matters;
  - a host or VM that has serials uses them: the variable is ignored there.
- **Rootless routing peer or exit node.** The client's userspace forwarder accepts the
  routed TCP, UDP and ICMP echo and opens ordinary connections from the container, so the
  routed network or the internet sees the container's (pod's) address: masquerade is
  implicit, and no `ip_forward`, firewall rule or sysctl is touched. Without `NET_RAW`,
  ping is relayed with the image's `ping` binary (Docker and CRI-O allow unprivileged ping
  by default). Throughput is lower than the kernel image's.
- **Rootless as a plain peer.** It has no TUN device: the container's own processes reach
  other peers only through the client's local SOCKS5 proxy. A container that must use
  Netzilo routes itself needs the kernel image.
- **What a container peer reports.** OS is the image's (Red Hat Enterprise Linux 9 for the
  rootless image, Alpine for the kernel one), kernel and Virtual Device are the host's
  (Docker Desktop reads as a VM). Firewall, antivirus, disk encryption and screen lock read
  false; the Netzilo Extension item is false on Linux (`21-posture-checks.md`). Keep
  endpoint posture checks off policies whose source groups contain container peers.

**Kubernetes and OpenShift routing peers.** Reusable **ephemeral** setup key with an
auto-group (e.g. `kubernetes-routers`) stored in a secret, then a Deployment of the rootless
image; no exemption or extra SCC is needed:

```yaml
      containers:
        - name: netzilo
          image: ghcr.io/netzilo/net-client:rootless-latest
          env:
            - name: NZ_SETUP_KEY
              valueFrom: {secretKeyRef: {name: netzilo-setup-key, key: key}}
            - name: NZ_MANAGEMENT_URL
              value: https://<management>
            # optional with emptyDir (each pod is a new peer anyway); with a persistent
            # volume per pod, give each pod its own value
            # - name: NZ_CONFIG_KEY
            #   valueFrom: {secretKeyRef: {name: netzilo-setup-key, key: config-key}}
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            runAsNonRoot: true
            capabilities: {drop: ["ALL"]}
          volumeMounts: [{name: state, mountPath: /var/lib/netzilo}]
      volumes: [{name: state, emptyDir: {}}]
```

Then a route whose routing peer group is `kubernetes-routers` (routing peers must be
Linux) and a policy from the route's users to that group. `replicas: 3` gives high
availability. An `emptyDir` gives each pod a new peer (cleaned up by the ephemeral key); a
persistent volume per pod keeps identities. Air-gapped clusters mirror
`ghcr.io/netzilo/net-client` to their registry.

**Diagnosis.** `docker logs netzilo` / `kubectl logs`: a refused setup key or a wrong
management address shows there. Every restart creates a new peer → no volume at the
state path, an image from before 2026-11-26, or a different `NZ_CONFIG_KEY` on each run
(log: `the WireGuard key in the config was encrypted on another device: starting with a new
key; enroll this device again`). Peers cannot reach the routed network →
the policy to the routing group, the route enabled, masquerade on for the kernel image.

---

## 7. Upgrading clients

| Platform | Procedure | Notes |
|---|---|---|
| Windows | run the new installer in any form (the MSI for managed devices, `nz_installer_64.exe /S`, or `netzilo_setup.exe`) | in-place upgrade, no "already installed" prompt: services and drivers are stopped, old files set aside, config and enrollment kept — **unless** the file is tenant-named or you pass a `CONFIGFILE` containing `apiurl`, which replace the device's identity (`48` §8, §10.3). If a running driver cannot be replaced, `HKLM\System\CurrentControlSet\Control\NetziloPendingReboot` is set and the next install says "Please reboot computer and try again." — reboot, then run it again (`40-windows-hosts.md` §2) |
| macOS | install the new pkg | postinstall re-installs the service; enrollment kept |
| Linux | replace `/usr/bin/netzilo` and `sudo netzilo service restart` (keeps the device), or re-run the one-liner (re-enrols) | **the one-liner runs the installed client's `service uninstall`**, which frees the device: a 5.6.645+ client deregisters it (the server deletes the peer), an older one logs it out and resets its key (the old peer stays; delete it). Either way run `netzilo up --setup-key` again, or the person signs in again on an SSO device. Replacing the binary and restarting keeps enrolment on a 5.6.645+ client (a restart only disconnects); a client older than 5.6.645 logs out on that restart too (`06` **Service safety**) |

Version check: `netzilo version`; the desktop app's tray menu shows **Version → GUI** and
**Service** and, when an update exists, **Download latest version**. The dashboard flags peers older than the latest release
with "Update available". The client's in-app update URL
(`pkg.netzilo.com/releases/latest/version`) currently returns 404, so in-app update
notifications may not work; direct users to the download links above.

---

## 8. Fleet deployment patterns

### 8.1 Servers / IaC
Reusable setup key with usage limit and auto-groups; `netzilo up --setup-key` in
cloud-init/Ansible; `--hostname <name>` to control the peer name. Use `ephemeral` keys for
autoscaling groups.

### 8.2 End-user laptops (SSO)
Push the installer silently; users open the desktop app, press **Connect** on **Default
Workplace** and sign in (point the default at your server with `NETZILOSRV` or the
service's `--management-url`, `47-agentic-access-workplace.md` §9.2). Configure
**Peer login expiration** (Settings → Authentication) to force periodic re-auth. Peers
added with setup keys are exempt from login expiration (toggle disabled for them).

### 8.3 Headless devices acting as a user (AI agents, CI)
`netzilo deploy-user` provisions a user + PAT in one step and stores the PAT locally:

```bash
netzilo deploy-user --fullname "Build Agent 01" --email build01@example.com \
  --groups "Agents" --tokenname build01 --tokenexp 180 \
  --servicetoken nzl_<admin-or-service-user-PAT> --apiurl https://<domain>
netzilo up   # uses the stored pat.dat automatically
```

Or store an existing PAT: `netzilo deploy-user --usertoken nzl_… --apiurl https://<domain>`.
Or simply `NETZILOPAT=nzl_… netzilo up`. PAT file: Linux `~/.config/netzilo/pat.dat`,
macOS `~/Library/Application Support/Netzilo/pat.dat`, Windows `%PROGRAMDATA%\Netzilo\pat.dat`
(encrypted). A JSON config file is accepted with `--config-file` and expands `${VAR}`.

### 8.4 Corporate proxies
`netzilo up --proxy http://proxy.corp:3128` (or `socks5://…`, or `--proxy auto` to use
system settings) routes management/signal/TURN traffic through the proxy. Persisted in
config. If gRPC over HTTP/2 is blocked, `NB_FORCE_WS=1` uses WebSocket transport.

### 8.5 Pre-shared key
`netzilo up --preshared-key <psk>` on every peer that should talk together; peers with
different or no PSK cannot communicate. Rarely needed; document it if used.

### 8.6 Routing peers / exit nodes
Linux only. Size ≥ 2 vCPU/4 GB for small sites (docs recommend 4 vCPU/8 GB). Enroll with a
setup key, then Dashboard → Network → Routes → Add Route (range or domains, routing peer
or Linux peer group, distribution groups, masquerade on unless the LAN routes back to
`100.64.0.0/10`). Exit node = route `0.0.0.0/0` via Peers → ⋮ → Add Exit Node; add a DNS
server with no match domains for the same distribution groups so DNS leaves via the exit
node. IPv6 default routes are blocked. Clients pick the route by metric (lower wins); users
can override with `netzilo routes select`.

---

## 9. Post-install verification checklist

```bash
netzilo status -d
```

- `Management: Connected`, `Signal: Connected`, `Relays: N/N Available`
- `Netzilo IP: 100.x.y.z/16` and `FQDN`
- `Interface type: Kernel` (Linux with module) or `Userspace` (macOS always, Windows always)
- Peers show `Status: Connected`; `Connection type: P2P` preferred; `Relayed` means UDP is
  blocked somewhere (works, higher latency)
- Dashboard → Peers shows the device online with the expected groups

If the device is missing from the dashboard, the peer is enrolled against a different
management URL — check `grep ManagementURL /etc/netzilo/config.json`.

---

## 10. What enrollment changes on the device

- Creates the WireGuard interface (`wt0`/`utun100`), adds routes for `100.64.0.0/10` and
  any distributed routes, installs firewall rules (nftables/iptables on Linux, userspace
  filter elsewhere) implementing the account's policies.
- Configures DNS for the peer domain (`systemd-resolved`/NetworkManager/`resolv.conf`
  on Linux; `scutil` state on macOS; NRPT rule `Netzilo-Match` and interface DNS on
  Windows). Restored on `netzilo down` or service stop; an unclean shutdown is repaired
  on next start.
- Generates the `Netzilo Edge CA` (`netzilo-ca.pem` in the config dir) and trusts it in
  the OS store; sets `NODE_EXTRA_CA_CERTS` system-wide so Node-based tools accept
  intercepted TLS. This supports the AI security features (see
  `10-ai-security-aidr.md`). On macOS non-root installs an authorization dialog
  "Netzilo AI Edge needs to install its CA certificate…" appears — cancelling leaves the
  CA untrusted and TLS inspection non-functional until `sudo netzilo service restart`.
- Starts the local loopback services listed in §0. Port conflicts on 41336, 41337 or
  41339 must be resolved with `--web-server-port` (41336; 41337 follows it) and
  `--socks5-port` (41339).

### 10.1 The device's key in `config.json` (5.8.801 and later)

The WireGuard private key in `config.json` is the device's identity: whoever has it is that
peer. On macOS, Windows and Linux the client stores it encrypted (`"PrivateKey": "enc:v1:…"`)
with a key derived from the device's hardware serial numbers, decrypts it in memory when it
starts, and encrypts it again whenever it writes the file.

| Situation | What happens |
|---|---|
| Upgrade from a client before 5.8.801 | the plain key is encrypted the first time the new client reads the config; the same key, so the device stays the same peer |
| `config.json` copied to another device | it does not decrypt there: that device starts with a new key (log `…encrypted on another device: starting with a new key; enroll this device again`) and must be enrolled; the original device is untouched |
| The serials cannot be read right now (a firmware or permission fault) | the client does **not** start (`the WireGuard key in the config is encrypted to this device's hardware, which cannot be read now`) rather than replace the key; fix the fault and restart the service. The file is left as it was |
| A device without serials (a container without `NZ_CONFIG_KEY`, some VMs) | the key stays plain, as before |
| Motherboard replaced (new serials) | as a copy: a new key, enroll again; delete the old peer |
| Downgrade below 5.8.801 | the older client cannot read `enc:v1:` and fails to start; remove `config.json` and enroll again, or stay on 5.8.801 or later |
| iOS, Android | not affected: the key is stored as before |

Same-serial hardware (cloned VMs, boards with placeholder serials such as `To be filled by
O.E.M.`) derives the same key on each copy; the encryption then only stops copying to a
different kind of machine.

## 11. Platform details that cause first-install tickets

**macOS needs three approvals, not one.** A network extension, a separate endpoint
security extension, and Full Disk Access for the security monitor. Approving only the
first leaves the tunnel working while the inspection and security features silently do
nothing, which is then reported as "the AI features don't work". Under device management,
pre-approving the two extensions does not cover Full Disk Access; that needs its own
privacy preferences profile.

**Windows has three installer forms, and the online one is wrong for managed rollouts.**
`netzilo_setup.exe` downloads the real package from `pkg.netzilo.com` while it runs; from
a deployment tool's system context, which has no user proxy, or on a machine without
internet, it stops with "failed to download installer." and the tool reports a failed or
silent install — and it exits 0 even when it failed. Use the **MSI** (`/qn /norestart`,
device context) for every managed rollout, including group-policy software installation
and Intune Win32 apps; the offline EXE's `NONADMIN=`/`CONFIGFILE=` parsing is fragile
(`48` §5). A deployment run in user context on a standard account stops at a UAC prompt
and fails; one run with `NONADMIN=1` yields a non-admin install (userspace networking, no
drivers or workspace), which is reported later as "the AI features are missing". Always
deploy with `/l*v` to a path outside `%ProgramData%\Netzilo`: a failed install's rollback
deletes that folder, its install logs included. `installer_internal.log` there is
encrypted and is for Netzilo support only. Every switch and exit code: `48`.

**Linux has an optional desktop app** (`netzilo-ui`: tray icon and Workplace window)
distributed separately from the command-line client. It needs the GTK 3 and WebKitGTK 4.1
libraries of the desktop. On desktop environments that do not show legacy tray icons,
notably stock GNOME, it needs an indicator extension before the icon appears. A missing
icon is a desktop environment issue, not a client fault.

**Enterprise-managed configuration for mobile is not available.** The management server
address cannot be pre-seeded through mobile device management; users set it in the app.
Do not promise a zero-touch mobile rollout.

**On hardened Kubernetes, use the rootless image for routing peers.** It needs no
capabilities and passes restricted pod security and OpenShift `restricted-v2` (§6). The
kernel image needs `NET_ADMIN` and a TUN device, which those clusters refuse: the pod is
rejected rather than misbehaving, so it needs an exemption arranged before deploying.

**Security tooling on Linux can block the client silently.** Where mandatory access
control is enforcing, denials appear in the host's audit log rather than in the client's
own log. No policy ships with the product. Check the audit log when a routing peer fails
to apply firewall rules or create its interface with no explanation.

## 12. What Cloud customers must allow outbound

Customers of the hosted service often need to tell their own network team what to permit.
They need outbound access on the standard secure web port to the Netzilo dashboard and
management hostnames, and outbound access for relay traffic on the relay ports so that
devices behind restrictive networks can still connect.

Two practical points. Allow the hostnames rather than addresses wherever the customer's
equipment supports it, because addresses can change. And if the customer's network
performs interception, exempt these hostnames, because the client validates the
certificate itself and interception will break the connection in a way that looks like an
outage.
