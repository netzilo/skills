---
id: '17'
title: The End-User Guide — What to Give Employees
requires: []
executable_on:
- dashboard-assistant
- netzilo-harness
- human-operator
chars: 22736
sections:
- id: '1'
  title: Tell people before you install, not after
  chars: 1073
- id: '2'
  title: The page to publish
  chars: 11583
- id: '3'
  title: Translating what the employee says
  chars: 8474
- id: '4'
  title: What to tell an employee who asks what is monitored
  chars: 1013
---
# The End-User Guide — What to Give Employees

**Use this when the admin needs something to hand to their people.** Every file in this
skill set addresses the administrator. This one addresses the person whose laptop it is.
Most tickets that reach an admin are questions an employee could have answered in thirty
seconds with the right page in front of them.

Two ways to use it. Give the admin §2 to publish in their own help system, adapting the
names. Use §3 yourself when an admin relays an employee's complaint, because it maps what
the employee said to what is actually happening.

---

## 1. Tell people before you install, not after

Send this before the first device is enrolled. Silence generates more tickets than any
technical fault.

Cover four things, briefly:

1. **What it is.** A secure connection to company systems that replaces or supplements
   the old VPN.
2. **What changes for them.** Usually nothing visible. They sign in once and it runs.
3. **What is monitored.** Be honest and specific. Their ordinary web browsing and
   personal traffic are not inspected. Connections to company systems, and AI assistant
   usage where that is in scope, are recorded. If the company runs an AI gateway, say
   what it records about their use: which model or tool, when, how many tokens and what
   it cost, and MCP tool calls — never the text of a prompt or answer unless a guardrail
   matched it. If session recording is enabled anywhere, say so explicitly.
4. **Where to get help.** One link, one address.

Point four matters more than the other three. People who discover monitoring after the
fact escalate; people told in advance rarely do.

---

## 2. The page to publish

Adapt the product and contact names to the customer's own.

### Netzilo on your device

Netzilo connects your device securely to company systems. Once you have signed in it runs
in the background and you should not need to think about it.

**Signing in.** Open the Netzilo app: its window lists your company's workplace as
**Default Workplace**. Press **Connect** and sign in with your work account in the
browser page that opens. If your company gave you another workplace address, use **Add
Workplace** and enter it. After that the window shows your Workplace, and the Netzilo icon
in the menu bar or system tray has **Open...**, **Connect**, **Disconnect** and **Log
out**; closing the window leaves Netzilo running there. **Disconnect** signs you out and
keeps this computer registered: sign in again to reconnect. **Log out** frees the
computer for someone else: Netzilo forgets your workplaces and the next person to sign in
gets it as their own device. Use **Log out** only when you hand the computer over. On a Mac the
first launch asks you to approve the app in System Settings. There are **three separate
approvals** and all of them are needed: a network extension, a security extension, and
Full Disk Access for the security monitor. If you approve only the first, the app appears
to work but protection is not active.

**Checking it is working.** The Netzilo icon's menu shows Connected when everything is in
order. If it
shows anything else, try the four steps below.

**When something does not work**

1. **Check you are online.** Open any public website first. If the internet is down,
   nothing else matters.
2. **If you are on hotel, airport or café wifi**, open a browser and complete the network's
   sign-in page first. Netzilo cannot connect through an unfinished captive portal.
3. **Check your clock.** A device with the wrong date or time cannot establish secure
   connections. Set it to update automatically.
4. **Restart the app.** Quit it fully and reopen it. If asked to sign in again, do.

If those four do not help, contact support and include: what you were trying to reach,
what the app shows, whether other websites work, and roughly when it started.

**Things that are normal and do not need a ticket**

- The app briefly disconnecting and reconnecting when you change wifi, dock, or wake the
  laptop.
- Being asked to sign in again periodically. This is a security setting, not a fault.
- A slight delay on the first connection after waking.

**Things to report straight away**

- You are asked for your password by something that does not look like the normal
  company sign-in page.
