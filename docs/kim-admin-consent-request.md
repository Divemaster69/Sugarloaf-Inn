# Admin consent request — Microsoft 365 connector

**Send to:** Kim Christopher (Microsoft 365 / Entra Global Administrator)
**Status:** drafted 2026-09-01, NOT yet sent — Joe must send from Outlook
**Why Claude can't send it:** no mail access; that access is what this
request unlocks.

Subject: Admin approval needed — Claude Microsoft 365 connector

---

Hi Kim,

I'm connecting Claude to my Outlook mail and it needs a one-time
tenant-wide admin consent that only a Global Administrator can grant.
It stops at your approval — I can't do this part.

In the Microsoft Entra admin center:

  Entra ID > Enterprise applications > Admin consent requests > My Pending

If you see a request from me, approve it there.

If nothing's pending, you can grant it directly instead:

  Entra ID > Enterprise applications

  Find BOTH of these:
    - M365 MCP Client for Claude
    - M365 MCP Server for Claude

  For each: open Permissions > Grant admin consent for <our tenant>

Both apps need it — approving only one leaves it broken. Afterward every
scope should read "Granted for <tenant>"; anything showing "Not granted"
or "Consent required" needs Grant admin consent clicked again.

It's a one-time thing for the whole org, not per-user.

Thanks,
Joe

---

## Notes for whoever picks this up

- Only a **Global Administrator** can approve Microsoft Graph permissions.
  Lesser reviewer roles can view, block or deny but not approve.
- **Two** app registrations need consent, not one. Granting only the client
  or only the server leaves the connector non-functional.
- Whether a request is already queued depends on the tenant's admin consent
  workflow. If Joe saw a justification box and a "Request approval" button,
  one was submitted. If he only saw "contact your administrator", nothing
  was sent and Kim has no pending item.
- After Entra consent, a Claude **org owner** must also enable the connector
  in Claude organization settings. Two-step: Entra + Claude.
- If a tenant consented before Claude's write tools shipped, the updated
  permission set needs re-approval before write tools activate.

Refs:
- https://support.claude.com/en/articles/12542951-set-up-the-microsoft-365-connector
- https://support.claude.com/en/articles/15183774-connect-to-microsoft-365
- https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/review-admin-consent-requests
- https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/grant-admin-consent
