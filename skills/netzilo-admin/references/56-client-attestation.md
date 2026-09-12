---
id: '56'
title: Admin Skill — Client Attestation
requires:
- server-shell
executable_on:
- netzilo-harness
- human-operator
chars: 9771
sections:
- id: '1'
  title: Settings (`management.json`)
  chars: 1679
- id: '2'
  title: What each setting does to a device
  chars: 962
- id: '3'
  title: The peer's attestation status
  chars: 1646
- id: '4'
  title: The activity event
  chars: 1249
- id: '5'
  title: Rolling out
  chars: 955
- id: '6'
  title: Revoking a key
  chars: 857
- id: '7'
  title: Diagnosis
  chars: 1403
---
# Admin Skill — Client Attestation

Client Attestation lets Management tell requests that come from a Netzilo release build from
requests that come from anything else: a client rebuilt from old or modified source, upstream
NetBird, or a script speaking the protocol. Every login, sync and network map request of a
current client carries an attestation made with a key that only Netzilo release builds hold;
Management checks it and, depending on its setting, records or refuses the ones that fail.

It raises the cost of impersonating a client. It is not a secret on the device: someone with a
release binary and time can extract its key, which is why Netzilo rotates and revokes keys
(§6). It does not replace setup keys, SSO, posture checks or policies; it adds one more check
in front of them.

Requires Management 5.8.800 or later. Clients attest from 5.8.800: the desktop clients
(Windows, macOS, Linux), the container images, the Netzilo Gateway and reverse proxy, and the
AI Gateway (its peer is built in).

---

## 1. Settings (`management.json`)

Both at the top level of `management.json`, next to `StoreConfig`. Read at start: change them,
then restart Management (devices reconnect by themselves).

| Key | Values | Effect |
|---|---|---|
| `ClientAttestation` | `"off"` (default; also unset or empty), `"report"`, `"enforce"` | `report` lets every client in and records each one whose attestation failed. `enforce` also refuses them. `off` records and refuses nothing, but each peer's attestation status is still shown (§3) |
| `ClientAttestationRevokedKeys` | list of key ids in hex, e.g. `["0xa1183c66"]` | attestations made with these keys fail as **revoked**, although the server's build accepts them (§6). Empty or unset revokes nothing |

```json
"ClientAttestation": "report",
"ClientAttestationRevokedKeys": []
```

An unknown value of `ClientAttestation` (such as `"on"`, or `"Enforce"`: the values are
lower case) is logged as `ClientAttestation "on" is not off, report or enforce: client
attestations are not checked` and treated as `off`. An entry of `ClientAttestationRevokedKeys` that is not a valid key id is logged as an
error, and that key is **not** revoked: check the start-up log after changing it.

Management logs its setting at start:

```
ClientAttestation report: requests whose client attestation failed are reported; keys accepted [0x…, 0x…], revoked []
```

Where the file lives: on the one-line install `/opt/netzilo/management.json` (then
`docker compose restart management`); on Kubernetes the `net-management` chart's
`management.json` (its template under `files/`, rendered into the `net-management-cfg`
secret), then a rollout of the deployment.

---

## 2. What each setting does to a device

| Device's attestation | `off` | `report` | `enforce` |
|---|---|---|---|
| valid | connects | connects | connects |
| fails (missing, unknown key, revoked, expired, invalid) | connects | connects; **Client attestation failed** recorded, "it was let in" | **refused**; Client attestation failed recorded, "was refused" |

A refused device is not told why. At login and on its periodic sync it gets
`FailedPrecondition`, on its update stream and its network map request `PermissionDenied`,
with a general server error and nothing else. The reason is in the activity event (§4) and
in the peer's attestation status (§3), which the account's administrators see. To have
older Netzilo clients told to upgrade, set `MinClientVersion` as well (`02` §22.2): it is
checked first and says so.

It keeps retrying and is let in by itself once it runs an attesting client, or once the server
is set back to `report` or `off`.

---

## 3. The peer's attestation status

Every peer's page (Endpoint → Peers → the peer) has an **Attestation** row, and the peers API
returns the same value as `attestation`:

| Shown | `attestation` | Meaning |
|---|---|---|
| **Valid** | `valid` | the last request carried a correct attestation from a release build |
| **Missing** | `missing` | no attestation: a client older than 5.8.800, upstream NetBird, or a rebuilt client |
| **Revoked** | `revoked` | made with a key listed in `ClientAttestationRevokedKeys` |
| **Invalid** | `unknown_key` | a key this server does not accept: a client that is not a Netzilo release build (a development build), or a server older than the client's release that does not know its key yet |
| | `expired` | the attestation's time is more than 15 minutes from the server's: the device clock is wrong |
| | `invalid` | forged or corrupted |
| **Not checked** | empty | no request with the device's system information was checked since Management was upgraded; set at the device's next reconnect or sync |

