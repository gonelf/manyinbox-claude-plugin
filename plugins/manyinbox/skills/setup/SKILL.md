---
name: setup
description: Set up ManyInbox — create an account/API key, add domains, forward mail in, verify sending. Use when the user asks "how do I connect ManyInbox", "add my domain", "why can't I send", or when MCP tools fail with auth/domain errors.
---

# ManyInbox — setup

ManyInbox is email for indie hackers: send app email, receive every
project's mail in one inbox, reply locked to the right brand. Pricing
is by email package, not per domain/inbox: Free 3,000/mo, Indie
$5/mo 10,000, Builder $9/mo 25,000, Scale $19/mo 50,000; paid plans
have unlimited domains and inboxes.

## Steps

1. **Account + key** — sign up at https://app.getmanyinbox.com
   (Google or magic link), then Settings → API keys → create key
   (`mi_live_…`, shown once). The same key powers this plugin's MCP
   connection and the send API. Never ask the user to paste it in
   chat; plugin configuration stores it in Claude Code's credential
   store.
2. **Add domains** — in the app, add each product domain. Free plan:
   3 domains; paid: unlimited.
3. **Forward mail in** — point each address (hello@, support@,
   sales@, …) at the forwarding target the app shows for that domain,
   using the user's existing mail setup. Nothing to migrate; existing
   mail keeps working. The app has per-provider guides.
4. **Verify sending** — add the DKIM records the app shows, then use
   Domains → Setup → Re-check. Replies queue until sending is
   verified rather than sending with a broken identity.
5. **Verify the plugin works** — `list_domains` should return the
   workspace's domains and sending readiness. Then `search_tickets`
   for the first forwarded mail.

## Troubleshooting

- **Auth errors on every tool** — key missing/revoked/wrong workspace.
  Create a fresh key and re-run plugin configuration.
- **Domain not ready to send** — DKIM records missing or not yet
  propagated; check Domains → Setup in the app for the exact records.
- **"Domain already claimed"** — another workspace verified it first.
  The app offers TXT ownership reclaim (`_manyinbox` TXT record) for
  the real owner.
- **Mail not arriving** — forwarding rule not pointing at the target,
  or the sending provider is holding it. Send a test from an outside
  address and watch the inbox.

Docs: https://getmanyinbox.com/docs/ ·
API: https://getmanyinbox.com/docs/api/ ·
vs Resend: https://getmanyinbox.com/vs/resend/
