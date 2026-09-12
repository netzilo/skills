---
id: '03'
title: Netzilo Server — Troubleshooting Runbook
requires:
- server-shell
executable_on:
- netzilo-harness
- human-operator
chars: 43271
sections:
- id: '1'
  title: Nothing loads / certificate problems
  chars: 1839
- id: '2'
  title: A container is unhealthy or restarting
  chars: 4666
- id: '3'
  title: Cannot log in to the dashboard
  chars: 3775
- id: 3a-the-dashboard-shows-user-ids-instead-of-names
  title: 3a. The dashboard shows user IDs instead of names
  chars: 2160
- id: 3b-the-zitadel-console-shows-unimplemented-http
  title: 3b. The Zitadel console shows `[unimplemented] HTTP 404`
  chars: 2486
- id: '4'
  title: Clients cannot connect to the server
  chars: 4655
- id: 4a-signal-and-relay-stun-turn-dedicated
  title: 4a. Signal and relay (STUN/TURN) — dedicated diagnosis
  chars: 9109
- id: 4b-browsers-with-the-extension-cannot-reach
  title: 4b. Browsers with the extension cannot reach internal sites (clientless access)
  chars: 378
- id: '5'
  title: Performance and load
  chars: 4334
- id: '6'
  title: Disk full
  chars: 569
- id: '7'
  title: After a host reboot / cloud maintenance
  chars: 517
- id: '8'
  title: Upgrade went wrong
  chars: 985
- id: '9'
  title: Metering / billing (marketplace)
  chars: 1030
- id: '10'
  title: When to escalate to Netzilo
  chars: 883
- id: '11'
  title: 'Management log level: what `info` shows, and running at debug'
  chars: 3313
---
# Netzilo Server — Troubleshooting Runbook

**Audience:** an AI operator diagnosing a self-hosted Netzilo Server (on-prem installer,
AWS AMI, or Azure image). Symptom → evidence → cause → fix. Message strings are quoted
exactly as they appear in the logs. Do not restart Postgres, wipe volumes, or re-run the installer as a "fix" unless the
evidence points there and the customer has consented (see `02-server-operations.md` §10).

**You need shell access to the server for almost everything here.** If you do not have
it, ask for it before guessing — SSH, or AWS Systems Manager Session Manager
(`aws ssm start-session --target <instance-id>`) on an AWS deployment, or Serial
Console / Bastion on Azure. Start read-only, announce state-changing commands before
running them, and do not open the configuration files that hold secrets
(`management.json`, `zitadel.env`, `dashboard.env`, `.env`, `CREDENTIALS`). If access
cannot be granted, send the customer the copy-paste blocks in
`12-escalation-package.md` §8 and work from their output.

To read a management or signal log without a known symptom — healthy start-up order,
steady-state families such as `NOOP` and `FILTER_DIAG`, which `WARN`/`ERRO` lines are
benign, what `debug`/`trace` add — use `13-log-interpretation.md` §5.

**Management runs at `info` level by default.** At that level it logs start-up, warnings
and server-side (5xx) failures. Several lines this runbook and `13` refer to appear
**only at debug level**: the `FILTER_DIAG` and `NOOP` families, tenant/subdomain matching
(`found matching tenant with subdomain=…`), token validation failures (`invalid issuer`,
`invalid audience`), and every 4xx API response. If a step below expects one of those
lines and the log is at `info`, their absence proves nothing; raise the level first (§11)
and turn it back down afterwards.

Standard first pass (on the server):

```bash
C=$( [ -f /opt/netzilo/run/docker-compose.yml ] && echo /opt/netzilo/run || echo /opt/netzilo ); cd "$C"
sudo docker compose ps
sudo docker compose logs --tail=100 management | tail -n 60
sudo docker compose logs --tail=100 zitadel     | grep -iE "error|fatal|warn" | tail -n 30
sudo docker compose logs --tail=60  caddy
df -h /; free -h; uptime
D=$(grep -oE '^[^*].*:443' Caddyfile | head -1 | sed 's/:443//'); echo "domain=$D"
curl -sS -o /dev/null -w "dashboard %{http_code}\n" https://$D/
curl -sS -o /dev/null -w "oidc %{http_code}\n" https://$D/.well-known/openid-configuration
curl -sS -o /dev/null -w "api %{http_code}\n" https://$D/api/users     # 401 expected
```

---

## 1. Nothing loads / certificate problems

| Symptom | Evidence | Cause | Fix |
|---|---|---|---|
| Browser: connection refused / timeout | `curl … https://$D/` → `000` | ports 80/443 blocked, Caddy down, DNS wrong | `docker compose ps caddy`; `ss -ltnp \| grep -E ':80 \|:443 '`; cloud SG/NSG; `getent hosts $D` must equal the public IP |
| Browser certificate warning; `openssl s_client` shows issuer `Caddy Local Authority` or self-signed | Caddy could not get a Let's Encrypt cert | DNS not pointing here, port 80 blocked (HTTP-01), outbound 443 blocked, or LE rate limit | `docker compose logs caddy \| grep -iE "acme\|challenge\|obtain\|rate"`; fix DNS/ports; Caddy retries automatically. Rate-limited (`too many certificates already issued`) → wait or switch to `provided` mode |
| Works by IP but not by name (or vice versa) | | Caddy only serves the configured domain (and `*.domain`) | always use `https://<domain>`; the installer's `use-ip` mode is HTTP-only and for tests |
| `502 Bad Gateway` right after install/restart | | upstream containers still starting | wait 60 s; if persistent see §2 |
| Dashboard loads, assets missing / blank page | `docker compose logs dashboard` | dashboard container not running or `dashboard.env` unsubstituted | `docker compose up -d --force-recreate dashboard` |
| Login page shows "Instance not found. Make sure you got the domain right." (404) | Zitadel `unable to set instance using origin <host> (ExternalDomain is <x>)` | request Host ≠ `ZITADEL_EXTERNALDOMAIN` (alias/CNAME, IP, or wrong proxy Host header) | use the installed domain exactly; do not add aliases |

