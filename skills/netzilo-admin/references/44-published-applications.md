---
id: '44'
title: Published applications and the Netzilo reverse proxy
requires:
- server-shell
executable_on:
- netzilo-harness
- human-operator
chars: 100894
sections:
- id: '1'
  title: How it works
  chars: 4943
- id: '2'
  title: Requirements and support
  chars: 2320
- id: '3'
  title: Turning it on for the tenant
  chars: 3819
  requires:
  - api
  executable_on:
  - dashboard-assistant
  - netzilo-harness
  - human-operator
- id: '4'
  title: Publishing an application
  chars: 23145
  requires:
  - api
  executable_on:
  - dashboard-assistant
  - netzilo-harness
  - human-operator
- id: '5'
  title: What users see
  chars: 3805
- id: '6'
  title: 'Non-interactive access: scripts and services'
  chars: 8850
- id: '7'
  title: Where the reverse proxy runs
  chars: 1822
- id: '8'
  title: Self-hosted installation
  chars: 10341
- id: '9'
  title: Configuration reference
  chars: 3025
- id: '10'
  title: Operating it
  chars: 14451
- id: '11'
  title: Troubleshooting
  chars: 17585
- id: '12'
  title: Supporting a user who cannot open an application
  chars: 3857
  requires:
  - api
  executable_on:
  - dashboard-assistant
  - netzilo-harness
  - human-operator
- id: '13'
  title: Limits
  chars: 1724
---
# Published applications and the Netzilo reverse proxy

Publish a private web application at an address of its own (`crm.apps.example.com`)
so that users open it in **any browser**, with nothing installed, after signing in at the
Workplace. Every request travels through that user's own private connection: the
application is reached with the user's access, never with the server's. This is the
second way into a private network without the Netzilo client; the first, the browser
extension and the gateway's HTTPS proxy, is `43-clientless-access-gateway.md`.

Not an nginx replacement: one address is one application, no path routing, no caching,
no TCP publishing, and nothing is reachable that the user's own tunnel cannot route.

Read §1 first. Turning it on is §3 and §4 (API); restrictions inside the application's
pages (watermark, redaction, clipboard, printing, downloads, uploads, blocked addresses)
are §4.2. Users' questions are §5 and §12. A customer's web proxy (Squid, a secure web
gateway) forwarding its users and naming each one is §6.1.
Installing the reverse proxy on a self-hosted server is §7 and §8; Netzilo Cloud
customers skip those. Logs and health are §10; symptoms are §11.

---

## 1. How it works

1. An administrator turns publishing on for the tenant (**Settings → Permissions →
   Allow published applications**, §3) and publishes an application (**Network →
   Applications**, §4): an **address**, a **target** (`http://10.1.2.3:8080`), the
   **groups** that may open it, and whether it is **enabled**.
2. The address points at the **reverse proxy**: a wildcard DNS record for the
   application domain (`*.apps.example.com`) at the reverse proxy's front door. On Netzilo
   Cloud that is `*.netzilo.app`, already provided; on a self-hosted server it is the
   server's own address, and the `reverse-proxy` container behind Caddy (§7).
3. A user opens `https://crm.apps.example.com/`. The reverse proxy has no session for
   that browser on that address, so a page navigation is sent to the **Workplace**
   (`/publish-auth` on the dashboard), and a fetch, XHR or API call gets `401` with a
   JSON body naming the sign-in address.
