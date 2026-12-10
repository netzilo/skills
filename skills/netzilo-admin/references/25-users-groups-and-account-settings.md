---
id: '25'
title: Admin Skill — Users, Agents (Service Users), Groups and Account Settings
requires:
- api
executable_on:
- dashboard-assistant
- netzilo-harness
- human-operator
chars: 25176
sections:
- id: '1'
  title: Roles and visibility
  chars: 1294
- id: '2'
  title: Users page — reference
  chars: 2211
- id: '3'
  title: Groups
  chars: 840
- id: '4'
  title: Account settings — reference
  chars: 11104
- id: '5'
  title: API
  chars: 1653
- id: '6'
  title: Procedures
  chars: 1403
- id: '7'
  title: Diagnosis
  chars: 3329
- id: '8'
  title: Rules that refuse a change, and why
  chars: 2738
---
# Admin Skill — Users, Agents (Service Users), Groups and Account Settings

**Dashboard:** Team → **Users** (`/team/users`), Team → **Agents** (`/team/service-users`),
user detail (`/team/user?id=`), **Settings** (`/settings`: Authentication, Groups,
Permissions, Plans & Billing, Tenant; self-hosted servers have no Plans & Billing tab). **API:** `/api/users`, `/api/users/{id}/tokens`,
`/api/groups`, `/api/accounts/{id}`, `/api/tenant`.

Identity-provider tasks (passwords policies, MFA enforcement, SSO federation, SMTP) are
in `04-identity-and-sso.md`; this skill is the Netzilo-account side.

---

## 1. Roles and visibility

| Role | Can | Cannot |
|---|---|---|
| **Owner** (one per account) | everything, incl. Plans & Billing, Tenant (logo, delete tenant), transfer ownership | — |
| **Admin** | all administration | owner-only items above |
| **User** | `/workplace` portal (applications, devices, the AI Workspace — the last only when a gateway filter grants them something), own profile & access tokens; sees only own peers and what policies allow | any admin page ("You don't have access to …") |
| **Agent** (service user) | API access with the role given (`user` = read, `admin` = write) | interactive login |

**Disable portal access for regular users** (Settings → Permissions) sends users to
`/install` instead of `/workplace`.

Transferring ownership: Team → Users → user → User Role → Owner → confirm "Transfer
Ownership?" — the current owner becomes Admin.

**Profile Settings** (account menu → Profile Settings, `/team/user`) is where a regular
user manages themselves: Name, E-Mail, Status and Last login read-only, and their own
**Access Tokens** (Create Access Token: Name, **This token expires** — "Disable to create a token that never expires" — and Expires in 1–365 days; delete). The
**AI Gateway** token the Workplace creates for them appears in the same list.

---

## 2. Users page — reference

Text: "Manage users and their permissions. Same-domain email users are added
automatically on first sign-in."

Columns: Name (avatar; "You"; clock icon = invited, ban icon = blocked; e-mail), Role
(Owner/Admin/User), Status (Pending = invited, Blocked, Active), Groups (auto-groups),
**Block User** toggle (not for self/owner), Last Login, Delete (not for self/owner;
"Deleting this user will remove their devices and remove dashboard access.").

**Add User** modal: name (first and last name required), e-mail, role (Owner hidden),
**Auto-assigned groups** ("Groups will be assigned to peers added by this user."),
**Email invitation** (default; needs SMTP on the identity provider) or **Create
password** (rule: ≥8 chars, upper, lower, digit, one of `@$!%*?&`; credentials shown
once; user must change at first login).

