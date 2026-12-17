# ManyInbox for Claude Code

Email for indie hackers, inside Claude Code. Send app email, receive
every project's mail in one inbox, and reply locked to the right brand
— Claude can read, search, triage and draft; **sending always needs
your approval of the exact text**.

Stop paying per domain and per inbox. Pay for the emails you use:
Free 3,000/mo · Indie $5/mo 10,000 · Builder $9/mo 25,000 ·
Scale $19/mo 50,000, unlimited domains/inboxes on paid plans.
[ManyInbox](https://getmanyinbox.com) · [vs Resend](https://getmanyinbox.com/vs/resend/)

## Install

```bash
claude plugin marketplace add gonelf/manyinbox-claude-plugin
claude plugin install manyinbox@manyinbox
```

Or inside a Claude Code session:

```
/plugin marketplace add gonelf/manyinbox-claude-plugin
/plugin install manyinbox@manyinbox
```

When prompted, paste your ManyInbox API key — create one at
[app.getmanyinbox.com](https://app.getmanyinbox.com) → Settings →
API keys. It is stored in Claude Code's credential store, never in
`settings.json`, and you can revoke it in ManyInbox any time.

No account yet? Sign up free at https://app.getmanyinbox.com, add a
domain, forward mail in — setup takes about 10 minutes and your
existing mail keeps working.

## What you get

**MCP server** (`manyinbox`) — 9 tools over your unified inbox:
`list_domains`, `search_tickets`, `read_thread`, `draft_reply`,
`list_drafts`, `send_reply`, `mark_done`, `delete_thread`,
`compose_email`. Reply identity is locked server-side to the address
mail arrived on, so Claude cannot answer from the wrong product.
Send/delete tools require `confirm: true`, which the skills only pass
after you approve the exact text.

**Skills**

| Skill | What it does |
|---|---|
| `/manyinbox:inbox` | Check/search mail across all projects, summarised by domain |
| `/manyinbox:triage` | Bucket the waiting queue, draft replies, mark done the noise |
| `/manyinbox:reply` | Draft a reply, show exact text, send only on your approval |
| `/manyinbox:send` | One-off sends, or wire the Resend-compatible send API into your app |
| `/manyinbox:setup` | Account, API key, domains, forwarding, sending verification |

Or just ask naturally: *"any new email?"*, *"triage my inbox"*,
*"draft a reply to that refund request"*, *"add transactional email
to this app"*.

## Safety

- Claude drafts; you approve exact text before anything sends.
- Password-reset / magic-link / 2FA mail is never acted on.
- One API key = one workspace; revoke any time in Settings.
- Mail is stored in the EU, never sold, never used as training data.

## Develop / test locally

```bash
claude plugin validate ./plugins/manyinbox
claude --plugin-dir ./plugins/manyinbox
```

## Links

- Site: https://getmanyinbox.com
- Docs: https://getmanyinbox.com/docs/
- Send API: https://getmanyinbox.com/docs/api/
- Migrate from Resend: https://getmanyinbox.com/guides/migrate-from-resend/

MIT licensed. Built by an indie hacker running 17 products.
