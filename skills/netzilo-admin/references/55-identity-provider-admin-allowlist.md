---
id: '55'
title: Admin Skill — Restricting Administration APIs (Identity Provider and Management) to Known IPs
requires:
- server-shell
executable_on:
- netzilo-harness
- human-operator
chars: 42608
sections:
- id: '1'
  title: Which paths stay open and which are restricted
  chars: 980
- id: '2'
  title: Which addresses must stay on the list
  chars: 1755
- id: '3'
  title: Docker install (Caddy)
  chars: 3453
- id: '4'
  title: Kubernetes (ingress-nginx)
  chars: 10465
- id: '5'
  title: Netzilo Management's administration API (self-hosted servers)
  chars: 12871
- id: '6'
  title: Other proxies (nginx, Traefik) and load balancers
  chars: 11619
- id: '7'
  title: Related hardening
  chars: 273
---
# Admin Skill — Restricting Administration APIs (Identity Provider and Management) to Known IPs

A self-hosted Netzilo Server publishes its identity provider (Zitadel) on the server's
domain. Signing in needs only a few of its paths; the rest are administration APIs and
the Zitadel admin console, reachable from anywhere by default. Anyone holding a stolen
administrator token or password can use them from any address.

This runbook limits those administration paths to the addresses that need them, at the
reverse proxy in front of Zitadel: Caddy on a Docker install, ingress-nginx on
Kubernetes. Zitadel has no IP allowlist setting of its own. Sign-in keeps working for
everyone: the dashboard, the Netzilo client, the Enterprise Browser, the device-code
flow and SSO.

§5 does the same for Netzilo Management's own administration API on self-hosted,
single-organization servers.

**Remind the admin.** Whenever you install, upgrade or review a self-hosted server, ask
whether this restriction is in place. If it is not, offer this runbook. Do not apply it
without the admin's list of addresses (rule 2): an allowlist that misses the admins'
own addresses locks them out of the console.

## 1. Which paths stay open and which are restricted

| Open to everyone (sign-in) | Restricted (administration) |
|---|---|
| `/oauth/v2/*` (authorize, token, keys, device authorization) | `/admin/v1/*` |
| `/oidc/v1/*` (userinfo, end session) | `/management/v1/*` |
| `/.well-known/openid-configuration` | `/auth/v1/*` |
| `/ui/login/*` (the sign-in pages, password change and MFA setup during sign-in) | `/system/v1/*` |
| `/assets/v1/*` (logos and branding on the sign-in pages) | `/v2/*`, `/v2beta/*`, `/resources/v3alpha/*` |
| `/device`, `/device/*` | every gRPC path `/zitadel.<service>.v<n>.<Name>Service/*` |
| `/saml/v2/*` (only if SAML applications are configured) | `/ui/console`, `/ui/console/*` (the Zitadel admin console) |
| | `/openapi/*`, `/debug/*` |

What users outside the allowlist lose: the Zitadel console, including its self-service
profile pages. Password changes and MFA setup that happen during sign-in are on the
`/ui/login` pages and keep working.

## 2. Which addresses must stay on the list

1. **Netzilo Management.** It calls these APIs itself: user sync and invites
   (`/management/v1`, `/v2`) and the sign-in events in the activity log
   (`/zitadel.admin.v1.AdminService/ListEvents`). If it is blocked, users still sign
   in, but creating or inviting users fails and the activity log stops receiving
   sign-ins.
   - Docker install: Management reaches Zitadel through the Docker network, so its
     requests come from a private address. Allow `private_ranges` (Caddy's name for
     every private and loopback range).
   - Kubernetes: Management calls Zitadel through the public hostname, so the ingress
     sees the Management pod's address. Allow the cluster's pod address range (§4.1).
   - Behind your own proxy (§6): Management calls Zitadel through the public domain,
     so its requests pass that proxy. They are allowed by the private ranges when the
     proxy sees a private address. When the server reaches its domain through its
     public IP, the proxy sees that public address: add it. To find it, look in the
     proxy's access log for `/zitadel.admin.v1.AdminService/ListEvents`. Management
     sends it every few seconds, so its source is Management's address. In a test
     with nginx in front and the §6.1 rules, Management's own requests all returned
     200, none was refused:
     - sign-in event pulls (`ListEvents`, gRPC);
     - user search and import;
     - token requests.

     User sync, invites and user create/delete worked.
2. **Your administrators' public IPs or office ranges**, for the Zitadel console and
   any automation against the Zitadel API. Get them from the admin; never guess them.
   From an admin machine: `curl -s https://ifconfig.me`.

## 3. Docker install (Caddy)

Caddy is the container named `caddy`. Its configuration is `/opt/netzilo/Caddyfile`
(mounted at `/etc/caddy/Caddyfile`).

**Before you start:** if another load balancer or proxy sits in front of this server,
Caddy sees that proxy's address on every request, and this section does not apply as
written. Put the same path rules on that front proxy instead (§6).

### 3.1 Back up

```bash
cd /opt/netzilo
sudo cp Caddyfile Caddyfile.bak-$(date +%F-%H%M)
```

### 3.2 Add the rule

Open `Caddyfile` and find the site block for your server's domain: `<domain>:443 {` on
HTTPS installs, `<domain>:80 {` on plain-HTTP installs. Not the `*.<applications
domain>:443` block, if one exists. Inside it, after the `import` lines, add the
following, with your administrators' addresses in place of the examples:

