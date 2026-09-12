---
id: '19'
title: Install Netzilo Server on Your Own Server
requires:
- server-shell
executable_on:
- netzilo-harness
- human-operator
chars: 16141
sections:
- id: step-1-check-the-prerequisites
  title: Step 1 — Check the prerequisites
  chars: 2581
- id: step-2-run-the-installer
  title: Step 2 — Run the installer
  chars: 416
- id: step-3-answer-the-prompts
  title: Step 3 — Answer the prompts
  chars: 732
- id: step-4-choose-how-https-is-secured
  title: Step 4 — Choose how HTTPS is secured
  chars: 654
- id: step-5-log-in
  title: Step 5 — Log in
  chars: 796
- id: step-6-restrict-administration-access
  title: Step 6 — Restrict administration access (recommended)
  chars: 2014
- id: step-7-check-that-the-server-sees-your-real
  title: Step 7 — Check that the server sees your real address
  chars: 1695
- id: optional-unattended-scripted-install
  title: Optional — Unattended (scripted) install
  chars: 1722
- id: managing-your-server
  title: Managing your server
  chars: 3285
- id: troubleshooting
  title: Troubleshooting
  chars: 1543
- id: uninstall
  title: Uninstall
  chars: 170
- id: need-help
  title: Need help?
  chars: 156
---
# Install Netzilo Server on Your Own Server

Netzilo Server is a self-hosted secure-networking platform (management, signal,
dashboard, identity, and TURN relay). This guide installs the **complete stack
on a single Ubuntu server you control** — a cloud VM, a VPS, or bare metal — in
one command, with an automatic HTTPS certificate.

Total time: about **5–10 minutes**.

---

## Step 1 — Check the prerequisites

**A server**

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| Operating system | Ubuntu 22.04 LTS (20.04 / 24.04 also work) | Ubuntu 22.04 LTS |
| CPU | 2 vCPU | 2 vCPU (up to about 1,000 devices online at once; 4 vCPU up to about 3,000) |
| Memory | 4 GB RAM | 8 GB RAM (16 GB with 4 vCPU) |
| Disk | 40 GB | 40 GB SSD |
| Access | `root` (or a user with `sudo`) | `root` |

Published applications for many users at once need more: count each user with an
application open as one more device online, and plan 8 vCPU / 16 GB for about 1,000 such
users.

**A domain name**

You need a domain (or subdomain) — for example `go.example.com` — and you must
point its **DNS `A` record at your server's public IP address _before_ you
install.** This is required so the server can obtain a free HTTPS certificate.

> Example: if your server's public IP is `203.0.113.10`, create this DNS record:
> `go.example.com  →  A  →  203.0.113.10`
>
> DNS changes can take a few minutes to take effect. You can verify with:
> `ping go.example.com` — it should reply from your server's IP.

**Open firewall ports**

Make sure your server / cloud security group **and** any firewall on the server itself
(`ufw`, `firewalld`) allow inbound traffic on:

| Port(s) | Protocol | Needed? | Purpose |
|---------|----------|---------|---------|
| `443` | TCP | Required | Dashboard, API, login, and the connection every client keeps open to the server |
| `80` | TCP | Required | HTTPS certificate validation + redirect to HTTPS |
| `3478` | UDP | Required | Relay service (STUN/TURN) — how clients find each other |
| `49152–65535` | UDP | Required for relayed connections | The relay hands each relayed connection a port from this range; without it, clients that cannot connect directly will not connect at all |
| `5349` | TCP | Recommended | Relay over TLS — the fallback for clients on networks that block UDP (only active once a certificate is configured for the relay; ask support) |
| `3478` TCP, `5349` UDP | — | Optional | The relay listens on them but clients are never sent there; opening or closing them changes nothing |
| `8443` | TCP | Required for clientless access | The gateway that lets browsers with only the Netzilo extension reach your internal apps; open it from your users' networks if you will use that |
| `22` | TCP | Your address only | SSH — your own administrative access |

The relay is a separate service on its own ports; it does **not** run through `443`, and
neither does the gateway on `8443`.

---

## Step 2 — Run the installer

Log in to your server over SSH, then run this **single command**:

```bash
curl -fsSL https://pkg.netzilo.com/download/install-netzilo.sh | sudo bash
```

