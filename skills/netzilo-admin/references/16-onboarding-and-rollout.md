---
id: '16'
title: Day 0 to Production — Onboarding and Rollout
requires:
- api
executable_on:
- dashboard-assistant
- netzilo-harness
- human-operator
chars: 12877
sections:
- id: '0'
  title: What the admin sees first
  chars: 787
- id: phase-1-the-server-is-ready
  title: Phase 1 — The server is ready
  chars: 1186
- id: phase-2-design-the-groups-before-anyone-connects
  title: Phase 2 — Design the groups before anyone connects
  chars: 729
- id: phase-3-pilot-with-a-handful-of-devices
  title: Phase 3 — Pilot with a handful of devices
  chars: 754
- id: phase-4-replace-the-default-policy
  title: Phase 4 — Replace the default policy
  chars: 529
- id: phase-5-routes-dns-and-exit-nodes-if-needed
  title: Phase 5 — Routes, DNS and exit nodes, if needed
  chars: 466
- id: phase-6-posture-checks-in-report-mode-first
  title: Phase 6 — Posture checks, in report mode first
  chars: 710
- id: phase-7-ai-security-in-report-mode-first
  title: Phase 7 — AI security, in report mode first
  chars: 937
- id: phase-7b-clientless-access-if-browsers-without
  title: Phase 7b — Clientless access, if browsers without the client need access
  chars: 1185
- id: phase-7c-the-ai-gateway
  title: Phase 7c — The AI Gateway
  chars: 2989
- id: phase-8-roll-out-to-everyone
  title: Phase 8 — Roll out to everyone
  chars: 639
- id: the-first-week-mistakes-in-order-of-frequency
  title: The first-week mistakes, in order of frequency
  chars: 1073
- id: handover
  title: Handover
  chars: 431
---
# Day 0 to Production — Onboarding and Rollout

**Use this for a new customer, or an existing one expanding to a new team.** Most
first-week tickets come from doing things in the wrong order: devices enrolled before
groups exist, the permissive default policy removed too early, or AI security switched to
blocking on day one. This file is the order that avoids them.

Each phase has an exit test. Do not start the next phase until the current one passes.

---

## 0. What the admin sees first

**The onboarding form.** The first owner to sign in is asked for company name, website,
employee count and how they heard about Netzilo. It can be skipped with the close
control, and skipping does not break anything. It appears only once.

**The progress widget.** A floating button sits in the corner of the dashboard. Before
setup is complete it shows onboarding progress and prompts to finish remaining steps.
Afterwards it becomes a system status indicator, reporting signal, relay and DNS problems
at three levels: minor issues, severe degradation, and critical connection issues. Tell
the admin what it is on day one, because a red button later is otherwise alarming and
generates a ticket on its own. It can be hidden from the account menu.

---

## Phase 1 — The server is ready

**Cloud:** nothing to do. Go to phase 2.

**Self-hosted:** the installer leaves several things undone that will become incidents
later. Close them now, on day one, not after the first outage.

1. **Back up.** Nothing is automatic. Set up the backup in `02-server-operations.md` §6
   and prove a restore works before real data exists.
2. **Configure mail.** Without it, invitations and password resets never arrive.
   Until it is done, create users with passwords instead. See `04-identity-and-sso.md`.
3. **Cap container logs.** There is no log rotation by default and a busy server will
   fill its disk.
4. **Keep the cache port off the network.** An on-prem install publishes Redis on host
   port 6379, behind a generated password; bind it to loopback or firewall it
   (`02-server-operations.md` §2).
5. **Record where the keys live.** The identity provider master key and the encryption
   key cannot be regenerated. If they are lost, the deployment cannot be restored.

**Exit test:** the dashboard loads over a valid certificate, a test user receives a real
invitation e-mail, and a backup has been restored successfully at least once.

---

## Phase 2 — Design the groups before anyone connects

Groups are the unit of policy. Getting them wrong means re-doing every policy later.

1. **Decide the group model first.** Typically by role and by system type: one group per
   user population, one per class of server or network.
2. **Create the groups** before creating users, so users can be auto-assigned on
   creation and devices inherit them on enrolment.
3. **If the identity provider will drive groups**, configure that now and confirm names
   match exactly. Groups are matched by name and are never created from a token.

**Exit test:** every group that policy will reference exists, and is either populated or
will be populated automatically at enrolment.

---

