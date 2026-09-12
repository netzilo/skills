---
id: '02'
title: Netzilo Server — Day-2 Operations Runbook
requires:
- server-shell
executable_on:
- netzilo-harness
- human-operator
chars: 148186
sections:
- id: '1'
  title: Know which layout you are on
  chars: 2380
- id: '2'
  title: Service inventory and health
  chars: 6557
- id: '3'
  title: Start / stop / restart
  chars: 1203
- id: '4'
  title: Upgrading
  chars: 31442
- id: '5'
  title: Configuration changes
  chars: 3120
- id: '6'
  title: Backup
  chars: 16919
- id: '7'
  title: Restore
  chars: 9361
- id: '8'
  title: TLS certificates
  chars: 3490
- id: '9'
  title: Changing the server domain
  chars: 965
- id: '10'
  title: Re-running the installer — DESTRUCTIVE
  chars: 1593
- id: '11'
  title: Firewall reference
  chars: 2955
- id: '12'
  title: Marketplace-specific items
  chars: 2828
- id: '13'
  title: Capacity and sizing
  chars: 6184
- id: '14'
  title: Decommission
  chars: 566
- id: '15'
  title: Quick reference
  chars: 884
- id: '16'
  title: Answers to the architecture questions customers ask
  chars: 3073
- id: '17'
  title: Migrating the database engine
  chars: 1191
- id: '18'
  title: Keeping the geolocation database current
  chars: 620
- id: '19'
  title: Certificate noise that is not a fault
  chars: 663
- id: '20'
  title: AI data retention
  chars: 2487
- id: '21'
  title: Several Management and Signal replicas (multi-pod)
  chars: 20130
- id: '22'
  title: Where network maps are computed, and which clients are admitted
  chars: 10541
- id: '23'
  title: '`management.json` reference'
  chars: 4081
- id: '24'
  title: Tuning a server installed before December 2026
  chars: 13846
---
# Netzilo Server — Day-2 Operations Runbook

**Audience:** an AI operator administering a customer's self-hosted **Netzilo Server**
(on-prem installer, AWS Marketplace AMI, or Azure Marketplace managed application).
This document covers everything after installation: inspecting, upgrading, backing up,
restoring, rotating certificates, tuning, and decommissioning.

Some procedures below (backup, restore, certificate switching, rollback) are not
provided as vendor scripts; they follow from the shipped configuration and should be
executed step by step as written. Several sections also point out hardening the shipped
configuration does not include (log rotation, binding Redis to loopback, backups); raise these with
the customer proactively.

Before any destructive step (an upgrade §4, a restore §7, §9, §10, §14, §17, anything
with `down --volumes`, `rm`, or a re-run of the installer) you MUST pass the backup gate
(§6.3: a complete, checksum-verified backup less than an hour old), state exactly what
will be lost, and get the customer's explicit "yes". No passing gate, no destructive
step.

---

## 1. Know which layout you are on

There are two on-disk layouts. Determine the layout first; every command depends on it.

| Delivery path | Compose directory (`$C`) | State files | Extra services |
|---|---|---|---|
| **On-prem installer** (`curl … install-netzilo.sh \| sudo bash`) | `/opt/netzilo` | `/opt/netzilo/CREDENTIALS`, `/opt/netzilo/netzilo-state.env` | none |
| **AWS AMI / Azure image** | `/opt/netzilo/run` | `/opt/netzilo/CREDENTIALS`, `/opt/netzilo/netzilo-state.env`, `/opt/netzilo/metering.env`, `/opt/netzilo/.provisioned` | `netzilo-firstboot.service`, `netzilo-first-login.service`, `netzilo-metering.timer` |

Detect it:

```bash
if [ -f /opt/netzilo/run/docker-compose.yml ]; then C=/opt/netzilo/run; else C=/opt/netzilo; fi
echo "compose dir: $C"; ls -la "$C"
```

Every `docker compose` command in this document must be run from `$C` (or with
`-f $C/docker-compose.yml`). The public README's `cd /opt/netzilo && docker compose …`
only works on the on-prem layout; on marketplace images it fails with "no configuration
file provided".

Files in `$C` and what they hold:

| File | Purpose | Secrets inside |
|---|---|---|
| `docker-compose.yml` | 10 services (9 without the gateway, 11 with `reverse-proxy`), images, volumes, management env/command, gateway and reverse-proxy options | Postgres admin password, `NETZILO_MSP_KEY`, `SUPPORT_WORKER_TOKEN` |
| `Caddyfile` | reverse proxy + TLS; all routes for dashboard, API, gRPC, Zitadel | — |
| `management.json` | management server config | `DataStoreEncryptionKey`, `InternalAPIToken`, IdP client secret, TURN password, `SupportConfig.WorkerToken`; with database encryption on, the `EncryptionConfig` block (a Vault token or a local key when those are used, `52-database-encryption.md`) |
| `zitadel.env` | Zitadel runtime config | **`ZITADEL_MASTERKEY`** (irreplaceable), DB passwords |
| `dashboard.env` | dashboard runtime config (auth, package mirror, workplace name) | `NETZILO_MSP_KEY` |
| `turnserver.conf` | coturn | TURN static credential |
| `.env` | plain-text copy of admin username/password | admin password |
| `machinekey/` | bootstrap service-account PAT (expired 30 min after install; harmless) | — |
| `certs/` | only in `provided`/`selfsigned` TLS modes: `fullchain.pem`, `privkey.pem` | private key |

Treat `$C` as a secrets directory (it is `root`-owned; keep it that way).

---

## 2. Service inventory and health

```bash
cd "$C" && sudo docker compose ps
```

Expected: 11 containers — `caddy`, `coturn`, `dashboard`, `management`, `signal`,
`zitadel`, `gateway`, `ai-retention`, `support-worker` (healthy), `postgres` (healthy),
`redis` (healthy); 12 with `reverse-proxy` (published applications, only when an
application domain was given at install, `44-published-applications.md` §8).
One fewer on a plain-HTTP install and on installs made before the gateway existed (add it
with `43-clientless-access-gateway.md` §6); one fewer again on servers installed before the
AI data retention job existed (§20). Only
`db` (`postgres`), `redis` and `support-worker` report health — the first two from compose
healthchecks, the worker from the `HEALTHCHECK` in its image; the others show plain `Up`.