- The status is recorded under **every** setting, `off` included, so the rollout (§5) starts by
  reading it.
- It is the status of the device's last request that carried its system information (login,
  the update stream, a periodic sync with something to update). Requests without it leave the
  status as it is.
- A device refused under `enforce` never reaches the point where its information is saved; its
  status is written with the refusal event (at most once an hour).
- A change of the status changes nothing about the device's access and causes no network map
  update for other devices.

---

## 4. The activity event

**Client attestation failed** (`peer.attestation.failed`), category Access Control:

```
Peer laptop-42 from 203.0.113.7 Türkiye, Ankara was refused: client attestation failed (no attestation) for client 5.6.640 on Darwin
Client attestation of peer laptop-42 from 203.0.113.7 Türkiye, Ankara failed (no attestation) for client 5.6.640 on Darwin; it was let in
```

| Meta field | Content |
|---|---|
| `reason` | `missing`, `unknown_key`, `revoked`, `expired`, `invalid` (shown as no attestation, unknown key, revoked key, expired, invalid attestation) |
| `refused` | `true` under `enforce`, `false` under `report` |
| `client_version`, `os` | the client's; taken from what the device last reported when the request carried none |
| `real_ip`, `location_country_code`, `location_city_name` | the address the request came from |
| the peer's name, FQDN and Netzilo IP | as on the other peer events |

Recorded at most **once an hour per device and reason** (per Management replica with several
replicas, `02-server-operations.md` §21), so a device that keeps retrying does not flood the
log. Not recorded under `off`. List them with
`GET /api/events/paginated?code=peer.attestation.failed`, or stream them (`30` §4).

---

## 5. Rolling out

1. Upgrade Management to 5.8.800 or later. With `ClientAttestation` unset nothing changes, and
   the peers' **Attestation** row starts filling in as devices reconnect.
2. Upgrade the clients: installers or MDM, the container images (`05` §6), the Netzilo
   Gateway, reverse proxy and AI Gateway. Watch peers move from **Missing** to **Valid**.
3. Set `"ClientAttestation": "report"` and restart Management. Read the **Client attestation
   failed** events: they name every device that would be refused. Fix clocks for `expired`,
   upgrade the rest.
4. When only devices you mean to refuse are left, set `"enforce"` and restart.

To go back, set `"report"` or `"off"` and restart: refused devices reconnect by themselves within
a minute or two.

`report` records an event per failing device each hour. While many devices still run old
clients, that is many events; step 1 shows the same information on the peers without events.

---

## 6. Revoking a key

Netzilo rotates the attestation key when one is exposed, announces the id of the key to retire,
and ships clients signed with the next key. The server already accepts the next key before any
client uses it, so devices can be upgraded in any order relative to the server.

To retire a key at once, without waiting for a server release:

```json
"ClientAttestationRevokedKeys": ["0xa1183c66"]
```

Restart Management. From then on attestations made with that key fail as **revoked**: under
`enforce` those devices are refused (honest devices not yet upgraded included), under `report`
they are recorded. A later server release removes the key for good.

`MinClientVersion` does **not** retire a key: the version is what the client reports. Use it to
move honest devices to a newer client, and the revocation list to cut a key off.

---

## 7. Diagnosis

| Symptom | Check | Fix |
|---|---|---|
| Many peers **Missing** | their client version on the peer list | upgrade them to 5.8.800 or later (§5 step 2) |
| A peer **Invalid**, events `reason` `expired` | the device's clock | turn on time synchronisation on the device |
| A peer **Invalid**, `reason` `unknown_key` | is it a Netzilo release build? Is the server older than the client? | install the release client; upgrade Management |
| Every up-to-date peer **Invalid** right after a server upgrade | the start-up line `keys accepted []` and the warning `this build accepts no attestation key, every client fails it` | the server binary is not a Netzilo release build: install the release image |
| A peer **Revoked** | `ClientAttestationRevokedKeys` | upgrade the device's client, or take the key off the list and restart |
| Refused devices under `enforce` | Activity: Client attestation failed, `refused` true | upgrade them, or go back to `report` (§5) |
| The list entry did not revoke | start-up log `ClientAttestationRevokedKeys: key id "…" is not hex: this key is NOT revoked` (or `is not up to 8 hex digits`) | write it as in the announcement: `"0x"` plus up to eight hex digits |
| Status stays **Not checked** | the device has not reconnected or synced with its information since the upgrade | wait for its next reconnect, or reconnect it (`netzilo down` / `netzilo up`) |