- You lose access to something you had yesterday and nothing changed on your side.
- Your device is lost or stolen. Report this immediately, not tomorrow.

**Your own portal.** You can see the applications — each with **Online** or **Offline**
when this browser can check it — your devices, and, in the **AI Workspace**, a chat with
the AI models and tools granted to you next to the AI gateways and MCP servers themselves,
and manage your own profile, from the web portal your administrator will link (the
**Workplace**). The same Workplace is the Netzilo app's window, and in your browser the
**Workplace** button (a grid icon) at the top of the Netzilo extension's menu opens it; in
the Netzilo Enterprise Browser it is the new tab. While the Netzilo app on the computer
you open it from is connected and signed in as you, the **Devices** panel next to your
applications shows your devices and their connection quality, so you can check whether a
device is connected without asking anyone. If the app on that computer is signed in as
someone else, or set up by your IT team without your account, the Workplace shows no
devices there; that is expected. On
Windows and Mac an **Onboarding Progress** panel lists **Install Client** and **Install
Extension** until both are done; on an iPhone or iPad it offers **Install Enterprise
Browser**. If you turn on **Display Status** in the menu under your name, the same panel
shows **System Errors** when the app on this computer has lost its connection to the
company's servers.

**Using AI tools through the company gateway.** If your company grants you an AI
gateway, the Workplace menu shows **AI Workspace**: a chat with the company's models, which
can use the company's MCP tools after you allow each call, and beside it your gateways and
MCP servers. The gateway is how your AI tools (Claude Code, Cursor, an SDK, curl) reach the
company's models and tools too: open a gateway there, point the tool at its address and use
the access token the page creates for you — it is
yours, do not share it, and delete it under Profile Settings → Access Tokens if it leaks.
Your prompts and the tools' results are checked against the company's guardrails on the
way, and a refused request says why. What is recorded about your use is which model or
tool you used, when, how many tokens and what it cost, and the conversation itself as it
passed the guardrails (text a guardrail redacted stays redacted); the AI Workspace is
recorded the same way, and its chat history stays in your browser until you sign out. "Needs Attention" on an MCP server means you still have to connect
it: open it and press Connect. Files you or your tool attach (a PDF, an image, a document)
are checked too: a file the policy does not allow is refused with a message that names it,
for example `Netzilo Guardrail: account_statement.pdf: financial records, not development
material.` Send your next message without it and the conversation goes on; sending the
same file again with the same request is refused again.

**AI assistants in your browser.** If your company applies an AI policy to ChatGPT,
Claude or Gemini in your browser, you notice it in three ways. A value the policy does
not allow out — a card number, a social security number — is replaced before it leaves:
the message you sent shows a bracketed token such as `[CARD-REDACTED]` in its place, and
the same token appears in the answer where the assistant repeats it. A message the policy
does not allow at all is refused: ChatGPT shows an error naming the rule; Claude and
Gemini answer "Netzilo Guardrail: Blocked by rule: <rule name>". Answers can appear a
moment later than usual while they are checked, and a short answer arrives all at once at
the end. Reloading a conversation shows the redacted version, not the original; that is
expected. The Netzilo extension's popup shows **Protection: Active** when it is working
and **Inactive** when it is not. If you also run the Netzilo app, the extension may
report that the desktop client governs this browser: the app is doing the same checks
itself and nothing is wrong.

**If your AI tools say "Response action: AI access is isolated".** Your company's
security team — or Netzilo itself, when it detects that an AI session is being misused —
can stop AI activity for a session, a person, a team or an AI tool while they look into
something. Every AI request covered is then refused with a message like *Response action:
AI access is isolated by an administrator. Reason: … Reference: …*, in your coding agent,
desktop AI app or web chat alike. This is deliberate, not a fault: nothing on your device
fixes it, and retrying gives the same answer. Read the reason; if you need AI access back
for your work, send your administrator the **Reference** from the message and what you
were doing. Access returns on its own when they lift it (within about half a minute in a
browser).

