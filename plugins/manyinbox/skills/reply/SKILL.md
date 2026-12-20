---
name: reply
description: Draft and, only after explicit approval of the exact text, send replies from SendSheep with the reply identity locked to the right brand. Use when the user says "reply to X", "answer that email", "send the draft", or approves a drafted reply.
---

# SendSheep — reply (approval-gated)

Replies are locked server-side to the address the mail arrived on — you
cannot send from the wrong product, and you must not try to work around
that.

## Workflow

1. Find the thread (`search_tickets` → `read_thread`). Confirm sender,
   domain, and what they actually asked.
2. Write the reply: short, direct, human, sender's language. Answer the
   question first. No signature block needed — SendSheep appends its own
   on free plans.
3. Save it with `draft_reply` and show the user the **exact text**.
4. Only when the user approves that exact text, call `send_reply` with
   `draft_id` and `confirm: true`. If they edit the text, the edited
   version is a new draft — show it again before sending.
5. After sending, confirm: to whom, from which address, thread id.
   Offer `mark_done` if the thread is resolved.

## Hard rules

- `confirm: true` means the human approved **this exact text**. Never
  pass it on your own judgement, never reuse an approval for different
  text, never batch-approve sends the user has not seen.
- "Send replies to everyone" is not approval of unseen text. Draft all,
  show all, then send the approved ones.
- Never reply to password-reset, magic-link, or 2FA mail. Never include
  codes, reset links, or credentials in a reply.
- Refund/payment promises, pricing exceptions, legal or security
  commitments: surface the decision to the user before drafting.