User detail: Name (editable), E-Mail, Status, Block User, Last login, **MFA** (Active →
**Reset MFA**, or Not Enrolled), **Auto-assigned groups**, **User Role**, **Password →
Change Password**, **Save Changes** (asks "Would you like to apply group change to
user's peers?"), **Access Tokens** (own profile, Agents, and regular users): name,
expires in 1–365 days; token shown once. A token created here is unscoped (it carries
the owner's role); the Workplace's **AI Gateway** token is the `mcp`-scoped kind, 90
days, good only for identifying the user to AI gateways
(`47-agentic-access-workplace.md` §2).

Agents page: "Use agents to create API tokens and avoid losing automated access." →
**Create Agent**: name, role. An agent's detail page shows only Name, Status, **User Role**,
**Save Changes** and **Access Tokens** — no E-Mail, Block User, Last login, MFA,
Auto-assigned groups or Password rows (an agent has no interactive login).

An Agent with role **Admin** is also how a customer's web proxy authenticates when it
forwards its users to a published application and names each one (`44-published-applications.md`
§6.1). Its token's name names the PATs it then creates on regular users (one per user,
365 days, visible under that user's **Access Tokens**) and their tunnels; deleting such a
PAT is harmless, the next request makes a new one.

---

## 3. Groups

- Created implicitly wherever a group selector accepts a typed name + Enter, or via
  `POST /api/groups`.
- Membership sources: manual (Peers), setup-key auto-groups (new peers), user
  auto-groups → user's peers (**Enable user group propagation**), JWT claims (**Enable JWT
  group sync**, name-matched to existing groups; never created), integrations.
- **Settings → Groups** table: usage counts across Setup Keys, Peers, DNS, Access
  Controls, Network Routes, Users, Profiles, Filters; **Delete** only when unused
  ("Remove dependencies to this group to delete it."). `All` is immutable.

Naming guidance: role groups (`developers`, `finance`), resource groups (`dc-routers`,
`prod-db`), platform groups (`windows-laptops`), AI groups (`ai-users`, `agents`). Keep
names stable — JWT sync and scripts match by name.

---

## 4. Account settings — reference

| Tab | Setting | UI help | Field |
|---|---|---|---|
| Authentication | **Peer login expiration** | "Request periodic re-authentication of peers registered with SSO." | `peer_login_expiration_enabled` |
| Authentication | Expires in (1–180, Days/Hours) | "Time after which every peer added with SSO login will require re-authentication" | `peer_login_expiration` (seconds; default 24 h) |
| Authentication | **Peer inactivity expiration** + Expires in | "Expire inactive peers automatically" / "Time after which peer is expired" | `peer_inactivity_expiration_enabled`, `peer_inactivity_expiration` |
| Authentication | **Enforce interactive authentication only** with **Disable PAT usage** and **Disable setup key usage** | "Allow only interactive sign-in and turn off the non-interactive ways below." / "Refuse every user's personal access tokens, service users' included, on the API and on device login." / "Refuse new device registrations with a setup key. Devices already registered keep working." | `pat_usage_disabled`, `setup_key_usage_disabled` (both off by default; left out of a `PUT`, the stored value is kept). §4b |
| Authentication | **Expire All Logins** (red card, last; owners and admins) | "Signs every user out. …" | `POST /api/accounts/{id}/expire-logins`. §4b |
| Groups | **Enable user group propagation** | "Allow group propagation from user's auto-groups to peers, sharing membership information." | `groups_propagation_enabled` |
| Groups | **Enable JWT group sync** | "Sync groups from JWT claims to the user's auto-groups, granting and revoking membership as the claim changes. Only groups that already exist in Netzilo are matched — groups are never created from a token." | `jwt_groups_enabled` |
| Groups | JWT claim | "Specify the JWT claim that carries the user's group names, e.g., roles or groups…" | `jwt_groups_claim_name` |
| Groups | JWT allow group | "Limit access to Netzilo for the specified group name… To use the group, you need to configure it first in your IdP." Warning: "To prevent losing access, ensure you are part of this group." | `jwt_allow_groups` |
| Permissions | **Disable portal access for regular users** | "Access to the application portal(i.e. /workplace) will be disabled for non-admin users." | `regular_users_view_blocked` |
| Permissions | **Allow regular users to use the AI Assistant** + **Allowed groups** | "Admins always have the AI Assistant. When enabled, regular users in the groups below also get it on the Workplace page, for their own devices." | `user_ai_assistant_enabled` (boolean) and `user_ai_assistant_groups` (group ids). Both are needed: the switch on and the user in one of the groups; an empty list admits nobody. The server reports the outcome per user as `permissions.ai_assistant` on the user record (`GET /api/users?self=true` for the user themselves). A regular user admitted this way works with their own permissions — see `39-end-user-self-service.md` |
| Permissions | **Allow clientless access** + **Gateway proxy address** | "Users reach internal resources from a browser with only the Netzilo extension, through a Netzilo gateway." / "The host:port browsers are pointed at. By default this server on port 8443; change it if the gateway is hosted elsewhere." | `clientless_access_enabled` (boolean) and `clientless_proxy_address` (`host:port`; empty = this server on 8443). The switch gates automatic routing only; a profile's Custom PAC is served regardless. Changes are logged as *Account clientless access enabled/disabled* and *Account clientless proxy address updated*. How it works, the gateway and the profile's Proxy tab: `43-clientless-access-gateway.md` §3 |
| Permissions | **Allow published applications** + **Application domains** | "Administrators can publish private web applications." / "The domains you publish under and the reverse-proxy addresses their wildcard records point at." Each domain row has **Verify** (the wildcard record's answer) | `published_apps_enabled` (boolean; off = nothing is published) and `published_app_domains` (`[{domain, addresses[]}]`; on a multi-tenant server every published address must fall under one). `44-published-applications.md` §3 |
| Plans & Billing (owner; hidden in MSP mode, which every self-hosted installer turns on) | current plan, usage, Upgrade/Downgrade, payment portal | Free 5 users/100 peers; Professional; Enterprise (Profiles) | `POST /api/tenant/subscription` |
| Tenant (owner) | **Company Logo** (PNG/JPG/SVG ≤ 500 KB), Tenant Name, **Tenant ID** (for support), **Delete Tenant** (irreversible) | | `/api/tenant/logo`, `DELETE /api/accounts/{id}` |

Cloud only: peer approval (`extra.peer_approval_enabled`), acted on per peer.

### 4a. Admin access restriction (Settings → Permissions → Restrict admin access, owner)

With **Restrict admin access** on (the list of **Allowed IP addresses** appears under it; saved with **Save Changes**), owners, admins and service users may use Management only
from the listed addresses: the dashboard and the REST API with a session or a personal access
token, and a device login carrying their token. Outside the list every such request is
refused, `403` / `PermissionDenied` "admin access is not allowed from <address>". There is no
reduced view. Regular users are not affected, and neither are devices registering with a setup
key or devices already connected.

- **Entries** (up to 64, IPv4 or IPv6): a single address `203.0.113.7`, a range
  `203.0.113.10-203.0.113.50`, a CIDR `198.51.100.0/24`. Refused: an entry that admits every
  address (`0.0.0.0/0`, `::/0`) and an IPv6 address with a zone (`%eth0`). Repeats are dropped.
  Both fields of the `PUT` are required (`400` otherwise).
- **Saving.** Only an owner may change it. Turning it on needs at least one entry, and the
  caller's own address must be in the list; otherwise the save is refused with
  "your address <A> is not in the allowed ips" (`422`) and nothing changes. Before turning it
  on, list every address admins work from, and the egress addresses of every gateway or
  automation that uses a service user's token.
- **API**: `PUT /api/tenant/admin-access {"enabled": true, "allowed_ips": ["…"]}`; the state is
  in `GET /api/tenant` as `admin_access_restricted` and `admin_allowed_ips`.
- **Audit**: each refusal is a *User failed login* event with `error_type: ip_not_allowed`,
  `auth_method` (`jwt`, `pat`, `grpc`) and the address, at most once a minute per user and
  method. A refused request is not recorded as a login and does not mark its access token
  used. Changes are *Tenant updated*.
- **Locked out** (an admin's address changed): the server operator turns it off with the
  internal API token, keeping the list:
  `curl -X POST https://<domain>/api/internal/tenants/<Tenant ID>/admin-access/disable -H "Authorization: Bearer <InternalAPIToken from management.json>"`
  (the Tenant ID shown under Settings → Tenant; the account ID works too).
- **Several Management instances:** a change (turning it on or off, the list, the internal
  disable) can take up to 5 minutes to apply on the other instances, the life of their local
  account cache.
- **Depends on the reverse proxy** setting the client address: `01-server-install.md` §1.7.
  Run its test before turning this on.

### 4b. Interactive authentication only and Expire All Logins (Settings → Authentication)

**Enforce interactive authentication only** turns off the ways in that skip the identity
provider's password and MFA. The master switch is on while either switch below it is;
turning it on turns both on. Saved with **Save Changes**.

- **Disable PAT usage** (`pat_usage_disabled`): every personal access token of the account is
  refused, service users' included, MCP clients' too: the REST API answers `403`
  "personal access tokens are disabled for this account", a device login with `--pat` gets
  `PermissionDenied` with the same text, MCP OAuth issues no token (`access_denied`).
  Tokens can still be created and deleted. **Netzilo gateways, the AI gateway and automation
  use service users' tokens and stop working**: check before turning it on. A token cannot
  turn it off again (it is refused): use a dashboard session.
- **Disable setup key usage** (`setup_key_usage_disabled`): a registration with a setup key is
  refused (`PermissionDenied` "setup keys are disabled for this account") before the key's
  use is counted. Devices already registered with a key keep working (the key is checked
  only at registration); one that must register again (reinstall, lost `config.json`) is
  refused while it is on.
- Audit: each refusal is a *User failed login* event, `error_type` `pat_disabled` or
  `setup_key_disabled` (REST refusals at most once a minute per token); the switches record
  *Account personal access tokens disabled/enabled* and *Account setup keys disabled/enabled*.

**Expire All Logins** (owners and admins; `POST /api/accounts/{id}/expire-logins`, answer
`{"expired_peers": n, "idp_signed_out": bool, "idp_error": "…", "not_before": "<time>"}`):

- the identity provider (Netzilo's ZITADEL) ends every session and token of the account's
  users: the next sign-in asks for the password and MFA again;
- every JWT issued before `not_before` is refused (dashboard, API, device login, the gateway
  session list), MCP OAuth tokens and refresh grants from before too;
- every device a person added with SSO, or with their own PAT, is expired: it disconnects,
  shows **Login required** and reconnects with its address and groups after its user signs in
  again. Setup-key devices and service users' devices (routing peers, gateways added with a
  service token) stay connected. Browser sessions of the clientless gateway and
  published-application tunnels are expired too and sign in again on their next request.
  With a management image built before 10 December 2026, 12:00 UTC, a device that signed
  in again could stay unreachable from some peers until an unrelated change; save any
  policy unchanged after the users are back, or update management
  (`02-server-operations.md` §24.7);
- personal access tokens are not logins and keep working; the clicking admin is signed out too.
- Event *All logins expired* (`account.logins.expire`) with `expired_peers` and
  `idp_signed_out`; `idp_error` says why the identity provider did not sign users out.
- **Self-hosted:** the identity provider sign-out needs the ZITADEL release that ships with
  this version (`install-netzilo.sh --upgrade`); with an older one the answer has
  `idp_signed_out: false` and `idp_error` "the identity provider cannot sign users out: update
  ZITADEL …", while devices and old tokens are still expired. With several ZITADEL replicas,
  use it only once all run the new release.
- A user who signs in without a password prompt right after: an external identity provider
  federated into ZITADEL (Entra ID, Google) still has its own session; end it there.
- Several Management instances: the gateway session list applies the switches within a minute
  (its cache); everything else at once.

---

## 5. API

Prefer this over dashboard clicking when you hold an API token: read the current
object, change one field, write it back, then re-read to verify. Ask the customer for a
token as described in `00-operator-playbook.md` §4.1. Remember every `PUT` replaces the
whole object — always `GET` first.

```
GET /api/users[?service_user=true|false] ; POST /api/users ; GET/PUT/DELETE /api/users/{id}
PUT /api/users/{id}/password ; PUT /api/users/{id}/name ; POST /api/users/{id}/invite
GET/DELETE /api/users/{id}/auth-factors
GET/POST /api/users/{id}/tokens ; GET/DELETE /api/users/{id}/tokens/{tid} ; POST /api/tokens/revoke
GET/POST /api/groups ; GET/PUT/DELETE /api/groups/{id}
GET /api/accounts ; PUT /api/accounts/{id} {"settings":{…}} ; DELETE /api/accounts/{id}
POST /api/accounts/{id}/expire-logins
GET/PUT /api/tenant
```
Create user: `{"email":"j.doe@example.com","name":"Jane Doe","role":"user","auto_groups":["<gid>"],"is_service_user":false,"password":"…","password_change_required":true}` (omit password to invite by e-mail).
Update user: `{"role":"admin","auto_groups":[…],"is_blocked":false,"update_peer_groups":true}`.
Agent: `{"name":"automation","role":"admin","auto_groups":[],"is_service_user":true}`, then `POST /api/users/{id}/tokens {"name":"ci","expires_in":90}` → `plain_token`.
Token body: `{name, expires_in (1–365 days), scope: "" | "mcp"}` — leave `scope` empty for automation; `"mcp"` yields a token that can only identify its user to AI gateways (`GET /api/users`, `/api/users/current/ai-access`, `/api/users/current/published-apps…`), which is what the Workplace creates for users (`09-api-and-automation.md` §1).

---

## 6. Procedures

- **Onboard a team**: create groups → create users (invite or password) with auto-groups
  → enable group propagation → policies per group. With SSO, rely on same-domain
  auto-join and JWT group sync.
- **Offboard**: Block User first (immediate, reversible: peers disconnected), then Delete
  (removes peers; on self-hosted also the identity-provider user). Rotate any Agent
  tokens the person knew. Their own tokens, including the `mcp`-scoped AI Gateway one,
  go with the user; a gateway may honour a cached token for up to a minute.
- **Give a user a token for the AI gateway**: nothing to do as an admin — the user
  creates it in a gateway or MCP server dialog at Workplace → AI Workspace (90 days, scope `mcp`) and manages it under
  Profile Settings → Access Tokens. Grants come from a gateway filter on their group
  (`29-edge-filters.md` §2), not from the token.
- **Least-privilege admins**: keep one Owner, few Admins; use Agents with `user` role for
  read-only automation.
- **Restrict who can log in at all**: JWT allow group (put admins in it first) or the
  identity provider's own assignment.
- **Session hygiene**: Peer login expiration 8–24 h for laptops; inactivity expiration for
  contractors; setup keys for servers.
- **Rebrand**: Settings → Tenant → Company Logo (also shown on the login page on
  self-hosted when the identity provider has no logo).

---

## 7. Diagnosis

| Symptom | Cause | Fix |
|---|---|---|
| Invited user never gets the e-mail | identity provider has no SMTP (self-hosted default) | configure SMTP (`04` §6) or use Create password |
| Invite refused with `IdP manager must be enabled to send user invites` (HTTP 412) | the server has no identity-provider manager configured, so it cannot create the IdP user or send mail | use **Create password**; or configure the IdP manager (`04` §8) |
| Invite refused with `the Zitadel IdP must be configured to send user invites` (HTTP 412) | invites create the user in Zitadel; this server has no Zitadel client configuration (another IdP manager) | use **Create password**; or configure Zitadel (`04` §8) |
| "If a user already has a Netzilo account, you can't invite them" | e-mail already exists | they log in; same-domain auto-join |
| User logs in but sees only Workplace | role `user` | change role |
| User sees `/install` only | Permissions → portal disabled, or `dashboard_view` blocked | toggle |
| User's peers lack the groups | propagation off, or Save Changes answered "No" to applying to peers | enable propagation; save with Yes |
| JWT groups not syncing | claim name wrong or **empty** (management log: `JWT groups are enabled but no claim name is set`, ERRO); group names differ from token values; groups don't exist; the save failed (`jwt group sync: account <id> not saved …`, ERRO) | set the JWT claim; create groups with the exact names; a failed save is retried at the user's next sign-in |
| Groups from the IdP appear a moment after sign-in, not at once | by design (5.6.644+): token groups are applied about 0.5 s after the sign-in, in one save per account, plus any wait for the account's other writers | nothing; check again after a few seconds |
| Everyone locked out after enabling JWT allow group | admins not in the group | fix IdP group; or `PUT /api/accounts/{id}` via an Agent token to clear `jwt_allow_groups` |
| Cannot delete a group | still referenced | Settings → Groups usage counts |
| Cannot delete/demote Owner | by design | transfer ownership first |
| `maximum number of users reached` (HTTP 409 on `POST /api/users`) | Free plan (5 users, Agents included) | delete a user or upgrade (`31` §2). Treat the plan as the cause **only** when this exact text is returned; a 409 with any other body (e.g. an existing e-mail) is not a limit |
| Token creation fails for another human user | admins and owners manage tokens on their own profile, on Agents and on **regular users**; never on another admin's or owner's | for an admin or owner, they create it themselves; otherwise use an Agent |
| Access token stopped working | expired (1–365 days) or deleted; user blocked. An expired one leaves a `user.failedlogin` event with `error_type: expired_token` and the token's name (at most one a minute per token) | new token; for a service that must not stop, a token that never expires (**This token expires** off) or one the service renews itself (the AI Gateway does, `27` §2) |

Events: `user.invite`, `user.join`, `user.role.update`, `user.block/unblock`,
`user.delete`, `user.group.add/delete`, `service.user.create/delete`,
`personal.access.token.create/delete`, `group.add/update/delete`,
`account.setting.*`, `transferred.owner.role`, `tenant.updated`, `subscription.updated`.

## 8. Rules that refuse a change, and why

These are deliberate protections, not faults. An admin who does not know them files a
ticket; an admin who does moves on.

| Attempt | Result | Why |
|---|---|---|
| Delete your own account | `self deletion is not allowed` | Prevents locking the account out |
| Delete the Owner | `unable to delete a user with owner role` | Transfer ownership first |
| Block the Owner | Refused | The Owner is always reachable |
| Block or unblock yourself | `admins can't block or unblock themselves` | Same reason |
| Change your own role | `admins can't change their role` | Prevents self-escalation; another admin must do it |
| Grant or remove the Owner role | Only the Owner may | Ownership transfers are owner-initiated |
| Invite someone directly as Owner | Refused | Create then transfer |
| Create a token for another admin or owner | Refused | Admins and owners may create, list and delete tokens only on their own profile, on Agents and on regular users: a token acts with its owner's full role, so one for an equal or higher role would be an escalation. A regular user's token acts as that user, through the API and the gateway, and its use is recorded as them |

The role selector on a user's page is simply disabled in these cases, with no explanation
on screen. When an admin reports that they "cannot change a role", check this table
before looking for a fault.

**Service users count toward the Free plan's user limit.** Creating an Agent on a Free
account consumes one of the five seats, even though Agents are excluded from marketplace
billing counts. See `31-plans-limits-and-billing.md`.

**A group cannot be deleted while anything references it.** Policies, routes, DNS
nameserver groups, setup keys, users, profiles and filters all count, and so do two that
are easy to miss: groups used by disabled DNS management, and groups bound to an
identity-provider validator. Through the API this surfaces as an unhelpful 500, so check
references rather than assuming a server fault (`09-api-and-automation.md` §7). The
dashboard disables the delete control instead and explains it in a tooltip. The `All`
group cannot be deleted at all.

**Plan and device counts reconcile once a day.** A plan change can take up to
twenty-four hours to be reflected in every gate.

**A downgrade is refused while the account is over the target plan's limits.** The
dashboard says `Please reduce number of users to 5 in order to be able to downgrade.` or
`Please reduce number of peers to 100 in order to be able to downgrade.`; the API answers
`Can't downgrade because of plan limitation. Please reduce the number of users or peers.`
(HTTP 400). Remove the excess first (`31-plans-limits-and-billing.md` §4).