Provided-certificate deployments: expiry is **your** job. Check
`echo \| openssl s_client -connect $D:443 -servername $D 2>/dev/null \| openssl x509 -noout -enddate`
and rotate per `02-server-operations.md` §8.2.

---

## 2. A container is unhealthy or restarting

`docker compose ps` shows `Restarting`, `Exit`, or `unhealthy`.

| Container | Log signature | Cause | Fix |
|---|---|---|---|
| `postgres` | `FATAL: … max_connections`, disk errors, `could not write` | disk full, too many clients | `df -h`; see §6; raise `max_connections` (`02-server-operations.md` §24.4) |
| `postgres` | `database files are incompatible with server` | someone changed the `postgres:16` tag | restore the `postgres:16` tag; never bump major without dump/restore |
| `management` | `failed creating Store: …` / `NETBIRD_STORE_ENGINE_POSTGRES_DSN is not set` | DSN env missing/edited, DB down | check `docker-compose.yml` management env; `docker compose ps db` |
| `management` | `failed creating Store: …: database encryption: …`, or `EncryptionConfig.…` at start | database encryption on, and the key store is unreachable or refuses the key, or the block is incomplete or was removed | the reason after `database encryption:` is in the table of `52-database-encryption.md` §9. Never turn encryption off by editing `management.json` alone |
| `management` | `failed retrieving a new idp manager with err: … configuration is incomplete, X is missing` | `management.json` `IdpManagerConfig` broken | restore from backup (`config.tgz`); fields required: ClientID, ClientSecret, TokenEndpoint, ManagementEndpoint, GrantType |
| `management` | `failed fetching OIDC configuration from endpoint https://<domain>/.well-known/openid-configuration` | Zitadel not up yet, or Caddy not resolving the domain internally | wait for Zitadel; check `extra_hosts` in compose maps `<domain>` to the host IP / `172.20.0.1`; `docker exec management getent hosts <domain>` |
| `management` | `failed creating datadir` | volume permission | `sudo docker volume ls \| grep netzilo_management`, then `docker volume inspect <name>`; permissions on `/var/lib/docker` |
| `management` | `auto migrate: …` | schema migration failed (upgrade) | note exact error; roll management back to the recorded digest (`02-server-operations.md` §4.7); if the new schema is partially applied, restore the pre-upgrade dump together with the old image |
| `management` | `TrustedPeers are configured to default value '0.0.0.0/0', '::/0'. This allows connection IP spoofing.` | informational warning | ignore (single-host deployments) |
| `management` | `could not initialize geo location service: … we proceed without geo support` | GeoLite2 DB missing (no internet at first start) | geo posture checks unavailable until the DB downloads; retry with internet or copy `GeoLite2-City.mmdb` + `geonames.db` into the management data volume (`…netzilo_management`) and restart |
| `zitadel` | `masterkey must be 32 bytes, but is N` / `No master key provided` | `ZITADEL_MASTERKEY` edited/lost in `zitadel.env` | restore the original value from backup — there is no recovery without it |
| `zitadel` | `unable to decrypt key` | masterkey does not match the database | same as above; the DB was created with a different key |
| `zitadel` | `DB CONNECTION ERROR` (`/debug/ready` → 412) | Postgres down or credentials changed | `docker compose ps db`; compare `ZITADEL_DATABASE_POSTGRES_*` in `zitadel.env` with `POSTGRES_PASSWORD` in compose |
| `zitadel` | `migration already started, will check again in 5 seconds` (looping) | a previous start died mid-migration | wait a few minutes; if stuck >10 min restart Zitadel once |
| `zitadel` | container still runs `start-from-init` after years | normal on AMI images if installer didn't switch; harmless (idempotent) | none |
| `caddy` | `address already in use` | host nginx/apache on 80/443 | stop the other server |
| `coturn` | `Cannot bind` | host port 3478/5349 busy | free the port; coturn runs in host network mode |
| `redis` | `MISCONF … Redis is configured to save RDB snapshots` | disk full | free disk; `docker compose restart redis` |
| `gateway` | `gateway: management: management not reachable yet, retrying …`, then exit after 5 minutes | management down or still starting | fix management first; the gateway recovers on its own under `restart: unless-stopped` |
| `gateway` | `gateway: no TLS certificate yet (…)` | Caddy has no certificate for exactly the `--tls-domain` yet, or the certificate mount is wrong | wait for Caddy's first issuance; compare the domain with the Caddyfile; `43-clientless-access-gateway.md` §11.3 |
| `gateway` | `management URL "…": want http(s)://host[:port]` | a malformed `--management-url` | fix the service's `command:` (`43-clientless-access-gateway.md` §9) |

Get full logs for the failing service: `docker compose logs --since 30m <service>`.

---

## 3. Cannot log in to the dashboard

