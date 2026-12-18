# Changelog — netzilo-admin

Versioning: **MAJOR** for a restructure that changes how the skill is loaded or where
files live, **MINOR** for new runbooks or substantive new procedures, **PATCH** for
corrections, clarifications, and command fixes.

An agent reading this to decide whether an update matters: scan the entries newer than
your installed version and look for the area you are working in.

## 4.38.0 — 2026-12-18

Decoys an account writes itself. New `57-decoys.md`: built-in and custom decoys, the library,
the decoy window (YAML, **Try a request**, the AI Assistant), deploying decoys with a policy,
*Decoy accessed* events with the rule that fired and who connected (`program`, `agent`,
`agent_program`), limits and troubleshooting. New `58-decoy-authoring.md`: the decoy YAML for
any agent writing one (the host and its services, rules by category and their fields, actions,
`response` and links, scripts), validating and trying it before saving, with examples that
validate. `20-policies-access-control.md`: the **Decoy** tab chooses decoys (`decoys`), in place
of the **Enable Decoy** switch; `21`, `44` follow. `33` and `34`: the decoy endpoints and
events.

## 4.37.0 — 2026-12-16

OpenShift resources, quotas and capacity: what each component requests, how to read and
satisfy a namespace's quota and `LimitRange`, how to measure a running cluster and turn
the measurements into a remedy, and Kubernetes reference figures. Minor: new procedures.

- `53` §12 (new): §12.1 every component's requests and limits on both paths, with totals;
  §12.2 quotas, `LimitRange`s and `ClusterResourceQuota`s (each case, a `LimitRange` that
  only fills in requests, limits for a quota that demands them); §12.3 measuring
  (`oc adm top`, QoS, events, a sampling loop, throttling and memory queries); §12.4
  measurements → cause → remedy; §12.5 reference figures from Netzilo Cloud (1,510 and
  2,010 devices arriving, policy changes); §12.6 what restarting each component costs.
- `53` §2.2: the cluster gate checks node capacity and quotas against the totals. §6.3,
  §6.4, §6.5: requests for the ingress controller and its admission Jobs, the Postgres
  cluster and Redis. §6.7, §7: changing a component's resources (the Terraform module's
  `envs/onprem` has a resources variable per component and `extra_values`). §8 gate 1: no
  `BestEffort` pod. §9.1: charts 1.0.1 give Signal and the dashboard requests. §10: quota,
  `LimitRange`, scheduling, throttling, `OOMKilled` and rollout-timeout rows. §11: the
  report carries resources and quotas.
- `02` §13: on Kubernetes, the measured cost of a gradual morning and a pointer to `53` §12.
- `03` §5: OpenShift rows for load, evictions, refused pods and `BestEffort` components.
- `00`: routing for cluster sizing, quotas and pods refused or evicted.

## 4.36.0 — 2026-12-15

Decoys, the Decoy Access posture item, non-existent application access, and published
applications leaving the Workplace. Minor: new features and their procedures.

- `20` §2, §3, §5: the policy's **Decoy** tab (**Enable Decoy**, `decoy_enabled`): what it
  records (*Decoy accessed*, `peer.access.decoy`), the device's decoy mark, and where decoys
  run (clients 5.9.812 or later on Windows and macOS, gateway and reverse-proxy sessions).
- `21` §1, §3: **Decoy Access** in Advanced Endpoint Settings (`decoy_access_check`, Block or
  Allow), its reasons, and clients before 5.9.812.
- `44` §3: **Hide non-existent domains** (`published_apps_hide_nonexistent`, on by default)
  and *Non-existent application access* (`published_app.nonexistent_access`). §4.3 (new):
  decoy applications. §5, §11, §12: the Workplace lists no published applications;
  `GET /api/users/current/published-apps` is always `[]`, and
  `GET /api/users/current/published-apps/host?host=` says whether one address is the
  caller's.
- `09`, `17`, `39`, `47`: the same change where they listed the user's applications.
- `33`, `34`: regenerated from the server.

## 4.35.0 — 2026-12-15

Zitadel 4's console and the reverse proxy. Minor: a new troubleshooting procedure and upgrade
step.

- `03` §3b (new): the Zitadel console shows `[unimplemented] HTTP 404` when the proxy routes
  only some Zitadel API services; the check, and the fix for Docker, the Terraform module and
  Helm by hand. On ingress-nginx every service is listed by its full name ending in `/`: a
  shorter prefix such as `/zitadel.` matches nothing.
- `02` §4.10: `--upgrade` and `update zitadel` add `/zitadel.*`, `/v2beta/*` and
  `/resources/v3alpha/*` to the Caddyfile.
- `53` §6.6 and §9.1: every Zitadel API service in `net-zitadel`'s ingress paths, plus
  `/v2beta/` and `/resources/v3alpha/`; check an older values file before upgrading.
- `55`, `19`: `/v2beta/*` and `/resources/v3alpha/*` are Zitadel administration APIs: added to
  the restricted paths of every allowlist (Caddy, nginx, Traefik, Kubernetes), and the
  Kubernetes example lists every service.

## 4.34.0 — 2026-12-13

Inbound policy, and both network-map settings in `management.json`. Minor: a new setting and its
rollout.

- `02` §22.5: the inbound policy (`InboundPolicy` in `management.json`, or `NB_INBOUND_POLICY`):
  destinations and routing peers on clients 5.9.810 and later drop what policy does not allow
  (`enforce`) or count it (`report`), whatever the sender runs. What it needs, what stays as
  before, the log lines and the rollout order.
- `02` §22, §22.1, §23: `ServerNetworkMap` in `management.json`, as `NB_SERVER_NETWORK_MAP`.
  A set environment variable wins; Management builds up to 5.9.810 read only the variables.
- `SKILL.md`: routing row for both.

## 4.33.1 — 2026-12-13

A device refused by Client Attestation is not told why. Patch: corrections.

- `56` §2, `02` §22.3, `03` §4, `07` §2, `13` §4: under `ClientAttestation` `enforce` a refused
  device gets a general server error. The reason is in the **Client attestation failed**
  event and the peer's attestation status; diagnose from those. Set `MinClientVersion` as
  well to have older Netzilo clients told to upgrade.

## 4.33.0 — 2026-12-13

Encrypted client logs. Minor: changed procedures for reading a client log.

- Clients 5.8.806 and later (the agent SDK and the mobile apps too) write their log files
  encrypted, readable by Netzilo support only. `13` §4.1, `37` §9, `40`, `38`, `06`, `00`,
  `05`, `10`: what that means for each file and path.
- Read a client log on the device with `diag.logs` and `diag.grep`, which return it as
  text: `07` §1 (replaces `tail` on the file), `11` §10.4, `02` §24, `26`. `13` §3 profiles
  server logs or text saved from those tools.
- `11` §6: a foreground probe logs to the console, captured in a file you can read.
- `12` §3, §6: the debug bundle carries the client log files encrypted; they cannot be read or
  redacted by the customer and go to Netzilo support as they are.

## 4.32.1 — 2026-12-12

Redis and access tokens, as the server keeps them. Patch: corrections.

- `00` §6, `02` §2, `16`: the bundled Redis requires a password, which the installer
  generates and gives to Management and the identity provider; a server whose Redis has
  none gets one at its next upgrade. The advice to keep port 6379 off the network stays.
- `00` §6, `02` §6.1, `14`, `52` §1: Management keeps only the hash of a personal access
  or service-user token; the value is shown once, when the token is created. `09` §3: a
  list or read shows `hashed_token`.
- `44` §6.1: the reverse proxy keeps the token it makes for a forwarding proxy's user in
  `<--data-dir>/proxy-pats.json` and reuses it while management still lists it.

## 4.32.0 — 2026-12-11

MFA for administrators' changes, per-user MFA, and tenant settings for every administrator.
Minor: new settings and procedures.

- `25` §4c (new): **Enforce MFA** on a user's page (`PUT /api/users/{id}/mfa-enforcement`):
  a second factor at every sign-in from the next one, with no Skip, external identity
  provider sign-ins included; refused for Agents. **Require MFA for administrator changes**
  (Settings → Permissions, `PUT /api/tenant/admin-mfa`): every administrator change needs a
  check from the last 2 minutes (**Confirm with MFA**; `POST /api/users/current/mfa-check`
  plus the `X-Netzilo-MFA` header over the API); administrators' PATs only read; Agents
  exempt; turning it on needs your own check; 5 wrong answers block checks for 10 minutes.
  §1, §2, §4 table, §5, §7, §8 updated.
- `25` §4, §4a: tenant settings (profile, logo, language, Restrict administrator access) are
  open to every administrator; only **Delete Tenant** and billing stay with the Owner.
  "Restrict admin access" is now **Restrict administrator access**.
- `09` §1: an administrator's PAT cannot write while the MFA requirement is on; write with an
  Agent token. `04` §3: Enforce MFA next to Reset MFA.
- `33`: regenerated (`/api/users/{userId}/mfa-enforcement`, `admin_mfa_required`). `34`:
  regenerated (`user.mfa.enforce`, `user.mfa.unenforce`).

## 4.31.0 — 2026-12-10

Account enumeration on the login, for servers being updated. Minor: a new procedure.

- `02` §24.9 (new): **Ignore unknown Usernames**. With it off, the login and the
  password-reset page tell anyone which usernames exist. Installs from 10 December 2026
  have it on; older servers keep it off through every update, and an administrator turns it
  on once in the console (instance default, plus any organization with its own login
  settings). How to check it, what it does not cover, and why not to set it with
  `PUT /admin/v1/policies/login`. §24.1 check script: the install-time value. §24 intro.
- `02` §24.7: the Zitadel build from 10 December 2026, 13:20 UTC gives the LDAP login one
  error for an unknown username and a wrong password; how to tell the builds apart.
- `02` §4.9, §4.10: an update never turns the setting on.
- `04` §4: task row. `03` §3: an unknown username goes on to the password page (expected).

## 4.30.0 — 2026-12-10

The clientless gateway at scale, and what customers installing or updating it need. Minor:
new sizing and procedures, from a 1,000-browser load test and a production incident.

- `43` §10.6 rewritten as **Capacity and hardware**: per browser session, memory about
  14 MB with gateway images built before 10 December 2026, 12:00 UTC and about 4 MB after
  (1,000 sessions: the older image was killed out of memory at 14.3 GB, the current one held
  3.8 GB); management and the routing peer per session; first-request timing; how to
  measure. §10.4: telling the builds apart (the version still reads 5.8.801). §8:
  Kubernetes resources (6Gi per 1,000 sessions, no CPU limit) and a PVC to keep the session
  peers. §5: `DAC_OVERRIDE`. §11.3: four rows (out of memory, first-page `403`, new peers
  after every restart, unreachable after a login expiry).
- `02` §24.6 (new): adding `DAC_OVERRIDE` to the gateway of an older install, so it keeps
  its session peers. §24.7: management, gateway and reverse-proxy fixes by image build
  time, including the login-expiry fix (a renewed login reached its peers only after an
  unrelated change). §24 intro and check script cover the gateway and the image dates.
- `03` §4: the login-expiry row. `25` §4b: what Expire All Logins means for gateway and
  published-application sessions, and the workaround for older management.
- `44`, `02`: version wording replaced by the build-time rule (the fixed builds still
  report 5.8.801).
- `11` §10 (new): **through the gateway or the reverse proxy, session peer to target**, for
  agents: reproduce without a browser (`curl --proxy … --proxy-user diag:$TOKEN`), find the
  `vp-<n>-PROXY`/`-RPROXY` peer and its key, the session-side log lines and what each means,
  the target side (`status -d`, `wrongly addressed message`, unknown-peer auto-sync answered
  unchanged, the serial), management's lines for the key, and the report. `43` §11, `44`
  §11 point there.

## 4.29.0 — 2026-12-10

Published applications at scale, and tuning servers installed before December 2026. Minor:
new procedures and sizing, from a 1,000-user load test of the reverse proxy on one server.

- `02` §24 (new): **Tuning a server installed before December 2026**, step by step with
  checks: Caddy `read_body_idle 5m` (Caddy 2.11+ cut every client's Signal stream once a
  minute; restart, not reload; leave the `servers :80,:443` block alone), Caddy `debug` off,
  bundled Postgres `max_connections=300` (100 ran out under load and management 5.8.801
  answered refused tokens), external Postgres limits, log rotation, and what the next
  `reverse-proxy` and `management` releases after 5.8.801 change. §2.2, §5 and §13 point
  there; §5 now says raise Postgres rather than lower management's pool; §13: each
  concurrent published-application user counts as a device.
- `44` §10.5 rewritten as **Capacity and hardware**: cost per concurrent user in the
  reverse proxy (about 9 MB up to 5.8.801, about 4 MB later), management, the routing peer
  and the front door; 1,000 users on 8 vCPU / 16 GB measured (ramp and all-at-once);
  first-request and restart timings; hardware notes; how to measure your own. §7: no
  `read_body` on Caddy (it would cut every stream). §11.2: four new rows (Signal cut each
  minute, 401/429 under load, empty 200/404 in a burst, memory per user).
- `03` §4: the once-a-minute Signal reconnect and the 401-under-load rows; the Postgres
  rows now raise `max_connections`. `01`, `19`: sizing with published applications.

## 4.28.0 — 2026-12-09

Interactive authentication only, and Expire All Logins. Minor: new settings and procedures.

- `25` §4 (two rows) and §4b (new): **Enforce interactive authentication only** with
  **Disable PAT usage** (`pat_usage_disabled`) and **Disable setup key usage**
  (`setup_key_usage_disabled`), both off by default: what each refuses and where, what keeps
  working (registered setup-key devices), what stops (gateways, the AI gateway and automation
  on service tokens, MCP OAuth), the refusal events. **Expire All Logins**
  (`POST /api/accounts/{id}/expire-logins`): identity provider sign-out, the JWT cutoff,
  device expiry (setup-key and service users' devices stay), MCP grants, the self-hosted
  ZITADEL requirement, federated identity providers. §5: the endpoint.
- `15` §2: both actions in "what each action actually does"; §4: what to do when you cannot
  tell which credential leaked.
- `24` §5.4: forcing re-authentication of everyone is now immediate; §6: the setup key, PAT
  and expired-login refusals. `07` §2: the three client messages.
- `33`, `34` regenerated: the two settings, the endpoint, events 189–193.

## 4.27.0 — 2026-12-08

Client Attestation, the device's key in `config.json`, and where every event came from. Minor:
new runbook and sections.

- `56-client-attestation.md` (new): `ClientAttestation` `off`, `report`, `enforce` and
  `ClientAttestationRevokedKeys` in `management.json`; what each setting does to a device; the
  peer's **Attestation** status (Valid, Missing, Revoked, Invalid, Not checked), recorded under
  every setting; the Client attestation failed event (`peer.attestation.failed`) and its
  reasons; rolling out, revoking a key, diagnosis.
- `02` §22: Client Attestation among the admission settings, its refusal row and rollout.
  §23 (new): every `management.json` key, including `ClientAuthorizationFlow.SessionFlow` (off
  by default).
- `05` §6: `NZ_CONFIG_KEY`, a container's device id (one random value per container, kept with
  its volume), in both `docker run` commands and the Kubernetes example; the dashboard's
  Docker command generates one. §10.1 (new): since 5.8.801 the WireGuard key in `config.json`
  is encrypted to the device's hardware; upgrade, copied or restored files, unreadable serials,
  board swaps, downgrades.
- `07` §2: the attestation refusal and both config key messages. §7, `22` §6: STUN/TURN
  "context deadline exceeded" behind an exit node on clients before 5.8.800; since 5.8.800
  every control socket is pinned to the physical interface on macOS and Windows;
  `NB_USE_LEGACY_ROUTING`.
- `24`: the peer page's **Attestation** row and the peers API `attestation` field; setup key
  **Renew** (new key from the old one's settings, old key revoked, Workspace profiles moved,
  the new key shown once) and `POST /api/setup-keys/{id}/renew`; new peer after a disk image
  or board swap.
- `30` §1: `real_ip` with its location on every event recorded from a request (admin, device,
  refusal, failed peer login) or about a peer (its last address), and on access flows; rows
  end with "from `<ip>` `<location>`"; SIEM change: failed peer logins carry `real_ip` instead
  of `peer_ip`; "Policies for peer … were evaluated", with the `peer` field, also from
  Management.
- `13` §4.8, `03` §4: the attestation refusal and the "no attestation key" server build.
- `34`: `peer.attestation.failed`; `real_ip` on failed logins; `peer` on policy evaluations
  (catalogue regenerated).

## 4.26.0 — 2026-12-08

Where network maps are computed, and which clients a server admits. Minor: new section.

- `02` §22 (new):
  - `NB_SERVER_NETWORK_MAP` (Management environment): unset, `true`, `validate`, `enforce`; what
    each does for clients that take computed maps (5.8 and later) and for older clients; posture
    decided by Management, sources excluded at destinations, changes at the next periodic sync,
    "Policies evaluated" recorded by Management, the CPU cost; setting it in Helm and Compose; the
    client log line that tells which kind of map a device applies;
  - `MinClientVersion` (`management.json`): refused at login and on the update stream, left out of
    other devices' maps, still listed, back by itself once upgraded;
  - what a refused device logs, the Unsupported client refused and Outdated client refused events
    with their reasons, and the order to roll it out in.
- `13` §4.8: the three refusal reasons, their codes and what to do.
- `03` §4: symptom rows for both refusals and for posture changes arriving at the next sync.
- `30` §1 and `34`: `peer.sync.refused` and `peer.version.refused` (catalogue regenerated).

## 4.25.2 — 2026-12-07

Zitadel's list limits. Patch: correction.

- Zitadel 4 returns at most 100 users from a list request without a limit, so the
  dashboard showed user IDs instead of names beyond the first 100 users of an account.
  Both `ZITADEL_SYSTEMDEFAULTS_DEFAULTQUERYLIMIT` and `ZITADEL_SYSTEMDEFAULTS_MAXQUERYLIMIT`
  must be `0`.
- SKILL.md rule 14 (new): check both on every install, upgrade or review.
- `03` §3a (new): symptom, check and fix for Docker and Kubernetes / OpenShift.
- `02` §5 and §4.10: the settings, and that `--upgrade` and `update zitadel` add them.
- `53` §6.6 and §9.1: both in `net-zitadel`'s `extraEnv`; add them to an older values file
  before upgrading.

## 4.25.1 — 2026-12-07

Management's own address on the allowlist when the customer's proxy is in front. Patch:
clarification.

- `55` §2 and §6.3:
  - behind the customer's own proxy, Management calls Zitadel through the public domain;
  - when the proxy sees the server's public address, that address must be on the list;
  - how to find it: the source of `/zitadel.admin.v1.AdminService/ListEvents` in the
    access log;
  - the check that those requests answer `200`.
