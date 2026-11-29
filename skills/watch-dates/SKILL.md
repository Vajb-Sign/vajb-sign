---
name: watch-dates
description: Set or change watch dates on an agreement in Vajb Sign so the user is reminded of a notice date, renewal or end date. Use when the user says things like "bevaka", "påminn mig om uppsägningen", "när löper avtalet ut", "watch this date" or "remind me before the contract renews".
---

A watch date is a date with a short note. On that date the user gets an email
at 07:00 Swedish time containing the note. Vajb Sign does not interpret
clauses; the user decides which dates apply.

## Flow

1. Find the agreement with `list_envelopes`, which also lists agreements the
   user received and signed. Read the existing watch dates there, because
   `set_contract_dates` replaces the whole list.
2. If the user asks for help finding dates, fetch the file with
   `download_pdf` and propose dates with a reference to the page and clause
   they come from. Mark them as proposals. Do not say what a clause means or
   whether it is favourable.
3. Show the proposals with `propose_envelope` (with an empty signers list for
   a received agreement) and wait for the user's choice.
4. Save with `set_contract_dates`, including both the earlier dates the user
   wants to keep and the new ones. An empty list clears all watch dates.
5. The reminder arrives on the date itself. If the date is a last day to act,
   mention that an earlier extra date gives more margin, and let the user
   decide.
6. Offer tags with `suggest_tags` and save the choice with `tag_envelope`.
   Notes for the user's own use go in `add_internal_note`.
7. Confirm the dates and notes that are now saved.

## Rules

- Save only dates the user has approved.
- Dates taken from a contract are proposals with a reference to the text.
- Answer in the user's language.
