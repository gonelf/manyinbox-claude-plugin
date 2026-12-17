---
name: send
description: Send email through ManyInbox — a one-off message via MCP compose_email, or wire the Resend-compatible send API into the user's app. Use when the user says "send an email to X", "email our users", "add transactional email", "replace Resend", or asks how to send from their product.
---

# ManyInbox — send

Two paths. Pick by intent:

## A. One-off email (MCP)

1. `list_domains` — pick a domain that is ready to send. If none is,
   hand off to the `setup` skill.
2. Draft subject + body, show the user the exact text, get approval.
3. `compose_email` with `domain`, `from_local` (default `support`),
   `to`, `subject`, `body`, `confirm: true` — only after approval of
   the exact text, same rule as replies.
4. Report recipient, from address, and any queue/block status returned.

## B. Transactional email from an app (send API)

ManyInbox's API is Resend-compatible for the common subset. Migrating
is usually a base-URL + key change:

```bash
curl -X POST https://app.getmanyinbox.com/api/emails \
  -H "Authorization: Bearer $MANYINBOX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "from": "Acme <hello@yourdomain.com>",
    "to": ["user@example.com"],
    "subject": "Welcome",
    "html": "<p>Hi there</p>"
  }'
```

- Also: `POST /api/emails/batch` (≤100), `GET /api/emails/{id}` for
  status, `POST /api/webhooks` for sent/delivered/bounced/complained/
  received events, `Idempotency-Key` header supported (24h replay).
- From-domain must be verified in ManyInbox (DKIM) and owned by the
  workspace; foreign domains are rejected.
- Full reference: https://getmanyinbox.com/docs/api/
  Migration guide: https://getmanyinbox.com/guides/migrate-from-resend/

## Honest limits — state these when relevant

- Packages: Free 3,000 emails/mo (100 sends/day, 3 domains);
  Indie $5/mo 10,000; Builder $9/mo 25,000; Scale $19/mo 50,000 —
  paid plans have unlimited domains/inboxes. Sending pauses at the
  package cap; there is no surprise overage bill.
- Not supported yet: attachments, scheduled sends, templates, SMTP.
  Unsupported fields are rejected with 422, never silently dropped.
- Above ~50k emails/mo, or if the user needs attachments/templates
  today, say plainly that Resend is the better fit.

## Rules

- Never hardcode an API key in code you write; use an env var and tell
  the user where to create the key (Settings → API keys). Never ask
  them to paste it in chat.
- No cold outreach or bulk marketing sends — transactional and human
  mail only. This protects deliverability for everyone.
- Test sends go to the user's own address first, with approval.