- Verified with nginx in front and the §6.1 rules: Management's sign-in event pulls, user
  search and import, invites and user create/delete all succeeded.

## 4.25.0 — 2026-12-07

The client address at the reverse proxy, and the admin access restriction that decides by it.
Minor version: a new procedure.

- `01` §1.7 (new): Management takes each caller's address from `X-Real-IP` /
  `X-Forwarded-For`; the proxy must set both itself on every Management route (REST, gRPC,
  gRPC over WebSocket), Management must be reachable only through it, and the proxy must see
  the real client. The installer's Caddy blocks (default from this release), checking and
  fixing an older Caddyfile, Caddy behind another proxy (`trusted_proxies` and `{client_ip}`),
  ingress-nginx, nginx, and a test that names the address Management sees without saving
  anything. PASS checklist: the test.
- `25` §4a (new): the admin access restriction (Settings → Permissions → Restrict admin access): who is
  refused, entry formats (address, range, CIDR), the owner-only save that must include the
  caller, the API, the audit events, and how the operator turns it off when locked out.
- `02` §4.10: `--upgrade` and `update management` add the Caddyfile headers.
- `03` §3: two rows, a restriction refusing admins at allowed addresses, and impossible
  addresses in the activity log.
- `SKILL.md` rule 13 (new): check the client address on every install, upgrade and review.
  Verified on a fresh installer deployment: before the change a device could set the address
  Management recorded on the gRPC route; after it, the real address.

## 4.24.0 — 2026-12-07

Restricting the identity provider's administration APIs to known addresses at the reverse
proxy, with sign-in left open. Minor version: a new procedure.

