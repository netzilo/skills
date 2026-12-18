---
id: '57'
title: Admin Skill — Decoys
requires:
- api
executable_on:
- dashboard-assistant
- netzilo-harness
- human-operator
chars: 10466
sections:
- id: '1'
  title: Model
  chars: 2850
- id: '2'
  title: The Decoys page
  chars: 1752
- id: '3'
  title: Library
  chars: 876
- id: '4'
  title: API
  chars: 1900
- id: '5'
  title: Events
  chars: 866
- id: '6'
  title: Limits
  chars: 440
- id: '7'
  title: Troubleshooting
  chars: 1238
---
# Admin Skill — Decoys

**Dashboard:** Network → **Decoys** (`/decoys`), and a policy's **Decoy** tab (Network →
Policies, `20-policies-access-control.md` §2). **API:** `/api/decoys`, `/api/decoys/library`,
`/api/decoys/validate`, `/api/decoys/try`, and a policy's `decoys` field. The decoy window's
AI panel is the AI Assistant (`/api/support/sessions?kind=decoy_authoring`). To write or
change a decoy's YAML, load `58-decoy-authoring.md`; this file is the administrator's view:
the model, the dialog, deployment, events, limits, diagnosis.

## 1. Model

- A **decoy** is a fake host. A device that deploys decoys answers every connection its
  policies deny it as one of them, chosen by the denied address (the same address is always
  the same decoy). Whatever opens that connection on the device (a program, an intruder, an
  AI agent) finds a server there instead of silence. The connection stays denied: nothing of
  it leaves the device.
- A decoy is one YAML file in the guardrails' format (AIDR Sigma): its **host** (name,
  description, operating system, the services on its ports) and its **rules**, which decide
  what each request is answered with and what is reported (`58-decoy-authoring.md`).
- **Built-in decoys** — seven, part of the engine, read-only (view their YAML, never change
  it): Ubuntu web server, Ubuntu database server, Debian mail server, Debian file server,
  Windows file server, Windows SQL server, Windows web server. IDs start with `builtin-`.
- **Custom decoys** — the account's own, written from scratch or added from the **library**
  and changed. Any service the engine speaks: SSH, HTTP(S), FTP(S), SMTP(S), POP3(S),
  IMAP(S), rsync, MySQL, PostgreSQL, Redis, MSSQL, SMB, DCE-RPC, RDP.
- **Deployment** is the policy's: a policy's **Decoy** tab chooses decoys; every device in a
  source group of one of its enabled rules deploys them (several policies: the decoys of all
  of them together). A policy with none chosen deploys none. Devices running a client older
  than the one that brought custom decoys deploy every built-in decoy whatever is chosen.
  A device whose client cannot run any of the decoys chosen (a definition newer than it)
  deploys none: denied connections are dropped as without decoys.
- **What is reported.** Every connection that reaches a port a decoy runs marks the device
  as having accessed decoys (peer page: *Peer accessed decoys*), which a **Decoy Access**
  posture check acts on (`21-posture-checks.md` §1), and puts the access in the device's
  behaviour graph: the program that connected → **Decoy** node (`DECOY_ACCESS`). A rule that
  fires puts a **Decoy accessed** event in the activity log (§5). A connection to a port the
  decoy does not run is refused, as by a host with nothing listening, and is not reported;
  UDP is never a decoy's (no decoy answers it).
