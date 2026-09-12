---
id: 09
title: Netzilo — Public API and Automation
requires:
- api
executable_on:
- dashboard-assistant
- netzilo-harness
- human-operator
chars: 35536
sections:
- id: '0'
  title: The server and an admin token come first
  chars: 1903
- id: '1'
  title: Authentication
  chars: 3215
- id: '2'
  title: Endpoint catalogue
  chars: 10231
- id: '3'
  title: Field reference (request bodies)
  chars: 8166
- id: '4'
  title: Recipes
  chars: 4356
- id: '5'
  title: Client-side automation
  chars: 709
- id: '6'
  title: Rate limits, pagination, gotchas
  chars: 3273
- id: '7'
  title: How the API reports failure
  chars: 3240
---
# Netzilo — Public API and Automation

**Audience:** an AI operator automating Netzilo administration (bulk changes, exports,
CI/IaC enrollment, migrations between servers). Endpoints and fields are from the
management server router and OpenAPI spec; the spec itself is incomplete, so this list is
authoritative for what exists.

Base URL: `https://<domain>/api` (cloud: `https://srv.netzilo.com/api`). All responses
JSON. CORS is open.

---

## 0. The server and an admin token come first

The REST API is how you read the customer's real configuration, change one thing at a
time, and verify immediately. Without it you can diagnose from a shell, device output or
logs, but you cannot read or verify the account's configuration.

**In the dashboard assistant, skip this section.** You already call the API as the
signed-in user, with their role, on their server; there is no token to ask for and no
service account to create. The steps below are for a harness or script with no session
of its own. Installing a server and diagnosing one that is down never depend on them.

1. **Establish which server.** Cloud is `https://srv.netzilo.com/api`; self-hosted is
   `https://<their-domain>/api`. Prove it with an unauthenticated `GET /api/users`, which
   returns `401` from a live management server.
2. **Ask for a token of the least role the task needs**, preferably a service account's
   rather than a person's credentials: Dashboard → **Team → Agents → Create Agent**, role
   **Admin** for diagnosing or changing the deployment → open it → **Access Tokens →
   Create Access Token**, 7–30 day expiry. Shown once. The person may paste it into the
   chat. Admin is needed for most diagnosis because the admin-only paths listed in §1
   include groups, posture checks, DNS, events, reports and Edge.
3. **Verify against that server** and confirm the tenant with the customer:

```bash
nz /users | jq '.[] | select(.is_current) | {role, is_service_user}'   # "admin", true
nz /accounts | jq '.[0] | {id, domain}'
```

Credential handling follows `SKILL.md` rule 6: keep the token in an environment variable
for the session; never echo it; never write it to a file, a script, a ticket or an
escalation package. When finished, remind the customer to delete the token and the
agent. Ask for a token rather than a password or SSO credentials.

---

## 1. Authentication

| Header | Token type | How to get |
|---|---|---|
| `Authorization: Token nzl_…` | Personal Access Token (PAT), 40 chars, prefix `nzl_` | Dashboard → Team → your user (or an **Agent** = service user) → **Access Tokens → Create Access Token** (name, 1–365 days, or **This token expires** off for one that never expires, 5.6.645+). Shown once. |
| `Authorization: Bearer <JWT>` | OIDC access token from the identity provider | what the dashboard uses; useful for scripts that already log in via OIDC |

A PAT sent as `Bearer nzl_…` is accepted too. Errors: `token invalid`,
`no valid authentication provided`, `token expired`,
`the user has no access to the API or is blocked`,
`only users with admin power can perform this operation`.

Permissions follow the token owner's role. Regular users can only read (and manage their
own tokens); admins/owners and admin-role service users can write. While **Require MFA for
administrator changes** is on, an admin's or owner's PAT can only read (`403` "changes
need an MFA check, which a personal access token cannot pass"), and their session needs a
fresh check per change (`403` with `"mfa_required": true`): write with an **Agent**
(service user) token, which is exempt (`25-users-groups-and-account-settings.md` §4c). Admin-only paths
(reads included): `/reports`, `/posture-checks`, `/events`, `/dns/*`, `/stats`,
`/summary`, `/edge/guardrails`, `/edge/providers`, `/edge/limits`, `/edge/mcp-servers`,
`/edge/virtual-mcps`, `/edge/mcp-catalog`, `/edge/filters/effective`, every write under
`/edge/filters`, `/tenant`, `/integrations`, `/event-streaming`, `/mfa`, `/groups`,
`/templates`, `/ai/providers`, `/ai/models`, `/ai/protocols` (provider writes are owner
only).

**Caller-scoped endpoints** any user may call with their own token, and which return
only that user's view: `GET /users/current/ai-access` (their gateways, models, MCP
servers, guardrails), `GET/POST/PUT/DELETE /users/current/mcp-connections…` (their MCP
sign-ins), `GET /edge/filters?os=<os>` (their own endpoint filters), `GET
/users/{own id}/gateway-sessions`, `GET /users/current/published-apps/host?host=` (is one
address theirs to open) and `POST /users/current/published-apps/access`.
`GET /users/current/published-apps` answers `[]` to everyone; it is kept for older clients.

