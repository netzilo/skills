---
id: '30'
title: Admin Skill — Activity Events, Reports, Dashboard Home and Integrations
requires:
- api
executable_on:
- dashboard-assistant
- netzilo-harness
- human-operator
chars: 49526
sections:
- id: '1'
  title: Activity → Events
  chars: 12743
- id: 1a-edge-sessions-ai-sessions
  title: 1a. Edge → Sessions (AI sessions)
  chars: 3682
- id: '2'
  title: Reports
  chars: 3523
- id: '3'
  title: Dashboard home
  chars: 10338
- id: '4'
  title: Integrations
  chars: 9872
- id: '5'
  title: Procedures
  chars: 2160
- id: '6'
  title: Diagnosis
  chars: 6222
---
# Admin Skill — Activity Events, Reports, Dashboard Home and Integrations

**Dashboard:** Activity → **Events** (`/activity`), Activity → **AI Sessions**
(`/ai-sessions`), Activity → **Reports** (`/reports`), **Dashboard** (`/dashboard`),
**Integrations** (`/integrations`). **API:** `/api/events/paginated`, `/api/ai/sessions`,
`/api/reports`, `/api/stats`, `/api/integrations`, `/api/event-streaming`,
`/api/smartsearch`.

This is the evidence layer: every administrative change, access decision, DLP action and
AI verdict lands here. Use it to prove what happened, to tune policies, and to feed a
SIEM.

Pull evidence through the API rather than reading the screen: the dashboard's CSV export
covers only the page on display, while `GET /api/events/paginated` returns up to 1000
rows per call with filters. Ask the customer for a token as described in
`00-operator-playbook.md` §4.1 — a read-only agent token is enough for everything in
this file except changing integrations.

---

## 1. Activity → Events

Header shows the total count. Two status cards link to Integrations: **Event Streaming**
(Enabled when an S3/Min.io target exists) and **AI Insights** (Enabled when an AI
provider is configured).

Controls:

| Control | Behaviour |
|---|---|
| Search box | keyword search ranked by relevance ("Ranked by relevance"); with AI Insights enabled, the ✦ button runs **AI Smart Search** in natural language ("Who uploaded a file to Dropbox last week?") and stores the answer as an `ai.insight` event with cited events/recordings |
| Date range | default last 14 days |
| Event types | multi-select grouped by category: Administration, Access Control, Data Exfiltration, Policy Violation, Suspicious, Investigation, AI Edge; its search matches the event name and the code. It also lists codes that are no longer recorded (`rule.*`), so old rows stay filterable |
| User | single user (or "Netzilo System") |
| Rows per page | 10 / 25 / 50 / 100 (server-side pagination) |
| Download CSV | exports the **current page** only: Timestamp, User, Email, Event (code), Source, Target, More Information |
| Reset filters | clears everything |

Row anatomy: category icon with +/×/change badge, initiator (name, e-mail; "System" for
automatic actions; hover for location when known), timestamp, description, copy raw JSON
(hover). Special rows: `session.recorded` → play the recording; `aidr.trajectory`
("Session trajectory is available for `<agent>` on `<peer>`", only on rows an older server
recorded; current servers no longer create it) → **View session** (opens it in the
Agentic Activity window, §3); `aidr.graph` ("Session snapshot") → **View behavior
graph** (now created for browser tab sessions only; device rows from earlier stay);
events with a kill chain → **View kill chain**; `ai.insight` → AI answer with citation
cards.