| Symptom | Cause | Fix |
|---|---|---|
| Wrong password on first login | credentials are in `/opt/netzilo/CREDENTIALS` (username = admin email); AWS also in SSM `/netzilo/<stack>/admin-credentials` | use those; if the admin password was operator-supplied no change is forced at first login |
| Login page loops back to the dashboard login button | OIDC redirect URI mismatch — accessing via a different hostname than installed | use the exact domain; check the browser URL bar |
| Zitadel page: `The requested redirect_uri is missing in the client configuration.` | same as above, or the Dashboard app's redirect URIs were edited in the Zitadel console | Zitadel console → Projects → NETZILO → Dashboard → Redirect URIs must contain `https://<domain>/nb-auth`, `/nb-silent-auth`, `/nb-auth-x`; post-logout `https://<domain>/`, `/nb-logout` |
| Zitadel page: `code_challenge required` / `invalid client_id / client_secret` | Dashboard app auth method changed from **None (PKCE)** | set back to None |
| Dashboard: "Oops, something went wrong — There was an error logging you in." | token could not be validated by the dashboard/management | `curl https://<domain>/.well-known/openid-configuration` must return `"issuer":"https://<domain>"`. The API only answers `{"message":"token invalid","code":401}`; the reason is logged **at debug level only** as `Error when validating JWT claims: … invalid issuer` / `… invalid audience` (§11). Either one → `management.json` `HttpConfig.AuthIssuer`/`AuthAudience` vs Zitadel Dashboard client id |
| Infinite spinner after login | dashboard cannot reach the API: `/api/users` failing (CORS, 5xx) | `curl -sS https://<domain>/api/users -H "Authorization: Bearer x"` should be 401 not 5xx. A 5xx is logged at `info` as `got a handler error: <reason>` (level `error`); a 4xx (401, 403, 404, 422) is logged only at debug (§11). Error bodies are lowercased, so match them with `grep -i` |
| `User could not be found` / `User is locked` / `User is not active` | Zitadel user state | see `04-identity-and-sso.md` §5 (unlock/reactivate/reset) |
| A mistyped or unknown username goes on to the password page, then back to the first page with `Username or Password is invalid` | **Ignore unknown Usernames** is on: the login does not say whether a user exists (`02-server-operations.md` §24.9) | expected; check the spelling of the username |
| Password reset email never arrives | **no SMTP is configured by the installer** | configure SMTP in the Zitadel console (`04-identity-and-sso.md` §6) or reset the password from the dashboard/console instead |
| `user.failedlogin` events pile up in Activity | expected audit of failed IdP logins | investigate the user/IP |
| New user invited from dashboard never receives email | same SMTP gap | create the user with **Create password** instead of **Email invitation**, or configure SMTP |
| Admin sees plan limits ("Upgrade Plan") on a self-hosted server | tenant not Enterprise and MSP mode not active | `02-server-operations.md` §12.2 |
| `admin access is not allowed from <address>` for an admin at an allowed address, or every admin at once | the admin access restriction sees a different address: a proxy, load balancer or node address (the client address is lost before Management), or the admin's address changed | run the test in `01-server-install.md` §1.7; fix the proxy chain; to get back in, the operator turns the restriction off (`25-users-groups-and-account-settings.md` §4a) |
| Activity log or peer locations show addresses that cannot be right (a private address for outside callers, or one a device chose) | the reverse proxy does not set `X-Real-IP` / `X-Forwarded-For` itself on every Management route | `01-server-install.md` §1.7 |

---

## 3a. The dashboard shows user IDs instead of names

**Symptom:** after a Zitadel update, the Users page, peer owners or the activity log show
user IDs (long numbers) instead of names and e-mails, usually for some users only. The
users still sign in.

**Cause:** Zitadel 4 answers a list request without a limit with at most 100 users (1000
on the older API). Management loads each account's users from Zitadel in one list, so it
knows only the first 100; everyone else is shown by ID. Both list limits must be `0`
(no limit, as before Zitadel 4).

**Check:** Management's log line `loaded N users for account <id> from IDP` with `N`
stuck at `100` for an account with more users; and the settings themselves:

| Layout | Check |
|---|---|
| Docker (`/opt/netzilo`) | `grep QUERYLIMIT /opt/netzilo/zitadel.env` |
| Kubernetes / OpenShift | `kubectl -n <namespace> get deploy net-zitadel -o yaml \| grep -A1 QUERYLIMIT` |

Both must print `ZITADEL_SYSTEMDEFAULTS_DEFAULTQUERYLIMIT` and
`ZITADEL_SYSTEMDEFAULTS_MAXQUERYLIMIT` with the value `0`.

**Fix (Docker):** the one-liner's `--upgrade` and `update zitadel` add both
(`02-server-operations.md` §4.10). By hand:

```bash
cd /opt/netzilo
grep -q '^ZITADEL_SYSTEMDEFAULTS_DEFAULTQUERYLIMIT=' zitadel.env || echo 'ZITADEL_SYSTEMDEFAULTS_DEFAULTQUERYLIMIT=0' >> zitadel.env
grep -q '^ZITADEL_SYSTEMDEFAULTS_MAXQUERYLIMIT=' zitadel.env || echo 'ZITADEL_SYSTEMDEFAULTS_MAXQUERYLIMIT=0' >> zitadel.env
docker compose up -d zitadel
docker compose restart management
```

**Fix (Kubernetes / OpenShift):** add both to `net-zitadel`'s `extraEnv` in the values
file the release was installed with (`53-openshift-install.md` §6.6), then `helm upgrade`
with the same values files, or `terraform apply` with the current Terraform module (it
sets both). The chart's own default sets both too, but an `extraEnv` list in a values
file replaces the chart's list, so the values file must carry them. Then restart
Management: `kubectl -n <namespace> rollout restart deploy/net-management`.