**Signing in Claude Desktop with your organization.** If your company grants you an AI
gateway, Claude Desktop can sign in through it with **Sign in with your organization**.
The address to enter is the **Anthropic API** address in your gateway's **Details** tab
(Workplace → AI Workspace, click the gateway) — it
ends in `/anthropic`; the shorter gateway address fails. Claude then shows a code
(`XXXX-XXXX`) and opens a page in your browser headed "Claude wants to access your Netzilo account". Check
that the code on the page is the one Claude shows you, then press **Allow**. The page
says **Access allowed** and that Claude signs in on its own within a few seconds; go back
to Claude. If the page asks you to **Enter the code** instead, type it as Claude shows
it; "That code was not found or has expired" means retype it or start again from Claude.
Approving creates an access token in your name, named **Claude (MCP)** and listed under
Profile Settings → Access Tokens; it renews itself, so you are not asked again. To sign
Claude out of the gateway, delete that token there; Claude asks you to sign in the next
time.

**If you use only the browser extension (no Netzilo app).** Your company may let you open
internal sites from Chrome, Edge or Firefox with just the Netzilo extension. Click the
Netzilo icon, **Login**, and sign in with your work account. The popup's **Private
access** line then shows the address of your company's gateway, and internal sites open
like any other. The first internal page after a break of an hour or more takes a few
seconds. On Firefox, allow the extension in private windows when asked (`about:addons` →
Netzilo Secure Browser → Run in Private Windows: Allow); without it Private access shows
"unavailable". If you also have the Netzilo app, the extension leaves the work to the app
and shows its state (On or Off). Safari cannot be used this way.

**If your company publishes applications for the browser.** Some internal applications
may be given an address of their own (such as `crm.apps.example.com`) that works in any
browser, on any device, with nothing installed. Open the tile on the Workplace's
**Applications** page, or the address directly: the first time, and once every 12 hours,
you sign in with your work account and see *Logging in* for a few seconds. *Access
Denied* with *not allowed to open* means the application is not shared with your account;
*Access Failed* means it could not be reached right now: both are for your administrator,
nothing on your side changes them. *Access Denied* with *because posture check … failed*
names what your device is missing — the Netzilo Workspace or Enterprise Browser your
company asks for, a firewall, disk encryption — and *Additional Protection Required*
means this browser needs the Netzilo extension, which the dialog offers to add or connect.
Fix that, sign out of the Workplace and open the application again. Allow cookies for the
application's address if your browser blocks them.

**If your company uses the Netzilo Workspace (Windows only).** Some applications may
be set up to open inside a protected workspace. You start them from the shortcuts folder
on your Desktop and in the Start menu, not from their usual icons. A few things are
normal there: the windows may carry a watermark or a coloured border; copying text out of
or pasting into them may be blocked; they may not show up in screen shares; and if the
windows go **blurry**, a security check on your device is failing (a screen lock or disk
encryption that is off, an out-of-date antivirus) — fix that and they clear on their own.
If you see "**Your workspace will be restarted in N seconds**", your administrator
changed a setting; save your work. Do not keep your own files in the shortcuts folder —
it is rebuilt whenever your settings update. The Workspace exists only on 64-bit Windows
with the standard company install; on Mac, Linux or an ARM laptop these applications
work as before or the web page is blocked, which is expected.

---

## 3. Translating what the employee says

When an admin forwards a complaint, this maps it to a cause and the file that fixes it.

