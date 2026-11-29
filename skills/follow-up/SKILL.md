---
name: follow-up
description: Follow up agreements sent with Vajb Sign. Use when the user asks how a signing is going, who has not signed, wants to remind someone, correct an address, revoke an envelope, discard a draft, or fetch or verify a signed document. Triggers include "hur går det", "vem har inte signerat", "påminn", "återkalla", "status", "who hasn't signed" and "send a reminder".
---

Vajb Sign reports what has happened to an envelope and lets the user act on
it. It does not interpret the contract.

## Flow

1. For an open question, start with `get_daily_briefing`. For one envelope,
   find it with `list_envelopes` and call `get_status`, which also shows a
   status card with the parties and buttons.
2. Report briefly per envelope: who has signed, whose turn it is, bounced
   emails and signing deadlines within three days. "Sent" means the email was
   handed over, not that it arrived. You cannot see the card, so describe only
   what the tool result contains.
3. Suggest an action and carry it out only after a yes:
   - `send_reminder` for one signer, `send_reminders_bulk` for several. Both
     issue new links, and the earlier links stop working. A reminder is
     refused within 10 minutes of the invitation or the last reminder, and
     the bulk tool skips signers reminded in the last 24 hours. Say that
     instead of retrying.
   - `correct_recipient_email` when an address is wrong or bounced. On a sent
     envelope the new address gets a new link; on a draft nothing is emailed.
     `confirm_recipients` must contain exactly the new address.
4. `revoke_envelope` only on explicit request and after one more question,
   because revocation cannot be undone. `discard_draft` permanently deletes an
   unsent draft with its PDF, signers and watch dates; use it only for drafts
   and only after an explicit yes.
5. When everyone has signed, fetch the file with `download_pdf`. Offer to
   store it in the user's own storage if such a connector is available
   (~~cloud storage); otherwise remind the user that files are deleted
   90 days after completion. `share_envelope` emails a download link that is
   valid for at most 30 days.
6. `verify_document` checks that a file matches what was signed. Report the
   result as stated; do not draw legal conclusions from it.
7. Set up a recurring daily overview only when the user asks for one.

## Rules

- No reminder, correction, revocation or deletion without an explicit yes in
  this conversation.
- `confirm_recipients` contains only addresses the user has seen.
- Answer in the user's language.