```caddyfile
    @zitadel_admin {
        path /admin/v1/* /management/v1/* /auth/v1/* /system/v1/* /v2/* /v2beta/* /resources/v3alpha/* /zitadel.* /openapi/* /debug/* /ui/console /ui/console/*
        not remote_ip private_ranges 203.0.113.10/32 198.51.100.0/24
    }
    respond @zitadel_admin "Forbidden" 403
```

- List the addresses separated by spaces. Each one is a single IP (`/32`) or a range.
- Keep `private_ranges`: it is how Management (§2) gets through.
- The block may sit anywhere inside the site block. Caddy applies `respond` before
  `reverse_proxy`.

### 3.3 Validate, then apply

```bash
sudo docker exec caddy caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
sudo docker exec caddy caddy reload --config /etc/caddy/Caddyfile --adapter caddyfile
```

- `validate` must end with `Valid configuration`.
- `reload` must print no error. Warnings about formatting or `header_up` are harmless.
- If either reports an error, fix the block before testing, or restore the backup
  (§3.5). A failed reload leaves the old configuration running, so the restriction is
  not in effect.

### 3.4 Test, every time

From a machine that is **not** on the list:

```bash
D=https://<domain>
for p in /admin/v1/healthz /management/v1/orgs/me /v2/users /v2beta/projects /ui/console/ /zitadel.admin.v1.AdminService/ListEvents /zitadel.app.v2beta.AppService/GetApplication; do
  printf '%-45s %s\n' "$p" "$(curl -s -o /dev/null -w '%{http_code}' $D$p)"; done      # every line: 403
for p in /.well-known/openid-configuration /oauth/v2/keys /ui/login/login; do
  printf '%-45s %s\n' "$p" "$(curl -s -o /dev/null -w '%{http_code}' $D$p)"; done      # 200, 200, 302
```

Then:

- **Sign-in:** sign in to the dashboard from that machine. It must work.
- **Console:** from an allowed address, open `https://<domain>/ui/console`. It must
  load.
- **Management:** on the server, run
  `sudo docker logs management --since 10m 2>&1 | grep -E 'statusCode 403|failed to get login events'`.
  It must print nothing. Lines here mean Management is blocked: check that
  `private_ranges` is still in the rule.

### 3.5 Roll back

```bash
cd /opt/netzilo
sudo cp Caddyfile.bak-<timestamp> Caddyfile
sudo docker exec caddy caddy reload --config /etc/caddy/Caddyfile --adapter caddyfile
```

### 3.6 Upgrades and reinstalls

- **Upgrades:** `install-netzilo.sh --upgrade` and `update <component>` keep the rule.
  They add to the Caddyfile and never rewrite it, and they back it up first. After an
  upgrade, run the test in §3.4 again.
- **Reinstalls:** `--reinstall` writes a new Caddyfile. Add the rule again afterwards.

## 4. Kubernetes (ingress-nginx)

The administration paths move to an Ingress of their own that carries the
`nginx.ingress.kubernetes.io/allowlist-source-range` annotation. The sign-in paths stay
on the existing Zitadel Ingress. Verified on controller v1.15.1. Controllers older than
v1.9 use the annotation name `whitelist-source-range`.

### 4.1 Check two facts first

1. **The ingress must see real client addresses.**

   ```bash
   kubectl -n ingress-nginx get svc ingress-nginx-controller -o jsonpath='{.spec.externalTrafficPolicy}{"\n"}'
   ```

   It must print `Local`. With `Cluster`, every outside request appears to come from a
   node address. Allowing the cluster range (step 2) would then let everyone in, and
   leaving it out would block everyone. Fix the service first; don't apply the allowlist
   until this prints `Local`.
2. **Management's address range:**

   ```bash
   kubectl get pods -l app.kubernetes.io/name=net-management -o wide
   ```

   The `IP` column shows the pod's address. Allow the range it belongs to:

   - With Azure CNI and similar, that is the node subnet. For example,
     `az network vnet subnet show --ids <aks subnet id> --query addressPrefix`.
   - With an overlay network, that is the cluster's pod CIDR.

   To confirm, the ingress log lists Management's calls with that address:

   ```bash
   kubectl -n ingress-nginx logs deploy/ingress-nginx-controller --since=30m | grep ListEvents | awk '{print $1}' | sort | uniq -c
   ```

### 4.2 Add the restricted Ingress

Copy the existing Zitadel Ingress's annotations (for example
`nginx.ingress.kubernetes.io/backend-protocol: "GRPC"`) and its TLS section, then add
the allowlist:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: net-zitadel-admin-ingress
  annotations:
    nginx.ingress.kubernetes.io/backend-protocol: "GRPC"      # same as the existing Zitadel Ingress
    nginx.ingress.kubernetes.io/allowlist-source-range: "10.20.0.0/22,203.0.113.10/32"   # cluster range, then admins