That's it. The installer will:

1. install everything it needs (Docker), automatically;
2. download the latest Netzilo Server software;
3. start the whole platform;
4. secure it with a free, auto-renewing HTTPS certificate.

---

## Step 3 — Answer the prompts

The installer asks a few questions. Have these ready:

| You'll be asked for | Example | Notes |
|---------------------|---------|-------|
| **Domain (FQDN)** | `go.example.com` | The domain you pointed at this server in Step 1. |
| **Public IP** | `203.0.113.10` | This server's public IP address. |
| **Admin first name** | `John` | The first administrator. |
| **Admin last name** | `Doe` | |
| **Admin email** | `admin@example.com` | This becomes your **login username**. |
| **Admin password** | `••••••••••••` | At least **12 characters**, with an uppercase letter, a lowercase letter, a number, and a symbol. |
| **HTTPS certificate** | `1` | Choose how HTTPS is secured — see Step 4. |

---

## Step 4 — Choose how HTTPS is secured

When prompted, pick one:

**Option 1 — Let's Encrypt (recommended, the default)**
A trusted certificate is obtained and renewed automatically, for free. This is
the right choice for almost everyone. It requires that your domain points at
this server (Step 1) and that ports 80 and 443 are open (Step 1).

**Option 2 — Use your own certificate**
If your organization already has a certificate, choose this and provide the file
paths when asked:
- the **full-chain certificate** (your certificate plus any intermediates), and
- the matching **private key**.

A wildcard certificate (`*.example.com`) is fine.

---

## Step 5 — Log in

When the installer finishes, it prints your dashboard address and credentials.

1. Open **`https://<your-domain>`** in a browser (e.g. `https://go.example.com`).
2. Sign in with the **admin email** and **password** you entered. That password stays in
   use: no change is asked for at first login unless the install set
   `NETZILO_ADMIN_PASSWORD_CHANGE_REQUIRED` (see the unattended install below). The
   `CREDENTIALS` file says you will be required to change it in every case; that line is
   printed regardless.

Your credentials are also saved on the server at:
`/opt/netzilo/CREDENTIALS`

> The first time you open the dashboard, it may take a minute for the HTTPS
> certificate to be issued. If your browser shows a security warning, wait a
> minute and refresh.

---

## Step 6 — Restrict administration access (recommended)

Your server's sign-in service (Zitadel) also exposes administration APIs and an admin
console on your domain. Limit them to your own addresses. Signing in keeps working for
everyone.

1. Note the public IP addresses your administrators work from (on an admin machine:
   `curl -s https://ifconfig.me`).
2. Back up the proxy configuration on the server:
   ```bash
   cd /opt/netzilo && sudo cp Caddyfile Caddyfile.bak-$(date +%F-%H%M)
   ```
3. Open `/opt/netzilo/Caddyfile` and find the block that starts with your domain
   (`<your-domain>:443 {`). Inside it, after the `import` lines, add these lines with your
   administrators' addresses in place of the examples. Keep `private_ranges`: the Netzilo
   server itself needs it.
   ```caddyfile
       @zitadel_admin {
           path /admin/v1/* /management/v1/* /auth/v1/* /system/v1/* /v2/* /v2beta/* /resources/v3alpha/* /zitadel.* /openapi/* /debug/* /ui/console /ui/console/*
           not remote_ip private_ranges 203.0.113.10/32
       }
       respond @zitadel_admin "Forbidden" 403
   ```
4. Check and apply the change:
   ```bash
   sudo docker exec caddy caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
   sudo docker exec caddy caddy reload --config /etc/caddy/Caddyfile --adapter caddyfile
   ```
   The first command must end with `Valid configuration`, and the second must show no
   error.
5. Test it from a computer that is **not** on your list:
   - `curl -s -o /dev/null -w '%{http_code}\n' https://<your-domain>/admin/v1/healthz`
     prints `403`;
   - `curl -s -o /dev/null -w '%{http_code}\n' https://<your-domain>/oauth/v2/keys`
     prints `200`;
   - signing in to the dashboard still works.

   From one of your listed addresses, `https://<your-domain>/ui/console` must open.
6. To undo it, copy the backup back over `Caddyfile` and run the reload command from
   step 4 again.