4. The Workplace signs the user in if needed (the usual identity-provider login), checks
   that the address is one the user may open, and hands the user's sign-in token to the
   application's address (`POST https://crm.apps.example.com/.netzilo/login`, a
   form post bound to a state the reverse proxy set on the browser). The reverse proxy
   asks management to authorize it (`POST /api/users/current/published-apps/access`,
   with the user's own token): admission by the application's groups first, then the
   application's own **posture checks** against the evidence the Workplace collected
   about the device (§4.1). The reverse proxy holds no list and no posture logic.
5. Admitted: the reverse proxy sets a **session cookie for that address only**, sends
   the browser back to the Workplace's dialog, which shows *Logging in* while the user's
   tunnel comes up and then opens the application. Refused: the dialog shows **Access
   Denied** with the reason, or **Additional Protection Required** when the Netzilo
   extension alone is missing (§5). Every decision is an activity event (§4.1).
6. From then on every request on that address is proxied through the user's **tunnel**:
   a virtual peer of the user, named `vp-<n>-RPROXY`, registered in the account (not
   ephemeral, §10.3), with that user's policies, routes and DNS. The target is dialled
   through that tunnel and nowhere else. The application gets two headers naming the user
   (`X-Netzilo-User-Id`, `X-Netzilo-User-Email`), the address it was published under in
   `X-Forwarded-Host`, and, when **Forward the user's credential** is on (§4), the user's
   token as `Authorization: Bearer`; redirects and cookies it sets for its internal name are rewritten
   to the published address. Its certificate is never verified (a private service behind
   an authenticated tunnel; self-signed and internal certificates are the rule).
7. The session lasts 12 hours at most and is re-checked against management every
   10 minutes with the evidence of its sign-in: an application removed, a group or a
   posture check changed, or a user blocked takes effect within that interval — and
   within about 40 seconds for a change to the application itself, which the reverse
   proxy watches every 10 seconds (§9); a token management no longer accepts ends the
   session at once. A change on the device itself
   is seen at the next sign-in, not at a re-check.
   The next navigation goes through the Workplace again, silently when the Workplace
   session is still alive.
8. The user's tunnel is **one per user**, shared by all of that user's browsers and
   API clients, from any address or system. It stops after
   60 minutes without traffic and is started again on the next request, as the same peer
   (§10.3). A second application
   opened from the same browser needs no new sign-in prompt: the Workplace already has
   the session, and only the cookie for the new address is issued.
9. An application with **restrictions** (§4.2) gets a small Netzilo script placed in each
   HTML page the reverse proxy serves to a browser; the script enforces them in the page.
   An application without restrictions is proxied exactly as before.

**Published never means public.** The address answers only signed-in users the
application admits; everyone else gets the sign-in redirect or, for an address nobody
published, `404 There is no application at this address` (after a sign-in while
**Hide non-existent domains** is on, §3). What the user can then reach
is exactly what their policies allow: a target the user's tunnel cannot route answers
**Access Failed**, not the page.

**Two different "reverse proxies."** `43-clientless-access-gateway.md` §7.4 talks about
the *server's* reverse proxy, Caddy in front of management. This file is about the
Netzilo **reverse proxy**, the component that publishes applications. Where a sentence
could mean either, this file says *Caddy* or *the ingress* for the front door.

## 2. Requirements and support

| Part | Requirement |
|---|---|
| **Management and dashboard** | a release with published applications (September 2026 or later), dashboard from the same release. Check below. |
| **Reverse proxy** | on Netzilo Cloud, provided (`*.netzilo.app`). Self-hosted: the `net-reverse-proxy` container (`ghcr.io/netzilo/net-reverse-proxy`, linux/amd64), installed by the current engine when an application domain is given (§8), or added to an existing server (§8.3). |
| **Browsers** | any current browser, desktop or mobile; no extension, no client. Cookies must be allowed for the application's address and for the Workplace; JavaScript on. A browser that blocks third-party cookies is fine (the cookies are first-party on each address). |
| **DNS** | a **wildcard** record for the application domain pointing at the reverse proxy's front door: `*.netzilo.app` on Cloud (already there); on self-hosted `*.apps.example.com → <server public IP>`. Only the names actually published answer. |
| **TLS** | a certificate for every published name. Cloud: managed. Self-hosted: Caddy obtains one per published name on first use (Let's Encrypt), or the provided certificate must cover `*.<application domain>` (§8.2). Self-signed and internal certificates work only in browsers that trust them. |
| **Network** | browsers reach the front door on `443`; the reverse proxy reaches management like a client and, through each user's tunnel, that user's routing peers. Nothing new to open on a self-hosted server: published applications use the same `443`. |
| **The user** | a user of the tenant, in one of the application's groups, with a policy that lets their peers reach the target's network (a route, and a policy from one of their groups to it; §11.3). |

Does this management server support it? From anywhere, no token needed:

```bash
curl -sS -w ' %{http_code}\n' 'https://<api-host>/api/published-apps/exists?domain=check.example.com'
```

`{"published":false} 200` means published applications exist on this server (the answer
is about that name). `404` means management is older than the feature; upgrade
management and the dashboard first (`02-server-operations.md` §4.2). The Workplace side:
`https://<dashboard>/publish-auth` answers `200` on a dashboard that has it, `404` on an
older one.

## 3. Turning it on for the tenant

**Settings → Permissions**, at the bottom:

- **Allow published applications** (`published_apps_enabled`). Off by default. While it is
  off nothing is published: the Applications page shows a notice, every published
  address answers *There is no application at this address*, and the reverse proxy stops
  serving the tenant's applications within 30 seconds. Existing applications keep their
  settings and come back when the switch is turned on again. **A server upgraded to this
  release starts with the switch off.**
- **Application domains** (`published_app_domains`): the domains the tenant publishes
  under, each with the addresses its wildcard record points at
  (`[{"domain":"apps.example.com","addresses":["203.0.113.10"]}]`). Each row has a
  **Verify** link: management resolves a random name under the domain through public
  resolvers and reports *The wildcard record points to the gateway*, *… points elsewhere:
  <addresses>*, or *No wildcard record found for this domain*. It is a check, not a
  gate: a domain can be saved before its record exists.
- **Hide non-existent domains** (`published_apps_hide_nonexistent`). On by default. A name
  under the tenant's application domains where nothing is published behaves like a
  published one: a browser is sent to the sign-in first, so nobody can tell from outside
  which names exist. After the sign-in the user sees *There is no application at this
  address*, and the activity log records *Non-existent application access*
  (`published_app.nonexistent_access`, Suspicious) with the user, the address and the
  browser; a token presented there by a script is recorded the same way. Off: such a name
  answers `404` at once and nothing is recorded.

Rules on the domains:

- On a **multi-tenant server** (Netzilo Cloud, and any self-hosted server with more
  than one account) every published address must be a name **under one of the tenant's
  application domains**; anything else is refused with `422` and the modal says *Not
  under an application domain*. On a single-account self-hosted server any address is
  allowed.
- An address is unique across the whole server, first come, first served, decided by
  the database the moment the application is saved (two tenants saving the same name at
  once: one wins, the other is told *already published by another account*). On Cloud
  every tenant publishes under the shared `netzilo.app`, so `grafana.netzilo.app` belongs
  to whichever tenant published it first; the availability check says *Unavailable* to
  everyone else. Choose distinctive labels (`grafana-acme.netzilo.app`).
- An application domain is unique across tenants too: a domain another tenant already
  uses, or a name under or above one (`apps.acme.com` next to their `acme.com`), is
  refused when the settings are saved (`412 … is used by another account`). The shared
  Cloud domain is the exception every tenant adds.
- Do not use the server's own domain, nor anything under the peer DNS domain
  (`netzilo.network`): names there are resolved inside every tunnel and would never reach
  the reverse proxy (§11.3).

Netzilo Cloud: add the domain `netzilo.app` with the address the wildcard resolves to
(`dig +short anything.netzilo.app`), and Verify shows the tick. Self-hosted: the
application domain given at install (§8), with the server's public IP, which the
installer prints as the next steps and writes into `CREDENTIALS`.

API: `PUT /api/accounts/{accountId}` carries these fields inside `settings` with every
other setting (`33-api-request-schemas.md`; the dashboard sends the whole settings object,
and so must you). `GET /api/published-apps/domains/check?domain=apps.example.com` is the
Verify link: `{"configured":true,"matches_gateway":true,"resolves_to":["203.0.113.10"]}`.

## 4. Publishing an application

**Network → Applications** (administrators). The table lists name, **Address**, target,
groups and an **Active** switch per row; filters All / Active / Inactive and by group; a
search box. **Add Application** opens a modal with four tabs, **Application** →
**Posture Checks** → **Restrictions** → **Name & Description**; **Continue** walks them in
that order and the two middle tabs may stay empty:

**Application**

| Field | Rule |
|---|---|
| **Address** | the label, with a picker of the tenant's application domains as suffix (`crm` + `.apps.example.com`), or **Custom address** for a full hostname. Lowercase FQDN, no `https://`, no path. As you type, the availability check answers: **Available** (and, once the DNS answer is in, *points to the gateway*, *but points elsewhere: <ip>* or *no DNS record yet*, none of which blocks saving), **Unavailable** — *This address is already published* (by this or any other tenant), **Invalid**, or **Not under an application domain** (§3). |
| **Target** | where the reverse proxy forwards to **through the user's private connection**: `http://` or `https://`, a host name or IP, an optional port, **no path**. Loopback, link-local and cloud-metadata addresses are refused; anything else is accepted here and judged at request time by the user's tunnel. A name is resolved by that tunnel (peer DNS, nameserver groups), so an internal name works when the user's DNS settings resolve it. |
| **Groups** | who may open it: the user must be in one of them (auto-groups and **All** count). Empty means nobody. |
| **Send the address as Host header** (`preserve_host`) | off by default: the target sees its own host name. On for applications that compare the `Host` header with the address they were published under. |
| **Forward the user's credential** (`forward_credential`) | off by default. On, the reverse proxy sends the signed-in user's token to the application as `Authorization: Bearer`, for applications that verify users with Netzilo themselves — an **AI Gateway** published this way (`27-ai-gateway.md` §5.3) identifies the caller from it. Leave it off for any other application: the token is the user's Netzilo credential. |
| **Trusted Proxies** (`trusted_proxies`) | empty by default. IPs and CIDRs, comma-separated in the dashboard (`203.0.113.10, 198.51.100.0/24`, IPv6 too), at most 64; a bare IP is stored as `/32` or `/128`; start–end ranges are refused. The outgoing addresses of web proxies that forward their users here and name each user (§6.1). |
| **Enable Application** | an application off is kept but not served (`404` at its address). |

**Posture Checks** (second tab): the account's posture checks the accessing device must
satisfy at the application's door, chosen as a policy's are (`posture_checks`, IDs) with
the same **All / Any** evaluation switch (`any_check_must_pass`, default false: every
check must pass). The Applications table shows the count per row, and a check named by an
application cannot be deleted while it is (the Posture Checks table lists the applications
using it, with *Go to Applications*). Enforced at every sign-in and re-check, §4.1.

**Restrictions** (third tab): the data-protection rules applied inside the application's
pages, §4.2.

**Name & Description**: a name, unique within the tenant, shown on the Applications page
and in the activity log; an optional description.

Activity (`34-event-catalogue.md`, *Administration*): **Application published**,
**Published application updated**, **Application unpublished**.

### 4.1 Posture checks at the door

The application's checks are judged **at the door** — at the sign-in, before a session
exists — against the device the browser runs on, which may or may not have the Netzilo
client. The checks on *policies* are a second, later judgement against the reverse-proxy
peer (§10.3). Management decides; the Workplace page only collects, the reverse proxy
only forwards.

| Evidence | Source | Rules it serves |
|---|---|---|
| OS and version, browser, public address | the sign-in request: client hints and User-Agent (Chrome and Edge give the real OS version; Firefox and Safari freeze macOS at 10.15 and Windows at 10.0), the connection | Operating System, Country & Region, Peer Network Range |
| the Netzilo extension | the extension in that browser answers the Workplace page; when it has a gateway session, its device id is checked against this user's **live** gateway sessions | Netzilo Extension |
| the Enterprise Browser | its own User-Agent (it names itself; nothing installed or asked); also satisfies Netzilo Extension | Enterprise Browser, Netzilo Extension |
| the device's posture | the Netzilo client on the device, asked by the Workplace page over its local socket (`localhost:41336`), answering the same posture it reports for its peer — Security Settings items, Virtual Device, Device Integrity, Enterprise Workspace, Registry / File / Process results. A Workspace answers for itself (it is the Workspace) whether or not it is registered as a peer | every endpoint item |

Facts to hold on to:

- **Without a Netzilo client on the device the endpoint items fail**, as for any browser.
  A client older than this feature answers nothing, so the same: the reason reads *Peer is
  not using Netzilo Enterprise Workspace* from a Workspace whose client is old.
- **Reported, not attested.** The device's posture is what the device says about itself,
  as a peer's metadata is; the page relays it unchanged. Accepted by design: the door
  judges the device on its own word, like management judges a connected peer.
- **Netzilo Gateway never passes at the door.** It is for policies admitting gateway
  browser sessions (`43-clientless-access-gateway.md` §3.4). On an application it refuses
  everybody.
- **Frozen for the session.** The 10-minute re-check re-presents the sign-in's evidence;
  a device that turns its firewall off after signing in is seen at the next sign-in
  (12 hours, or after a Workplace logout). A changed check or group is seen at the re-check.
- **All / Any** is between checks; within a check every item must pass, as on a policy.
- **Remediation.** When the extension alone stands between the user and the door
  (adding `is_netzilo_extension` would pass), the decision carries `remediation:
  "extension"` and the dialog shows *Additional Protection Required* (§5). Nothing else
  is offered: an admin fixes groups and checks, the user fixes the device.

**Activity** (`34-event-catalogue.md`), one event per decision:

| Event | Category | When | Meta |
|---|---|---|---|
| **Application access allowed** (`published_app.access_allowed`) | Access Control | a sign-in passed — once per sign-in; a re-check that still passes writes nothing | `domain`, `name`, `target`, `real_ip` (the **device's** public address, geolocated), `os`, `browser`, `api` for credential callers |
| **Application access denied by posture** (`published_app.access_denied`) | Policy Violation | a sign-in, or a re-check, failed a check | the same plus `check` (name) and `reason` (the item's string, `21-posture-checks.md` §5), `revalidation: true` on a re-check |
| **Application access denied: not admitted** (`published_app.access_not_admitted`) | Access Control | a signed-in user asked for an address none of their groups is admitted to, or where nothing is published | `domain`; plus the application's fields when one exists at that address |

Identical events from the same device within 5 minutes are stored once (the event store
de-duplicates). On a busy tenant the routine `workspace.app.started` and `peer.access.*`
rows bury these within minutes: filter **Activity → Events** by the code. The reverse
proxy's log has the same decisions with the request id (§10.1).

API: `POST /api/users/current/published-apps/access` is what the reverse proxy sends
(`33-api-request-schemas.md`): `host`, `browser`, `public_ip`, `device` (seed),
`extension`, `extension_device_id`, `enterprise_browser`, `endpoint` (the client's
posture JSON, ≤ 8 KB), `api`, `revalidation`. Useful to **reproduce a decision** with a
user's token and chosen evidence; the answer is `{allowed, app}` or `{allowed:false,
reason: not_admitted | posture, check, detail, remediation}`.

**How long until it works.** Management answers the reverse proxy's *is this name
published?* from a cache of 30 seconds, and the reverse proxy keeps its own answer for
30 seconds: a new address answers within a minute of saving; a disabled or deleted one
stops within the same window. The certificate is the other delay on self-hosted Let's
Encrypt installs: Caddy obtains it on the **first** visit, a few seconds during which the
first request may fail (§8.2).

API (`33-api-request-schemas.md` for the bodies):

```
GET    /api/published-apps                     the tenant's applications (administrators)
POST   /api/published-apps                     {name, description, domain, target, groups, enabled, preserve_host, forward_credential, posture_checks, any_check_must_pass, restrictions}
PUT    /api/published-apps/{appId}             same body; it replaces the application: a field left out is cleared (restrictions included)
DELETE /api/published-apps/{appId}
GET    /api/published-apps/check?domain=crm.apps.example.com[&except=<appId>]
                                               {available, reason: taken|invalid|domain, dns:{resolves_to, matches_gateway, configured}}
GET    /api/users/current/published-apps/host?host=crm.apps.example.com
                                               {"published": bool}: is this one of the caller's applications;
                                               what the sign-in page asks before it hands over the token
GET    /api/users/current/published-apps       always [] (kept for older clients; no Workplace lists applications)
GET    /api/published-apps/exists?domain=      no token: {"published": bool}; what the reverse proxy asks
```

`except` names the application being edited so its own address counts as available.
Duplicates answer `412`: *an application named "…" already exists* or *… is already
published* (by another tenant: *… by another account*).

**Access is two decisions.** The application's groups decide who may *open* it. The
user's **policies** decide whether their tunnel *reaches* the target: the target's
network must be a route distributed to a group the user is in, allowed by a policy whose
source is one of the user's groups, and the policy's posture checks must pass for the
user's reverse-proxy peer (§10.3). A user admitted to the application whose policies do
not reach the target sees **Access Failed** (§11.3). Nothing about the reverse proxy
widens what a policy allows.

### 4.2 Restrictions in the application's pages

Restrictions protect what an application shows, inside its own pages, in any browser,
with nothing installed: the kinds of rules a profile gives the Netzilo browser extension
for web domains (`26-profiles-secure-workplace.md`), set per application. The reverse
proxy places a small script in each HTML page it serves and the script enforces them.
Nothing else of the traffic is read or changed: no content filtering at the proxy, no
inspection of API calls, uploads or downloads on the wire.

**The tab** (**Restrictions**, third in the modal) shows one card per restriction with
**ON** / **OFF**; Redact, Watermark, Downloads, Uploads and Block URLs open a dialog,
Clipboard, Printing and Gray Border toggle with a click. Saved with the application.

| Card | JSON (`restrictions`) | What it does in the page |
|---|---|---|
| **Redact Data** | `redact: [{regex, mask_with, show_last}]` | masks displayed text that matches: `\b4[0-9]{15}\b`, `••••`, `4` → `•••• 1111`. Never form fields, `contenteditable`, code editors (Monaco, Ace, CodeMirror, xterm, ProseMirror), SVG or canvas: a value the user edits and saves is never changed. Matches in text nodes longer than 20 000 characters are not masked |
| **Add Watermark** | `watermark_text`, `watermark_type: sparse \| dense` | text over every page: sparse = five marks, dense = a tiled, rotated pattern. `%netzilo.username%` (the user's name from the identity provider), `%netzilo.ip%` and `%netzilo.externalip%` (public address at sign-in), `%netzilo.region%` / `%netzilo.country%` (by geolocation), `%netzilo.os%`, `%netzilo.osversion%`, `%netzilo.browser%`, `%netzilo.browserversion%` and, with the extension, `%netzilo.deviceid%` / `%netzilo.clientversion%` are filled by management per user in the access answer (the full list: `26-profiles-secure-workplace.md` §5c); `%date%`, `%time%`, `%newline%` by the page (local time, refreshed every minute). Drawn as generated content: not selectable, not copied, not found by the browser's search, hidden from screen readers |
| **Restrict Clipboard** | `restrict_clipboard` | copy, cut and drags that carry data (selected text, images, links) are blocked before the application's own handlers; `navigator.clipboard.write/writeText` resolve without writing. Paste stays allowed; drags of the application's own items (board cards, columns) carry no data and keep working |
| **Restrict Printing** | `restrict_printing` | print media shows *Printing is restricted by your organization.*; Ctrl/Cmd+P is prevented (the application still sees the key); Ctrl/Cmd+Shift+P (command palettes) untouched |
| **Restrict Downloads** | `restrict_downloads: ["all"]` or patterns | a *download* is a link with the `download` attribute, a navigation the browser marks as a download, a `blob:`/`data:` address the page builds, the save-file picker, or a link to the application's own origin whose **path** ends in `.pdf .zip .7z .rar .gz .tgz .tar .bz2 .xz .exe .msi .dmg .pkg .deb .rpm .apk .ipa .iso .doc(x/m) .xls(x/m) .ppt(x) .csv .tsv .rtf .odt .ods .odp .psd .parquet`. `all` blocks those; a pattern blocks those whose file name or address matches. Links to pages, same-page (SPA) navigations and links to other sites are never blocked |
| **Restrict Uploads** | `restrict_uploads: ["all"]` or patterns on the **file name** | file fields (`input` and `change`, also inside open shadow roots), drop, paste of files, `fetch`/`XMLHttpRequest`/`sendBeacon` bodies that are a `File` or a `FormData` holding one, and the open-file picker. A blocked `fetch` rejects like a network error; a blocked XHR is re-sent to `/.netzilo/dlp/blocked`, which answers `403`, so libraries waiting for `loadend` finish |
| **Block URLs** | `block_urls: [patterns]` | patterns on the full absolute address of a page of the application. Opened directly: loading stops, *Access restricted* with **Go back**. Inside a single-page application (`pushState`/`replaceState`, back/forward, hash changes) the cover appears synchronously and the page behind is inert; it lifts when the address is allowed again. Links and `window.open` to a blocked address do nothing |
| **Show Gray Border** | `show_gray_border` | a 4 px gray frame around protected pages |

**Patterns** are JavaScript regular expressions as the browser evaluates them, not RE2.
Download, upload and URL patterns are case-insensitive; redaction patterns are
case-sensitive unless written `/pattern/i` (the `/…/flags` form is accepted, flags
`imsu`; `\p{…}` gets the `u` flag automatically). `all` or `any` means everything. The
dashboard refuses a pattern the browser cannot compile and one with a nested quantifier
(`(a+)+`, `(\w+\s?)+`), which can hang a tab: *Not a valid pattern*, **Save** disabled.
Management does not compile them (the page does); through the API an uncompilable or
nested pattern is accepted and then **skipped in the page** with a console warning, so
validate before sending. Limits (`422` otherwise): 50 entries per list, 512 characters per
pattern, a `mask_with` of 1–16 characters on every redaction rule, `show_last` 0–64,
watermark 200 characters, type `sparse` or `dense` (default `sparse`). Blank entries are
dropped; an object with nothing set is dropped (the application has no restrictions).

**API.** `restrictions` is part of the application body (§4): `PUT` replaces it, so
always send the current object back. Example:

```json
"restrictions": {
  "watermark_text": "Confidential %netzilo.username% %date% %time%",
  "watermark_type": "sparse",
  "restrict_clipboard": true,
  "restrict_printing": true,
  "restrict_downloads": ["all"],
  "restrict_uploads": ["\\.(exe|zip)$"],
  "block_urls": ["/admin/"],
  "redact": [{"regex": "\\b4[0-9]{15}\\b", "mask_with": "••••", "show_last": 4}],
  "show_gray_border": true
}
```

`GET /api/published-apps` returns it for administrators. Regular users never see it in
their list (§4); the reverse proxy reads the personalised copy from the access answer
(`POST /api/users/current/published-apps/access`, `app.restrictions`), at sign-in and at
every re-check.

**How it is applied.**

- Only for an application whose `restrictions` restrict something, only for browser
  sessions signed in at the Workplace, only for page navigations (`Sec-Fetch-Dest`
  `document`/`iframe`/`frame`; without fetch metadata, a GET with
  `Upgrade-Insecure-Requests: 1`, `Accept: text/html` and no `X-Requested-With`). XHR,
  `fetch`, HTML fragments, assets, WebSockets and SSE pass untouched. Credential
  callers (§6) never get it.
- **Extension and Enterprise Browser users get it too.** The extension enforces its
  profiles' domain rules, not an application's restrictions; both apply.
- The tag (a JSON policy block and `<script src="/.netzilo/dlp/netzilo.js?v=<hash>">`) goes
  at the **end of the head**, before a `<meta http-equiv="Content-Security-Policy">` if the
  head has one; on a page without an explicit head, before its first element. Frameworks
  that hydrate the whole document (React) tolerate it there. Script, icons
  (`/.netzilo/dlp/img/`) and reports (`/.netzilo/dlp/event`) are served from the
  application's own address; the script is the same for everyone and cached a year under
  its versioned address. The policy block names nobody: only the watermark text, as the
  administrator wrote it, carries personal data.
- The decision is taken on the first bytes **before any header leaves**: a page that
  cannot be tagged safely goes out byte for byte with its own headers. A tagged page loses
  `Content-Length`, `ETag` and `Last-Modified`, gets `Cache-Control: private, no-cache`
  (`private, no-store` when the application sent `no-store`), and the request to the
  target is sent unconditional (no `If-None-Match`/`If-Modified-Since`) and asks for gzip
  only; a gzip page is decoded, tagged and compressed again. When the page declares its
  charset only in a meta tag, the header gets it too.
- **CSP.** Each policy of the application (`,`-joined ones separately, report-only
  included) is extended by exactly the three paths:
  `script-src[-elem] <origin>/.netzilo/dlp/netzilo.js`, `connect-src <origin>/.netzilo/dlp/`,
  `img-src <origin>/.netzilo/dlp/img/`; under `'strict-dynamic'` the script is admitted by a
  nonce instead. Directives that already allow `'self'`/`https:`/`*` are left alone. A
  page whose enforced policy says `script-src 'none'` or `sandbox` without
  `allow-scripts` is served unchanged, unrestricted.
- **Changes** reach users without a new sign-in: saving changes the application's version,
  the reverse proxy's watcher (§9) makes sessions re-read it, and the next page the user
  opens has the new policy — measured 13–26 seconds, within a minute. An open page keeps
  its policy until reloaded.
- Same-origin frames that load no page of their own (`about:blank`, `srcdoc`, `blob:`)
  get the clipboard, print, download and upload listeners from their parent.

**Coverage.** Every 5 minutes the reverse proxy logs, per protected application,
`gateway: page restrictions at <address>: N page(s) covered, passed through: <reason>=<n> …`
(§10.1). Reasons: `not-html`, `status`, `attachment`, `range`, `api-session` (expected);
`csp-none`, `csp-sandbox` (the application forbids scripts); `encoded` (a compression other
than gzip, or a broken gzip body); `charset`, `xhtml` (UTF-16/32 or NUL bytes, XHTML);
`slow` (no usable start of the page within 2 seconds); `no-head` (no place found in the
first 64 KB); `empty`. Persistent `slow`, `no-head` or `encoded` mean real pages run
without restrictions: escalate with the application name and the line.

**Activity** (`34-event-catalogue.md`): the extension's own browser events, recorded as
the user, with `source: gateway`, `application`, `domain`, `peer` = the browser as signed
in (*Chrome 130 on macOS 15.1*) and `url` = the page's address without query or fragment
(an address outside the application is replaced by its root). The dashboard reads them as
*Blocked downloading statement.pdf on https://crm.apps.example.com/accounts from Chrome 130
on macOS 15.1*.

| Event | Code | Meta |
|---|---|---|
| Copy/Paste blocked | `browser.data.clipboard.blocked` (87) | `url` |
| Printing blocked | `browser.data.print.blocked` (86) | `url` |
| Sensitive data redacted | `browser.data.redacted` (85) | `pattern`; once per rule per page |
| Download blocked | `browser.download.file` (74) | `file` when known |
| Upload blocked | `browser.upload.file` (110) | `file` |
| Blocked URL | `browser.url.blocked` (84) | `pattern` |

The page reports at most 30 events a minute, the reverse proxy relays at most 60 a minute
per session; reports go to the reverse proxy same-origin with the session cookie, and it
records them with management with the user's own credential. A page script can report
what did not happen: these events are the browser's word, as the extension's are.

**Limits — say them plainly.** In-page enforcement deters and records; a user who controls
the browser can disable the script with developer tools. Screenshots and screen sharing
are not prevented (that needs the Enterprise Browser or the Workspace, required with a
posture check, §4.1). Not covered: downloads the server starts without a link the page
sees (a form post that answers with a file, a redirect), pages a service worker serves
from its own cache, the page answering a form `POST`, frames from other sites, and
credential callers. There is no temporary-exception button as in the extension.

### 4.3 Decoy applications

A published address can lead to a decoy instead of an application:

1. Publish an application whose **Target** is an IP address the users it admits may not
   reach under the policies. An address, not a peer's name: the name of a peer a user may
   not reach does not resolve in that user's tunnel.
2. Choose decoys in the **Decoy** tab (`decoys`) of a policy whose sources include those
   users' groups (`20-policies-access-control.md` §2, `57-decoys.md`); a web decoy (one with
   an HTTP service on the application's port) answers the users' browsers.

Opening it records *Decoy accessed* (`peer.access.decoy`) for the user's reverse-proxy peer
and marks that peer, not the user's devices, as having accessed decoys; a **Decoy Access**
check set to Block (`21-posture-checks.md` §1) on the policies to the real applications
then shuts that peer out.

## 5. What users see

- **Workplace:** published applications are not listed. Users open an application at its
  address: a link the administrator shares, or a bookmark added to an Enterprise Browser
  Extension profile (`26-profiles-secure-workplace.md`), which the Workplace shows as a tile
  with an **Online** / **Offline** pill (`47-agentic-access-workplace.md` §8.1).
- **First open, or after 12 hours:** the Workplace's sign-in dialog, the same look as the
  usual login: *Logging in* while the tunnel comes up (a few seconds; 10 to 20 the first
  time in an hour while the user's peer registers), *Login complete*, then the page.
  A user not signed in at the Workplace signs in there first and is brought back.
- **Access Denied** — *Your account is not allowed to open <address>.* — with **Logout**:
  the user is not in the application's groups (§4), or the switch is off. The user's
  administrator decides; nothing on the user's side changes it.
- **Access Denied** — *Access to <address> was denied because posture check <name>
  failed. Reason: <reason>* — with **Logout**: admitted, but the device failed one of the
  application's checks (§4.1). The reason is the item's own string (`21-posture-checks.md`
  §5), for example *Peer is not using Netzilo Enterprise Workspace*.
- **Additional Protection Required** — *<address> requires the Netzilo browser extension
  in order to continue* — with **Install the extension** or **Connect**, and **Logout**:
  the extension alone is missing in this browser, or an installed one follows another
  server. The dialog asks the extension to connect, keeps asking every two seconds, and
  opens the application again when it answers; an old extension that ignores the request
  is connected from its own popup. Shown only when the extension is what is missing — the
  dialog never blocks a sign-in on the extension when the application does not require it.
- **Access Failed** — *<address> took too long to answer* or *<address> did not answer* —
  with **Logout**: signed in and admitted, but the application could not be reached
  through the user's connection (§11.3).
- **Sign-in is no longer valid. Open the application again.** — the sign-in link was
  older than 10 minutes or used twice; opening the application again starts a fresh one.
- **Signing out:** the Workplace's **Logout** ends the Workplace session and, in the
  same browser, every published application's session of that user (the reverse proxy is
  told before the token is revoked); the applications ask for a sign-in again at once.
  `https://<address>/.netzilo/logout` ends the session on that one address and returns
  to the Workplace. A session that is not signed out ends at its 12-hour cap, or within
  10 minutes of the token being refused by management.
- A user with the Netzilo client installed uses published applications exactly the same
  way: the browser goes to the published address, and the reverse proxy, not the client,
  carries the request.
- Mobile browsers work the same; nothing is installed.
- **Restricted applications (§4.2):** a watermark and a gray border may be drawn, matched
  data shows masked, and a blocked action shows a Netzilo notice at the bottom right for
  ten seconds: *Your organization restricts copying and dragging content from this
  application.*, *… printing this content.*, *… downloading files from this application.*,
  *… uploading files to this application.*, *… access to this address.*, and, the first
  time something is masked on a page, *… viewing sensitive data on this application.* A
  blocked address shows *Access restricted* with **Go back**.

The Workplace page itself is not required after the sign-in: the cookie on the
application's address carries the session, and a bookmark to the application works.

## 6. Non-interactive access: scripts and services

A script, a monitoring job or a service calls a published application without a browser
by presenting a Netzilo credential on every request:

```bash
curl https://grafana.apps.example.com/api/health \
  -H "Authorization: Bearer nzl_…"        # the user's personal access token, or an identity-provider token
```

- The credential is read from `Proxy-Authorization: Bearer <token>` first, then from
  `Authorization: Bearer <token>` (the form AI agents and SDKs send; `x-api-key` is **not**
  a credential). A credential taken from `Authorization` is consumed and the application
  receives no `Authorization` header; one taken from `Proxy-Authorization` leaves the
  application's own `Authorization` header untouched. `Proxy-Authorization` is dropped as
  hop-by-hop by a TLS-terminating proxy in front (Caddy on self-hosted, most ingress
  controllers), so behind one only `Authorization` works and the application cannot get
  a bearer of its own on the same request.
- `X-Netzilo-Bearer`, which earlier releases read, is **no longer a credential**: it is
  stripped (in every spelling) and the request is treated as unauthenticated. Scripts
  still sending it get `401` and must switch to `Authorization: Bearer`.
- An **AI Gateway** published this way (`27-ai-gateway.md` §5.3) receives the user's own
  token as `Authorization: Bearer` when **Forward the user's credential** is on (§4), and
  identifies the caller from it; with it off the gateway sees no credential and refuses.
- A failed **POST** gets the reverse proxy's HTML error page, while a **GET** gets the JSON
  below: test a published API with a GET first (for an AI gateway, `GET /v1/models`),
  then the real call.
- The credential is checked with management like a browser sign-in, and the caller must
  be admitted to the application. The token's owner is the user the application sees.
  Requests share one tunnel with that user's browsers at the same address on the same
  operating system, as far as the client names one (§1).
- Answers are JSON, whatever the `Accept` header says: `401 credential refused`,
  `403 not allowed to open this application`, `404 There is no application at this
  address`, `429 too many attempts` (20 refused credentials from one address in
  5 minutes block that address for 5 minutes, shared with browser sign-ins),
  `503 the credential could not be checked` (management unreachable) or a `503` with
  `Retry-After` while the tunnel is not up yet. Every answer carries `X-Request-Id`
  and the JSON a `request_id`, the value to search the log for (§10.1).
- Create the token as the user who should be seen by the application (**Team → Users**,
  or an **Agent** for a service account; `25-users-groups-and-account-settings.md`), with
  an expiry that matches the job. A token reaches every application its owner is
  admitted to, from anywhere, with no browser posture in the way: treat it like a
  password.

### 6.1 Through a forwarding web proxy

A customer's web proxy (Squid, Zscaler, Netskope, Skyhigh, Broadcom ProxySG) already
authenticates its users and decrypts their HTTPS. It can send them to a published
application — typically an **AI Gateway**, with the provider hosts rewritten to it
(`27-ai-gateway.md` §5.5) — and name each user, so the application sees that user with
nothing installed or configured on the devices.

What the proxy sends on every request:

| Header | Value |
|---|---|
| `Authorization` | `Bearer <token>` of a **service user** (an Agent) of the account: the proxy's own credential |
| `X-Authenticated-User` | the email address of the user the proxy authenticated |

Setup (API or dashboard):

1. A service user with role **Admin** (it creates the users' tokens) and a token for it
   (`25-users-groups-and-account-settings.md`). The token's **name** names the users'
   tunnels and PATs, so give it a recognizable one (`Skyhigh Prod`).
2. The proxy's outgoing addresses in the application's **Trusted Proxies** (§4;
   `trusted_proxies` on `PUT /api/published-apps/{id}`, which replaces the whole
   application: send every field).
3. The users exist with role **User**, the email the proxy sends, and are in the
   application's groups (and, for an AI gateway, in a gateway filter). With one identity
   provider behind both the proxy and Netzilo, users synced into Netzilo carry the same
   address. Users who never reached Netzilo are refused.
4. The proxy inserts the two headers (Squid: `27` §5.5).

How the reverse proxy decides, per request:

1. **The credential.** `Authorization: Bearer` must verify, and its user must be a
   service user. The reverse proxy asks management with that token (`GET
   /api/users/current`, or the account's service users from a management without it; the
   published applications, for this address's `trusted_proxies`; the token's own name,
   once) and keeps the answer for the
   revalidation interval (10 minutes), or until the application changes (its version,
   watched every 10 seconds, §9); a refused token is remembered for 30 seconds.
2. **The address.** The client address (the connection's, or the last `X-Forwarded-For`
   hop added by a front door listed in `--publish-trusted-proxies`, §9) must fall in the
   application's **Trusted Proxies**. Otherwise the header is ignored and the request is
   the token's own: the service user is normally in none of the application's groups, so
   `403 not allowed to open this application`.
3. **The user.** The email is looked up with `GET /api/users?email=<address>`
   (case-insensitive), one user at a time, and kept for 10 minutes (an unknown address for
   1 minute, so a user just synced is found soon). A user blocked or deleted meanwhile is
   refused by their own PAT's revalidation. No match, a blocked user, or two users with
   the address: `403 unknown user`. A role other
   than **User** (Admin, Owner): `403 this user cannot be served through a proxy` —
   management makes PATs for regular users only.
4. **The user's PAT.** The reverse proxy makes one for the user with the service token
   (`POST /api/users/{id}/tokens`, 365 days, the longest management allows), named like
   the proxy's token, and renews it in its last day. Management gives a token's value only
   when it is made, so the reverse proxy keeps it in `<--data-dir>/proxy-pats.json` (readable
   by the gateway's own user only) and reuses it while management still lists that token (`GET
   /api/users/{id}/tokens`, matched by its hash and by the service user that created it).
   Without a writable data directory a restart makes a new one (`a forwarding proxy's
   user's PAT not kept`). A user's own token of the same name is never used.
5. **As the user.** From here it is §6 with that PAT: admission by groups, the
   application's posture checks, the user's tunnel, the identity headers to the target,
   the PAT itself when **Forward the user's credential** is on.

Answers: `401 credential refused` (the proxy's token), `403 a trusted proxy must name the
user in X-Authenticated-User` (the service token from a trusted address without the
header), the two `403` of step 3, `403 not allowed to open this application`, `503 the
user's credential is being renewed` (the user's PAT was deleted: the next request makes a
new one), `503 the user's credential could not be prepared` (management did not answer).

Rules worth knowing:

- `X-Authenticated-User` is stripped at every door, in every spelling, and never reaches
  the application; a regular user's own token with the header is that user, never the one
  named.
- An address a trusted proxy authenticated from in the last 10 minutes is exempt from the
  per-address failure budget (20 refusals → 5 minutes blocked, §6): one user's bad request
  must not lock out everyone behind the proxy. Refusals of a named user never count.
- The same token and user lookups serve the AI gateway's own public door, where a proxy
  can name users with no reverse proxy in between (`27-ai-gateway.md` §5.6): no tunnel,
  no token made, admins and owners allowed, no device.
- Each user gets a tunnel per proxy, apart from their own: it registers as
  `vp-<token name>-RPROXY` (lowercase, dashes; `Skyhigh Prod` → `vp-skyhigh-prod-RPROXY`),
  owned by the user (§10.3). An AI gateway behind the application identifies the user
  from that tunnel's address, as for any published caller.
- The service token is an administrator's credential of the account held in the proxy's
  configuration: it works against the management API from anywhere, not only from the
  trusted addresses. Trust the proxy operator accordingly, and rotate it as any Admin
  token (a new token's name renames the tunnels and PATs made from then on).
- Capacity: one tunnel per user behind the proxy counts against `--max-sessions` (§9,
  §10.5).

## 7. Where the reverse proxy runs

| Deployment | Front door | Reverse proxy | Sign-in at |
|---|---|---|---|
| **Netzilo Cloud** | `*.netzilo.app`, TLS managed | provided | `https://go.netzilo.com` |
| **Self-hosted, compose** (on-prem one-liner, AWS and Azure images) | Caddy on `443`, a `*.<application domain>` site | the `reverse-proxy` container, plain HTTP on the compose network (`8444`), Caddy trusted as the proxy in front | `https://<server domain>` |
| **Kubernetes** | the ingress controller, a wildcard certificate for the domain | its own Deployment behind a ClusterIP service; the pod network trusted | the dashboard's address |

The reverse proxy is **not the gateway**: two containers, two images, two purposes. The
`gateway` container (`43-clientless-access-gateway.md`) serves browsers that carry the
extension, on `8443`; the `reverse-proxy` container serves published applications behind
the front door on `443`. Both run in the same *shared mode* (no peer of their own; every
session is a guest peer of its user) and both talk to management inside the stack.

Where a proxy terminates TLS in front of it, the reverse proxy believes that proxy's
`X-Forwarded-For` and `X-Forwarded-Proto` (`--publish-trusted-proxies`, §9), so users'
real addresses reach management (§10.3). The reverse proxy cuts a slow, unauthenticated
request body after 30 seconds; a proxy in front holds the client connection itself. On
the self-hosted Caddy **do not** add a total body timeout (`read_body`): Caddy's timeouts
apply to the whole server, and the Signal and management streams it also carries are
request bodies that never end, so every client would be cut off. Its idle timeout
(`read_body_idle`) already ends a body that stalls; keep it above the clients' 1-minute
heartbeat (`02-server-operations.md` §24.2).

## 8. Self-hosted installation

### 8.1 A new install

Give the installer an **application domain**; it installs the `reverse-proxy` container
and Caddy's site for it. The domain must differ from the server's domain (use a subdomain,
`apps.<server domain>`, or any other domain you control) and must not be under
`netzilo.network`.

| Path | Where |
|---|---|
| On-prem one-liner | the prompt *Published applications domain (optional)*, or `NETZILO_APPS_DOMAIN=apps.example.com` in the env file of `01-server-install.md` §1.3; with a provided certificate that lacks `*.apps.example.com`, also `NETZILO_APPS_CERT_FILE` / `NETZILO_APPS_KEY_FILE` |
| AWS CloudFormation | parameter **Published applications domain** (`NetziloAppsDomain`) |
| Azure managed application | **Published applications domain (optional)** on the Basics page |
| Engine directly (`01-server-install.md` §5) | `NETZILO_APPS_DOMAIN`, and for a provided certificate `NETZILO_APPS_CERT_DIR` (a folder with `fullchain.pem` and `privkey.pem` for the wildcard) |

Before or right after the install, create the wildcard record `*.apps.example.com → <the
server's public IP>`. The installer warns when it does not resolve yet and continues.
After the first login: **Settings → Permissions → Allow published applications**, add the
domain with the server's IP, then **Network → Applications**. The install's `CREDENTIALS`
file ends with these three steps.

The installer refuses the server's own domain and anything under `netzilo.network`, and
installs **without** published applications (a warning, the rest proceeds) when the
`net-reverse-proxy` image cannot be pulled or loaded, or when a provided certificate does
not cover the wildcard and none was given for it. A plain-HTTP install (`use-ip`) never
has them.

Containers: eleven with the reverse proxy (`02-server-operations.md` §2); the offline
image set gains `netzilo-reverse-proxy.tar.gz`, optional. Nothing new in the firewall.

### 8.2 Certificates for the application names

| TLS mode at install | What serves `*.apps.example.com` |
|---|---|
| Let's Encrypt (default) | Caddy **on-demand TLS**: a certificate per published name, obtained on that name's first visit. Before issuing, Caddy asks the reverse proxy (`/tls-ask`) whether management publishes the name, so only real applications ever get one; an unpublished name gets a TLS error, not a certificate. The first visit of a new application can take a few seconds and may fail once while the certificate is being issued. Rate limits are Let's Encrypt's per name; a wildcard is not used (HTTP-01 cannot issue one). |
| Self-signed | the installer adds `*.apps.example.com` to the certificate's names. Browsers trust it only where the certificate is installed (`01-server-install.md`). |
| Provided | used as is when it covers `*.apps.example.com` (the installer checks the names); otherwise a second certificate for the wildcard through `NETZILO_APPS_CERT_FILE` / `NETZILO_APPS_KEY_FILE` (one-liner) or `NETZILO_APPS_CERT_DIR` (engine), mounted for Caddy at `/data/caddy/apps-certificates/`. Rotate it like the main one (`02-server-operations.md` §8.2, the same folder). |

### 8.3 Adding published applications to a server installed without them

For a server installed before September 2026, or installed without an application
domain. Management and the dashboard must already be a release with published
applications (§2), else upgrade them first (`02-server-operations.md` §4.2).

**On a server installed with the on-prem one-liner**, one command adds them, once the
check of `02-server-operations.md` §4.10 says the published script has the component
commands:

```bash
curl -fsSL https://pkg.netzilo.com/download/install-netzilo.sh | sudo bash -s -- install reverse-proxy
```

It asks for the applications domain, refuses the server's own domain and
`netzilo.network`, checks the wildcard DNS, reuses the server's certificate when it covers
the wildcard, asks for a second certificate and key when it does not (Let's Encrypt
servers need none), validates the new Caddyfile before the running Caddy sees it, and
ends with the dashboard steps. Everything it does and what stops it: `02-server-operations.md`
§4.10. The same command reinstalls a broken reverse proxy, keeping its domain and data.
Then the gates below and **Settings → Permissions**.

**Anywhere else** (AWS and Azure image servers, or a published one-liner without the
component commands), the reverse proxy joins in place with the procedure below. Never
re-run the installer for it: that wipes the server (`01-server-install.md` §1.4, §8).
Needs a server shell. Let's Encrypt installs only; for a provided certificate the wildcard
must be in it, or add the second certificate as §8.2 and use `tls /data/caddy/apps-certificates/fullchain.pem /data/caddy/apps-certificates/privkey.pem` in place of the `tls { on_demand }` block below.

```bash
C=/opt/netzilo            # /opt/netzilo/run on AWS and Azure images
APPS=apps.example.com     # the application domain; *.apps.example.com -> this server
SRV=$(sudo awk -F= '/^NETBIRD_DOMAIN=/{print $2}' /opt/netzilo/netzilo-state.env)
cd "$C" && sudo cp docker-compose.yml docker-compose.yml.bak-$(date +%F) && sudo cp Caddyfile Caddyfile.bak-$(date +%F)
grep -q 'reverse-proxy:' docker-compose.yml && echo "already present" || echo "adding"
```

Gate 0: the wildcard resolves here, and the image pulls:

```bash
dig +short "nz-check.$APPS" A          # the server's public IP
sudo docker pull ghcr.io/netzilo/net-reverse-proxy:latest
```

Add the service (before the top-level `volumes:` line) and its volume. Keep the
indentation exactly; the network subnet is the installer's `172.20.0.0/24`:

```yaml
  reverse-proxy:
    image: ghcr.io/netzilo/net-reverse-proxy:latest
    container_name: reverse-proxy
    restart: unless-stopped
    cap_drop:
      - ALL
    security_opt:
      - 'no-new-privileges:true'
    networks:
      - netzilo
    depends_on:
      - management
    volumes:
      - /etc/ssl/certs:/etc/ssl/certs:ro
      - netzilo_reverse_proxy:/var/lib/netzilo-reverse-proxy
    command: [
      "run",
      "--management-url", "http://management:80",
      "--listen", "127.0.0.1:8443",
      "--egress", "off",
      "--publish-listen", ":8444",
      "--publish-tls", "none",
      "--publish-trusted-proxies", "172.20.0.0/24",
      "--workplace-url", "https://<server domain>",
      "--admin-listen", ":9090",
      "--idle-timeout", "60m",
      "--data-dir", "/var/lib/netzilo-reverse-proxy",
      "--log-file", "console",
      "--log-level", "info"
    ]
```

```yaml
volumes:
  netzilo_reverse_proxy:
```

If the compose file has an `extra_hosts:` block on the `gateway` service (installs whose
domain resolves to a private address), copy it onto `reverse-proxy` too.

**`--workplace-url` also carries the gateway sign-in.** On every published hostname the
reverse proxy answers the OAuth sign-in metadata at `/.well-known/oauth-authorization-server`
(and the same under `/anthropic`, for Claude Desktop) and the endpoints under the
reserved prefix `/.netzilo/oauth2/`; an application's own paths are untouched. That is
how an MCP connector or Claude Desktop signs in through a published AI gateway
(`27-ai-gateway.md` §5.3, `46` §6). The sign-in page is a redirect to
`<workplace>/api/mcp/oauth2/…`, so the value of `--workplace-url` (the installers and the
chart set it) must be a host that routes `/api/*` to management — the server's own
domain does; a bare dashboard host that serves no `/api/*` does not.

In the `Caddyfile`, add to the global options block (the first `{ … }`):

```
  on_demand_tls {
    ask http://reverse-proxy:9090/tls-ask
  }
```

and a site at the end:

```
*.apps.example.com:443 {
    tls {
        on_demand
    }
    reverse_proxy reverse-proxy:8444
}
```

Apply and gate:

```bash
sudo docker compose config -q
sudo docker run --rm -v "$C/Caddyfile":/etc/caddy/Caddyfile:ro "$(sudo docker inspect caddy --format '{{.Config.Image}}')" \
  caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile | tail -1   # Gate 0b: "Valid configuration" (provided-certificate servers: add the certificate mounts from the caddy service)
sudo docker compose up -d reverse-proxy && sudo docker compose restart caddy
sudo docker compose logs --tail=20 reverse-proxy | grep 'publishing on'          # Gate 1: "publishing on [::]:8444"
sudo docker exec caddy wget -qS -O /dev/null "http://reverse-proxy:9090/tls-ask?domain=nz-check.$APPS" 2>&1 | head -1   # Gate 2: "HTTP/1.1 404" — Caddy reaches the reverse proxy
```

Gate 2 is Caddy asking the reverse proxy about a name nobody publishes, which is the
request on-demand TLS makes before issuing. It does not test DNS or the certificate. On a
**provided-certificate** server, one more request does: `curl -sS -o /dev/null -w
'%{http_code}\n' -H 'Accept: application/json' "https://nz-check.$APPS/"` returns `404`
over the wildcard certificate; `000` or a TLS error means the wildcard record or the
certificate (§11.3). On a **Let's Encrypt** server that request fails its TLS handshake by
design (an unpublished name never gets a certificate, §8.2), so the end-to-end proof is
the first published application: publish one, then §11.1. Then **Settings →
Permissions**: the switch and the domain with the server's IP. Rollback: restore the two
`.bak-` files, `sudo docker compose up -d --remove-orphans && sudo docker compose restart caddy`.
A reverse proxy added by `install reverse-proxy` rolls back from the folder that command
printed (`02-server-operations.md` §4.10.2, case 1), which also holds the Caddyfile and
the `apps-certs/` it staged.

### 8.4 Kubernetes

On Red Hat OpenShift the `net-reverse-proxy` chart deploys it when the install has an
applications domain (`53-openshift-install.md` §6.7).

The reverse proxy is its own Deployment with a data volume, a ClusterIP service on its
publish port, an Ingress for `*.<domain>` with a wildcard certificate (DNS-01 through the
DNS provider, since HTTP-01 cannot issue a wildcard), and the arguments of §8.3 with
`--publish-trusted-proxies` set to the pod network and `--workplace-url` to the
dashboard's address. One replica: sessions live in memory. Give the ingress unlimited
request bodies, long read timeouts and no buffering, or uploads and streaming
applications suffer.

## 9. Configuration reference

The binary is the gateway's; these are the reverse-proxy options (the rest as
`43-clientless-access-gateway.md` §9).

| Option | Default | Meaning |
|---|---|---|
| `--publish-listen` | off | the address serving published applications; empty disables the mode |
| `--publish-tls` | `acme` | `acme`: obtains a certificate per published name itself; `file`: the proxy's own `--tls-cert`/`--tls-cert-dir`; `none`: a TLS-terminating proxy in front (the compose and Kubernetes layouts) |
| `--publish-http` | off | with `acme`: a plain-HTTP address for ACME challenges and the redirect to HTTPS |
| `--publish-acme-email`, `--publish-acme-directory` | — | ACME account and directory with `acme` |
| `--publish-trusted-proxies` | none | CIDRs of the proxy in front whose `X-Forwarded-For`/`-Proto` are believed. Only that proxy: any host listed may state a browser address. Not the place for a customer's web proxy: those go in an application's **Trusted Proxies** (§6.1), compared with the address this option yields |
| `--workplace-url` | the management URL | where users sign in; on a self-hosted server the server's own domain, on Cloud the dashboard. A wrong value refuses every sign-in with *The sign-in did not come from the Workplace* |
| `--publish-session-max-age` | `12h` | longest a sign-in on one address lasts before the user signs in again |
| `--revalidate` | `10m` | how often a session's admission is re-read from management; also the interval at which a session is re-admitted (groups, checks, token) when nothing else prompts it |
| `--idle-timeout` | `60m` | a user's tunnel stops after this long without traffic |
| `--max-sessions` | `2000` | sessions (tunnels) at once |
| `--listen 127.0.0.1:8443 --egress off` | — | the forward-proxy listener the binary always has, parked on loopback with no egress: the reverse proxy serves nothing else |
| `--data-dir` | | keeps each user's peer identity (§10.3) and the peer-name counter across restarts; on a volume |
| `--admin-listen` | `127.0.0.1:9090` | `/healthz`, `/readyz`, and `/tls-ask?domain=` (200 for a published name, 404 otherwise; Caddy's on-demand TLS asks it) |

Fixed: 32 web sessions per user (the oldest goes), 256 connections per client address
(a proxy in front is exempt), 30 seconds to send a request body before sign-in, 20 refused
credentials per address in 5 minutes, then 5 minutes blocked.

**The application-change watcher** (not configurable). Every 10 seconds the reverse proxy
asks management whether a published application changed (`GET /api/published-apps/exists?domain=`
answers `{published, version}`); when one did, its sessions re-check their admission on
their next request, and the log says `gateway: application at <host> changed: N session(s)
will ask again`. A change to the target, the groups or the switch therefore reaches
callers within about 40 seconds. Reverse proxies older than this release have no
watcher and keep a stale target until the next `--revalidate`, up to 10 minutes.

## 10. Operating it

### 10.1 Logs

```bash
cd "$C" && sudo docker compose logs --tail=200 reverse-proxy
sudo docker compose logs -f --since 10m reverse-proxy | grep 'gateway:'
kubectl logs deploy/<reverse-proxy-deployment> --since=1h          # Kubernetes
```

The reverse proxy's own lines carry the prefix `gateway:` (it is the gateway binary); the
other lines come from the users' tunnels and read like a client log
(`13-log-interpretation.md`). Every request writes one **access line**; the `id=` at its
end is the `X-Request-Id` the browser or API client received, so a user's *request_id*
finds the line.

| Line | Meaning |
|---|---|
| `gateway: publishing on [::]:8444 (tls none, sign-in at https://…)` | the mode is on; the sign-in address in use |
| `gateway: access GET crm.apps.example.com/path 200 12345B 8ms user=a@example.com app=<app id> ip=<public ip> id=<request id>` | one request: method, address and path, status, bytes, duration, user (empty before sign-in), application, the client's address |
| `gateway: <email> signed in at <address> from <ip> (<id>)` | a browser sign-in accepted |
| `gateway: <email> refused at <address>: not admitted (<id>)` | signed in at the Workplace, but not in the application's groups: the user saw *Access Denied*; event *Application access denied: not admitted* |
| `gateway: <email> refused at <address>: posture: <check>: <reason> (fix="extension"\|"", <id>)` | admitted, but the application's posture check failed at the door (§4.1); `fix="extension"` means the dialog offered the extension; event *Application access denied by posture* |
| `gateway: <email> signed in at <address> from <ip> (<id>)` | admitted and the checks passed; event *Application access allowed* |
| `gateway: <email> at <address>: no longer authorized: <reason> <check> <detail>` | the 10-minute re-check refused a running session (groups, checks or the token changed); the browser is sent through the Workplace again |
| management (debug): `published app <address>: door evidence for <user>: endpoint=<bool> goos=… client=… extension=… container=… browser=… gateway=…` | what management judged: `endpoint=false` means the page reached no Netzilo client on the device; `container`/`browser`/`extension` are the facts the Workspace, Enterprise Browser and extension items read |
| `gateway: publish login for <address>: …` | the sign-in could not be checked (management unreachable, token refused): *Sign-in unavailable* / *Sign-in refused* |
| `gateway: <email>: API access at <address> from <ip> (<id>)` | a non-interactive session started (§6); for a user named by a trusted web proxy, `<ip>` is the proxy's address (§6.1) |
| `gateway: made a PAT "<token name>" for <email>` | a web proxy's user was served for the first time; the PAT is reused from then on (§6.1) |
| `gateway: proxy access at <address>: …` / `… for <email>: …` | the proxy's token or the user's PAT could not be read from management: `503` to the proxy |
| `gateway: session vp-<n>-RPROXY (<email>) ready: peer <ip> vp-<token name>-rproxy….` | a web proxy's user's tunnel: numbered in the log, registered under the proxy's name (§10.3) |
| `gateway: API access at <address>: …` | a non-interactive credential could not be checked |
| `gateway: session vp-<n>-RPROXY (<email>) ready: peer <ip> <fqdn>, device <public ip> …` | the user's tunnel is up |
| `gateway: session vp-<n>-RPROXY (<email>) stopped: idle` / `gateway shutting down` | the tunnel ended; the next request starts it again |
| `gateway: <email> at <address>: session: … (<id>)` | the tunnel could not start for that request: the user saw *Access Failed* or a `503` |
| `gateway: <email> signed out at <address>` | `/.netzilo/logout` |
| `gateway: <email> at <address>: oldest sign-in dropped, 32 web sessions` | the per-user session cap |
| `gateway: <ip> blocked for 5m0s after 20 failed logins` | an address guessing credentials, or a job with a stale token |
| `Posture check '<name>' FAILED at <check>` (tunnel line) | a policy's posture check fails for this user's reverse-proxy peer (§10.3) |
| `gateway: page restrictions at <address>: N page(s) covered, passed through: <reason>=<n> …` | every 5 minutes per application with restrictions: pages that got the script and why others were served unchanged (§4.2) |
| `gateway: application at <address> changed: N session(s) will ask again` | the application was saved (restrictions too); its sessions re-read it on their next request |

`--log-level debug` adds every dial and its outcome; put it back to `info` afterwards.
Logs never contain a credential.

### 10.2 Health

`/healthz` and `/readyz` on the admin port, inside the container (`43` §10.2 shows the
throwaway-container recipe; the service name here is `reverse-proxy`). `/readyz` answers
`ready`, or `503` with `management unreachable`, `session limit reached` or `draining`.
From outside, the one-line check of §8.3 Gate 2: a name nobody publishes must answer
`404` with `There is no application at this address` over a valid certificate.

Certificates: on Caddy installs `sudo docker compose logs caddy | grep -i 'apps\.'` shows
on-demand issuance and its errors; on Kubernetes the Certificate resource's status.

### 10.3 Reverse-proxy peers in the Peers list

- One peer per **user**, named `vp-<n>-RPROXY`, platform *browser*. Not ephemeral: the
  reverse proxy brings the same identity back, so a returning user logs the existing peer
  in instead of registering a new one; peer inactivity expiration, when on, removes it
  like any offline peer. All of that user's browsers and API clients share it, from any
  address and system.
- One more per **user and web proxy** (§6.1), registered as `vp-<token name>-RPROXY`
  (in the log and on the reverse proxy it is still numbered `vp-<n>-RPROXY`). Every user
  behind the proxy has a peer of that hostname, each owned by its user; the DNS labels
  get `-1`, `-2` suffixes. Filter the Peers list by the name to see who came through
  which proxy. It reports the address and operating
  system of the latest browser it served, so location and OS posture are judged on
  that; an API client does not change them, and Safari's or Firefox's fixed
  "macOS 10.15.7" does not replace the real version Chrome reported.
- **The peer comes back.** Its key and name are kept on the reverse proxy's data volume
  per user: after the idle stop or a restart the same
  `vp-<n>-RPROXY` reconnects instead of a new number appearing. Unused for 30 days, the
  identity is dropped (tunnels from before the one-per-user change are folded into the
  most recently used, which stays the user's peer; a proxy tunnel is never folded); if
  inactivity expiration removes the peer meanwhile, it registers again under the same
  name on the next use.
- **What it reports:** the user's public IP as its connection address (so **Country &
  Region** and **Peer Network Range** checks judge the user's location), the operating
  system and version the session was signed in from (the **Operating System** check
  judges it like any peer, `21-posture-checks.md` §1), every browser it has served with
  its version (*Chrome 154.0.0.0, Firefox 156.0*), the reverse proxy's version as its
  client version, and the **Netzilo
  Gateway** posture item, like an extension session. The OS version comes from the
  browser's client hints where it sends them (Chrome, Edge), else from the User-Agent,
  which Firefox and Safari freeze at macOS `10.15` and Windows `10.0`: a minimum-version
  rule above those blocks such browsers.
- **Sessions: where the tunnel was used.** The peer also reports one entry per published
  application (name and address), source IP, client (browser and version; for an API
  client the program its User-Agent names, or the agent a Netzilo SDK agent names) and
  operating system, with when it was first and last seen. The entries are kept with the
  user's identity, so they survive the idle stop and a restart; at most 50 are kept and
  one unseen for 30 days is dropped. An entry seen in the last 15 minutes is **live**.
  The peer's page lists them under **Sessions**, newest first, live ones on top with a
  green dot; in the Peers list, **N sessions** under **Last seen** counts the live ones,
  and hovering it or the peer's name lists them. The API carries them as `sessions` on
  the peer (`app`, `host`, `source_ip`, `browser`, `browser_version`, `os`, `os_version`,
  `first_seen`, `last_seen`); other peers have none. Last-seen times move in steps of
  about 5 minutes.
- **What it is not:** it passes no Endpoint or Advanced endpoint check, except **Decoy
  Access**, which judges whether this peer itself has accessed decoys (§4.3). Write the policy
  that reaches the application's network for the user's group without those, or with
  location, network-range and operating-system checks only.
- **No device tools** (`36-device-tools.md`): diagnose with §11.
- Blocking or deleting the user, or revoking the token, ends the sessions within the
  revalidation interval (10 minutes); stopping the container ends them at once.

### 10.4 Upgrades and restarts

Update with management and the dashboard, from the same release
(`02-server-operations.md` §4.2 with `S=reverse-proxy`). A restart drops the browser
sessions (they live in memory): users are sent through the Workplace again on their next
navigation, silently while their Workplace session is alive; API clients see one `401`
and continue. The peers come back under their names (§10.3). Behind an ingress the
address answers `503` for a few seconds while the pod is replaced.

### 10.5 Capacity and hardware

Each user with a published application open is one tunnel inside the reverse proxy: a
userspace WireGuard peer (`vp-<n>-RPROXY`) with its own login, update stream and ICE
agent. One tunnel serves all of that user's browsers and API clients. So the cost follows
**users with an application open at the same moment**, not requests and not applications,
and it lands in four places:

| Where | Cost per concurrent user | Measured at 1,000 users |
|---|---|---|
| **reverse proxy**, memory | about 9 MB with images built before 10 December 2026, 12:00 UTC; about 4 MB after (`02-server-operations.md` §24.7) | 8.8 GB (older image); 4 GB (current) |
| **reverse proxy**, CPU | small at rest; ICE keepalives, WireGuard and the requests themselves | 1.1–2.2 cores at 200 requests/s |
| **management** | the tunnel is a peer: it logs in, keeps an update stream and syncs every 30 s, like any concurrent device | 0.6–1.2 cores in steady state, up to 2.6 while users arrive |
| **the routing peer** in front of the target | one WireGuard peer and one ICE agent per user | 2 vCPU / 4 GB routing peer: 0.4 cores, 360 MB, 1,000 of 1,000 connected |

Plus the HTTPS front door (Caddy or the ingress): about 0.3 cores at 200 requests/s, more
while many clients open TLS connections at once.

**Sizing a self-hosted server.** Size the server for its concurrent devices as
`02-server-operations.md` §13 says, **counting each concurrent published-application user
as one more device**, then add the reverse proxy's memory:

| Concurrent published-application users | Server, everything on one host | Result |
|---|---|---|
| 1,000, arriving over 5 minutes, then a request every 5 s each | 8 vCPU / 16 GB (Postgres on the same host) | **fits**: every user served, 95% of requests under 50 ms, no errors; host 40–55% busy, 11 GB of 16 GB used with an older reverse-proxy image |
| 1,000, all at once (a reverse-proxy restart or upgrade under load) | 8 vCPU / 16 GB | fits once the server has the settings of `02-server-operations.md` §24: every user back within 2–3 minutes; without them, valid tokens were refused and the clients' address was blocked (§11.2) |

Not measured: other sizes. Work from the per-user figures: with a reverse-proxy image built
before 10 December 2026, 12:00 UTC, 1,000 users need about 9 GB for the reverse proxy alone,
so 8 GB of RAM is not enough whatever the CPU; with a current one, 4 GB. CPU scales with users and with traffic. Measure
your own during the pilot and divide:

```bash
RP=$(sudo docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' reverse-proxy)
curl -s "http://$RP:9090/healthz" | grep sessions=        # tunnels running now
sudo docker stats --no-stream --format '{{.Name}} {{.CPUPerc}} {{.MemUsage}}' reverse-proxy management caddy
```

**Before a pilot with hundreds of users** on a server installed before December 2026,
apply `02-server-operations.md` §24 (Caddy idle timeout, Postgres connections, Caddy debug
off). Without the first, every tunnel's Signal stream is cut once a minute (§11.2).

**What users notice.**

- The first request after a user's tunnel starts (the first of the day, or after an idle
  hour) takes **3–5 s**, and up to about 12 s while many users arrive together: the tunnel
  logs in, and the routing peer learns of the new peer on its next sync (at most 5 s
  later) before it answers the tunnel's connection offer. Later requests take
  milliseconds.
- After a reverse-proxy **restart or upgrade**, every user's tunnel starts again on their
  next request. With 1,000 API clients polling, all were back within 2–3 minutes, the
  first request taking 30 s for half of them and up to 90 s for the last. Each tunnel
  keeps its name and key across restarts (§10.3); the routing peer holds the old process's
  connection for about 25 s, which is most of that tail. Restart the reverse proxy outside
  busy hours.
- Tunnels idle for 60 minutes stop (`--idle-timeout`) and free their memory.

**Hardware notes.**

- **Linux x86-64 only** (the image is linux/amd64). Full cores; avoid burstable instances
  (`t3`, `B`-series) above a few hundred users: a restart under load spends their credits.
- **Memory before CPU.** Of the four places above, only the reverse proxy's memory grows
  steeply with users; give the host headroom for it (and no memory limit on the container
  below the figures above: the process sizes its garbage collector to a limit and works
  much harder near it).
- **The routing peer** in front of the target can be small: 2 vCPU / 4 GB carried 1,000
  users. It needs its kernel WireGuard (the default Linux client) and room for one peer
  per user.
- **One reverse proxy per address**: sessions live in memory (§13). More users than one
  host carries means more application domains on more reverse proxies, not replicas of
  one.

## 11. Troubleshooting

### 11.1 Test the path without a browser

From any machine, no token:

```bash
A=crm.apps.example.com
curl -sS -o /dev/null -w 'navigation -> %{http_code} %{redirect_url}\n' -H 'Accept: text/html' -H 'Sec-Fetch-Mode: navigate' "https://$A/"
curl -sS -w '\nfetch -> %{http_code}\n' -H 'Accept: application/json' "https://$A/"
curl -sS -w '\nunpublished -> %{http_code}\n' -H 'Accept: application/json' "https://nz-check.apps.example.com/"
```

Expected: `302` to `https://<workplace>/publish-auth?host=…&rd=…&state=…`; `401` with
`{"error":"sign in required","login":"…"}`; `404` with `{"error":"There is no application
at this address"…}`. All three over a valid certificate — except the third on a
self-hosted server with Let's Encrypt, where an unpublished name has no certificate and
the handshake fails instead (§8.2); that is the design, not a fault.

With a user's token (§6; never paste it into a ticket):

```bash
export TOKEN=nzl_...
curl -sS -o /dev/null -w 'api -> HTTP %{http_code} in %{time_total}s\n' -H "Authorization: Bearer $TOKEN" "https://$A/"
unset TOKEN
```

`200` proves sign-in, admission, the tunnel and the target end to end (the first call
after an idle hour takes 10 to 20 seconds); `403` is admission (§4); `503` is the tunnel
(§11.3); `502`/`504` is the target.

What management publishes, and for whom:

```bash
curl -sS 'https://<api-host>/api/published-apps/exists?domain='"$A"          # {"published":true}
curl -sS -H "Authorization: Token $ADMIN_TOKEN" https://<api-host>/api/published-apps | jq '.[] | {name, domain, target, enabled, groups}'
curl -sS -H "Authorization: Token $USER_TOKEN" 'https://<api-host>/api/users/current/published-apps/host?host='"$A"   # {"published":true}
```

### 11.2 Symptoms

| Symptom | Check | Cause and fix |
|---|---|---|
| **There is no application at this address** (page or JSON `404`) | `exists?domain=` (§11.1) | `false`: the switch is off (§3), the application is disabled or deleted, the address differs (case, a trailing dot, a typo), or another tenant's server. With **Hide non-existent domains** on, the user signs in first and the event *Non-existent application access* names the address they asked for. `true` but still 404: the reverse proxy's 30-second cache; wait a minute |
| the address does not resolve, or a certificate error | `dig +short` the address; `openssl s_client -servername <address> -connect <front door>:443` | the wildcard record is missing or points elsewhere (**Settings → Permissions → Verify** says so); on Let's Encrypt installs the first visit is issuing the certificate (retry), or Caddy could not: `logs caddy` (§10.2) — `/tls-ask` answered 404 because management does not publish the name yet; a provided certificate without the wildcard (§8.2) |
| the page shows *Not published* or a Netzilo error page with a **request id** | the access line with that `id=` (§10.1) | the line's status and user say which case below |
| **Access Denied** — *not allowed to open* | `refused at <address>: not admitted` in the log; the application's groups | the user is in none of the application's groups; add the group, or the switch is off. Take effect within 10 minutes for an existing session, at once for a new sign-in |
| **Access Denied** — *because posture check … failed* | the event *Application access denied by posture* (`check`, `reason`); management's `door evidence` debug line (§10.1) | the device failed one of the application's checks (§4.1). *Enterprise Workspace* from a Workspace → its client is old or not running (`endpoint=false`): update it. *Enterprise Browser* from the Enterprise Browser → the user is in another browser on that machine. Security Settings items → compare the device's peer page; without a client on the device they always fail. *Netzilo Gateway* → remove it from the application; it never passes at the door. Passes now but still refused → the session is judged on its sign-in's evidence: Workplace logout, open again |
| **Additional Protection Required** | the browser's extension (popup: which server it follows) | the application requires the Netzilo extension and this browser has none, or one following another server; the dialog adds or connects it and retries by itself. An old extension ignores the dialog's request: connect it from its popup |
| **Access Failed — took too long to answer / did not answer** | `session: …` line with the request id; the `vp-<n>-RPROXY` peer in Peers: connected? its groups; the tunnel line `Posture check … FAILED`; the routes and policies of the user's groups | the target is not reachable **through the user's tunnel**: no route to its network for the user's groups, a policy that does not include them, a posture check the reverse-proxy peer fails (§10.3), a wrong target address or port, the target down, or its name unresolved by the user's DNS. `11-connectivity-diagnosis.md` from the peer's point of view; the same user with the Netzilo client reaching the target proves the policy, not the reverse proxy |
| stuck at **Logging in** | `sudo docker compose logs -f reverse-proxy` while the user retries; `/readyz` | management unreachable from the reverse proxy; the user's tunnel cannot connect (signal, relay: `03-server-troubleshooting.md`); on a self-hosted server whose Caddy sets a strict `Content-Security-Policy` for the dashboard, the dialog's status polling and form post to the application's address are blocked — allow `https:` in `connect-src` and `form-action` for `/publish-auth` |
| **Sign-in refused — The sign-in did not come from the Workplace** | `--workplace-url` in the container's command | it does not match the dashboard's origin the user signed in at (`https://` scheme and host exactly); fix it and recreate the container |
| **Sign-in expired — Open the application again** | — | the state was older than 10 minutes, already used, or the browser dropped the cookie set at the first visit (cookies blocked for the address); open the application again from the Workplace |
| **Sign-in unavailable** | `publish login …` line | management did not answer the token check; the server (`03-server-troubleshooting.md`) |
| **Too many attempts** (`429`) | `blocked for 5m0s` | 20 refused credentials from that address: a script with a stale token, or someone guessing; wait 5 minutes, fix the script |
| **Connecting** (`503`, retries by itself) | the peer's `ready` line | the tunnel or its route is not up yet (the first request after an idle hour); it clears within seconds. Persisting: as *Access Failed* |
| **Not reachable** (`502`) / **Timed out** (`504`) | debug log for the target | the target refused or did not answer within 20 seconds through the tunnel: the application itself, or the wrong port |
| `502 The application did not answer.` on an **AI gateway** target | the application's target; the user's groups' policies; the reverse proxy's version (first log line) | the target lacks `:8447` (the proxy then dials port 80 of the gateway peer), or no policy lets the user's groups reach the gateway peer on TCP 8447, or a reverse proxy older than this release still holds a stale target (up to 10 minutes, §9). Fix the target as `http://<gateway-name>.netzilo.network:8447`; `27-ai-gateway.md` §5.3 |
| an MCP connector or Claude Desktop cannot sign in through a published AI gateway: `GET https://<published name>/.well-known/oauth-authorization-server` is 404, or Claude says the metadata is invalid / not same-origin | the reverse proxy's version (first log line); the metadata document on the published name | a reverse proxy older than the gateway sign-in: upgrade it (§10.4). A current one answers the metadata on every published name, at the root and under `/anthropic`, with endpoints under `/.netzilo/oauth2/` on that name |
| Claude Desktop `gateway SSO discovery failed: 401` through a published gateway | the endpoint in Claude | it is not `https://<published name>/anthropic`: `/v1` and `/openai` serve no sign-in, and the bare name fails later with 405 on `/v1/messages` (`27` §10) |
| the gateway sign-in's browser step lands on a 404 or a page that is not the Workplace consent page | `--workplace-url` in the container's command; `curl -sI https://<that host>/api/mcp/oauth2/verify` | the sign-in page is a redirect to `<workplace>/api/mcp/oauth2/…`; that host does not route `/api/*` to management. Point `--workplace-url` at the server's domain (or a host that serves the API) and recreate the container (§8.3) |
| the application loads but links, redirects or logins go to its internal name | the application's configuration | it builds absolute URLs from its configured base address: set that to the published address, or turn on **Send the address as Host header** (§4) |
| the application works for some users only | §11.1 with each user's token; their groups and policies | groups admit them differently, or their policies reach the target differently (§4) |
| **Peers** show the server's or the ingress's IP for `vp-<n>-RPROXY` | the container's `--publish-trusted-proxies` | it does not cover the proxy in front (compose: `172.20.0.0/24`; Kubernetes: the pod network) |
| users behind a web proxy get `403 not allowed to open this application` | the access line's `ip=` against the application's `trusted_proxies` | the address is not listed (a new egress address of the proxy; a change takes effect within a minute); or `ip=` is the front door's, because `--publish-trusted-proxies` misses it or the ingress loses client addresses (ingress-nginx: `externalTrafficPolicy: Local`) (§6.1) |
| a web proxy's user gets `403 unknown user` / `cannot be served through a proxy` | the email the proxy sends against **Team → Users** | no such user, blocked, two users with the address, or an Admin/Owner (§6.1) |
| a web proxy gets `403 a trusted proxy must name the user` | the proxy's header configuration | it sent its token from a trusted address without `X-Authenticated-User` |
| a web proxy's user gets `503 the user's credential is being renewed` once | — | the user's PAT made for the proxy was deleted; the next request makes a new one |
| a policy with a posture check never admits the reverse-proxy peer | the check's items | Endpoint items can never pass for it; an OS minimum above what the browser reports (Firefox and Safari freeze the version) blocks it (§10.3) |
| API client gets `401` with a valid token | the header the client sends; the token's owner in **Team → Users** | the token is in `X-Netzilo-Bearer` (no longer read) or in `Proxy-Authorization` behind a proxy that drops it: send `Authorization: Bearer` (§6). Otherwise expired, revoked, for another server, or the user is blocked |
| a restriction does not apply on a page | the application's `restrictions` (`GET /api/published-apps`); the coverage line (§10.1); the browser's console for *Netzilo: a restriction pattern cannot be used* | not saved, or the page was opened before the change (reload); the page is not HTML or its policy forbids scripts (`csp-none`, `csp-sandbox`); `slow`/`no-head`/`encoded` in the coverage line; a pattern the browser cannot compile or a nested quantifier, skipped (§4.2); a download the server starts itself or a service-worker page (§4.2 limits) |
| links, buttons or pages stop working on a restricted application | which restriction: the Netzilo notice text; **Block URLs** and **Restrict Downloads** patterns | **Restrict Downloads** blocks links whose path ends in a document or archive extension and matching names; **Block URLs** blocks every address a pattern matches (patterns are unanchored and case-insensitive). Narrow the pattern; prefer patterns to `all` |
| masked text where it should not be, or a value in a form | the redaction patterns | a pattern matches more than meant: anchor it (`\b…\b`). Form fields and editors are never masked; what looks masked there comes from the application |
| the watermark shows *Unknown* or the wrong name | the user's name in the identity provider; the access event's `real_ip` | `%netzilo.username%` is the identity provider's display name (service users: their name); `Unknown` when there is none, `%netzilo.ip%` is the public address at sign-in (`Unknown` without one), `%netzilo.region%` the city by geolocation. It is filled at sign-in and each re-check |
| API client gets `403 not allowed to open this application` | the token owner's groups | the owner is not admitted (§4) |
| the modal says **Not under an application domain** | **Settings → Permissions → Application domains** | multi-tenant server: add the domain first (§3), or pick a label under an existing one |
| **Unavailable — already published** for a name nobody in this tenant uses | — | another tenant on the same server holds it (Cloud: the shared `netzilo.app`); choose another label |
| Verify says **No wildcard record found** | `dig +short nz-check.<domain> @1.1.1.1` | the record is missing at the DNS provider, or a proxy-style DNS record (Cloudflare "proxied") hides the address; use a plain record |
| Verify says **points elsewhere** | the addresses shown | the record points at another server or an old IP; fix the record or the addresses in the row |
| after a restart every user is sent through the Workplace again | expected (§10.4) | sessions live in memory; nothing to fix |
| users of **another** name under the application domain (a peer name, an internal site) lose plain-HTTP access in one browser: it insists on `https://` | `dig +short <name> @1.1.1.1` shows the reverse proxy's address; the browser's history shows `https://` | the application domain overlaps a name space that is resolved inside tunnels (never use the peer DNS zone, §3), and a reverse proxy older than the September 2026 release sent `Strict-Transport-Security` on its 404, pinning the name in that browser; upgrade, fix the domain, and reset the site in the browser (`43-clientless-access-gateway.md` §11.3a) |
| every user's tunnel loses Signal **once a minute**: the reverse proxy logs `gRPC Signal connection disconnected … RST_STREAM with error code: INTERNAL_ERROR` in waves 60 s apart, first requests are slow or `503 Connecting` | `sudo docker compose logs --since 5m caddy \| grep -c 'aborting with incomplete response'` (each line `reading: i/o timeout` on `/signalexchange.SignalExchange/ConnectStream`) | Caddy 2.11 and later cut a request body idle for 1 minute, and a Signal stream's request side carries only a heartbeat each minute. Every client of the server is affected, not only the reverse proxy. `02-server-operations.md` §24.2 |
| after a reverse-proxy restart, or when many users arrive together: valid tokens get `401 credential refused`, then everyone from the same address gets **`429 Too many attempts`** for 5 minutes | `sudo docker compose logs --since 10m management \| grep -c 'too many clients already'` | the bundled Postgres ran out of connections (default 100, management may open 200); management images built before 10 December 2026, 12:00 UTC answer that as a refused token, and the reverse proxy counts it as a guess. `02` §24.4; then wait out the 5-minute block or restart the reverse proxy |
| during a burst some answers are an **empty `200`**, or `404 There is no application at this address` for an application that exists | the access lines: `200 0B` | a reverse-proxy image built before 10 December 2026, 12:00 UTC under a management that answered slowly; later images answer `503` with `Retry-After` instead. Upgrade (§10.4), and apply `02` §24 |
| the reverse proxy uses far more memory than the users explain (about 9 MB each) | `sessions=` against `docker stats` (§10.5) | expected with images built before 10 December 2026, 12:00 UTC; later images use about 4 MB per user. Size by §10.5, or upgrade |
| the `reverse-proxy` container restarts | `logs --tail=50 reverse-proxy` | a start error in the command (`management URL …: want http(s)://host[:port]`), or `management not reachable yet` for 5 minutes, then exit: management is down |

For an application that stays on *Connecting*, or *Access Failed* for some users, trace
the user's `vp-<n>-RPROXY` peer to the target with `11-connectivity-diagnosis.md` §10:
what the reverse proxy's log says, what the target or its routing peer knows of that peer,
and what management did.

### 11.3 Reading *Access Failed* correctly

Sign-in and admission are management's decisions and pass before the dialog says
*Logging in*; *Access Failed* is always the **tunnel**: the user's reverse-proxy peer
could not reach the target. Work it like any peer that cannot reach a host
(`11-connectivity-diagnosis.md`) with the peer being `vp-<n>-RPROXY`, and remember three
things about that peer: it has the user's groups and nothing else, it reports no
endpoint posture, and the target's name is resolved by the user's DNS settings, not by
the server. The commonest cause is a policy on the target's network that carries a
posture check (an endpoint item, or an OS minimum above what the browser reports) which
the reverse-proxy peer cannot satisfy: give browser users a policy without one, or with
location, network-range and operating-system checks only.

### 11.4 Before escalating

Collect: the reverse proxy's version (first log line), the `publishing on` line, `/readyz`,
the §11.1 results, the access line and session lines for the failing request id, the
peer's status in Peers, the application's settings (address, target, groups, enabled)
and the Permissions settings; the user's e-mail and the time. Never the token, the
cookie or the Workplace's session. Then `12-escalation-package.md`.

## 12. Supporting a user who cannot open an application

For the assistant in a regular user's session (`39-end-user-self-service.md`), and for an
administrator answering a user's ticket.

What a regular user can see through the API: `GET /api/users/current/published-apps/host?host=<address>`,
whether one address is theirs to open, and their own `vp-<n>-RPROXY` peers in
`GET /api/peers` (`connected`, `connection_ip`, `last_seen`). There are no device tools for
a browser; nothing on the user's machine is Netzilo's.

| They say | Check first | Where it usually ends |
|---|---|---|
| "The tile is not there" / "I don't see the application" | — | by design: the Workplace lists no published applications (§5). The address works directly; the **administrator** adds it as a profile bookmark for a tile |
| "Access Denied — not allowed to open" | `…/published-apps/host?host=<address>`: `false` | **administrator**: the user is in none of the application's groups |
| "Access Denied — because posture check … failed. Reason: …" | the reason text; whether they are in the Workspace / Enterprise Browser they think they are; the Netzilo client on the device running and current | the device: start or update the Netzilo client (a Workspace's client must be current), use the Enterprise Browser itself, fix the named setting (firewall, disk encryption …), then sign out of the Workplace and open the application again. **Administrator** when the check is wrong for the audience (a Netzilo Gateway item on an application, an endpoint item for users without the client) |
| "Additional Protection Required" | the extension popup: installed? which server? | user's side: add the extension, or connect it to this server from its popup, then open the application again |
| "Access Failed — took too long / did not answer" | their reverse-proxy peer in `GET /api/peers`: connected? | **administrator**: the target is not reachable for this user's groups (§11.3). Nothing on the user's side |
| "It keeps asking me to log in" / "Sign-in expired" | which browser; cookies allowed for the address? private window? | user's side: cookies blocked for the application's address or the Workplace, a browser extension that strips cookies, or a link older than 10 minutes; open the application at its address again. Every 12 hours a fresh sign-in is normal |
| "There is no application at this address" | `exists?domain=` (§11.1); the exact address they typed | a typo or an old bookmark; if the address is right, **administrator** (§3, §4) |
| "The certificate is not trusted" / browser warning | the front door's certificate for that name | **administrator** (§8.2); a self-signed certificate only in browsers that trust it |
| "It opens but looks broken / logs me out of the app / goes to an internal name" | the application's own configuration (§11.2) | **administrator**: the application's base URL or the Host header option |
| "Slow the first time" | — | expected: the user's tunnel starts on the first request after an hour (§1) |
| "Does this work on my phone / without the Netzilo app?" | — | yes, any browser; the application still opens only for signed-in, admitted users |
| "I can't copy / print / download / upload" or "a watermark is on the page" | the Netzilo notice they saw | the application's restrictions (§4.2), by design. **Administrator** if a legitimate task needs an exception: there is no per-user exception; the administrator narrows the patterns or turns the restriction off |
| "Part of the page is hidden / *Access restricted*" | the address they opened | **Block URLs** matches it (§4.2); **administrator** if it should be allowed |

The message to the administrator follows `39-end-user-self-service.md` §4: the
application's address, what the dialog said (*Access Denied* or *Access Failed* and its
line), the time, and the user's e-mail.

## 13. Limits

- Web applications over HTTP and HTTPS only: one address is one target, no path routing,
  no TCP or UDP publishing; other protocols need the Netzilo client.
- Nothing is reachable that the user's tunnel cannot route: a target must be inside a
  route and a policy for the user's groups (§4).
- The target's certificate is never verified.
- Sessions live in the reverse proxy's memory: one replica per address; a restart sends
  browsers through the Workplace again (§10.4).
- A sign-in lasts 12 hours per address; the Workplace session makes renewals silent.
- Reverse-proxy peers pass no endpoint posture check; the operating system they report
  is what the browser says about itself (§10.3). The application's own checks are judged
  at the door on what the device reports about itself, frozen for the session (§4.1).
- Addresses are unique across the server; on Cloud the application domain is shared
  between tenants (§3).
- On self-hosted Let's Encrypt installs each published name gets its own certificate on
  first use; a provided certificate must be a wildcard (§8.2).
- The reverse proxy trusts the proxy in front of it for client addresses and nothing
  else; behind a proxy that does not forward `Proxy-Authorization`, API clients must use
  `Authorization: Bearer` (§6).
- A web proxy names users by email only (no `DOMAIN\user`, no base64 forms); only users
  with role **User** are served this way; the proxy's token is an Admin credential (§6.1).
- Restrictions (§4.2) are enforced inside the page: a deterrent against users who control
  their browser, no screenshot protection, no coverage of server-started downloads,
  service-worker pages or form-POST answers, no per-user exceptions.