**Where an event came from (`real_ip`).** Every event recorded from a request carries the
address it came from as `real_ip`, with `location_country_code` and `location_city_name`
(from the server's GeoLite database, `02` §18), and the row ends with "from `<ip>`
`<country>`, `<city>`":

| Event | `real_ip` is |
|---|---|
| a change in the dashboard or API (admin events), sign-ins, published-application and MCP sign-in events | the browser's or API caller's address |
| what a device reports (tunnel, access, AI, browser, workspace events), refusals (`peer.sync.refused`, `peer.version.refused`, `peer.attestation.failed`), failed peer logins (`user.failedlogin` with `auth_method` `setup_key`/`sso`) | the address the device's request came from |
| events Management records about a peer without a request of it (`policy.evaluation` under server-side network maps, `peer.access.granted`/`blocked`, `peer.login.expire`) | the peer's last known public address |
| access flows (merged host-access windows, below) | the address the windows were reported from, stored encrypted |

Management records the address itself; an address or location a client writes into an
event is replaced. Behind a reverse proxy the address is only right when the proxy is
trusted (`ReverseProxy` in `management.json`, `02` §23); otherwise every row shows the
proxy's address. Rows that say where the peer connected from in their own words
("connected from …") keep that wording.

SIEM change (Management 5.8.800): failed peer logins carry the address as `real_ip`
instead of `peer_ip`; rules that matched `peer_ip` must match `real_ip`. The refusal
events take `real_ip` from the request; older stored rows have `location_connection_ip`.

Event categories and the most useful codes:

| Category | Codes |
|---|---|
| Administration | `user.peer.add`, `setupkey.peer.add`, `user.peer.delete`, `peer.rename`, `peer.group.add/delete`, `peer.ssh.enable/disable`, `peer.login.expiration.enable/disable`, `peer.login.expire`, `peer.approve`, `policy.add/update/delete`, `group.add/update/delete`, `route.add/update/delete`, `nameserver.group.*`, `dns.setting.*`, `setupkey.add/update/revoke/overuse/deleted`, `user.invite/join/block/unblock/delete`, `user.role.update`, `user.group.add/delete`, `service.user.create/delete`, `personal.access.token.create/delete`, `account.setting.*`, `transferred.owner.role`, `posture.check.created/updated/deleted`, `profile.created/updated/removed`, `guardrail.*`, `filter.*`, `gateway_provider.*`, `gateway_limit.*`, `gateway_mcp_server.*`, `gateway_virtual_mcp.*`, `published_app.created/updated/removed`, `ai.provider.*`, `integration.*`, `subscription.updated`, `tenant.updated`, `report.*`, `dashboard.login` |
| Access Control | `policy.evaluation`, `peer.tunnel.established`, `peer.tunnel.failed`, `peer.tunnel.disconnected` (clients 5.6.643+ on a current server, below), `peer.access.granted`, `peer.access.blocked` (older clients), `peer.access.target`, `peer.access.target.blocked`, `browser.url.access`, `user.login`, `user.logout`, `workspace.app.started`, `session.recorded`, `gateway.credential_refused`, `peer.sync.refused`, `peer.version.refused` (refused clients, `02-server-operations.md` §22), `peer.attestation.failed` (Client attestation failed: refused or let in, `56-client-attestation.md` §4), `mcp.connected`, `mcp.disconnected`, `mcp.reauth_required`, `published_app.access_allowed`, `published_app.access_not_admitted` |
| Data Exfiltration | `browser.data.redacted`, `browser.data.print.blocked`, `browser.data.clipboard.blocked`, `browser.download.content`, `browser.data.classified`, `browser.data.code.upload.blocked`, `browser.data.screenshot.blocked`, `workspace.print.blocked` |
| Policy Violation | `browser.download.file`, `browser.upload.file`, `browser.url.blocked`, `browser.isolation.*.required`, `browser.posture.check`, `workspace.posture.check`, `browser.data.code.redacted`, `browser.exception.request`, `published_app.access_denied` |
| Suspicious | `workspace.selfdefense.activated`, `workspace.injection.detected`, `browser.data.prompt.injection.blocked`, `user.failedlogin` |
| Investigation | `ai.insight` |
| AI Edge | `ai.blocked`, `ai.redacted`, `ai.redirected`, `ai.detected` (a report-only match), `aidr.graph` ("Session snapshot"), `aidr.trajectory` ("Session trajectory available": no longer created by current servers; older rows remain — AI sessions are found in Edge → Sessions); response actions: `ai.control.created` (Response action applied), `ai.control.raised` (Response action applied by a guardrail — Netzilo isolated or inspected a session on its own; initiator Netzilo System), `ai.control.updated`, `ai.control.lifted`, `ai.control.deleted`; `ai.session.deleted` (AI session deleted) (`51-ai-response-actions.md` §9) |

Reading AI Edge rows. Every `ai.*` row has the same shape: "`<agent>` on `<peer>` for
`<user>`: prompt to `<model>` (`<provider>`) | response from … | tool call `<tool>` on
`<server>` | tool result … | request to `<host>` | connection to `<host>` | process
`<tool>` | periodic rule | file `<name>` (`<EXT>`) to `<model>` | file `<name>` a tool returned to `<model>` — blocked by rule `<rule>` by filter `<filter>` —
`<reason>` (matched: `<excerpt>`) | redacted | redirected to `<target>` | matched". A call
refused by a response action is `ai.blocked` with engine `control` and the reason
"Response action: AI access is isolated by an administrator. Reason: … Reference: …". The
raw JSON carries `surface` (`llm_request`, `llm_response`, `tool_call`, `tool_result`,
`prompt`, `sampling`, `http_request`, `connect`, `process_exec`, `periodic`,
`file_attachment`), `engine`
(`rules`, `semantic`, `script`, `periodic`, `policy`, `limit`, `control`), `source` (`mitm`, `hook`,
`extension`, `gateway`, `probe`), the rule, filter, provider, model, server, tool, host,
session and actor fields, and `content` (at most 8 KB, after redaction, with
`content_truncated`). A file event (AI Gateway, `50` §7) adds `file_name`, `file_type`,
`file_size`, `file_sha256`, `channel` (`llm_attachment` | `tool_result`), `extra` with the
file's fields, and the file's text as the guardrails left it under **show full file
text**; the file itself is never stored. A limit refused at the AI Gateway is `ai.blocked` with engine
`limit`, source `gateway`, surface `llm_request`; a model or provider the user is not
granted is engine `policy`. Rows written by clients before this release with the retired
`tool.*` codes render as "UNKNOWN_ACTIVITY"; they are history, not a fault.

AI Edge events are verdicts only — blocked, redacted, redirected, detected — from every
source; a clean call is in its AI session (§1a), never an event. The server no longer
records `ai.allowed` or `semantic.event`, also when an older client, gateway or extension
still sends them; older rows stay until they age out. Rows saying "allowed" are history.

**Browser rows.** Events from the browser extension (`49-browser-extension-aidr.md`)
have `source` `extension`, the **site** as the agent (`chatgpt.com`, `claude.ai`,
`gemini.google.com`, …), `program` = the site's origin and `session_id` = the tab's
session; the row reads "`<site>` **in the browser** for `<user>`: …" where a device row
reads "`<agent>` on `<peer>` for `<user>`". A redacted conversation reload is an
`ai.redacted` row with the same tab session and program as the original answer. The
**Session snapshot** row (`aidr.graph`) exists for browsers too: "Session snapshot is
available for `<program>` in the browser" — one per tab session the first time it shows
behaviour, with the session id, program, device and source `extension` in the JSON;
"Session snapshot is available for peer `<peer>`" is the device form (no longer created;
a device's AI sessions are listed in Edge → Sessions).

**Network access rows (access events v2).** A server that advertises `AccessEventsV2` to
the client (current servers do) gets these from a client that supports them, in place of
the per-policy `peer.access.granted`/`peer.access.blocked` rows of every evaluation; older
clients keep sending the old rows, so both shapes appear in a mixed fleet:

| Display name | Code | When | Meta |
|---|---|---|---|
| Policies evaluated ("Policies for peer `<peer>` were evaluated: N applied, M not applied"; the window it opens is titled with the peer) | `policy.evaluation` | only when the outcome changed (which policies apply and why the others do not; peer counts joining or leaving do not count). Sent by the client, or recorded by Management for a device on server-side network maps (`02` §22.1) | `peer` (the peer's FQDN), `serial`, `trigger` (`start`, `network_update`, `posture_change`), `applied_count`, `not_applied_count`, `applied[]` (`policy_id`, `policy`, `rules`, `peers`), `not_applied[]` (`policy_id`, `policy`, `posture_check`, `reason`: a policy fails to apply only on a failed posture check) |
| Peer access granted | `peer.tunnel.established` | a tunnel to another peer came up | `remote_key`, `remote_peer`, `remote_ip`, `remote_peer_id` (added by the server), `connection` (`direct`/`relayed`), `local_candidate`, `remote_candidate`, `local_endpoint`, `remote_endpoint`, `relay_server`, `rosenpass`, `setup_ms`, `attempts` |
| Peer access failed | `peer.tunnel.failed` | a run of failed attempts, reported once until the tunnel is up | `reason` (`ice_failed`, `timeout`, `signal_unavailable`; the server rewrites `timeout` to `peer_offline` when the other peer is not connected), `error`, `attempts`, plus the remote fields |
| Peer disconnected | `peer.tunnel.disconnected` | a tunnel that was up ended | `reason` (`ice_disconnected`, `closed`), `connection`, `duration_s`, plus the remote fields |

Host access (`peer.access.target` / `peer.access.target.blocked`, "Target access granted /
blocked") from such clients arrives as **30-second windows** per (source, destination,
protocol, port, process, verdict), with `window_start`, `window_end`, `first_seen`,
`last_seen`, `packets` (userspace firewall) and `connections` (Windows filter). The server
merges windows that follow each other within 60 s into one **access flow** (table
`access_flows`, PostgreSQL only; SQLite and MongoDB event stores do not keep them, and no
retention job deletes them). The Activity page and `/api/events/paginated` show each flow
as one row of the network event it gathers, with an id `flow-<n>`, merged with the other
events and filterable by the same codes, user, dates and search. Event Streaming (SIEM)
still receives **one event per window** shaped like the old single-decision event, so
existing SIEM rules keep matching.

API: `GET /api/events/paginated?limit=100&offset=0&date_from=<ISO>&date_to=<ISO>&user=<email>&code=<code>&code=<code>&q=<text>` →
`{events[], pagination{total,limit,offset,has_more,total_pages}}`. Omit `order` when
using `q` (relevance ranking).

---

## 1a. Edge → Sessions (AI sessions)

`/ai-edge/sessions` (the older `/ai-sessions` address redirects there); navigation Edge →
**Sessions**; admins and owners only (other users see the restricted-access page and read
their own sessions through the API). Title "Sessions", "Here you can see all recorded AI
sessions." A session is
one conversation of one user (or setup-key peer) with one agent, recorded on the device,
the AI Gateway or both (`point` `endpoint`, `gateway`, `endpoint,gateway`).

Tabs **LLM** (sessions with model calls) and **MCP** (sessions with MCP calls;
`?tab=mcp`); a session with both is on both. Each tab keeps its own search, filters, page
and sort.

| Control | Behaviour |
|---|---|
| Search box | Enter searches; Ctrl/⌘+K focuses it; "Ranked by relevance" while searching with no column sort |
| Date range | default last 14 days, remembered per tab in the browser; lists sessions active in the range (last activity on or after its start, started on or before its end) |
| User | All Users, or one user |
| Status | **Any Status**, **Under Isolation**, **Under Inspection** — sessions a response action holds as their hosts applied it (`51-ai-response-actions.md` §8) |
| Rows per page, refresh, **Reset filters** | Reset filters appears when something is filtered |

Columns are the Agentic Activity window's session lists (§3). Sortable on the server:
Started, Last activity, Turns / Calls, Usage, Violations (blocked + redacted + detected
of the whole session); the other columns are not. Default: Last activity, newest first.
Paged on the server; a page past the end moves to the last page. Usage of a session
recorded on a device shows cost $0.00: cost is not computed on devices. Clicking a row
opens the session in the Agentic Activity window (LLM tab → Trajectory, MCP tab → MCP
Calls); the kill-chain badge opens it on the graph. A model call that carried files lists
them under **Files** (name, type, size, *attached to the request* / *returned by the
tool*, *not scanned (reason)*, the verdict and rules), and the graph has `FILE_SENT` /
`FILE_RECEIVED` edges whose popup gives each file's verdict (`50` §7).

**Search** matches the user (e-mail, name), agent, client app, MCP client, gateway, models,
MCP server names and tools. Text is split into words at anything that is not a letter or
digit (`alice@corp.example` → alice, corp, example; `search_docs` → search, docs; `gpt-4o`
→ gpt, 4o); every query word must match the **start** of one of the session's words, in
any order, case-insensitive. The middle of a word does not match (`orvex` does not find
`qorvex`); provider names are not searched; a query of punctuation alone finds nothing.

**Response actions on sessions.** A session shows **Under Isolation** or **Under
Inspection** only once the host carrying it (device, gateway or browser) applied the
action — the badge is enforcement, not intent — and a status **Active**, **Idle** or
**Finished**. A row's **⋯** menu has **Isolate**, **Inspect**, **Lift** and **Delete**
("The session and all its data are permanently deleted."; recorded as **AI session
deleted**); selecting rows offers the same in bulk. The session's view has a **Response
Action** menu: Isolate session, Inspect session, Isolate user, Isolate agent, Lift
action. `51-ai-response-actions.md` §4.3, §8.

API: `GET /api/ai/sessions` with the same filters, sort and paging (`09-api-and-automation.md`
§2), plus `control=kill|probation|any` and `state=active|idle|finished|ended`; each
session carries `control` (the action its host applied) and `action` (the action in force
now), `status` and `status_source`; a regular user gets only their own sessions.

---

## 2. Reports

**Create Report**: Report Type (**User Activity**, **Authentication Activity**, **AI
Agent Activity**, **AI Usage**), Date Range (default last 2 weeks), Groups (user groups;
empty = all) → Save. Generation runs server-side; the table lists Type, Report Date,
Range, Groups with View / Download (PDF) / Delete.

| Report | Contents |
|---|---|
| User Activity | Total/active users, average session time, total events; User Distribution pie; events radar (Access Control, Data Exfiltration, Policy Violation, Suspicious Activity, Administration); per user: session time, last seen, daily activity chart, Top Targets, Top Applications, Top Web Sites, Top Blocked Sites, per-category event tables |
| Authentication Activity | Total logins, success/failed trend per day, failed-login reasons pie; per user: login/failed counts, session time, event list (from `user.login`/`user.failedlogin`) |
| AI Agent Activity | Two tabs, **Users (n)** and **Agents (n)** — "Agents" are setup-key peers, which have no user. Calls come from the usage recorded in AI sessions: per user on **Users**, per setup-key peer (sessions the peer owns) on **Agents**. Stats Total Users / AI Agents / Servers / Total Tool Calls / Policy Violations; charts Agents, Models, Servers; per user or agent: Top Agents, Top Servers, Top Calls, Violations table (Date/Time, Category, Tool Call, Blocked By, Reason / Filter). **Blocked By** is **Guardrail** when a rule refused the call, **Limit** when a limit did (event engine `limit`), **Model or MCP grant** when the user's filters grant no such model or MCP server (engine `policy`); Reason / Filter names the guardrail and filter, or the refusal reason. Reports generated before this distinction show "—" in Blocked By for refusals that were not a rule — generate the report again. Violations are the `ai.blocked` events; detected, redacted and redirected calls count as calls, not violations |
| AI Usage | The usage recorded in AI sessions, by AI Gateways and by current Netzilo clients. **LLM Usage**: cards Requests, Tokens, Cost, Avg Latency, Users, Cache Hit; "Over time" chart switchable Requests \| Tokens \| Cost; Breakdown by Model / User / Provider / Gateway (for a device's records, the device's name); Top Models, Top Users. **MCP Usage**: Tool Calls, Servers, Avg Latency, Users; Breakdown by Server / Tool / User / Gateway; Top Servers, Top Tools. Breakdowns show at most 20 rows, Top lists at most 6 as shares; series are hourly up to 72 h, daily beyond. Empty: "No AI gateway usage in this period." The PDF is titled "NETZILO AI USAGE REPORT" |

AI Usage counts the usage recorded in AI sessions (`27-ai-gateway.md` §8): by AI
Gateways and by current Netzilo clients through TLS inspection (endpoint cost is 0). It
holds facts (user, model, tokens, cost, latency, status, MCP server and tool), never
text. Hook-only traffic, the browser extension and clients or servers older than session
recording are not in it; the empty text still reads "No AI gateway usage in this
period." AI Agent Activity counts violations from the `ai.blocked` events of every
source and calls from the usage records only.

Reports contain personal data; restrict who can open Activity (admins only by design).

API: `GET/POST /api/reports {report_type:"user_activity|authentication|ai_activity|ai_usage", from:"YYYY-MM-DD", to:"YYYY-MM-DD", groups:[…]}`, `GET/DELETE /api/reports/{id}`.
`to` is inclusive. `groups` is optional; for `ai_usage` it restricts the report to the
groups' members.

---

## 3. Dashboard home

Four tiles with a 7-day history: **Users**, **Devices**, **Agents** (distinct AI agents
active in the last 7 days) and **Tokens** (tokens recorded by gateways and devices per day). There
is no Security Score tile any more; the per-peer score is on each peer's page (the
Peers list no longer has the column; `24-peers-and-setup-keys.md` §2).

**Agentic Activity** (no tabs): the period selector (**Last 24 Hours** | **Last 7 Days** |
**Last 30 Days**), **Refresh** (circular arrows) and **View** (two arrows; opens the
Agentic Activity window, below) at the top right, then three cards — **Tokens** (in · out),
**Cost** (per request), **MCP Calls** (errors · blocked) — a top list drawn as a bar graph
and a chart over the period. Icons (names on hover) pick the top list — **Top Teams**,
**Top Guardrails**, **Top Models**, **Top Agents**, **Top Tools** — and the chart's figure —
**Tokens**, **LLM Requests**, **MCP Calls**. There is no Top Servers list and no LLM
Requests card any more (request errors and blocked requests are in the AI Usage report,
§2).

A top list shows its 5 largest rows; Top Teams by tokens (the users' groups, never `All`),
the others as percentage shares. Top Agents and Top Guardrails count `ai.*` events from
every source; Top Models and Top Tools combine recorded usage with the events from other
sources; the cards and the chart are recorded usage (gateways and devices). Before any
recorded usage exists the section shows "Getting Started with AI Edge" with the button
**Get Started with AI Edge** (→ Edge → Providers).

Everything above is a **snapshot computed hourly** by the stat job, not a live query: a
request made a minute ago is not on the home page yet, while the AI Usage report (§2)
reads the live data. **Refresh** builds the snapshot and the window's views now: the
server builds an account once at a time and keeps a build younger than 30 seconds, so
admins refreshing together get one build. On a busy account it takes tens of seconds.

**The Agentic Activity window** (admins only; built from the AI sessions recorded on
devices and gateways, every 15 minutes or on **Refresh** — except the Sessions tab, which
is live) goes from the company down to one agent session. The title names the level; the
back arrow or **Escape** goes up one; **Escape** on the first page closes it. Levels:

1. **First page** — tabs **Overview** | **Teams** | **Sessions**, the period on the
   tabs' strip. **Overview** is the home panel's content, filling the window.
   **Teams**: a tile per group whose members had recorded AI sessions in the period
   (**All** = everyone; a user in no group is under All only). A tile shows the name,
   active agents, people and service users, and token bars over the period; a left bar
   shades from gray to blue by the team's tokens against the busiest team (legend
   **Tokens Low → High**). Busiest first, read 60 tiles at a time as the tab scrolls;
   **Search teams** searches every team on the server; hovering shows sessions, tokens,
   cost and violations (blocked + redacted + detected). A group's membership is what the
   user had when each request was made. **Sessions**: the session hive, below.
2. **A team** (a Teams tile) — a traffic switch **LLM | MCP**. LLM: a flow **Users →
   Agents → Models · by provider**, band width = tokens; **Users**, **Agents**, **Models**
   and the period narrow it. MCP: **Users → MCP Clients → MCP Servers → Tools**, band width
   = calls (no verdicts on the flow); menus Users, Clients, Servers, Tools (tools grouped
   by server). A flow shows the team's **40 busiest people**; the rest are one node at the
   bottom of Users, **N more people**. Scrolling to the end of the flow or clicking that
   node adds 40 more, up to **500** (the server's cap; the node stays past it).
3. **Sessions** (a name on a flow) — LLM list: Agent / User, Status, Started, Last
   activity, Models, Turns (model calls · tool calls), Usage (tokens and cost), Violations,
   kill-chain badge. MCP list: Started, Last activity, User · Agent, MCP servers (chips),
   Calls (n tools), Latency (average), Violations, and a **Trajectory** badge — **Model +
   MCP** when the session also made model calls, **MCP only** when it made none.
   Violations are blocked + redacted + detected of the whole session. **Paged on the
   server** (25 a page, page arrows "1 of N"), most recently active first; Started, Last
   activity, Turns, Usage, Violations (and Calls) sort the whole list on the server;
   **Search** by name, agent or model; the kill-chain badge opens the session on its graph.
   Edge → Sessions (§1a) lists the same sessions with more filters.
4. **A session** — tabs **Trajectory**, **Behavior Graph** and, when the session has MCP
   calls, **MCP Calls**. **Trajectory**: a timeline (lanes Input, Model, Tools, Host, and
   Kill chain when there is one; scale Duration / Turns / Calls) and every message by
   turn — system prompt, prompts, context, thinking, answers, tool calls and results — with guardrail
   verdicts and kill-chain steps marked; long texts show a preview, the whole on click.
   A tool call refused before the agent got it has a row of its own (the tool, **Blocked**)
   whose **Verdict** names the rule and the reason it gave — for a judge rule, the judge's
   explanation. A model step shows **Model**, **Asked for** (when the caller named another
   model) and **Provider**; a step a routing rule sent elsewhere adds **Routed by**, the
   rule's name ("A deleted routing rule" once it is deleted; `54-ai-gateway-routing-rules.md`
   §6).
   An MCP call the model asked for sits on the model's tool step; a direct call (no model
   loop) is a step of its own; a call from an MCP client with no model whose User-Agent
   names no known agent is shown under the client's name (**Unknown client** if it never
   named itself). A tool row's **Source** tab: Server, Tool, Ran by, MCP client, MCP
   session, **Seen at** (the host that recorded it). The Trajectory also shows the agent's
   **host activity** from the device — processes started, files read or written,
   connections — on the tool run that caused it, else as a step after the one it followed
   (**Host activity of the agent**); the summary counts distinct paths.
   **MCP Calls**: the trajectory limited to MCP tool rows — tool, arguments → result
   preview, chips **Redacted**, **Blocked**, **Execution** (a kill-chain stage), time.
   **Behavior Graph**: the user, agent, models, tools and device with the steps between
   them, file nodes folded per program; **Kill chains** marks a chain, **Filters** hides
   node and edge types.