| What the employee says | What is usually happening | Where to look |
|---|---|---|
| "The VPN keeps dropping" | Normal reconnect on network change. Only a fault if it fails to reconnect | `13-log-interpretation.md` §4.4 |
| "It says connected but I can't reach the server" | Policy, route or posture, not connectivity | `11-connectivity-diagnosis.md` |
| "It stopped working after I got back from the office" | Network change, captive portal, or clock drift | §2 steps 2 and 3 |
| "It asks me to log in all the time" | Login expiration setting, working as configured | `24-peers-and-setup-keys.md` |
| "It worked yesterday and now it doesn't" | A policy, group or posture check changed. Check Activity first | `20-policies-access-control.md`, `15-incident-response-and-recovery.md` §6.2 |
| "My AI assistant stopped working" (on the device) | Inspection, a blocked guardrail, or certificate trust | `10-ai-security-aidr.md` §9 |
| "My AI assistant stopped working" (through the company gateway: a refusal names the gateway, or the tool is configured with the gateway address from the Workplace) | A gateway refusal: no model granted to the user, a limit reached (429/402), an MCP server that needs a new sign-in, or an expired access token (401) | `47-agentic-access-workplace.md` §5 |
| "My file was refused" / "Netzilo Guardrail: <file name>: …" (Claude Code, a chat app, through the company gateway) | A file guardrail, working as configured: the message names the file and why; the conversation continues without it | `50-ai-gateway-file-guardrails.md` §5 |
| "ChatGPT shows [SOMETHING-REDACTED]" / "my answer was cut" / "Claude answered Netzilo Guardrail: Blocked by rule …" | A guardrail redaction or block in the browser, working as configured: the bracketed token is the rule's replacement text, the refusal names the rule, and a reloaded chat shows the redacted version | `49-browser-extension-aidr.md` |
| "Every AI tool I use says 'Response action: AI access is isolated'" | A response action (isolation, the AI Kill Switch) covers the user, their group, the agent or the session — set by an administrator, or by Netzilo itself when a guardrail contained the session ("…by a guardrail") | `51-ai-response-actions.md` §7, §10 |
| "Claude Desktop says gateway SSO …" (metadata invalid, no device_authorization_endpoint, discovery failed 401, device init failed) | The endpoint is not the gateway's `/anthropic` address, or the gateway or server is too old for the device sign-in | `47-agentic-access-workplace.md` §5 |
| "The approval page asks me for a code" / "is this code right?" | The device sign-in's approval page; the code must be the one the application shows. Compare, then Allow | §2 "Signing in Claude Desktop", `47-agentic-access-workplace.md` §5 |
| "Everything is slow since this was installed" | Relayed connection, or an inspection rule doing too much work | `11-connectivity-diagnosis.md`, `10-ai-security-aidr.md` |
| "The Workplace shows System Errors" / "a red panel shows Management Server — Disconnected" | The Netzilo app on that computer reports a lost connection: Management or Signal (red), all relays or all DNS servers failing (orange), some DNS servers failing (yellow). Shown only after **Display Status** is turned on in the user menu (Windows, macOS, iOS) | `07-client-troubleshooting.md`, `11-connectivity-diagnosis.md` |
| "The Workplace shows no devices" / "it says Netzilo is not signed in" although the app says Connected | The Netzilo app on that computer is not the employee's own: signed in as someone else, set up with a setup key, or connected to another company's server. The Workplace shows only the user's own connected device | `47-agentic-access-workplace.md` §9.3 |
| "The Netzilo window asks me to pick a workplace" / "This address is not a Netzilo workplace" / "Sign-in did not complete" | The workplace picker of a signed-out Netzilo app, extension or Enterprise Browser: press **Connect** on the company's workplace. The error means the address typed under **Add Workplace** is wrong (the app wants the management server address, the browser the Workplace address) or the sign-in was cancelled | `47-agentic-access-workplace.md` §9.2 |
| "I can't find Network Routes / Admin Panel / Advanced in the Netzilo menu" | Removed from the app; routes are chosen with the command line, the dashboard is reached from the Workplace | `06-client-cli-reference.md` §5 |
| "I can't see the page my colleague sees" | Role, not a fault. Most pages are admin-only | `25-users-groups-and-account-settings.md` |
| "I was told to approve something on my Mac and I clicked no" | Extension approval declined; features silently inactive | `07-client-troubleshooting.md` |
| "My work apps went blurry" | A workspace posture check is failing on the device (screen lock, disk encryption, antivirus…). The apps keep running; the blur clears when the check passes | `26-profiles-secure-workplace.md` §9 (blurred windows row), `21-posture-checks.md` |
| "It says my workspace will restart in N seconds" | The admin saved a change to the workspace profile. Expected; save work and let it restart | `26-profiles-secure-workplace.md` §2 "Changing a live workspace", §9 |
| "I can't paste into / copy out of the app" | Restrict Clipboard Access in the workspace profile (to / from / both), working as configured | `26-profiles-secure-workplace.md` §2, §9 |
| "My screen share shows nothing where the app is" | Restrict Screen Sharing in the workspace profile | `26-profiles-secure-workplace.md` §2, §9 |
| "The shortcut folder is missing" / "there's nothing in it" | No folder name in the profile, the application is not installed at the configured path, the service started before they signed in, or the workspace failed to create. Not available at all on Mac, Linux, ARM or a non-admin install | `26-profiles-secure-workplace.md` §9 (shortcuts and never-created rows) |
| "The apps in the workspace have no internet" / "it just says Initializing Netzilo" | The workspace's own network identity (its setup key) is spent, expired or revoked, or its peer has no policy to the destination — the host being online proves nothing about the workspace peer | `26-profiles-secure-workplace.md` §9 first row, `24-peers-and-setup-keys.md` |
| "Private access says unavailable" (browser extension) | The reason is shown when hovering over the word: most often Firefox without private-window access, a proxy owned by a browser policy or another extension, or an operating-system proxy the profile does not name | `43-clientless-access-gateway.md` §11.2 |
| "The application tile is missing" | The Workplace lists no published applications; the address works directly, and an administrator can add it as a profile bookmark | `44-published-applications.md` §5 |
| "Access Denied" on a published application | The user's groups do not admit the application, or publishing is off for the tenant | `44-published-applications.md` §4, §12 |
| "Access Failed" / "took too long to answer" on a published application | The user's tunnel does not reach the application's network: route, policy or a posture check the reverse-proxy peer cannot pass | `44-published-applications.md` §11.3 |
| "I can't copy / print / download / upload in the application" / "there is a watermark" / "Access restricted" on a page of a published application | The application's restrictions, set by the administrator; a Netzilo notice names what was stopped. Nothing to fix on the device; an exception is the administrator's change | `44-published-applications.md` §4.2, §12 |
| "I can open public sites but not our internal ones in the browser" | The user's policies, a posture check a browser cannot pass, or the gateway port | `43-clientless-access-gateway.md` §11.3, §3.4 |
| "Our internal site works by IP but not by name, only in this browser" / "the browser switches it to https" | That browser pinned the name to HTTPS after something answered for it over HTTPS outside the tunnel; a one-site reset in that browser, then remove the source | `43-clientless-access-gateway.md` §11.3a, `41-remediation-workflows.md` §13 |
| "The app closes as soon as I open it" (recording enabled) | Recording consent was declined or the recording storage is not configured; the workspace closes when it cannot record | `26-profiles-secure-workplace.md` §9 |

---

## 4. What to tell an employee who asks what is monitored

Answer honestly and specifically. Vague answers create escalation.

What the company can see: which devices exist and their security posture, which internal
systems were reached and when, all administrative changes, and AI assistant activity
where it is in scope, including the content that triggers a security rule. Through the
company's AI gateway: which model or tool was used, when, how many tokens, what it cost
and which MCP tools were called — never the text of a prompt or an answer unless a
guardrail matched it.

What it cannot see: the contents of ordinary encrypted traffic between the device and
company systems, and personal browsing outside the scope of the inspection rules.

The full detail, including every device attribute collected, is in
`14-data-handling-and-privacy.md`. Give employees the summary and give their
representatives the detail if asked. Do not improvise an answer that is narrower than
what the product actually does.
