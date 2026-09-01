# Sugarloaf Inn / Upward Management — Project Notes

Read this first. It exists so sessions stop re-litigating settled facts.

## Email — SETTLED, do not re-derive

- Joe's email is **joe@upmgt.org**, hosted on **Microsoft 365 / Outlook**.
- **There is no Gmail account.** The Gmail connector is installed on the
  account but is a dead end — do not suggest it, do not try to use it.
- The **Microsoft 365** connector (`outlook_email_search`, calendar,
  SharePoint, OneDrive, Teams) was installed 2026-09-01. It was not in the
  installed list before that and had to be found via the connector
  directory's browse view, not the default Connectors tab.

### BLOCKED as of 2026-09-01: awaiting Entra admin consent

Installing the connector was not enough — the tenant requires admin
consent. **Kim Christopher** is the Microsoft 365 / Entra Global
Administrator who must grant it. Only a Global Admin can approve Microsoft
Graph permissions.

**Two** apps need consent, not one — `M365 MCP Client for Claude` and
`M365 MCP Server for Claude`. Approving one leaves it broken.

After Entra consent, a Claude **org owner** must also enable the connector
in Claude organization settings.

Draft request to Kim: `docs/kim-admin-consent-request.md`. As of this
commit it is **not yet sent** — Joe sends it from Outlook, since Claude has
no mail channel until this very thing is approved.

Before assuming this is still blocked, re-check: `ListConnectors` for
`enabledInChat`, and the live tool list for `outlook_email_search`.

### Gotcha: installed != available

Account-level install does NOT load the tools into a session. A session
assembles its tool list at startup, so a connector installed mid-session is
invisible until a new session starts.

To check, don't guess — verify:
1. `ListConnectors` → look at `enabledInChat`, not `installState`
   (`installState: "unknown"` means unknown, NOT disconnected)
2. Search the live tool list for `outlook_email_search`. If it isn't there,
   the connector is not usable no matter what the settings page shows.

## Environment limits — SETTLED

- Cloud Claude Code sessions run in a datacenter container with **no channel
  to Joe's Mac Studio or laptop**. No screen access, no remote control.
  This is a capability limit, not a permissions one — granting permission
  changes nothing. Don't ask him to grant it.
- Past remote-control work (RustDesk, Tailscale, Mac Studio) ran with Claude
  Code installed **locally on the Mac**. That is a different setup from a
  cloud session.
- **Sessions cannot read each other's transcripts.** Only titles, dates and
  status summaries are visible. If Joe references a past conversation, ask
  him for the substance rather than claiming to look it up.
- Outbound network is restricted by policy (DNS-over-HTTPS to dns.google and
  cloudflare-dns.com returned 403 at the proxy). No DNS CLI tools installed.

## Open threads (from prior session status summaries — details unverified)

- **Lobster meat vendor pricing** (Aug 29): emails drafted and committed;
  blocked on a vendor list from Joe, and on email access.
- **Housing Maine partnership model** (Aug 29): blocked on the operating
  agreement, confirmation of the entity name, and access to the Housing
  Maine mailbox.
- **Upward Management financials** (Aug 29): was blocked on GitHub repo
  creation.

## Working style

Joe often works by voice and is frequently mobile. Lead with the answer and
the next concrete action. Verify claims with a tool call rather than
asserting from memory — and say plainly when something can't be done
instead of routing around it.