Upgrades keep this setting. After each upgrade, run the test in step 5 again.

## Step 7 — Check that the server sees your real address

Netzilo Server records each caller's address, shows it in the activity log, and uses it for
location checks and for **Restrict admin access** (Settings → Permissions), which limits administrators to
listed addresses. The proxy on your server must set that address itself.

1. Check the proxy configuration on the server:
   ```bash
   sudo grep -nA3 -E 'reverse_proxy (/api/\*|/management\.ManagementService/\*)' /opt/netzilo/Caddyfile
   ```
   Both routes must be followed by `header_up X-Forwarded-For {remote_host}` and
   `header_up X-Real-IP {remote_host}`. Servers installed with the current installer have
   them. If a route has no such lines, upgrade the server (see *Managing your server*): the
   upgrade adds them.
2. Test it from a computer outside the server. Create a token first: Team → Users → your
   user → Create Access Token. Then run, with your domain and token:
   ```bash
   curl -s -X PUT "https://<your-domain>/api/tenant/admin-access" \
     -H "Authorization: Token <your token>" -H 'Content-Type: application/json' \
     -H 'X-Real-IP: 198.51.100.77' \
     -d '{"enabled":true,"allowed_ips":["192.0.2.1"]}'
   curl -s https://ifconfig.me
   ```
   The first command changes nothing. It answers `your address <A> is not in the allowed ips`,
   and `<A>` must be the address the second command prints. If it shows `198.51.100.77` or a
   private address, don't turn on Restrict admin access; contact Netzilo support with the output.

If another proxy or load balancer of yours sits in front of this server, it must pass your
users' real addresses on; ask Netzilo support for the setting that fits it.

---

## Optional — Unattended (scripted) install

To install without any prompts — for automation — put the answers in a file that only
`root` can read, run the installer with `--yes`, and delete the file afterwards. Do not
type the password on the command line: it would be saved in your shell history, and
passwords containing `'`, `$`, `` ` `` or `!` break there. Typing it at the hidden prompt
below and storing it with `printf '%q'` keeps any password intact.

```bash
umask 077
IFS= read -r -s -p 'Admin password: ' PW; echo
{
  printf '%s=%q\n' NETZILO_DOMAIN           go.example.com
  printf '%s=%q\n' NETZILO_PUBLIC_IP        203.0.113.10
  printf '%s=%q\n' NETZILO_ADMIN_FIRST_NAME 'John'
  printf '%s=%q\n' NETZILO_ADMIN_LAST_NAME  'Doe'
  printf '%s=%q\n' NETZILO_ADMIN_EMAIL      admin@example.com
  printf '%s=%q\n' NETZILO_ADMIN_PASSWORD   "$PW"
  printf '%s=%q\n' NETZILO_TLS_MODE         letsencrypt
} | sudo sh -c 'umask 077; cat > /root/netzilo-install.env'
unset PW

curl -fsSL https://pkg.netzilo.com/download/install-netzilo.sh -o install-netzilo.sh
sudo bash -c 'set -a; . /root/netzilo-install.env; set +a; NETZILO_ASSUME_YES=1 bash install-netzilo.sh --yes'
sudo rm -f /root/netzilo-install.env
```

To use your own certificate instead, replace the `NETZILO_TLS_MODE` line with:

```bash
  printf '%s=%q\n' NETZILO_TLS_MODE  provided
  printf '%s=%q\n' NETZILO_CERT_FILE /root/certs/fullchain.pem
  printf '%s=%q\n' NETZILO_KEY_FILE  /root/certs/privkey.pem
```

If someone else entered these values for you (for example through a support chat), add
`printf '%s=%q\n' NETZILO_ADMIN_PASSWORD_CHANGE_REQUIRED true` to the file: you will then
be asked to choose a new password at your first login.

---

## Managing your server

Everything is installed under **`/opt/netzilo`** and runs as Docker containers.
Run these from that directory:

```bash
cd /opt/netzilo