**Verify:** Management logs `loaded N users … from IDP` with the account's real user
count, and the dashboard shows names again.

---

## 3b. The Zitadel console shows `[unimplemented] HTTP 404`

**Symptom:** after the server's Zitadel is updated to version 4, the Zitadel console
(`https://<domain>/ui/console`) shows a red `[unimplemented] HTTP 404`, and pages such as
an application's settings, projects or the default settings do not load. Sign-in and the
Netzilo dashboard work.

**Cause:** the console of Zitadel 4 calls API services earlier versions did not have
(`zitadel.app.v2beta.AppService`, `zitadel.project.v2beta.ProjectService`,
`zitadel.feature.v2.FeatureService`, `zitadel.settings.v2.SettingsService`,
`zitadel.instance.v2beta.InstanceService` and others). The reverse proxy routes only the
services it was set up with; the rest reach the dashboard, which answers 404.

**Check:**

```bash
curl -s -o /dev/null -w '%{http_code}\n' -X POST -H 'Content-Type: application/json' -d '{}' \
  https://<domain>/zitadel.app.v2beta.AppService/GetApplication
```

`404` is this problem; `401` means the call reaches Zitadel.

**Fix**, by how the server runs:

| Layout | Fix |
|---|---|
| Docker (one-liner install) | `--upgrade` or `update zitadel` adds the routes (`02-server-operations.md` §4.10). By hand: in `/opt/netzilo/Caddyfile`, next to the other Zitadel routes, add the three lines below, then `docker compose restart caddy` |
| OpenShift or Kubernetes with the Terraform module | pull the current module and `terraform apply` |
| OpenShift or Kubernetes with Helm by hand | add every Zitadel API service to `net-zitadel`'s ingress paths, as `53-openshift-install.md` §6.6 generates them, then `helm upgrade` with the same values files |

```caddyfile
    reverse_proxy /zitadel.* h2c://zitadel:8080
    reverse_proxy /v2beta/* h2c://zitadel:8080
    reverse_proxy /resources/v3alpha/* h2c://zitadel:8080
```

On an ingress-nginx Ingress, list each service by its full name ending in `/`
(`/zitadel.app.v2beta.AppService/`). ingress-nginx serves a path without a trailing slash as
`<path>/`, so a shorter prefix such as `/zitadel.` matches nothing and breaks every Zitadel
API call, Management's included.

A proxy of the customer's own in front of the Netzilo server needs no change when it
forwards every path to the server. If administration paths are restricted at it
(`55-identity-provider-admin-allowlist.md`), add `/v2beta/*` and `/resources/v3alpha/*` to the
restricted paths: they are Zitadel administration APIs.

**Verify:** the check above answers `401`, and the console pages load.

---

## 4. Clients cannot connect to the server

| Symptom on client | Server-side check | Fix |
|---|---|---|
| `Management: Disconnected` | `curl -sS -o /dev/null -w "%{http_code}" https://<domain>/api/users` → 401 means management is fine | client network/proxy; certificate not trusted by the client OS (provided cert with missing intermediates → installer warns `fullchain.pem contains only the leaf certificate.`) |
| `Signal: Disconnected` while management connected | `docker compose logs signal` | Caddy route `/signalexchange.SignalExchange/*` → `signal:10000`; restart signal |
| Signal reconnects **once a minute** on every client: client log `gRPC Signal connection disconnected … RST_STREAM with error code: INTERNAL_ERROR` 60 s apart | `docker compose logs --since 5m caddy \| grep -c 'aborting with incomplete response'` (`reading: i/o timeout`) | Caddy 2.11+ cuts a request body idle for 1 minute; add `read_body_idle 5m` and restart Caddy (`02-server-operations.md` §24.2) |
| after **Expire All Logins**, a scheduled login expiry or a sign-out, a device (or a browser session, or a published-application tunnel) signs in again but cannot reach some peers for minutes; those peers log `wrongly addressed message` for its key | management's image date (`02-server-operations.md` §24.7) | management built before 10 December 2026, 12:00 UTC did not tell the other peers that the renewed login was valid until an unrelated change. Update management; meanwhile save any policy unchanged, which reaches every peer within 30 s |
| API calls with valid PATs get `401` and devices fail to log in **only under load** (many reconnects, a reverse-proxy restart) | management log `too many clients already` | the bundled Postgres's 100 connections ran out; raise it to 300 (`02-server-operations.md` §24.4) |
| `Relays: 0/2 Available` | `docker compose logs coturn`; `ss -lunp \| grep 3478` | open the required relay ports inbound: 3478/udp, 5349/tcp and the relay range 49152–65535/udp (`02-server-operations.md` §11 has the full required/optional list); behind 1:1 NAT add `external-ip=` to `turnserver.conf` (`02-server-operations.md` §12.4) |
| TURN test from a browser (WebRTC trickle-ICE sample) shows no `relay` candidates | | same port problem, or the TURN credential in `management.json` (`TURNConfig.Turns[].Password`) differs from `turnserver.conf` `user=self:<pw>` (only if someone edited one of them) |
| `peer is not registered` for all clients after a restore | restored DB is older than the peers' registrations | re-enrol the affected peers |
| Setup keys rejected: `setup key is invalid` | key expired/revoked/over limit in Dashboard → Setup Keys | new key |
| Peers connect but cannot see each other | policies (`08-network-administration.md` §4); the shipped compose sets `NB_DISABLE_PEER_BROADCASTS=true` on management, so clients pull updates every ~30 s | wait 30 s or `netzilo refresh` on the client |
| Client keeps retrying with `client version X is below the minimum version Y this server accepts` | Activity: Outdated client refused (`peer.version.refused`); `MinClientVersion` in `management.json` | upgrade the client, or lower or remove `MinClientVersion` and restart management (`02-server-operations.md` §22.2) |
| Client refused with `this server computes network maps and requires a client that takes them` | Activity: Unsupported client refused, `reason` `computed_network_map_required`; management runs `NB_SERVER_NETWORK_MAP=enforce` | upgrade the client (5.8 or later), or set `NB_SERVER_NETWORK_MAP=true` (older clients then compute their own maps) and restart management (`02` §22.1) |
| A device is refused at login or sync and its log gives no reason | Activity: Client attestation failed, `refused` true, `reason`; `ClientAttestation` `enforce` in `management.json` | upgrade the client or fix its clock; or set `"report"` and restart management (`56-client-attestation.md` §7) |
| Every up-to-date peer shows **Attestation: Invalid** after a server upgrade | management start-up log: `this build accepts no attestation key, every client fails it` | the management image is not a Netzilo release build; install the release image (`56-client-attestation.md` §7) |
| Policy or posture check change takes up to 30 s (desktop) or 5 min (mobile) to apply | management computes maps (`NB_SERVER_NETWORK_MAP=true`/`enforce`): changes arrive with the device's next periodic sync | wait, or `netzilo refresh` on the client (`02` §22.1) |
| gRPC works only on port 33073 for old clients | management also listens on legacy 33073 internally, but Caddy exposes only 443 | clients must use `https://<domain>` (443) |

