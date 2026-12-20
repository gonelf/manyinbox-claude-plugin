---
name: triage
description: Triage the SendSheep waiting queue — categorise threads, draft replies for review, mark done what needs no reply. Use when the user says "triage my inbox", "clear the queue", "draft replies to everything waiting", or after a launch/outreach push.
---

# SendSheep — triage

Goal: leave the Waiting queue empty or explicitly decided, with drafts
ready for human approval. Sending is never part of triage.

## Workflow

1. `search_tickets` with a generous `limit` (50–100) across all domains.
2. Bucket every thread:
   - **Reply needed** — real person waiting on an answer.
   - **Draft ready** — you can write the reply now.
   - **No reply needed** — notifications, receipts, FYI, own test mail.
   - **Spam/bot** — junk, cold pitches, automated noise.
3. For reply-needed threads, `read_thread`, then `draft_reply` with a
   short, human draft in the product's voice. One draft per thread.
   Match the sender's language. No marketing fluff, no "as an AI".
4. For no-reply threads, `mark_done` — but only after listing them to
   the user if there are more than a handful, or if any look like a real
   customer. When in doubt, leave it waiting and ask.
5. Report a table: domain, sender, subject, bucket, draft id if made.
   End with counts: waiting before → after, drafts awaiting approval.

## Rules

- Never `send_reply` or `compose_email` during triage. Drafts only;
  the human approves exact text via the `reply` skill.
- Never `delete_thread` without explicit approval naming the thread.
- Password-reset / magic-link / 2FA mail: never draft, never act,
  never quote codes. Mark done only if the user says so.
- Refunds, cancellations, angry customers, legal/security mail: draft
  carefully, flag at the top of the report, never mark done silently.