sudo docker compose ps          # see what's running
sudo docker compose logs -f     # follow logs (Ctrl-C to stop)
sudo docker compose restart     # restart the platform
sudo docker compose down        # stop the platform
sudo docker compose up -d       # start it again
```

**Back up:**

Nothing is backed up automatically. Your data is in the database volumes and in the
configuration files next to the compose file — `management.json`, `zitadel.env`,
`docker-compose.yml`, `Caddyfile`, `dashboard.env`, `turnserver.conf`, and your certificate
files if you provided your own. A backup that is missing any of these cannot be restored,
so use a backup that **fails closed**: it captures every one of them or reports failure
and exits non-zero. Netzilo support (or the operator who installed the server) will give
you the backup script and daily schedule; run it once by hand and check that it ends with
`BACKUP OK`. Keep copies off the server, and rehearse a restore onto a separate test
machine at least once — until a restore has been proven, you do not have a backup.

**Update to the latest version:**

Back up first (see "Back up" above). Then update one Netzilo component at a time and
check it before the next. Name the service; do not pull everything at once, because that
also moves the proxy, relay and cache to whatever their upstream latest happens to be.

```bash
cd /opt/netzilo
for s in zitadel management dashboard gateway signal; do
  sudo docker compose pull "$s"
  sudo docker compose up -d --no-deps "$s"
  sudo docker compose ps "$s"            # wait for Up, then open the dashboard
done
```

Your data is in named volumes and in files next to this compose file; updating containers
does not touch it. Never add `-v` to `docker compose down`: it erases the server.

To update, use the install script's upgrade command. Check first that the script you
fetch has it; an older script erases the server when run again:

```bash
curl -fsSL https://pkg.netzilo.com/download/install-netzilo.sh > /tmp/nz-wrapper.sh
grep -q -- '--upgrade' /tmp/nz-wrapper.sh && echo "safe to upgrade" || echo "STOP: this script would erase the server"
```

If it says safe:

```bash
curl -fsSL https://pkg.netzilo.com/download/install-netzilo.sh | sudo bash -s -- update all        # everything
curl -fsSL https://pkg.netzilo.com/download/install-netzilo.sh | sudo bash -s -- update gateway    # one component
curl -fsSL https://pkg.netzilo.com/download/install-netzilo.sh | sudo bash -s -- install reverse-proxy   # add published applications
```

Each command backs up your configuration (and the database for the whole-server upgrade)
to `/opt/netzilo/backups/` before it changes anything, and prints how to roll back: three
lines that copy the files back and restart. If something is wrong after an update, run
those lines and tell support which folder you used. Those folders contain your server's
secrets: once the server works, delete the old ones (`sudo rm -rf
/opt/netzilo/backups/<folder>`). They are a rollback for one update, not a backup of your
server; keep the backup from the operations guide running.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Browser shows a certificate warning | The HTTPS certificate hasn't been issued yet, or DNS isn't pointing here | Confirm `A` record → server IP, ports 80/443 open, then wait a minute and refresh |
| "Let's Encrypt will FAIL until the A record points here" warning during install | Domain doesn't resolve to this server yet | At `Continue anyway? [y/N]` answer `N`: nothing is installed yet; fix the DNS `A` record (Step 1), then run the installer again. If you continued anyway, no re-run is needed: fix the `A` record and the certificate is requested again on its own; to retry at once, `sudo docker compose restart caddy` in `/opt/netzilo` |
| Can't reach the dashboard at all | Firewall/security group blocking 80/443 | Open the ports in Step 1 |
| Clients sign in but cannot reach each other | Relay ports blocked (in the cloud firewall or on the server itself) | Open `3478/udp`, `49152–65535/udp` and `5349/tcp` (Step 1) |
| Browsers with the extension show "Private access: unavailable" or cannot open internal apps | The gateway port is closed, or clientless access is not switched on | Open `8443/tcp` (Step 1); ask your operator to switch on Settings → Permissions → Allow clientless access |
| Password rejected during install | Doesn't meet the policy | Use 12+ chars with upper, lower, number, and a symbol |

To see what happened during install, check the logs:

```bash
sudo docker compose -f /opt/netzilo/docker-compose.yml logs
```

---

## Uninstall

To remove Netzilo Server completely (this deletes all data):

```bash
cd /opt/netzilo
sudo docker compose down --volumes
sudo rm -rf /opt/netzilo
```

---

## Need help?

Contact **support@netzilo.com** with your server's OS version and the output of
`sudo docker compose -f /opt/netzilo/docker-compose.yml ps`.
