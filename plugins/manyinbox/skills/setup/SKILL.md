---
name: setup
description: Set up SendSheep — create an account, connect with OAuth, add domains, forward mail in, verify sending. Use when the user asks "how do I connect SendSheep", "add my domain", "why can't I send", or when MCP tools fail with auth/domain errors.
---

# SendSheep — setup

SendSheep (formerly ManyInbox) is email for indie hackers: send app
email, receive every project's mail in one inbox, reply locked to
the right brand. Pricing is by email package, not per domain/inbox:
Free 1,000/mo, Indie $5/mo 10,000, Builder $9/mo 25,000, Scale
$19/mo 50,000; unlimited domains and inboxes on every plan.

## Steps

1. **Account and connection** — sign up free on the SendSheep
   website (Google or magic link), then connect SendSheep in Claude
   and approve access when asked. Access uses OAuth, so there is no
   key to copy or paste. Never ask the user to paste any credential
   in chat.
2. **Add domains** — in the app, add each product domain. Domains
   are unlimited on every plan, Free included.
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

- **Auth errors on every tool** — the connection expired or was
  revoked. Ask the user to reconnect SendSheep and approve access
  again.
- **Domain not ready to send** — DKIM records missing or not yet
  propagated; check Domains → Setup in the app for the exact records.
- **"Domain already claimed"** — another workspace verified it first.
  The app offers TXT ownership reclaim (`_manyinbox` TXT record) for
  the real owner.
- **Mail not arriving** — forwarding rule not pointing at the target,
  or the sending provider is holding it. Send a test from an outside
  address and watch the inbox.