| Container | Image | Listens | Role |
|---|---|---|---|
| `caddy` | `caddy:latest` | host `80`, `443` | TLS termination, routes all HTTP/gRPC to the others |
| `dashboard` | `ghcr.io/netzilo/net-dashboard` | internal `:80` | admin UI |
| `management` | `ghcr.io/netzilo/net-management` | internal `:80` (HTTP API + gRPC, h2c) | control plane |
| `signal` | `ghcr.io/netzilo/net-signal` | internal `:10000` (gRPC h2c) | peer signaling |
| `zitadel` | `ghcr.io/netzilo/zitadel-build` | internal `:8080` | identity provider (OIDC) |
| `coturn` | `coturn/coturn:latest` | **host network**: `3478` tcp/udp, `5349` tcp/udp, relay `49152–65535/udp` | STUN/TURN relay |
| `postgres` | `postgres:16` | internal `5432` | databases `netzilo` (management) and `zitadel` |
| `redis` | `redis:latest` | published on host `6379`; requires a password generated at install | management store cache + Zitadel caches |
| `gateway` | `ghcr.io/netzilo/net-gateway` | host `8443` (HTTPS proxy); admin `:9090` internal only | clientless access: browsers with only the Netzilo extension reach internal resources through it; each browser session is a guest peer of its user. Serves the server's certificate (Caddy's data volume on Let's Encrypt installs, `certs/` otherwise). Configuration, logs and troubleshooting: `43-clientless-access-gateway.md` |
| `reverse-proxy` | `ghcr.io/netzilo/net-reverse-proxy` | internal `:8444` (plain HTTP, behind Caddy's `*.<application domain>` site on `443`); admin `:9090` internal only | published applications: users open a private web application at its own address in any browser after signing in at the dashboard; each request through the user's own tunnel (`vp-<n>-RPROXY`). Configuration, logs and troubleshooting: `44-published-applications.md` |
| `ai-retention` | the `postgres` service's image | no ports | deletes AI data past its retention every six hours (§20) |
| `support-worker` | `ghcr.io/netzilo/net-support-worker` | internal `:8080`, **no ingress** | AI Assistant agent: management calls it with the shared token, it calls management back at `http://management:80`, and reaches the owner-configured AI provider outbound; stateless, runbooks baked into the image. Configuration, token rotation and troubleshooting: `42-ai-assistant-self-hosted.md` |

Redis requires a password: the installer generates one and gives it to Management
(`RedisConfig.Password` in `management.json`) and to the identity provider (`zitadel.env`).
A server whose Redis has none gets one at its next upgrade (§4.10), which reports
`redis: requires a password now`. Keep the port off the network as well. Marketplace
deploys do not open 6379 in the cloud security group/NSG. On an on-prem host, Docker-published
ports bypass `ufw`: in `docker-compose.yml` change `- "6379:6379"` to
`- "127.0.0.1:6379:6379"` and `docker compose up -d redis`, or block 6379 at the perimeter.

### 2.1 End-to-end health gates (run from anywhere that resolves the domain)

```bash
D=<domain>
curl -sS -o /dev/null -w "dashboard  -> HTTP %{http_code}\n" "https://$D/"
curl -sS -o /dev/null -w "oidc       -> HTTP %{http_code}\n" "https://$D/.well-known/openid-configuration"
curl -sS "https://$D/.well-known/openid-configuration" | grep -o '"issuer":"[^"]*"'
curl -sS "https://$D/" | grep -oiE '<title>[^<]*</title>'          # expect <title>Netzilo</title>
echo | openssl s_client -connect "$D:443" -servername "$D" 2>/dev/null | openssl x509 -noout -issuer -dates
curl -sS -o /dev/null -w "mgmt api   -> HTTP %{http_code}\n" "https://$D/api/users"   # 401 = alive, auth required
```

| Gate | Expected |
|---|---|
| dashboard | `200` |
| OIDC discovery | `200`, `"issuer":"https://<domain>"` |
| TLS | issuer Let's Encrypt (or your CA in `provided` mode); `notAfter` in the future |
| management API unauthenticated | `401` (proves Caddy → management path works) |
| `docker compose ps` | 9 Up, postgres+redis+support-worker healthy |

Zitadel health from the host (Caddy proxies `/debug/*` to Zitadel):

```bash
curl -sS -o /dev/null -w "zitadel healthz -> %{http_code}\n" "https://$D/debug/healthz"
curl -sS -o /dev/null -w "zitadel ready   -> %{http_code}\n" "https://$D/debug/ready"
```

### 2.2 Logs

```bash
cd "$C"
sudo docker compose logs --tail=200 management
sudo docker compose logs --tail=200 zitadel
sudo docker compose logs --tail=100 caddy
sudo docker compose logs --tail=100 signal coturn dashboard
sudo docker compose logs --tail=200 gateway     # clientless access; its own lines start with "gateway:" (43 §10.1)
sudo docker compose logs --tail=200 reverse-proxy   # published applications; one access line per request, "gateway:" prefix too (44 §10.1)
sudo docker compose logs -f            # follow everything
```

Marketplace-image host logs: `/var/log/netzilo-firstboot.log`,
`journalctl -u netzilo-firstboot`, `journalctl -u netzilo-first-login`,
`/var/log/netzilo-metering.log`.

**No log rotation is configured.** Zitadel runs at `debug` log level, and servers
installed before December 2026 also have Caddy's `debug` on (turn it off: §24.3);
Docker's default json-file driver grows unbounded. Check
`sudo du -sh /var/lib/docker/containers/*/` periodically. Fix (safe, no data impact):
add to `/etc/docker/daemon.json`

```json
{ "log-driver": "json-file", "log-opts": { "max-size": "50m", "max-file": "5" } }
```

then `sudo systemctl restart docker && cd "$C" && sudo docker compose up -d`
(the daemon setting applies to containers created afterwards; `up -d --force-recreate`
applies it to the existing ones — this restarts the stack, ~1 minute of downtime).
Alternatively lower Zitadel verbosity: edit `ZITADEL_LOG_LEVEL=debug` → `info` in
`$C/zitadel.env` and `sudo docker compose up -d --force-recreate zitadel`.

---

## 3. Start / stop / restart

```bash
cd "$C"
sudo docker compose restart            # restart all (keeps containers; LE certs kept)
sudo docker compose restart management # one service
sudo docker compose stop               # stop everything (data kept)
sudo docker compose up -d              # start again
```

After a host reboot the stack comes back automatically (`restart: unless-stopped`, and
`always` for `zitadel` and `db`). Nothing needs to be run.

Avoid `docker compose down` unless needed: it removes containers. Data volumes survive
`down`. Where Caddy's Let's Encrypt storage lives depends on the install: current
installs keep it in the named volume `netzilo_caddy_data` (it survives `down`, and the
gateway reads the certificate from it); installs made before the gateway keep it inside
the caddy container itself (no volume), so any recreation of that container (`down` +
`up`, `up --force-recreate`, a new caddy image) makes Caddy re-issue the certificate on
the next HTTPS request. Usually fine; it matters near Let's Encrypt's rate limit of 5
duplicate certificates per week. Adding the gateway (`43-clientless-access-gateway.md`
§6) moves that storage into the named volume.

---

## 4. Upgrading

**Read this whole section before pulling anything.** An upgrade is the one routine
operation that can lose data or cause an outage on a healthy server, and both are
avoidable. The rules that keep it safe are short: back up first, record what is running,
change one component at a time, verify before the next, and never let third-party images
float.

### 4.0 What an upgrade can and cannot avoid

The server is a single host. The component being replaced stops for the seconds it takes
Docker to swap the container and for the new version to start. Zero downtime for that one
component is not achievable; what **is** achievable is no data loss, no dropped tunnels,
and no impact on components you did not touch.

**Data is safe by construction, provided you never remove volumes.** Every piece of
state lives in a named volume or a bind-mounted file, and neither `docker compose up -d`
nor `docker compose down` touches them.

| State | Where it lives | Survives container recreate |
|---|---|---|
| Netzilo database (internal mode) | named volume `…netzilo_db_data` | yes |
| Management data | named volume `…netzilo_management` | yes |
| Reverse-proxy peer identities (published applications) | named volume `…netzilo_reverse_proxy` | yes (`44-published-applications.md` §10.3) |
| Identity provider certificates | named volume `…netzilo_zitadel_certs` | yes |
| Cache | named volume `…netzilo_redis_data` | yes, and disposable (§4.6) |
| `management.json`, `Caddyfile`, `turnserver.conf`, `machinekey/` | files next to the compose file | yes |

Compose prefixes each volume with the project name (`netzilo_` on-premises, `run_` on
images); `sudo docker volume ls | grep netzilo_` shows the real names.

The three things that **do** destroy data: `docker compose down -v` or `docker volume rm`,
re-running the installer (§10), and a database restore over a newer schema. Nothing in
this section does any of them.

**What users experience while each component restarts.** Restart only what you are
upgrading; everything else keeps running untouched.

| Component restarting | Effect while it is down | Effect on tunnels |
|---|---|---|
| management | Dashboard and API unavailable; no policy or peer updates delivered | none; established tunnels keep passing traffic |
| signal | New peer-to-peer connections cannot be negotiated | none for connections already up |
| dashboard | Web UI unavailable | none |
| zitadel | Logins fail; existing sessions continue until their tokens expire | none |
| coturn | Relayed sessions drop and re-establish once it is back | only relayed peers, briefly |
| redis | Management waits for the cache to report healthy, then rebuilds it from the database | none |
| db | Everything that depends on it waits | none |

Schedule management and zitadel restarts for a quiet period. Dashboard and signal can be
done any time.

### 4.1 Pre-flight, every time

Skip none of these. Each one exists because omitting it has caused a support case.

**1. Find the compose file and confirm the stack is healthy before you change it.** An
upgrade never fixes a stack that is already broken; it hides the cause.

```bash
if [ -f /opt/netzilo/run/docker-compose.yml ]; then C=/opt/netzilo/run; else C=/opt/netzilo; fi
cd "$C" && sudo docker compose ps
```

Every service `Up`, database and cache `healthy`. Then run the §2.1 gates. If anything
fails, stop and fix it first (`03-server-troubleshooting.md`).

**2. Record exactly what is running.** This is your rollback anchor. Tags such as
`latest` move; a digest does not.

```bash
STAMP=$(date -u +%Y%m%dT%H%MZ)
for s in management signal dashboard zitadel caddy coturn redis db; do
  id=$(sudo docker compose images -q "$s" 2>/dev/null)
  [ -n "$id" ] && printf "%-10s %s\n" "$s" "$(sudo docker image inspect --format '{{index .RepoDigests 0}}' "$id")"
done | sudo tee "/opt/netzilo/pre-upgrade-$STAMP.txt"
```

Keep that file. Rollback (§4.7) is "put these lines back".

**3. Back up, and pass the backup gate.** Run `sudo /usr/local/sbin/netzilo-backup.sh`
(§6.2); it must end with `BACKUP OK`. Then run the backup gate (§6.3). If either fails,
stop here: do not pull, do not recreate anything. On an external database also take a
provider snapshot; the migrations that a new management version runs at start happen on
that database too, and its account must be allowed to change the schema.

**4. Check disk space.** New images are pulled alongside the old ones.

```bash
df -h /var/lib/docker
```

Under a few gigabytes free, prune unused images first (§4.8), or the pull fails halfway.

**5. Know what `latest` means here.** On an on-premises install the four Netzilo images
are referenced by the moving tag `latest`, which advances only when Netzilo publishes a
new build. A pull that reports the image is already up to date means there is nothing
newer. That is a correct result, not a failure. On marketplace images every image is
pinned to a digest and a pull changes nothing until you edit the reference (§4.5).

### 4.2 Update one component

This is the procedure to use when asked to update management, the dashboard, signal or
the identity provider. Pull and recreate only the named service; leave everything else
alone. On a server installed with the on-prem one-liner, `install-netzilo.sh update
<component>` does the same with a backup first and the readiness wait built in (§4.10);
the commands below are what it runs, and the way on every other layout.

```bash
S=management                      # or: signal | dashboard | zitadel
sudo docker compose pull "$S"
sudo docker compose up -d --no-deps "$S"
sudo docker compose logs -f --since 2m "$S"
```

`--no-deps` prevents Compose from touching the services this one depends on. Watch the log
until the start line appears, then verify.

| Component | Log line that means it is up | Verify |
|---|---|---|
| management | `management server version <v>` then `running HTTP server and gRPC server on the same port` | `curl -sS -o /dev/null -w '%{http_code}\n' https://<domain>/api/users` returns `401`; a client shows `Management: Connected` |
| zitadel | takes noticeably longer than the others; it runs its setup steps on every start | `curl -sS -o /dev/null -w '%{http_code}\n' https://<domain>/debug/ready` returns `200`; sign in to the dashboard |
| signal | `running signal server` | `docker compose ps signal` is `Up`; a client shows `Signal: Connected` |
| dashboard | container `Up` | `curl -sS -o /dev/null -w '%{http_code}\n' https://<domain>/` returns `200` and the page title is Netzilo |
| gateway | `gateway: version <v> starting in shared mode …` then `proxy listening on [::]:8443 (https)` | `curl -sS -o /dev/null -w '%{http_code}\n' --proxy https://<domain>:8443 http://example.com/` returns `407`; recreation drops browser sessions, which restart on their next request |

**Management applies its schema migration during that start.** It is automatic and cannot
be switched off. A failure appears in the log as `auto migrate:` followed by the reason,
and the container will restart in a loop. Do not retry the pull; go to §4.7.

**The identity provider's migrations are forward-only.** Once zitadel has started cleanly
on a newer image, do not put the older image back. Roll back other components if needed
and leave zitadel where it is.

**Management and the dashboard should be updated together, in that order.** There is no
version check between them, so a mismatch fails silently as odd dashboard behaviour rather
than as an error. Update management, verify, then update the dashboard from the same
publish.

### 4.3 Update the whole Netzilo stack

Same procedure, one component at a time, in this order, verifying after each:

1. zitadel
2. management
3. dashboard
4. gateway
5. signal
6. support-worker

The identity provider goes first because everything authenticates through it. Signal and
the support worker go last because they are independent and stateless; a worker restart
only interrupts an Assistant turn that is in flight.

```bash
for S in zitadel management dashboard gateway signal support-worker; do
  sudo docker compose pull "$S" && sudo docker compose up -d --no-deps "$S"
  echo "== $S recreated; verify before continuing =="; read -r
done
```

**Do not run a bare `docker compose pull` followed by `docker compose up -d` on an
on-premises host.** It also pulls the proxy, the relay and the cache at their upstream
`latest` tags and recreates any of them whose image moved. A major-version change in any
of those is an outage you did not intend. Pin them first (§4.6), or always name the
services you mean.

### 4.4 Pin what you verified

Once a component is verified, pin it to the digest now running so the next pull cannot
move it unintentionally, and so the compose file itself documents the known-good state.

```bash
S=management; IMG=ghcr.io/netzilo/net-management     # signal: net-signal, dashboard: net-dashboard, gateway: net-gateway, zitadel: zitadel-build
NEW=$(sudo docker image inspect --format '{{index .RepoDigests 0}}' "$(sudo docker compose images -q $S)")
BAK="docker-compose.yml.$(date -u +%Y%m%dT%H%MZ).bak"; sudo cp docker-compose.yml "$BAK"
sudo sed -E "s#^([[:space:]]*image:[[:space:]]*)${IMG//./\\.}[@:].*#\1$NEW#" "$BAK" | sudo tee docker-compose.yml >/dev/null
grep -n "$IMG" docker-compose.yml
```

`docker compose up -d` afterwards changes nothing, because the running container already
has that image. To move again later, set the reference back to the tag Netzilo names, or
to `latest`, and repeat §4.2. Keep pre-upgrade files and the pinned compose file together;
between them they describe every state the server has been in.

### 4.5 Marketplace images (AWS, Azure)

Every image in the baked compose file is pinned to a digest, including the database,
cache, proxy and relay. Pulling changes nothing until you change a reference.

1. Pre-flight (§4.1), including the digest record and the backup.
2. Edit the reference for the component you are updating from `<image>@sha256:…` to the
   tag Netzilo names for the release, or to `latest`.
3. Pull and recreate that one service (§4.2), verify, then pin it again (§4.4).

Leave the third-party image references exactly as they are.

### 4.6 Third-party images: proxy, relay, cache, database

These are not part of a Netzilo release and a Netzilo update should not move them.

- **On an on-premises install they float at upstream `latest`.** Before the first upgrade
  you perform, pin all three using §4.4 with the image names `caddy`, `coturn/coturn` and
  `redis`. From then on they move only when you decide.
- **The cache is disposable.** Management rebuilds it from the database at every start,
  logging `starting cache warmup` and `cache warmup completed`. If a cache image change
  ever leaves the cache container unable to start on its existing data, stopping it,
  removing its `…netzilo_redis_data` volume and starting it again loses nothing.
- **The database tag names its major version.** Never change it to a newer major as an
  upgrade step. A major version move is a dump, a new cluster and a restore (§6, §7), done
  as its own maintenance.
- **A proxy or relay major version can change configuration syntax.** The files they read
  are bind-mounted and not regenerated, so an incompatible version fails at start with a
  configuration error in its log. Roll the image back (§4.7); do not edit the
  configuration to chase a version you did not intend to run.

### 4.7 Rollback

Rollback is per component and uses the digest you recorded in §4.1.

```bash
S=management; IMG=ghcr.io/netzilo/net-management
OLD=$(grep "^$S " /opt/netzilo/pre-upgrade-<STAMP>.txt | awk '{print $2}')
BAK="docker-compose.yml.$(date -u +%Y%m%dT%H%MZ).bak"; sudo cp docker-compose.yml "$BAK"
sudo sed -E "s#^([[:space:]]*image:[[:space:]]*)${IMG//./\\.}[@:].*#\1$OLD#" "$BAK" | sudo tee docker-compose.yml >/dev/null
sudo docker compose up -d --no-deps "$S"
```

The previous image is still on the host, so this needs no network. After a §4.10
command the same information is in its backup folder: `images-before.txt` holds the
image IDs, and the folder's `docker-compose.yml` names the references that were running,
so the rollback there is the file restore of §4.10.2, not this edit.

Two cases need more than that:

- **Management migrated the schema and the old version cannot read it.** Restore the
  database dump taken in pre-flight (§7.1) **and** the old image together. Restoring the
  image alone leaves it crash-looping on `auto migrate:`; restoring the dump alone leaves
  the new image re-applying the migration.
- **Zitadel started cleanly on the new image.** Leave it. Its migrations are forward-only
  and putting the old image back is what breaks logins.

The full failure walk-through is `03-server-troubleshooting.md` §8.

### 4.8 Clean up

Only after the rollback window has passed and you would not want the old image back:

```bash
sudo docker image prune -f
```

This removes images no container references. The digests in your pre-upgrade file remain
pullable from the registry if ever needed.

On a one-liner server also clear the backup folders the §4.10 commands left once the
server is confirmed healthy, keeping the newest if you like: each holds every secret the
server has. `sudo ls -1 /opt/netzilo/backups/` lists them; `sudo rm -rf
/opt/netzilo/backups/<folder>` removes one. Copy a folder off the host first if the
customer wants to keep that rollback point.

### 4.9 Things an upgrade does not do

- It does not change `management.json`, the `Caddyfile`, `turnserver.conf` or the
  identity provider's keys. They are files on the host and the new version reads them as
  they are. If a version needs a setting that is missing, it says so in its log at start.
  An `EncryptionConfig` block stays, and an upgrade never turns database encryption on;
  after an upgrade of a server that has it on, run the checks of
  `52-database-encryption.md` §6.2.
- It does not change the identity provider's login settings. **Ignore unknown Usernames**
  in particular stays as it was: a server installed earlier still tells anyone which
  usernames exist until an administrator turns it on (§24.9).
- It does not require clients to be upgraded. There is no protocol version gate; clients
  keep working across a server upgrade (§16).
- It does not renew or reissue certificates, change the domain, or alter the plan.
- It is **not** achieved by re-running the installer, with one exception: a one-liner
  whose wrapper has the upgrade mode (§4.10), for the whole server or one component at a
  time. Any other re-run wipes the server (§10).

### 4.10 The on-prem one-liner: upgrade the server, or one component

For servers installed with the custom one-liner, compose files in `/opt/netzilo`. Newer
releases of its wrapper upgrade an existing server in place instead of wiping it, and
update or (re)install one component at a time. **Older releases wipe it.** The URL does
not tell them apart, so check the script you are about to run, every time:

```bash
curl -fsSL https://pkg.netzilo.com/download/install-netzilo.sh > /tmp/nz-wrapper.sh
grep -q -- '--upgrade' /tmp/nz-wrapper.sh && echo "upgrade mode: available" \
  || echo "upgrade mode: NOT available — do not re-run it; upgrade with §4.2–4.3"
grep -q 'install <component>' /tmp/nz-wrapper.sh && echo "component commands: available" \
  || echo "component commands: NOT available — add components in place (42 §6.1, 43 §6, 44 §8.3)"
```

When they are available, the commands are:

| Command | What it does |
|---|---|
| `… \| sudo bash -s -- --upgrade` (or `update all`) | upgrades the whole server: backup and database dump, the configuration newer releases add, every Netzilo image, one service at a time |
| `… \| sudo bash -s -- update <component>` | moves one component to the latest image, after a backup; nothing else is touched — except that `update management` also adds the AI data retention job when the server lacks it (§20) |
| `… \| sudo bash -s -- install <component>` | adds a component the server lacks, or replaces a broken one with a fresh container and definition; its data volume and settings are kept |
| `… \| sudo bash -s -- --reinstall` | the only command that erases the server; asks you to type `ERASE` |

Both `--upgrade` and `update management` also bring the Caddyfile's Management routes up
to date: a route without them gets the two `header_up` lines that set the client address
(`Caddyfile: management routes set the client address` in the output). A server upgraded any
other way (§4.2–4.3) keeps its Caddyfile: check and fix it with `01-server-install.md` §1.7.

Both `--upgrade` and `update zitadel` also add Zitadel's two list limits to `zitadel.env`
when they are missing (`zitadel.env: user lists return every user again` in the output).
A server whose Zitadel was updated any other way must get them by hand
(`03-server-troubleshooting.md` §3a), or users beyond the first 100 show as IDs.

Both also route every Zitadel API service in the Caddyfile: they add `/zitadel.*`,
`/v2beta/*` and `/resources/v3alpha/*` next to the existing Zitadel routes when they are
missing (`Caddyfile: every Zitadel API service is routed to Zitadel` in the output), then
validate and reload Caddy. Without them Zitadel 4's console shows `[unimplemented] HTTP 404`
(`03-server-troubleshooting.md` §3b). A Caddyfile the command cannot read gets a warning
instead; add the three routes by hand.

Neither command turns **Ignore unknown Usernames** on; that is a setting in Zitadel's
database, made once in the console (§24.9).

`<component>` is one of `zitadel`, `management`, `dashboard`, `signal`, `support-worker`,
`gateway`, `reverse-proxy`. The full form:

```bash
curl -fsSL https://pkg.netzilo.com/download/install-netzilo.sh | sudo bash -s -- --upgrade
curl -fsSL https://pkg.netzilo.com/download/install-netzilo.sh | sudo bash -s -- update gateway
curl -fsSL https://pkg.netzilo.com/download/install-netzilo.sh | sudo bash -s -- install reverse-proxy
```

`--upgrade` is also what happens without any argument when the script finds an existing
installation; the flag only makes the intent explicit. Every command asks for one
confirmation; `--yes` skips it. Set `NETZILO_IMAGE_TAG` to move to a specific release
instead of `latest`. All of them refuse a server in the AWS or Azure image layout,
`/opt/netzilo/run`; upgrade those as §4.5.

**The full upgrade**, in order:

| Step | What happens | What stops it |
|---|---|---|
| 1. Backup | copies every configuration file, the identity provider's `machinekey/`, `certs/`, `apps-certs/`, `CREDENTIALS`, the state file and the image each container runs into `/opt/netzilo/backups/upgrade-<UTC time>/` (root-only), and takes a full database dump, `postgres-all.sql.gz` | a dump that fails or does not contain the `netzilo` database stops it before anything changes. With an external database it cannot dump, it stops unless `NETZILO_UPGRADE_DB_BACKED_UP=1` says you took a snapshot |
| 2. Configuration | adds only what newer releases render and the server lacks: the AI Assistant's `support-worker` service with its `SupportConfig` block and one shared token; on an HTTPS server, the clientless-access `gateway` service (see below); the dashboard's package mirror setting; the identity provider's database pool settings. Switches the identity provider to `start-from-setup`, so a newer image runs its schema migrations before it starts. Existing values are never changed | the two token copies disagreeing stops it without writing anything. A result that does not validate is undone from the backup |
| 3. Images | pulls the latest `zitadel`, `management`, `dashboard`, `signal`, `support-worker`, `gateway` and `reverse-proxy` images (the last two where the server runs them) and recreates them one at a time, the identity provider first, waiting for each: sign-in discovery answering `200`, the API answering `401`, the dashboard page, `signal` running, the worker healthy, the gateway logging `proxy listening`, the reverse proxy logging `publishing on` | a service that does not come back stops it and prints the rollback commands |
| 4. Report | the image list before and after, the backup location, and how to roll back | — |

The gateway is added only to a server that serves HTTPS; a plain-HTTP or IP-only server
gets none. It is the same service a fresh install renders, and it reads the certificate
Caddy serves:

- **Provided certificate:** the gateway mounts the same certificate folder Caddy does.
  Caddy is not touched.
- **Let's Encrypt:** Caddy keeps its certificates inside its container, where the gateway
  cannot read them. The upgrade copies them out (`caddy-data-seed/` in the backup) into a
  new named volume, `netzilo_caddy_data`, mounts it as Caddy's `/data` and read-only into
  the gateway, and recreates Caddy once. The sign-in page is down for those seconds; the
  upgrade waits for the dashboard to answer `200` again before it goes on.

Then run the gateway's gates (`43-clientless-access-gateway.md` §6.3), open `8443/tcp`
inbound and switch clientless access on (§3 there); the report says so. Caddy, coturn,
Postgres and Redis keep the images they run (§4.6). The full upgrade never adds published
applications, because they need a domain, DNS and a certificate chosen by the operator:
that is `install reverse-proxy`, below.

**One component.** `update <component>` and `install <component>` back up the same
files into `/opt/netzilo/backups/<command>-<component>-<UTC time>/`, with the database
dump only for `zitadel` and `management` (the two that migrate the database); then they
change that one service, recreate it with `--no-deps`, wait for the same readiness check
the full upgrade uses, and print the rollback. `update` moves it to the latest image and
nothing else. `install` writes the definition a fresh install would render, over any
existing one, so a service someone edited into a broken state comes back as shipped; its
named volume, token and settings survive, and on an installed component the script says
so before it asks for confirmation. `install zitadel|management|dashboard|signal` is the
same as `update` for them plus a forced recreation of the container.

- `install support-worker` adds the AI Assistant's worker with its `SupportConfig` block
  and shared token (`42-ai-assistant-self-hosted.md` §6.1 explains what that is). The
  Assistant appears once an owner connects an AI provider.
- `install gateway` adds the clientless-access gateway as the full upgrade does (above);
  it refuses a plain-HTTP server. Then §6.3 of `43-clientless-access-gateway.md`.
- `install reverse-proxy` adds published applications. It asks for the **applications
  domain** (default `apps.<server domain>`, or the one already configured when the reverse
  proxy is being reinstalled), refuses the server's own domain and anything under
  `netzilo.network`, checks that a random name under the wildcard resolves to the same
  address as the server, warning when it does not, and decides the certificate:

  | The server's certificate | What happens |
  |---|---|
  | Let's Encrypt | nothing more to answer: Caddy gets one certificate per published name on its first visit, after asking the reverse proxy whether the name is published (`44-published-applications.md` §8.2) |
  | provided, and it lists `*.<applications domain>` | reused as is |
  | provided, and it does not | asks for a second certificate and key for the wildcard (`NETZILO_APPS_CERT_FILE` / `NETZILO_APPS_KEY_FILE` with `--yes`), checks the wildcard name, that the key belongs to it and that it has not expired, stages them in `/opt/netzilo/apps-certs/`, and mounts them for Caddy; a staged pair from an earlier run is reused |

  It then confirms the image can serve published applications, writes the
  `reverse-proxy` service and the Caddy site for `*.<applications domain>`, validates the
  new Caddyfile in a throwaway Caddy container before the running Caddy sees it (a
  rejected file restores the backup), starts the reverse proxy, reloads Caddy, and checks
  that Caddy reaches the reverse proxy's `/tls-ask`. It ends with the three steps the
  customer still owns: the wildcard DNS record, **Settings → Permissions** (allow
  published applications, add the domain with the server's address), **Network →
  Applications** (the installer's closing text still says Edge → Applications; the menu is
  Network → Applications). With `--yes`, `NETZILO_APPS_DOMAIN` is required.

Afterwards run the gates of §4.1 and `01-server-install.md` §1.5.

If the identity provider's administration APIs are restricted at Caddy, run
`55-identity-provider-admin-allowlist.md` §3.4 again: an upgrade keeps the rule, the test
proves it. If they are not restricted, remind the admin and offer that runbook.

#### 4.10.1 What every command backs up

Before any command changes anything it writes `/opt/netzilo/backups/<command>-<UTC
time>/`, readable by root only:

| In the backup | Content |
|---|---|
| `docker-compose.yml`, `management.json`, `zitadel.env`, `dashboard.env`, `Caddyfile`, `turnserver.conf`, `.env` | every configuration file as it was, image references included |
| `CREDENTIALS`, `netzilo-state.env` | the admin credentials and the install's state file |
| `machinekey/`, `certs/`, `apps-certs/` | the identity provider's bootstrap key, the provided certificate, the applications certificate; whichever exist |
| `images-before.txt`, `images-after.txt` | each container's image reference and local image ID before and after: the same role as the pre-upgrade file of §4.1, with the IDs of images still on the host instead of registry digests |
| `postgres-all.sql.gz` | a `pg_dumpall` of the bundled Postgres: the `netzilo` and `zitadel` databases and the roles, as plain SQL. Taken by the full upgrade, `update`/`install zitadel` and `update`/`install management`, the commands that can migrate the schema; verified (`gzip -t`, and the `netzilo` database must be in it) before anything changes. An external database is never dumped: the command stops until `NETZILO_UPGRADE_DB_BACKED_UP=1` says you took the provider's snapshot |
| `caddy-data-seed/` | Caddy's data with its Let's Encrypt certificates, only when the gateway was added to a Let's Encrypt server |

Not copied, because no command deletes or rewrites them: the named volumes. Postgres's
data, Redis, the identity provider's certificates, Caddy's certificates and the gateway
and reverse-proxy data stay where they are through every command, and a rollback does
not need copies of them. Peers, users, groups, policies and identities are in Postgres,
which the dump covers.

This backup is the rollback anchor for that one command. It is **not** the disaster
recovery backup of §6: it has no management data volume, no manifest, no checksums and
no off-host copy. Keep the scheduled backup running; before a full upgrade, run it as
§4.1 step 3 says, so a complete backup exists from the same hour.

#### 4.10.2 Restoring from it

Three cases, from the common one to the rare one. In every case, the command printed the
first one as its rollback hint.

**1. The new configuration or image is wrong, the database is fine.** Any failed
`update`, any `install` whose component does not come back, an upgrade after which the
dashboard, the gateway or published applications misbehave but sign-in works. Putting the
files back also puts the old images back, because `docker-compose.yml` names them:

```bash
cd /opt/netzilo
B=/opt/netzilo/backups/<the folder the command printed>
sudo cp -a "$B"/{docker-compose.yml,management.json,zitadel.env,dashboard.env,Caddyfile} .
sudo docker compose up -d --remove-orphans && sudo docker compose restart caddy
```

`--remove-orphans` stops a container the backup's compose file does not know, such as a
reverse proxy that `install reverse-proxy` added. Its volume stays; the next `install`
reuses it. A certificate pair staged in `apps-certs/` stays too. Then the §2.1 gates.

**2. Management will not start on the new image, or the old one after case 1.** The log
shows `auto migrate:` and the container restarts in a loop: the schema moved and the
image you run cannot read it. Restore the dump **and** the old images together, never one
of them alone (§4.7). Do case 1 first, with its final line left out, then the restore
below.

**3. The identity provider.** If zitadel started cleanly on the new image, leave it on
that image and restore nothing of its database: its migrations are forward-only and the
old image on the new schema is what breaks every login. Restore the dump only when
zitadel itself failed to start and sign-in is already down.

The restore of `postgres-all.sql.gz`, as one fail-stop script. It keeps the current
databases under a `prerestore_` name instead of dropping them, so a failed restore is
undone by renaming them back (§7.1's recovery steps apply unchanged); it needs disk space
for a second copy of both (`df -h /var/lib/docker`). Every change since the backup is
lost; tell the customer and get a "yes" first.

```bash
sudo B=/opt/netzilo/backups/<the folder> bash -s <<'EOF'
set -Eeuo pipefail
cd /opt/netzilo
[ -s "$B/postgres-all.sql.gz" ] && gzip -t "$B/postgres-all.sql.gz" || { echo "REFUSING: no usable dump in $B"; exit 1; }
PGU=$(docker exec postgres printenv POSTGRES_USER 2>/dev/null || echo postgres)
OLD=prerestore_$(date -u +%Y%m%d_%H%M%S)   # digits only: Postgres lowercases unquoted names
trap 'rc=$?; [ "$rc" -eq 0 ] || echo "RESTORE FAILED (exit $rc). Stack left STOPPED. Do not start it; rename the _$OLD databases back as 02 §7.1 describes." >&2' EXIT
sql() { docker exec -i postgres psql -X -q -v ON_ERROR_STOP=1 -U "$PGU" -d postgres "$@"; }

docker compose stop $(docker compose config --services | grep -vxE 'db|redis')
docker compose up -d db redis
for i in $(seq 1 60); do docker exec postgres pg_isready -U "$PGU" -q && break; sleep 2; done
docker exec postgres pg_isready -U "$PGU" -q

sql -c "ALTER DATABASE netzilo RENAME TO netzilo_$OLD"
sql -c "ALTER DATABASE zitadel RENAME TO zitadel_$OLD"
# pg_dumpall recreates the roles and databases; the roles exist, so their CREATE lines
# are dropped and the ALTER lines that follow reset them to the same values.
gzip -dc "$B/postgres-all.sql.gz" | grep -v '^CREATE ROLE ' | sql
docker compose exec -T redis redis-cli FLUSHALL        # the cache describes the replaced data
echo "RESTORED. Previous databases kept as netzilo_$OLD and zitadel_$OLD"
docker compose up -d
EOF
```

Then the §2.1 gates and a sign-in. Once the customer confirms the restored state, drop
the kept copies: `sudo docker exec postgres psql -U postgres -c 'DROP DATABASE netzilo_<suffix>' -c 'DROP DATABASE zitadel_<suffix>'`.
The dump restores only what it holds; a gateway or reverse proxy added by the command
after the dump keeps its definition in the compose file you restored in case 1.

Each backup folder holds every secret the server has (`ZITADEL_MASTERKEY`, the
`DataStoreEncryptionKey`, database passwords, the worker token, private keys). Once the
server is confirmed healthy, copy the folder off the host or delete it; a server that
has been upgraded many times should not accumulate them (§4.8).

`--reinstall` is the only way this script still erases a server. It asks you to type
`ERASE`, and `--yes` skips that prompt, so never pass `--yes --reinstall` to a server you
mean to keep.

---

## 5. Configuration changes

General rule: edit the file in `$C`, then recreate only the affected container:

```bash
cd "$C" && sudo docker compose up -d --force-recreate <service>
```

| Change | Edit | Recreate |
|---|---|---|
| Package/download mirror shown in the dashboard | `dashboard.env` → `NETZILO_PKG_BASE_URL=https://mirror.example.com` (must mirror the `/download/...` and `/debian/` layout) | `dashboard` |
| The workplace's name in the desktop app's and the extension's workplace picker | `dashboard.env` → `NETZILO_WORKPLACE_NAME=Acme Corp` (unset = no name; the picker shows the address). It is served as `"name"` in `https://<domain>/.well-known/netzilo.json` (`47-agentic-access-workplace.md` §9.4) | `dashboard` |
| Management log level | `docker-compose.yml` management `command:` → `"--log-level", "debug"`; revert to `info` afterwards (`03-server-troubleshooting.md` §11) | `management` |
| Zitadel log level | `zitadel.env` → `ZITADEL_LOG_LEVEL=info` | `zitadel` |
| TURN relay port range | `turnserver.conf` `min-port`/`max-port` (and open the same UDP range) | `coturn` |
| TURN behind 1:1 NAT (cloud) | `turnserver.conf` add `external-ip=<public-ip>/<private-ip>` | `coturn` |
| Zitadel DB pool | `zitadel.env` `ZITADEL_DATABASE_POSTGRES_MAXOPENCONNS` etc. | `zitadel` |
| Zitadel list limits (must stay `0`, or users beyond the first 100 show as IDs: `03-server-troubleshooting.md` §3a) | `zitadel.env` `ZITADEL_SYSTEMDEFAULTS_DEFAULTQUERYLIMIT=0`, `ZITADEL_SYSTEMDEFAULTS_MAXQUERYLIMIT=0` | `zitadel`, then restart `management` |
| Management DB pool | `docker-compose.yml` management env `NETBIRD_DB_MAX_OPEN_CONNS` (200) / `NETBIRD_DB_MAX_IDLE_CONNS` (100) | `management` |
| Bind Redis to loopback | `docker-compose.yml` redis `ports: - "127.0.0.1:6379:6379"` | `redis` |
| Database encryption (turn on, move the key, turn off) | `management.json` `EncryptionConfig`; never by editing alone — follow `52-database-encryption.md` §6, §8.3, §8.4 | `management` |

**Do not** edit `management.json` OIDC/issuer fields, `zitadel.env` domain fields or
`Caddyfile` site names to "move" the server to a new domain — see §8.

The bundled Postgres of installs since December 2026 has `max_connections=300`; older
installs keep Postgres's default of 100 against management's 200 and Zitadel's 20, and
under load management runs out (`too many clients already`, and with a management image built before 10 December 2026,
12:00 UTC, valid tokens refused). Raise Postgres rather than lowering management's pool:
§24.4. Lower the pool only for an external database whose limit you cannot raise.

Management server startup flags in use (from `docker-compose.yml` `command:`):
`--port 80 --log-file console --log-level info --disable-anonymous-metrics=true
--single-account-mode-domain=netzilo.network --dns-domain=netzilo.network
--idp-sign-key-refresh-enabled --disable-single-account-mode --user-delete-from-idp`.
`--user-delete-from-idp` means deleting a user in the Netzilo dashboard also deletes the
Zitadel user. Tell customers this before they delete users they may want to keep in the IdP.

---

## 6. Backup

**Nothing in the product performs backups.** Set this up for every customer. A backup
**fails closed**: it either captures every artifact a restore needs and says so, or it
exits non-zero and is marked failed. A backup that is not marked complete is not a
backup; never proceed with a destructive operation on the strength of one.

### 6.1 What a restore needs

| Artifact | Required? | Why |
|---|---|---|
| `netzilo` database dump | **Required** | accounts, peers, groups, policies, routes, setup keys, users, and every stored credential: Edge provider credentials, users' MCP credentials, the AI providers' API keys under Integrations, integration secrets and setup keys. Access tokens are in it only as hashes. Without database encryption the credentials are in the dump as written, in clear; with it they are ciphertext and the dump also holds the wrapped data key (`52-database-encryption.md` §8.1). Treat every dump as a secret |
| `zitadel` database dump | **Required** | identities, passwords, OIDC applications, instance configuration |
| Database roles (`globals.sql`, bundled database) | **Required** | the identity provider's login role and its password |
| Management data volume (`/var/lib/netzilo` in the container) | **Required** | management data directory |
| `docker-compose.yml` | **Required** | image references, database admin password, `NETZILO_MSP_KEY`, worker token, `extra_hosts` |
| `management.json` | **Required** | IdP client secret, TURN password, worker token, `InternalAPIToken`, the `EncryptionConfig` block when database encryption is on; also `DataStoreEncryptionKey`, which the installer writes but current management does not read (nothing in the database is encrypted with it — restore it unchanged anyway) |
| The database encryption key store | **Required** when database encryption is on; not part of this backup | the Vault, KMS or Key Vault key that wraps the data key, still enabled, and an identity of the restored server allowed to use it. With a local key, the key itself, kept apart from these backups (`52-database-encryption.md` §8.1) |
| `zitadel.env` | **Required** | **`ZITADEL_MASTERKEY`** (without it the identity database is unreadable), database credentials |
| `dashboard.env`, `Caddyfile`, `turnserver.conf` | **Required** | dashboard, proxy and relay configuration; all bound to the domain |
| `certs/fullchain.pem`, `certs/privkey.pem` | **Required** in `provided`/`selfsigned` TLS mode | the certificate and key Caddy and coturn serve; not present in Let's Encrypt mode |
| `/opt/netzilo/netzilo-state.env` | **Required** in external-database mode; optional otherwise | install state; holds the external database connection details the backup uses |
| `/opt/netzilo/CREDENTIALS`, `$C/.env` | Optional | admin username and initial password; not needed to restore |
| `$C/machinekey/` | Optional | bootstrap token that expired 30 minutes after install |
| `/opt/netzilo/metering.env`, `/opt/netzilo/.provisioned` (images) | Optional | metering settings; `.provisioned` stops first boot from installing over a restored image host |
| Let's Encrypt certificates | Not captured | re-issued automatically on the first HTTPS request after restore |
| Redis | Not captured | a cache; rebuilt from the database at start |

The folders a one-liner command leaves in `/opt/netzilo/backups/` (§4.10.1) hold the
configuration and a `pg_dumpall` but no management data volume, manifest, checksums or
off-host copy. They roll back one command; they do not replace this backup.

Compose prefixes volume names with the project (directory) name, so the volumes appear
as `netzilo_netzilo_management` (on-premises) or `run_netzilo_management` (images). Find
the real names with `sudo docker volume ls | grep netzilo_`; the script below resolves
the management volume from the running container, so it does not depend on the name.

### 6.2 The backup script

Install it once (run as root). The heredoc is quoted, so nothing in it is expanded while
it is written:

```bash
sudo tee /usr/local/sbin/netzilo-backup.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
# Netzilo Server backup. Fails closed: non-zero exit, a .FAILED directory, and no
# "complete=true" line unless every required artifact was captured and verified.
set -Eeuo pipefail
umask 077

ROOT=${NETZILO_BACKUP_ROOT:-/var/backups/netzilo}
STATE=/opt/netzilo/netzilo-state.env
if [ -f /opt/netzilo/run/docker-compose.yml ]; then C=/opt/netzilo/run; else C=/opt/netzilo; fi
TS=$(date -u +%Y%m%dT%H%M%SZ)
B="$ROOT/$TS"
install -d -m 700 "$ROOT" "$B"

fail() { echo "BACKUP FAILED: $*" >&2; exit 1; }
trap 'rc=$?; if [ "$rc" -ne 0 ]; then echo "exit $rc" > "$B/FAILED"; mv "$B" "$B.FAILED" 2>/dev/null || true; echo "BACKUP FAILED: $B.FAILED" >&2; fi' EXIT
st() { sed -n "s/^$1=//p" "$STATE" 2>/dev/null | head -n 1 || true; }

cd "$C"

# 1. Required configuration must exist and be non-empty.
REQUIRED="docker-compose.yml Caddyfile management.json zitadel.env dashboard.env turnserver.conf"
if grep -q 'auto_https off' Caddyfile; then REQUIRED="$REQUIRED certs/fullchain.pem certs/privkey.pem"; fi
for f in $REQUIRED; do [ -s "$C/$f" ] || fail "required file missing or empty: $C/$f"; done
MISSING_OPTIONAL=""
for f in "$C/.env" "$C/machinekey" /opt/netzilo/CREDENTIALS "$STATE" /opt/netzilo/metering.env /opt/netzilo/.provisioned; do
  [ -e "$f" ] || MISSING_OPTIONAL="$MISSING_OPTIONAL $f"
done

# 2. Database client: bundled container or external server.
if grep -q 'container_name: postgres' docker-compose.yml; then
  MODE=container
  PGU=$(sed -n 's/^[[:space:]]*- POSTGRES_USER=//p' docker-compose.yml | head -n 1); PGU=${PGU:-postgres}
  pgc() { docker exec -i -e PGUSER="$PGU" postgres "$@"; }
else
  MODE=external
  [ -s "$STATE" ] || fail "external database mode needs $STATE"
  PGIMG=$(st IMAGE_POSTGRES); PGIMG=${PGIMG:-postgres:16}
  export PGPASSWORD; PGPASSWORD=$(st DB_ADMIN_PASSWORD)
  [ -n "$PGPASSWORD" ] || fail "DB_ADMIN_PASSWORD not found in $STATE"
  pgc() { docker run --rm -i -e PGPASSWORD -e PGHOST="$(st DB_HOST)" -e PGPORT="$(st DB_PORT)" \
            -e PGUSER="$(st DB_ADMIN_USER)" -e PGSSLMODE="$(st DB_SSLMODE)" "$PGIMG" "$@"; }
fi
DB_VERSION=$(pgc psql -X -d postgres -tAc 'SHOW server_version')
PGDUMP_VERSION=$(pgc pg_dump --version)

# 3. Database dumps, each proven readable.
for db in netzilo zitadel; do
  pgc pg_dump -Fc -d "$db" > "$B/$db.dump"
  [ -s "$B/$db.dump" ] || fail "$db.dump is empty"
  pgc pg_restore --list < "$B/$db.dump" > /dev/null || fail "$db.dump is not a readable archive"
done
ZROLE=$(sed -n 's/^ZITADEL_DATABASE_POSTGRES_USER_USERNAME=//p' zitadel.env | head -n 1)
if [ "$MODE" = container ]; then
  pgc pg_dumpall --globals-only > "$B/globals.sql"
  grep -q "CREATE ROLE $ZROLE;" "$B/globals.sql" || fail "globals.sql does not contain role $ZROLE"
elif ! pgc pg_dumpall --globals-only --no-role-passwords > "$B/globals.sql" 2>/dev/null; then
  rm -f "$B/globals.sql"; MISSING_OPTIONAL="$MISSING_OPTIONAL globals.sql(external)"
fi

# 4. Management data volume, resolved from the container's mount.
MV=$(docker inspect -f '{{range .Mounts}}{{if eq .Destination "/var/lib/netzilo"}}{{.Name}}{{end}}{{end}}' management)
[ -n "$MV" ] || fail "cannot find the management data volume"
MP=$(docker volume inspect -f '{{.Mountpoint}}' "$MV")
tar -C "$MP" -czf "$B/management-data.tgz" .

# 5. Configuration and state: all of /opt/netzilo, then prove the required members are in it.
tar -C / -czf "$B/config.tgz" opt/netzilo
for f in $REQUIRED; do
  tar -tzf "$B/config.tgz" "${C#/}/$f" > /dev/null 2>&1 || fail "config.tgz lacks ${C#/}/$f"
done

# 6. What was running: service, image reference, registry digest, local image id.
SERVICES=$(docker compose config --services)
for s in $SERVICES; do
  cid=$(docker compose ps -a -q "$s")
  if [ -z "$cid" ]; then echo "$s not-created - -"; continue; fi
  iid=$(docker inspect -f '{{.Image}}' "$cid")
  echo "$s $(docker inspect -f '{{.Config.Image}}' "$cid") $(docker image inspect -f '{{if .RepoDigests}}{{index .RepoDigests 0}}{{else}}local-only{{end}}' "$iid") $iid"
done > "$B/images.txt"

# 7. Checksums, manifest, and the completeness flag written last.
cd "$B"
FILES="netzilo.dump zitadel.dump management-data.tgz config.tgz images.txt"
if [ -f globals.sql ]; then FILES="$FILES globals.sql"; fi
sha256sum $FILES > SHA256SUMS
{
  echo "format=netzilo-backup-1"
  echo "created_utc=$TS"
  echo "host=$(hostname)"
  echo "compose_dir=$C"
  echo "domain=$(st NETBIRD_DOMAIN)"
  if grep -q 'auto_https off' "$C/Caddyfile"; then echo "tls_mode=provided-or-selfsigned"; else echo "tls_mode=letsencrypt"; fi
  echo "db_mode=$MODE"
  echo "db_engine=postgresql"
  echo "db_server_version=$DB_VERSION"
  echo "pg_dump=$PGDUMP_VERSION"
  echo "management_volume=$MV"
  echo "optional_missing=${MISSING_OPTIONAL:- none}"
} > MANIFEST
sha256sum -c --quiet SHA256SUMS
echo "complete=true" >> MANIFEST
chmod 600 "$B"/*
echo "BACKUP OK: $B"
EOF
sudo chmod 700 /usr/local/sbin/netzilo-backup.sh
sudo /usr/local/sbin/netzilo-backup.sh      # first run by hand; it must end with "BACKUP OK"
```

A good backup directory holds `netzilo.dump`, `zitadel.dump`, `globals.sql` (bundled
database), `management-data.tgz`, `config.tgz`, `images.txt`, `SHA256SUMS` and a
`MANIFEST` whose **last line is `complete=true`**. `MANIFEST` records the time, domain,
TLS mode, database engine and server version, `pg_dump` version and any optional file
that was absent; `images.txt` records every service's image reference and digest.
Neither file contains secrets. Everything else in the directory does: it holds the
identity master key and every credential of the server. Keep it `root`-only (the script
creates it `0700`, files `0600`).

The two database dumps are each internally consistent but taken a few seconds apart.
For a strictly matched pair (before a major change), stop `management` and `zitadel`
for the duration of the backup and start them afterwards; this is a short outage for the
dashboard and logins, not for tunnels.

**External database** (`NETZILO_DB_MODE=external`, e.g. RDS or Azure Flexible Server):
the same script dumps both databases over the network using the connection details in
`netzilo-state.env`. Also take a snapshot with the cloud provider and write its
identifier next to the backup; the provider snapshot is the primary copy there. Managed
services usually refuse to export role passwords, so `globals.sql` is recorded as
optional in this mode; the identity provider's login role and its password are in
`zitadel.env` and must be recreated from there on a new server (§7.3).

### 6.3 Schedule, off-host copy, and the backup gate

Daily at 02:30, keeping 14 days. Old backups are pruned **only after a successful run**,
so a run of failures never deletes the last good backup:

```bash
sudo tee /etc/cron.d/netzilo-backup >/dev/null <<'EOF'
30 2 * * * root /usr/local/sbin/netzilo-backup.sh >>/var/log/netzilo-backup.log 2>&1 && find /var/backups/netzilo -mindepth 1 -maxdepth 1 -mtime +14 -exec rm -rf {} +
EOF
```

A failing cron job is silent. Have the customer's monitoring alert on the exit status or
on the log's last line not being `BACKUP OK`.

Copy each complete backup directory off the host to storage that is encrypted at rest and
restricted like the server itself, and verify the copy there with
`sha256sum -c SHA256SUMS`. A backup on the same disk as the server does not survive the
loss of the server.

**The backup gate.** Run this immediately before any destructive operation (upgrade §4,
restore §7, domain change §9, installer re-run §10, decommission §14, database engine
migration §17). It passes only for a complete, checksum-verified backup less than an hour
old:

```bash
L=$(sudo find /var/backups/netzilo -mindepth 1 -maxdepth 1 -type d ! -name '*.FAILED' | sort | tail -n 1)
if [ -n "$L" ] && [ "$(sudo tail -n 1 "$L/MANIFEST")" = complete=true ] \
   && sudo sh -c 'cd "$1" && sha256sum -c --quiet SHA256SUMS' _ "$L" \
   && [ -n "$(sudo find "$L" -maxdepth 0 -mmin -60)" ]; then
  echo "BACKUP GATE PASSED: $L"
else
  echo "BACKUP GATE FAILED: run /usr/local/sbin/netzilo-backup.sh and fix what it reports"
fi
```

If the gate fails, stop. Do not start the destructive step until a fresh run ends with
`BACKUP OK` and the gate passes.

### 6.4 Proving a backup restores

There are three levels of proof, and only the last one shows that the deployment can be
recovered.

1. **Readable.** The script checks every dump with `pg_restore --list` and every file
   against `SHA256SUMS`. This proves the archives are intact. It does **not** prove they
   restore, and it says nothing about the keys in the configuration.
2. **Data restores.** Restore both dumps into a throwaway database server that has no
   network and is deleted afterwards. This proves the dumps load without errors:

   ```bash
   sudo B=/var/backups/netzilo/<TS> bash -s <<'EOF'
   set -Eeuo pipefail
   cd "$B"
   [ "$(tail -n 1 MANIFEST)" = complete=true ] || { echo "REFUSING: not a complete backup"; exit 1; }
   sha256sum -c --quiet SHA256SUMS
   IMG=$(awk '$1=="db"{print $2}' images.txt); IMG=${IMG:-postgres:16}
   N=netzilo-restore-test
   docker rm -f "$N" >/dev/null 2>&1 || true
   trap 'docker rm -f "$N" >/dev/null 2>&1 || true' EXIT
   docker run -d --name "$N" --network none -e POSTGRES_HOST_AUTH_METHOD=trust "$IMG" >/dev/null
   for i in $(seq 1 60); do docker logs "$N" 2>&1 | grep -q 'init process complete' && break; sleep 2; done
   for i in $(seq 1 30); do docker exec "$N" pg_isready -U postgres -q && break; sleep 2; done
   docker exec "$N" pg_isready -U postgres -q
   if [ -f globals.sql ]; then
     grep -vx 'CREATE ROLE postgres;' globals.sql | docker exec -i "$N" psql -X -q -v ON_ERROR_STOP=1 -U postgres -d postgres
   fi
   docker exec -i "$N" pg_restore -U postgres --create --exit-on-error -d postgres < netzilo.dump
   docker exec -i "$N" pg_restore -U postgres --create --exit-on-error -d postgres < zitadel.dump
   for t in accounts users peers; do
     echo "$t: $(docker exec "$N" psql -X -U postgres -d netzilo -tAc "SELECT count(*) FROM $t")"
   done
   echo "DATA RESTORE TEST PASSED"
   EOF
   ```

   Compare the counts with the live server
   (`sudo docker exec postgres psql -U postgres -d netzilo -tAc "SELECT count(*) FROM peers"`);
   they should match as of the backup time.
3. **Deployment restores: the isolated restore rehearsal.** This is the requirement for
   calling a customer **disaster-recovery ready**. Do it once after the backup is set up,
   after any change of layout, TLS mode or database major version, and at least
   quarterly. Record the date, the backup used, the result and how long the restore took.

   1. Build a throwaway host of the same OS and size. Give it **no public DNS name** and a
      firewall that admits only the operator's address on `22` and `443`. No client
      and no part of the internet may reach it. Do not change the production DNS record.
   2. Copy one complete backup to it and follow §7.2 steps 2–5, with these changes to the
      rehearsal copy only, made before step 5 starts anything:
      - **Name resolution:** in `docker-compose.yml` set every `extra_hosts` entry for the
        domain to `'<domain>:172.20.0.1'` (instead of the address in §7.2 step 4) so the
        rehearsal stack talks to itself and never to production.
      - **Certificate:** Let's Encrypt cannot issue because the domain does not point
        here. Create a short-lived self-signed certificate, switch to provided mode
        (§8.3), and trust it on the host (the containers read the host's CA bundle):

        ```bash
        D=<domain>; sudo install -d -m 700 "$C/certs"
        sudo openssl req -x509 -newkey rsa:2048 -nodes -days 7 -subj "/CN=$D" \
          -addext "subjectAltName=DNS:$D" -keyout "$C/certs/privkey.pem" -out "$C/certs/fullchain.pem"
        sudo chmod 600 "$C/certs/privkey.pem"
        sudo cp "$C/certs/fullchain.pem" /usr/local/share/ca-certificates/netzilo-rehearsal.crt
        sudo update-ca-certificates
        ```
      - **Metering:** on a marketplace image run
        `sudo systemctl disable --now netzilo-metering.timer` before starting, so the
        rehearsal never reports usage.
   3. Start the stack and run the §2.1 gates from the operator's machine with
      `curl --resolve <domain>:443:<rehearsal-ip> --cacert fullchain.pem …`, then map the
      domain to the rehearsal address in that machine's hosts file and sign in.
   4. It passes only when all of these hold: every gate green; an admin signs in; the
      Zitadel log has no `unable to decrypt key` (the master key matches); peer, user,
      group and policy counts match the backup; and a setup key that existed before the
      backup is listed in the dashboard.
   5. Destroy the rehearsal host and its disks, and remove the hosts-file entry. The
      host held every production secret.

---

## 7. Restore

Rules for every restore:

- Use only a backup whose `MANIFEST` ends with `complete=true` and whose `SHA256SUMS`
  verifies. The scripts below refuse anything else.
- Run the restore as one script with `set -Eeuo pipefail`: it stops at the first failing
  command and **never starts the stack after a failure**.
- Keep what you are replacing. The same-host restore renames the current databases
  instead of dropping them, so a failed restore can be undone.
- Tell the customer what will be lost (every change since the backup was taken) and get
  an explicit "yes" first.

### 7.1 Same host, data corruption or bad upgrade

For the dump a §4.10 command took (`postgres-all.sql.gz`, plain SQL from `pg_dumpall`),
use the restore in §4.10.2; the `pg_restore` lines below read the custom-format dumps of
§6.2 only. Both keep the replaced databases under a `prerestore_` name and share the
recovery steps at the end of this section.

Needs free disk space for a second copy of both databases (`df -h /var/lib/docker`).
After a bad upgrade, first put the old image references back in `docker-compose.yml`
(§4.7, without its final `up` line), then run the restore: its last step starts the
stack on whatever images the compose file names.

```bash
sudo B=/var/backups/netzilo/<TS> bash -s <<'EOF'
set -Eeuo pipefail
if [ -f /opt/netzilo/run/docker-compose.yml ]; then C=/opt/netzilo/run; else C=/opt/netzilo; fi
cd "$B"
[ "$(tail -n 1 MANIFEST)" = complete=true ] || { echo "REFUSING: $B is not a complete backup"; exit 1; }
sha256sum -c --quiet SHA256SUMS || { echo "REFUSING: checksum mismatch in $B"; exit 1; }
grep -qx 'db_mode=container' MANIFEST || { echo "REFUSING: external database; use 7.3"; exit 1; }
cd "$C"
PGU=$(sed -n 's/^[[:space:]]*- POSTGRES_USER=//p' docker-compose.yml | head -n 1); PGU=${PGU:-postgres}
OLD=prerestore_$(date -u +%Y%m%d_%H%M%S)   # digits only: Postgres lowercases unquoted names
trap 'rc=$?; [ "$rc" -eq 0 ] || echo "RESTORE FAILED (exit $rc). Stack left STOPPED. Do not start it; follow the recovery steps in 7.1. Suffix: $OLD" >&2' EXIT
sql() { docker exec -i postgres psql -X -q -v ON_ERROR_STOP=1 -U "$PGU" -d postgres "$@"; }

docker compose stop $(docker compose config --services | grep -vxE 'db|redis')
docker compose up -d db redis
for i in $(seq 1 60); do docker exec postgres pg_isready -U "$PGU" -q && break; sleep 2; done
docker exec postgres pg_isready -U "$PGU" -q

sql -c "ALTER DATABASE netzilo RENAME TO netzilo_$OLD"
sql -c "ALTER DATABASE zitadel RENAME TO zitadel_$OLD"
docker exec -i postgres pg_restore -U "$PGU" --create --exit-on-error -d postgres < "$B/netzilo.dump"
docker exec -i postgres pg_restore -U "$PGU" --create --exit-on-error -d postgres < "$B/zitadel.dump"
docker compose exec -T redis redis-cli FLUSHALL        # the cache describes the replaced data
echo "RESTORED. Previous databases kept as netzilo_$OLD and zitadel_$OLD"
docker compose up -d
EOF
```

Then run the §2.1 gates and sign in. Once the customer confirms the restored state, drop
the kept copies to reclaim space:
`sudo docker exec postgres psql -U postgres -c 'DROP DATABASE netzilo_<suffix>' -c 'DROP DATABASE zitadel_<suffix>'`.

**Recovery when the script reports `RESTORE FAILED`.** The stack is stopped and the
original databases are intact under the `_<suffix>` names printed. Put back whichever
were renamed, then start:

```bash
cd "$C"
sudo docker exec postgres psql -X -v ON_ERROR_STOP=1 -U postgres -d postgres \
  -c 'DROP DATABASE IF EXISTS netzilo' -c 'ALTER DATABASE netzilo_<suffix> RENAME TO netzilo'
sudo docker exec postgres psql -X -v ON_ERROR_STOP=1 -U postgres -d postgres \
  -c 'DROP DATABASE IF EXISTS zitadel' -c 'ALTER DATABASE zitadel_<suffix> RENAME TO zitadel'
sudo docker compose up -d
```

Run only the lines for databases that were actually renamed (list them with
`sudo docker exec postgres psql -U postgres -lqt | cut -d'|' -f1`).

### 7.2 New host (disaster recovery)

Constraints that cannot be worked around:

- The **domain must be the same**. It is embedded in Zitadel's instance/OIDC config
  (in the DB), `management.json`, `Caddyfile`, `zitadel.env`, `dashboard.env`,
  `turnserver.conf`. Point the DNS `A` record at the new host.
- `ZITADEL_MASTERKEY` must be the original (it is in `config.tgz`); restore
  `management.json` unchanged as well.
- With database encryption on, the new host must reach the key store with an identity
  allowed to use the key **before** management starts: a new VM has a new managed
  identity or instance role to grant, and the key store's network rules must admit the
  new host (`52-database-encryption.md` §5, §8.1).

Procedure:

1. Build the host (same OS, same or larger size) and install Docker
   (`docker-ce`, `docker-compose-plugin`). Open the firewall (§11). If the host is a new
   marketplace instance, its first boot has already installed an empty server: stop and
   remove it (`cd /opt/netzilo/run && sudo docker compose down --volumes`; it holds no
   data yet, but confirm that with the customer before running it).
2. Copy the backup directory to the host and verify it:
   `cd <backup> && [ "$(tail -n 1 MANIFEST)" = complete=true ] && sha256sum -c SHA256SUMS`.
   Stop if either check fails.
3. Restore the configuration: `sudo tar -C / -xzf config.tgz` (restores `/opt/netzilo`
   with all configuration, secrets and, on images, `.provisioned`). Then set `C` (§1).
4. Adjust for the new host, in `$C/docker-compose.yml`:
   - `extra_hosts` entries for the domain name the **old** host's address; change them
     to the new host's public address (or `172.20.0.1` when that address is private).
   - Pin every image to the digest recorded in `images.txt`, so the restore runs the
     versions the data was written by. Upgrade afterwards with §4.

     ```bash
     cd "$C"
     sudo cp docker-compose.yml "docker-compose.yml.$(date -u +%Y%m%dT%H%M%SZ).bak"
     while read -r s ref dig iid; do
       case "$dig" in *@sha256:*) ;; *) continue ;; esac
       sudo awk -v r="$ref" -v d="$dig" '$1=="image:" && $2==r { $0 = substr($0, 1, index($0, r) - 1) d } { print }' \
         docker-compose.yml | sudo tee docker-compose.yml.new >/dev/null
       sudo mv docker-compose.yml.new docker-compose.yml
     done < <backup>/images.txt
     grep -n 'image:' docker-compose.yml
     ```

     Air-gapped: `docker load` the same images first.
5. Restore the data, as one fail-stop script:

   ```bash
   sudo B=<backup> bash -s <<'EOF'
   set -Eeuo pipefail
   if [ -f /opt/netzilo/run/docker-compose.yml ]; then C=/opt/netzilo/run; else C=/opt/netzilo; fi
   cd "$C"
   trap 'rc=$?; [ "$rc" -eq 0 ] || echo "RESTORE FAILED (exit $rc). Stack left STOPPED. Fix the cause, remove the volumes of this new install and start again from step 5." >&2' EXIT
   PGU=$(sed -n 's/^[[:space:]]*- POSTGRES_USER=//p' docker-compose.yml | head -n 1); PGU=${PGU:-postgres}
   sql() { docker exec -i postgres psql -X -q -v ON_ERROR_STOP=1 -U "$PGU" "$@"; }

   docker compose up -d db
   for i in $(seq 1 60); do docker exec postgres pg_isready -U "$PGU" -q && break; sleep 2; done
   docker exec postgres pg_isready -U "$PGU" -q
   # A new cluster holds only an empty "netzilo" database; refuse anything else.
   [ "$(sql -d netzilo -tAc "SELECT count(*) FROM information_schema.tables WHERE table_schema='public'")" = 0 ] \
     || { echo "REFUSING: the netzilo database on this host is not empty"; exit 1; }
   [ -z "$(sql -d postgres -tAc "SELECT 1 FROM pg_database WHERE datname='zitadel'")" ] \
     || { echo "REFUSING: a zitadel database already exists on this host"; exit 1; }
   grep -vx "CREATE ROLE $PGU;" "$B/globals.sql" | sql -d postgres
   sql -d postgres -c 'DROP DATABASE netzilo'
   docker exec -i postgres pg_restore -U "$PGU" --create --exit-on-error -d postgres < "$B/netzilo.dump"
   docker exec -i postgres pg_restore -U "$PGU" --create --exit-on-error -d postgres < "$B/zitadel.dump"

   docker compose up --no-start --no-deps management
   MV=$(docker inspect -f '{{range .Mounts}}{{if eq .Destination "/var/lib/netzilo"}}{{.Name}}{{end}}{{end}}' management)
   [ -n "$MV" ] || { echo "cannot find the management data volume"; exit 1; }
   tar -C "$(docker volume inspect -f '{{.Mountpoint}}' "$MV")" -xzf "$B/management-data.tgz"
   echo "DATA RESTORED"
   docker compose up -d
   EOF
   ```
6. Run the §2.1 gates. Let's Encrypt re-issues on the first HTTPS request once DNS
   points here (allow ~60 s).
7. Existing clients reconnect automatically (same domain, same management identity).
   WireGuard keys are on the peers, not the server, so peer tunnels come back without
   re-enrolment.

**Do not re-run the installer to "recreate" a server** — see §10.

### 7.3 External database

Prefer the cloud provider's point-in-time restore of the two databases; it restores roles
and grants with them. To restore from the dumps instead, into an empty server: create
the identity provider's login role first, with the name and password from `zitadel.env`
(`ZITADEL_DATABASE_POSTGRES_USER_USERNAME` / `_PASSWORD`), then run
`pg_restore --create --exit-on-error -d postgres` for each dump with the connection
details from `netzilo-state.env`, and check each exit status before the next step. Restore
`config.tgz` and the management data volume as in §7.2, and start the stack only after
every step succeeded.

---

## 8. TLS certificates

Determine the mode: `grep -E "auto_https off|^\s*tls " "$C/Caddyfile"`.
No match → Let's Encrypt (automatic). `auto_https off` + `tls /data/caddy/certificates/…`
→ `provided` or `selfsigned`.

### 8.1 Let's Encrypt (default)

Fully automatic (Caddy renews at ~2/3 lifetime). The gateway serves the same
certificate from Caddy's data volume and picks up each renewal within 30 seconds; nothing
to do for it. Requirements that must stay true:
DNS `A` record → this host, inbound `80` and `443` open, outbound `443` to the internet.
Check: §2.1 TLS gate. If issuance keeps failing, `sudo docker compose logs caddy | grep -iE "acme|obtain|challenge|error"`.

Rate limits: 5 duplicate certs per domain per week. Repeated `docker compose down`/`up`
cycles can hit this (§3). If hit, wait a week or temporarily switch to `provided` mode
(§8.3) with a self-signed cert.

### 8.2 Rotating a provided certificate

Certificates are mounted from `$C/certs` (on-prem) or `/opt/netzilo/run/certs`
(images) into caddy at `/data/caddy/certificates/` and coturn at `/etc/coturn/certs/`.
Overwrite with the same file names — `fullchain.pem` (leaf + intermediates) and
`privkey.pem` — then:

```bash
cd "$C"
sudo openssl x509 -in certs/fullchain.pem -noout -subject -enddate
sudo openssl pkey -in certs/privkey.pem -pubout -outform DER | md5sum
sudo openssl x509 -in certs/fullchain.pem -pubkey -noout | openssl pkey -pubin -outform DER | md5sum   # must match
sudo docker exec caddy caddy reload --config /etc/caddy/Caddyfile
sudo docker compose restart coturn
```

The gateway reads the same files from `certs/` and picks up the new pair within 30
seconds without a restart (`gateway: TLS certificate reloaded from /certs/fullchain.pem`).

Wildcard certificates (`*.example.com`) are fine and are required if the customer uses
tenant subdomains (the Caddyfile already includes a `*.<domain>:443` site block).

### 8.3 Switching Let's Encrypt → provided (or back)

1. Put `fullchain.pem` and `privkey.pem` into `$C/certs/` (mode 600, dir 700).
2. In `docker-compose.yml`, add to `caddy.volumes`: `- ./certs:/data/caddy/certificates/`
   and to `coturn.volumes`: `- ./certs:/etc/coturn/certs:ro`.
3. In `Caddyfile`: add `auto_https off` inside the global `{ … }` block, and add
   `tls /data/caddy/certificates/fullchain.pem /data/caddy/certificates/privkey.pem`
   as the first line inside **both** site blocks (`<domain>:443` and `*.<domain>:443`).
4. `sudo docker compose up -d --force-recreate caddy coturn`.
5. The gateway, if present: replace its `netzilo_caddy_data:/caddy:ro` mount with
   `./certs:/certs:ro` and its `--tls-cert-dir … --tls-domain …` options with
   `--tls-cert /certs/fullchain.pem --tls-key /certs/privkey.pem`, then
   `sudo docker compose up -d --no-deps gateway` (`43-clientless-access-gateway.md` §5).

Reverse the edits to return to Let's Encrypt.

### 8.4 TURN over TLS

In Let's Encrypt mode no certificate is mounted into coturn, although
`turnserver.conf` references `/etc/coturn/certs/*.pem`. Effect: `turn:<domain>:3478`
(UDP) works; `turns:<domain>:5349` may fail TLS. Clients fall back between the two
relay URIs, so this is rarely user-visible. To fix, copy Caddy's current cert out and
mount it: `sudo docker cp caddy:/data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/<domain>/ ./certs-turn/`
then mount `./certs-turn` as `/etc/coturn/certs:ro` (rename to `fullchain.pem`/`privkey.pem`); repeat after each renewal (cron).

---

## 9. Changing the server domain

**Not supported in place.** The domain is baked into Zitadel's instance and OIDC apps
(database), `management.json`, `Caddyfile`, `zitadel.env`, `dashboard.env`,
`turnserver.conf`, `CREDENTIALS`, and on images `/etc/motd`. The only vendor-supported
path is a fresh installation under the new domain and re-enrolling peers.

If the customer insists on migrating, the honest answer is:

0. Take a backup of the old server and pass the backup gate (§6.3). Keep the old server
   running until the new one is verified.
1. Install a new server on the new domain (see `01-server-install.md`).
2. Recreate users (or connect the same external IdP), groups, policies, routes, DNS
   settings — the public API (`09-api-and-automation.md`) can export from the old server
   and import into the new one.
3. Re-enrol peers: `netzilo down && netzilo up --management-url https://<new-domain>`
   (or a new setup key for headless machines).

---

## 10. Re-running the installer — DESTRUCTIVE

The exception is the one-liner's upgrade mode and its `update`/`install <component>`
commands, on on-prem servers, once you have checked that the published script has them
(§4.10). Everything below applies to every other re-run:
the engine `install_netzilo.sh` itself, a one-liner without the upgrade mode, `--reinstall`,
and marketplace first boot.

The installer detects a previous installation **only by the presence of
`docker-compose.yml` or `zitadel.env` in its working directory**, and when it runs
non-interactively (the on-prem wrapper, AWS/Azure firstboot, or `NETZILO_ASSUME_YES=1`)
it **wipes the previous installation without asking**: `docker compose down -v`,
removes containers `caddy dashboard signal management coturn zitadel postgres redis`,
deletes the Netzilo volumes (`…netzilo_management`, `…netzilo_db_data`,
`…netzilo_redis_data`, `…netzilo_zitadel_certs`), and deletes all config files. **All users, peers, policies and
the admin account are lost.**

Therefore:

- Never re-run `install_netzilo.sh`, or an `install-netzilo.sh` without the upgrade mode
  (§4.10), on a working server to "repair" or "reconfigure" it.
- Never remove `/opt/netzilo/.provisioned` on a marketplace image and start
  `netzilo-firstboot.service` — same effect.
- If a re-install really is wanted (e.g. new domain), run the backup (§6.2), pass the
  backup gate (§6.3), copy that backup off the host, and get written confirmation. If the
  backup fails, do not re-install.

Reinstall on a clean host or after intentional teardown is fine.

---

## 11. Firewall reference

Inbound to the server. Management and signal are both served on 443 through Caddy; the
relay is coturn, on its own ports. coturn runs in host network mode, so a host firewall
(`ufw`, `firewalld`) applies to it as well as the cloud security group / NSG.

| Port | Proto | Status | Purpose and reason |
|---|---|---|---|
| 443 | TCP | **Required**, public | dashboard, API, management and signal gRPC, identity provider |
| 80 | TCP | **Required** with Let's Encrypt, public | ACME HTTP-01 validation and the redirect to HTTPS; with a provided certificate only the redirect uses it |
| 3478 | UDP | **Required**, public | STUN and TURN: the `stun:` and `turn:` addresses the server hands to every client |
| 49152–65535 | UDP | **Required for relayed connections**, public | coturn allocates each relayed session's address from this range and the other peer sends to it. A stateful firewall sometimes passes this traffic without the rule, because the relay's own outgoing packets open the flow, but that fails for peers behind symmetric NAT and when both peers are relayed; open it. The AWS and Azure templates do. If the range is changed in `turnserver.conf` (`min-port`/`max-port`), open the changed range |
| 5349 | TCP | **Required** for clients on networks that block UDP, public | TURN over TLS (`turns:…:5349?transport=tcp`), the fallback when UDP 3478 is blocked at a client site. It completes only when coturn has a certificate (§8.4) |
| 3478 | TCP | Optional | coturn listens, but the server advertises no TCP relay address on this port. The templates open it; closing it breaks nothing |
| 5349 | UDP | Optional | coturn listens (DTLS), but the server advertises no address that uses it. The templates open it; closing it breaks nothing |
| 8443 | TCP | **Required for clientless access**, from the users' networks | the gateway: browsers with the Netzilo extension connect here (HTTPS proxy). Current AWS and Azure templates open it; older stacks need the rule (`43-clientless-access-gateway.md` §6.4). Docker publishes it, so a host firewall does not filter it |
| 22 | TCP | admin CIDR only | SSH |
| 6379 | TCP | **must not be public** | Redis |

Outbound: `443` to `ghcr.io`, Docker Hub, Let's Encrypt, `pkg.netzilo.com`
(dashboard download links are client-side; the server itself needs the registries), and —
for the AI Assistant — to the AI provider endpoint the owner connected, plus optionally
`github.com` and `codeload.github.com` for `support-worker` runbook refresh and
`l3.netzilo.com` when a Level 3 token is set (`42-ai-assistant-self-hosted.md` §2).

Clients need **no inbound** ports. They need outbound `443/tcp` to the server domain
(management and signal), outbound `3478/udp` to it (STUN/TURN), and outbound UDP (any)
for direct WireGuard. Without UDP they can still relay over TURN on `5349/tcp`, which
needs a certificate mounted into coturn (§8.4). The self-hosted relay is not on 443.

---

## 12. Marketplace-specific items

### 12.1 Where the admin credentials are

- All paths: `sudo cat /opt/netzilo/CREDENTIALS` (URL, username, password) — also shown
  in `/etc/motd` at SSH login on images.
- AWS: SSM SecureString `/netzilo/<stack-name>/admin-credentials`:
  `aws ssm get-parameter --with-decryption --name /netzilo/<stack>/admin-credentials --query Parameter.Value --output text`.
- Azure: the admin password was a required wizard input; nothing is published back.

### 12.2 Enterprise subscription activation

After the first dashboard login, `netzilo-first-login.service` (images) sets the tenant
to `Enterprise` (`UPDATE tenants SET subscription='Enterprise' …`) and disables itself.
On-prem installs have no such service; the on-prem stack runs in MSP mode instead
(`NETZILO_MSP_KEY` set in management and dashboard env), which the installer describes
as "Enterprise (unlimited users/peers, all features, no plans/billing UI)". If a
customer's on-prem dashboard shows plan limits or billing prompts, verify
`grep NETZILO_MSP_KEY "$C/docker-compose.yml" "$C/dashboard.env"` shows a non-empty value
in both; if not, contact support@netzilo.com.

Check the tenant row (read-only, safe):

```bash
docker exec postgres psql -U postgres -d netzilo -c "SELECT account_id, subscription, subscription_id FROM tenants;"
```

### 12.3 Metering (billing) — AWS/Azure only

Hourly `netzilo-metering.timer` runs `/opt/netzilo/metering.sh`, which counts
`SELECT COUNT(*) FROM users WHERE is_service_user=false` in the `netzilo` DB and
reports dimension `users` to AWS Marketplace Metering (`meter-usage`, product code
auto-detected from instance identity) or Azure Marketplace `usageEvent` (resource URI
auto-detected from the managed resource group's `managedBy`; plan `enterprise`).

```bash
sudo cat /opt/netzilo/metering.env             # METERING_ENABLED=1, CLOUD=aws|azure, DIMENSION=users
systemctl list-timers netzilo-metering.timer
sudo tail -n 50 /var/log/netzilo-metering.log  # look for "reported N to AWS/Azure"
sudo systemctl start netzilo-metering.service  # run now
```

Failure semantics: DB unreadable → service fails (retries next hour); API error →
`WARN … will retry next hour`. Do not disable metering on a pay-as-you-go listing —
it is the customer's contractual billing. On a contract (BYOL-style) listing
`METERING_ENABLED=0` is expected.

Billing count = named human users. Service users (API-only) are not billed.

### 12.4 Cloud NAT and TURN

Both cloud images sit behind 1:1 NAT (Elastic IP / Azure Public IP) but coturn is not
given `external-ip`. Relayed connections generally still work because both peers reach
the relay by its public address; if relayed peers cannot pass traffic, add
`external-ip=<public-ip>/<private-ip>` to `turnserver.conf` and
`docker compose restart coturn`.

---

## 13. Capacity and sizing

| | Minimum | Recommended |
|---|---|---|
| CPU / RAM | 2 vCPU / 4 GB | by concurrent devices, table below |
| Disk | 40 GB (the AWS and Azure templates create a 30 GB root disk) | 40 GB SSD + monitor `/var/lib/docker` |
| Redis | 6.0 | Management needs Redis **6.0 or later** (`SET … KEEPTTL`); it no longer uses 6.2-only commands, so Azure Cache for Redis 6.0 works. The compose installs run `redis:latest` |

**Size by concurrent devices**, not by users or registered devices. A concurrent device is
a Netzilo client connected at the same moment: a laptop, a phone, a server, a routing
peer. A user with a laptop and a phone online is two; a user whose devices are all off is
none; registered devices that are offline cost almost nothing. Count the peak: usually
the working-day morning, or every device at once after a server restart or upgrade.

| Concurrent devices | Server (everything but Postgres) | Postgres |
|---|---|---|
| up to about 1,000 | 2 vCPU / 8 GB | on the same host (the default install) |
| up to about 3,000 | **4 vCPU / 8 GB** (16 GB with Postgres on the same host) | separate: 2 vCPU / 4 GB |
| up to about 6,000 | **8 vCPU / 16 GB** | separate: 2 vCPU / 4 GB |
| more | not measured: ask Netzilo before committing to a size | separate |

What the figures rest on (single-server install, Management 5.6.648, 2026-12-07): devices
logging in, keeping their update stream and syncing every 30 seconds as desktop clients do
(phones every 5 minutes), part of them real clients with tunnels, Signal and relays; each
device allowed to reach about 200 others (teams plus shared servers); two administrators on
the dashboard; one policy change per run; and every device reconnecting at once. Pass
meant: every device back within 5 minutes of a full reconnect, steady-state syncs under 2 s
for 95% of them with no errors, dashboard pages under 3 s, a policy change on every device
within 60 s.

| Size | Concurrent devices | Full reconnect | Steady sync (95%) | CPU busy in steady state | Memory used | Result |
|---|---|---|---|---|---|---|
| 2 vCPU / 4 GB | 3,000 | 2.5 min | 5–20 s | 66%, often 100% | 3.3 of 3.9 GB | too small |
| 4 vCPU / 8 GB | 3,000 | 32 s | 60 ms | 33% | 2.4 of 7.9 GB | fits |
| 4 vCPU / 8 GB | 6,000 | 2.7 min | up to 23 s, 0.5% failed | 55%, peaks 99% | 4.6 of 7.9 GB | too small |
| 8 vCPU / 16 GB | 6,000 | 43 s | 1 s, none failed | 28% | 4.2 of 16 GB | fits |

- **CPU is the limit, not memory.** Management used under 3 GB even in the 6,000-device
  reconnect; the HTTPS front door (Caddy) takes about a third of the CPU in steady state;
  Signal, Redis and Zitadel together stay under 0.2 cores. 8 vCPU / 8 GB would serve 6,000
  as well where a provider sells it.
- **Postgres is light.** Separate, it averaged under 2% CPU, peaked below 40%, used about
  1 GB and up to 125 connections at 6,000 devices: 2 vCPU / 4 GB is plenty.
- **Policies change the cost.** The figures assume each device reaches about 200 others. An
  account where every device reaches every other (the Default All → All policy left on) costs
  more per device; size one step up, or restrict the Default policy.
- **Use full cores.** The tests ran on shared vCPUs; dedicated or newer cores do somewhat
  better. Avoid burstable instances (`t3`, `B`-series) above about 1,000 devices: a
  reconnect spends their CPU credits and leaves them throttled.
- **Cloud sizes:** 2 vCPU / 8 GB = AWS `m6i.large` / `t3.large`, Azure `Standard_D2s_v5`;
  4 vCPU / 8 GB = AWS `c6i.xlarge`, Azure `Standard_F4s_v2` (or 16 GB: `m6i.xlarge`,
  `Standard_D4s_v5`); 8 vCPU / 16 GB = AWS `c6i.2xlarge`, Azure `Standard_F8s_v2` (or
  32 GB: `m6i.2xlarge`, `Standard_D8s_v5`).
- **Published applications add devices.** Each user with a published application open
  is a peer of the reverse proxy (`vp-<n>-RPROXY`) and counts as one more concurrent
  device here; the reverse proxy itself needs memory per user on top
  (`44-published-applications.md` §10.5: 1,000 users fit on 8 vCPU / 16 GB with
  everything on one host).
- **Servers installed before December 2026** need the settings of §24 before they carry
  these loads: without them Signal streams are cut every minute and a burst of logins
  exhausts the database's connections.
- **On Kubernetes** (OpenShift) one Management pod with its cache (L1) needs no more than
  these figures, and a gradual morning far less: on Netzilo Cloud, 1,510 real devices
  arriving over 16 minutes peaked Management at 43% of one core and 678 MiB, and steady
  state took 8–9% of a core; TLS is on the ingress controller (17% of a core at that peak)
  instead of the host. Plan for the simultaneous reconnect with the table above. What
  each pod requests, quotas, measuring a running cluster and the remedies:
  `53-openshift-install.md` §12. Give the ingress controller its own CPU (§21.5). Several
  Management replicas add availability, not capacity for one account (§21.8).

Registrations arriving together are written in batches (up to 256 per account per
write), so a burst of new devices does not queue each registration behind the previous one:
5,800 new devices registered in about 2.5 minutes on 2 vCPU. **Do not set a CPU limit on Management**: under a 2-CPU limit every login of
an account queued behind the throttled pod while the node's other cores were idle (the
Terraform module and the charts now set requests of 2 CPU / 2 GiB, a memory limit of
8 GiB and no CPU limit). For profiling, `NB_PPROF_ADDR=127.0.0.1:6060` serves Go profiles
at `/debug/pprof/` on that address (unset: nothing listens; log `pprof on <addr>`); keep
it on loopback and remove it afterwards.

Check disk: `df -h / && sudo du -sh /var/lib/docker/volumes/*netzilo_* /var/lib/docker/containers`.
Postgres and container logs are the growth drivers.

External Postgres (`NETZILO_DB_MODE=external`) is a first-install decision; migrating a
container DB to a managed DB later = §6 backup and backup gate → restore into the managed instance (§7.3) →
update DSNs in `docker-compose.yml` (management `NETBIRD_STORE_ENGINE_POSTGRES_DSN`) and
`zitadel.env` (`ZITADEL_DATABASE_POSTGRES_*`) → remove the `db` service → `up -d`.

---

## 14. Decommission

```bash
cd "$C"
sudo docker compose down --volumes
sudo rm -rf /opt/netzilo
# images only:
sudo systemctl disable --now netzilo-metering.timer netzilo-first-login.service 2>/dev/null
```

This deletes all data. Unless the customer has stated in writing that nothing is to be
kept, run the backup (§6.2), pass the backup gate (§6.3) and copy the backup off the host
first.
On AWS/Azure, deleting the stack / managed application removes the VM, but also stop
metering first if the listing is metered and the customer is terminating service.

---

## 15. Quick reference

```bash
C=$( [ -f /opt/netzilo/run/docker-compose.yml ] && echo /opt/netzilo/run || echo /opt/netzilo )
cd "$C"
sudo docker compose ps                         # health
sudo docker compose logs --tail=200 management # logs
sudo /usr/local/sbin/netzilo-backup.sh         # backup (§6.2); must end "BACKUP OK"
# backup gate before anything destructive: §6.3
S=management; sudo docker compose pull "$S" && sudo docker compose up -d --no-deps "$S"   # upgrade one component (§4.2)
sudo test -s /opt/netzilo/CREDENTIALS && echo "admin login: /opt/netzilo/CREDENTIALS"   # read it only when handing over
```

Never: re-run the installer on a live server, except the one-liner's upgrade mode and component commands (§4.10); change the domain in place; `down --volumes`
or any other destructive step without a passing backup gate (§6.3) and explicit customer
consent.

## 16. Answers to the architecture questions customers ask

**High availability depends on the delivery path.** Every VM delivery path (on-premises
installer, AWS image, Azure image) builds a single host running one database, one identity
provider instance with one master key, one Redis and one relay; there, resilience comes
from backup and restore to a new host, not from live failover. On Kubernetes (OpenShift),
**Management and Signal can run as several replicas behind a load balancer** from
Management 5.6.643 (use 5.6.648 or later): peer streams, sign-in flows, support commands
and the account cache are shared through Redis, background jobs run once through Postgres
locks, and a replica can die or restart without devices losing their place (§21). The
charts and the Terraform module's `envs/onprem` deploy **one replica** of each; the
module's `envs/autoscale` runs them under HorizontalPodAutoscalers (§21.4). Several
replicas buy availability, not speed for one large account (§21.8). Zitadel, the clientless gateway, the reverse proxy and the
relay stay single-replica (their sessions live in memory). Postgres can have replicas
(`53-openshift-install.md` §6.4). Say this directly: the question is asked in most
enterprise reviews and a vague answer invites a follow-up. Routing-peer high availability
is a different feature and is well supported.

**Red Hat OpenShift is a deployment target; other Kubernetes distributions are not.** The
shipped paths are the on-premises installer, the AWS image, the Azure image and, on
OpenShift, the Netzilo Helm charts Netzilo gives the customer (`53-openshift-install.md`).
There is no public chart repository: the charts come as a directory. The Terraform module
also has an `openshift = false` mode for other Kubernetes (numeric pod users instead of
OpenShift's SCC; Netzilo's own scale tests ran on DigitalOcean Kubernetes with it), but
OpenShift remains the documented target. Clients run in any Kubernetes.

**Relay bandwidth is not capped.** The relay ships without per-session or per-user
bandwidth limits, so throughput is bounded only by the host's network and processor.
There is no setting to tune. Size the host for the expected relayed load.

**Clients do not have to be upgraded with the server.** There is no enforced protocol
version gate between client and server. The only thing that blocks an older client is a
minimum-version posture check the customer configured themselves.

**On marketplace images every container image is pinned to a digest**, including the
database, cache, proxy and relay, not only the Netzilo images. Seeing a digest instead of
a tag is expected and is not a sign of tampering. Pulling does not upgrade a
digest-pinned image; the reference has to be changed.

**Marketplace-metered deployments need outbound access to their marketplace metering
endpoint** in addition to the general outbound list. In an egress-restricted network,
metering fails quietly and retries hourly. The product keeps working; billing records do
not accumulate. Add the endpoint to the allow list.

## 17. Migrating the database engine

Moving between the embedded file store, the single-file database and an external
PostgreSQL server is a supported operation with its own command, not something to do by
copying files.

Approach it in this order:

1. **Back up first and pass the backup gate** (§6.2, §6.3). The migration is not
   reversible by simply pointing the configuration back.
2. **Stop accepting changes.** Run it in a maintenance window; a migration under load can
   leave the source and destination inconsistent.
3. **Use the management binary's own migration command** inside the container to move
   between the embedded store and the single-file database. It supports both directions,
   which is your rollback.
4. **Moving to external PostgreSQL** is a data-transfer step followed by pointing the
   connection string at the new server. Constraint violations during transfer come from
   orphaned rows in the source and must be cleaned before the transfer, not after.
5. **Verify before removing the old store**: sign in, list peers, confirm counts match,
   and make one change that writes to the database.

Keep the old store until the new one has run for a full day.

## 18. Keeping the geolocation database current

Geolocation posture checks and the location shown on peers rely on a database that is not
updated automatically. It is refreshed roughly twice a week upstream, and a server that
never updates it will gradually misplace addresses.

The refresh is a download, a copy into the running container, and a restart. On a server
with no outbound access, download on a connected machine and transfer the files. The
initial-setup symptom, where the database is missing entirely and geolocation endpoints
return a precondition failure, is covered in `03-server-troubleshooting.md`.

## 19. Certificate noise that is not a fault

On a default installation using automatic certificates, the proxy also attempts a
certificate for the wildcard form of the domain. That attempt cannot succeed with the
validation method in use, so the logs carry repeated failures for the wildcard name.

This is expected and harmless. The certificate for the actual domain is issued
separately and works. Do not treat these entries as a certificate incident, and do not
start deleting certificate state because of them. They matter only if the customer
genuinely needs a wildcard certificate, which requires supplying one rather than having
it issued automatically.

## 20. AI data retention

Management deletes no AI data on a schedule. The **`ai-retention`** container does: ten
minutes after it starts and then every six hours it runs `ai-retention.sql` (in the compose
folder) against management's database, deleting in small committed batches that never hold
up the server. Every server installed or upgraded with a current installer has it; a
server installed earlier gets it from `--upgrade` or `update management` (§4). On Netzilo
Cloud the same job runs for every account.

| Setting | Default | What goes when older |
|---|---|---|
| raw days | `90` (at least `31`: records may arrive up to 30 days late) | each recorded model request and tool call (gateway and endpoint), the sessions with their captured conversations (a message's text a day later) and their search words, and the behaviour observations of recorded AI sessions |
| rollup days | `400` (at least the raw days) | the hourly totals behind the AI Usage report and Agentic Activity |
| observation days | `7` (at least `1`) | every other behaviour observation (devices, browsers; not those of AI sessions) |

**Setting them.** `NETZILO_AI_RAW_DAYS`, `NETZILO_AI_ROLLUP_DAYS` and
`NETZILO_AI_OBSERVATION_DAYS` apply when the job is created — at install, or by the upgrade
that adds it; the installer refuses values below the limits before changing anything.
Later upgrades keep the job's numbers. To change them afterwards, edit `-v raw_days=`,
`-v rollup_days=` and `-v observation_days=` in the `ai-retention` service of
`docker-compose.yml`, then `sudo docker compose up -d ai-retention` in the compose folder.
`ai-retention.sql` is rewritten by every upgrade; do not edit it.

**Checking it.** `sudo docker logs ai-retention`: each run ends with
`ai-retention: run finished`, preceded by one `NOTICE: <table>: N removed` line per table,
or with `ai-retention: RUN FAILED (psql exit status N); the next run is in 6 hours`. A
table whose rows were locked by the server prints `(the rest waits for the next run)` and
is finished on the next run. The database password is never on the command line: the job
keeps it in a file on a private in-memory volume.

**Marketplace images.** Images built from this release on include the job. A marketplace
server upgraded by hand (image digests edited in `/opt/netzilo/run/docker-compose.yml`,
§12) does **not** get it and keeps all AI data; check with `docker compose ps` and escalate
(`12-escalation-package.md`) if it is missing.


---

## 21. Several Management and Signal replicas (multi-pod)

Management 5.6.643 and later can run as several identical replicas on one Postgres and one
Redis behind a load balancer; **use 5.6.648 or later**, which reads accounts for syncs
without the account lock and opens a reconnecting device's update channel before reading
its account, so a late disconnect on another pod can no longer mark it offline. Signal runs
as several replicas through Redis pub/sub. Devices need no change: any client version
works, and nothing pins a device to a pod. This applies to Kubernetes deployments
(OpenShift, `53`); the single-host installs have one of everything (§16).

### 21.1 What the replicas share

| State | Where | Effect |
|---|---|---|
| Accounts | Postgres (truth) + Redis entry `nb:account:{id}` with version `nb:accountver:{id}` (5 min TTL), optional per-pod cache (L1) | every pod reads the same account; a pod re-decodes the entry only when its version changed, never using a copy older than 30 s |
| Writes to an account | Redis lock `lock:rmw:{account}` (queued locally first), `lock:account:{id}` for saves, `lock:global:accounts` for account creation; locks expire 15 s after a holder dies | one writer per account across the cluster; a write committed on pod A is never undone by pod B |
| Cluster write count | `nb:account:gen:{id}`, raised after every database write | a reload is cached only if no write happened while it read |
| Which pod holds a device's stream | `nb:peer:owner:{peerID}` (TTL 90 s, refreshed every 30 s); close requests on pub/sub `nb:peer:close`, also kept 120 s in `nb:peer:closing:{id}` | a deleted or expired device is disconnected by whichever pod holds it; an old stream ending late does not tear down the device's new stream on another pod; "connected" in the dashboard counts every pod |
| Device tools (support commands) | pub/sub `nb:device:command` / `nb:device:reply` | a command reaches the pod holding the device and the answer comes back |
| MCP OAuth (Netzilo as authorization server) | `nb:mcpoauth:*` (pending sign-ins 10 min, codes 5 min) | authorize, consent, code exchange and device-code polls may each land on a different pod |
| MCP connector sign-ins | `nb:mcpflow:{state}` (10 min) | the provider's callback may land on any pod |
| Desktop PKCE hand-over | `nb:pkce:{session}` (5 min) | the client's poll may land on any pod |
| Per-IP rate limits (MCP OAuth registration 20 / 10 min, device and user-code 30 / 10 min) | `nb:ratelimit:<name>:<ip>` | counted across pods; counted per pod while Redis fails |
| Background jobs (hourly stats, IdP event sync, events search and correlation backfills, events index maintenance, AI activity, AI refresh) | Postgres advisory locks | run on one pod per round; the others log `job <name>: another management instance is running it, skipping` |
| Ephemeral clean-up | asks every pod which devices are connected | never deletes a device connected anywhere; while Redis gives no answer, nothing is deleted |
| Signal messages | Redis pub/sub `netzilo:signal:<peer key>` | two devices on different signal pods reach each other |

### 21.2 Requirements

- Postgres store (`NETBIRD_STORE_ENGINE_POSTGRES_DSN`), not SQLite.
- One Redis **6.0 or later** reachable from every Management and Signal pod: standalone
  or primary/replica, **not Redis Cluster** (Signal needs one keyspace for pub/sub).
  Management will not start if Redis does not answer (`redis connection failed`).
- Management 5.6.648 or later on every pod. During a rolling update from a release before
  5.6.643 the old pods do not write account versions; the new pods see their writes only
  after 30 s.

### 21.3 Configuration

**Management, `management.json`** (the charts render it from `files/management.json` /
`files/management-onprem.json`):

```json
"StoreConfig": { "Engine": "redis" },
"RedisConfig": { "Addr": "redis:6379", "Password": "<password>", "DB": 0, "EnableTLS": false }
```

`EnableTLS: true` uses TLS 1.2 or later (Azure Cache for Redis serves only TLS, on 6380).
The `redis` engine can be set only in the file: `NETZILO_STORE_ENGINE` accepts `sqlite` or
`postgres`. On OpenShift the module fills `onprem.redisAddr`, `onprem.redisTLS` and
`config.redisPassword` from its `redis` settings (`53` §6.5).

**Management, environment** (every pod the same):

| Variable | Set to | Why |
|---|---|---|
| `NB_DISABLE_L1_CACHE` | `true` when there is more than one replica | the per-pod cache (1 GB, 5-minute window) is not invalidated by other pods' writes, so reads on another pod can lag up to 5 minutes; writes stay correct either way. Without it each pod reuses its decoded copy while the Redis version holds (at most 30 s). Startup then logs `L1 local cache DISABLED - all reads will use Redis L2 cache`. One replica: leave it unset (L1 on is cheaper) |
| `NB_DISABLE_PEER_BROADCASTS` | `true` (the default when unset; the chart sets it) | devices pull changes through their periodic sync; a broadcast would reach only streams on the pod that made the change |
| `NB_SYNC_MAX_CONCURRENT` / `NB_SYNC_JITTER_MS` | chart: `100` / `1000` (code default 60 / 0) | per pod; logins are not counted (since 5.6.648) |

**Helm charts.** `net-management`, `net-signal`, `net-dashboard`, `net-zitadel` and
`net-support-worker` have a `replicas` value (default `1`). Under a HorizontalPodAutoscaler
set it to `null`: the chart then writes no `replicas` field, so a later `helm upgrade` (and
every `terraform apply`) keeps the autoscaler's count. A fixed number, or a chart from
before this change, resets the Deployment to that number on every upgrade, under load
included. Switching an existing release to `null` resets it once, at that upgrade; the
autoscaler restores its minimum within seconds.

Helm replaces lists whole: an `extraEnv` given in another values file **replaces** the
chart's list (`NB_USE_SELECTIVE_QUERIES`, `NB_USE_REQUEST_BUFFERING=false`,
`NB_DISABLE_PEER_BROADCASTS`, `NB_SYNC_*`, …), so repeat the full list and add
`NB_DISABLE_L1_CACHE`. `net-signal` builds `NZ_SIGNAL_REDIS_URL`
(`rediss://:<password>@<address>`) from `redis.address`, `redis.tls` and `redis.password`;
rendering **fails** with `net-signal: more than one replica needs redis.password` when
`replicas` > 1 and no password is set. Outside the chart, Signal takes `--redis-url` or
`NZ_SIGNAL_REDIS_URL` (`redis://[:password@]host:port[/db]`, `rediss://` for TLS; empty =
one instance). The Terraform module's `envs/onprem` deploys one replica of each; its
`envs/autoscale` does everything in this section (§21.4).

**Postgres connections.** Every Management pod opens up to `NETBIRD_DB_MAX_OPEN_CONNS`
connections (50 when unset; `NETBIRD_DB_MAX_IDLE_CONNS` 25) and every Zitadel pod up to 20.
At the most replicas they must fit under the server's `max_connections` (the module's
CloudNativePG cluster: 300 unless set), with some left for jobs and administration. Size
the pool per pod as `(max_connections − 20 × Zitadel max − 30) / Management max`. Management
logs `High DB connection pool utilization: 100.0% (N/N connections in use)` when its pool
is the limit.

**Pods.** Give `terminationGracePeriodSeconds` at least 30: a stopping Management refuses
new requests (gRPC `Unavailable`, HTTP 503 `the server is stopping`), lets in-flight ones
finish for up to 20 s, applies queued JWT group syncs, then flushes its write queue. Give
every autoscaled pod requests close to what it really uses, and no CPU limit on
Management. A HorizontalPodAutoscaler scales on usage **relative to requests**, and the
node autoscaler adds a node only for pods whose requests fit nowhere: requests below real
use let pods crowd one node until the kubelet evicts them for memory, and no node is ever
added. A Management pod without L1 holds 2–3.5 GiB under a registration burst in a
3,000-device account: request 4 GiB (2 CPU). A Management request larger than one node can
hold leaves the pod pending for good (`didn't trigger scale-up: … Insufficient memory`):
pick nodes larger than the biggest request. Postgres (CloudNativePG) and Redis need
requests too (below).

**Redis.** Without L1 every Management pod reads the account's whole entry from Redis each
time the account changes, and the replies waiting to be sent count against Redis's memory.
With several pods and a large account (an entry of several MB) that is gigabytes: an
in-cluster Redis limited to 1 GiB is OOM-killed, and Management pods that start meanwhile
exit with `failed creating Store: … redis connection failed: … connection refused`. Give
the in-cluster Redis 2 GiB requested and 6 GiB as its limit, or use a managed Redis sized
the same way. `redis-cli info memory`: `mem_clients_normal` is the reply buffers.

### 21.4 The autoscaling Terraform environment (`envs/autoscale`)

The Netzilo Terraform module (`53` §7) has a second environment, `envs/autoscale`, beside
`envs/onprem`: the same modules, charts and inputs, plus autoscaling. It is a separate
install with its own state (`tfstate-default-netzilo-autoscale`); it is not a switch on
an existing `envs/onprem` install. It runs on OpenShift and, with `openshift = false`, on
other Kubernetes (AKS, EKS, GKE, DigitalOcean, k3s).

| Deployment | Autoscaled by | Default range (CPU target) |
|---|---|---|
| Management | HPA + PodDisruptionBudget (one pod at a time) | 2–8 (70%) |
| Signal | same | 2–6 (70%) |
| Dashboard | same | 2–4 (70%) |
| Zitadel | same | 2–4 (70%) |
| AI Assistant worker | same | 1–3 (70%) |
| ingress-nginx controller | its chart's own HPA and disruption budget | 2–6 (70%) |
| Clientless gateway, reverse proxy, TURN, Redis | — (sessions in memory: one replica) | 1 |

What it sets for you: `replicas: null` on the autoscaled charts, Management's full
environment with `NB_DISABLE_L1_CACHE=true` and a per-pod Postgres pool derived from
`postgres_max_connections` (the apply stops if fewer than 10 connections per pod remain),
Signal on the install's Redis, requests for every autoscaled pod, Postgres and Redis,
ingress probes with a 5 s timeout, and an ingress shutdown grace period (§21.5).

| Variable | Default | Meaning |
|---|---|---|
| `management_autoscaling`, `signal_autoscaling`, `dashboard_autoscaling`, `zitadel_autoscaling`, `support_worker_autoscaling`, `ingress_autoscaling` | ranges above | `{ min, max, cpu }`: replicas and the CPU percent of the pods' requests the autoscaler aims at |
| `scale_down_stabilization_seconds` | `300` | load must stay low this long before a pod goes; then one pod a minute |
| `management_resources` | requests 2 CPU / 4 GiB, limit 8 GiB memory | no CPU limit |
| `signal_resources`, `dashboard_resources`, `zitadel_resources`, `support_worker_resources`, `ingress_resources` | 250m/256Mi, 100m/128Mi, 500m/512Mi, 100m/256Mi, 500m/512Mi | per pod |
| `redis_resources` | requests 1 CPU / 2 GiB, limit 6 GiB | in-cluster Redis |
| `postgres_resources`, `postgres_max_connections` | requests 1 CPU / 2 GiB; `400` | operator mode sets both on the CloudNativePG cluster; external mode: state what the server allows |
| `ingress_probe_timeout_seconds`, `ingress_shutdown_grace_seconds` | `5`, `15` | §21.5 |
| `install_metrics_server`, `metrics_server_args` | `false`, `[]` | the autoscalers read CPU from metrics-server; install it where the cluster has none (`["--kubelet-insecure-tls", "--kubelet-preferred-address-types=InternalIP"]` on clusters whose kubelets serve self-signed certificates) |
| `extra_values` | `{}` | more values per Netzilo release (`management`, `signal`, …), passed last |

The cluster's own node autoscaler adds and removes nodes (OpenShift: a
MachineAutoscaler; managed clusters: the node pool's autoscaling); the environment does not
create nodes. **DigitalOcean Kubernetes** has no metrics-server and forbids deleting RBAC
objects named `system:*`, which the metrics-server chart creates: install DigitalOcean's
own metrics-server, or before `terraform destroy` run
`terraform state rm 'module.autoscaling.helm_release.metrics_server[0]'`. On cloud load
balancers that cannot share an address, the clientless gateway's Service gets an address
of its own: give it a DNS name on the certificate and set each account's clientless proxy
address to it (`43` §3).

### 21.5 Load balancer and ingress

- **No session affinity** for Management or Signal: every request and unary gRPC call may
  go to any pod; a Sync stream stays on the pod it opened on until it ends.
- Long-lived gRPC streams: no stream idle timeout (the chart's ingress sets
  `proxy-read-timeout`/`proxy-send-timeout` 86400).
- The ingress carries all signal traffic too, and a reconnect burst is mostly signal
  exchanges. One ingress-nginx pod with its default 1-second liveness probe is restarted
  by the kubelet under such a burst, taking the dashboard and API down with it: run at
  least two controller replicas with requests and a probe timeout of several seconds.
- **Shutdown grace.** A controller pod being removed (scale-down, node drain, rollout)
  stops accepting at once, while its endpoint is still in other nodes' Service routing for
  a few seconds: new connections reaching it are refused. ingress-nginx's
  `--shutdown-grace-period=15` (chart `controller.extraArgs`) keeps it serving meanwhile;
  with an autoscaled ingress that happens at every scale-down.
- **Streams are not rebalanced.** A device's stream stays on the pod it opened on. Pods
  added by a scale-up receive only new connections; after a burst the first pods can hold
  most devices. A removed or failed pod's devices reconnect, spread over the others.

### 21.6 Checking a multi-replica deployment

```bash
# every management pod: store, cache mode and shared streams
kubectl logs deploy/net-management --all-containers --prefix | grep -E 'RedisStore initialized|L1 local cache|peer streams are shared'
#   RedisStore initialized: redis=<addr>, L1=<enabled (1GB)|disabled>, flush=100ms
#   peer streams are shared with other management instances (instance <id>)
# every signal pod
kubectl logs deploy/net-signal --prefix | grep 'delivering messages between signal instances through redis'
# autoscalers: TARGETS must show a percentage, not <unknown> (no metrics-server)
kubectl get hpa -A
# connected devices as the cluster sees them, per Management instance
redis-cli --scan --pattern 'nb:peer:owner:*' | xargs -r -n 500 redis-cli mget | sort | uniq -c
```

Functional checks: delete a test device in the dashboard while it is connected (the API
call lands on any pod); it must disconnect within seconds whichever pod holds it. Delete
the Management pod holding the most devices: they reconnect to the others within seconds
and a client's tunnels stay up. Two clients registered on different Signal pods connect to
each other.

### 21.7 Behaviour when something fails

| Event | Behaviour |
|---|---|
| A Management pod is killed | its devices reconnect to other pods within seconds; the dashboard may show them connected for up to 90 s (owner record TTL). A write it held a lock for blocks that account's writers for up to 15 s |
| Rolling restart or scale-down | each pod drains for up to 20 s; its devices move to the remaining pods |
| A Signal pod is killed | its clients reconnect to another Signal pod; existing tunnels stay up, new ones are signalled through the other pods |
| Redis unreachable or OOM-killed | **writes wait** until Redis is back (admin changes and registrations stall; ERROR `waiting for Redis to take the cluster lock …` on the first attempt and every 30th); reads fall back to Postgres; ephemeral clean-up deletes nothing; a pod cannot start |
| Redis loses its data (`FLUSHALL`, restart without persistence) | rebuilt from Postgres; nothing is lost |
| Signal's Redis unreachable | each signal pod serves only its own devices (ERROR `signal: redis at … is not reachable …, retrying every …`), back with `…is reachable again` |
| A node runs out of memory | the kubelet evicts pods (`ContainerStatusUnknown`, `Evicted`); devices see 502s and reconnects. Requests below real use are the cause (§21.3) |
| Rolling update with L1 left on | another pod may serve an account up to 5 minutes old; writes remain correct |

### 21.8 What several replicas buy, and what they cost

Several Management pods give **availability**: a pod, a node or a rollout can fail without
the server going down, and load from **many accounts** spreads over the pods. They do not
make **one large account** faster. Without L1 each pod reads and decodes the account from
Redis whenever it changed, and every pod's writes to one account (status flushes, admin
changes, registrations) take the same cluster lock, so with many pods and a busy account
writers queue: admin changes can fail with HTTP 500 after 5 s
(`failed to acquire distributed lock: distributed lock busy: lock:account:<id> not acquired
within 5s`) and API reads slow down, while one pod with L1 serves the same account with
lower latency and no failed writes. What follows from it:

- Size for availability: Management `min = 2`, and a maximum the account sizes justify.
  Fewer, larger pods are not better: per-pod CPU then becomes the limit.
- A single tenant with thousands of devices: expect admin changes to be slower under a
  device burst than on one L1 pod; retry a 500 from a write. A customer whose priority is
  one large account's latency rather than surviving a pod failure can stay on one replica
  with L1 (`envs/onprem`).
- Many tenants (MSP): the per-account lock is per account, so pods add capacity.
- Total CPU and memory are higher than one L1 pod's at the same load; Redis needs the
  memory of §21.3.

### 21.9 Log lines specific to several replicas

| Line | Level | Meaning |
|---|---|---|
| `peer streams are shared with other management instances (instance <id>)` | INFO | cluster stream tracking is on (start-up) |
| `failed to record the stream of peer <id>` / `failed to release the stream of peer <id>` / `failed to refresh N peer stream(s)` | WARN | Redis did not take the owner record; a device may show the wrong connected state until the next refresh |
| `failed to read peer streams, taking N peer(s) for connected` | WARN | Redis did not answer; nothing is treated as offline |
| `closing the stream of peer <id>: its close request was missed` | INFO | a close request published while this pod was busy was caught on the next refresh |
| `support command <id> for peer <id> not queued: the device is not reading its updates` | WARN | the device's stream on its pod is stuck; the device tool fails |
| `failed to pass support command result <id> to the other instances` | WARN | the answer could not be published; the caller times out |
| `mcp oauth: shared sign-in store: …` | ERROR | Redis refused an MCP sign-in record; the user sees `the sign-in could not be recorded; try again` |
| `job <name>: another management instance is running it, skipping` | INFO | normal on every pod but one |
| `distributed lock busy: lock:account:<id> not acquired within 5s` (in `got an unhandled error` / a 500 to the API caller) | ERROR | an admin write waited 5 s for the account's lock held by other pods' writers (§21.8); retry |
| `status flush: could not write account <id> to redis, keeping its patches pending: distributed lock busy …` | WARN (once a minute) | status flushes of several pods competing for one account's lock; they retry |
| `distributed lock <key> was lost while held` | ERROR | a holder stalled past the 15-second lock lifetime (CPU starvation, Redis outage) |
| `still waiting for the cluster lock <key>: …` | WARN | an account's writer has waited over 60 s for another pod's writer |
| `High DB connection pool utilization: 100.0% (N/N connections in use)` | WARN | the pod's Postgres pool is full (§21.3) |
| `gRPC streams still ending after 20s` / `stopping with N request(s) still being served` | WARN | the pod stopped before everything drained; raise the grace period |
| `write-behind: account <id> still has N queued saves after …; serving this read from the database without caching it` | WARN | a reload found unflushed saves of that account; benign unless constant |

## 22. Where network maps are computed, and which clients are admitted

Every device works from a network map: the peers it may reach, the firewall rules, routes and
DNS that apply to it. These Management settings decide **where** that map is computed and
**which clients** may connect at all. They apply to every account on the server.

| Setting | Where | Purpose |
|---|---|---|
| `ServerNetworkMap` | `management.json`, or `NB_SERVER_NETWORK_MAP` in the Management environment | compute network maps, posture checks included, on Management instead of on the device |
| `InboundPolicy` | `management.json`, or `NB_INBOUND_POLICY` in the Management environment | have the receiving side (destination and routing peer) enforce policy (§22.5) |
| `MinClientVersion` | `management.json` | refuse clients older than a version |
| `ClientAttestation`, `ClientAttestationRevokedKeys` | `management.json` | record or refuse requests that do not come from a Netzilo release build (`56-client-attestation.md`) |

They are read at start: change them, then restart Management (every device reconnects).

`ServerNetworkMap` and `InboundPolicy` take the same values as their environment variables. An
environment variable that is set wins over `management.json`. Management builds up to 5.9.810
read only the environment variables.

### 22.1 Server-side network maps (`ServerNetworkMap`, `NB_SERVER_NETWORK_MAP`)

| Value | Clients that take computed maps (5.8 and later) | Older Netzilo clients |
|---|---|---|
| unset, `off` | receive the account data they need and compute their own map and posture checks | same |
| `true` | receive the finished map from Management; posture checks are decided by Management | unchanged: receive account data and compute their own map |
| `validate` | receive both and compute their own map too, logging whether the two match (troubleshooting only: more data and CPU) | unchanged |
| `enforce` | as `true` | **refused** until upgraded (§22.3) |

A client says whether it takes computed maps every time it logs in and syncs; Management keeps
the last answer per device. Stock NetBird clients and other clients that do not calculate their
own map are refused in every mode.

What changes for devices on computed maps (`true` or `enforce`):

- **Posture checks are decided by Management**, on the state the device reports (OS and client
  version, location, files, processes, …). A device that fails a policy's posture checks gets
  nothing from that policy, whatever it runs locally.
- **Destinations leave out a failing source.** A destination on a computed map does not add a
  source that fails the posture checks of every policy that would admit it: no tunnel, no inbound
  rule. This also applies when that source runs an older client.
- **Less account data on the device.** It no longer receives other groups' members, other users'
  devices or the posture check definitions.
- **Changes arrive with the next periodic sync**: about 30 seconds on desktop, 5 minutes on
  mobile. Posture checks with a time window change at the window's boundaries.
- **"Policies evaluated" events** (`policy.evaluation`) are recorded by Management, once per
  change of outcome.
- **Management does more work.** Plan for roughly twice the Management CPU with many devices and
  frequent changes; device CPU goes down. Response times are unchanged.

Older clients keep computing their own map and judging their own posture under `true`. A
destination that runs an older client still adds a source that fails a posture check. To have
Management decide posture for every device, upgrade the clients, then use `enforce` or
`MinClientVersion` (§22.2).

Setting it:

- **`management.json`**: `"ServerNetworkMap": "true"`, then restart Management.
- **Helm** (`net-management`): add `NB_SERVER_NETWORK_MAP` to `extraEnv`. Helm replaces lists
  whole, so repeat the chart's other entries (§21.3).
- **Docker Compose / installer**: add it to the `management` service's `environment`, then
  `docker compose up -d management`.

On a device, the client log shows which kind of map it applies:

| Client log line | Meaning |
|---|---|
| `Network map from management at serial N: X remote peers, … R routes …` | computed map from Management |
| `Received raw account data (serial N) - calculating network map locally` | the device computes its own map |
| `network map parity OK` / `network map parity DIFF: …` | `validate`: both maps compared |

### 22.2 Minimum client version (`MinClientVersion`)

```json
"MinClientVersion": "5.8.758"
```

Top level of `management.json`, next to `StoreConfig`. Unset or empty accepts every version. A
device whose client is older:

- is refused when it **logs in**, and keeps retrying (about every 15 seconds at most), so it is
  let in by itself once it is upgraded or the minimum is lowered;
- is refused on its **update stream**: the client stops its tunnels and goes back to logging in;
- is **left out of every other device's map**: no device keeps a tunnel to it, and routes through
  it as a routing peer are withdrawn;
- **still appears** in the Dashboard's peer list, so admins can find and upgrade it;
- is reported as **Outdated client refused** (§22.3).

A version that cannot be read is refused at login but not left out of other devices' maps. When a
refused device logs in with a version at or above the minimum, the other devices take it back at
their next sync.

### 22.3 What a refused device and the admins see

| Situation | The client logs | Activity event |
|---|---|---|
| Client does not calculate network maps (stock NetBird) | `client-side network map calculation is required` | Unsupported client refused (`peer.sync.refused`), `reason` `client_side_calculation_required` |
| `enforce`, client does not take computed maps | `this server computes network maps and requires a client that takes them: upgrade the client` | Unsupported client refused (`peer.sync.refused`), `reason` `computed_network_map_required` |
| Client below `MinClientVersion` | `client version X is below the minimum version Y this server accepts: upgrade the client` | Outdated client refused (`peer.version.refused`), with `client_version` and `min_version` |
| `ClientAttestation` `enforce`, attestation failed | a general server error; the reason is not sent to the client | Client attestation failed (`peer.attestation.failed`), `refused` true, with `reason` (`56-client-attestation.md` §4) |

Events carry the device, its client version, OS and the address it connected from. Each device is
reported at most once an hour per reason (per Management replica with several replicas, §21), so a
device that keeps retrying does not flood the activity log. Filter on the code to list them:
`GET /api/events/paginated?code=peer.version.refused`.

### 22.4 Rolling out

1. Upgrade Management. Nothing changes for devices yet.
2. Set `NB_SERVER_NETWORK_MAP=true` and restart. Devices on clients 5.8 and later move to computed
   maps; older clients carry on as before. Check that access is what you expect.
3. Upgrade the clients (installers, MDM, the mobile stores).
4. Only then make it mandatory: `MinClientVersion` to retire old versions, `enforce` to refuse every
   client that cannot take a computed map. Turning either on first disconnects the devices that
   are not upgraded; they show up as the refusal events above.

Client Attestation follows the same order (upgrade, `report`, then `enforce`):
`56-client-attestation.md` §5.

To go back, unset the setting and restart Management: refused devices reconnect by themselves,
usually within a minute or two.

### 22.5 Inbound policy (`InboundPolicy`, `NB_INBOUND_POLICY`)

Without it, the sending device enforces policy and every destination accepts whatever a peer
sends it; a routing peer forwards anything to the routes it serves. A device whose client was
tampered with to skip its own rules then reaches what policy does not allow. With the inbound
policy, the **receiving side** enforces it: a destination device drops what policy does not let
the sender send it, and a routing peer drops what policy does not let the sender send to the
routes it serves (destination, protocol and port). Replies to allowed connections pass.

It needs server-side network maps (§22.1): with `ServerNetworkMap` off, `InboundPolicy` is ignored
and Management logs a warning at start.

| Value | Destinations and routing peers on clients 5.9.810 and later | Older clients |
|---|---|---|
| unset, `off` | as before: accept what peers send | as before |
| `report` | count what policy does not allow, log it on the device, and let it through | as before |
| `enforce` | drop what policy does not allow | as before |

- **What it protects depends on the destination's version.** The sender's version does not
  matter. Every routing peer of a route, every member of a routing-peer group included, and every
  device to protect must run 5.9.810 or later. A destination on an older client still accepts
  everything.
- **Linux devices on the iptables backend** do not enforce it and stay as before. Those on
  nftables do: `nft list table ip netzilo` shows the maps `nz-in-class` and `nz-out-class`.
- **Hosts on a routed network cannot open connections to a device** on the userspace firewall
  (macOS, Windows, mobile, netstack). Replies to connections the device opened pass.
- **Changes arrive with the next periodic sync**, as for computed maps.

Setting it:

- **`management.json`**: `"InboundPolicy": "enforce"` next to `"ServerNetworkMap": "true"`,
  then restart Management.
- **Helm** (`net-management`): add `NB_INBOUND_POLICY` to `extraEnv` (§21.3).
- **Docker Compose / installer**: add it to the `management` service's `environment`.

Management logs at start `inbound policy: enforce for clients that enforce it, the others accept
everything as before`. On a device:

| Client log line | Meaning |
|---|---|
| `inbound policy enforce: the firewall rules are replaced` (or `report`) | the device enforces it |
| `inbound policy (report): N packets no class allowed, from M sources` | what `enforce` would drop; on nftables: `inbound policy (report): no class accepted traffic from M sources` |
| `inbound policy off: firewall rules apply` | back to the previous rules |

Roll it out in this order: server-side network maps on (§22.4), upgrade routing peers and the
devices to protect, `report` until what it counts is explained, then `enforce`. To go back, unset
it and restart Management; devices return to their previous rules at their next sync.

---

## 23. `management.json` reference

Every top-level key Management reads. A section left out or set to `null` is off. The file is
read at start: restart Management after a change. Where it lives: `/opt/netzilo/management.json`
on the one-line install, the chart's `files/management.json` on Kubernetes (§21.3). Keys this
skill describes elsewhere link there.

| Key | Meaning |
|---|---|
| `Stuns`, `TURNConfig`, `Signal` | the STUN, TURN and Signal servers handed to clients. `TURNConfig.TimeBasedCredentials` with `Secret` and `CredentialsTTL` issues short-lived TURN credentials; TURN over TLS in §8.4 |
| `Datadir` | where Management keeps its state (the SQLite store, keys) |
| `DataStoreEncryptionKey` | not read by current Management; kept so older files still load. Restore it unchanged (§6) |
| `HttpConfig` | TLS (`LetsEncryptDomain`, or `CertFile` and `CertKey`), the JWT checks of the API (`AuthIssuer`, `AuthAudience`, `AuthKeysLocation`, `AuthUserIDClaim`, `OIDCConfigEndpoint`), `LogoutRedirectURL`, and `InternalAPIToken` for the internal admin API. Do not edit the OIDC fields by hand (§5) |
| `IdpManagerConfig` | how Management reads users from the identity provider: `ManagerType` (`none`, `zitadel`, `keycloak`, `azure`, `auth0`, `authentik`, `okta`, `google`, `jumpcloud`), the client credentials in `ClientConfig`, provider settings in `ExtraConfig` (`04-identity-and-sso.md`) |
| `DeviceAuthorizationFlow`, `PKCEAuthorizationFlow` | the sign-in flows handed to clients (device code; PKCE in a browser) |
| `ClientAuthorizationFlow` | the client sign-in provider (`ProviderConfig`). `SessionFlow` lets clients older than the current sign-in use the session ID flow; off by default, because whoever chooses the session ID gets the tokens. Turn it on only while such clients are still being upgraded |
| `StoreConfig` | `Engine` (`sqlite`, `postgres`, `redis`; `jsonfile` is legacy) and the connection pool (`MaxOpenConnections`, `MaxIdleConnections`, `ConnMaxLifetime`, `ConnMaxIdleTime`) (§17) |
| `ReverseProxy` | which proxies in front of Management are trusted to report the client's address: `TrustedHTTPProxies` (prefixes) or `TrustedHTTPProxiesCount` for the API, `TrustedPeers` (prefixes) for gRPC. The address recorded on events (`real_ip`) depends on it |
| `RedisConfig` | `Addr`, `Password`, `DB`, `EnableTLS`. Needed for more than one Management replica (§21). Leave it `null` on a single instance: when present, Management connects to it |
| `EncryptionConfig` | encryption of sensitive database columns: `Mode` `on` or `off` (default), `Provider` `local`, `vault`, `awskms` or `azurekeyvault` (`52-database-encryption.md`) |
| `AIConfig` | API keys for the built-in AI features: `openai_api_key`, `anthropic_api_key`, `pinecone_api_key` |
| `PromptScanConfig` | the external prompt scanner: `Enabled`, `APIEndpoint`, `APIKey`, `ConfidenceThreshold`, `FailClosed`, `Timeout`, `MaxRetries` |
| `SupportConfig` | the support agent: `WorkerURL`, `WorkerToken`, `TurnTimeoutSec` (0: 15 minutes), `L3URL` and `L3Token` for escalation, `ManagementURL` the worker calls back |
| `RecaptchaSecret` | reCAPTCHA secret for the public sign-up endpoints |
| `StripeConfig` | billing of the Netzilo-hosted service; leave it `null` on a self-hosted server |
| `MinClientVersion` | the lowest client version accepted (§22.2) |
| `ClientAttestation` | `off` (default), `report` or `enforce` (`56-client-attestation.md`) |
| `ServerNetworkMap` | `true`, `validate` or `enforce`: compute network maps on Management (§22.1). `NB_SERVER_NETWORK_MAP` wins when set |
| `InboundPolicy` | `off` (default), `report` or `enforce`: the receiving side enforces policy (§22.5). Needs `ServerNetworkMap`. `NB_INBOUND_POLICY` wins when set |
| `ClientAttestationRevokedKeys` | attestation key ids refused although the build accepts them, e.g. `["0xa1183c66"]` (`56-client-attestation.md` §6) |

Environment variables of the Management container that change behaviour: `NB_SERVER_NETWORK_MAP`
(§22.1), `NB_INBOUND_POLICY` (§22.5) and the multi-replica settings (§21.3).

---

## 24. Tuning a server installed before December 2026

Servers installed with the compose engine before December 2026 (on-prem one-liner, AWS and
Azure images) carry settings that hold up at a few hundred devices and fail under load:
Caddy cuts every client's Signal stream once a minute, the bundled Postgres runs out of
connections when many logins arrive together, Caddy logs every request at debug level, and
the clientless gateway cannot keep its browser sessions' peers across restarts, and the
login tells anyone which usernames exist (§24.9). An upgrade does not change them (§4.9): `docker-compose.yml` and the `Caddyfile`
are written once, at install. Apply this section to any such server, and before any pilot
with hundreds of users of published applications or the clientless gateway
(`44-published-applications.md` §10.5, `43-clientless-access-gateway.md` §10.6). Update
the images as well (§24.7).
Each step is independent, safe to repeat, and touches no data.

### 24.1 Check what the server has

```bash
if [ -f /opt/netzilo/run/docker-compose.yml ]; then C=/opt/netzilo/run; else C=/opt/netzilo; fi
cd "$C"
sudo docker exec caddy caddy version
grep -q read_body_idle Caddyfile && echo "Caddy idle timeout: set" || echo "Caddy idle timeout: MISSING (24.2)"
grep -qE '^\s*debug\s*$' Caddyfile && echo "Caddy debug log: ON (24.3)" || echo "Caddy debug log: off"
grep -q max_connections docker-compose.yml && echo "Postgres max_connections: set" || echo "Postgres max_connections: default 100 (24.4)"
grep -q '^  gateway:' docker-compose.yml && { grep -q DAC_OVERRIDE docker-compose.yml && echo "gateway DAC_OVERRIDE: set" || echo "gateway DAC_OVERRIDE: MISSING (24.6)"; }
grep -q 'IGNOREUNKNOWNUSERNAMES=true' zitadel.env && echo "unknown usernames: ignored from install" || echo "unknown usernames: check the console (24.9)"
for i in net-management net-gateway net-reverse-proxy; do sudo docker image inspect ghcr.io/netzilo/$i:latest -f "$i image built {{.Created}}" 2>/dev/null; done   # before 2026-12-10T12:00Z: 24.7
sudo docker compose logs --since 5m caddy 2>/dev/null | grep -c 'aborting with incomplete response'
sudo docker compose logs --since 1h management 2>/dev/null | grep -c 'too many clients already'
```

The last two counts are the symptoms: Signal streams Caddy cut in the last 5 minutes
(more than a handful means §24.2 is missing), and logins refused for lack of a database
connection in the last hour (anything above 0 means §24.4). The first line matters for
§24.2: Caddy **2.11 or later** (the compose installs run `caddy:latest`) has the
1-minute default.

### 24.2 Caddy: keep Signal streams open (`read_body_idle`)

**Symptom.** Every client's Signal connection drops and reconnects once a minute: the
client log shows `gRPC Signal connection disconnected - State: READY, Error: … stream
terminated by RST_STREAM with error code: INTERNAL_ERROR` every 60 s, and Caddy logs
`aborting with incomplete response` with `reading: i/o timeout` for
`/signalexchange.SignalExchange/ConnectStream`. Peers that are not connected yet are
slower to connect (an offer can arrive while the stream is down), and the reverse proxy,
which holds one Signal stream per published-application user, multiplies the reconnects.

**Cause.** Caddy 2.11 aborts a request whose body sends nothing for 1 minute
(`read_body_idle`, a new default). A Signal stream is a request body that never ends; on
an idle connection it carries only the client's heartbeat, once a minute.

**Fix.** Add a `servers` block with a longer idle timeout to the global options, the
block between the first `{` and its `}` at the top of the Caddyfile, then reload:

```bash
cd "$C"
sudo cp Caddyfile Caddyfile.bak-$(date +%Y%m%d)
grep -q read_body_idle Caddyfile || sudo sed -i '0,/^{$/s//{\n  servers {\n    timeouts {\n      read_body_idle 5m\n    }\n  }/' Caddyfile
head -12 Caddyfile
sudo docker exec caddy caddy validate --config /etc/caddy/Caddyfile
sudo docker exec caddy caddy adapt --config /etc/caddy/Caddyfile 2>/dev/null | grep -o '"read_idle_timeout":[0-9]*'
sudo docker compose restart caddy
```

The result is `"read_idle_timeout":300000000000` (5 minutes). The top of the file reads:

```
{
  servers {
    timeouts {
      read_body_idle 5m
    }
  }
  servers :80,:443 {
    protocols h1 h2c
  }
  …
```

- A stalled upload is still cut, after 5 minutes instead of 1: the slowloris protection
  stays.
- Leave the `servers :80,:443 { protocols h1 h2c }` block as it is. Caddy reads
  `:80,:443` as one address that matches no listener, so the block does nothing. Do
  **not** "fix" it to `servers :443` or `servers`: `protocols h1 h2c` on 443 turns off
  HTTP/2 over TLS, and every gRPC client (management, Signal) stops connecting.
- Do not add `read_body` (a total body timeout): it would cut every Signal and management
  stream at that age.
- Restart Caddy rather than reload it: a reload keeps the open connections on the old
  setting, and a client keeps its connection, so its stream would go on being cut. The
  restart drops every connection for a few seconds; clients and tunnels reconnect by
  themselves. Check one peer's client log after 5 minutes:
  `diag.grep {pattern: "Signal connection disconnected", max_matches: 3}` on that peer
  shows no new lines.

### 24.3 Caddy: turn the debug log off

The `debug` line in the Caddyfile's global options logs every proxied request with its
headers: on a test server about 1 GB in 90 minutes at 200 requests per second, into a
Docker log without rotation (§2.2). It costs little CPU; it fills the disk.

```bash
cd "$C"
sudo sed -i '/^  debug$/d' Caddyfile
grep -nE '^\s*debug\s*$' Caddyfile || echo "debug: off"
sudo docker exec caddy caddy reload --config /etc/caddy/Caddyfile
```

Caddy still logs errors and warnings. For a diagnosis put `debug` back as the first line
inside the global `{ }`, reload, and remove it afterwards. Add log rotation as well (§2.2):
Zitadel also logs at debug level.

### 24.4 Postgres: room for management's connections

**Symptom.** Under load (many devices reconnecting after a restart, a burst of logins, a
reverse-proxy restart with hundreds of users), management logs `failed to connect to
host=postgres …: FATAL: sorry, too many clients already (SQLSTATE 53300)`. With
management images built before 10 December 2026, 12:00 UTC (§24.7) the failed lookups come back to clients as **refused
tokens**: PAT calls get `401 token invalid`, devices fail to log in, and the reverse proxy
counts the refusals as guesses and blocks the clients' address for 5 minutes
(`44-published-applications.md` §11.2). Later images answer `500` (API) or
`Unavailable` (device login), which clients retry.

**Cause.** The bundled Postgres keeps its default `max_connections=100`; management may
open 200 (`NETBIRD_DB_MAX_OPEN_CONNS`) and Zitadel 20.

**Fix (bundled `db` service).** Raise Postgres, do not lower management: management used
up to 125 connections at 6,000 devices (§13).

```bash
cd "$C"
sudo cp docker-compose.yml docker-compose.yml.bak-$(date +%Y%m%d)
grep -q max_connections docker-compose.yml || sudo sed -i 's/^    container_name: postgres$/&\n    command: ["postgres", "-c", "max_connections=300"]/' docker-compose.yml
grep -n -A1 'container_name: postgres' docker-compose.yml
sudo docker compose up -d db
sudo docker exec postgres psql -U postgres -Atc 'show max_connections'     # 300
sudo docker compose restart management zitadel
```

Recreating `db` restarts the database: a few seconds of `502`/`503` from the API while
management and Zitadel reconnect; restarting them afterwards clears pooled connections
that broke. 300 connections need no more memory at rest; under load each active one
takes a few MB. `-U postgres` is the installer's database user; if `POSTGRES_USER` in
the compose file differs, use that.

**External Postgres** (`NETZILO_DB_MODE=external`, managed databases): `max_connections`
is the provider's setting, often 100 or less on small tiers. It must exceed management's pool plus Zitadel's plus about 10: either raise it
at the provider (250 or more) or lower `NETBIRD_DB_MAX_OPEN_CONNS` to the limit minus 40
and `NETBIRD_DB_MAX_IDLE_CONNS` to half of that (§5), then
`sudo docker compose up -d --force-recreate management`.

### 24.5 Log rotation

Add Docker's log rotation (§2.2) if `cat /etc/docker/daemon.json` shows no `max-size`;
until then the containers' logs grow without bound.

### 24.6 Gateway: keep its session peers (`DAC_OVERRIDE`)

**Symptom.** After every restart of the `gateway` container each browser gets a new
`vp-<n>-PROXY` peer, the Peers list fills with offline ones, and the gateway logs
`proxy-guests.json.tmp: open …: permission denied`. **Cause.** The compose file runs the
gateway as root (to read the TLS key) with every capability dropped; its data volume
belongs to the image's user (65532), and root without `DAC_OVERRIDE` cannot write there.

```bash
cd "$C"
sudo cp docker-compose.yml docker-compose.yml.bak-$(date +%Y%m%d)
grep -q DAC_OVERRIDE docker-compose.yml || sudo sed -i '/^  gateway:$/,/^  [a-z-]*:$/{/^      - ALL$/a\    cap_add:\n      - DAC_OVERRIDE
}' docker-compose.yml
sed -n '/^  gateway:/,/security_opt/p' docker-compose.yml     # cap_drop ALL, then cap_add DAC_OVERRIDE
sudo docker compose up -d gateway
sleep 60; sudo docker compose logs --since 2m gateway | grep -c 'permission denied'   # 0
```

Only the gateway service changes; recreating it drops the browsers' sessions for a few
seconds. `no-new-privileges` stays, and no other capability is added.

### 24.7 Releases that carry the rest

Some fixes are in the software, not in the configuration. They reach a server with the
next update of the components (§4.2, or `--upgrade` §4.10). The version stays `5.8.801`;
tell the builds apart by the image's creation time, after **10 December 2026, 12:00 UTC**:

```bash
for i in net-management net-gateway net-reverse-proxy; do
  sudo docker image inspect ghcr.io/netzilo/$i:latest -f "$i {{.Created}}" 2>/dev/null
done
```

| Component | What changes |
|---|---|
| `management` | a device, browser session or published-application tunnel whose login expired (scheduled expiry, **Expire All Logins**, a sign-out) and that signs in again is reachable by its peers at once; before, they kept their old map until an unrelated change (a peer logged `wrongly addressed message` for its key). An administrator's rename of a peer reaches the other peers at once. A database that cannot answer a token check yields `500` (API) or `Unavailable` (device login), never a refused token |
| `gateway` | memory per browser session from about 14 MB to about 4 MB (1,000 sessions: 3.8 GB, where the older image was killed out of memory at 14 GB); a new session's first requests wait for its route instead of answering `403` (`43-clientless-access-gateway.md` §10.6) |
| `reverse-proxy` | memory per published-application user from about 9 MB to about 4 MB; tunnels start without slowing as their number grows; during a burst no empty `200` answers and no `404` for a published name (it answers `503` with `Retry-After` while management cannot be asked); one credential check per new user instead of two, at most 32 at a time |

Until management is updated, a user cut off after a login expiry gets through once
anything changes for every peer: save any policy unchanged.

Zitadel has its own image, `zitadel-build`. Builds from **10 December 2026, 13:20 UTC** on
give the LDAP login the same error, `user failed to login`, for an unknown username as for a
wrong password; older builds answered `user does not exist or too many entries returned`,
which told anyone which directory accounts exist. It comes with `update zitadel` (§4.10)
or `--upgrade`:

```bash
sudo docker image inspect ghcr.io/netzilo/zitadel-build:latest -f "zitadel {{.Created}}" 2>/dev/null
```

### 24.8 After the changes

```bash
cd "$C"
sleep 300
sudo docker compose logs --since 5m caddy | grep -c 'aborting with incomplete response'     # 0
sudo docker compose ps
```

Then the end-to-end gates of §2.1. For published applications, the API check of
`44-published-applications.md` §11.1 with a user's token.

### 24.9 Login: do not tell which usernames exist

With Zitadel's **Ignore unknown Usernames** off, the login answers differently for a user
that exists and one that does not: an unknown name gets `User could not be found` on the
first page, and the password-reset page shows the same error. Anyone can test a list of
names this way; penetration tests report it as account enumeration. Installs from
10 December 2026 turn the setting on; every server installed earlier has it off, and no
update changes it (§4.9). It is one setting in the console, it touches no data and needs
no restart.

1. Open `https://<domain>/ui/console/instance?id=login` as the Netzilo admin (Default
   settings → **Login Behavior and Security**).
2. Tick **Ignore unknown Usernames** and save.
3. An organization with login settings of its own does not follow the default. Netzilo
   creates none; one an administrator made has a **Reset to Default** button on the
   organization's **Login Behavior and Security** page. Tick the setting there as well.

Check it on the login page with a name that does not exist: it goes on to the password
step, and the password sends it back to the first page with `Username or Password is
invalid`, the same as a wrong password for a real user. Real users see no change. The
password-reset page then shows no error for an unknown name.

What it does not cover: a deactivated or locked user still gets `User is not active` or
`User is locked`, and the LDAP login needs a Zitadel build from 10 December 2026 on
(§24.7). Avoid `PUT /admin/v1/policies/login` for this one setting: it replaces the whole
login policy, and every field left out of the body goes back to its default.