---

## 4a. Signal and relay (STUN/TURN) — dedicated diagnosis

Three server components stand between two peers, and they fail differently. Identify
which one before touching anything.

| Component | What it does | If it is down |
|---|---|---|
| **Management** | authenticates peers, distributes the network map, policies, routes and the **list of STUN/TURN servers with credentials** | peers cannot enrol or receive updates; existing tunnels keep working |
| **Signal** | relays the connection *offer* between two peers (ICE candidates) so they can find each other; stateless, carries no data | peers stay `Connected` to management but **new** peer-to-peer connections never establish |
| **Relay (coturn)** | **STUN** tells a peer its public address; **TURN** forwards WireGuard packets when a direct path cannot be found | peers behind restrictive NAT show `Disconnected` or flap; peers that could connect directly still work |

Shipped configuration (the installer writes it; know it before diagnosing):

- coturn runs in **host network mode**, so its ports belong to the host and a host
  firewall applies to them. It listens on `3478` tcp+udp (STUN/TURN), `5349` tcp+udp
  (TURN over TLS/DTLS), and allocates relay addresses from `49152–65535/udp`. Of these,
  clients use `3478/udp`, `5349/tcp` and the relay range; `3478/tcp` and `5349/udp` are
  not advertised to clients (`02-server-operations.md` §11).
- Peers receive from management: `stun:<domain>:3478`, `turn:<domain>:3478` (UDP) and
  `turns:<domain>:5349?transport=tcp`, with a **static** username `self` and a password
  that must match `user=self:<password>` in `turnserver.conf`. Credentials are not
  time-based.
- In Let's Encrypt mode **no certificate is mounted into coturn**, so `turns:5349` cannot
  complete TLS; clients fall back to `turn:3478/udp`. UDP 3478 must therefore be
  reachable (`02-server-operations.md` §8.4).
- `external-ip` is **not** set. Behind 1:1 NAT (every cloud VM) coturn advertises its
  private address in relay candidates (`02-server-operations.md` §12.4).
- Signal is reached through Caddy on 443: route `/signalexchange.SignalExchange/*` →
  `signal:10000` (gRPC over h2c).
- An account can override the built-in relay with Integrations → Networking (Twilio,
  Cloudflare, or **TURN/STUN Servers**); if one is active, the peers are not using
  coturn at all — check there first.

### 4a.1 Read the client first

`netzilo status -d` on any affected peer tells you which component to look at:

| Client shows | Points at |
|---|---|
| `Signal: Disconnected, reason: …` while `Management: Connected` | signal container or its Caddy route |
| `Relays: 0/2 Available` (`--detail` lists each URI as `Unavailable, reason: …`) | coturn not reachable: ports, host firewall, cloud security group, container down |
| `Relays: 1/2 Available` with the `turns:…:5349` entry unavailable | expected on Let's Encrypt installs (no TLS cert for coturn); only a problem if UDP 3478 is also blocked at the client's site |
| every peer `Connection type: Relayed` | direct paths impossible (symmetric NAT, UDP blocked at client sites); relay is working; performance complaint, not outage |
| peers `Disconnected`, handshake `-`, relays available | signal exchange failing, or relay allocations blocked (port range) |
| one site fine, another all-relayed or failing | the failing site's outbound firewall, not the server |

### 4a.2 Verify signal (server)

```bash
cd "$C"
sudo docker compose ps signal                         # Up
sudo docker compose logs --tail=100 signal            # errors?
grep -n "signalexchange" Caddyfile                    # route must exist
sudo docker compose logs --tail=200 caddy | grep -i signalexchange | tail -5
```

Signal keeps no state; if the container is Up, the route exists and Caddy is serving 443,
signal works. A restart is harmless: `sudo docker compose restart signal`. If `netzilo
status` still shows `Signal: Disconnected` afterwards, the problem is between the client
and port 443 (proxy, TLS trust, DPI on HTTP/2 — try `NB_FORCE_WS=1` on the client).

### 4a.3 Verify STUN/TURN (server)

Ports and process:

```bash
sudo ss -lunp | grep -E ':3478|:5349'                 # udp listeners
sudo ss -ltnp | grep -E ':3478|:5349'                 # tcp listeners
sudo docker compose logs --tail=200 coturn            # "401" lines = credential rejections
```

Credentials consistent between what management hands out and what coturn accepts —
compares hashes, prints no secret:

```bash
cd "$C"
A=$(sudo jq -r '.TURNConfig.Turns[0].Password' management.json | tr -d '\n' | shasum -a 256 | cut -c1-12)
B=$(sudo sed -n 's/^user=self://p' turnserver.conf | tr -d '\n' | shasum -a 256 | cut -c1-12)
[ "$A" = "$B" ] && echo "TURN credentials consistent" || echo "MISMATCH: management.json vs turnserver.conf"
```

A mismatch only happens if a file was edited by hand; fix by making `turnserver.conf`
match `management.json` and `docker compose restart coturn`.

Functional self-test with the tools shipped inside the coturn image (host network, so
`127.0.0.1` reaches the daemon):

```bash
cd "$C"
PW=$(sudo jq -r '.TURNConfig.Turns[0].Password' management.json)
# STUN binding
sudo docker compose exec coturn turnutils_stunclient -p 3478 127.0.0.1
# TURN allocation + client-to-client relay over UDP
sudo docker compose exec coturn turnutils_uclient -v -y -n 3 -u self -w "$PW" -p 3478 127.0.0.1
# TURN over TLS (expected to FAIL on Let's Encrypt installs — no cert mounted)
sudo docker compose exec coturn turnutils_uclient -v -y -n 3 -t -S -u self -w "$PW" -p 5349 127.0.0.1
unset PW
```

Read the results: a successful run reports the allocation and sent/received counts;
`401` in the output means the credential was rejected (run the consistency check
above); no response at all means the port is not reachable. Testing against
`127.0.0.1` proves the daemon; it does **not** prove the public path — cloud NAT
usually blocks hairpin, so test the public address from an outside machine (§4a.4).

### 4a.4 Verify from a client site

Browser test (documented for Netzilo): open the WebRTC **trickle ICE** sample page,
remove the default servers, add `turn:<domain>:3478` with username `self` and the
password from `management.json`, and gather candidates. Expect `host`, `srflx` (STUN
worked) and `relay` (TURN worked). `srflx` missing → UDP 3478 blocked between that site
and the server. `relay` missing with `srflx` present → the allocation was refused:
credentials (`401` in the coturn log) or coturn could not allocate. A `relay` candidate
proves only the allocation on 3478; it does not prove traffic can reach the allocated
port. Candidates complete but relayed peers still pass no traffic → the relay range
`49152–65535/udp` is blocked inbound to the server, or the server sits behind 1:1 NAT
without `external-ip` (§4a.5).

From a Linux/macOS machine outside the server's network, the same image works as a
client: `docker run --rm coturn/coturn turnutils_stunclient -p 3478 <public-ip-or-domain>`.

### 4a.5 Failure table

| Evidence | Cause | Fix |
|---|---|---|
| coturn `Cannot bind` / restart loop | 3478 or 5349 already used on the host | `sudo ss -lunp \| grep 3478`; stop the other service |
| Relays unavailable from everywhere; `ss` shows listeners | inbound 3478/udp (and 5349/tcp) blocked by cloud security group or host firewall | open them; on marketplace images they are open by default |
| `srflx` present, `relay` absent for all sites | allocation refused: credentials | run the consistency check (§4a.3) |
| `relay` candidates present, relayed peers pass no traffic | relay range `49152–65535/udp` not open inbound (host firewall or security group), or 1:1 NAT without `external-ip` | open the range; see the next row |
| relay works from the host, fails externally | cloud 1:1 NAT: candidates carry the private IP | add `external-ip=<public>/<private>` to `turnserver.conf`, `docker compose restart coturn` |
| `turns:5349` unavailable, `turn:3478` fine | expected in Let's Encrypt mode | leave it, or mount a certificate (`02` §8.4); ensure client sites allow UDP 3478 |
| relays fine, peers still `Disconnected`, signal `Connected` | ICE cannot complete: both sites block UDP and TCP TURN also blocked | at minimum allow outbound TCP 5349 or UDP 3478 from client sites |
| everything relayed for one site | that site's NAT/firewall blocks UDP to other peers | acceptable; open outbound UDP or set `--external-ip-map` on servers behind 1:1 NAT (`07` §3) |
| relays fine at install, broken after enabling an integration | Integrations → Networking overrides the relay list | check Twilio/Cloudflare/static config; **Test Connection** in the dashboard |
| coturn logs many `401` | credentials mismatch or a foreign client probing | consistency check; if consistent and clients work, ignore probing |
| high CPU on coturn | many relayed sessions | make direct paths possible (UDP at sites), or scale the host |

Logs to keep for escalation: `docker compose logs coturn` and `signal` for the window,
plus `netzilo status -d` from one affected peer at each site.

---

## 4b. Browsers with the extension cannot reach internal sites (clientless access)

The gateway, the extension's popup reasons, the HTTP answers browsers get, a curl test of
the whole path and the log lines are all in `43-clientless-access-gateway.md` §11. Start
with its §11.1 test from outside the server: it separates the server side from the
browser side in one step.

---

## 5. Performance and load