## Phase 3 — Pilot with a handful of devices

Enrol between three and ten devices covering every operating system in use, owned by
people who will tolerate a problem.

1. **Leave the permissive default policy in place.** Removing it now hides connectivity
   problems behind policy problems.
2. **Enrol one device per platform.** Follow `05-client-install-and-deploy.md`. On macOS
   expect three separate approvals, not one.
3. **Verify each device reaches the network**, not just that it shows as connected.
4. **Test one real workload** end to end: a file share, an internal site, an SSH session.

**Exit test:** every pilot device can reach the intended resource, and
`netzilo status -d` shows direct connections where the network allows them.

---

## Phase 4 — Replace the default policy

Now, and not before.

1. **Write the replacement policies** from the group model, least privilege first.
2. **Confirm each pilot device still works** with both the new policies and the default
   in place.
3. **Remove the permissive default policy.**
4. **Re-test immediately.** If something breaks, this is why.

**Exit test:** pilot devices reach what they should and cannot reach what they should
not. Verify the negative case explicitly; people forget to test what should fail.

---

## Phase 5 — Routes, DNS and exit nodes, if needed

Only if the customer has networks that will not run the client.

1. **Stand up the routing peer** on Linux, and give it high availability with a second
   peer before anyone depends on it.
2. **Publish the route**, then the DNS that makes it usable by name.
3. **Test from a device that is not the routing peer.**

**Exit test:** a pilot device resolves and reaches a resource on the routed network by
name.

---

## Phase 6 — Posture checks, in report mode first

Posture checks silently exclude devices from policies they fail, so a mistake here looks
like a network fault.

1. **Create the check but do not attach it** to a policy yet.
2. **Look at the peer list** and confirm the indicators show what you expect across the
   fleet. A check that every Mac fails, because it names a Windows-only condition, is the
   classic error.
3. **Attach it to one policy** affecting pilot devices only.
4. **Never attach device-integrity or workspace checks to policies whose source group
   contains servers or routing peers.**

**Exit test:** the intended devices pass, the intended devices fail, and nothing else
changed.

---

## Phase 7 — AI security, in report mode first

1. **Create an endpoint filter** binding groups, operating systems, the Agents
   (process paths of the AI applications to intercept on Windows and macOS) and at least
   one guardrail: the filter saves without one, but then nothing is judged
   (`29-edge-filters.md` §1, §2).
2. **Run every rule in report mode.** Collect a week of real traffic.
3. **Review what fired.** Tune the rules that produce noise before anyone is blocked.
4. **Switch to blocking** one rule at a time, highest confidence first.
5. **Tell users in advance** that AI traffic is inspected and that the conversations of
   governed AI apps are recorded and readable by administrators (`14` §3), before the
   first block.

**Exit test:** a pilot device's AI app shows up as a session in Edge → Sessions
(point `endpoint`), a week of events with an acceptable false-positive rate, and a named
owner for tuning.

---

## Phase 7b — Clientless access, if browsers without the client need access

For contractors, partners and unmanaged devices that should use only a browser.

1. **Check the server has it**: management and dashboard with clientless access, a
   gateway, and `8443/tcp` open (`43-clientless-access-gateway.md` §2, §12.1).
2. **Pilot** with one group and a profile set to **Proxy → Automatic**; extension 5.0.455
   or later, allowed in private windows on Firefox (`43-clientless-access-gateway.md`
   §12.2).
3. **Decide per resource** whether browser users need it: resources behind process or
   Netzilo endpoint posture checks stay out of reach for browsers by design; give browser
   users a separate policy where they should reach them, gated by a posture check with
   only the **Netzilo Gateway** item so that it admits browser sessions and no device, and
   without OS minimums (`43-clientless-access-gateway.md` §3.4).
4. **Switch on** Settings → Permissions → Allow clientless access.

**Exit test:** a pilot user opens an internal site from the browser, their
`vp-<n>-PROXY` session shows their own public IP in Peers, and a resource they are not
allowed stays refused.

---

## Phase 7c — The AI Gateway

When agents and IDEs should reach the organisation's models and MCP servers through
Netzilo rather than with vendor keys on every laptop. The order matters: a gateway filter
with no models refuses everyone, and a filter without a gateway address shows nothing in
the Workplace.