**Token scope.** A PAT is created with `scope: ""` (everything the owner's role allows)
or `scope: "mcp"`, which only lets the token identify its user to AI gateways: `GET
/users`, `GET /users/current/ai-access`, `GET /users/current/published-apps` and `POST
/users/current/published-apps/access`, nothing else. The **AI Gateway** token the
Workplace creates for a user is `mcp`-scoped and lives 90 days
(`47-agentic-access-workplace.md` §2). Scripts need an unscoped token.

Recommended: create a dedicated **Agent** (service user) with role **admin** for
automation so tokens don't die with an employee's account.

```bash
export NZ_URL=https://<domain>/api
export NZ_TOKEN=nzl_...
nz() { curl -sS -H "Authorization: Token $NZ_TOKEN" -H 'Accept: application/json' -H 'Content-Type: application/json' "$NZ_URL$1" "${@:2}"; }
nz /users | jq '.[] | {id,email,role,is_service_user}'
```

---

## 2. Endpoint catalogue

| Resource | Endpoints |
|---|---|
| Account | `GET /accounts` (list of one), `PUT /accounts/{id}` `{settings:{…}}`, `DELETE /accounts/{id}` |
| Users | `GET /users[?service_user=true\|false]`, `POST /users`, `GET/PUT/DELETE /users/{id}`, `PUT /users/{id}/password`, `PUT /users/{id}/name`, `POST /users/{id}/invite`, `GET/DELETE /users/{id}/auth-factors` |
| Access tokens | `GET/POST /users/{id}/tokens`, `GET/DELETE /users/{id}/tokens/{tokenId}`, `POST /tokens/revoke` |
| Peers | `GET /peers`, `GET /peers-stream` (SSE), `GET/PUT/DELETE /peers/{id}`, `POST /peers/bulk-delete {peer_ids}` (≤1000), `POST /peers/sync {peer_ids}` |
| Setup keys | `GET/POST /setup-keys`, `GET/PUT/DELETE /setup-keys/{id}` |
| Groups | `GET/POST /groups`, `GET/PUT/DELETE /groups/{id}` |
| Policies | `GET/POST /policies`, `GET/PUT/DELETE /policies/{id}` |
| Posture checks | `GET/POST /posture-checks`, `GET/PUT/DELETE /posture-checks/{id}` |
| Routes | `GET/POST /routes`, `GET/PUT/DELETE /routes/{id}` |
| DNS | `GET/POST /dns/nameservers`, `GET/PUT/DELETE /dns/nameservers/{id}`, `GET/PUT /dns/settings` |
| Events | `GET /events`, `GET /events/paginated?date_from&date_to&limit(≤1000)&offset&order&q&user&code` |
| Geo | `GET /locations/countries`, `GET /locations/countries/{cc}/cities` |
| Stats / dashboard | `GET /stats`, `GET /summary`, `GET /getsecdata` |
| Reports | `GET/POST /reports`, `GET/DELETE /reports/{id}` |
| Profiles (Enterprise) | `GET/POST /profiles`, `PUT/DELETE /profiles/{id}`, `GET /templates`, `GET /templates/{category}` |
| Tenant | `GET/PUT /tenant`, `POST /tenant/subscription`, `POST /tenant/subscription/confirm`, `GET/POST/DELETE /tenant/logo`, `GET /tenant/logo/info` |
| Integrations | `GET/POST /integrations`, `PUT/DELETE /integrations/{id}` (platforms `twilio`, `cloudflare`, `static`; posting an AI platform here is refused) |
| AI providers (Integrations → Artificial Intelligence) | `GET/POST /ai/providers`, `PUT/DELETE /ai/providers/{id}`, `POST /ai/providers/verify` (draft), `POST /ai/providers/{id}/verify`, `GET /ai/protocols`, `GET /ai/models?use=assistant\|log-analysis\|threat-analysis`, `GET /ai/capabilities` — **management's own AI** (the Assistant, also in the guardrail editor; smart search; the AI judge), OpenAI, Anthropic and any compatible endpoint; see `30-activity-reports-and-integrations.md` §4a. Not the AI gateway's upstream providers, which are `/edge/providers` below; the two lists are independent |
| Event streaming | `GET/POST /event-streaming`, `DELETE /event-streaming/{id}`, `GET /event-streaming/getLogVideos`, `POST /event-streaming/sign-urls` |
| MFA | `GET/PUT/POST /mfa` |
| AI Edge — guardrails | `GET/POST /edge/guardrails`, `GET/PUT/DELETE /edge/guardrails/{id}`, `/edge/scanners…` still answers as an alias. Rules are written with the AI Assistant in the guardrail dialog: threads are support sessions of kind `guardrail_authoring` (`POST /support/sessions {"kind":"guardrail_authoring"}`, `GET /support/sessions?kind=guardrail_authoring`) and `editor` on `POST /support/sessions/{id}/messages`; the former `/edge/guardrails/generate` is removed. `28-edge-guardrails.md` §2.1, §5 |
| AI Edge — providers, limits | `GET/POST /edge/providers`, `GET/PUT/DELETE /edge/providers/{id}`, `POST /edge/providers/discover` (list a provider's models); `GET/POST /edge/limits`, `GET/PUT/DELETE /edge/limits/{id}`. `45-ai-gateway-providers-and-limits.md` |
| AI Edge — routing rules | `GET/POST /edge/routing-rules`, `GET/PUT/DELETE /edge/routing-rules/{id}` (a `PUT` replaces the rule; `enabled` is false when omitted), `GET /edge/routing-rules/stats?days=1..90` (requests routed per rule); a gateway filter carries rules in `routing_rules`. `54-ai-gateway-routing-rules.md` §7 |
| AI Edge — MCP servers, bundles | `GET/POST /edge/mcp-servers`, `GET/PUT/DELETE /edge/mcp-servers/{id}`, `POST /edge/mcp-servers/{id}/oauth` (admin's shared sign-in), `DELETE /edge/mcp-servers/{id}/credential`; `GET/POST /edge/virtual-mcps`, `GET/PUT/DELETE /edge/virtual-mcps/{id}` (bundles); `GET /edge/mcp-catalog` (reference library, not what is configured). `46-ai-gateway-mcp-servers-and-bundles.md` §7 |
| AI Edge — filters, events | `GET/POST /edge/filters`, `GET/PUT/DELETE /edge/filters/{id}`, `GET /edge/filters/effective?type=gateway\|endpoint&user=&peer=` (what applies to someone), `GET /edge/filters/{id}/expanded`; `POST /edge/events` (devices, the extension and gateways post verdicts). `29-edge-filters.md` §3. **Gone (404):** `/edge/tools*`, `/edge/discovered-tools*`, `/edge/scanners/catalog` |
| AI gateway (service token of an Admin service user; read by gateways, not for scripts) | `GET /ai-gateway/providers` (credentials in clear), `GET /ai-gateway/mcp`, `GET /ai-gateway/mcp-credentials` (stored sign-ins in clear), `GET /ai-gateway/routing-rules` (the routing rules gateways apply), `POST /ai-gateway/usage`, `POST /ai-gateway/content` (captured conversations; 403 without admin rights) (`27-ai-gateway.md` §7–§8) |
| Agentic Activity and AI sessions (recorded on devices and gateways) | `GET /ai/activity?window=24h\|7d\|30d&scope=org\|group:<groupId>` (the window's views; admins; org tiles paged with `offset`, `limit` ≤ 200, `q` → `total_tiles`, `max_tokens`; a group's flows over its `people` (≤ 500) busiest, the rest one node `*others`), `GET /ai/hive?window=&team=\|user=&limit=&q=&offset=&combs=` (the live session hive, a page of combs ≤ 200 with the level's `counts` by state and `total_combs`; a person's agents carry their first `limit` ≤ 500 sessions; admins), `POST /ai/activity/refresh` (builds the dashboard snapshot and the views now; admins; a build younger than 30 s is kept), `GET /ai/sessions?since=&until=&agent=&user=&group=&model=&client=&server=&tool=&mcp=1&llm=1&q=&sort=&order=asc\|desc&limit=&offset=` → `{"sessions":[…],"total":n}` (the Edge → Sessions list: `since`/`until` RFC 3339 or unix seconds, a session counts when its last activity is on or after `since` and it started on or before `until`; `limit` default 100, larger than 500 clamped to 500; `sort` `started_at`, `last_activity` (default), `total_tokens`, `cost`, `llm_calls`, `mcp_calls`, `blocked`, `turns`, `violations` (blocked + redacted + detected); `order` default `desc`; `q` words matched by prefix, ranked by relevance when no `sort` is given (`30` §1a); `user` a user id, always the caller for a regular user; `group` a group id, All = everyone; `mcp=1` / `llm=1` only sessions with MCP / model calls; `client` an MCP client's name, present but empty = Unknown client; `server` a server key; `tool` a tool name, of that server when `server` is set). Session fields: `id`, `point` (`endpoint`, `gateway`, `endpoint,gateway`), `gateway`, `user_id`, `user_email`, `user_name`, `user_service`, `end_user`, `agent`, `agent_name`, `client_app`, `mcp_client`, `mcp_client_version`, `mcp_session`, `source`, `started_at`, `last_activity`, `last_model`, `turns`, `llm_calls`, `tool_calls`, `mcp_calls`, `mcp_latency_ms`, `errors`, `limited`, `prompt_tokens`, `completion_tokens`, `cached_tokens`, `total_tokens`, `cost` (0 for device records), `blocked`, `redacted`, `redirected`, `detected`, `chains`, `models[]`, `servers[]` (server, tools with call counts). `GET /ai/sessions/session?id=`, `GET /ai/sessions/trajectory?id=` (transcript with 300-character previews, verdicts, kill chains), `GET /ai/sessions/message?id=<session>&hash=<message>` (one message's whole text). Admins see every session; any other user only their own. `30-activity-reports-and-integrations.md` §3 |
| AI response actions (admins; `51-ai-response-actions.md` §5) | `GET /ai/controls[?past=1]` (active first; `past=1` adds lifted and expired; each with `state`, `hosts`, `applied`), `POST /ai/controls` `{effect: "kill"\|"probation", all \| users[] \| groups[] \| peers[] \| agents[] (IDs or glob patterns) \| sessions[], reason (required), expires_at}`, `PUT/DELETE /ai/controls/{id}`, `POST /ai/controls/{id}/lift` `{reason}`, `POST /ai/controls/bulk-lift {ids, reason}`, `POST /ai/controls/bulk-delete {ids}`, `POST /ai/controls/release-sessions {session_ids, reason}`. Sessions: `GET /ai/sessions?control=kill\|probation\|any&state=active\|idle\|finished\|ended` (each session carries `control` = applied by its host, `action` = in force now); `DELETE /ai/sessions/session?id=`, `POST /ai/sessions/bulk-delete {session_ids}` (admins; deletes everything the sessions recorded). Not for scripts: `/ai/controls/view`, `/ai/controls/report`, `/users/current/ai-controls` (hosts fetch and report) |
| Caller-scoped (any user, own view) | `GET /users/current/ai-access`; `GET /users/current/mcp-connections`, `POST /users/current/mcp-connections/{serverId}/oauth`, `POST /users/current/mcp-connections/complete`, `PUT /users/current/mcp-connections/{serverId}/headers`, `DELETE /users/current/mcp-connections/{serverId}`; `GET /users/{id}/gateway-sessions`; `GET /users/current/published-apps/host?host=`, `POST /users/current/published-apps/access` (`GET /users/current/published-apps` is always `[]`) |
| Published applications | `GET/POST /published-apps`, `PUT/DELETE /published-apps/{id}`, `GET /published-apps/check?domain=[&except=]`, `GET /published-apps/exists?domain=` (no token; `{published, version}`). `44-published-applications.md` §4 |
| AIDR (behaviour graph) | `GET /aidr/sessions`, `GET /aidr/graph`, `GET /aidr/observations`, `GET /aidr/detections`, `GET /aidr/search?q=` — all take `scope=source:<peerId>\|account\|actor:<id>\|session:<id>`, `since`, `until`. The former `/peers/{id}/aidr-snapshot*` paths answer 404 |
| Smart search / AI | `GET/POST /smartsearch`, `POST /ai/scanprompt` |
| Unauthenticated | `POST /register`, `POST /verify-recaptcha`, `GET /lookup-account?search=<subdomain>`, `GET /auth/tokens/{sessionId}`, `GET /getclient?os=windows\|macos-amd64\|macos-arm64` (301 to installer — currently redirects to filenames that return 404 on the CDN; use the dashboard download URLs instead) |

Not in this product (do not promise): `/networks`, `/networks/*/resources`, `/routers`,
`allow_extra_dns_labels`, account settings `dns_domain`, `lazy_connection_enabled`,
`routing_peer_dns_resolution_enabled`, `network_traffic_logs`.

---

## 3. Field reference (request bodies)

**Read the schema before any write.** This section is a hand-written digest of the
most-used bodies; the complete, generated list with every required field is
`references/33-api-request-schemas.md`, and the live, version-exact copy is served by
the customer's own server at `GET /api/support/openapi.yml` (admin token). A body that
misses a required field is rejected with `422` — never guess a body from the field
names you remember. In the Netzilo dashboard's AI assistant the `netzilo_api_schema`
tool does this lookup and a write proposal is refused until it has been called for that
exact method and path.

```bash
nz /support/openapi.yml | yq '.paths["/api/reports"].post.requestBody'     # live schema
```

**Account settings** (`PUT /accounts/{id}`): `{"settings":{peer_login_expiration_enabled, peer_login_expiration (s), peer_inactivity_expiration_enabled, peer_inactivity_expiration (s), regular_users_view_blocked, groups_propagation_enabled, jwt_groups_enabled, jwt_groups_claim_name, jwt_allow_groups:[…], extra:{peer_approval_enabled}}}` — send the full object (read it first).

**User** create: `{email, name, role:"owner|admin|user", auto_groups:[ids], is_service_user, password?, password_change_required?}`. Update: `{role, auto_groups, is_blocked, update_peer_groups}`. Read fields: `id, email, name, role, status (active|disabled|invited), last_login, auto_groups, is_current, is_service_user, is_blocked, issued, permissions.dashboard_view`.

**PAT**: `POST /users/{id}/tokens {name, expires_in (days 1–365), expirable (default true), scope: "" | "mcp"}` → `{plain_token, personal_access_token{id,name,hashed_token,expirable,expiration_date,created_by,created_at,last_used}}`. The value (`plain_token`) is in this answer only; management keeps the hash, and a list or read shows `hashed_token`. `expirable: false` (5.6.645+) makes a token that never expires: `expires_in` is then ignored and `expiration_date` is the zero date; the `personal.access.token.create` event carries `expires`. Prefer an expiring token and rotate it; keep never-expiring ones for service users whose loss would stop a service (an AI Gateway's service token, `27` §2), and revoke them when the service is retired. `scope: "mcp"` restricts the token to identifying its user to AI gateways (§1); omit it for automation. An expired PAT is refused, and management records `user.failedlogin` with `error_type: expired_token`, `token_name`, `expires_at` and the refused `request`, at most once a minute per token.

**Peer** update: `{name, ssh_enabled, login_expiration_enabled, inactivity_expiration_enabled, approval_required}`. Read: `id, name, ip, connection_ip, connected, last_seen, os, kernel_version, version, ui_version, groups[], ssh_enabled, user_id, hostname, dns_label, login_expiration_enabled, login_expired, last_login, approval_required, country_code, city_name, serial_number, geoname_id, meta.netzilo_meta{device_id, domain_name, is_firewall_enabled, is_disk_encryption_enabled, is_av_enabled, is_av_updated, is_screen_locked, is_os_updated, is_virtual_device, is_being_debugged, is_netzilo_container, is_netzilo_browser}`.

**Setup key**: `{name, type:"reusable|one-off", expirable, expires_in (s, 86400–31536000), revoked, auto_groups, usage_limit, ephemeral}` → read adds `key, valid, used_times, last_used, state (valid|overused|expired|revoked), updated_at`.

**Group**: `{name, peers:[peerIds]}` → `id, name, peers_count, issued (api|jwt|integration), peers[{id,name}]`.

**Policy**: `{name, description, enabled, any_check_must_pass, source_posture_checks:[ids], rules:[{id?, name, description, enabled, action:"accept", protocol:"all|tcp|udp|icmp", bidirectional, sources:[groupIds], destinations:[groupIds], ports:["443"], port_ranges:[{start,end}], allowed_routes:[cidr]}]}`.

**Route**: `{network_id (≤40), description, enabled, peer | peer_groups:[id], network (cidr) | domains:[…], keep_route, metric (1–9999), masquerade, groups:[dist], access_control_groups:[…]}`.

**Nameserver group**: `{name, description, nameservers:[{ip, ns_type:"udp", port}] (1–3), enabled, groups, primary (true iff domains empty), domains:[…], search_domains_enabled}`. **DNS settings**: `{disabled_management_groups:[ids]}`.

**Posture check**: `{name, description, checks:{nb_version_check{min_version}, os_version_check{android|ios|darwin{min_version}, linux|windows{min_kernel_version}}, geo_location_check{locations[{country_code, city_name}], action}, peer_network_range_check{ranges, action}, date_time_checks{rules}, netzilo_check{peer_domain_check, security_settings_check, advanced_settings_check}}}`.

**Integration**: `{platform, enabled, config:{…}}` — `twilio: {accountSid, authToken}`, `cloudflare: {tokenId, apiToken}`, `static: {stun_servers: "<json array string>", turn_servers: "<json array string>"}`. AI providers are not integrations: build their bodies from `POST /ai/providers` in `references/33-api-request-schemas.md`; the API key is never returned on read (`credential_set` only), and an empty `api_key` on `PUT` keeps the stored one.

**Event streaming**: `{platform:"s3"|"min.io", enabled, config:{bucket, access_key, secret_key, region, endpoint?}}`.

**Guardrail** (`/edge/guardrails`): `{name, description, severity:"low|medium|high|critical", context:[…] (only the first value is stored), rule_yaml, enabled}`.

**Filter** (`/edge/filters`): `{name, description, enabled, type:"endpoint"|"gateway" (empty = endpoint), groups:[ids], guardrails:[ids] (required for both types; `scanners` accepted as an alias), os:["Windows","Darwin","Linux","Android","iOS"] (endpoint, required), agents:[process path globs] (endpoint), models:["<providerId>/<model>" | "<providerId>/*"] (gateway), limits:[ids] (gateway), routing_rules:[ids] (gateway; omitted on update keeps them), mcp:[{server_id, tools:["*"] | [names]}] (gateway), virtual_mcps:[bundleIds] (gateway), gateways:[{name, url}] (gateway; http(s) URL, no path)}`. On an endpoint filter the gateway-only fields are reset to empty. There are no `posture_checks`, `any_check_must_pass`, `tools` or `tool_ids` fields any more. `29-edge-filters.md` §3.

**Provider** (`/edge/providers`): `{name, slug (the provider's ID: clients call its models <slug>/<model> on every gateway; derived from the name when empty, immutable after create, unique in the account), description, enabled, type (one of 33 types, e.g. openai, anthropic, azure, bedrock, ollama, vllm), base_url (required for ollama/vllm/sgl; may be a private RFC 1918/ULA address, never link-local), credential:{… per type, e.g. api_key}, extra_headers:{}, insecure_skip_verify, models:[{name, display_name, enabled}]}`; the credential is write-only (masked on read; sending the mask keeps it). `POST /edge/providers/discover` lists a provider's models. `45` §1.

**Limit** (`/edge/limits`): `{name, description, enabled, budget:{max_usd, reset}, tokens:{max, reset}, requests:{max, reset}}` — at least one of the three; `reset` is `hourly|daily|weekly|monthly|yearly`. Per user per gateway, lowest value wins across filters. `45` §2.

**MCP server** (`/edge/mcp-servers`): `{name, description, enabled, slug, connection:"http"|"sse"|"stdio", url | command, args, env, extra_headers, insecure_skip_verify, code_mode, auth_type:"none"|"headers"|"per_user_headers"|"oauth"|"per_user_oauth", headers, per_user_header_keys, oauth:{client_id, client_secret, authorize_url, token_url, registration_url, scopes, resource}, icon_url, docs_url}`. **MCP bundle** (`/edge/virtual-mcps`): `{name, description, enabled, slug, tools:[{server_id, tools:["*"] | [names]}]}`. `46` §7.

**Published application** (`/published-apps`): `{name, description, domain, target, groups, enabled, preserve_host, forward_credential, posture_checks, any_check_must_pass}` — `forward_credential` sends the signed-in user's token to the application as an Authorization bearer, for applications that verify users with Netzilo themselves, such as an AI gateway. `44-published-applications.md` §4.

Events: `{id, timestamp, activity, activity_code, initiator_id, initiator_name, initiator_email, target_id, meta{…}}`.

---

## 4. Recipes

Each body below is a working example, not a contract. Check the endpoint in
`references/33-api-request-schemas.md` before adapting one — a required field the example
happens not to need is still required of you.

### 4.1 Create a setup key for an autoscaling group
```bash
GID=$(nz /groups | jq -r '.[] | select(.name=="servers") | .id')
[ -z "$GID" ] && GID=$(nz /groups -X POST -d '{"name":"servers","peers":[]}' | jq -r .id)
nz /setup-keys -X POST -d "{\"name\":\"asg-web\",\"type\":\"reusable\",\"expirable\":true,\"expires_in\":2592000,\"revoked\":false,\"auto_groups\":[\"$GID\"],\"usage_limit\":0,\"ephemeral\":true}" | jq -r .key
```

### 4.2 Least-privilege policy: developers → servers on 22/443
```bash
DEV=$(nz /groups | jq -r '.[] | select(.name=="developers") | .id')
SRV=$(nz /groups | jq -r '.[] | select(.name=="servers") | .id')
nz /policies -X POST -d "$(jq -n --arg d "$DEV" --arg s "$SRV" '{name:"dev-to-servers",description:"",enabled:true,any_check_must_pass:false,source_posture_checks:[],rules:[{name:"ssh-https",description:"",enabled:true,action:"accept",protocol:"tcp",bidirectional:false,sources:[$d],destinations:[$s],ports:["22","443"],port_ranges:[],allowed_routes:[]}]}')"
# then disable the Default policy
DEF=$(nz /policies | jq -r '.[] | select(.name=="Default") | .id')
nz /policies/$DEF | jq '.enabled=false | .rules |= map(.enabled=false)' > /tmp/def.json && nz /policies/$DEF -X PUT -d @/tmp/def.json
```

### 4.3 Export everything (for backup or migration to a new server)
```bash
mkdir -p export && for r in accounts users groups setup-keys policies posture-checks routes dns/nameservers dns/settings profiles published-apps edge/guardrails edge/providers edge/limits edge/mcp-servers edge/virtual-mcps edge/filters integrations event-streaming ai/providers; do
  nz /$r > "export/$(echo $r | tr / _).json"; done
nz "/events/paginated?limit=1000&offset=0" > export/events_page0.json
```
Import order on the target: groups → posture-checks → policies → routes → dns → setup-keys
→ published-apps → guardrails → providers → limits → mcp-servers → virtual-mcps → filters
(filters reference all of the Edge objects by id, so they come last). Strip
`id`/timestamps and remap group, guardrail, provider, limit and MCP ids by name; model
grants are `<providerId>/<model>`, so rewrite the provider part. Send each provider's
`slug` with it, so the clients' `<ID>/<model>` names stay the same on the target
(`45-ai-gateway-providers-and-limits.md` §1.1). Provider credentials are
masked in the export and must be re-entered; users' MCP sign-ins and the admin's shared
sign-in are not exportable and are redone on the target. Users are recreated via the identity provider
(`04-identity-and-sso.md`); peers must re-enrol (keys live on devices).

### 4.4 Find and clean stale peers
```bash
nz /peers | jq -r --arg cutoff "$(date -u -d '-30 days' +%FT%TZ 2>/dev/null || date -u -v-30d +%FT%TZ)" '.[] | select(.connected==false and .last_seen < $cutoff) | .id' > stale.txt
jq -Rn '{peer_ids:[inputs]}' stale.txt | nz /peers/bulk-delete -X POST -d @-
```

### 4.5 Audit who accessed what
```bash
nz "/events/paginated?limit=500&code=peer.access.blocked&code=policy.evaluation&code=peer.tunnel.established&code=peer.access.target&date_from=$(date -u -d '-7 days' +%FT%TZ)" | jq '.events[] | {timestamp, user:.initiator_email, code:.activity_code, target:.target_id, meta}'
# current clients: policy.evaluation (not_applied[] = blocked by posture), peer.tunnel.* per tunnel,
# peer.access.target rows with id flow-<n> are merged 30-second host access windows (30 §1)
```

### 4.6 Rotate an automation token
```bash
SVC=$(nz "/users?service_user=true" | jq -r '.[] | select(.name=="automation") | .id')
nz /users/$SVC/tokens -X POST -d '{"name":"ci-'$(date +%Y%m)'","expires_in":90}' | jq -r .plain_token
nz /users/$SVC/tokens | jq '.[] | {id,name,expiration_date,last_used}'   # then DELETE the old id
```

### 4.7 Live peer status stream
`GET /peers-stream` (`text/event-stream`): one `data:` line with the full peer array, its
`connected` flags read across every management instance, then the response ends
(5.6.647+; it used to stay open about 10 s for a second round). It sends
`X-Accel-Buffering: no`, so an nginx in front passes it through unbuffered. Poll it, or
use `GET /peers`, for status over time.

---

## 5. Client-side automation

- **Enrollment in IaC:** `netzilo up --setup-key "$KEY" --management-url https://<domain> --hostname "$NAME"` in cloud-init/Ansible; idempotent (`Already connected`).
- **Headless as a user:** `NETZILOPAT=nzl_… netzilo up`, or `netzilo deploy-user` to
  create user+PAT in one step (`05-client-install-and-deploy.md` §8.3).
- **Health check:** `netzilo status --json | jq '.management.connected and .signal.connected'`.
- **Force map refresh after policy changes:** `netzilo refresh`.
- **PowerShell:** `Invoke-RestMethod -Uri "$Base/api/users" -Headers @{Authorization="Token $Pat"}`
  works the same way as the `curl` examples above for bulk user and group provisioning.

---

## 6. Rate limits, pagination, gotchas

- No documented rate limiting; be polite (the server buffers `GET /accounts` requests).
- `GET /events` returns everything — use `/events/paginated` (`limit` ≤ 1000).
- `PUT` endpoints replace the object; always `GET` first, modify, `PUT` back.
- Group deletion fails while the group is referenced anywhere (policies, routes, DNS,
  setup keys, users, profiles, filters).
- Deleting a user deletes their peers, and on self-hosted also the IdP user.
- Free-plan servers return `maximum number of users reached` (>4 users) and
  `maximum number of personal peers reached` (>99 peers); Enterprise/MSP have no limits.
- The API is labelled Beta in the docs; test destructive scripts against a small group
  first.

### 6.1 Reading a large collection without drowning in it

An agent's tool result is capped and truncated when it overflows — sometimes mid-object,
so what survives no longer parses. A 50 KB JSON dump crowds out the reasoning it was
fetched for, and the three records that answered the question are the ones that got cut.
Fetch narrowly, then summarise.

- **Never bulk-`GET /api/events`.** It returns the account's entire history in one
  response and takes no parameters to bound it. Use `/api/events/paginated`, which is the
  only list endpoint in this API that paginates at all (§7).
- **Bound every event query by time and by code.** `date_from` and `date_to` take the
  window, `code` filters by activity string and may be repeated for several codes, `limit`
  is 1–1000 and `offset` walks the pages. There is no `page_size` — and an unknown
  parameter is ignored silently rather than rejected, so you get the default 25 rows back
  while believing you asked for a thousand.
- **Ask for the narrowest window that can answer the question.** An hour either side of a
  known occurrence, not the last thirty days. Widen only when the narrow window comes back
  empty, and state which window you used when you report what you found.
- **Fetch the object, not the list.** Apart from events and the AIDR feeds, list endpoints
  return everything they hold, so take one list read, keep the ids, and go back with
  `GET /api/peers/{id}` or `GET /api/policies/{id}` for the objects the case is about.
- **Verify parameter names against `references/33-api-request-schemas.md`** before you use
  them; it lists every documented query parameter per endpoint. Free-text search on events
  is `q`; `expand` exists on `GET /api/profiles` and nowhere else; `search` exists on
  `GET /api/lookup-account` and nowhere else. Do not carry a parameter over from another
  product's API — it changes nothing and the result quietly misleads you.
- **Summarise rather than paste.** Report the counts, the distinct actors and the two or
  three records that carry the argument, and keep the ids so any of it can be refetched.

Two calls that are correct as written:

```bash
# blocked-access events for one user, three-hour window
nz "/events/paginated?date_from=2026-09-17T07:00:00Z&date_to=2026-09-17T10:00:00Z&code=peer.access.blocked&user=$UID&limit=200"

# one peer's AIDR detections in the same window, from the behaviour-graph feed
nz "/aidr/detections?scope=source:$PEER&since=2026-09-17T07:00:00Z&until=2026-09-17T10:00:00Z"
```

## 7. How the API reports failure

Status codes are not what most clients expect, and several distinct failures collapse
into one message. Script against this, not against convention.

| Code | Meaning |
|---|---|
| 401 | Authentication failed. The body always says `token invalid` |
| 403 | Authenticated but not permitted: wrong role, or a plan gate |
| 404 | Object or tenant does not exist |
| 409 | Conflict: the name is taken, or a plan limit was reached |
| 412 | A precondition failed, such as a uniqueness rule or a missing geolocation database |
| 422 | **Field validation failed.** Note this is 422, not 400 |
| 400 | A malformed request, including an oversized upload |
| 500 | An internal error, and also see the group-deletion trap below |

**Every authentication failure looks identical.** An expired token, a mistyped token and
a malformed header all return `token invalid`. The API cannot tell you which. Two
messages are distinct and worth recognising: `no valid authentication provided` means the
authorization header was missing or unreadable, and a message about the user having no
access or being blocked means the account is blocked rather than the token being wrong.
On Cloud, where there are no server logs to consult, re-issue the token rather than
trying to diagnose further.

**Deleting a group returns 500 when the group is still in use.** The server knows exactly
what references it and says so in its own log, but that reason is not sent to the caller.
Treat a 500 from a group deletion as "still referenced" rather than as a server fault,
and check policies, routes, DNS nameserver groups, setup keys, users, profiles and
filters for the group's identifier. Disabled DNS-management groups and identity-provider
validator groups also block deletion and are the two people forget.

**Tokens are scoped by role, plus one optional narrowing.** A personal access token
carries everything its owner's role allows; the only per-token restriction is
`scope: "mcp"`, which reduces it to identifying the user to AI gateways (§1). There is no
other per-endpoint scoping, so least privilege means choosing the role, not the token.
Expiry is between one and 365 days and nothing warns you before it lapses.

**There is no API version to pin to.** The prefix carries no version number.

**There is no idempotency mechanism.** A retried create can produce duplicates. Only
group and nameserver-group names are unique, so scripts that retry must check before
creating.

**Silent limits to design around**

- Only the paginated events endpoint paginates. Every other list returns everything.
- A `limit` outside one to a thousand is ignored silently and the default of 25 is used.
  A bad value under-fetches instead of erroring.
- A search term longer than 500 characters is silently truncated.
- Tenant logo uploads above 500 KB return 400 with a message naming the limit.
- Devices batch their own events; the server caps a batch and says so.

**Endpoints worth knowing that are easy to miss:** activity events can be created as well
as read, which lets external tooling write into the audit trail. Any path under the
internal prefix is reserved for the platform, uses a different credential, and is not for
customer use.
