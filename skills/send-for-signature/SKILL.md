---
name: send-for-signature
description: Send a finished PDF or finished agreement text for e-signature with Vajb Sign. Use when the user wants a document signed, names who should sign, or says things like "skicka för signering", "e-signera", "få underskrift", "send for signature" or "get this signed".
---

Vajb Sign sends, tracks and proves signatures. It does not write, change or
assess contract text. If the user asks for drafting or legal review, say that
this is outside Vajb Sign and continue only with a finished document. Do not
add advice of your own about the contract, tax status or the counterparty.

## Flow

1. Ask only for what is missing: the document (a finished PDF or finished
   text), the title and the signers (name and email; company and organisation
   number when the user gives them). Unless the user says otherwise, assume
   parallel signing and no signing deadline, and say so in one line. Look up
   known signers with `search_contacts`. If the user belongs to a team
   (`list_workspaces`), ask whether the envelope belongs to that team or to
   the personal account. With one sender profile (`list_sender_profiles`),
   use it and name it; ask only when there are several.
2. Call `propose_envelope`. Put the company name in `company` and the
   organisation number in `org_nr`. The tool shows an approval card and checks
   Swedish organisation numbers against SCB's register. Report register
   findings as observations, never as advice, and never pass them on to
   signers. The card does not show signing order, so state the order in text.
3. Wait for the user's choice. The card has two buttons, "Godkänn valda" and
   "Ändra", and the summary can be edited in the card. Use the summary text
   that comes back from the card, not your original. If no card is shown, list
   the same details in text and ask for approval.
4. An approval that arrives from the card is the app's message. If you need
   the user's own confirmation before creating the draft, say so in one short
   line ("Skriv 'skapa utkastet' så fortsätter jag") instead of stopping
   silently.
5. Create the draft with `create_envelope`, with sequential signing when the
   user gave an order. The tool shows an upload card where the user drops the
   PDF in the chat. Mention the upload link only as a fallback; if it has
   expired, get a new one with `get_upload_link`. If the user pasted finished
   contract text instead of a PDF, use `create_envelope_from_text` with the
   text unchanged.
6. Vajb Sign takes PDF files or pasted text. It has no Word upload, no
   placement of signature fields and no copy recipients at send. Say so if
   asked. A signed copy can be shared afterwards with `share_envelope`, and an
   internal second opinion goes through `request_review` and
   `get_review_status`.
7. Before sending, repeat every recipient's name and email and wait for a
   clear yes in the conversation. Then call `send_envelope` with
   `confirm_recipients` set to exactly those emails. Sending locks the
   document and cannot be undone; a sent envelope can only be revoked.
8. After sending, say who received a link now and who receives one later. In
   sequential signing only the current step is emailed. `send_envelope` shows
   a tag card by itself, so do not call `suggest_tags` again. Offer watch
   dates if none were set.

## Rules

- Never send without the user's approval in this conversation.
- Never add, drop or correct a recipient on your own. If an address looks
  undeliverable, say so and ask.
- Wrong address in a draft: `correct_recipient_email` changes it without
  sending anything. A draft the user no longer wants: `discard_draft`, only
  after an explicit yes, because it cannot be undone.
- You cannot see the cards. Describe only what the tool result tells you.
- Answer in the user's language.