spec:
  ingressClassName: nginx
  tls:
    - secretName: <the existing Zitadel TLS secret>
      hosts: ["<zitadel host>"]
  rules:
    - host: <zitadel host>               # repeat the rule for every host the Zitadel Ingress serves
      http:
        paths:
          - {path: /admin/v1/,      pathType: Prefix, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /management/v1/, pathType: Prefix, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /auth/v1/,       pathType: Prefix, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /system/v1/,     pathType: Prefix, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /v2/,            pathType: Prefix, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /v2beta/,        pathType: Prefix, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /resources/v3alpha/, pathType: Prefix, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /ui/console,     pathType: Prefix, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /openapi/,       pathType: Prefix, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /debug/,         pathType: Prefix, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          # Every Zitadel API service of Zitadel 4, each ending in "/": ingress-nginx serves a
          # path without one as "<path>/", so a shorter prefix such as /zitadel. matches nothing.
          - {path: /zitadel.action.v2.ActionService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.action.v2beta.ActionService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.admin.v1.AdminService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.analytics.v2beta.TelemetryService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.app.v2beta.AppService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.application.v2.ApplicationService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.auth.v1.AuthService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.authorization.v2.AuthorizationService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.authorization.v2beta.AuthorizationService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.feature.v2.FeatureService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.feature.v2beta.FeatureService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.idp.v2.IdentityProviderService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.instance.v2.InstanceService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.instance.v2beta.InstanceService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.internal_permission.v2.InternalPermissionService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.internal_permission.v2beta.InternalPermissionService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.management.v1.ManagementService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.oidc.v2.OIDCService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.oidc.v2beta.OIDCService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.org.v2.OrganizationService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.org.v2beta.OrganizationService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.project.v2.ProjectService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.project.v2beta.ProjectService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.resources.debug_events.v3alpha.ZITADELDebugEvents/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.resources.user.v3alpha.ZITADELUsers/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.resources.userschema.v3alpha.ZITADELUserSchemas/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.saml.v2.SAMLService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.session.v2.SessionService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.session.v2beta.SessionService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.settings.v2.SettingsService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.settings.v2beta.SettingsService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.system.v1.SystemService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.user.v2.UserService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.user.v2beta.UserService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.webkey.v2.WebKeyService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
          - {path: /zitadel.webkey.v2beta.WebKeyService/, pathType: ImplementationSpecific, backend: {service: {name: <zitadel service>, port: {number: 8080}}}}
```

Then remove the same paths from the existing Zitadel Ingress. Two Ingresses declaring the
same host and path conflict, and the controller picks one of them. A `/` catch-all on the
existing Ingress can stay: the more specific paths of the restricted Ingress take
precedence over it.

Apply the change the way the cluster is managed: the Helm chart's values and its deploy
pipeline, not a hand-run `kubectl apply` on a production cluster.

### 4.3 Test, every time

Run the same checks as §3.4 from outside the list:

- the restricted paths return `403`, the sign-in paths `200`/`302`, and dashboard
  sign-in works;
- from an allowed address, the console loads;
- in the ingress log (§4.1), Management's `ListEvents` calls still return `200`.

### 4.4 Roll back

Remove the restricted Ingress and put the paths back on the original one: revert the
values change and redeploy.

## 5. Netzilo Management's administration API (self-hosted servers)

The same pattern applies to Management's REST API (`/api/...`): its administration paths
can be limited to known addresses at the proxy, while every path a regular user, the
Netzilo client, the browser extension and the sign-in pages need stays open. Management
already refuses these paths to anyone without the admin role; the proxy rule adds a
second wall in front of it, so a stolen administrator token or password is useless from
an unknown address.

**Self-hosted, single-organization servers only.** On a multi-tenant server (Netzilo
Cloud), the administrators of every organization manage their accounts through these
paths from their own addresses; a proxy allowlist there locks them all out. Never apply
§5 to a multi-tenant server.

### 5.1 How the list was built and checked

- **Built from:** Management's access-control middleware (the paths it reserves for the
  admin role or a service user on every method, and its rule that writes are admin-only
  apart from a short list of user-facing ones), plus the handlers that refuse a regular
  user themselves.
- **Checked against a running Management 5.6.648,** with a regular user's token and an
  admin's token, without the rules and then through each of Caddy, nginx and Traefik:
  - every route, including every write a regular user is allowed to make (executed);
  - a regular user's dashboard session;
  - the device sign-in start;
  - 22 encoded and dot-segment path variants.
- **Results:**
  - a regular user gets the same result on every call as without the rules; their
    dashboard session makes the same calls;
  - an administrator from an unlisted address is refused on every listed path, and
    one from a listed address keeps full access;
  - no path variant gets through.
- **Paths outside `/api`** (the dashboard pages, gRPC `/management.ManagementService/`,
  `/signalexchange.SignalExchange/`) are not affected.

### 5.2 Which addresses must stay on the list

- **Your administrators**, for the dashboard's administration pages: users, setup keys,
  policies, settings and everything under AI and Edge.
- **Automation with a service-user or admin token:** SIEM collectors pulling
  `/api/events`, Terraform, scripts. Add the address of every host that runs them.
- **A Netzilo AI Gateway on another host.** It calls `/api/ai-gateway/*`,
  `/api/ai/controls/*` and `/api/events` with its service token.
- **On a Docker install:** the bundled gateway, reverse proxy and AI Assistant worker
  call Management directly on the Docker network (`http://management:80`), not through
  Caddy, so the rule does not affect them. Keep `private_ranges` anyway, as in §3.

### 5.3 The list

**A. Every method** (the path, and everything under it where noted):

- `/api/accounts` and everything under it
- `/api/ai-gateway` and everything under it
- `/api/ai/activity` and everything under it
- `/api/ai/controls` and everything under it
- `/api/ai/hive` and everything under it
- `/api/ai/models` and everything under it
- `/api/ai/protocols` and everything under it
- `/api/ai/providers` and everything under it
- `/api/ai/sessions/bulk-delete` and everything under it
- `/api/aidr/replay` and everything under it
- `/api/aidr/sources` (everything under it)
- `/api/edge/guardrails` and everything under it
- `/api/edge/limits` and everything under it
- `/api/edge/mcp-servers` and everything under it
- `/api/edge/providers` and everything under it
- `/api/edge/routing-rules` and everything under it
- `/api/edge/scanners` and everything under it
- `/api/edge/virtual-mcps` and everything under it
- `/api/event-streaming` and everything under it
- `/api/events` and everything under it
- `/api/integrations` and everything under it
- `/api/locations` and everything under it
- `/api/mfa` and everything under it
- `/api/peers/bulk-delete` and everything under it
- `/api/peers/sync` and everything under it
- `/api/profiles` (everything under it)
- `/api/profiles/pac` and everything under it
- `/api/published-apps/check` and everything under it
- `/api/published-apps/domains` and everything under it
- `/api/reports` and everything under it
- `/api/setup-keys` and everything under it
- `/api/smartsearch` and everything under it
- `/api/stats` and everything under it
- `/api/summary` and everything under it
- `/api/support/audit` and everything under it
- `/api/templates` and everything under it
- `/api/tenant` (this path only)
- `/api/tenant/admin-access` (this path only)
- `/api/internal` and everything under it: internal tokens only; never needed through the proxy

With `*` standing for one ID in the path:

- `/api/aidr/sources/*` and everything under it
- `/api/edge/filters/*/expanded` and everything under it
- `/api/groups/*/peers` and everything under it
- `/api/profiles/*` and everything under it
- `/api/users/*/invite` and everything under it
- `/api/users/*/name` and everything under it
- `/api/users/*/password` and everything under it

**B. Only these methods.** Every user reads these paths; only administrators change them.


| Methods | Path (`{id}` is one path segment) |
|---|---|
| DELETE | `/api/ai/sessions/session` |
| POST | `/api/dns/nameservers` |
| DELETE PUT | `/api/dns/nameservers/{nsgroupId}` |
| PUT | `/api/dns/settings` |
| POST | `/api/edge/filters` |
| DELETE PUT | `/api/edge/filters/{filterId}` |
| POST | `/api/groups` |
| DELETE PUT | `/api/groups/{groupId}` |
| DELETE PUT | `/api/peers/{peerId}` |
| POST | `/api/policies` |
| DELETE PUT | `/api/policies/{policyId}` |
| POST | `/api/posture-checks` |
| DELETE PUT | `/api/posture-checks/{postureCheckId}` |
| POST | `/api/profiles` |
| POST | `/api/published-apps` |
| DELETE PUT | `/api/published-apps/{appId}` |
| POST | `/api/routes` |
| DELETE PUT | `/api/routes/{routeId}` |
| PUT | `/api/tenant/language` |
| DELETE POST | `/api/tenant/logo` |
| POST | `/api/users` |
| DELETE PUT | `/api/users/{userId}` |
| DELETE | `/api/users/{userId}/auth-factors` |

Each `{id}` matches exactly one path segment, never deeper. A deeper match would also
catch what users may do under the same prefix: delete their own token
(`DELETE /api/users/{id}/tokens/{tokenId}`) and change their own MCP connections
(`/api/users/current/mcp-connections/...`). `/api/edge/filters/{id}` and
`/api/published-apps/{id}` are in B, not A: a rule on every method would also catch
`/api/edge/filters/effective` and `/api/published-apps/exists`, which users and the
gateway need.

### 5.4 Docker install (Caddy)

Same site block, backup, validate, reload and rollback as §3. This block covers the
Zitadel administration paths of §3 as well, so use it instead of the §3 rule rather
than next to it. Replace `203.0.113.10/32` with your administrators' and automation
hosts' addresses in every `not remote_ip` line:

```caddyfile
    @netzilo_admin_any {
        not remote_ip private_ranges 203.0.113.10/32
        path_regexp (^/(admin/v1|management/v1|auth/v1|system/v1|v2|v2beta|resources/v3alpha|openapi|debug|ui/console)(/.*)?$|^/zitadel\.[^/]+/|^/api/accounts$|^/api/accounts/.*$|^/api/ai\-gateway$|^/api/ai\-gateway/.*$|^/api/ai/activity$|^/api/ai/activity/.*$|^/api/ai/controls$|^/api/ai/controls/.*$|^/api/ai/hive$|^/api/ai/hive/.*$|^/api/ai/models$|^/api/ai/models/.*$|^/api/ai/protocols$|^/api/ai/protocols/.*$|^/api/ai/providers$|^/api/ai/providers/.*$|^/api/ai/sessions/bulk\-delete$|^/api/ai/sessions/bulk\-delete/.*$|^/api/aidr/replay$|^/api/aidr/replay/.*$|^/api/aidr/sources/.*$|^/api/aidr/sources/.*/.*$|^/api/edge/filters/.*/expanded$|^/api/edge/filters/.*/expanded/.*$|^/api/edge/guardrails$|^/api/edge/guardrails/.*$|^/api/edge/limits$|^/api/edge/limits/.*$|^/api/edge/mcp\-servers$|^/api/edge/mcp\-servers/.*$|^/api/edge/providers$|^/api/edge/providers/.*$|^/api/edge/routing\-rules$|^/api/edge/routing\-rules/.*$|^/api/edge/scanners$|^/api/edge/scanners/.*$|^/api/edge/virtual\-mcps$|^/api/edge/virtual\-mcps/.*$|^/api/event\-streaming$|^/api/event\-streaming/.*$|^/api/events$|^/api/events/.*$|^/api/groups/.*/peers$|^/api/groups/.*/peers/.*$|^/api/integrations$|^/api/integrations/.*$|^/api/locations$|^/api/locations/.*$|^/api/mfa$|^/api/mfa/.*$|^/api/peers/bulk\-delete$|^/api/peers/bulk\-delete/.*$|^/api/peers/sync$|^/api/peers/sync/.*$|^/api/profiles/.*$|^/api/profiles/.*/.*$|^/api/profiles/pac$|^/api/profiles/pac/.*$|^/api/published\-apps/check$|^/api/published\-apps/check/.*$|^/api/published\-apps/domains$|^/api/published\-apps/domains/.*$|^/api/reports$|^/api/reports/.*$|^/api/setup\-keys$|^/api/setup\-keys/.*$|^/api/smartsearch$|^/api/smartsearch/.*$|^/api/stats$|^/api/stats/.*$|^/api/summary$|^/api/summary/.*$|^/api/support/audit$|^/api/support/audit/.*$|^/api/templates$|^/api/templates/.*$|^/api/tenant$|^/api/users/.*/invite$|^/api/users/.*/invite/.*$|^/api/users/.*/name$|^/api/users/.*/name/.*$|^/api/users/.*/password$|^/api/users/.*/password/.*$|^/api/tenant/admin\-access$|^/api/internal$|^/api/internal/.*$)
    }
    header @netzilo_admin_any Content-Type application/json
    respond @netzilo_admin_any `{"message":"only users with admin power can perform this operation","code":403}` 403

    @netzilo_admin_write_1 {
        method DELETE
        not remote_ip private_ranges 203.0.113.10/32
        path_regexp (^/api/ai/sessions/session$|^/api/users/[^/]+/auth\-factors$)
    }
    header @netzilo_admin_write_1 Content-Type application/json
    respond @netzilo_admin_write_1 `{"message":"only users with admin power can perform this operation","code":403}` 403

    @netzilo_admin_write_2 {
        method DELETE POST
        not remote_ip private_ranges 203.0.113.10/32
        path_regexp (^/api/tenant/logo$)
    }
    header @netzilo_admin_write_2 Content-Type application/json
    respond @netzilo_admin_write_2 `{"message":"only users with admin power can perform this operation","code":403}` 403

    @netzilo_admin_write_3 {
        method DELETE PUT
        not remote_ip private_ranges 203.0.113.10/32
        path_regexp (^/api/dns/nameservers/[^/]+$|^/api/edge/filters/[^/]+$|^/api/groups/[^/]+$|^/api/peers/[^/]+$|^/api/policies/[^/]+$|^/api/posture\-checks/[^/]+$|^/api/published\-apps/[^/]+$|^/api/routes/[^/]+$|^/api/users/[^/]+$)
    }
    header @netzilo_admin_write_3 Content-Type application/json
    respond @netzilo_admin_write_3 `{"message":"only users with admin power can perform this operation","code":403}` 403

    @netzilo_admin_write_4 {
        method POST
        not remote_ip private_ranges 203.0.113.10/32
        path_regexp (^/api/dns/nameservers$|^/api/edge/filters$|^/api/groups$|^/api/policies$|^/api/posture\-checks$|^/api/profiles$|^/api/published\-apps$|^/api/routes$|^/api/users$)
    }
    header @netzilo_admin_write_4 Content-Type application/json
    respond @netzilo_admin_write_4 `{"message":"only users with admin power can perform this operation","code":403}` 403

    @netzilo_admin_write_5 {
        method PUT
        not remote_ip private_ranges 203.0.113.10/32
        path_regexp (^/api/dns/settings$|^/api/tenant/language$)
    }
    header @netzilo_admin_write_5 Content-Type application/json
    respond @netzilo_admin_write_5 `{"message":"only users with admin power can perform this operation","code":403}` 403
```

The refusal is the same JSON 403 Management itself sends a non-admin, so the dashboard
behaves exactly as before for regular users.

**Test from an address that is not on the list:**

```bash
D=https://<domain>
for p in /api/events /api/setup-keys /api/accounts /api/tenant /api/internal/reports/tenants; do
  printf '%-36s %s\n' "$p" "$(curl -s -o /dev/null -w '%{http_code}' $D$p)"; done        # every line: 403
for p in /api/users/current /api/peers /api/tenant/logo/public; do
  printf '%-36s %s\n' "$p" "$(curl -s -o /dev/null -w '%{http_code}' $D$p)"; done        # 401, 401, 400: reaches Management
```

Then:

- **Regular user:** a regular user signs in to the dashboard from that address. Their
  pages must work as before.
- **Administrator:** an administrator opens the dashboard from an allowed address. The
  administration pages must work.
- **Automation:** every automation host and AI Gateway on the list still gets its data.

### 5.5 Kubernetes (ingress-nginx)

Put the paths of list A that have no `*` in the middle, and `/api/internal`, on a
restricted Ingress for the Management host, the way §4.2 does for Zitadel:

- copy the existing Management Ingress's annotations and TLS section;
- add the `allowlist-source-range` annotation;
- give each path `pathType: Prefix`.

Two kinds of entry cannot be expressed with the allowlist annotation:

- the entries with a `*` in the middle;
- list B, which depends on the method.

Management keeps refusing those to non-admins by role. The allowlist mechanism is the
one verified in §4; this Management path list has been verified with Caddy only.

## 6. Other proxies (nginx, Traefik) and load balancers

The rules below cover §1 (Zitadel) and §5 (Management) together. They were verified with
the same checks as §5.1, with the proxy in front of the Netzilo server. The proxy must see
the real client address; behind another load balancer, configure it to trust that load
balancer's forwarded address first.

### 6.1 nginx

In the `http` context (for example `/etc/nginx/conf.d/netzilo-admin.conf`), with the
administrators' and automation hosts' addresses added to the `geo` block:

```nginx
geo $netzilo_admin_source {
    default 0;
    10.0.0.0/8 1;
    172.16.0.0/12 1;
    192.168.0.0/16 1;
    127.0.0.0/8 1;
    fc00::/7 1;
    ::1/128 1;
    203.0.113.10/32 1;
}

map "$request_method $uri" $netzilo_admin_request {
    default 0;
    "~^[A-Z]+ /(admin/v1|management/v1|auth/v1|system/v1|v2|v2beta|resources/v3alpha|openapi|debug|ui/console)(/.*)?$" 1;
    "~^[A-Z]+ /zitadel\.[^/]+/" 1;
    "~^[A-Z]+ /api/accounts$" 1;
    "~^[A-Z]+ /api/accounts/.*$" 1;
    "~^[A-Z]+ /api/ai\-gateway$" 1;
    "~^[A-Z]+ /api/ai\-gateway/.*$" 1;
    "~^[A-Z]+ /api/ai/activity$" 1;
    "~^[A-Z]+ /api/ai/activity/.*$" 1;
    "~^[A-Z]+ /api/ai/controls$" 1;
    "~^[A-Z]+ /api/ai/controls/.*$" 1;
    "~^[A-Z]+ /api/ai/hive$" 1;
    "~^[A-Z]+ /api/ai/hive/.*$" 1;
    "~^[A-Z]+ /api/ai/models$" 1;
    "~^[A-Z]+ /api/ai/models/.*$" 1;
    "~^[A-Z]+ /api/ai/protocols$" 1;
    "~^[A-Z]+ /api/ai/protocols/.*$" 1;
    "~^[A-Z]+ /api/ai/providers$" 1;
    "~^[A-Z]+ /api/ai/providers/.*$" 1;
    "~^[A-Z]+ /api/ai/sessions/bulk\-delete$" 1;
    "~^[A-Z]+ /api/ai/sessions/bulk\-delete/.*$" 1;
    "~^[A-Z]+ /api/aidr/replay$" 1;
    "~^[A-Z]+ /api/aidr/replay/.*$" 1;
    "~^[A-Z]+ /api/aidr/sources/.*$" 1;
    "~^[A-Z]+ /api/aidr/sources/.*/.*$" 1;
    "~^[A-Z]+ /api/edge/filters/.*/expanded$" 1;
    "~^[A-Z]+ /api/edge/filters/.*/expanded/.*$" 1;
    "~^[A-Z]+ /api/edge/guardrails$" 1;
    "~^[A-Z]+ /api/edge/guardrails/.*$" 1;
    "~^[A-Z]+ /api/edge/limits$" 1;
    "~^[A-Z]+ /api/edge/limits/.*$" 1;
    "~^[A-Z]+ /api/edge/mcp\-servers$" 1;
    "~^[A-Z]+ /api/edge/mcp\-servers/.*$" 1;
    "~^[A-Z]+ /api/edge/providers$" 1;
    "~^[A-Z]+ /api/edge/providers/.*$" 1;
    "~^[A-Z]+ /api/edge/routing\-rules$" 1;
    "~^[A-Z]+ /api/edge/routing\-rules/.*$" 1;
    "~^[A-Z]+ /api/edge/scanners$" 1;
    "~^[A-Z]+ /api/edge/scanners/.*$" 1;
    "~^[A-Z]+ /api/edge/virtual\-mcps$" 1;
    "~^[A-Z]+ /api/edge/virtual\-mcps/.*$" 1;
    "~^[A-Z]+ /api/event\-streaming$" 1;
    "~^[A-Z]+ /api/event\-streaming/.*$" 1;
    "~^[A-Z]+ /api/events$" 1;
    "~^[A-Z]+ /api/events/.*$" 1;
    "~^[A-Z]+ /api/groups/.*/peers$" 1;
    "~^[A-Z]+ /api/groups/.*/peers/.*$" 1;
    "~^[A-Z]+ /api/integrations$" 1;
    "~^[A-Z]+ /api/integrations/.*$" 1;
    "~^[A-Z]+ /api/locations$" 1;
    "~^[A-Z]+ /api/locations/.*$" 1;
    "~^[A-Z]+ /api/mfa$" 1;
    "~^[A-Z]+ /api/mfa/.*$" 1;
    "~^[A-Z]+ /api/peers/bulk\-delete$" 1;
    "~^[A-Z]+ /api/peers/bulk\-delete/.*$" 1;
    "~^[A-Z]+ /api/peers/sync$" 1;
    "~^[A-Z]+ /api/peers/sync/.*$" 1;
    "~^[A-Z]+ /api/profiles/.*$" 1;
    "~^[A-Z]+ /api/profiles/.*/.*$" 1;
    "~^[A-Z]+ /api/profiles/pac$" 1;
    "~^[A-Z]+ /api/profiles/pac/.*$" 1;
    "~^[A-Z]+ /api/published\-apps/check$" 1;
    "~^[A-Z]+ /api/published\-apps/check/.*$" 1;
    "~^[A-Z]+ /api/published\-apps/domains$" 1;
    "~^[A-Z]+ /api/published\-apps/domains/.*$" 1;
    "~^[A-Z]+ /api/reports$" 1;
    "~^[A-Z]+ /api/reports/.*$" 1;
    "~^[A-Z]+ /api/setup\-keys$" 1;
    "~^[A-Z]+ /api/setup\-keys/.*$" 1;
    "~^[A-Z]+ /api/smartsearch$" 1;
    "~^[A-Z]+ /api/smartsearch/.*$" 1;
    "~^[A-Z]+ /api/stats$" 1;
    "~^[A-Z]+ /api/stats/.*$" 1;
    "~^[A-Z]+ /api/summary$" 1;
    "~^[A-Z]+ /api/summary/.*$" 1;
    "~^[A-Z]+ /api/support/audit$" 1;
    "~^[A-Z]+ /api/support/audit/.*$" 1;
    "~^[A-Z]+ /api/templates$" 1;
    "~^[A-Z]+ /api/templates/.*$" 1;
    "~^[A-Z]+ /api/tenant$" 1;
    "~^[A-Z]+ /api/users/.*/invite$" 1;
    "~^[A-Z]+ /api/users/.*/invite/.*$" 1;
    "~^[A-Z]+ /api/users/.*/name$" 1;
    "~^[A-Z]+ /api/users/.*/name/.*$" 1;
    "~^[A-Z]+ /api/users/.*/password$" 1;
    "~^[A-Z]+ /api/users/.*/password/.*$" 1;
    "~^[A-Z]+ /api/tenant/admin\-access$" 1;
    "~^[A-Z]+ /api/internal$" 1;
    "~^[A-Z]+ /api/internal/.*$" 1;
    "~^(DELETE) (/api/ai/sessions/session$|/api/users/[^/]+/auth\-factors$)" 1;
    "~^(DELETE|POST) (/api/tenant/logo$)" 1;
    "~^(DELETE|PUT) (/api/dns/nameservers/[^/]+$|/api/edge/filters/[^/]+$|/api/groups/[^/]+$|/api/peers/[^/]+$|/api/policies/[^/]+$|/api/posture\-checks/[^/]+$|/api/published\-apps/[^/]+$|/api/routes/[^/]+$|/api/users/[^/]+$)" 1;
    "~^(POST) (/api/dns/nameservers$|/api/edge/filters$|/api/groups$|/api/policies$|/api/posture\-checks$|/api/profiles$|/api/published\-apps$|/api/routes$|/api/users$)" 1;
    "~^(PUT) (/api/dns/settings$|/api/tenant/language$)" 1;
}

map "$netzilo_admin_request$netzilo_admin_source" $netzilo_admin_block {
    default 0;
    "10" 1;
}
```

Inside the `server` block for the Netzilo domain, before the `location` blocks:

```nginx
    if ($netzilo_admin_block) {
        return 403;
    }
    error_page 403 @netzilo_forbidden;
    location @netzilo_forbidden {
        default_type application/json;
        return 403 '{"message":"only users with admin power can perform this operation","code":403}';
    }
```

`nginx -t`, then `nginx -s reload`. `$uri` is nginx's normalized path, so encoded and
dotted variants are refused like the plain path.

### 6.2 Traefik (v3)

In a file the file provider loads:

- `service`, `entryPoints` and `tls` as on the existing Netzilo router;
- the domain in place of `netzilo.example.com`;
- the addresses under `sourceRange`.

In Traefik v2, `ipAllowList` is `ipWhiteList`.

```yaml
http:
  middlewares:
    netzilo-admin-allowlist:
      ipAllowList:
        sourceRange:
          - "10.0.0.0/8"
          - "172.16.0.0/12"
          - "192.168.0.0/16"
          - "127.0.0.0/8"
          - "fc00::/7"
          - "::1/128"
          - "203.0.113.10/32"

  routers:
    netzilo-admin:
      rule: 'Host(`netzilo.example.com`) && (PathRegexp(`^/(admin/v1|management/v1|auth/v1|system/v1|v2|v2beta|resources/v3alpha|openapi|debug|ui/console)(/.*)?$|^/zitadel\.[^/]+/|^/api/accounts$|^/api/accounts/.*$|^/api/ai\-gateway$|^/api/ai\-gateway/.*$|^/api/ai/activity$|^/api/ai/activity/.*$|^/api/ai/controls$|^/api/ai/controls/.*$|^/api/ai/hive$|^/api/ai/hive/.*$|^/api/ai/models$|^/api/ai/models/.*$|^/api/ai/protocols$|^/api/ai/protocols/.*$|^/api/ai/providers$|^/api/ai/providers/.*$|^/api/ai/sessions/bulk\-delete$|^/api/ai/sessions/bulk\-delete/.*$|^/api/aidr/replay$|^/api/aidr/replay/.*$|^/api/aidr/sources/.*$|^/api/aidr/sources/.*/.*$|^/api/edge/filters/.*/expanded$|^/api/edge/filters/.*/expanded/.*$|^/api/edge/guardrails$|^/api/edge/guardrails/.*$|^/api/edge/limits$|^/api/edge/limits/.*$|^/api/edge/mcp\-servers$|^/api/edge/mcp\-servers/.*$|^/api/edge/providers$|^/api/edge/providers/.*$|^/api/edge/routing\-rules$|^/api/edge/routing\-rules/.*$|^/api/edge/scanners$|^/api/edge/scanners/.*$|^/api/edge/virtual\-mcps$|^/api/edge/virtual\-mcps/.*$|^/api/event\-streaming$|^/api/event\-streaming/.*$|^/api/events$|^/api/events/.*$|^/api/groups/.*/peers$|^/api/groups/.*/peers/.*$|^/api/integrations$|^/api/integrations/.*$|^/api/locations$|^/api/locations/.*$|^/api/mfa$|^/api/mfa/.*$|^/api/peers/bulk\-delete$|^/api/peers/bulk\-delete/.*$|^/api/peers/sync$|^/api/peers/sync/.*$|^/api/profiles/.*$|^/api/profiles/.*/.*$|^/api/profiles/pac$|^/api/profiles/pac/.*$|^/api/published\-apps/check$|^/api/published\-apps/check/.*$|^/api/published\-apps/domains$|^/api/published\-apps/domains/.*$|^/api/reports$|^/api/reports/.*$|^/api/setup\-keys$|^/api/setup\-keys/.*$|^/api/smartsearch$|^/api/smartsearch/.*$|^/api/stats$|^/api/stats/.*$|^/api/summary$|^/api/summary/.*$|^/api/support/audit$|^/api/support/audit/.*$|^/api/templates$|^/api/templates/.*$|^/api/tenant$|^/api/users/.*/invite$|^/api/users/.*/invite/.*$|^/api/users/.*/name$|^/api/users/.*/name/.*$|^/api/users/.*/password$|^/api/users/.*/password/.*$|^/api/tenant/admin\-access$|^/api/internal$|^/api/internal/.*$`))'
      priority: 1000
      middlewares: [netzilo-admin-allowlist]
      service: netzilo            # the name of your existing Netzilo service
      entryPoints: [websecure]    # the same entry points as your Netzilo router
      tls: {}                     # keep if your Netzilo router uses TLS
    netzilo-admin-write-1:
      rule: 'Host(`netzilo.example.com`) && (Method(`DELETE`)) && PathRegexp(`^/api/ai/sessions/session$|^/api/users/[^/]+/auth\-factors$`)'
      priority: 1000
      middlewares: [netzilo-admin-allowlist]
      service: netzilo            # the name of your existing Netzilo service
      entryPoints: [websecure]    # the same entry points as your Netzilo router
      tls: {}                     # keep if your Netzilo router uses TLS
    netzilo-admin-write-2:
      rule: 'Host(`netzilo.example.com`) && (Method(`DELETE`) || Method(`POST`)) && PathRegexp(`^/api/tenant/logo$`)'
      priority: 1000
      middlewares: [netzilo-admin-allowlist]
      service: netzilo            # the name of your existing Netzilo service
      entryPoints: [websecure]    # the same entry points as your Netzilo router
      tls: {}                     # keep if your Netzilo router uses TLS
    netzilo-admin-write-3:
      rule: 'Host(`netzilo.example.com`) && (Method(`DELETE`) || Method(`PUT`)) && PathRegexp(`^/api/dns/nameservers/[^/]+$|^/api/edge/filters/[^/]+$|^/api/groups/[^/]+$|^/api/peers/[^/]+$|^/api/policies/[^/]+$|^/api/posture\-checks/[^/]+$|^/api/published\-apps/[^/]+$|^/api/routes/[^/]+$|^/api/users/[^/]+$`)'
      priority: 1000
      middlewares: [netzilo-admin-allowlist]
      service: netzilo            # the name of your existing Netzilo service
      entryPoints: [websecure]    # the same entry points as your Netzilo router
      tls: {}                     # keep if your Netzilo router uses TLS
    netzilo-admin-write-4:
      rule: 'Host(`netzilo.example.com`) && (Method(`POST`)) && PathRegexp(`^/api/dns/nameservers$|^/api/edge/filters$|^/api/groups$|^/api/policies$|^/api/posture\-checks$|^/api/profiles$|^/api/published\-apps$|^/api/routes$|^/api/users$`)'
      priority: 1000
      middlewares: [netzilo-admin-allowlist]
      service: netzilo            # the name of your existing Netzilo service
      entryPoints: [websecure]    # the same entry points as your Netzilo router
      tls: {}                     # keep if your Netzilo router uses TLS
    netzilo-admin-write-5:
      rule: 'Host(`netzilo.example.com`) && (Method(`PUT`)) && PathRegexp(`^/api/dns/settings$|^/api/tenant/language$`)'
      priority: 1000
      middlewares: [netzilo-admin-allowlist]
      service: netzilo            # the name of your existing Netzilo service
      entryPoints: [websecure]    # the same entry points as your Netzilo router
      tls: {}                     # keep if your Netzilo router uses TLS
```

The existing Netzilo router needs a lower priority than `1000`, for example `1`.
Traefik's allowlist answers `Forbidden` in plain text, not JSON. A regular user sees the
same behavior; only the wording of one error on the dashboard's Settings page differs.

### 6.3 Anything else

Deny the paths of §1 and §5.3 unless the source is on the list, using the proxy's own
source-address rule. Keep Management's own sources (§2, §5.2) on the list, and run the
tests in §3.4 and §5.4. Check that Management's `ListEvents` requests answer
`200` in the proxy's access log.

## 7. Related hardening

These are in `04-identity-and-sso.md` §4:

- lockout after repeated failed passwords (`maxPasswordAttempts`, `maxOtpAttempts`);
- forced MFA, at least for administrators;
- password complexity.

Self-registration is off by default on new installs.