The messages are the captured conversations of the device (Netzilo client) and the
gateway (`27-ai-gateway.md` §8.1), after the guardrails. A session seen at both is one
session (`point` `endpoint,gateway`); a call the device sent to the account's gateway is
recorded once, by the gateway. A session recorded on a device shows cost $0.00. A call
whose content did not reach the server shows **Content not captured for this call**.

**The session hive** (the window's **Sessions** tab; live, read again every 30 s while
open, from the sessions themselves — not the 15-minute views). One hexagon per session
of the period, a comb per team; the colour is the state and nothing else: **red** Under
Isolation, **orange** Under Inspection (a response action, `51-ai-response-actions.md`,
holding the session for real), **green** Active, **blue** Idle (idle or finished),
brighter with more tokens (bands < 1K, 1K–10K, 10K–100K, 100K–1M, > 1M). A comb fills
from its middle: isolated, inspected, active (latest first), then idle (most tokens
first), at most **250** hexagons per comb (fewer when there are many combs, never under
37); the number on its name and the hover counts are exact ("Shown 250 / 11.4k" when
capped). The legend counts the whole level by state; clicking states shows only theirs.
A person's team is the most specific group (fewest people) their **latest** session of the
period recorded, so a person in several groups is in one comb only (people in no group
but All: **No group**) — counts differ from the Teams tiles by design. Levels: teams →
click a comb: the team's people (legend and **Search people** in the toolbar) → click a
person: their agents, each hexagon a session (hover: state, the action's reason, model,
tokens, started) → click a hexagon: the session (4). Over 100 combs the level scrolls at a
small size and reads 100 combs at a time; search runs on the server. The background is
one continuous honeycomb; its grey cells are not sessions and are not clickable.