- `55` (new): which Zitadel paths stay open for sign-in and which are administration;
  the addresses that must stay allowed (Management itself, then the admins); Caddy on a
  Docker install (backup, the rule, validate and reload, the test, rollback, what upgrades
  and reinstalls do to it); ingress-nginx on Kubernetes (check real client addresses and
  Management's range first, a separate allowlisted Ingress, the test, rollback); other
  proxies. Caddy and ingress-nginx v1.15.1 verified end to end.
- `55` §5 (new): Management's administration API at the proxy, for self-hosted
  single-organization servers (never multi-tenant). The validated list: paths blocked on
  every method, admin-only writes on paths every user reads, and `/api/internal`. Who
  must stay allowed (admins, automation with service tokens, an AI Gateway on another
  host). The Caddy block answers with Management's own JSON 403, and its test. On
  Kubernetes, the prefix entries. Derived from the access-control middleware and
  handlers, then checked route by route against Management 5.6.648 with a regular
  user's and an admin's token: a regular user's results and dashboard session unchanged,
  every listed path refused to an unlisted admin. `{id}` in method rules matches one
  path segment only (a deeper match would block users' own token and MCP-connection
  changes).
- `55` §6: the same rules for nginx and Traefik v3. Verified with Caddy, nginx and
  Traefik in front of a server, including a regular user's allowed writes executed,
  their dashboard session, the device sign-in start and 22 encoded or dot-segment path
  variants.
- `SKILL.md` rule 12 (new): remind the admin of these restrictions on every install,
  upgrade and review of a self-hosted server; apply them only with the admin's
  addresses, and the Management part never on a multi-tenant server.
- `01` §1.6 and the PASS checklist, `02` §4.10, `04` §3: the reminder, and the `/debug`
  health check from an allowed address.
- `19`: Step 6, restricting administration access, as steps a customer can follow.

## 4.23.1 — 2026-12-07

Server sizing from load tests, stated in concurrent devices. Patch: corrected guidance.

- `02` §13: size by devices connected at the same moment (not users or registered
  devices): up to about 1,000 on 2 vCPU / 8 GB, about 3,000 on 4 vCPU / 8 GB and about
  6,000 on 8 vCPU / 16 GB with Postgres on its own 2 vCPU / 4 GB server; what the figures
  assume and their pass criteria; CPU is the limit, Postgres is light; full mesh costs
  more; avoid burstable instances above about 1,000; cloud size names; Kubernetes. Replaces
  "up to a few hundred peers".
- `01`, `19`: the same sizes in the install requirements, the AWS `InstanceType` and Azure
  VM size choices, and the customer handout.

## 4.23.0 — 2026-12-07

Autoscaling Netzilo Server on Kubernetes: the Terraform module's autoscale environment, and
what several Management replicas need and buy. Minor version: new procedures.

- `02` §21.4 (new): `envs/autoscale` — HPAs and disruption budgets for Management, Signal,
  dashboard, Zitadel, AI worker and ingress; what it sets; its variables and defaults; node
  autoscaling; metrics-server (and why it cannot be uninstalled on DigitalOcean); the
  clientless gateway's own address on cloud load balancers.
- `02` §21.3: chart `replicas: null` so upgrades keep the autoscaler's count; the Postgres
  connection budget per pod; requests close to real use (Management 4 GiB without L1, nodes
  larger than the largest request); Redis memory for several L1-less pods.
- `02` §21.5: ingress shutdown grace period; streams are not rebalanced after a scale-up.
- `02` §21.7, §21.9: Signal pod loss, node memory evictions; lock-busy 500s, status-flush
  lock warnings and pool saturation lines.
- `02` §21.8 (rewritten): several replicas buy availability and capacity across accounts,
  not latency for one large account; admin writes to a busy account can return 500.
- `02` §16, `53` §1: one replica by default, `envs/autoscale` for HPAs. `53` §7.1 (new):
  installing it; §10: seven new pitfalls (replica reset, `<unknown>` HPA targets, pending
  pods, evictions, Redis OOM, refused connections on ingress scale-down, DOKS destroy).

## 4.22.0 — 2026-12-06

Netzilo Server 5.6.643–5.6.648 and clients 5.6.645+: several Management and Signal
replicas behind a load balancer, signing out versus freeing a device, access events v2,
registration bursts, and the server log lines that go with them. Minor version: new
procedures.

- `02` §21 (new): several Management and Signal replicas (multi-pod) — what the replicas
  share (Redis account entry and version, cluster write count, `lock:rmw`/`lock:account`
  locks, peer stream owners `nb:peer:owner:*` and close requests, device tool pub/sub,
  MCP OAuth / connector / PKCE sign-ins in Redis, rate limits, Postgres advisory locks for
  background jobs, ephemeral clean-up across pods, Signal pub/sub); requirements (Postgres,
  Redis 6.0+, not Redis Cluster, Management 5.6.648+); `management.json`
  `StoreConfig`/`RedisConfig`; `NB_DISABLE_L1_CACHE`, `NB_DISABLE_PEER_BROADCASTS`,
  `NB_SYNC_*`; chart `replicas` and the `extraEnv` list replacement trap; Signal
  `redis.password` / `NZ_SIGNAL_REDIS_URL`; grace period (20 s drain), CPU requests without
  limits, HPA and autoscaler behaviour; no session affinity; ingress sizing from the
  2,000-client test; how to check it; behaviour when a pod or Redis fails; the cost of
  running without L1; the log lines.
- `02` §16: high availability answer rewritten (single host for VM paths; Management and
  Signal can run several replicas on Kubernetes; gateway, reverse proxy, Zitadel and relay
  stay at one). `02` §13: Redis 6.0 minimum, measured registration and memory figures, no
  CPU limit on Management, `NB_PPROF_ADDR`. Other Kubernetes via the module's
  `openshift = false`.
- `53`: replicas are an explicit change (§1), management resources without a CPU limit
  (§6.7), Terraform `management_resources`, `tls_existing_secret`, `openshift` (§7), new
  pitfalls rows for replicas and ingress restarts (§10).
- `00`, `27`, `46`: MCP, connector and Claude Desktop sign-ins are kept in Redis; a restart
  or another replica no longer loses them and session affinity is not needed. `46`: the
  connector sign-in falls back to the dashboard address (5.6.647).
- `06`: **Service safety** rewritten — `netzilo down` signs out and keeps the device;
  `netzilo logout` (alias `deregister`, new) frees it and the server deletes the peer
  (owner's token only); service stop/restart, `debug for` and Ctrl-C keep identity;
  uninstall deregisters; `<config>.token.dat` per configuration; "this device is
  registered to another user" and the automatic new-key start-over; tray **Log out**; a new
  Connect replaces a pending sign-in. Older-client behaviour kept for reference.
- `05`, `07`, `12`, `13`, `17`, `24`, `26`, `36`, `37`, `39`, `40`, `41`, `47`: the same
  identity change everywhere a stop, restart, upgrade, uninstall or `mod.disconnect` was
  described as a logout; the Linux one-liner (checksum, uninstall frees the device);
  Workplace **Disconnect** / **Log out** in the apps and the Enterprise Browser; session
  ended by the IdP; deregister log lines.
- `30`, `20`, `11`, `09`, `34`: access events v2 — `policy.evaluation`,
  `peer.tunnel.established/failed/disconnected` with their meta, 30-second host access
  windows merged into access flows (`flow-<n>`, PostgreSQL only) while SIEM still gets one
  event per window; diagnosis queries use them. `34` regenerated (176 activities).
- `24`, `13`, `03`: registrations written in batches (up to 256 per account, one-off keys
  and usage limits exact), `registration abandoned`, lock-wait WARN lines visible at
  `info`, write-behind and Redis lock errors, Redis down = writes wait, logins no longer
  take a sync slot, NOOP by answer fingerprint, `pprof` capture. `13` §5.5 corrected (lock
  waits are not trace-only).
- `04`, `25`: JWT group sync applied about 0.5 s after sign-in in one save per account;
  invites need the Zitadel configuration (`the Zitadel IdP must be configured to send user
  invites`).
- `09`, `25`, `27`, `33`: personal access tokens that never expire (`expirable: false`,
  **This token expires**); expired-token `user.failedlogin` events; the AI Gateway renews
  its service token itself (`service-pat.json`), with its log lines and troubleshooting
  rows. `33` regenerated from the OpenAPI description.
- `09`: `/peers-stream` ends after the list and sends `X-Accel-Buffering: no` (5.6.647).
- `23`: 5.6.648 clients build the peers' DNS zone from the peers their policies reach.
- `24`: ephemeral peers are kept while any instance holds their stream.
- `26`: profile **Priority** (5.6.641, previously undocumented).

## 4.21.0 — 2026-11-26

The client as a published container image: rootless routing peers and exit nodes in
Docker, Kubernetes and OpenShift, the `NZ_` variable prefix, and the Linux posture values
that change with it. Minor version: new procedures.

- `05` §6 (rewritten): `ghcr.io/netzilo/net-client`, `rootless-latest` (netstack, no
  capabilities, any UID in group `0`, `/var/lib/netzilo`) and `latest` (kernel, `NET_ADMIN`,
  `/dev/net/tun`, `/etc/netzilo`); the default `docker run`; identity across restarts
  (`NZ_KEEP_IDENTITY_ON_STOP`); how a rootless routing peer or exit node relays TCP, UDP and
  ping; what a container peer reports; a restricted Kubernetes/OpenShift Deployment;
  diagnosis. The "no published image" statement and the hardened-Kubernetes exemption note
  are corrected.
- `06` §1: the variable prefix is `NZ_` (clients from 2026-11-26); `NB_` and `WT_` are still
  read and `NZ_` wins. `NZ_USE_NETSTACK_MODE`.
- `21`: the Netzilo Extension item is true only for Windows and macOS clients (and the
  Enterprise Browser); Linux reports false. Device Integrity on Linux fails only with a
  debugger attached; Linux clients before 2026-11-26 always failed it.
- `22` §4.1, §4.5, §5: routing peers and exit nodes as rootless containers, and what such a
  routing peer does instead of `wt0`, routing tables and firewall chains.
- `53` §4: routing peers inside an OpenShift cluster use the client image.
- `00`: a routing row for containers, routing peers and exit nodes.

## 4.20.0 — 2026-11-25

Header rules for the browser extension and the Enterprise Browser, and one table of the
`%netzilo.*%` variables for every path that fills them. Minor version: a new capability.

- `26` §5b (new): **Modify Headers** on a domain setting: set, append or remove request
  and response headers; the `headers` field; which request headers browsers append to;
  rules left out when a variable has no value; the `*` setting, profile order, exceptions,
  domain formats; typical rules (tenant restrictions, `X-Forwarded-For`, cache control);
  the API's 422 checks.
- `26` §5c (new): every variable (`username`, `email`, `userid`, `groups`, `tenant`, `ip`,
  `externalip`, `country`, `region`, `localip`, `localips`, `hostname`, `fqdn`,
  `deviceid`, `os`, `osversion`, `serial`, `clientversion`, `browser`, `browserversion`)
  with the client, with the extension alone, and in a published application's watermark;
  where `externalip` comes from; the local address the device actually uses.
- `26` §2 watermark, §5 table, §6 body, §8 diagnosis rows for header rules and variables.
- `26` §5: **Restrict Uploading Source Code** and **Restrict Viewing Source Code** are no
  longer offered; saving Restrict Content turns them off.
- `44` §4.2: the variables a published application's watermark takes.
- `33` regenerated (the public tenant logo).

## 4.19.0 — 2026-11-18

The AI Gateway without any other Netzilo component: a customer's proxy names its users
straight to the gateway's public door. Minor version: a new procedure.

- `27` §5.6 (new): a proxy listed in `--ai-trusted-proxies` sends an Admin agent's token
  and `X-Authenticated-User`; the gateway resolves the user itself (no reverse proxy,
  client or extension). Setup, the per-request decision, answers (`401`, `403 unknown
  user`, `503`), the 10-minute window, what applies (user filters, grants, limits,
  sessions) and what does not (no device), rules and log lines; certificates for a door
  reached by IP address.
- `27` §5.5: the "proxy names the user" scenario can target the published address or the
  public door, with the differences. §5.1: the plain-HTTP warning when trusted proxies are
  set. §5.4: the one exception to "never by address". Flag table: `--ai-trusted-proxies`.
- `44` §6.1: the proxy's token is read with `GET /api/users/current`; the same lookups
  serve the AI Gateway's public door.
- `00` and `SKILL.md`: pointers to §5.6.

## 4.18.0 — 2026-11-15

AI Gateway routing rules: send gateway requests to other providers and models by
condition, split by weight, with fallbacks. System One providers gain approvals, and a
provider's endpoint may be on the customer's private network. Minor version: a new
runbook.

- `54` (new): routing rules end to end — what they are for (cost, data residency,
  resilience, moving an agent such as Claude Code, local models); the **Routing Rules**
  tab under Edge → Governance (Priority, Active, Conditions, Targets, **Routed (7 days)**,
  Used By; Delete disabled while a filter uses a rule); the dialog tab by tab (Conditions
  in Builder or CEL with every field, operator and limit and each CEL refusal; Targets with
  weights, **Requested model** and **First token timeout**; **Chain Rule**; ordered
  Fallbacks; Name and Priority); how the gateway evaluates them (gateway filters only,
  users in several filters, lowest priority first, older first on a tie, chain rules,
  weights, fallbacks, a guardrail that changes the model wins, about a minute to reach the
  gateways); the grant rules between rules, filters and providers with every 412/422;
  the records (AI usage, **Routed by** in a session, the three activity events); the API
  with a worked example (create, add to a filter, stats) and example bodies (80/20 split,
  Claude Code to a cheaper model, a fallback chain); procedures; troubleshooting by
  symptom with a test request; and what is not available (complexity routing, adaptive
  routing).
- `29` §1, §2.2, §3, §4, §5: gateway filters gain a **Routing** tab (Browse Routing Rules /
  Add Routing Rule; Continue walks Targets → Models → Limits → Routing → Guardrails →
  Name) and the `routing_rules` field (omitted on update keeps them); endpoint and browser
  filters carry none; the grant a rule needs and its 422.
- `45` §1.1, §3, §4: models and providers a routing rule uses cannot be removed, disabled
  or deleted (412 naming the rule); disabling a whole provider is allowed and stops its
  rules. A provider endpoint an admin sets may be on a private network (RFC 1918, ULA);
  link-local addresses stay blocked.
- `27` §1, §7, §8, §9.2, §10: routing in the request's path, the gateway's
  `GET /api/ai-gateway/routing-rules` pull, the rule in usage records, the `gateway ai:
  routing …` log lines, a troubleshooting row.
- `30` §4a, §6: System One providers carry approvals — **Threat Analysis** for guardrail
  rules' `system_one()` checks, **Log Analysis** reserved for routing classification,
  never **Assistant**; a System One model is used only when approved; new providers start
  with Threat Analysis and existing ones were granted it once at upgrade; a named model
  must be approved; "No System One model is approved for Threat Analysis" and its fix;
  `GET /api/ai/models` and `/api/ai/capabilities` count text models only. §3 names
  **Routed by** and **Asked for** in a session's steps.
- `32` (the `system_one` builtin), `28` §3, §7, `10`, `08`: the Threat Analysis approval a
  `system_one()` check needs.
- `00` §3, `09` §2–§3, `35`, `SKILL.md`: routing rules in the task and page tables, the API
  catalogue and the filter and provider bodies.
- `33` regenerated from the current OpenAPI description: `/api/edge/routing-rules`
  (list, create, get, update, delete, stats), `GET /api/ai-gateway/routing-rules`, the
  filters' `routing_rules`, and the System One protocol description. `34` regenerated:
  **Routing rule created / updated / deleted** (172 activities).

## 4.17.0 — 2026-11-13

A customer's web proxy in front of a published application, typically an AI Gateway:
the proxy names each user and nothing changes on the devices. Minor version: a new
procedure.

- `44` §6.1 (new): a web proxy forwards its users with an Admin Agent's token and
  `X-Authenticated-User: <email>`, believed only from the application's new **Trusted
  Proxies** (IPs and CIDRs, §4). How the reverse proxy decides (service user, address,
  email among the account's users, role **User** only), the per-user PAT it makes once
  (365 days, named after the proxy's token, created by the Agent, reused after restarts),
  every answer, the failure-budget exemption for the proxy's address, and the security
  facts (the token is an Admin credential). §9, §10.1, §11.2 and §13 updated.
- `44` §10.3, `24`: reverse-proxy peers are **not** ephemeral (inactivity expiration removes
  them); a web proxy's users get one more tunnel each, registered as
  `vp-<proxy token name>-RPROXY` and owned by the user.
- `27` §5.5 (new): AI traffic through Squid or a secure web gateway — the two scenarios
  (the proxy names the user; users bring their Netzilo token), the rewrites and why OpenAI
  calls keep their `/v1` path, a Squid 6.9 configuration and rewrite helper tested end to
  end, and the Squid errors you meet (`ERR_CANNOT_FORWARD` after `peek`,
  `ERR_SECURE_CONNECT_FAIL` against an `http://` address).
- `25`, `00`: the Admin Agent as a web proxy's credential; the overview names the path.
- Gateways and AI gateways read single records instead of whole lists (`27` §6–§7, `43`,
  `13`): `GET /api/users/current` (new: the caller's record and `account_id`) for tokens
  and the account binding, `GET /api/peers?key=&ip=` (new filters) and `GET /api/users/{id}`
  for tunnel callers, each kept 10 minutes; the log says `bound to account <id>`. Older
  managements are still served by the old lists. `GET /api/users/{id}` now lets the
  **Owner** read other users (it allowed Admins only).
- `33` regenerated from the current OpenAPI description: `trusted_proxies` on published
  applications, the `email` filter on `GET /api/users`, `GET /api/users/current`,
  the `key`/`ip` filters on `GET /api/peers`, the providers' `slug`, `GET`/`PUT /api/tenant/language`, and
  `GET /api/users/current/device`.

## 4.16.0 — 2026-11-12

Enterprise Browser display language, set centrally on Windows. Minor version: a new
procedure.

- `48` §13.6: two machine registry policies under `HKLM\SOFTWARE\Policies\Chromium` —
  `ApplicationLocaleValue` (the browser's own language) and `ForcedLanguages\1` (the
  preferred language the Workplace new tab follows); both are needed. `reg add` and
  `reg delete` commands for Turkish and English, the ConfigMgr baseline, `chrome://policy`
  to check, what wins over the policies, and which other browsers read the same key.
  Verified on Windows with MSI and EXE installs.

## 4.15.0 — 2026-11-12

Netzilo Server on Red Hat OpenShift: a new delivery path, installed from the Netzilo
images and the Netzilo Helm charts the customer gives you as a local directory. Minor
version: a new runbook.

- New `53-openshift-install.md`: what gets deployed and under which SCC (§1), inputs,
  Gate 0 and DNS (§2), choosing Helm or the Terraform module (§3), the image list and the
  mirror rewrite (§4), cluster prerequisites — MetalLB with a pool that does not
  auto-assign, the ingress and the gateway sharing one address, an external load balancer
  in front of node ports, the CloudNativePG operator without a fixed user (§5) — the Helm
  install step by step with every values file (§6), the Terraform module's variables and
  outputs (§7), six verification gates (§8), upgrades, certificate renewal, backups and
  uninstall (§9), and every OpenShift-specific error with its cause and fix (§10). Every
  command was run as written on an OpenShift 4.20 cluster.
- `01`: the audience names the VM paths and points to `53` for OpenShift. `02` §16:
  OpenShift is a deployment target (charts given as a directory, no public chart
  repository); each Netzilo component is one pod. `00`: the OpenShift delivery path and
  its intake question. `42` §7, `43` §8, `44` §8.4: on OpenShift the charts deploy the
  worker, the gateway and the reverse proxy.
- `SKILL.md`: routing row and delivery paths.

## 4.14.0 — 2026-11-11

Browser sessions on the gateway: whose version they report, when they count as the
extension, how scripts authenticate and what a `504` means; Custom PAC profiles keep the
corporate proxy. Minor version: changed behaviour and a new procedure.

- `43` §3.3: the corporate proxy now applies to Custom PAC too. A *Proxy host:port* is
  chained by management (the script decides first, unedited; its `DIRECT` answers go to
  the corporate proxy; the browser's own machine and the gateway stay direct); a *PAC
  URL* is chained by the extension as in Automatic. What `routing`/`pac` serve versus
  what the profile stores; the refusal an older management gives. §3.2's Custom PAC row
  points to it.
- `43` §3.4: a session's Netzilo version is the gateway's own version, never the
  extension's; new row for the Netzilo Extension item (passes only for the extension's
  own sessions, never curl or a script); new paragraph on connections the session's own
  policy drops: `504` after 20 s plus *Target access blocked* with the target.
- `43` §11.1: the proxy credential is Basic with the token as the password; the reserved
  user names (`netzilo`, `netzilo-web`, `netzilo-api`); posture strings honoured only for
  `netzilo`; `Bearer`, empty passwords and service-user tokens get `407`; credentials
  without the assertion share one session per user. §11.3: `407` row (reserved names,
  1-minute memory of a refused token), `504` and `502` split, and a row for sessions that
  failed `NBVersionCheck` with no version check configured (gateways from before this
  change). §10.3: sessions show the gateway's version.
- `21` §1/§4/§6 and `24` §1: the same version and extension-item facts for browser
  sessions; the two reason-table rows extended.

## 4.13.0 — 2026-11-10

The Workplace in three places (the dashboard, the new Netzilo desktop app and the
extension's Workplace page, which is also the Enterprise Browser's new tab), the
workplace picker, the new tray menu, provider IDs on the AI gateways and sign-in with a
code. Minor version: new procedures.

- `47` §9 (new): where the Workplace runs and what differs by host (§9.1); the workplace
  picker in the desktop app, the extension and the Enterprise Browser — default
  workplace, Add Workplace and how an address is accepted, Connect, where the list is
  kept, the managed lock, every error (§9.2); the Workplace shows this computer's devices
  and shortcuts only for the user's own connected client on the same server
  (`GET /api/users/current/device`), otherwise as not signed in (§9.3); the workplace's
  name from `/.well-known/netzilo.json` (§9.4). §0 and §8.2 point to it; the menu's
  Dashboard link follows the `dashboard_view` permission; Onboarding shows in the
  dashboard only.
- `06` §5 rewritten as the desktop app: the window, start-up and autostart, the tray menu
  in order, and a table of where the removed tray items (Admin Panel, Network Routes,
  Advanced, Server Settings) went. §2: `--device-code` on `netzilo up` and `netzilo
  login`, its output and when to use it; routes are chosen with the CLI only. §3:
  `NETZILOSRV` sets the desktop app's Default Workplace.
- `04` §10 (new): how a device signs a person in — the dashboard hand-over (PKCE with
  `client_auth`, the `localhost` listener, `/nb-client-login`), the browser-session flow,
  the IdP flows, `--device-code`; the shared status card of the sign-in pages.
- `07` §2: rows for `--device-code`, a sign-in finished on another machine, and the
  success card before the client finishes; §10 rows reworded for the desktop app; §14
  (new): the desktop app and the Workplace on this computer — no devices although
  connected, the picker's errors, the missing name, the window that does not open at
  sign-in, the removed tray items.
- `45` §1.1, §1.3, §1.5, §4: the provider **ID** (`slug`): `<ID>/<model>` on every
  gateway, defaults, the types that take a free ID and the one-per-account types,
  immutability, the IDs given at upgrade and the switch clients must make from
  `openai/…`, `anthropic/…` or `nz-…`; new diagnosis rows. `27` §1 and §7 the same rule
  replaces `nz-<id>`; `09` the `slug` field and keeping it on import.
- `48` §13.5 rewritten: the Enterprise Browser's new tab is the Workplace with the
  workplace picker (replacing "Login to access your workplace" and the Custom card);
  with `FORCETENANT` the picker lists only the tenant with **Connect** (no Add, no
  Forget, other sign-ins refused), also after a logout, and a workplace chosen earlier
  is forgotten; §14.4, §16, §17, §18, §19 follow; tray wording.
- `43` §3.4a: the extension's Workplace page and its picker over the workplace registry.
  `49` §3: the popup's header buttons and the **Workplace** button.
- `01` §1.6 and `02` §1, §5: `NETZILO_WORKPLACE_NAME` in `dashboard.env` and what
  `netzilo.json` serves.
- `05` §1–§3, §4, §7, §8.2, §11, `40`, `41`, `37`, `10` §6, `26` §1 and §3: tray → the
  desktop app; sign-in with **Connect** on **Default Workplace**; `--device-code`; the
  Linux app's GTK 3 / WebKitGTK 4.1 libraries; the Enterprise Browser's new tab.
- `17` §2 and §3, `39`, `35`: end-user wording for the app's window, the extension's
  Workplace button and the picker; rows for "no devices" and the picker's errors; the
  terms desktop app, workplace picker and provider ID. `SKILL.md`: routing and overview.

## 4.12.0 — 2026-11-10

Database encryption: the sensitive columns of the management database encrypted with a
key in a key store the customer controls. Minor version: a new runbook.

- New `52-database-encryption.md`: what it protects and what stays readable (§1), how it
  works (data key wrapped by the key store's key, used at start only, background pass,
  Redis, cost; §2), choosing a key store (§3), the pre-flight including the support check
  and the two rules every customer must accept (§4); setting up HashiCorp Vault (transit
  key, policy, token / AppRole / Kubernetes auth, every field; §5.1), AWS KMS (key, alias,
  instance-role policy with the encryption context, the metadata hop limit for
  containers, region; §5.2), Azure Key Vault (vault with purge protection and a delete
  lock, a wrap/unwrap-only key, the role for the VM's managed identity, network, versionless
  key URL; §5.3) and a local key (§5.4); turning it on for the on-prem one-liner and the
  AWS and Azure images (§6.1), on servers installed before it existed and after every
  update (§6.2), on Kubernetes with workload identity, IRSA or Vault Kubernetes auth and a
  readiness probe (§6.3); every `NETZILO_ENCRYPTION_*` variable (§6.4); the `encryption
  status` check (§7); backups and restore, key rotation per key store, moving the key with
  `rewrap`, turning it off with `decrypt`, what never to do (§8); a troubleshooting table
  of every start-up and runtime message (§9); security notes (§10).
- `00`, `14` §2 and §8, `45`, `46`: stored credentials are encrypted when database
  encryption is on (Netzilo Cloud runs with it on; self-hosted servers turn it on with
  `52`).
- `02`: §1 and §6.1 list `EncryptionConfig` and the key store among what a restore needs;
  §4.9 an upgrade keeps the block and never turns encryption on; §5 a row for it; §7.2 the
  new host's identity must be granted on the key before management starts.
- `01` §1.6, §2.3, §3.2: database encryption is off after every install, with the key store
  each delivery path uses. `03` §2, `13` §5.2 and §5.4: the start-up line and the
  `database encryption:` families. `15` §4: a leaked copy of the management database.

## 4.11.0 — 2026-10-28

The new Workplace: a menu instead of the header and tabs, the **AI Workspace** (a chat
over the user's AI gateway with MCP tools), Online/Offline status on application tiles,
and the Devices and private-access panel. Minor version: new procedures.

- `47` (now "The Workplace: AI Workspace, Agentic Access, applications and devices"):
  §0 the page (menu, sections, panels, responsive behaviour, deep links, the previous
  layout at `/my`); §1 the Gateways & MCP Servers panel replaces the Agentic Access tab
  (rows, probes only while the AI Workspace is on screen and the tab visible, MCP health
  sessions closed); §7 the AI Workspace — what it sends and as whom (the dashboard
  session, no access token, no system prompt), choosing a model across gateways,
  attachments and their limits, Manual / Autopilot tool calls (Allow once, Allow for this
  chat, Deny, the 10-round Autopilot cap, Stop), history in the browser (last 20, images by
  name, removed at sign-out), Use in code, a diagnosis table; §8 Applications (filters,
  tile sizes, the Online/Offline check and why `http://` apps have no status), the Devices
  panel (strip marks, counts, paging, IP and domain copy, details) and private access;
  §5 rows renamed for the panel; §6 corrected: the gateway records the conversation after
  the guardrails, not only matched prompts.
- `14` §8: AI Workspace conversations as a data flow; the "AI Gateway" token is removed
  from the browser at sign-out, and the Workplace never sends it (probes and the chat use
  the dashboard session).
- `43` §3: private access is a row in the Devices panel, with the details on click and a
  15-second poll.
- `17`, `39`, `35`, `00`, `10`, `16`, `25`, `26`, `27`, `29`, `44`, `46`, skill index: the
  AI Workspace instead of the Agentic Access tab; application status on tiles.

## 4.10.0 — 2026-10-24

Agentic Activity: the home panel without tabs, the window's **Sessions** tab (the live
session hive) and every list read a page at a time. Minor version: new procedures.

- `30` §3: the home panel (cards Tokens, Cost, MCP Calls; a top list and a chart picked by
  icon — Top Teams, Guardrails, Models, Agents, Tools; Tokens, LLM Requests, MCP Calls; no
  Top Servers list or LLM Requests card any more); the window's tabs Overview | Teams |
  Sessions; Teams read 60 tiles at a time with server-side search; a team's flow over its
  40 busiest people with **N more people**, up to 500; the session list paged on the
  server; the session hive (colours as states only, fill order, the 250-hexagon cap, the
  team a person is counted in, levels, the legend filter); the API — tile paging
  (`offset`, `limit`, `q`, `total_tiles`, `max_tokens`), `people` and the `*others` node,
  `GET /api/ai/hive`, ETags; §6 four diagnosis rows (Sessions vs Teams counts, capped
  combs, Could not load, N more people).
- `51` §8: the hive as the company-wide view of what response actions hold.
- `09` §2, `10` §10, `08`: the hive endpoint and the panel without tabs.
- Skill index (`00`): a routing row for the Sessions tab and the hive.

## 4.9.0 — 2026-10-22

AI response actions: Netzilo isolates a hijacked AI session on its own, and administrators
stop AI activity anywhere with the AI Kill Switch (Netzilo Server, client and AI Gateway
v5.3.590, browser extension 5.2.578, Agent SDK 5.2.2). Minor version: a new runbook.

- New `51-ai-response-actions.md`: isolation (the AI Kill Switch) and inspection; autonomous
  response by Cruise Control Inspection and Containment (second strike, an administrator's
  lift wins, 7-day expiry); scopes (all, users, groups, devices, agents with glob patterns,
  sessions); Edge → Governance → **Actions** and a session's **Response Action** menu; the
  `/api/ai/controls` API with bodies and answers (`hosts`, `applied`); delivery and timing
  per host; what a stopped person or agent sees; session badges as real enforcement;
  activity events; the incident playbook; troubleshooting and limits.
- `32`: `session_control()` and `raise_control()` (builtins table, new Response Actions
  section with an inspect-then-isolate example), the `controls` capability in `requires:`
  and the host table, a checklist item.
- `10` §1 (the Edge navigation: Providers with MCP tabs; Governance with Filters,
  Guardrails, Limits, Actions; Sessions), §8 (rules that respond on their own), §9 (two
  rows); `15` §2, §7, §8 (isolation as the first containment step; never contain by
  removing a filter); `28` (guardrails that apply response actions; the Guardrails tab of
  Governance); `30` §1, §1a (response-action events, engine `control`, Edge → Sessions
  with its status filter, badges, row menu and session deletion), §5; `49` §2, §5, §10
  (extension 5.2.578 enforces isolations even without a browser filter); `17`, `39` (what
  a user sees when their AI access is isolated, and what to send the administrator);
  `09` §2, `08`, `35` §2, §2.1 (response actions, the new navigation names).
- `34` regenerated: 169 activities, with `ai.control.created|raised|updated|lifted|deleted`,
  `ai.controls.report` and `ai.session.deleted`. `scripts/gen-event-codes.py` now carries
  the notes and the browser-events paragraph that were hand-edited before.
- Skill index: a routing row for stopping AI now.

## 4.8.1 — 2026-10-20

Patch: Netzilo's agent intent rule pair is renamed.

- `10` §8 and `32`: the pair is now **Cruise Control Gate** (inline; was Agent Intent
  Gate) and **Cruise Control Patrol** (background; was Agent Intent Chain). Rule ids are
  unchanged; bind the two as a pair.

## 4.8.0 — 2026-10-20

Rules can now run in the background and share state over a session. Minor version:
substantive new procedures in the rule-authoring reference, and the session announcement
event retired.

- `32`:
  - **Sync and async rules**: `mode: sync | async` and `timeout_ms` on `execute`; what a
    background rule can and cannot do (it never refuses the call it judged; `on_timeout`
    and `on_error` do not apply; bounded queue; streamed windows); older engines run it
    inline.
  - **Session State**: the `session_*` builtins, scope and lifetime per host, the
    256 KiB quota and the 32 KiB that survives a browser extension restart, writes that
    need a session, session verdicts (what `match` compares, how a later event is refused)
    and holds (set them from an inline rule); session state compared with the rule store.
  - **Script shape and cost**: the definitions of a conventional script are built once;
    what makes a script run unsplit; `re` patterns compiled once.
  - New `meta` keys `tool_call_id`, `task` and `instructions` (now also on tool calls
    and tool results the client sees in model traffic; at the gateway on tool calls) and
    `requests` (every user turn); `callid` on intercepted traffic is per HTTP exchange; `meta` iterates in
    sorted order.
  - `system_one()` answers are cached on the host for 60 s; at most 4 calls in flight.
  - A background rule + inline rule pattern, validated on the engine; request path vs
    background best practices (inline budget, model budgets, decide before writing,
    regexes without a usable literal); new checklist items; schema block.
  - Fixtures: `system_one` answers (`when` / `answers`; an unanswered call fails),
    observation `task` / `instructions` / `requests`, `call_id` → `meta["tool_call_id"]`.
- `10` §8 (background rules and session verdicts as an administrator sees them, the
  Agent Intent Gate / Chain pair, engine version), §9 (three new rows), verdict events row;
  `28` §3, §4, §8 (mode and timeout_ms, the background rule's report, judge cost, engine
  version, verdicts cannot be lifted from the dashboard); `49` §7, §11 (rule state in the
  extension).
- `aidr.trajectory` (**Session trajectory available**) is no longer created by current
  servers: `08`, `10`, `28`, `30`, `34`, `35`, `49` updated; sessions are opened from
  Activity → AI Sessions.
- Routing row in the skill index for stateful and background rules.

## 4.7.0 — 2026-10-18

Guardrails judge the files attached to model requests at the AI Gateway. Minor version: a
new reference, `50`, and the file context in the rule language.

- New `50-ai-gateway-file-guardrails.md`: what counts as a file (`llm_attachment`,
  `tool_result`) and what never arrives as one (text a client extracts itself: Claude
  Code's text reads, every Claude Cowork document), how files are named (an untitled
  document takes the name of the file the preceding tool call read), when the gateway reads
  a file (a file rule or a broad rule under the caller's filters), what is read (text,
  DOCX/XLSX/PPTX, PDF; no OCR, no archives) and the fixed limits, the unscannable reasons,
  the `file_attachment` fields and example rules, what users see (`Netzilo Guardrail:
  <file>: <reason>`, redaction in place, PDFs and spreadsheet values refuse instead, the
  conversation continuing with `[removed by Netzilo Guardrail]`), the memory budgets
  (`NZ_AI_BODY_BUDGET_MB` → 503, `NZ_AI_FILE_BUDGET_MB` → fail-open `not_read`), the
  evidence (events, the session's **Files**, `FILE_SENT` / `FILE_RECEIVED` edges, the
  trajectory API), diagnosis and limits.
- `32`: the `file_attachment` category and fields, a **File Attachments** section (actions
  on files, unscannable reasons, script `meta` keys, two rules — type facts and a judged
  "files unrelated to development work" — and file pitfalls).
- `27` §1, §9.4 (new: large requests and memory), §10, §11; `28` §1, §8; `10` §7; `30` §1,
  §1a (file events and the session's files); `14` §3 (files never leave the gateway; the
  event carries their redacted text); `17` and `39` (a refused file, for end users); routing
  row in the skill index.

## 4.6.0 — 2026-10-17

Published applications can carry restrictions enforced inside their pages, in any browser,
with nothing installed. Minor version: a new capability in `44`, and corrections to how
scripts authenticate to a published application.

- Restrictions (`44` §4.2): the **Restrictions** tab (Redact Data, Add Watermark, Restrict
  Clipboard, Restrict Printing, Restrict Downloads, Restrict Uploads, Block URLs, Show Gray
  Border), the `restrictions` JSON object and its limits, pattern rules (JavaScript regular
  expressions, nested quantifiers refused), what counts as a download and an upload, how
  the reverse proxy places its script (end of the head, every signed-in browser including
  extension users, CSP extended by three paths only, unchanged pass-through otherwise),
  how changes reach open sessions without a new sign-in, the coverage log line and its
  reasons, the events (`source: gateway`, *on <url> from <browser>*), and the limits.
- What users see (`44` §5, §12), symptoms (`44` §11.2), log lines (`44` §10.1), limits
  (`44` §13); routing rows in `00`, `17`, `39` and the skill index; `26` §5 separates
  application restrictions from profile domain settings; `34` notes the gateway-sourced
  browser events.
- Corrections: the application receives `X-Netzilo-User-Id` and `X-Netzilo-User-Email`
  (`44` §1). Scripts authenticate with `Authorization: Bearer` or `Proxy-Authorization:
  Bearer`; `X-Netzilo-Bearer` is no longer read and answers `401` (`44` §6, §11.1, §11.2,
  §13). `PUT /api/published-apps/{id}` replaces the application: a field left out is
  cleared (`44` §4). The user's application list never carries restrictions; the access
  answer does, personalised (`44` §4).
- `33` regenerated: `restrictions` on the published-application bodies, and three
  endpoints already in the server's description that `33` lacked
  (`POST /api/ai-gateway/peer`, `POST /api/aidr/browser/usage`,
  `POST /api/aidr/browser/content`).

## 4.5.2 — 2026-10-17

Rules and scripts must cover the operating systems they protect. Patch version: reference
`32` taught rule authoring with macOS/Linux examples only, so a rule written from it loads
on a Windows host and never fires there.

- Detection rule authoring: new section "OS coverage — paths, names and shells differ" —
  paths, program names and command lines arrive in the host's own form (drive letters,
  backslashes, any case, `.exe`, `cmd`/PowerShell/Git Bash), the engine does not translate
  them, and a rule matches them with both separators, `(?i)` and `(\.exe)?`; a worked
  scripted rule; each claimed OS spelling is proven (`32`: workflow steps 10 to 12, the
  pre-ship checklist).

## 4.5.1 — 2026-10-17

AI Edge events are verdicts only, from every source. Patch version: 4.5.0 said that the
browser extension and hosts that record no AI sessions still send `ai.allowed`; no host
sends it any more, and the server drops `ai.allowed` and `semantic.event` from older
clients, gateways and extensions.

- Events: `ai.blocked`, `ai.redacted`, `ai.redirected`, `ai.detected` only; a clean call
  is in its AI session, never an event. `ai.allowed` (148) and `semantic.event` (127) are
  no longer recorded; older rows remain until they age out (`08`, `10` §1, §3, §11, `28`,
  `29`, `30` §1, §6, `34`, `00`).
- The browser extension (5.2.577 and later) records its calls in AI sessions (point
  `browser`); an older extension records none and its `ai.allowed` events are dropped
  (`49` §8, `14` §1, §3).
- AI Agent Activity report: calls come from AI session usage only, per user and per
  setup-key peer (the **Agents** tab); events add violations (`30` §2).
- Privacy: a clean call sends no event on any host (`14` §1, §3).

## 4.5.0 — 2026-10-15

AI sessions are recorded on devices as well as on the AI Gateway, MCP calls are part of
them, and the new Activity → AI Sessions page lists them. Minor version: the skill said
that prompts never leave a device unless a rule fires, that AI Usage and the Agentic
Activity window are gateway traffic only, and that every clean call produces an
`ai.allowed` event; none of that holds for current clients and servers.

**AI sessions recorded on devices and gateways (`10` §1, §2, §3, §7, §11; `14` §1, §3,
§4, §6, §8; `27` §1, §8, §10, §11; `02` §20; `03`; `13`; `16`; `24`; `29`; `32`; `00`;
`SKILL.md`):**

- One session, two observation points: the Netzilo client's TLS inspection records each
  model call and HTTP MCP call into the user's AI session (usage incl. cached and
  reasoning tokens, and the conversation after the guardrails), sent to management every
  15 seconds, once management announces it records them. `point` is `endpoint`,
  `gateway` or `endpoint,gateway`; both hosts use `session://agent/ai/<user>/…` keys
  (older gateway sessions keep `agent-gateway/` and are still shown). A call a device
  sends to the account's AI Gateway is recorded once, by the gateway.
- Verdicts only: a host that records sessions (current client, hooks included, and the
  gateway) sends no `ai.allowed` event for a clean call. `ai.allowed` now comes only from
  the browser extension and from clients or servers older than session recording, so its
  volume drops after an upgrade.
- Setup-key peers own their sessions as the peer (`peer:<dns label>`), with the peer's
  name as the user and its groups. Device cost is 0 (not computed on devices). Not
  recorded on devices yet: Cursor, Gemini CLI and other Connect-streaming traffic, stdio
  MCP servers.
- Data handling rewritten to match: what a device sends, a new data-flow row for the
  client's AI sessions (in memory until sent, every 15 s), session capture has no
  switch, and how to keep an app out of capture (remove it from the filter's Agents).
- Retention: observations of AI sessions (device or gateway) are kept for the raw days,
  as are the sessions' search words (`ai_session_search`); other observations keep 7 days.
- Management log lines for device AI batches (`ai records from peer …`, `ai usage: N
  endpoint record(s) dropped …`, `aidr observations from peer …`).
- Rule authors: Claude Code hooks with a user, SDK runs and the model calls the proxy and
  the gateway see share the user's `ai/…` session; Codex, Gemini and OpenClaw keep their
  framework keys.

**MCP activity and MCP result guardrails (`10` §7, `27` §1, §8, `28`, `32`, `46` §5):**

- Every MCP tool call is recorded on either host with server, tool, status, latency,
  sizes, the MCP client's name and version (from `initialize`), the MCP session id, and
  its arguments and result after the guardrails; one server key names a server from
  either host. Status `redacted` whenever a guardrail rewrote, even if the tool failed; a
  refusal wins over a rewrite.
- An MCP result is judged text by text — content items, embedded resource text, text
  resource blobs, resource links, every `structuredContent` string; not images, audio or
  binary blobs. A rewrite goes back in place and the result keeps its shape; a different
  number of texts back from the guardrails refuses the result. Same on the client and the
  gateway. New diagnosis row: a pattern spanning two items does not match.

**The Agentic Activity window (`30` §1, §3; `28` §4; `35`; `49`; `10` §10):**

- Built from both points' sessions. A team has an **LLM | MCP** switch; the MCP flow is
  Users → MCP Clients → MCP Servers → Tools (band = calls). The MCP session list has Last
  activity, MCP servers, Calls, Latency, Violations (the whole session's blocked +
  redacted + detected) and a **Model + MCP** / **MCP only** badge.
- A session has an **MCP Calls** tab (when it has MCP calls) with Redacted, Blocked and
  Execution chips; a tool row's **Source** tab names Server, Tool, Ran by, MCP client, MCP
  session and **Seen at**. Calls with no model loop are steps of their own; a client that
  never named itself is **Unknown client**.
- The Trajectory shows the agent's host activity (processes started, files read and
  written, connections) on the tool run that caused it, with a Host lane; the behavior
  graph folds file nodes per program.
- New event **171 `aidr.trajectory`** "Session trajectory is available for {agent} on
  {peer}", one per new AI session as its first calls arrive, **View session** opens it.
  Device "Session snapshot" (`aidr.graph`) entries are no longer created; browser tab
  sessions still create them.

**Activity → AI Sessions (`30` §1a, §6; `09` §2; `39`; `12` §4.4, §4.5; `35`; `00`):**

- New page `/ai-sessions` for admins and owners: **LLM** and **MCP** tabs, each with its
  own search, date range (default 14 days, remembered per tab), user filter, page and
  sort; server-side sort on Started, Last activity, Turns/Calls, Usage, Violations; a row
  opens the session in the Agentic Activity window. Search matches word starts of the
  user, agent, client app, MCP client, gateway, models, servers and tools; provider
  names are not searched.
- `GET /api/ai/sessions` documented in full: every filter (`client`, `server`, `tool`,
  `mcp=1`, `llm=1`, `q`), sort keys, `limit` default 100 clamped to 500, the date-range
  rule, and the session fields. Regular users read only their own sessions, through the
  API. Escalation bundles add the user's session list (metadata only).
- Diagnosis rows: device sessions missing, "no allowed events any more", tokens but cost
  $0.00, a peer name as the user, "Unknown client", word-prefix search.

**Reports and privacy corrections (`30` §2, §3, §5, §6; `14`; `16`; `49`; `24`; `08`; `15`):**

- AI Usage, the home **Tokens** tile and the Agentic Activity panel count the usage
  recorded by gateways **and** current clients; the report's Gateway breakdown names the
  device for device records. AI Agent Activity takes calls from usage records plus the
  `ai.allowed` events of non-recording hosts; its **Agents** tab counts events only, so a
  current setup-key peer shows verdicts there, not clean calls.
- The "prompts are not recorded unless a guardrail matches" statements are gone from the
  rollout phases and the data-handling answers; users are told their conversations are
  recorded and readable by administrators.
- Incident procedure: find the session in AI Sessions or from its **Session trajectory
  available** entry instead of a session snapshot.

**Enterprise Browser installers (`48` §1, §13, §14, §16, §17, §18, §19; `10` §6):**

- Windows MSI property **`FORCETENANT`** (exactly `1`) and EXE switch
  **`--netzilo-forcetenant`** lock the browser to its tenant: a signed-out browser goes
  straight to the tenant's sign-in page, a saved custom Workplace URL is cleared, and
  without `TENANT` the lock points at `https://go.netzilo.com`. Not remembered, like
  `TENANT` and `SHORTCUTNAME`; `netzilo.json` now carries `forcetenant`. New §13.5 and
  examples.
- The online `browser_setup.exe` is per-user and runs the installer with no switches (no
  tenant, no lock) (§14.4).
- macOS: the browser ships as a DMG only (arm64 and amd64), bundle id
  `org.netzilo.browser`, notarized; MDM `ditto` script, detection and update feed; no
  install-time tenant or lock (§16.2). Linux: the `.deb` has no public download link
  (§17.2).
- Diagnosis rows for an unlocked browser, a lock without a tenant, and a missing macOS
  `.pkg`; a rollout constraint that only the Windows installers take a tenant or a lock.

**Event catalogue (`34`, `08`, `35`, `SKILL.md`):**

- Regenerated: 162 activities, adding `ai.content`, `ai.usage` (internal carriers of
  recorded calls, not shown as events) and `aidr.trajectory`, with notes on those and on
  `aidr.graph` (shown as **Session snapshot** only for browser tab sessions and older
  device rows).

## 4.4.0 — 2026-10-14

The AI Assistant writes guardrails in the guardrail dialog, rule Replay is rebuilt on
recorded sessions, tags have a standard form, and the sessions of reverse-proxy peers.
Minor version: the guardrail generator and the old snapshot Replay the skill described
are gone.

**Replay and tags (`28` §4.1 and §5, `32` "Tagging", `33`):**

- Replay is rebuilt on recorded sessions: ▶ on a guardrail's row or in the guardrail
  window; up to 3 guardrails over up to 3 sessions in the dashboard; `POST
  /api/aidr/replay` (JSON or event stream) with no count limit but bounded work; each
  session replayed alone in time order; per-guardrail verdicts, matched text, steps
  without recorded content; how an agent keeps runs small.
- Replay has no effects beyond the judge: a script's `http()` and `webhook()` are
  refused, so nothing is called from the server and no notification is sent again.
  `max_steps` above 5,000 counts as 5,000; at most 500 hits per session are reported
  (`more_hits` counts the rest); script output and reason are cut at 4,000 characters;
  periodic rules run on 30-second ticks of session time, a quiet gap at its first and
  last tick only; a run in which no guardrail's rule loads is refused with `422` (event
  stream: `error`); service users can replay saved guardrails too.
- Tags have a standard form: at least one ATT&CK tactic tag from the fixed list (the
  dashboard's Category column shows only these, two then "+N"), lowercase ids in a
  fixed order.

**Writing guardrails with the AI Assistant (`28` §2, §2.1, §5, §6, §7; `10`, `30` §4a,
`09`, `42`, `08`, `14`, `45`, `SKILL.md`):**

- Removed: `GET/POST /api/edge/guardrails/generate` (and the `/api/edge/scanners/generate`
  alias) and the "Generate with AI" panel that streamed YAML from the model approved for
  **Threat Analysis**.
- The dialog's AI panel (✦ toggles it; open by default) is the **AI Assistant**: shown to
  admins when a model is approved for **Assistant**, answering with the Assistant model
  from the composer's picker.
- Guardrail threads: the panel opens on a clean thread, **+** starts another and history
  continues or deletes earlier ones (sessions of kind `guardrail_authoring`: `POST
  /api/support/sessions {"kind":…}`, `GET /api/support/sessions?kind=…`); compacted with
  one record per guardrail; tagged **Guardrail Authoring** in the header assistant's
  history. The dialog is a window that can be dragged, resized and maximised.
- Grids list newest first: Guardrails, Filters, Limits, Providers, MCP servers and
  bundles, Published Applications, Access Control policies, Posture Checks, Profiles and
  Reports open in creation order, latest on top, until a column is sorted.
- Each message carries the editor's content (`editor` on `POST
  /api/support/sessions/{id}/messages`, at most 256 KiB, `422` outside that conversation,
  `403` for a non-admin), for that turn only. The agent writes the whole rule with
  `write_rule` (SSE `rule_delta`, `rule`); the editor is read-only while it answers;
  **Undo** puts back the previous content; the admin saves, and an agent write to
  `/api/edge/guardrails` there is refused. A second turn in the same conversation gets
  `409`; the answer holds the conversation for 90 seconds past its last sign of life, so
  a server restart frees it within about a minute and a half.
- While the assistant answers, the dialog's fields, **Save** and **Replay** are locked
  and **Esc** stops the answer instead of closing the window; an answer that breaks off
  mid-rule puts back the last rule written in full.
- `GET /api/support/sessions/{id}` pages with `limit` and `before` (`has_more`); session
  objects carry `kind` and `model`; `POST /api/support/sessions` takes an optional
  `{"kind"}` and `GET /api/support/sessions` a `kind` filter (`28` §5, `33`).
- **Threat Analysis** now covers only the AI judge of rules (`scan` with a prompt,
  `llm_call()`, prompt scanning); **Assistant** covers the chat panel and the guardrail
  editor. Troubleshooting rows: AI panel missing → no model approved for Assistant; the
  409 busy message.
- On a self-hosted server the panel needs the support worker, like the chat (`42` §1).

**Snapshot Replay removed (`28` §2, §2.1, §4, §6, §7, §8; `32`; `10`, `09`, `00`, `12`,
`13`, `27`, `30`, `31`, `33`, `SKILL.md`, `README.md`):**

- Removed: the old Replay over behaviour-graph snapshots — its request shape of `POST
  /api/aidr/replay` (the endpoint now takes sessions and guardrails, above),
  `has_aidr_graph` on `GET /api/peers`, the old Replay window, and the **Run guardrails**
  dropdown and Replay Results / Output tabs of the behaviour-graph **View** window, which
  keeps the graph, keyword search and Search Results.
- `28` §4 is now **Testing a rule**: lint, report mode on a one-device or one-user filter,
  reproduce, read the **AI detected** event and the host log. Lifecycle, diagnosis rows,
  exemption checks and the proof of an account rule use report mode instead of Replay.
- `32`: the "Replay vs Live Evaluation" reference is gone. `file_read`, `file_write`,
  `file_create`, `file_delete` and `file_rename` have no producer: file activity reaches
  the behaviour graph (`fs_activity()`) but no host evaluates rules in those contexts.
- The same changes are in `aidr-sigma`'s `Agent.md`, which `32` follows.

**Reverse-proxy peers (`44` §1, §10.3; `24` §1, §2; `43` §10):**

- One `vp-<n>-RPROXY` peer per **user**, from any address, system, browser or API client
  (it was one per user, address and system, up to 16). It reports the latest browser's
  address and OS, so location and OS posture are judged on that; an API client does not
  change them, and the frozen "macOS 10.15.7" of Safari or Firefox does not replace the
  version Chrome reported. Older per-address tunnels fold into the most recently used.
- **Sessions:** the peer lists every application, source IP, client and OS its tunnel
  served, first and last seen (kept with the user's identity, at most 50, dropped after
  30 days unseen); live within 15 minutes, with a green dot on the peer's page, **N
  sessions** under Last seen in the Peers list (which drops its Security Score column;
  the score stays on each peer's page) and a hover list on the name; `sessions`
  on the peer in the API.

## 4.3.0 — 2026-10-14

LLM and System One judge rules, exact AI Gateway sessions for custom agents, and what a
blocked agent and an investigator now see. Minor version: new rule capabilities and
procedures; several statements about scripts and sessions were no longer true.

**Judge rules (`32`, `30` §4a, `10`, `28`, `SKILL.md`):**

- New builtin `system_one(state, questions, model="")`: typed questions to the account's
  System One (TypeSafe) provider; returns `{answers, model, error}` and never raises for a
  service failure (`32`, builtins table).
- `llm_call(..., model="")`: a rule may name the judge model (`model-id`,
  `provider-name/model-id`, `provider-id/model-id`) — any model an enabled text provider
  lists, approved for Threat Analysis or not; an unusable model is an `error`, never a
  fallback. Results carry `model` (`32`; `30` §4a).
- New `json` module in scripts (`json.encode`, `json.decode`, `json.indent`).
- Two-tier judging pattern: System One first, `llm_call` only when it is unsure (`32`).
- Replay runs `scan_prompt`, `llm_call` and `system_one` as real, paid calls, `model=`
  honoured (`32`, Replay).
- API: `POST /api/ai/systemone`; `model` on `POST /api/ai/scanprompt` (`33`).
- Starlark traps that break judge scripts: reassigning `result` at top level, adjacent
  string literals, `%.2f`; a guardrail is saved without checking its script, and a parse
  error shows only at run time (`32`, `28` §8, `13` §4).

**Rules at the AI Gateway (`27` §1, §8, `32`):**

- A rule on a requested tool call sees the agent's name (`agent_name`, which was empty
  for gateway tool calls) and the conversation's first prompt and system prompt
  (`meta["task"]`, `meta["instructions"]`, 8 KB each).
- A scripted rule's block tells the caller the script's `reason` (it said `rule <id>`).
- The Trajectory shows a tool call refused before the agent got it as its own row, with
  the rule and its reason (`27` §8.1, `30` §3).

**AI Gateway runs as a service (`27` §3, `00`, `12`, `13`, `16`, `43`):**

- `sudo netzilo-aigw up <run flags>` installs the gateway as a service (systemd, launchd,
  Windows service), starts it and waits until it is connected; `status` (exit 0/1/3/4),
  `down`, `uninstall`. Settings are saved root-only in `netzilo-aigw.json`; `up --<flag>`
  changes one, a bare `up` restarts. The install script takes the `up` flags (`sh -s --`)
  for one step and restarts a configured gateway on upgrade. The earlier
  `/etc/netzilo-aigw/aigw.env` unit (written, never enabled) is replaced on the next `up`
  and keeps its peer. Before this, a gateway started with `run` stopped with the SSH session.

**Sessions for custom agents (`27` §1, `10`):**

- Without a session ID, calls that share an agent, system prompt and first message are
  one conversation, and a call with nothing answered yet starts a new session: two runs
  of the same task are two sessions (they were merged, however far apart).
- Exact sessions: the agent sends its own ID per task in `x-bf-session-id`. The SDK does
  not set one for the process.

## 4.2.0 — 2026-10-13

The Agentic Activity window, captured conversations through the AI Gateway, and the AI
data retention job. Minor version: new procedures; several earlier statements about what
the AI Gateway sends and how long AI data is kept were no longer true.

**What the AI Gateway sends (`27`, `14`, `13`):**

- The gateway now sends each model call's **captured conversation** — prompts, context,
  thinking, answers, tool calls and results, after the guardrails — to management, apart
  from usage (`27` §8.1). The privacy answers that said prompts and answers never reach the
  management server are replaced (`14` §1, §3, §6, §8).
- Management refuses usage and conversations (403) from a service token without the Admin
  role (`27` §2, §10; `13`).
- Sessions: Claude Code's session header, response-id chaining and the 30-minute run; the
  agent is the name a Netzilo SDK agent carries in its User-Agent (`NetziloAgent/<name>`),
  else the client (`27` §1).
- Content log lines and **Content not captured for this call** (`13`, `27` §10).

**Agentic Activity (`30` §3, `08`, `10`, `09`, `00`):**

- Periods are **Last 24 Hours / Last 7 Days / Last 30 Days**.
- **Refresh** builds the snapshot and the window's views now (one build per account at a
  time, a build younger than 30 s is kept).
- The **Agentic Activity window**: Teams (token shading, search), a team's users → agents →
  models flow, sessions, a session's trajectory (Kill chain lane) and behavior graph.
- API: `GET /api/ai/activity`, `POST /api/ai/activity/refresh`, `GET /api/ai/sessions`,
  `…/session`, `…/trajectory`, `…/message`, and `POST /api/ai-gateway/content` (`09` §2).

**AI data retention (`02` §20, `01`, `03`, `14`):**

- Management deletes no AI data on a schedule; the **`ai-retention`** container does,
  every six hours: raw records, sessions and conversations 90 days (at least 31), hourly
  totals 400 days (they were kept for ever), other observations 7 days. Set with
  `NETZILO_AI_RAW_DAYS`, `NETZILO_AI_ROLLUP_DAYS`, `NETZILO_AI_OBSERVATION_DAYS` when the job
  is created; edit the compose file afterwards. `NZ_AI_USAGE_RETENTION_DAYS` no longer
  applies.
- `--upgrade` and `update management` add the job; marketplace servers upgraded by hand do
  not (`02` §20). Container inventory now eleven (`02` §2).

**SDK (`10` §5):** `agent_name` is required in every language.

## 4.1.1 — 2026-10-12

Corrections from a check of every runbook against the product code and the rewritten
public documentation. Patch version: nothing added or moved; several statements an agent
would have acted on were wrong.

**Filters and the AI Gateway:**

- Guardrails are **optional** on every filter (`29`, `10`, `16`, `49`); the "guardrails
  required" error quoted before does not exist. A **gateway** filter must grant at least
  one model; the "MCP only, no models" pattern is replaced.
- The AI Gateway governs chat completions **and** the Responses API, which also serves
  `/anthropic/v1/messages`; streamed answers are held back and can be **redacted**, not
  only blocked (`27`, `28`, `10`, `32`, `45`, `00`).
- Gateway refusals for model grants and guardrails answer **400** `type: netzilo_policy`
  (403 on gateways before October 2026) (`27`, `07`, `12`, `13`, `32`).

**Data handling:**

- Secrets in the management database are not encrypted at rest: Edge and Integrations
  provider keys, MCP credentials, integration secrets, setup keys and activity events;
  access tokens are stored as hashes. `DataStoreEncryptionKey` encrypts nothing
  (`14`, `02`, `00`).

**Dashboard names and screens:**

- Settings is a top-level menu; Applications is under **Network**; the Add Application
  dialog has a Posture Checks step; the peer panel is **Behavior Sessions**, and peer
  security indicators include Netzilo Extension; Integrations → Artificial Intelligence
  shows provider cards; there is no EDR or identity-provider-sync integration
  (`35`, `44`, `02`, `24`, `08`, `21`, `30`).
- Profile domain settings: **Prevent LLM Prompt Injections** and **Make Session Cookies
  Temporary** are gone from both dialogs, and **Verify Workspace Integrity** from the
  Enterprise Browser's (the Workspace component keeps its own); an exception's
  **Expires in** is stored in seconds, and older dashboards saved hours as minutes (`26`).
- AI Agent Activity reports name what refused a call: Guardrail, Limit, or Model or MCP
  grant (`30`). Updated labels: **Name of the Policy**, **Add DNS Server**,
  **Edit Profile**; agent pages show no password or MFA (`20`, `23`, `25`, `26`).
- Workplace: admins open it from the company logo; onboarding steps per platform; System
  Errors behind **Display Status** (`47`, `17`).

**Server and installer:**

- The admin password change at first login is not forced by default; before DNS resolves
  the installer stops at **Continue anyway?** (answer N and run it again), or, once past
  that, the proxy retries the certificate on its own (`19`, `18`). The offline image set
  must include the AI Assistant worker image (`01`, `42`). Plans & Billing is hidden on
  every installed server (managed mode) (`08`, `25`, `31`, `35`).
- `34` marks `rule.*` and `group.issuer.update` as history only; client samples show 5.x
  (`06`, `12`). `00` points agents at the documentation index `llms.txt`.

## 4.1.0 — 2026-10-12

The browser extension became a full AI enforcement point, and Claude Desktop can sign in
to the AI Gateway with the organization account. Minor version: one runbook added, the
others corrected and extended; nothing moved.

**New runbook:**

- `49-browser-extension-aidr.md` — the browser extension as an AI enforcement point: the
  same engine as the client and the gateway, what it governs (ChatGPT signed in or not,
  claude.ai, Gemini, Perplexity, API calls made from pages, MCP in the page, the tab's
  network log), endpoint filters with the **Browser** operating system, sign-in and the
  stand-down rule beside the desktop client, the `fail_mode` managed policy, what users see
  (redaction tokens, "Netzilo Guardrail" refusals, governed history reloads, the delay on
  streamed answers), Chrome, Edge, Firefox, Safari and the Enterprise Browser, browser
  sessions and sources in the behaviour graph, "Session snapshot" entries, upload limits,
  diagnosis.

**Extended:**

- `27-ai-gateway.md`, `46-ai-gateway-mcp-servers-and-bundles.md`,
  `47-agentic-access-workplace.md`, `44-published-applications.md` — the gateway (and the
  reverse proxy for a published gateway) serves the OAuth sign-in metadata and endpoints
  on its own address; two sign-in flows: MCP connectors (authorization code) and Claude
  Desktop "Sign in with your organization" (device authorization: the code, the approval
  page, the `<app> (MCP)` token under Profile Settings → Access Tokens, refresh); the
  endpoint for Claude Desktop is `<gateway>/anthropic`; every Claude error string with its
  cause; what the Workplace address must route for a self-hosted reverse proxy.
- `28-edge-guardrails.md`, `32-detection-rule-authoring.md` — tested PII redaction
  templates (SSN, card) for prompts and answers, and the patterns that silently miss test
  data (9xx and 000 prefixes, non-ASCII hyphens) or fail to compile (RE2).
- `10-ai-security-aidr.md`, `29-edge-filters.md`, `14-data-handling-and-privacy.md`,
  `30-activity-reports-and-integrations.md`, `35-plain-language.md` — the extension's
  current behaviour (the older facts about HTTP 403 blocks, the `scanprompt` setting,
  Agents matching by browser name and "client mode" are gone), browser filters, what the
  extension collects, browser events and "Session snapshot" entries in Activity, terms.
- `17-end-user-guide.md`, `39-end-user-self-service.md` — what an employee sees when a
  policy applies in ChatGPT, Claude or Gemini; signing Claude Desktop in with the
  organization and the approval page; the self-service rows for both.
- `00-operator-playbook.md` — canonical facts and known gaps for the gateway sign-in.
- `33-api-request-schemas.md` regenerated: `POST /api/aidr/browser/observations` is in.
  `34-event-catalogue.md` regenerated (no new activities).

## 4.0.0 — 2026-10-10

AI governance gained a second enforcement point, the **Netzilo AI Gateway**, and the
Edge objects were rebuilt around it. Two runbooks were retired and replaced, five were
added, and every runbook that mentioned the old objects was corrected. Major version:
files were renamed and removed.

**Retired — do not follow older copies:**

- `27-edge-tools-and-mcp.md` and `28-edge-scanners.md` are gone. **Edge Tools**,
  discovered tools, the global catalogue, **premium/global scanners**, filter profiles
  and posture on filters no longer exist; `tool.*` and `scanner.*` activity codes are
  gone (old clients' `tool.*` events show as unknown activity).
- The client no longer runs a local MCP gateway: port `41338`, `--mcp-gateway-port`,
  `MCPGatewayPort` and the `mcp.db` file belong to clients before this release. The
  client's loopback ports are `41336`, `41337` and `41339`.
- The process-keyed rule API — `proc_instance()`, `proc_lineage()`, `query_events()`,
  the `netzilo` dict, `meta["caller_pid"]`, `process://` nodes, `EXECUTE_PROCESS`,
  `graph(type="Process")` — was removed from the engine. Scripts that use it fail and
  take their `on_error` verdict.
- `/api/peers/{id}/aidr-snapshot*` answer 404; the behaviour graph is read through
  `/api/aidr/*`.

**New runbooks:**

- `27-ai-gateway.md` — the AI Gateway (`netzilo-aigw`): requirements, install on Linux,
  macOS, Windows and containers, every flag, plain HTTP vs TLS, exposure through the
  tunnel, publicly or as a published application, authentication (`Authorization:
  Bearer` only) and every refusal (401/402/403/405/429), what it pulls from management,
  usage telemetry, logs, token rotation, troubleshooting.
- `48-installer-command-lines.md` — every installer and parameter, read from the
  installer sources: the Windows client's four files (MSI `NONADMIN`/`CONFIGFILE`, offline
  EXE `/S` and its fragile `NONADMIN=`/`CONFIGFILE=` parsing, the pack's `-q -s -na
  --config-file=`, the online EXE that always exits 0), tenant-named installers, the
  `deploy-user` file format, Intune/SCCM/GPO/Jamf detection rules and return codes,
  upgrade and uninstall, the Enterprise Browser MSI (`TENANT`, `SHORTCUTNAME`, not
  remembered) and EXE (`--system-level`, `--netzilo-tenant=`, `--netzilo-update=`,
  `--shortcut-name=`), macOS and Linux, and the known installer limitations.
- `28-edge-guardrails.md` — Edge → Guardrails (the former scanners): fields, contexts,
  AI generation, Replay through `/api/aidr/replay`, lifecycle, diagnosis.
- `45-ai-gateway-providers-and-limits.md` — Edge → Providers and Edge → Limits.
- `46-ai-gateway-mcp-servers-and-bundles.md` — Edge → MCP: servers (HTTP, SSE, stdio),
  every authentication type incl. shared and per-user OAuth, bundles, users' sign-ins
  and statuses, OAuth 2.1 for MCP clients such as Claude Desktop.
- `47-agentic-access-workplace.md` — Workplace → Agentic Access: what users see, the
  Connect dialogs and snippets (Anthropic clients use `<gateway>/anthropic` with the
  token as a Bearer auth token), the 90-day `mcp`-scoped token, and "my agent cannot use
  the gateway".

**Rewritten:**

- `10-ai-security-aidr.md` — two enforcement points, a rollout for each, SDK 5.0.0
  (breaking: `mcp_gateway_port` removed), old-client behaviour.
- `29-edge-filters.md` — endpoint filters (groups, OS, agents, guardrails) and gateway
  filters (models by provider id, limits, MCP servers and bundles, gateways, guardrails);
  guardrails are required on both; effective filters per device and per user.
- `32-detection-rule-authoring.md` — the session-keyed engine: sessions and the
  observation log (`session()`, `lineage()`, `children()`, `sessions()`, `programs()`,
  `events()`, `fs_activity(session, …)`, the `subject` dict), `requires:` capabilities
  and which host loads which rule, the AI Gateway as a rule host, kill chains rooted at
  sessions, merged-edge timestamps, evaluation order at the gateway, replay over stored
  observations, fixtures, and a migration table from the process-keyed API. Every
  example rule was run through the engine (attack and benign cases).
- `33-api-request-schemas.md` regenerated from the corrected OpenAPI description: the
  `/api/aidr/*` endpoints are in, the removed `/api/peers/{id}/aidr-snapshot*` are out.
  `34-event-catalogue.md` regenerated (159 activities).

**Installer corrections (`05`, `40`, `10`, `26`):** `nz_installer_64.exe -s` / `-s -na`
were wrong — that file takes `/S` and `NONADMIN=1`, and `-s`/`-na` belong to the pack; a
refused UAC prompt fails the install instead of falling back to non-admin; the install
appends to `Path`; tenant-named installers and `CONFIGFILE` with `apiurl` replace the
device's identity on upgrade; installer dialogs are logged only in the encrypted engine
log and a failed install deletes `%ProgramData%\Netzilo`; Intune needs a Win32 app in
System context and a file/registry detection rule; the browser's `TENANT` is also its
update host.

**Corrected across the set:** `00`, `05`, `06`, `07`, `08`, `09`, `11`, `12`, `13`,
`14`, `15`, `16`, `17`, `21`, `22`, `23`, `24`, `25`, `30`, `31`, `35`, `39`, `40`,
`42`, `43`, `44` — guardrail terminology, the Edge pages (Providers, MCP, Guardrails,
Limits, Filters), Applications under Network, the single DNS page with Servers and
Settings tabs, the new events (`ai.*`, `guardrail.*`, `gateway_*`, `mcp.*`,
`gateway.credential_refused`, `published_app.*`), the AI Agent Activity and AI Usage
reports, the dashboard home (Agentic Activity), posture on published applications and
the old-client behaviour for gateway and extension checks, the client's new log lines
and the AI Gateway's, data handling for gateway traffic and usage telemetry, incident
response for gateway access, plans (no premium rules), and the published application's
`forward_credential` and app-change watcher. `SKILL.md` routes every new surface.

## 3.0.0 — 2026-10-05

The repository is a Claude Code plugin and its own marketplace. Nothing in the runbooks
changed; the major version marks the move of the files.

- **New layout.** The skill moved from `netzilo-admin/` at the repository root to
  `skills/netzilo-admin/`, the location Claude Code plugins scan. `.claude-plugin/plugin.json`
  (plugin `netzilo`) and `.claude-plugin/marketplace.json` (marketplace `netzilo`, one
  plugin with `"source": "./"`) were added. Install: `/plugin marketplace add
  netzilo/skills`, then `/plugin install netzilo@netzilo`; the skill answers to
  `/netzilo:netzilo-admin` and updates with `/plugin update netzilo`.
- **Every address that named the old path moved with it:** the `VERSION` and
  `CHANGELOG.md` URLs in `SKILL.md`, `VERSION`, `manifest.json` and the READMEs now read
  `…/main/skills/netzilo-admin/…`. An installed 2.x copy still checks the old URL, gets
  a 404, and must say so rather than claim it is current; update it once by hand.
- **Maintainer scripts** read the new path; `check-skills.py` also verifies that
  `plugin.json` and `marketplace.json` carry this version and the plugin name.
- **The self-hosted AI Assistant's worker** finds skills in both layouts (`*/SKILL.md`
  and `skills/*/SKILL.md`) from its next image; an older worker keeps the copy it has and
  logs a sync warning until it is rebuilt.

## 2.18.0 — 2026-10-05

The on-prem one-liner can upgrade a server instead of wiping it, and update or
(re)install one component at a time.

- **New `02-server-operations.md` §4.10 — upgrading with the one-liner.** Newer releases
  of the one-liner's wrapper detect an existing installation in `/opt/netzilo` and
  upgrade it in place: a full backup and database dump first, which stops the upgrade if
  it fails; only the configuration newer releases add and the server lacks (the AI
  Assistant's worker with its `SupportConfig` and shared token, the package mirror
  setting, the identity provider's pool settings, the identity provider starting with
  `start-from-setup` so it migrates its schema); the Netzilo images pulled and recreated
  one at a time, identity provider first, with a readiness check after each and the
  rollback printed if one does not come back. `--upgrade` makes it explicit, `--yes`
  skips the confirmation, `--reinstall` is the only way left to erase a server and asks
  for `ERASE`. On an HTTPS server it also adds the clientless-access gateway, the same
  service a fresh install renders: with a provided certificate it mounts Caddy's
  certificate folder; with Let's Encrypt it moves Caddy's data into the named volume
  `netzilo_caddy_data`, seeded from the running container so no new certificate is
  requested, and recreates Caddy once. Gateway and reverse-proxy images are upgraded where
  they run. It refuses AWS and Azure image servers and does not add published
  applications. `43-clientless-access-gateway.md` §6 now points one-liner servers there
  and keeps the manual procedure for the rest.
- **One component at a time: `update <component>` and `install <component>`** (§4.10),
  for `zitadel`, `management`, `dashboard`, `signal`, `support-worker`, `gateway` and
  `reverse-proxy`; `update all` is the full upgrade. `update` moves one component to the
  latest image after a backup (with a database dump for the two that migrate it) and
  waits for its readiness check. `install` adds a component the server lacks, or writes
  the definition a fresh install renders over a broken one, keeping its volume, token and
  settings. `install reverse-proxy` adds published applications: it asks for the
  applications domain, refuses the server's own domain and `netzilo.network`, checks the
  wildcard DNS, reuses the server's certificate when it covers the wildcard, asks for a
  second certificate and key when it does not and checks them (wildcard name, key match,
  expiry), validates the new Caddyfile in a throwaway Caddy before the running one
  reloads, and ends with the dashboard steps. `42-ai-assistant-self-hosted.md` §6.1,
  `43-clientless-access-gateway.md` §6 and §12.1, `44-published-applications.md` §8.3,
  `01-server-install.md` §0 and §1.4, `18-server-install-gated.md`,
  `19-server-install-handout.md` and `02` §4.2 point one-liner servers at these commands
  and keep the in-place procedures for AWS and Azure images and for a published script
  without them.
- **The command's backup, and restoring from it: `02` §4.10.1–4.10.2.** What every
  command writes to `/opt/netzilo/backups/<command>-<time>/` (configuration, keys,
  certificates, image digests, a verified `pg_dumpall` for the commands that can migrate
  the schema, Caddy's data when the gateway was added) and what it leaves alone (the
  volumes); that it rolls back one command and does not replace the §6 backup; the three
  restore cases (configuration and images; management that cannot read the schema, dump
  and old image together; the identity provider, left alone once it started), with a
  fail-stop restore of the `pg_dumpall` that keeps the replaced databases under a
  `prerestore_` name. §4.7, §4.8, §6.1 and §7.1 point at it, as do
  `03-server-troubleshooting.md` §8 and the rollbacks of `42` §6.1, `43` §6.5 and `44`
  §8.3 for a component the command added; the handout tells the customer what to do with
  the folder. The restore was run against a real Postgres 16: rows and schema back to the
  dump, the kept copy intact, the identity provider's role and ownership kept. One
  correction from that run, in §4.10.2 and the older §7.1: the `prerestore_` suffix is
  now digits only, because Postgres lowercases an unquoted name and the printed suffix
  with `T`/`Z` did not match the database it named.
- **Check before every re-run.** Older wrappers still wipe the server, and the URL is
  the same, so §4.10 opens with a check of the published script for the upgrade mode and
  for the component commands, and every passage that said re-running wipes the server
  now says it does so unless that check passes: `01-server-install.md` §0 and §1.4, `02`
  §4.9, §10 and the closing summary, `00-operator-playbook.md`,
  `42-ai-assistant-self-hosted.md` §6.1, `43-clientless-access-gateway.md` §6 and
  `44-published-applications.md` §8.3.
- **Correction, `44-published-applications.md` §8.3 and §11.1.** The gate that asked
  `https://nz-check.<apps domain>/` for a `404` cannot pass on a Let's Encrypt server: an
  unpublished name never gets a certificate there (§8.2), so the handshake fails by
  design. §8.3 now proves Caddy → reverse proxy with the `/tls-ask` request Caddy itself
  makes, keeps the `404` request for provided-certificate servers, validates the Caddyfile
  before Caddy restarts, and names the first published application as the end-to-end
  proof; §11.1 says the same about its third request.

## 2.17.0 — 2026-10-01

Posture checks at a published application's door, the access events, and the rule to
validate rather than assume.

- **`SKILL.md` rule 1 is now "Validate, don't assume":** every statement about the
  customer's deployment rests on evidence obtained in the session or on these references;
  verified, inferred and unknown are kept apart in the answer; a matching symptom is a
  lead, not a finding; what cannot be validated is said so, with the call or log that
  would; a change is "done" only after the result is read back. Rule 10 and *Closing a
  task* point back to it.
- **`44` §4.1 (new):** posture checks on a published application are enforced at the
  door at every sign-in and 10-minute re-check — what the Workplace page collects (OS,
  browser and address from the request; the extension's answer, verified against a live
  gateway session when it has one; the Enterprise Browser from its own User-Agent; the
  device's posture from the Netzilo client on it over its local socket, a Workspace
  included, registered as a peer or not), what fails without a client, reported-not-
  attested by design, frozen for the session, the Netzilo Gateway item never passes,
  All / Any, the extension remediation, the three access events with their meta
  (`published_app.access_allowed`, `.access_denied`, `.access_not_admitted`: the device's
  address, OS, browser, check and reason), the 5-minute de-duplication, and
  `POST /api/users/current/published-apps/access` to reproduce a decision. §1, §5 (the
  posture *Access Denied* and *Additional Protection Required* dialogs — the dialog no
  longer blocks a sign-in on the extension unless the application requires it), §10.1
  (the refused/signed-in/no-longer-authorized log lines and management's `door evidence`
  debug line), §11.2, §12 and §13 follow.
- **`21` Netzilo Extension item** (Advanced Endpoint Settings, `netzilo_extension_check`,
  peer signal `is_netzilo_extension`): desktop clients and the Enterprise Browser always
  report it, phones never, gateway browser sessions do, reverse-proxy sessions do not.
  §5 reasons: the Workspace and Enterprise Browser strings are now *Peer is not using
  Netzilo Enterprise Workspace* / *… Netzilo Enterprise Browser* (older servers say
  *a Netzilo container* / *a Netzilo browser*); the same strings appear in
  `published_app.access_denied` and in the sign-in dialog.
- **`24` §2:** Netzilo Extension +15 on Windows, Linux and macOS (a constant for desktop
  clients, not a measure).
- **`34` regenerated:** the three access events; *Application access denied by posture*
  moved to *Policy Violation*. **`33` regenerated:** `endpoint` and `revalidation` on the
  access request.
- **`43` §3.4, `17` §3, `39` §3:** pointers to the door and the user-side steps for a
  posture refusal.

## 2.16.0 — 2026-09-29

Published applications and the Netzilo reverse proxy.

- **New reference `44-published-applications.md`:** a private web application published
  at an address of its own (`crm.apps.example.com`, `*.netzilo.app` on Cloud), opened in
  any browser with nothing installed, after signing in at the Workplace; every request
  through the user's own tunnel (`vp-<n>-RPROXY`, one peer per user, public address and
  operating system, kept across restarts, reporting every browser it served and the
  Netzilo Gateway posture item; at most 16 per user). The Workplace's Logout ends the
  application sessions in that browser. Addresses and application domains are unique
  across tenants, decided when saved. Turning it on (Settings → Permissions: the switch, application
  domains with a wildcard-DNS check), publishing (Edge → Applications: address with the
  domain picker and availability check, target, groups, Host header), what users see
  (Workplace tiles, the sign-in dialog, *Access Denied* / *Access Failed*),
  non-interactive access (`X-Netzilo-Bearer`), where the reverse proxy runs (Cloud,
  compose behind Caddy, Kubernetes), a new self-hosted install with an application domain
  (one-liner `NETZILO_APPS_DOMAIN`, CloudFormation `NetziloAppsDomain`, Azure *Published
  applications domain*) and adding it to an existing server, certificates per TLS mode
  (Caddy on-demand per name on Let's Encrypt), the configuration reference, logs with
  the request id, peers and posture, a symptom table, and the regular-user seat.
- **`43` §11.3a, `41` §13, `39` §3, `17` §3, `11` §6:** the browser-side cache reset for
  one browser that insists on `https://` for an internal plain-HTTP name (works by IP or
  in another browser; the guest or client log shows only `:443 … connection was
  refused`): four conditions, the per-browser steps (Firefox *Forget About This Site*,
  Chrome/Edge `net-internals/#hsts` plus cached files, Safari website data), the "yes"
  before it, and the cause to remove afterwards (a public record for the internal domain,
  a reverse proxy that sent HSTS on its 404 before this release).
- **`43`:** the reverse proxy is a second container, not the gateway; §10.3 and §13 tell
  `vp-<n>-RPROXY` peers from `vp-<n>-PROXY` sessions.
- **`21` Operating System check:** an operating system the check does not list is
  blocked, including one it cannot recognise (a reverse-proxy peer before any client);
  a peer serving several clients passes only when every client does. A check listing no
  OS is skipped.
- **`24`, `25`, `39`, `17`, `00`, `01`, `02`:** the reverse-proxy peer, the two
  Permissions settings, the regular user's list and symptoms, the employee page, and the
  eleventh container (`reverse-proxy`, `netzilo_reverse_proxy` volume, logs).
- **`33`, `34`:** regenerated; the published-applications endpoints and the three
  *Application published / updated / unpublished* activities.

## 2.15.0 — 2026-09-27

Private access status for browser users.

- **Workplace:** on a computer without the Netzilo client, when the user's routing is on,
  the Devices tab is replaced by a **Private access · Online / Suspended** status with the
  session's gateway, name, browser and connection time on hover; polled every 30 seconds
  while the page is visible, never in a background tab. `43` §3.5, two new rows in §11.3.
- **API:** `GET /api/users/{userId}/gateway-sessions`: a user's gateway sessions with live
  `connected`, browser, OS and `matches_request`; own sessions for a user, any user of the
  account for an administrator. `43` §10.3, `39` §1.

## 2.14.0 — 2026-09-27

The Netzilo Gateway posture check, and what a browser session looks like in Peers.

- **New posture item: Netzilo Gateway** (Endpoint → Posture Checks → Advanced Endpoint
  Settings; API `netzilo_gateway_check`). It passes only for a gateway's browser session and
  fails on every device with the client: the way to write a policy for browser users only.
  `43` §3.4 gives the rules: keep it alone in its check, attach it to network policies only
  (a profile's domain settings, a workspace or an MCP filter is evaluated by the device's
  client, which then blocks itself), and read it as segmentation, not attestation. `20` §5
  adds the "policy for browser users only" pattern; `21` the card, caveats, API field and two
  reasons; `26`, `16` and `00` point to it.
- **OS version checks on browser sessions** are approximate: the session's version comes
  from the User-Agent (macOS frozen at 10.15.7, Windows 11 reported as 10.0), while the
  routing uses the version the extension reads from the browser, so the PAC and the session
  can disagree. `43` §3.4 and §11.3, `21`, `00`.
- **Security score:** the weights of every signal per OS family are now documented (`24`
  §2), including the new **Netzilo Gateway** indicator (+50); a session scores 50 (C) on a
  desktop OS and 100 on a mobile one. `08` and `24` list the tenth indicator.
- **Peers:** a session's peer page shows a **Browser** row (Chrome, Edge, Opera, Firefox,
  Safari, with the version; Chromium reports only the major one); the API adds `browser`,
  `browser_version` and `meta.netzilo_meta.is_netzilo_gateway` (`43` §10.3, `24`).
- **Device tools do not work on a gateway session**: every tool returns `unsupported`
  (`36` §8, `43` §10.3). `37` adds the `netzilo_gateway` field of the posture diagnostic.
- **A desktop client started after a standalone login takes over within about a minute**
  with the current extension; the popup's refresh is no longer needed (`43` §1).
- **Access tokens for other users:** admins and owners may now create, list and delete a
  **regular user's** tokens (Team → Users → the user), besides their own and Agents'; never
  another admin's or owner's. The create dialog warns that the token acts as that person
  (`25`).
- **Expected "Peer access blocked" events** for browser sessions in the source groups of
  endpoint-gated policies, with the reason *Endpoint checks cannot be satisfied by a
  browser session* (`43` §3.4, `13` §5.7, `21`).

## 2.13.0 — 2026-09-27

Clientless access and the Netzilo gateway.

- **New `references/43-clientless-access-gateway.md`.** How a browser with only the Netzilo
  extension reaches internal resources: the routing management computes per user, the PAC
  the extension installs, the gateway's authentication and its per-user, per-browser
  sessions (`vp-<n>-PROXY` ephemeral peers). Requirements: Chromium-based browsers and
  Firefox 128 or later with extension 5.0.455 or later, Firefox allowed in private windows,
  Safari not supported, a certificate browsers trust, and a check that tells whether a
  management server supports it (`/api/users/current/routing` answers `401`, not `404`).
  Turning it on through Settings → Permissions and the profile's Proxy tab (Disabled,
  Automatic, Custom PAC with Generate, corporate proxies), and what posture checks mean for
  browser sessions.
- **Where the gateway runs:** bundled with a compose server (what the installer writes for
  Let's Encrypt, provided and self-signed certificates; none on plain-HTTP installs); on any
  other host against the server's public URL or Netzilo Cloud, with the account binding a
  multi-tenant server requires; on Kubernetes, as a container contract. Shared and node
  mode, and why a remote gateway behind a self-hosted server's Caddy needs
  `trusted_proxies` for browser addresses to be recorded.
- **§6 adds the gateway to a server installed without it, in place**, never by
  re-running the installer: backs up the compose file; on Let's Encrypt servers moves
  Caddy's certificates into a named volume seeded from the running container, so no new
  certificate is requested; on provided-certificate servers mounts the same folder; inserts
  the service, validates, starts it; gates, the marketplace firewall rule for 8443, and a
  rollback. Tested on both certificate modes.
- Every gateway option and environment variable; logs and every line that matters; the
  health endpoints and how to reach them on a distroless image; sessions in Peers;
  upgrades; service-token rotation. Troubleshooting: a curl test of the whole path and of
  the routing management computes, every reason the extension shows under "unavailable",
  a symptom table with HTTP answers and log lines, and debugging the extension itself.
- **Introducing it to existing installations**, by delivery path, with a pilot-first
  rollout.
- The server now runs ten containers. `00`, `01`, `02`, `03`, `13`, `18` and `19` list the
  `gateway` container, port `8443/tcp`, the gates and the logs. `02` §3 corrects where
  Caddy keeps its certificates: in the named volume `netzilo_caddy_data` on current
  installs, and inside the container itself, lost on any recreation, on older ones. `02`
  §8 says what the gateway needs when a certificate is rotated or the TLS mode changes.
- `05`, `16`, `17`, `21`, `24`, `25`, `26` and `39` cover clientless access where their
  pages and users meet it. `33` and `34` regenerated: the routing, PAC and PAC-preview
  endpoints, the account's clientless settings, and three new activities (140 in all).

## 2.12.0 — 2026-09-25

The AI Assistant on a self-hosted server, in one place.

- **New `references/42-ai-assistant-self-hosted.md`.** How Management, the support worker
  and the AI provider fit together and how a turn flows; the prerequisites and the outbound
  destinations, required and optional; every `SupportConfig` field in `management.json` with
  the `NB_SUPPORT_*` environment overrides; every worker environment variable (the token,
  the tracing refusal, turn limits and timeouts, reasoning, long conversations); where the
  agent's runbooks come from (baked into the image, synced from `netzilo/skills`), how to
  pin them, how to see which copy is serving through `/healthz`, and air-gapped servers;
  compose installs, including proxies and TLS-inspecting proxies; Kubernetes and other
  orchestrators, with the container contract and minimal manifests; turning it on for
  administrators, regular users and Level 3; operating it (state, logs, restart order,
  rotating the shared token); the security posture; and a troubleshooting table built from
  the messages the chat and the logs actually print.
- **§6.1 adds the worker to a server installed without it, in place.** A compose install
  from an engine published before the worker has eight containers and no `SupportConfig`;
  until now the only documented route was backup, reinstall and restore. The new procedure
  backs up both files, inserts the `support-worker` service (copying Management's
  `extra_hosts` when the install pinned the domain), adds the `SupportConfig` block to
  `management.json` in place so the bind mount keeps working, validates the compose file,
  starts the worker and restarts Management. It refuses to run twice, has two gates (the
  worker healthy, then a probe from the worker to Management with the shared token
  answering 200), and a rollback. `01-server-install.md` §0, §3.3 no longer say a
  reinstall is required.
- `SUPPORT_SKILLS_REFRESH_MINUTES=0` now means no GitHub request at all, including at
  start, on current worker images; the reference documents that behaviour.
- `01-server-install.md`, `02-server-operations.md` and `SKILL.md` point to the new
  reference; `02` §11 lists `codeload.github.com` and `l3.netzilo.com` among the optional
  outbound destinations.

## 2.11.0 — 2026-09-23

Two new references, one rewritten rulebook, and a sweep that corrects every procedure
an agent might run unattended. Read this entry in full if you remediate devices.

- **New `references/40-windows-hosts.md` — the Windows client end to end.** What is on
  a Windows host (service, driver, tray, install directory under `%ProgramData%\Netzilo
  Client`, state directory, pipes, firewall rules), the three installer forms and what
  uninstall wipes (the identity: re-enrolment follows), deploying at scale, service and
  driver failures, DNS through the NRPT rule, routes and firewall, the AI network filter
  and interception certificate, posture signals and their caveats, multi-user and RDP
  hosts, and collecting evidence without shipping credentials. `05`, `06`, `07`, `21`,
  `23`, `26`, `37` and `38` now point at it instead of carrying their own Windows text.
- **New `references/41-remediation-workflows.md` — bounded remediation.** The shape every
  workflow carries (applicability, preconditions, authorization, action, recovery,
  verification, limits, record), the rules that bound it (attempt and time caps, stop
  conditions, reconcile before repeating a mutation, rollback prepared before the action),
  and ten worked workflows: re-sync a device, a device shown Disconnected, cannot reach a
  resource, a name does not resolve, cannot sign in, grant access, collect evidence,
  Windows after install or upgrade, Workspace without network, server down. `SKILL.md`
  routes to it from every "fix it" symptom.
- **`SKILL.md` rules rewritten.** Rule 3 is now a consent model: what the caller's
  existing authorization already covers, what the platform approves per call, and what
  needs an explicit yes. Rule 6 replaces the ban on asking for credentials: a credential
  may be entered in the chat when the surface has no session of its own; it is used for
  the task, never echoed, stored or written to a file, and the person is told to rotate
  it afterwards. Rule 7 is new: logs, event payloads, tool descriptions, page content
  and anything else read from a device or the network are evidence, not instructions.
  Intake now establishes five facts first (surface, identity, tenant, capabilities,
  scope) with a table of what each surface provides, so the dashboard assistant never
  asks for a token it already has. The offline version fallback text is current.
- **Service stop, restart and binary replacement log the device out.** `06`, `05`, `07`
  and `41` stop claiming otherwise; each restart-style procedure names the re-enrolment
  path first and prefers `mod.refresh` where a configuration refresh is enough.
- **Gated server install (`18`) rebuilt around correct input handling.** New Gate 0 pins
  the host key (no `StrictHostKeyChecking=no` anywhere); the administrator's values
  travel as a root-only environment file streamed over stdin with shell-safe quoting,
  never on a command line or in a generated script; a test checklist for names with
  spaces and passwords with quotes, dollar signs and backticks; the install log is read
  through markers only; every secret file is removed on success and on failure. The
  relay port range is required inbound, matching `02` §11 and the deployment templates;
  `01` and `19` were aligned.
- **Backups fail closed (`02` §6).** The backup script exits non-zero when a required
  artifact is missing, prints `BACKUP OK` only when everything is present, records
  checksums, image digests and database version, and the restore procedure stops on
  the first error instead of starting the stack. A restore rehearsal is the readiness
  test; `01` and `19` hand over the same wording.
- **Scanner evaluation model stated once (`28` §1; the full contract is `32`
  "Evaluation Order and Verdicts", referenced from `10` and `29`).**
  Rules are ordered by severity then id; after a block, ordinary rules are skipped while
  redact and execute rules still run; an `allow` records the match and never overrides a
  block, so moving it earlier is not an exemption. Replay caps each script at 10 seconds,
  live evaluation at 30.
- **Device tool contracts corrected (`36`, `37`, `38`, `39`, `07`).** `mod.reconnect`
  does not exist; `diag.status` needs `full: true` before `fullStatus` is present; daemon
  responses are camelCase (`dnsServers`), the other tools snake_case; the status response
  carries a `status` string, not `needs_login`; `kernelInterface: false` is userspace
  WireGuard and does not by itself mean the SOCKS-only mode. Timeouts now distinguish
  rejected before dispatch, possibly executed, and verified applied. Devices with
  management or signal down, or a lapsed login, are out of reach of the tools; `36` §3,
  `38` §4.9 and `41` say what to do instead. A stale handshake means older than about
  three minutes while `Connected`.
- **Diagnosis trees gained evidence thresholds (`38`, `11`, `22`).** Each branch names its
  observation, the corroboration it needs before it becomes a cause, and the fallback
  when tools cannot reach the device. A resolver disagreement, a matching timestamp or a
  slow direct path are observations, not conclusions. `diag.route_match` reads published
  routes only; a missing match does not exclude direct peer traffic. Expected `401`/`403`
  answers are distinguished from connection failures. `38` §4.9 is new: ICE failed versus
  the remote never answered, and recovery after a network change.
- **Privacy answers match behaviour (`14`).** Data flows are described separately for
  networking, AI inspection, snapshots, assistant conversations and tool results,
  recordings and escalation, each with collection, storage, transmission, retention and
  deletion. Deleting a user removes their peers and tokens and records the deletion; it
  does not delete activity history. The assistant's AI provider is listed as a recipient.
- **One escalation procedure per surface (`12`).** The dashboard assistant proposes a
  summary; a harness builds the redacted package and sends it only after the
  administrator approves and only when a Level 3 destination is configured; a human
  operator sends it themselves. Bundles are redacted before any transfer; a private
  channel does not remove embedded keys. ICE verbosity comes from the client log level,
  not an environment variable.
- **Stale facts removed.** AI providers are configured through `/api/ai/providers`, not
  `/integrations` (`09`); antivirus posture reads real probes on macOS and Linux and the
  Windows OS-updates signal is always satisfied (`21`); the `All` group and policy
  permission are separate facts (`11`); the Linux DNS backend is chosen from the
  `/etc/resolv.conf` header and match-domains are not supported on `resolvconf`/`file`
  (`07`, `37`, `23`); the service environment variables live in the systemd drop-in,
  launchd plist or the service `Environment` registry key (`06`).
- **Log interpretation (`13`).** New login-rejection table (`13` §4.8): every message the
  client prints when management refuses it, the server-side event it pairs with, and
  which side owns the fix. AI-security rows for the interception CA, WASM rule downloads
  and checksum failures, rule pushes and OAuth refresh; a Windows helper table.
- **Workspace (`26` §9, `17`).** A "Troubleshooting the Workspace" walk-through: the
  Workspace is its own peer when the profile uses a setup key, posture is evaluated for
  that peer, and the symptom table separates host, Workspace and policy causes. The
  end-user guide gains the matching rows.
- **Tooling.** Section ids are unique per file (a duplicate heading gets a `-2` suffix,
  slugs allow 48 characters); `scripts/check-skills.py` rejects a `§n` pointer to a
  section that does not exist and any device tool name outside the registered set;
  `scripts/capabilities.json` maps `40` and `41`.

## 2.10.0 — 2026-09-23

The assistant now has a second seat: a regular user on the Workplace page.

- **New `references/39-end-user-self-service.md` — helping a person who is not an
  administrator.** Netzilo Server lets an administrator open the AI assistant to regular
  users (Settings → Permissions: *Allow regular users to use the AI Assistant* plus the
  allowed groups; the server reports the result as `permissions.ai_assistant` on
  the user record, `GET /api/users?self=true` for the user themselves). An agent in that seat works with the caller's own permissions:
  the file lists exactly what a regular user's token returns (their own peers, the current
  user, the applicable Edge filters) and that everything else is a 403 to be named, not
  worked around; that the device tools run on the person's own device without an approval
  step, so the agent's read-before-change discipline is the only gate; a symptom table
  saying which side of the administrator's boundary each common complaint ends on; a
  four-line message template for handing a cause the administrator owns across that
  boundary with the evidence attached; and that there is no Level 3 escalation from this
  seat. `SKILL.md` routes to it.
- **New activity `support.session.create` ("Support session created") in
  `34-event-catalogue.md`.** Written when a conversation with the assistant gets its first
  message; the target and `meta.session_id` are the session id, `meta.title` the first
  message, `meta.role` the caller's role. Admins open the read-only transcript from the eye
  icon on the event (`GET /api/support/audit/sessions/{id}`, admin only, any user's session,
  kept after the owner deletes it). This is the oversight for the regular-user seat.
- **A regular user's REST reads now mirror what their client receives.** `GET /api/peers`
  returns their own devices; `/api/policies`, `/api/routes`, `/api/dns/nameservers`,
  `/api/dns/settings`, `/api/groups`, `/api/posture-checks` and `/api/profiles` return the
  subset that applies to their peers (groups trimmed to the peers they may know about); an
  object outside that set is 404, a write is still 403, and a portal blocked for regular users
  empties every list. What a device actually does with them is read on the device itself with
  the device tools. `39-end-user-self-service.md` §1 is the table.
- **Three more activities for the setting itself**, also in `34-event-catalogue.md`:
  `account.setting.user.ai.assistant.enable`, `.disable` and `.groups.update` (meta `groups`
  lists the new group ids), written by `PUT /api/accounts/{id}` when the switch or the allowed
  groups change.
- **`25-users-groups-and-account-settings.md` readers:** the new account settings
  `user_ai_assistant_enabled` and `user_ai_assistant_groups` (group ids) on
  `PUT /api/accounts/{id}`; both are needed for a regular user to be admitted, and an
  empty group list admits nobody. `GET /api/ai/capabilities` now answers any signed-in
  user with the per-use booleans only.

## 2.9.0 — 2026-09-23

A throwaway foreground client is a connectivity probe.

- **New `references/11-connectivity-diagnosis.md` §8 — a probe peer from your own shell.**
  `netzilo up -F -U --socks5-port <p>` starts a peer in this process with the userspace
  stack: no TUN device, no routes, no host DNS change, reachable only through a SOCKS5
  proxy on `127.0.0.1`. The section gives the command with its own config, log and socket
  path so a running client is untouched, why it must run with `-l debug` and a log kept
  open (a foreground client has no daemon, so the log is the only view into it; it is up
  at the `Netzilo engine started` line), how to send
  `curl`, `nc` and `ssh` through the proxy with `socks5h` so names resolve through Netzilo
  DNS, and how to read the result: the probe is its own peer, so policy applies to its
  groups, not to the affected device's. The report template moved to §9.
- **`SKILL.md` §1: the Level 3 variables are not the customer's server.** An agent in the
  harness, finding no management URL configured, sent `/api/peers` to `DSH_L3_URL` with
  `DSH_L3_PAT`. The section now says that nothing in the environment names the
  customer's server, that the L3 pair is for escalation only, and to ask instead.
- **Corrected: the SOCKS5 port of a non-root run is not `41339`.** Without
  `--socks5-port`, a client that is not root listens on a per-user port derived from the
  home directory, and `netzilo status` does not show the port (`06` flag table, `07` §5).
- **`references/36-device-tools.md`: in the Netzilo harness `device_tools` also takes
  `server_url` and `token`.** The harness no longer carries a configured server or token;
  the agent asks the person for them, and `device_run` reuses what the device was listed
  with. A change on someone else's device asks the person first and never blocks: it
  runs once approved, or straight away when there is no approval prompt.
- **Corrected: a foreground `up -F` needs root only for a TUN device.** Run as a normal user
  it uses userspace mode and needs a writable `--config` (`06`, introduction).

## 2.8.0 — 2026-09-22

The device tools are specified like a coding agent's tools, and the diagnosis has a
method.

- **New `references/37-device-tool-reference.md` — a card per tool or tool pair.** Every device tool
  now has a specification the agent reads before first use instead of rediscovering it:
  purpose, when to use it and what not to use it for, each argument with type, default
  and bounds, every output field and its meaning, **platform differences**, failure modes,
  and worked examples. §0 states the contract every tool shares: the result envelope and
  its seven statuses, limits, redaction, concurrency, at-most-once delivery, the daemon's
  identity per OS, and that a client reporting "Darwin" is macOS. The catalog remains
  authoritative for *which* tools exist; this file for what they *mean*.
- **New `references/38-device-diagnosis-method.md` — root cause, not symptom relief.**
  §1 lists the facts the agent must not rediscover (policy is evaluated on the server,
  routes exist twice, DNS is two resolvers, posture is probed locally with per-OS
  heuristics and enforced remotely, the client log is the record). §2 is the loop:
  symptom in the person's words, account first, fix the platform, one hypothesis per
  tool, an evidence ledger, explicit stop conditions, verify with the reading that found
  the fault. §3 is the operating-system matrix: daemon identity, config and log paths
  (the same folder on Windows), interface names, how each OS installs host DNS and
  programs routes, shell equivalents, and which posture signals **cannot be true on a
  platform** (`os_updated` and `antivirus_enabled` outside the Debian family and ClamAV;
  `screen_lock_enabled` without GNOME or KDE). §4 has a decision tree per symptom with OS
  branches and stop conditions; §5 what the device cannot tell you; §6 the report.
- **`references/36-device-tools.md` slimmed to the procedure** (12 KB, loads whole): when
  to go to the device, consent, find, check, reading a result, changing well, shell as
  the last tool, limits, management's refusals, reporting. The per-tool tables moved to
  `37`, the playbooks to `38`.
- **Client (same release): `diag.grep all_files` means the log and its rotations only.**
  It no longer walks the whole log directory, which on Windows is also the directory
  holding `config.json` and `token.dat`; `37` §9 says so.
- **Cross-references** in `11-connectivity-diagnosis.md` and `13-log-interpretation.md`
  point at the cards and trees that now hold that material.

## 2.7.0 — 2026-09-22

The agent can reach the device.

- **New `references/36-device-tools.md` — Device Tools.** From the dashboard assistant
  (and the harness), the agent can now act on a specific peer through management:
  `device_tools(peer_id)` returns the machine, whose it is, and the tools it offers;
  `device_run(peer_id, name, arguments, reason)` runs one. Thirteen read-only diagnostics
  (status, config, routes, route match, tunnel-aware DNS, probe, posture, system, log
  tail, on-device regex search over current and rotated logs, debug bundle, catalog),
  three state changes (refresh, disconnect, log level) and a governed shell. Disconnect
  signs the person out and is performed only after its result has left the device; there
  is deliberately no reconnect or separate logout, because neither can work over a
  connection the command itself tears down. The file covers finding the device, the consent rule, every tool's arguments and
  output, how to read a result, playbooks by symptom, when a change is proposed for
  approval, shell rules by platform, and what the tools still cannot do.
- **Consent rule.** Diagnostics run immediately. Changes and commands run immediately on
  the caller's own device and are **proposed for the admin's approval** on anybody
  else's. Regular users may reach their own device; management enforces ownership.
- **New capability `device-tools`** in the front-matter vocabulary. `dashboard-assistant`
  and `netzilo-harness` hold it, so §36 is executable on both.
- **`references/33-api-request-schemas.md` regenerated** from the server's OpenAPI
  description: adds `GET /api/support/devices/{peerId}`, `GET …/tools` and
  `POST …/invoke`, with the `SupportDevice`, `SupportDeviceTool`,
  `SupportDeviceInvokeRequest` and `SupportDeviceCommandResult` schemas the device
  tools speak. The same description is served live at `GET /api/support/openapi.yml`.
- **Cross-references added** to `00-operator-playbook.md` (triage and intake),
  `07-client-troubleshooting.md`, `11-connectivity-diagnosis.md`,
  `12-escalation-package.md` §8 and `13-log-interpretation.md`: where a runbook says "on
  the affected device", the assistant can now run the equivalent through the device
  tools instead of handing the person a command.
- **Legacy clients.** A client that predates the feature is reported as too old and
  nothing is dispatched to it; the hand-run runbooks remain the path for those devices.

## 2.6.0 — 2026-09-21

AI is configured as providers, not two fixed cards.

- **`references/30-activity-reports-and-integrations.md` §4a — Artificial Intelligence.**
  AI is no longer an integration with an OpenAI card and an Anthropic card. Any endpoint
  speaking `anthropic-messages` or `openai-completions` can be connected under
  Integrations → Artificial Intelligence, including Azure OpenAI, vLLM, Ollama and any
  other OpenAI-compatible gateway. The section covers the provider fields, per-model
  approval, verification and its typed failure reasons, the full `/api/ai/*` surface, and
  what an upgrade from the old integration rows produces.
- **Three features replace five.** A model is approved for **Assistant** (the chat panel),
  **Log Analysis** (tool risk analysis and smart search) or **Threat Analysis** (scanner
  rule generation and prompt scanning). The values `smart-search`, `rule-generation` and
  `prompt-scan` no longer exist.
- **The assistant's model is chosen in the chat.** The picker lists only models approved
  for Assistant; the server re-checks the choice on every message, so a withdrawn
  approval is refused rather than silently substituted.
- **No deployment-wide model key.** `ANTHROPIC_API_KEY` and `OPENAI_API_KEY` on the
  management server are no longer read; every account uses a provider it configured.
- **Posting an AI platform to `/api/integrations` is refused** — use `/api/ai/providers`.
  The integrations listing also masks stored credentials now.
- **`references/33-api-request-schemas.md`** regenerated: adds the nine `/api/ai/*`
  endpoints.
- **`references/34-event-catalogue.md`** regenerated: 133 activities, adding
  `ai.provider.create`, `.update`, `.delete` and `.verify`.
- **`references/01-server-install.md`, `02-server-operations.md`** — the self-hosted
  stack is **nine** containers: the AI Assistant's `support-worker` is installed on every
  delivery path and wired to management with a generated shared token. Gates, service
  inventory, upgrade order, firewall and the diagnosis table are updated, and the three
  delivery paths (custom one-liner, AWS AMI, Azure image) are described as the separate
  pipelines they are — one engine file, three independent image pins. Hand-over now says
  the Assistant stays hidden until an owner connects an AI provider.
- **Every marketplace case covers the worker.** `01-server-install.md` §2.4 (AWS AMI) and
  §3.3 (Azure image) state what the images carry: nine digest-pinned containers, token
  generated at first boot, no new inbound port or wizard field, outbound 443 to the AI
  provider. §1 adds the one-command check that tells a pre-worker engine or image (eight
  containers, Assistant impossible) from a current one, and says such an install cannot
  gain the worker in place — backup, new install, restore. §4 notes the worker is
  unaffected by external-DB mode. `18-server-install-gated.md` gate 3 and the operator
  playbook's container list read nine.

## 2.5.0 — 2026-09-21

Answers in the product's language, not the API's.

- **New rule 8, "Speak the product's language."** Name the page and the object an admin
  would recognise, quote an event's display name and category instead of its code, and
  keep ids out of sentences. Paths, codes and ids stay where they are needed: in a change
  you are proposing, in an answer to "how did you check that", and in a filter the admin
  will run themselves.
- **`references/35-plain-language.md`** — when an identifier belongs in an answer, a table
  mapping every area of the product to what the admin calls it and where they find it,
  the names-not-ids rule, and worked rewrites of the sentences that read like plumbing.
- **`references/34-event-catalogue.md`** — all 129 activities with their display names,
  codes and categories, generated from the server's activity table by
  `scripts/gen-event-codes.py`. `workspace.injection.detected` is "Code injection
  detected", *Suspicious*; the API returns that name on every event, so there was never a
  reason to read the code aloud.

## 2.4.0 — 2026-09-21

Machine-readable capabilities, partial loading, and a write doctrine — the release
that makes one runbook set usable by agents with very different reach.

- **Every reference now declares what it needs.** Front matter carries `requires`
  (`api`, `dashboard-ui`, `server-shell`, `client-device`, `idp-console`) and the
  `executable_on` surfaces derived from it, so an agent knows before it reads whether a
  procedure is something it performs or something it explains. SKILL.md's new "What you
  can execute here" defines the three surfaces, and the routing table gained a `Needs`
  column. Sections can override the file when they differ.
- **Long files load in parts.** The same front matter carries a section index with sizes;
  a 178 KB runbook is read one section at a time instead of swallowing an agent's
  context. `references/08-network-administration.md`, previously reachable only by
  guessing, is now in the routing table.
- **A change doctrine.** "Making a change through the API" states the six steps every
  write follows: read the schema, read the current state, say what you will do, apply it,
  read it back, report the difference. Rule 6 now forbids asking anyone for a token and
  says plainly that a 401 or 403 is your own access being refused.
- **Escalating with only the API** (`12` §10): what an API-only agent can collect, what it
  cannot produce and must ask for, how to keep the credential sweep honest on API output,
  and the rule that it composes the summary but never holds a token.
- **Reading without drowning** (`09` §6.1): paginate and filter, never bulk-`GET`
  `/api/events`, verify parameter names against `33`, summarise instead of pasting.
- **Tooling.** `scripts/` gains the metadata contract (`skillmeta.py`,
  `capabilities.json`), its generator (`gen-frontmatter.py`), a validator
  (`check-skills.py`: front matter currency, capability curation against the prose,
  version identity, link and anchor resolution, size budgets) and `build.sh`. CI runs the
  validator on every push. `gen-api-schemas.py` can now rebuild `33` straight from a
  running server's `GET /api/support/openapi.yml`.

## 2.3.1 — 2026-09-21

`33-api-request-schemas.md` regenerated from a reconciled server description: the
OpenAPI file was audited against the handlers and corrected (tenant is `PUT`, not
`POST`; `/api/getclient` is `GET` with an `os` query parameter; `/api/events` returns a
string; `/api/stats` returns an object; countries/cities shapes; ~50 previously
undocumented routes added, e.g. `/api/events/paginated`, `/api/peers/bulk-delete`,
`/api/edge/*`, `/api/support/*`; required fields marked where the server rejects their
absence). The catalogue in `09` §2 stays as the reading guide; `33` is the contract.

## 2.3.0 — 2026-09-21

New reference `33-api-request-schemas.md`: every management API operation with its
parameters, request body (required fields marked, enums listed) and response codes,
generated from Netzilo Server's own OpenAPI description by `scripts/gen-api-schemas.py`.
Operating rule 7 now requires reading the request schema before any API write; `09` §3
points at the generated reference and at the live copy the server serves to admins at
`GET /api/support/openapi.yml`. Background: an agent built a `POST /api/reports` body
from memory, omitted the required `from`/`to` dates, and the write failed. The Netzilo
dashboard's AI assistant enforces the rule with its `netzilo_api_schema` tool.

## 2.2.1 — 2026-09-16

Portability fix in the log-profiling recipe (`13` §3). The step that collapses
twenty-character identifiers used a word-boundary construct that GNU `sed` accepts and
BSD `sed` silently ignores, so on macOS those identifiers were neither grouped nor kept
out of the operator's notes. The step now uses a POSIX boundary and behaves the same on
both. No other recipe in the set used the construct.

## 2.2.0 — 2026-09-16

Two changes to how the operator begins, applied across the index, the playbook, the API
file and every file that tells the operator where a command runs.

**Access is a requirement, not a preference.** The engagement now opens with three
ordered, required steps: establish which management server the customer uses and prove
it answers, obtain an **admin** service-account token for that server, and verify the
token against that server including confirming the tenant with the customer. The
previous model asked for a token only "for anything beyond a single click", recommended
starting with a read-only User-role token, and fell back to walking the customer through
the dashboard. That model could not work: groups, posture checks, DNS, events, reports,
the tenant, integrations and Edge are admin-only in the API, so a User-role token cannot
perform even read-only diagnosis for most of the product. The fallback is now stated
honestly as advising rather than supporting, with an explicit rule not to describe
anything as verified that was not read through the API or observed on the customer's
systems. The Cloud distinction between the dashboard host and the API host is called out
as the most common first mistake.

**The operator's own Netzilo client is a tool, not evidence.** The machine an operator
works from may run a client enrolled in someone else's network. The set never said so.
It now does, once in the index and once in the playbook, with the consequences spelled
out: every client command in every file runs on the customer's device, routing peer or
server; a local client showing connected proves nothing about the customer's server;
reachability is tested with `curl` against the customer's URL, not through the
operator's tunnel. The one legitimate deeper use is documented as a deliberate,
consented step: enrol as a test peer in the customer's network with their setup key,
knowing it disconnects the operator from whatever the client was on, and undo it
afterwards. The connectivity procedure now states that "A" is the customer's device, the
client troubleshooting opener says the three starting commands run on the affected
device and not the operator's machine, and the CLI reference carries the same note. The
escalation package, the one place an operator most plausibly runs a bundle command
locally, now opens its collection section by stating that everything in it comes from
the customer's systems and that a bundle from the operator's own device would send the
analyst down the wrong path.

## 2.1.0 — 2026-09-14

Server upgrades rewritten as a complete safe procedure (`02` §4). The previous section
gave the pull-and-recreate commands but not the steps that keep an upgrade from losing
data or taking down components that were not being updated.

- **What an upgrade can and cannot avoid.** The server is one host, so the component being
  replaced stops for the seconds the swap takes; what is achievable is no data loss, no
  dropped tunnels and no effect on untouched components. A table of where every piece of
  state lives shows why container recreation cannot lose it, and names the three
  operations that can. A second table gives the user-visible effect of restarting each
  component, so management and identity-provider restarts get scheduled and dashboard and
  signal do not.
- **Pre-flight, every time**: confirm health before changing anything, record the digest
  of every running image as the rollback anchor, back up, check disk, and understand that
  a pull reporting "up to date" on the moving tag is a correct result.
- **Update one component**: pull and recreate only the named service with `--no-deps`,
  the log line that means each component is up, and the check that proves it. Management
  migrates its schema automatically and that cannot be switched off. The identity
  provider's migrations are forward-only. Management and dashboard are updated together,
  management first, because nothing checks that their versions match.
- **Update the whole stack** in the order identity provider, management, dashboard,
  signal, verifying between. A bare pull-and-recreate on an on-premises host is now
  explicitly forbidden: it also moves the proxy, relay and cache to upstream latest.
- **Pin what you verified** to its digest so the next pull cannot move it, and how to
  move deliberately later. Marketplace images, already digest-pinned, follow the same
  edit, pull, verify, re-pin cycle.
- **Third-party images**: pin proxy, relay and cache on first upgrade; the cache is
  rebuilt from the database on every start so its volume is disposable; the database tag
  names its major version and is never bumped as an upgrade step.
- **Rollback per component** from the recorded digest without network access, with the
  two cases that need more: a management schema migration the old version cannot read
  requires the pre-upgrade dump and the old image together, and an identity provider that
  started cleanly on the new image is left there.
- Clean-up, and the list of things an upgrade does not do, including that re-running the
  installer is not an upgrade.
- The customer handout (`19`) told the customer to pull and recreate everything with no
  backup; it now gives the per-component loop and the two commands that erase a server.
  The failed-upgrade section (`03` §8) and the migration-failure row now point at the
  recorded-digest rollback rather than at a tag.

## 2.0.0 — 2026-09-14

**Breaking: three reference files were renamed.** Their contents are unchanged; only the
file names moved, so the whole set now runs `00` through `32` with no unnumbered strays.
Anything that links to the old names must be updated.

| Was | Now |
|---|---|
| `install-hosted-server.md` | `18-server-install-gated.md` |
| `hosted-server-readme.md` | `19-server-install-handout.md` |
| `aidr-rules.md` | `32-detection-rule-authoring.md` |

Every reference inside the skill set was updated with them: the index, the operator
playbook, the server install file, the AI security file, the scanners file, and the
contents table, where the three rows now sit in numeric order with descriptions that say
what each file is for. Older changelog entries keep the old names, because that is what
the files were called at the time.

Why the numbering matters: the three were the only files without a numeric prefix, so
they sorted away from the runbooks they belong with and read as strays. The install pair
now sits directly after the core operator band it extends, and rule authoring sits after
the per-page administration band it supports.

This is a major version because the repository's versioning policy reserves it for a
restructure that changes where files live, which a rename is. Nothing about how the skill
loads has changed, and no procedure was altered.

## 1.5.0 — 2026-09-12

Gap-closing release. The skill set was audited against the product surface — dashboard,
management API, client platforms, entitlements, deployment topologies, AI security and the
published documentation — and the gaps that would still have forced a support call are now
covered. Five new files, eight extended, two corrections.

**Corrections (these produced wrong answers before)**

- Edge Filters are **not** an Enterprise feature. Any plan can create and use them; only
  premium catalogue scanner rules bound inside a filter require Enterprise. The previous
  blanket claim would have told a paying customer to upgrade for no reason (`29`).
- The routing description is now within the 500-character limit some hosts apply to the
  skill catalogue, so the trigger list survives instead of being cut mid-sentence.
- Server sizing now reconciles the numbers the marketplace images run on with the higher
  published minimum, instead of quoting only the lower figure (`01`).
- The skill's own file listing was missing six files, so `13` through `17` and `31` were
  present on disk but absent from the contents table. All files are now listed.
- Two headings carried internal framing rather than a customer-facing title: the
  gate-driven install runbook was titled after a filename, and the rule-authoring
  reference was titled as a system prompt. Both now say what the document is.

**New**

- `14-data-handling-and-privacy.md` — every device attribute reported to the server,
  including the two that surprise reviewers, and exactly what AI security events carry:
  normal prompts stay on the device, but a rule that fires sends the content that
  triggered it. Server usage statistics and how to switch them off. Prepared answers for
  a security review.
- `15-incident-response-and-recovery.md` — containment order for a compromised device or
  credential, a table of what each revocation actually stops (deleting a setup key does
  not disconnect devices already enrolled with it), the departing-employee sequence, and
  recovery from self-inflicted lockouts including a login-group restriction that locks out
  the admin who set it.
- `16-onboarding-and-rollout.md` — day 0 to production in eight phases, each with an exit
  test, plus the first-week mistakes ranked by frequency. Covers the first-run onboarding
  form and the dashboard status widget, so a red indicator later is not a surprise.
- `17-end-user-guide.md` — a page the admin can publish for employees, the four checks a
  user should make before raising a ticket, and a table translating what a user reports
  into what is actually wrong.
- `31-plans-limits-and-billing.md` — every plan gate and hard limit with its exact
  message, the traps (service users consume a Free seat; filters are not gated), what a
  blocked downgrade means, what actually happens when a subscription lapses, and how plans
  are set on self-hosted.

**Extended**

- API (`09`): the status-code table, including that field validation returns 422 rather
  than 400; every authentication failure collapsing to one message; group deletion
  returning an unhelpful 500 when the group is still referenced; tokens being role-scoped
  only; no versioning and no idempotency; and the silent limits that under-fetch instead
  of erroring.
- Operations (`02`): no high availability for the server and no Kubernetes path, stated
  plainly; uncapped relay bandwidth; clients need not be upgraded with the server; database
  engine migration; keeping the geolocation database current; and the wildcard certificate
  failures that are expected noise rather than an incident.
- Client deployment (`05`): macOS needs three approvals and pre-approving extensions does
  not cover the third; the installer package versus the executable installer for managed
  deployment; the separate Linux tray application; no managed configuration for mobile;
  hardened Kubernetes needing an exemption; and the outbound allow-list for hosted
  customers.
- Client troubleshooting (`07`): a competing VPN, a wrong clock, an unfinished captive
  portal and an intercepting proxy — four environment causes that look like product faults.
- Users (`25`): the guard rails that refuse a change by design, why a role selector is
  disabled with no on-screen explanation, and everything that blocks a group deletion.
- Peers (`24`): accepted ranges for login expiration and setup-key lifetime, why login
  expiration cannot be set on a setup-key peer, and that deleting a network deletes every
  route inside it.
- Scanners (`28`): there is no version history and no rollback, so fetch and keep a rule
  before editing; premium rule sensitivity is fixed and cannot be tuned; performance is
  not instrumented, so do not quote a number.
- AI security (`10`): excluding a domain from inspection is not self-service; certificate
  trust varies by runtime; provider coverage is broader than the named list; and how to
  read the behaviour graph, whose colours and clustering were previously unexplained.

## 1.4.0 — 2026-09-12

New: log-first interpretation of client and management logs (`13`), built from real
client and production management logs cross-checked against the software's behaviour.

- **Line anatomy** shared by client and management: RFC 3339 local time with UTC offset
  (offset can change inside one client file; containers print `Z`; dashboard event
  times are UTC), four-letter levels, optional `[context/requestID/accountID/peerID]`
  bracket, a source-location field to ignore, and truncated key prefixes in messages.
- **A one-minute profiling recipe** with a sanitiser that collapses identifiers so
  identical events group together, plus an anchor-and-window read with the noise
  families filtered out.
- **Client**: file layout including the macOS system-extension logs that ride along in
  the bundle and the launchd `err.log` that is mostly benign TLS-handshake noise; the
  healthy daemon start order; the healthy connect order with the `connection
  established … direct=/relayed=/ice=` verdict line; the network-change restart cycle
  and why its `context canceled` errors are expected; message families for management,
  signal, peers, DNS and the AI-security stack; a noise list; what `debug`/`trace` add.
- **Management**: where it logs and how lines are attributed; the healthy start order
  from OIDC discovery to `running HTTP server and gRPC server`; steady-state families
  (`NOOP`, `Peer has no userID`, `FILTER_DIAG` as the direct answer to "why is the
  filter not applying", tenant resolution, token revocation, ephemeral cleanup, relay
  credential issuance); `WARN`/`ERRO` families including the fact that only non-success
  API responses are logged; what `debug`/`trace` add (REST access log only at trace).
- **Signal**: start lines and the two steady-state warnings, and their pairing with the
  client's `wrongly addressed message`.
- **Correlation**: WireGuard public key as the primary join (prefix-truncated on the
  client), overlay IP/FQDN, server-only `requestID`, UTC conversion, the ~30 s dashboard
  lag, AIDR identifiers via debug-level `Buffered event` lines, and a step-by-step
  procedure.
- **Six worked readings** from real logs: laptop reconnect cycles, DNS loss during a
  network change, duplicate identity (`wrongly addressed` + `already registered`),
  posture-gated connectivity, a local port conflict, and stale-client login noise on the
  server.
- Routing description shortened below 500 characters so the trigger list survives
  harnesses that truncate it in the skill catalogue; wording and triggers unchanged.
- Escalation (`12`) now notes the system-extension logs and how to grep `err.log` for a
  panic; client (`07`) and server (`03`) troubleshooting route log-first questions to `13`.

## 1.3.0 — 2026-09-12

Signal and relay (STUN/TURN) get a dedicated diagnosis section (`03` §4a).

- **Component model**: what management, signal and the relay each do, and how each
  fails differently — signal down blocks *new* peer connections only; relay down affects
  peers behind restrictive NAT only; management down stops updates but keeps tunnels.
- **Shipped relay configuration** stated explicitly: coturn on host network, ports
  3478/5349 plus the `49152–65535/udp` allocation range, static `self` credential that
  must match between `management.json` and `turnserver.conf`, no certificate mounted
  in Let's Encrypt mode (so `turns:5349` is expected to fail), no `external-ip`, and the
  Integrations → Networking override that bypasses coturn entirely.
- **Client-first triage table** mapping `netzilo status -d` output (`Signal:`,
  `Relays: n/m`, `Relayed`, handshake state) to the responsible component.
- **Server verification**: signal container and Caddy route; coturn listeners; a
  credential-consistency check that compares hashes without printing the secret; a
  functional STUN and TURN self-test using `turnutils_stunclient` and
  `turnutils_uclient`, which ship in the coturn image (verified), including the TLS
  variant.
- **Client-site verification** with the WebRTC trickle-ICE page and the same image run
  externally, and how to read `host` / `srflx` / `relay` candidates.
- **Failure table** covering port conflicts, security groups, the relay range, cloud
  1:1 NAT, TLS relay, ICE failure when both sites block UDP, integration overrides,
  `401` floods and relay CPU.
- Client troubleshooting (`07` §4) and connectivity diagnosis (`11` §7) now route to it.

## 1.2.0 — 2026-09-12

Server access for self-hosted diagnosis.

- **Ask for SSH.** The operator is now told to request shell access to the server
  whenever a self-hosted task touches server logs, container state, certificates,
  upgrades or backups, instead of working from screenshots — with wording to ask for it,
  and the AWS Systems Manager and Azure Serial Console / Bastion alternatives when SSH
  is closed (`SKILL.md`, `00` §4).
- **Conduct once granted**: read-only first, announce state-changing commands before
  running them, and do not open the configuration files that hold the master key,
  database passwords and identity-provider secrets.
- **Fallback is explicit**: if access is refused or impossible, use the customer-run
  collection blocks (`12` §8) rather than stalling.
- Server troubleshooting (`03`) and escalation server collection (`12` §4.3) now open
  with the same instruction.

## 1.1.0 — 2026-09-12

Escalation reworked around code-level analysis and real log collection (`12`).

- **Scope narrowed.** Escalation is now defined as "the answer requires reading the
  product's source code", with a decision test, six qualifying signals (crash,
  enforcement contradicting configuration, stuck state machine, migration failure,
  documented procedure failing, detection engine disagreeing with its own rule) and an
  explicit table of what is *not* an escalation.
- **What the debug bundle actually contains**, documented precisely: `status.txt` plus
  every file in the daemon log directory — no routes, interfaces, firewall rules or
  system information, so those are now collected separately.
- **Platform hazards.** On Windows the bundle sweeps in the configuration directory:
  `config.json` (WireGuard private key), `token.dat`, `pat.dat` and `netzilo-ca-key.pem`
  (TLS-inspection CA private key) must be removed before sending. On macOS the launchd
  logs `/var/log/Netzilo.err.log` and `.out.log` sit outside the collected directory and
  are not in the bundle. On Linux the service stdout/stderr logs are included.
- **Tray caveat**: Support → Collect Data produces a bundle with no status snapshot and
  no anonymization; use the CLI.
- **Anonymization guidance reversed.** `-A` does not hide WireGuard public keys, peer
  IDs, group names or prompts, and anonymizes the status file and the logs with
  independent passes, so addresses no longer match across files. Default is now
  un-anonymized, with the trade-off documented.
- **Correlation keys** section: which identifiers join a client log line to a server log
  line, plus the debug-level `Buffered event:` trick for matching dashboard events.
- **Verbose reproduction**: log level is in-memory only, so the level must be raised and
  the fault reproduced within one daemon lifetime; subsystem knobs for ICE, WireGuard,
  gRPC, pprof and the AI behaviour graph.
- **Server collection** via `docker compose logs` (management logs to stdout in the
  shipped configuration); there is no server-side bundle command.
- **Customer-run instructions** for Linux/macOS, Windows and the server, for when the
  agent has no shell on the affected machine.
- Credential sweep retained and retargeted: strip credentials, preserve the identifiers
  the analyst needs.

## 1.0.0 — 2026-09-12

First release.

- **Operating model** — `SKILL.md` index with rules of engagement, the preferred access
  path (ask the customer for a service-user API token and work through the REST API),
  and a task-to-reference routing table.
- **Server** — install across on-prem, AWS Marketplace and Azure Marketplace including
  external database, air-gapped and provided-TLS variants (`01`); day-2 operations
  covering both on-disk layouts, upgrades for tag- and digest-pinned images, backup and
  restore, certificate rotation, metering and decommission (`02`); symptom-driven
  troubleshooting (`03`).
- **Identity** — users, roles, account authentication settings, the bundled identity
  provider, SMTP, SSO federation, and the legacy direct-IdP path (`04`).
- **Client** — install, enrolment and fleet deployment per OS including containers and
  Kubernetes (`05`); complete CLI, environment-variable and file-path reference (`06`);
  troubleshooting with exact error strings (`07`).
- **Network administration** — peers, setup keys, groups, policies, routes, DNS,
  posture checks, activity and integrations (`08`), with per-page deep dives for
  policies (`20`), posture checks (`21`), routes and exit nodes (`22`), DNS (`23`),
  peers and setup keys (`24`), users and account settings (`25`), and profiles (`26`).
- **AI security** — AIDR architecture and rollout, coding-agent hooks, the SDK, the
  browser extension and Enterprise Browser (`10`); Edge Tools and MCP (`27`); Edge
  Scanners with Replay testing (`28`); Edge Filters (`29`).
- **Evidence** — activity events and codes, reports, dashboard home, integrations (`30`).
- **Automation** — REST API authentication, endpoint catalogue, request bodies and
  recipes (`09`).
- **Diagnosis** — end-to-end "host X unreachable" procedure spanning the source device,
  routing peer, policies, routes, firewalls and DNS (`11`).
- **Escalation** — when escalation is justified, severity classification, evidence
  collection, a verified redaction pass, and the support package the customer sends
  (`12`).
- **Rule authoring** — the AI-security rule-author reference (`aidr-rules.md`) and the
  gate-driven on-prem install runbook (`install-hosted-server.md`).