| Symptom | Evidence | Fix |
|---|---|---|
| Dashboard slow, API timeouts | `docker stats`; management log `too many clients already` | raise Postgres `max_connections` to 300 (`02-server-operations.md` §24.4); size the server by §13 |
| High CPU on management with many peers | `NB_SYNC_MAX_CONCURRENT=100` limits concurrent syncs per instance (code default 60 when unset; `NB_SYNC_JITTER_MS` spreads them, installer 1000); start-up logs `Sync rate limiter enabled: max_concurrent=N, max_jitter=Nms`. Since 5.6.648 logins do not take a sync slot, so a busy account's syncs no longer hold logins until the client gives up | expected under mass reconnect; increase instance size |
| Logins or new devices slow in a burst (morning start, mass reconnect), clients retrying | management WARN `write lock acquisition took <N>ms for account <id>` (over 100 ms; visible at `info`); `registration of peer <key> abandoned: its client gave up while it waited`; on Kubernetes the pod at its CPU limit (`kubectl top pod`, throttling) while the node has idle cores | upgrade to 5.6.648+ (registrations are written in batches, syncs read without the account lock, logins skip the sync limiter); **remove a CPU limit** on management (`02` §13); then look at what else writes that account at the time (admin automation, IdP group sync) |
| All admin changes and new registrations hang; existing tunnels keep working | management ERRO `waiting for Redis to take the cluster lock …`; `docker compose ps` / `kubectl get pods` shows Redis down | writes wait for Redis by design (nothing is lost): bring Redis back (`docker compose up -d redis`); reads keep working from Postgres meanwhile |
| Write errors, changes lost after a restart | ERRO `failed to flush … (account=…, retry=N)` then `operation … failed after 3 retries, DROPPING` | Postgres refused the writes (disk full §6, connections, credentials): fix Postgres at once; the dropped write must be redone by the admin |
| Need a CPU or memory profile for an escalation | — | set `NB_PPROF_ADDR=127.0.0.1:6060` in management's environment and recreate it (log `pprof on 127.0.0.1:6060`); the image has no curl or wget, so fetch from a helper sharing its network: `docker run --rm --network container:management curlimages/curl -s 'http://127.0.0.1:6060/debug/pprof/profile?seconds=30' > cpu.pprof` (or `/debug/pprof/heap`); on Kubernetes `kubectl port-forward <pod> 6060` and fetch from `127.0.0.1:6060`. Remove the variable afterwards. Keep it on loopback |
| OpenShift / Kubernetes: slow under load, pods restarting, `Evicted`, `Pending`, or refused (`failed quota`, `exceeded quota`) | `oc adm top nodes`, `oc adm top pods -n netzilo --containers`, the pods' QoS class and last termination reason, events (`53-openshift-install.md` §12.3) | read them with `53` §12.4: node too small, a CPU limit throttling, memory limit below the peak, requests below use, a quota or `LimitRange` (§12.2) |
| OpenShift / Kubernetes: the dashboard or API slow only while devices reconnect; Signal or the dashboard `BestEffort` | `oc get pods -n netzilo -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass` | charts before 1.0.1 requested nothing for Signal and the dashboard; upgrade the charts or set their resources (`53` §12.1) |
| Zitadel slow / 5xx under login storm | `ZITADEL_DATABASE_POSTGRES_MAXOPENCONNS=20` | raise to 40 in `zitadel.env` (keep total under Postgres `max_connections`) |
| Disk filling | `du -sh /var/lib/docker/containers/*` | container logs unbounded — configure Docker log rotation (`02-server-operations.md` §2.2); lower `ZITADEL_LOG_LEVEL` to `info` |
| Postgres volume growing fast | `events` table (activity) grows with usage; `account_stats` pruned at 90 days automatically | archive/stream events to S3 (Integrations → Event Streaming) and prune with a DB maintenance window (coordinate with Netzilo before deleting rows) |
| AI tables keep growing (`ai_usage_*`, `ai_sessions`, `ai_session_*` incl. `ai_session_search`, `ai_call_contents`, `ai_messages`, `aidr_observations`) | `docker compose ps` shows no `ai-retention`, or `docker logs ai-retention` shows `RUN FAILED`; management itself deletes no AI data | add the job with `--upgrade` or `update management`, or fix what the failed run printed (`02-server-operations.md` §20) |

---

## 6. Disk full

```bash
df -h /
sudo du -sh /var/lib/docker/containers /var/lib/docker/volumes/*netzilo_* /var/lib/docker/overlay2 2>/dev/null
sudo docker system df
```

Safe reclaim: `sudo docker image prune -f` (old images), truncate container logs
(`sudo truncate -s 0 /var/lib/docker/containers/*/*-json.log`) then configure rotation,
delete old backups under `/var/backups/netzilo`. **Never** `docker volume prune` on this
host — the `…netzilo_db_data` volume is the database. After freeing space `docker compose restart
postgres redis management zitadel`.

---

## 7. After a host reboot / cloud maintenance

Expected: all containers return automatically. If not:

```bash
sudo systemctl status docker
cd "$C" && sudo docker compose up -d && sudo docker compose ps
```

AWS: if the instance got a new public IP (no EIP association) DNS is stale → fix the `A`
record; Let's Encrypt renews on the same domain. Azure: the public IP is static.

Coturn advertises the host's addresses; a changed private IP requires no config unless
`external-ip=` was set manually — update it.

---

## 8. Upgrade went wrong

If the upgrade was a one-liner command (`02-server-operations.md` §4.10), it printed the
rollback and left a backup folder in `/opt/netzilo/backups/`; §4.10.2 there is the
procedure, with the same three cases as below. Otherwise:

1. `docker compose ps` — which container is failing; read its log (§2).
2. Roll back that one component to the digest recorded before the upgrade
   (`02-server-operations.md` §4.7). If no record was made, `docker image ls` still shows
   the previous image on the host; pin its digest. Recreate only that service with
   `docker compose up -d --no-deps <service>` so nothing else restarts.
3. If management applied an incompatible migration, restore the pre-upgrade dump
   (`02-server-operations.md` §7.1) **and** the old image together.
4. Zitadel migrations are forward-only; do not downgrade Zitadel after it started
   successfully on the new version — leave it and roll back only management/dashboard if
   needed.

---

## 9. Metering / billing (marketplace)

| Log (`/var/log/netzilo-metering.log`) | Meaning | Action |
|---|---|---|
| `metering disabled — skipping` | `METERING_ENABLED=0` (contract listing) | none |
| `no Marketplace product code on this instance — not a metered Marketplace launch; skipping` | AMI launched outside Marketplace | none (no billing) |
| `ERROR: could not read user count (got '…') — not reporting` | Postgres unreachable | fix DB; the timer retries hourly |
| `WARN: AWS meter-usage failed (rc=N) — will retry next hour` | IAM role lacks `aws-marketplace:MeterUsage` or no egress to the metering API | check instance role and outbound 443 |
| `no managed-application resource id on this instance — not a managed-app deploy; skipping` | Azure VM deployed outside the managed app | none |
| `WARN: no metering token — skipping` | VM identity lacks `Reader` on the resource group | fix role assignment |

Run now: `sudo systemctl start netzilo-metering.service && sudo tail -n 20 /var/log/netzilo-metering.log`.

---

## 10. When to escalate to Netzilo

Escalate (support@netzilo.com) with the first-pass output when:

- management logs a Go panic or `auto migrate` failure not fixed by rollback;
- Zitadel masterkey is lost and no backup exists (data recovery is impossible; the
  answer is reinstall + re-enrol, but confirm with the customer first);
- on-prem stack shows plan/billing limits although MSP mode is configured;
- a suspected bug in policy/route enforcement reproducible on a clean pair of peers.

Do not send an ad-hoc e-mail. Build the support package with
`12-escalation-package.md` — it defines what to collect, the mandatory redaction pass,
and the summary/timeline documents support needs. Never include `zitadel.env`,
`management.json`, `CREDENTIALS`, or database dumps in a ticket. Logs captured at debug
level need a line-by-line review before they leave the host (§11).

---

## 11. Management log level: what `info` shows, and running at debug

The shipped management command line sets `"--log-level", "info"`. What that means for
diagnosis:

| You are looking for | Level it is logged at |
|---|---|
| start-up lines (`management server version …`, `running HTTP server and gRPC server on the same port`), cache warm-up, fatal start errors (`failed creating Store`, `auto migrate:`) | `info` and above: always visible |
| API server-side failures (5xx) | `error`: `got a handler error: <reason>` — always visible |
| API client errors (4xx: 400, 401, 403, 404, 409, 412, 422) | **debug only**, same `got a handler error:` text |
| token validation reasons (`invalid issuer`, `invalid audience`, expired or malformed tokens) | **debug only** (`Error when validating JWT claims: …`); the client sees only `token invalid`. One exception is a `warning`: `token signed with a key the IdP does not publish` |
| `NOOP` sync lines, `FILTER_DIAG` lines | **debug only** |
| tenant/subdomain matching (`found matching tenant with subdomain=…`) | **debug only** |

API error bodies are lowercased versions of the server's message (for example
`{"message":"token invalid","code":401}`); search for them case-insensitively.

**Before raising the level, tell the customer:** debug output is much larger and can
contain sensitive values, such as database connection details, tokens, user e-mail
addresses and group membership. Keep the debug window short, and capture only what the
diagnosis needs.

**Compose deployments (on-premises installer, AWS image, Azure image, legacy
`infrastructure_files` compose).** The level is only a command-line flag; there is no
setting in `management.json` or the dashboard. Recreating management interrupts the
dashboard and API for a few seconds; tunnels are not affected.

```bash
C=$( [ -f /opt/netzilo/run/docker-compose.yml ] && echo /opt/netzilo/run || echo /opt/netzilo ); cd "$C"
sudo cp docker-compose.yml "docker-compose.yml.$(date -u +%Y%m%dT%H%M%SZ).bak"
sudo sed -i -E 's/("--log-level",[[:space:]]*")info(")/\1debug\2/' docker-compose.yml
grep -n -- '--log-level' docker-compose.yml          # expect "--log-level", "debug"
sudo docker compose up -d --force-recreate --no-deps management
sudo docker inspect management --format '{{join .Args " "}}' | grep -o -- '--log-level [a-z]*'
```

Reproduce the problem, then save only the lines you need to a root-only file
(`sudo sh -c 'umask 077; docker compose logs --since 15m management > /root/mgmt-debug.log'`).
**Turn debug off as soon as you have them**, with the same edit reversed:

```bash
cd "$C"
sudo sed -i -E 's/("--log-level",[[:space:]]*")debug(")/\1info\2/' docker-compose.yml
sudo docker compose up -d --force-recreate --no-deps management
sudo docker inspect management --format '{{join .Args " "}}' | grep -o -- '--log-level [a-z]*'   # expect info
```

Recreating the container also discards its old log, including the debug lines. Review the
saved file before sharing it: redact connection strings, tokens, keys and personal data
as described in `12-escalation-package.md`, and delete the file once the case no longer
needs it.

**Netzilo Cloud (hosted).** The customer cannot change the management log level. Collect
the client-side evidence and escalate (`12-escalation-package.md`).