1. **Install the gateway** on a Linux host (`curl -fsSL
   https://pkg.netzilo.com/download/linux/install_aig.sh | sh`), then start it as a
   service: `sudo netzilo-aigw up --management-url <url> --workplace-url
   https://go.netzilo.com` (on Cloud) `--setup-key <key> --service-pat <token>
   --ai-listen :8447`, with a setup key for the gateway's own peer and a service token
   of an admin Agent (`27-ai-gateway.md` §3). `up` waits until it is connected; confirm
   the peer appears under Endpoint → Peers.
2. **Add a provider** under Edge → Providers with its key, refresh the model list and
   enable the models you intend to grant (`45-ai-gateway-providers-and-limits.md` §1).
3. **Add a limit** — a monthly spend cap is the usual first one; it applies per user,
   not per team (`45` §2).
4. **Add MCP servers or a bundle** if agents need tools; decide the authentication type
   and, for a shared OAuth server, sign in as the admin (`46-ai-gateway-mcp-servers-and-bundles.md` §2).
5. **Create a gateway filter** for the pilot group: Models (Browse Models; at least one
   is required), the limit, the MCP grants, a **Gateways** address users will paste (the
   tunnel address `http://<gateway-name>.netzilo.network:8447`, or a published
   application in front of it, `27` §5), and at least one guardrail in report mode
   (optional on the filter, but nothing is judged without one). The MCP and Gateways tabs are
   not on the Continue path; open them by clicking (`29-edge-filters.md` §2).
6. **Test with curl** as a pilot user: `curl <gateway>/v1/models -H "Authorization:
   Bearer <token>"` lists the granted models; a chat completion answers; an ungranted
   model answers 400 `model X is not granted to this user`.
7. **Check the Workplace**: the pilot user opens Workplace → **AI Workspace**, sees the
   gateway **Online** in the Gateways & MCP Servers panel, sends one chat message, creates
   their AI Gateway token and connects one client from the Connect tab
   (`47-agentic-access-workplace.md` §2, §7).
8. **Tell users** which address to use and that usage per user and the conversation
   after the guardrails are recorded and readable by administrators (`14` §3).
   Guardrails govern the chat,
   Responses and Anthropic surfaces (Claude Code and Codex included); embeddings and
   text completions are limited and counted only (`27` §1).

**Exit test:** a pilot user's agent completes a request through the gateway, the request
shows under Dashboard → Agentic Activity, in Edge → Sessions (LLM tab) and in an
AI Usage report, an ungranted model is
refused with the exact 400 text, and the limit refuses with 429/402 when its window is
exhausted.

---

## Phase 8 — Roll out to everyone

1. **Send the user communication** before the install, not with it. Use
   `17-end-user-guide.md` as the basis.
2. **Deploy in waves**, by team, not all at once. Each wave should be small enough that
   one person can handle the questions.
3. **Watch the peer list** after each wave for devices that enrolled but never connected.
4. **Keep the previous access path working** until the last wave is done. Removing the
   old VPN on day one removes your fallback.

**Exit test:** device count matches expected headcount, and the support queue is quiet
for a week before the old path is switched off.

---

## The first-week mistakes, in order of frequency

| Mistake | What it looks like | Avoid by |
|---|---|---|
| Removing the default policy too early | Everything connects, nothing works | Phase 4, after replacements are proven |
| Attaching an impossible posture check | One platform silently loses all access | Phase 6, check the fleet first |
| Blocking AI traffic on day one | Users blocked mid-task, trust lost | Phase 7, report mode first |
| Gateway filter saved without a Gateways address | Models work by token, but no gateway in the Workplace's AI Workspace | Phase 7c step 5; the MCP and Gateways tabs must be opened by hand |
| Enrolling before groups exist | Devices land ungrouped, policies miss them | Phase 2 |
| Only approving one macOS prompt | AI features silently do nothing | Three approvals, see `05` |
| No backup on self-hosted | Recoverable incident becomes a rebuild | Phase 1 |
| Removing the old VPN immediately | No fallback during the transition | Phase 8 |
| Not telling users anything | Ticket volume, not technical failure | Phase 8 |

---

## Handover

Before you finish, make sure the customer has:

- A named owner for policy and for AI rule tuning.
- The backup procedure, tested, on self-hosted.
- The plan limits they are subject to (`31-plans-limits-and-billing.md`).
- The end-user guide (`17-end-user-guide.md`) in their own help system.
- The answers to their security review (`14-data-handling-and-privacy.md`).
- Any token created for this engagement deleted.