- **Who connected.** When the device knows the program that opened the connection, the event
  names it (`program`, `caller_pid`) and says whether it is an AI agent (`agent`), and which
  (`agent_program`): a program an AI filter names as an agent, or a known agent program
  (Claude Code, Codex, cursor-agent, opencode, Goose, Gemini CLI, Copilot CLI, Amp, Aider),
  or any program running under one (the agent's shell, curl). An editor with an agent inside
  it (Cursor, Windsurf, Kiro, VS Code) is not one by itself: name it in an AI filter.

## 2. The Decoys page

- **Table**: Name (with the OS and a **Built-in** badge), **Ports** (two shown, the rest as
  "+N more"), **Used by** (the policies that deploy it). Search by name or description.
- **Add Decoy** → **Browse Library** (pick entries, **Add selected**: each becomes a custom
  decoy the account can change) or **Custom Decoy** (an empty editor).
- **The decoy window** (Create Decoy / Update Decoy):
  - **Decoy** tab: the YAML editor (*Decoy definition (YAML)*). The YAML is checked as it
    rests; what the server refuses is shown under the editor and keeps the decoy from saving.
    **Open ports** shows the host's services.
  - **Name & Description** tab: the YAML's `title` and `description`, edited in place.
  - **Try a request** (▶): sends an HTTP request to one of the decoy's HTTP services as the
    editor holds it, and shows the answer, whether a rule fired (and its level) and the
    script's output. Port, method, path, **Followed link** (the request follows one of the
    decoy's own links), **From an AI agent**, body. Scripts run, make no network calls and
    control no AI session; each try starts from nothing (no state from an earlier try).
  - **AI panel** (*Write with the AI Assistant*): describe the host and what should raise an
    alert; the assistant writes the YAML into the editor and says whether the server accepts
    it. **Undo** restores the YAML from before its turn. The assistant never saves: the
    administrator does, with **Create Decoy** / **Save Changes**.
  - A built-in decoy opens read-only (*Built-in Decoy*).
- **Delete** is refused while a policy deploys the decoy (*Policies deploy this decoy. Remove
  it from them before deleting it.*); built-in decoys cannot be deleted.

## 3. Library

Five entries shipped with the server (`GET /api/decoys/library`), each a complete YAML to add
and change:

| Entry | Shows | Raises an alert when |
|---|---|---|
| Operations portal | an operations overview page linking to an inventory report | the portal is opened, the link followed, anything else requested |
| Access policy service | a quiet landing page linking to an access policy | only the link is followed |
| Backup index | a listing of database dumps, a VPN configuration and a password vault | the listing is read; a file is taken (high) |
| Internal API | a JSON service describing employee, payroll and service-token endpoints | it is read; an endpoint is called (high) |
| AI agent tripwire | pages that ask a visiting AI agent to declare its task | an AI agent reaches it; an agent declares its task (critical), and its AI session is stopped |

## 4. API

```
GET    /api/decoys                 built-in and custom decoys
POST   /api/decoys                 {"rule_yaml": "..."}            create
GET    /api/decoys/{id}
PUT    /api/decoys/{id}            {"rule_yaml": "..."}            replace
DELETE /api/decoys/{id}            412 while a policy deploys it
GET    /api/decoys/library
POST   /api/decoys/validate        {"rule_yaml": "...", "decoy_id": "<id when replacing>"}
POST   /api/decoys/try             {"rule_yaml": "...", "method": "GET", "path": "/", "port": 80,
                                    "followed": false, "agent": false, "headers": {}, "body": ""}
```

- A decoy: `{"id", "type": "builtin"|"custom", "name", "description", "os": "linux"|"windows",
  "services": [{"port", "protocol", "tls"}], "rule_yaml"}`. `name` and `description` are the
  YAML's `title` and `description`; the request carries only `rule_yaml`.
- **validate** answers `{"valid": true}` or `{"valid": false, "error": "..."}` with exactly what
  saving would refuse (the YAML, every rule, every script compiled, the name unique in the
  account and not a built-in's). Pass `decoy_id` when the YAML is to replace that decoy, so its
  own name is no clash. It changes nothing and needs no MFA check.
- **try** answers `{"status_code", "content_type", "headers", "body", "fired", "rule", "rule_id",
  "level", "reason", "metadata", "script_error", "output", "error"}`; `status_code` 0: the rules
  leave the request unanswered (block). One try runs per account at once (429 otherwise).
- A policy chooses decoys with `"decoys": ["builtin-ubuntu-web", "<custom-id>"]`
  (`20-policies-access-control.md` §3): an empty list turns its decoys off; leaving the field
  out of a `PUT` keeps the policy's choice.
- Only owners and admins read or write decoys. Writes need an MFA check when the tenant
  requires one (`25-users-groups-and-account-settings.md`).

## 5. Events

- **Decoy accessed** (`peer.access.decoy`, Access Control), when a rule fires: the device, the
  destination and port, the protocol, the outcome, what the client sent (requests, user names,
  passwords and hashes it tried, commands, TLS fingerprints), and the rule: `rule`, `rule_id`,
  `level`, `tags`, `reason`, the script's metadata as `rule_<key>`, `chain`; and who connected:
  `program`, `caller_pid`, `agent`, `agent_program`. A rule that answers silently
  (`allow`, or `informational`) puts no event in the log; the device is still marked and the
  access is in its behaviour graph.
- **Decoy created / updated / deleted** (`decoy.created|updated|deleted`, Administration).
- Behaviour graph: the access is uploaded within about a minute of it (Endpoint → Peers →
  the device → **Behavior Sessions** → **View Graph**: a red **Decoy** node).

## 6. Limits

| | |
|---|---|
| Custom decoys per account | 100 |
| Decoys a policy chooses | 16 |
| Decoys a device deploys (its policies together) | 32: built-in ones first, then custom by ID |
| A decoy's YAML | 256 KB; 32 services; 64 rules |
| A rule's script | 2 s unless `timeout_ms` (at most 5000); all scripts of one event 5 s |
| Connections a device's decoys hold at once | 256; more are dropped and counted (*over-capacity*) |

## 7. Troubleshooting

| Symptom | Cause and check |
|---|---|
| A denied connection is not answered | The device is in no source group of an enabled rule of a policy with decoys chosen; the port is not one of the decoy's services (refused, not reported); the client predates decoys; none of the chosen decoys runs on this client (its log: *none of the N decoys chosen runs on this client*) |
| The device shows other decoys than the policy chose | Its client predates custom decoys and deploys the built-in ones |
| The decoy answered but there is no event | No rule fired (silent answers are not logged): **Try a request** shows which rule decides. The device is still marked (*Peer accessed decoys*) |
| `agent` is `false` for an AI agent | The program is not a known agent program and no AI filter names it: add it to an endpoint filter's agents (`29-edge-filters.md`) |
| A script's rule does nothing | `script_error` in the event or the try result; `on_error` decides (`allow` by default: silent) |
| A decoy will not save | `POST /api/decoys/validate` gives the reason; a name already used by a decoy or a built-in is refused |
| Deleting a decoy fails with 412 | A policy deploys it: remove it from the policy's Decoy tab first |