Below it, the **Devices** panel: OS Distribution and the Security Score Distribution
radar.

API: `GET /api/stats` returns the saved snapshot — `null` before the job has run once —
with the fields `total_users`, `total_devices`, `total_agents`, `total_tokens`, `date`,
plus the 7 daily rows behind the tiles. The window reads:

- `GET /api/ai/activity?window=24h|7d|30d&scope=org[&offset=&limit=&q=]` — tiles, the most
  tokens first; with paging, `limit` (≤ 200) from `offset` of those whose name holds `q`,
  plus `total_tiles` (omitted when 0) and `max_tokens` (the busiest group's).
- `GET /api/ai/activity?window=…&scope=group:<id>[&people=N]` — the team's `flow` and
  `mcp_flow`; `people` (≤ 500) keeps the N busiest, the rest folded into the node key
  `*others` (its `others` = how many), and each flow's `people` is the total.
- `GET /api/ai/hive?window=…[&team=<groupId>|&user=<userId>[&limit=]][&q=]&offset=&combs=`
  — a page of the hive: `counts` (`isolated`, `inspected`, `active`, `idle`,
  `idle_bands[5]`) for the whole level, `combs` (≤ 200 a page) and `total_combs`; with
  `user`, each agent comb carries its first `limit` (≤ 500, default 250) `sessions`
  (`state`, `reason`, `model`, `tokens`, `started_at`). An empty `user=` is the sessions no
  user owns. Built levels are shared for 10 s; a level waiting too long for a build slot
  answers 500 "The session hive is busy" (the console retries on its next poll).
- `/api/ai/sessions…` (`GET /api/ai/sessions` is also the AI Sessions list, §1a).
- **Refresh** is `POST /api/ai/activity/refresh` (`09-api-and-automation.md` §2).

These GETs carry an `ETag`; `If-None-Match` gets a 304 when nothing changed.

---

## 4. Integrations

Cards toggle on/off; turning off asks "Disable this integration? … All settings of this
integration will be lost." Free-plan tenants see **Upgrade Plan**.

| Tab | Card | Purpose | Fields | Notes |
|---|---|---|---|---|
| Event Streaming | **Amazon S3** | stream every event as JSON objects; storage for workspace recordings | region, bucket, access key, secret key (IAM: `s3:PutObject`, `s3:PutObjectAcl` on the bucket) | one streaming target at a time |
| Event Streaming | **Min.io** | same, S3-compatible on-prem | endpoint URL, bucket, access key, secret key | |
| Networking | **Twilio** | managed TURN relays | Account SID, Auth Token (validated against Twilio before saving) | exclusive with Cloudflare / TURN-STUN |
| Networking | **Cloudflare** | managed TURN relays | Token ID, API Token | exclusive |
| Networking | **TURN/STUN Servers** | your own relays | STUN `host:port` UDP/TCP; TURN `host:port` UDP/TCP/DTLS/HTTPS + username/password; **Test Connection** runs a browser-side ICE test ("Connection test successful! Found: … candidates" / "TURN authentication failed - no relay candidates found…") | exclusive; overrides the built-in relay for all peers |

The **Artificial Intelligence** tab is not stored as an integration: it shows one card per
AI provider plus an **Add Provider** card, backed by its own resource — see §4a.

API: `GET/POST /api/integrations {platform:"twilio|cloudflare|static", config:{…}, enabled:true}`,
`PUT/DELETE /api/integrations/{id}`; `GET/POST /api/event-streaming {platform:"s3"|"min.io", config:{bucket,access_key,secret_key,region,endpoint?}, enabled:true}`,
`DELETE /api/event-streaming/{id}`. Posting an AI platform to `/api/integrations`
is refused; use `/api/ai/providers`. The listing masks stored credentials, so a
secret can never be read back out of it.

### 4a. Artificial Intelligence — providers, models and approvals

Any endpoint that speaks a supported protocol can be added; there is no fixed
list of vendors. **Integrations → Artificial Intelligence** shows one card per
provider (its protocol, the features it is used for, its verification status, an
on/off switch and **Configure**) and an **Add Provider** card.

A provider has a name, a **protocol** (`anthropic-messages`; `openai-completions`,
which covers Azure OpenAI, vLLM, Ollama, Groq, Together, OpenRouter, Mistral,
DeepSeek and any other OpenAI-compatible gateway; or `typesafe-systemone`, see
below), an optional **endpoint** (empty means the vendor's own API), optional
**Request headers** (every admin can read them; keep credentials in the API key), an
API key, a **Priority** (lower wins when several providers can serve the same
feature), and a list of **models**.

A **System One (TypeSafe)** provider (`typesafe-systemone`) answers typed questions
and never generates text. Like a text provider it carries **approvals**, but only two of
the three features apply to it (the dialog offers only those):

- **Threat Analysis** — its models answer the `system_one()` checks of guardrail rules
  (`32-detection-rule-authoring.md`). Dashboard: "Answering the System One checks of
  guardrail rules".
- **Log Analysis** — reserved for classifying requests for routing rules ("Classifying
  requests for routing rules"); nothing uses it yet (`54-ai-gateway-routing-rules.md`
  §10).
- Never **Assistant**. Features that generate text never use a System One model, and a
  System One approval enables none of them: Smart Search and the assistant still need a
  text model.

A System One model is used for a feature only when it is approved for it, at provider
level or by its own override. A new System One provider starts approved for **Threat
Analysis**, and models it discovers or that are added by hand inherit the provider's
approvals. System One providers that existed before approvals were granted Threat
Analysis once, automatically, when the server was upgraded; a provider an admin had
already given approvals kept them. Defaults are kept per kind: the starred System One
model for Threat Analysis is a separate choice from the starred text model (the AI
judge).

A `system_one()` call that names no model gets the starred System One model for Threat
Analysis, otherwise the first approved model of the highest-priority System One provider.
A rule may name one (`model="jev-preview"`), which must be approved for Threat Analysis —
unlike `llm_call()`, which may name any model of an enabled text provider; otherwise the
call's error reads `System One model "…" is not available: provider "…" does not approve
it for Threat Analysis`. With no System One model approved at all, every `system_one()`
check reports "No System One model is approved for Threat Analysis. Add a System One
provider under Integrations → Artificial Intelligence and approve a model for Threat
Analysis." Fix: **Configure** the System One provider, tick **Threat Analysis** for the
provider (or the model the rules name), save. The key stays in management: hosts reach
it through management (`POST /api/ai/systemone`), and every call is a paid round trip.

**Approval is per feature.** There are three: **Assistant** (`assistant`) is
the admin assistant in the chat panel and the guardrail editor (the dialog's AI
panel, `28-edge-guardrails.md` §2.1); **Log Analysis** (`log-analysis`) covers AI
Smart Search and log analysis (for a System One model: classifying requests for
routing, see above); **Threat Analysis** (`threat-analysis`) covers only the AI judge of
guardrail rules — `scan` rules with a `prompt`, the `llm_call()` builtin and prompt
scanning (`32-detection-rule-authoring.md`) — and, for a System One model, the
`system_one()` checks. The dashboard
describes them as "The admin assistant in the chat panel and the guardrail editor"
and "Judging content for guardrails — AI scans and judge rules". A rule's
`llm_call(..., model=...)` may name any model an enabled text provider lists, approved
for Threat Analysis or not; a model the account cannot use is an error, never a
fallback to another model. Each is approved at
provider level, and any model may override that for itself. In the dashboard
a fetched catalogue starts with **nothing approved** — the admin ticks models
in, singly or with the column checkbox — so "I added the provider but the
assistant says no model is approved" usually means no box was ticked yet.

**Editing keeps what you do not touch.** `PUT /api/ai/providers/{id}` treats an
omitted field as "keep the stored value" and a sent field — even empty — as a
replacement; an empty or omitted `api_key` always keeps the stored key. The
card's switch disables and re-enables; **Remove** in the settings dialog is
the only thing that deletes. A model with no override
inherits the provider; a model with an explicit empty list is approved for
nothing, which is how an expensive model is kept out of the assistant while
its siblings stay available. One model per feature per account can be starred
as the **default**.

A provider that lists **no** models serves the "automatic" model: whichever
model its endpoint currently reports as newest. That is what an account
upgraded from the old OpenAI/Anthropic integration rows gets, so nothing stops
working at upgrade.

**Verify** lists the endpoint's models and makes a one-token request to prove
the credential works. It stores nothing when run on a draft. A typed reason
comes back — `invalid-credential`, `unreachable`, `no-models`,
`model-refused`, `invalid-url`, `unsupported-protocol` — so the fix is
obvious. "Not verified" is not a failure: it means nobody has tested it yet.

A self-hosted endpoint must be reachable **from the management server**, not
from the admin's browser.

**These providers are management's own AI**, used by the server itself for the
assistant (also in the guardrail editor), smart search and the AI judge. They are not
the models employees reach through the AI Gateway: those are configured under
Edge → **Providers** (`45-ai-gateway-providers-and-limits.md` §1, API
`/api/edge/providers`) and the two lists are independent. Adding a vendor key
here grants nobody a model, and a gateway provider does not make the assistant
work.

| Call | Purpose |
|---|---|
| `GET /api/ai/protocols` | protocols, features and form prefills |
| `GET /api/ai/providers` | list; the API key is never returned, only `credential_set` |
| `POST /api/ai/providers` | add (owner only) |
| `PUT /api/ai/providers/{id}` | change (owner only); an empty `api_key` keeps the stored one |
| `DELETE /api/ai/providers/{id}` | remove (owner only) |
| `POST /api/ai/providers/verify` | test a draft; nothing is stored |
| `POST /api/ai/providers/{id}/verify` | test a stored provider and record the result |
| `GET /api/ai/models?use=assistant` | the text models approved for a feature (`assistant`, `log-analysis`, `threat-analysis`); System One models are not listed |
| `GET /api/ai/capabilities` | which features this account can serve with a text model |

Reads need admin; writes need owner. Adding, changing, removing and verifying
a provider are all audited (`ai.provider.create`, `.update`, `.delete`,
`.verify`).

**Choosing the model in the assistant.** The chat panel has a model picker
listing exactly the models approved for `assistant`, defaulting to the starred
one. The choice sticks to that chat and each answer records which model
produced it. The server re-checks the choice on every message: a model the
admin names on that message and that has lost its approval is refused with an
error naming it, not quietly swapped. A model the chat merely *remembers*
and that no longer exists (a provider that had no catalogue served "@auto",
then gained one) falls back to the default and the chat continues — so "the
picker shows Opus but I am refused for another model" should no longer occur;
if it does, the dashboard is out of date.

---

## 5. Procedures

- **SIEM feed**: Event Streaming → S3 (or Min.io) → point the SIEM at the bucket (objects
  named `ID_<id>_<Y>_<M>_<D>_<h>_<m>_<s>.json`). Also required before enabling
  workspace **Record Desktop Activity**.
- **Weekly access review**: Events → type `peer.access.blocked` + `user.failedlogin` +
  Policy Violation category, last 7 days, export CSV per page or pull
  `/api/events/paginated` with `limit=1000`.
- **Prove who reached what**: `peer.tunnel.established` (current clients; older clients:
  `peer.access.granted`, which names the policy), `policy.evaluation` for which policies
  applied, and `peer.access.target` events (flows) per user.
- **Investigate an AI incident**: contain first with an isolation if the activity may
  still be running (the session's **Response Action** menu, or Edge → Governance →
  Actions; `51-ai-response-actions.md` §10). Events → category AI Edge → read the `ai.*` rows for
  the user or peer (the raw JSON names the surface, engine, source, rule and filter);
  find the session in Edge → Sessions (search the user, agent, tool or server;
  the MCP tab for tool calls) → **View session**; read Trajectory, MCP Calls and a tool row's Source (Seen at); list the
  behaviour sessions with `GET /api/aidr/sessions?scope=source:<peer-id>` — for a browser, the source id of the
  user's browser from `GET /api/aidr/sources` (`kind: browser`), so
  `scope=source:<browser-source-id>`; a regular user sees only their own browser
  sessions there, an admin all (`49` §7); test candidate rules in report mode on
  the same device or user (`28-edge-guardrails.md` §4); view the kill
  chain on `ai.blocked` rows that have one; then generate an **AI Agent Activity** report
  for the period (device and gateway events) and an **AI Usage** report (the usage
  gateways and devices recorded; cost from the gateway).
- **Self-hosted relay independence**: Networking → TURN/STUN Servers to use your own
  coturn instead of the built-in one (test with **Test Connection** first).
- **Ask in plain language**: enable an AI provider, then use ✦ in the Events search;
  answers are saved as `ai.insight` events.

---

## 6. Diagnosis

| Symptom | Cause | Fix |
|---|---|---|
| No events for a device | client not connected; nothing matched a policy/filter/profile; AI events are verdicts only, so clean AI traffic is in Edge → Sessions, not in events | `netzilo status`; check bindings; look in AI Sessions |
| `user.login` events missing (self-hosted) | login-event import from the identity provider requires the built-in provider and the service account roles created at install | verify identity provider health (`04` §9) |
| CSV export incomplete | only the current page is exported | raise rows per page or use the API |
| AI Smart Search greyed / AI Insights Disabled | no text model approved for Log Analysis (a System One approval does not count) | Integrations → Artificial Intelligence → approve a text model |
| A guardrail's `system_one()` check reports "No System One model is approved for Threat Analysis" | the System One provider has no model approved for Threat Analysis, or it is disabled | Integrations → Artificial Intelligence → the System One provider → **Configure** → tick **Threat Analysis** → save |
| `System One model "…" is not available: provider "…" does not approve it for Threat Analysis` | the rule names a System One model that is not approved for Threat Analysis | approve that model for Threat Analysis, or drop `model=` from the rule |
| Assistant button missing from the header | no model approved for `assistant` | Integrations → Artificial Intelligence → approve a model |
| "The model … cannot serve Assistant" | approval withdrawn while a chat was open | re-approve it, or pick another model in the chat's picker |
| No AI panel in the guardrail dialog (Edge → Governance → Guardrails) | no model approved for Assistant (the header's Assistant button is missing too), or the user is not an admin | Integrations → Artificial Intelligence → approve a model for Assistant (`28-edge-guardrails.md` §2.1) |
| Report empty | date range / groups; users not in the selected groups | widen |
| AI Agent Activity report lists peers under **Agents** | setup-key peers (no user) | expected; shown per peer |
| AI Agent Activity violation shows "—" under **Blocked By** | the report was generated before reports recorded what refused a call (limit or model/MCP grant), or the event came from a client or gateway that does not report its engine | generate the report again for the same period |
| AI Usage report empty although devices produce `ai.*` events | the device's client or the server predates session recording; the app is not intercepted (hooks only, the browser extension); or the traffic is Cursor, Gemini CLI or Connect-streaming (not recorded yet) | upgrade client and server; use the AI Agent Activity report for that traffic |
| AI Agent Activity report shows a setup-key peer's verdicts but none of its clean calls | the **Agents** tab counts events, and a current client sends no event for a clean call | read the peer's sessions in Edge → Sessions (user = the peer's name) |
| Agentic Activity on the home page empty although the gateway works | the snapshot is computed hourly; the AI Usage report reads live data | wait for the next run, or generate the report |
| The window's **Sessions** tab and the **Teams** tiles count differently | Sessions is live; Teams is the 15-minute view; a person is in one comb (the most specific group of their latest session) but counts on every team tile | expected; **Refresh** brings the tiles up to date |
| A comb shows fewer hexagons than the number on its name | at most 250 per comb, fewer with many combs; held sessions fill first | expected; the number and the hover counts are exact; open the comb for the person's or agent's sessions |
| The Sessions tab shows **Could not load** | the server builds a few hives at once for all accounts; one waiting too long answers busy (500) | **Retry**; an open tab reads again every 30 s and keeps what it showed |
| A team's flow ends with **N more people** | the flow shows the 40 busiest people, more on scroll or click, up to 500 | scroll or click the node; past 500, narrow with **Users** or list the sessions (§1a) |
| Tokens tile zero | no recorded usage (gateway or device) that day | — |
| My device's sessions do not show up in AI Sessions | client or server older than session recording (the client records only once management announces it); the app is not intercepted (not in an endpoint filter's Agents; on Linux not pointed at the proxy); Cursor, Gemini CLI, Connect-streaming or stdio MCP (not recorded yet); the call went to the account's AI Gateway (recorded once, as point `gateway`) | upgrade both; fix Agents (`10-ai-security-aidr.md` §2); look for the gateway session |
| "No allowed events any more" | expected: AI events are verdicts only, and the server drops allowed events from older hosts | read the sessions in AI Sessions |
| Session usage shows tokens but cost $0.00 | recorded on a device: cost is not computed on devices | cost comes from the gateway only |
| A session's user is a peer name | a setup-key peer (no user) owns its sessions (`peer:<dns label>`); its groups are the peer's | expected |
| MCP sessions under "Unknown client" | an MCP client with no model that never sent its name (`clientInfo` in `initialize`) | expected |
| AI Sessions search finds nothing for part of a word | search matches word starts (`orvex` ≠ `qorvex`); provider names are not searched | search the word's start; filter by model or user instead |
| Event Streaming card shows Disabled after saving | credentials rejected or bucket policy | re-enter; check IAM `s3:PutObject`/`s3:PutObjectAcl` |
| Recording playback fails | S3 credentials changed or object expired | fix integration; recordings are read via signed URLs |
| TURN/STUN test fails | wrong `host:port`, credentials, firewall (3478/5349 + relay range) | fix and re-test before saving |
| "Where is the Security Score?" | the home page no longer has a score tile; the per-peer score remains, and the Devices panel shows its distribution | Peers → sort by Security Score; fix the red indicators or enforce with posture checks |

Events about this area: `integration.create/update/delete/disabled`, `report.*`, `ai.insight`.
